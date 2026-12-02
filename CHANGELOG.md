# Changelog

All notable changes to AutoMailer are documented in this file.

## [6.4.1] - 2026-12-01

### Changed
- Supports World of Warcraft 12.1.7: the TOC Interface is now 120107 for retail, alongside 16001 for World of Warcraft: Forever.

## [6.4.0] - 2026-11-21

### Fixed
- **Mailing gold no longer ends in a Lua error** ([#95](https://github.com/Tharavol/AutoMailer/issues/95)). The gold confirmation and the "Sent ... to ..." messages called `GetCoinTextureString`, a global the current client no longer has. They now use `C_CurrencyInfo.GetCoinTextureString`, which exists on retail and on WoW Forever.

### Added
- Loads on World of Warcraft: Forever as well as retail: the TOC now lists Interface 16001 ([#93](https://github.com/Tharavol/AutoMailer/issues/93)).

### Changed
- The README no longer claims "Ask before sending gold" is on by default; it has been off by default since [#71](https://github.com/Tharavol/AutoMailer/issues/71).

### Internal
- Trimmed comments that narrated bug history or restated the code, keeping the ones that explain client behaviour ([#89](https://github.com/Tharavol/AutoMailer/issues/89)).
- Saved variables are validated once at load, including the known-character roster, and the downstream re-checks and lazy initialisers are gone ([#90](https://github.com/Tharavol/AutoMailer/issues/90)). Existence checks and fallbacks for APIs present on both retail and WoW Forever (the pre-Settings options API, `BackdropTemplateMixin`, `C_Item.IsBoundToAccountUntilEquip`, mail-form functions) were removed with them.
- The long `## X-ReleaseNotes` field and the redundant `## DefaultState: enabled` are gone from the TOC; the feature summary lives in README.md ([#91](https://github.com/Tharavol/AutoMailer/issues/91)).
- The daily TOC Interface check now tracks both the retail and WoW Forever versions, so its bump no longer rewrites the Interface line to retail only ([#94](https://github.com/Tharavol/AutoMailer/issues/94)).

## [6.3.2] - 2026-08-24

### Fixed
- **Items you never added no longer appear in your mailing rules** ([#88](https://github.com/Tharavol/AutoMailer/issues/88)). Shift-clicking an item used to add it to your rules, and it fired on far more clicks than it should have, so items nobody added were quietly picking up rules and then being mailed away on the next run. Adding a rule is now only ever done by dropping an item on the options panel.
- **The Send Mail button no longer draws underneath other UI** ([#86](https://github.com/Tharavol/AutoMailer/issues/86)). It sat outside the mailbox's own frame hierarchy while holding a copy of the mailbox's layer numbers, which meant nothing actually ordered it against the frames it was overlapping. It is now part of the mailbox frame, so the client draws it with the mailbox.
- **The Send Mail button comes back when you switch from TSM's mailing window to the default mail UI** ([#87](https://github.com/Tharavol/AutoMailer/issues/87)). Opening the mailbox was the only thing that put the button on screen, so an addon that swapped its own mailbox UI in took the button away and clicking back to the Blizzard one didn't bring it back. The button now follows the default mail window's own visibility.

### Removed
- **Shift-clicking an item no longer adds it to your mailing rules**, because of the bug above. Drag an item onto the list to add it, or pick it up and click **Add Item** - both unchanged, and now the only ways in.

### Changed
- Adding an item to your rules now says so in chat. It used to happen silently, which is most of why the bug above went unnoticed until the items had already been mailed.

### Internal
- The shift-click hook was removed rather than repaired, because the click it wanted was never distinguishable from clicks meant for something else. `HandleModifiedItemClick` fires for *every* modified click, so ctrl-click and alt-click added rules too; `ContainerFrameItemButtonMixin:OnModifiedClick` calls it *before* its own split-stack branch, so shift-clicking a stack to split it reached the hook first; and narrowing to a bare shift-click still was not enough, because the container guard was `IsBagAndSlot()` and warband bank tabs are bag indices 12-16 - ordinary bag-and-slot containers - so shift-clicking in the warbank added a rule as well. Each was a real gesture belonging to something else, and the list was not obviously finished.
- A drop has none of that ambiguity: nothing else claims an item dropped onto the options panel, and it cannot fire without the panel being open and the player aiming at it.
- Debug logging (`/am debug`) now records every rule addition with its itemID. That is what identified the warbank case, so it stays.
- The two Send Mail button fixes are the same one-line change of the button's parent, replacing the explicit strata, frame level and `OnHide` hook that were standing in for it. Strata and draw order now track the mail frame automatically, including when the UIPanel system raises it - which an absolute frame level set at mailbox-open time would not have.
- The suite is up from 113 tests to 119, covering the button's placement decisions directly for the first time.

## [6.3.1] - 2026-08-11

### Added
- Icon (`Achievement_GuildPerk_gmail`) for the AddOns list and AddonCompartment button

## [6.3.0] - 2026-08-11

Adopts the cross-addon slash command standard (#84).

### Added
- `/am status`, `/am version`, `/am reset` (addon-level preferences only -- not your mailing rules), and `/am help`
- `options`, `config` and `gui` as additional aliases for the bare command
- `/am debug` now accepts an explicit `on`/`off` argument in addition to its existing bare toggle

### Fixed
- An unrecognised command (e.g. a typo of `list`) used to silently open the options panel as though it had worked; it now says which word wasn't understood and shows the command list

## [6.2.2] - 2026-08-11

### Changed
- Bump TOC Interface to 120100 for WoW 12.1.0
- Exclude CHANGELOG.md from the packaged zip
- Add repository link to X-ReleaseNotes

## [6.2.1] - 2026-08-08

### Fixed
- **A rule's Retain count now actually holds items back when the count falls inside a single stack** ([#81](https://github.com/Tharavol/AutoMailer/issues/81)). Retain worked out the right number to send, but the attach step always picked up a bag slot's *whole* stack, so a rule set to retain 8 of a stack of 9 mailed all 9. It only appeared to work when the count happened to line up with a whole slot. The trimmed amount is now split off into a free bag slot and mailed from there, so exactly what you asked to keep stays in your bags.

### Internal
- Attaching a Retain-trimmed stack waits for the split to actually land before mailing it, rather than assuming it is there immediately. Moving an item between bag slots is a server round trip: a live split was measured landing ~1.2 seconds later, and three earlier attempts at this fix each read the not-yet-settled slot as a broken API. This polls for the item to really arrive, the same approach `A:OnMailSuccess` already uses for the postage-adjusted balance.
- The quantity actually attached is checked against what Retain allows before anything is sent, and a mismatch (or a split that never lands) pulls the whole mail back apart and skips it. Over-sending is the one failure this bug could cause that a player cannot undo by mailing things back, so it is now blocked on every path rather than just the one that was fixed.
- The suite is up from 108 tests to 113, including one that holds a split deliberately slow to prove a run waits for it instead of abandoning the item.

## [6.2] - 2026-08-07

### Added
- **Item and Name rules now have a Retain count** ([#78](https://github.com/Tharavol/AutoMailer/issues/78)): set how many of a matched item to leave in your bags, and a run only mails what you're holding above that count. Retain totals across every bag rather than per stack or per slot, so it works the same whether the item is in one stack or scattered across several. Defaults to 0 (mail everything, as before), and shows dimmed in the options panel at that default so it doesn't compete with the row's actual data.

### Internal
- The column-label widgets in the options panel's rule tables (`Item`/`Retain`/`Recipient`) are now built through one shared helper instead of three near-identical blocks ([#79](https://github.com/Tharavol/AutoMailer/issues/79)).
- The suite is up from 100 tests to 108.

## [6.1] - 2026-08-06

### Added
- **AutoMailer now warns, without ever blocking, when a recipient doesn't match a character seen on this account before** ([#26](https://github.com/Tharavol/AutoMailer/issues/26)). A recipient's row in the options panel gets a subtle tint, and a run mailing to one prints a heads-up before it starts. Mailing outside the account (a guild bank alt, a friend) is completely normal, so this is a nudge against typos, never a gate - and it stays quiet until the account-wide roster has logged in on at least two characters, since a single-entry roster hasn't actually confirmed anything is absent yet.

### Internal
- The roster is accumulated one login at a time into `AutoMailerGlobal`, the approach settled on in [#76](https://github.com/Tharavol/AutoMailer/issues/76): no addon-readable API exposes the account's own character list, so this is written from scratch rather than reading a client-provided source.
- The suite is up from 88 tests to 100.

## [6.0] - 2026-08-06

### Changed
- **The addon is now titled "AutoMailer Continued"** in the client's AddOns list ([#8](https://github.com/Tharavol/AutoMailer/issues/8)), reflecting that this is a continuation of an addon whose original CurseForge listing is no longer maintained. Nothing else about its identity changed: the shipped folder, slash commands, chat output and SavedVariables are all still `AutoMailer`, so an existing install upgrades in place with no reconfiguration.

### Internal
- **Saved profiles now carry a `schemaVersion` and migrate through an ordered list of steps** rather than being detected by sniffing the shape of the stored data ([#18](https://github.com/Tharavol/AutoMailer/issues/18)). The pre-4.9 string-item-list migration becomes step 1 under the new scheme; some future changes (a renamed field holding the same type) couldn't have been detected by shape-sniffing at all, which is what this was for.
- **Three profile fields were renamed to match the rest of the (camelCase) schema**: `SendBOE` → `sendBoe`, `LimitBoeLevel` → `limitBoeLevel`, `SendReagents` → `sendReagents` ([#19](https://github.com/Tharavol/AutoMailer/issues/19)). Riding the schemaVersion migration as step 2 is what lets an existing profile's settings carry forward under the new names instead of silently resetting to defaults.
- Determined that no addon-readable API exposes the account's own character roster for the mail recipient box; [#26](https://github.com/Tharavol/AutoMailer/issues/26) will build on a saved-variable roster accumulated at login instead ([#76](https://github.com/Tharavol/AutoMailer/issues/76), research only, no code changes).
- The suite is up from 83 tests to 88.

## [5.5] - 2026-08-06

### Internal
- **The send-mail form now has a Core seam**, matching the container/item/money wrappers `Core.lua` already provided: `A:ClearSendForm`, `A:SetSendRecipient`, `A:SetSendSubject`, `A:SetSendMoney`, `A:AttachToSlot`, `A:GetAttachedItem`, `A:CommitSend`, plus `A:PickupContainerItem`, `A:CursorHasItem` and `A:ClearCursor` alongside the existing container wrappers. `Send.lua` no longer reaches for `ClearSendMail`, `SendMailNameEditBox`, `SendMailSubjectEditBox`, `ClickSendMailItemButton`, `GetSendMailItem`, `SendMail`, `CursorHasItem`, `ClearCursor`, `C_Container.PickupContainerItem`, `SetSendMailMoney` or `MoneyInputFrame_SetCopper` directly ([#15](https://github.com/Tharavol/AutoMailer/issues/15)). No behavior change.
- `tests/test_send.lua`'s fake mail form now stubs the Core seam instead of standing up the underlying WoW globals itself, which is the scaffolding move the 5.2/5.3 notes on this issue already flagged as owed.

## [5.4] - 2026-08-06

### Internal
- `A:SanitizeProfile` is now driven off `A:DefaultProfile` rather than restating each field's type and default by hand, via a new `A:RepairFieldTypes` helper that also replaces the meta-preference repair pass's own hand-rolled loop in `A:InitializeSavedVariables` ([#16](https://github.com/Tharavol/AutoMailer/issues/16)).
- Meta preferences (`loginMessage`, `debugLogging`, `useGlobalProfile`, `autoSendOnShiftOpen`) now go through a new `A.meta`, matching the indirection `A.db` already gave the mailing profile, rather than reading the `AutoMailer` global directly across three files ([#17](https://github.com/Tharavol/AutoMailer/issues/17)).
- **The test suite now checks `AutoMailer.toc` against the files on disk**, both directions: every root-level `.lua` file is listed, and every listed file exists ([#20](https://github.com/Tharavol/AutoMailer/issues/20)). A module left off the manifest previously just failed to load in-game without the suite noticing, since it loads modules by explicit path rather than reading the TOC.
- `fixes.md`, the subject of [#21](https://github.com/Tharavol/AutoMailer/issues/21), turned out to be gitignored and never part of the repository; closed as already resolved rather than archived.
- The suite is up from 81 tests to 83.

## [5.3] - 2026-08-03

### Fixed
- **`/am list` no longer reports items that never went out, and counts a stack as a stack** ([#11](https://github.com/Tharavol/AutoMailer/issues/11)). The tally was written when an item was attached to the form, so a mail that then failed still showed up as delivered; it is now written when the server confirms the mail. Each attachment also counted as one item regardless of how many the slot held, so a full stack of 200 Linen Cloth read `Linen Cloth x1`.
- **The completion message no longer counts batches that sent nothing** ([#12](https://github.com/Tharavol/AutoMailer/issues/12)). It reported a position in the queue rather than a count of mails, and a batch skipped for having nothing attachable advances that position without sending anything, so every skipped batch inflated the total.
- **A mail carrying only gold no longer announces an item count of zero** ([#30](https://github.com/Tharavol/AutoMailer/issues/30)). `Sent 0 item(s) and 3306g to Siannodel` is now `Sent 3306g to Siannodel`. A mail carrying both still reports both.
- **A wrong-typed `useGlobalProfile` in saved variables now repairs to the same default a fresh install gets** ([#13](https://github.com/Tharavol/AutoMailer/issues/13)). The repair pass restated the defaults by hand and had drifted from `DefaultMeta`, so a corrupted value didn't just get fixed — it quietly moved the character onto the per-character profile when the intended default is the global one.
- **Clicking Send Mail again while the gold confirmation is open no longer stacks a second dialog** ([#14](https://github.com/Tharavol/AutoMailer/issues/14)). The re-entry guard only went up once that dialog was accepted, so a second click built a second queue against bags the first run was about to empty.

### Internal
- The meta-preference repair pass in `A:InitializeSavedVariables` is driven off `A:DefaultMeta` rather than restating each default, which is how the two came to disagree.
- The bag scan carries each slot's stack size onto the queued item. Batch sizes and run totals still count slots, since a slot is what occupies an attachment.
- **`SendMailBatch` has tests**, via a fake mail form standing in for the Blizzard globals it drives directly. That scaffolding belongs in the addon rather than the test file ([#15](https://github.com/Tharavol/AutoMailer/issues/15)), but without it the sent tally, the mails-sent count and the per-mail chat line would all ship untested.
- The suite is up from 69 tests to 81.

## [5.2] - 2026-08-03

### Fixed
- **Rules are now applied to the Reagent Bag whether or not "Send all Crafting Reagents" is on** ([#28](https://github.com/Tharavol/AutoMailer/issues/28)). That bag was only scanned when the option was enabled, so an explicit rule naming an item the game files in there never matched — and retail auto-sorts cloth, ore and herbs into it, so this hit exactly the items people most want rules for. It failed silently, too: a bag that is never scanned produces nothing to log. The option now controls only whether *unmatched* contents get swept up, which is what it reads as. Bind-on-Equip handling still doesn't apply to that bag.
- **An exact item rule now always beats a name rule that also matches** ([#9](https://github.com/Tharavol/AutoMailer/issues/9)). Rules were checked in storage order, so precedence depended on the order they happened to be added: a `Cloth` name rule added before an exact Linen Cloth rule won, and deleting and re-adding either one silently flipped where Linen Cloth went. Nothing showed that ordering or let you change it, since the two kinds live in separate tables. Specific now beats general, which is what the two-table layout already implies.
- **A send run can start when no default Recipient is set but your rules name their own** ([#23](https://github.com/Tharavol/AutoMailer/issues/23)). The check that a profile was configured predated per-rule recipients and looked only at the Recipient and BoE Recipient boxes, so a perfectly valid rules-only setup was refused before the queue was ever built. Gold has no per-rule equivalent, so a run in that state now says the excess gold wasn't sent instead of dropping it silently.
- **A send run can no longer wedge if the server never answers** ([#10](https://github.com/Tharavol/AutoMailer/issues/10)). Each mail waited on `MAIL_SUCCESS` or `MAIL_FAILED` with no timeout; if neither arrived, the run stayed "in progress" forever and every later click on the Send Mail button said so, until you closed the mailbox. A 20-second backstop now ends the run and says why. It's deliberately generous — it exists to catch a stuck run, not to time out a slow one.
- The item list from `/am list` now reads `Linen Cloth x1` rather than `Linen Clothx1` ([#29](https://github.com/Tharavol/AutoMailer/issues/29)).

### Added
- **Every displayed string now goes through a translation table** ([#22](https://github.com/Tharavol/AutoMailer/issues/22)), in a new `Locale.lua` that loads first. The key is the English text, so there's no English table to keep in sync and an untranslated string shows readable English rather than a blank or an error. Interpolated sentences were converted from concatenation to format strings so word order can be translated too. Adding a language is now a single file calling `A:RegisterLocale`; only the table matching the running client is applied. Debug output is deliberately left untranslated, so it reads the same in any bug report.
- **Tab moves between a rule's name and recipient fields**, shift-tab back ([#25](https://github.com/Tharavol/AutoMailer/issues/25)). Adding a name rule no longer means reaching for the mouse between the two boxes. Focus follows the rule even when committing the name converts it to an item rule and moves it to the other table.
- **The login message now includes the version** ([#24](https://github.com/Tharavol/AutoMailer/issues/24)).
- **Debug logging now accounts for every item a run passed over**, grouped by reason with a sample of the items involved, plus each batch's recipient, subject and contents ([#27](https://github.com/Tharavol/AutoMailer/issues/27)). A run that queued nothing previously reported a single line and no reason — the situation where the log matters most and said least. Reasons are listed in a stable order so two runs over the same bags can be compared, and none of it is collected when debug logging is off.

### Internal
- The Reagent Bag's two differences from an ordinary bag — whether items need to match a rule, and whether BoE handling applies — are now separate flags. They had been one flag, which also conflated them with a third thing: whether the bag was scanned at all. That conflation was [#28](https://github.com/Tharavol/AutoMailer/issues/28).
- `A:GetAutoMailEntry` matches in two passes rather than one, and `A:HasRuleRecipient` answers whether any rule carries its own recipient.
- **The send state machine has its first tests** (`tests/test_send.lua`), covering the watchdog by faking `C_Timer` so stale-timer cases are assertions rather than twenty-second waits. The rest of `Send.lua` still reaches for the mail-form globals directly and can't be driven offline yet ([#15](https://github.com/Tharavol/AutoMailer/issues/15)).
- The suite is up from 36 tests to 69.

## [5.1] - 2026-08-02

### Changed
- **The rule table is now two tables: "Items to AutoMail" and "Name Matches"** ([#2](https://github.com/Tharavol/AutoMailer/issues/2)). Previously both kinds of rule shared one list and were told apart by a question-mark icon standing in for the missing item icon, which read as a missing icon rather than as a distinction. They're now separate tables: rules that identify one item show that item's icon and match it exactly, and rules that match by text sit in their own table with no icon column, since the text names no particular item.
- **Typing a name the client recognizes as an item now makes the rule an exact item rule** and moves it into the Items table, icon and all. Anything else stays a name rule in Name Matches. This narrows the rule — `Linen Cloth` typed in full stops matching Linen Cloth Bandages — so add rules under Name Matches when loose matching is what you want. Stored rules, including every rule migrated from a pre-4.9 text list, are never converted on load: an upgrade still can't change what gets mailed.
- **Add Item** now only adds the item on your cursor; the button for typing a rule by hand is **Add Name Rule**, under the Name Matches table.
- Both tables read from the same saved rule list, so saved variables are unchanged and no migration is involved.

### Fixed
- **Name rules no longer match items whose names they merely contain** ([#4](https://github.com/Tharavol/AutoMailer/issues/4)). Matching ran in both directions, so a rule for `Heavy Silken Thread` also mailed Silken Thread — and, with no minimum length, an item named `Thread` too. Only the intended direction remains: your text has to appear in the item's name. This can only ever mail *fewer* things than before, but it is a behavior change if a setup was leaning on the over-match.
- **An item the client hasn't cached yet no longer silently disables BoE handling for it** ([#5](https://github.com/Tharavol/AutoMailer/issues/5)). `GetItemInfo` returns nothing for an uncached item, which left `bindType` nil, quietly failed the BoE check, and let a run under-send while reporting success. The skip is now logged and the item's data is requested so the next run classifies it. itemID rules were always unaffected, which is what made this hard to notice.
- **The version no longer displays with a doubled `v`** (`vv5.0.2`) in the options panel and the send-run chat line ([#3](https://github.com/Tharavol/AutoMailer/issues/3)). The TOC version has carried its own leading `v` since 5.0.2; both call sites were still adding another.
- The `MAIL_SHOW` handler no longer retries forever when `MailFrame` never appears; it gives up after 20 frames and logs it ([#75](https://github.com/Tharavol/AutoMailer/issues/75)).

### Internal
- **`GetMoney`, `GetSendMailPrice` and `UnitLevel` now go through `Core.lua`** like the container and item APIs already did, and the excess-gold arithmetic is split out of `SendMailBatch` into `A:HasExcessGold` / `A:ExcessGoldToSend`. That math is the only irreversible part of a send run and the source of the 4.7/4.8 postage bugs and the 5.x shortfall, and it had no test coverage; it now has tests for the threshold boundary, postage exceeding the excess, and the clamp at zero.
- **The promote/demote decision moved out of the options panel into `A:ApplyRuleName`** in `Profile.lua`, which takes the name resolver as an argument. The panel now only renders the outcome, and the policy is testable without a frame.
- The ordinary-bag and Reagent-Bag scans in `BuildMailQueue` are one function taking a flag instead of two near-copies that had already drifted apart.

## [5.0.2] - 2026-08-01

Packaging and tooling only — no functional changes.

### Changed
- **Releases are now built by [BigWigsMods/packager](https://github.com/BigWigsMods/packager)** ([#6](https://github.com/Tharavol/AutoMailer/issues/6)). The zip now contains only what the addon needs; development files (`.github/`, `.luacheckrc`, `.pkgmeta`, `tests/`) no longer ship.
- **The version in the TOC now comes from the release tag** ([#72](https://github.com/Tharavol/AutoMailer/issues/72)) rather than being maintained by hand, so it can no longer disagree with the release it was published under. Versions now carry a leading `v`.
- Added GitHub Actions running luacheck and the test suite on every push and pull request ([#73](https://github.com/Tharavol/AutoMailer/issues/73)).
- Wrapped two long lines in `Send.lua` and `OptionsPanel.lua` to satisfy the line-length limit ([#74](https://github.com/Tharavol/AutoMailer/issues/74)). The displayed strings are unchanged.

## [5.0.1] - 2026-07-26

### Changed
- **"Ask before sending gold" is now off by default** ([#71](https://github.com/Tharavol/AutoMailer/issues/71)). A run that includes gold sends immediately instead of showing the confirmation popup added in 5.0. The checkbox on the Filters & Automation page still exists for anyone who wants the prompt back.

## [5.0] - 2026-07-26

### Changed
- **Split `AutoMailer.lua` into `Core.lua`, `Profile.lua`, `MailQueue.lua`, and `Send.lua`** ([#62](https://github.com/Tharavol/AutoMailer/issues/62)). One ~800-line file carrying saved-variable management, the bag scan, and the send state machine is now four files along the seams that already existed: shared utilities/API wrappers, profile/rule storage, queue building, and the mail-send state machine. `AutoMailer.lua` is now just event registration and slash commands. No behavior change; load order is explicit in the TOC.
- **The soulbound check no longer scans tooltip text** ([#63](https://github.com/Tharavol/AutoMailer/issues/63)). `A:ItemIsSoulbound` built a hidden `GameTooltip` and string-matched `ITEM_SOULBOUND` against its first four lines, for every occupied bag slot, on every send run - slow, and only correct if the soulbound line happened to land in those first four. Replaced with `C_Item.IsBound`, which answers the same question directly. Warband-bound-until-equipped gear is still treated as mailable, matching the old check's behavior.
- **Shift-clicking a mailbox open no longer auto-starts a send run by default** ([#64](https://github.com/Tharavol/AutoMailer/issues/64)). That included mailing gold, before you'd seen anything, off a modifier key that's heavily used for other things. It's now a checkbox on the new "Filters & Automation" page (off by default); the existing shortcut for adding an item to your list (shift-click while the options panel is open) is unaffected.
- **A run that would send gold now asks for confirmation first** ([#65](https://github.com/Tharavol/AutoMailer/issues/65)), showing the item/mail counts, recipients, and an approximate gold amount (the exact figure is only known at send time - see the 4.7/4.8 postage notes). Toggle via "Ask before sending gold" on the Filters & Automation page; on by default. Item-only runs are unaffected and still send in one click.
- **The options panel is now two pages** ([#66](https://github.com/Tharavol/AutoMailer/issues/66)). "AutoMailer" has just the Recipient field and the item table; BoE, reagent, gold, and general settings (debug logging, login message, the new auto-send and gold-confirmation toggles) moved to a "Filters & Automation" subcategory underneath it, so the crowded single page (already tight before the item table) has room.
- Options panel widgets no longer create globally-named frames ([#67](https://github.com/Tharavol/AutoMailer/issues/67)) (`recipientBox`, `boeRecipientBox`, and the various `AM*CB` checkboxes previously did). Those names were generic enough that another addon creating the same name could collide with them - whichever loaded second silently won. Every widget the panel creates is unnamed now, except the rarity dropdown, which `UIDropDownMenuTemplate` requires to resolve its own sub-frames through `_G`.

### Added
- **A Lua test suite for the non-UI logic** ([#68](https://github.com/Tharavol/AutoMailer/issues/68)) (`tests/`), runnable outside the game with a plain Lua interpreter (`lua tests/run_tests.lua`). Covers the legacy-string-to-table migration, rule sanitization, exact-vs-loose item matching, and `BuildMailQueue`'s batching, soulbound/locked/self-recipient skipping, BoE rarity filtering, reagent-bag handling, and excess-gold queuing - the exact area responsible for most of this addon's past regressions (see the 4.4 through 4.8 entries below).
- **A `LICENSE` file and per-file license notices** ([#69](https://github.com/Tharavol/AutoMailer/issues/69)). The original AutoMailer is published on CurseForge under GPL-3.0-only; this fork now states that explicitly instead of shipping unlicensed. See `ATTRIBUTION.md` for the full note.

### Fixed
- `SendMailBatch`'s item-attachment step now re-checks that a bag slot still holds the item that was queued before picking it up ([#70](https://github.com/Tharavol/AutoMailer/issues/70)). A queue built before a confirmation dialog (or before earlier mails in the same run move items around) could otherwise pick up and mail whatever now happens to occupy that slot.

## [4.9] - 2026-07-26

### Changed
- **"Items to AutoMail" is now a table instead of a free-text box** ([#55](https://github.com/Tharavol/AutoMailer/issues/55)). The multiline `Item Name = Recipient` edit box has been replaced with a proper ScrollBox-backed list: one row per rule, showing the item's icon (with its tooltip on hover), its name in quality color, its own recipient field, and a delete button. Rows whose recipient is blank show the default Recipient greyed out in the field, so the fallback is visible instead of having to be remembered.
- **Rules are stored as structured data** ([#56](https://github.com/Tharavol/AutoMailer/issues/56)). `A.db.items` moved from one newline-delimited string to a list of `{ itemID, itemName, recipient }` records. Existing text lists are migrated automatically on first load; the migration is one-way, so a profile saved by 4.9 won't be readable by 4.8 and earlier.
- **Shift-clicking a bag item no longer requires the item box to have focus** — it adds a row whenever the options panel is open ([#57](https://github.com/Tharavol/AutoMailer/issues/57)).

### Added
- Items can be dragged from your bags onto the list to add them, or dropped onto an existing row's icon to change what that row matches. **Add Item** adds a blank row for typing a name by hand ([#58](https://github.com/Tharavol/AutoMailer/issues/58)).
- Rules added by clicking or dragging an item now match that exact item by itemID ([#59](https://github.com/Tharavol/AutoMailer/issues/59)), so a rule for Linen Cloth no longer also sweeps up Linen Cloth Bandages. Rules typed by hand (and every rule migrated from a pre-4.9 text list) keep the original loose substring matching, so `Ore` still catches every ore and existing setups behave exactly as they did before. Typing over a row's name converts it back to a loose name rule, which the question-mark icon indicates.

### Fixed
- The per-character and global profiles could have been handed the same `items` table when both were created from defaults in the same session, leaving them sharing one rule list ([#60](https://github.com/Tharavol/AutoMailer/issues/60)). Each profile now gets its own defaults.
- **The repository shipped no license file** ([#61](https://github.com/Tharavol/AutoMailer/issues/61)). The original addon is published on CurseForge under the GNU General Public License version 3, but this fork never carried that forward, leaving the terms unstated. Added the full `LICENSE` text, per-file notices, and an `X-License` TOC field, all as `GPL-3.0-only` to match what upstream declared.

## [4.8] - 2026-07-23

### Added
- The addon version now shows next to the title on the options panel and in the "Starting AutoMailer send run" chat message ([#53](https://github.com/Tharavol/AutoMailer/issues/53)).

### Fixed
- **Excess-gold threshold still landing short intermittently, by whatever postage the previous mail charged** ([#54](https://github.com/Tharavol/AutoMailer/issues/54)). `ProcessMailQueue` advanced to the next batch a fixed 0.3s after `MAIL_SUCCESS`, assuming that was long enough for `GetMoney()` to reflect the mail that had just sent - but that lag varies with latency, so a slow update meant the next batch's excess-gold math (`SendMailBatch`) read a stale, too-high `GetMoney()` that hadn't yet subtracted the prior mail's postage, silently short-changing the final balance by exactly that amount. Fixed by polling `GetMoney()` after `MAIL_SUCCESS` until it actually changes (capped at 2s) before advancing, instead of guessing a fixed delay.

## [4.7] - 2026-07-21

### Fixed
- **Send Mail button sometimes missing on the mailbox's first open of a session** ([#51](https://github.com/Tharavol/AutoMailer/issues/51)). `MAIL_SHOW` can reach addons before Blizzard's own `Blizzard_MailFrame` module finishes loading, so `MailFrame` didn't exist yet and `EnsureMailTriggerButton` silently did nothing for that open - every later open worked because the module was already loaded by then. Fixed by retrying on the next frame when `MailFrame` isn't ready yet instead of giving up.
- **Excess-gold threshold landing short by one mail's postage** ([#52](https://github.com/Tharavol/AutoMailer/issues/52)). `GetSendMailPrice()` was queried immediately after `ClearSendMail()`, while the compose form still had no recipient on it, and under-reports postage on a form that blank - the real send afterward (with the recipient filled in) then charged the true, higher fee, leaving the balance short. Fixed by setting the recipient on the form before querying the postage, so the reading matches what the mail actually costs once it sends.

## [4.6] - 2026-07-20

### Fixed
- **Bag/item lookups could throw on current retail** ([#50](https://github.com/Tharavol/AutoMailer/issues/50)). `A:GetContainerNumSlots`, `A:GetItemInfo`, and the pickup step in `A:AttachItemToMail` fell back to the legacy global container/item API (`GetContainerNumSlots`, `GetItemInfo`, `PickupContainerItem`) whenever the `C_Container`/`C_Item` call didn't return a result — most commonly `GetItemInfo` on an item that isn't cached yet, a routine case, not an edge case. Those globals no longer exist on current retail, so the fallback could error with `attempt to call a nil value` instead of just returning nothing. Removed the dead fallback and call `C_Container`/`C_Item` directly.

## [4.5] - 2026-07-20

### Changed
- Rules that resolve to the currently logged-in character as the recipient (default Recipient, per-item rule, BoE Recipient, or gold recipient) are now skipped instead of queuing a pointless self-mail ([#49](https://github.com/Tharavol/AutoMailer/issues/49)). Useful when a shared/global profile's default recipient happens to be whichever alt you're currently playing.

## [4.4] - 2026-07-19

### Fixed
- **Send Mail button disappearing after a completed run** ([#43](https://github.com/Tharavol/AutoMailer/issues/43)). `ResetMailSendState()` was unconditionally hiding the mail trigger button on every finished run, not just when the mail frame closed. The button now survives a normal completed run and stays clickable; it's still hidden correctly via the separate `MAIL_CLOSED` handler.
- **Gold not actually being sent** ([#44](https://github.com/Tharavol/AutoMailer/issues/44)). `MoneyInputFrame_SetCopper(SendMailMoney, money)` only updates the money editbox's displayed text — it doesn't stage the amount for `SendMail()`. Fixed by calling `SetSendMailMoney(money)` directly before sending, alongside the (now cosmetic) `MoneyInputFrame_SetCopper` call.
- **Debug/print log lines silently dropping every argument after the first** ([#45](https://github.com/Tharavol/AutoMailer/issues/45)). `A:Print`/`A:Log` built output with `"prefix" .. tostringall(...)`, and string concatenation isn't a multi-result context in Lua, so only `tostringall`'s first return value survived. Fixed by joining with `strjoin(" ", tostringall(...))`, which keeps every argument.
- **Excess-gold threshold landing slightly below target** ([#46](https://github.com/Tharavol/AutoMailer/issues/46)). Mail postage (`GetSendMailPrice()`) is deducted from `GetMoney()` independent of any attached money, but the threshold math didn't account for it, leaving the sender's balance short by the postage amount. Fixed by subtracting postage from the excess amount before queuing the gold mail.
- **Postage miscalculated when a run sent both items and gold** ([#47](https://github.com/Tharavol/AutoMailer/issues/47)). Postage isn't a flat per-mail fee — it scales with however many items are currently attached to the send-mail form, so a single upfront `GetSendMailPrice()` reading could never account for a multi-item batch's real cost. Fixed by no longer predicting postage upfront at all: the gold batch is queued as a placeholder, and `SendMailBatch` resolves the real amount immediately before that specific mail sends, reading live `GetMoney()` (which by then reflects every prior mail's actual postage) and subtracting the threshold plus a freshly-queried, guaranteed-0-item postage rate for this mail.
- **"Send all Crafting Reagents" not sending anything** ([#48](https://github.com/Tharavol/AutoMailer/issues/48)). The bag-scanning loop only covered `NUM_BAG_SLOTS` (backpack + 4 regular bags) and never reached bag 5, the Reagent Bag, where crafting materials actually auto-sort to. Rather than trying to classify "is this a reagent" via item metadata (which proved unreliable — `GetItemInfo` fields can be uncached, and classID/type schemes shift between expansions), the option now simply mails anything non-soulbound sitting in the Reagent Bag, still honoring a specific recipient override from the item list if one matches.

## [4.3] - 2026-07-19

Purely additive session: new user-facing options on top of an already-working mail-send flow, plus one correctness fix caught before it shipped.

### Added
- **Debug logging checkbox** ([#38](https://github.com/Tharavol/AutoMailer/issues/38)) in the options panel, bound to the same `AutoMailer.debugLogging` variable already toggled by `/am debug`.
- **Global profile option** ("Use one global profile for all characters") ([#39](https://github.com/Tharavol/AutoMailer/issues/39)). Introduced a new `AutoMailerGlobal` saved-variables table, split settings into a "profile" set (items, recipients, BoE/reagent/gold settings) that mirrors into either the per-character or global table, and a "meta" set (login message, debug logging, the toggle itself) that always stays per-character. `A:RefreshActiveProfile()` points `A.db` at whichever table is active, and toggling the checkbox re-syncs every control in the panel immediately.
- **Excess-gold mailing option** ("Send gold above threshold to Recipient" + a numeric Gold Threshold input, default 50000g) ([#40](https://github.com/Tharavol/AutoMailer/issues/40)). When enabled, a gold-only batch is appended to the mail queue whenever `GetMoney()` exceeds the threshold.
- Added "Claude" to the addon's `## Author:` line in the TOC ([#41](https://github.com/Tharavol/AutoMailer/issues/41)).

### Fixed
- Initial gold-sending attempt assumed `SendMail()` took a 4th "money" argument — it doesn't ([#42](https://github.com/Tharavol/AutoMailer/issues/42)). Money, like item attachment, must be staged client-side first; fixed by calling `MoneyInputFrame_SetCopper(SendMailMoney, money)` before `SendMail()`. (This call was later found to be insufficient on its own — see the 4.4 gold-sending fix above.)

## Earlier — retail compatibility restoration

Work to bring the addon back to a working baseline on current WoW retail clients, prior to the versioned sessions above.

### Fixed
- Addon failed to load cleanly due to an outdated Interface version in the TOC; updated to the current retail-compatible value ([#33](https://github.com/Tharavol/AutoMailer/issues/33)).
- Options panel had runtime errors from outdated registration and UI assumptions; switched to a compatibility-safe registration path ([#34](https://github.com/Tharavol/AutoMailer/issues/34)).
- The old mail-attachment flow (relying on invented/outdated APIs) failed to reliably attach items in the current client; reworked into an explicit state-based send flow using the real pickup/click attachment path ([#35](https://github.com/Tharavol/AutoMailer/issues/35)).
- The "Send Mail" button initially overlapped the mail UI and didn't hide correctly; added proper frame layering and hooked it to the mail frame's hide event ([#36](https://github.com/Tharavol/AutoMailer/issues/36)).

### Added
- Per-item recipient rules in the options box (`Item Name = Recipient` format, blank recipient falls back to the default Recipient) ([#37](https://github.com/Tharavol/AutoMailer/issues/37)).
