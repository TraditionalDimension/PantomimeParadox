# Changelog — Pantomime Paradox

## 1.18.6 - 2027-01-01 - Balance, interface and mod compatibility

### Joker balance

* **Steelworker Mime** and **Jack Mime** now give **+30%** of current Chips per qualifying card, down from +40%.
* **Banker Mime** gives **+10%** per qualifying enhancement or Gold Seal, down from +35%. A Gold Card with a Gold Seal counts twice for **+20%**.
* **Leading Lady** gives **+50%** of current Chips for the first card held in hand, down from +75%.
* **Curator Violet** starts at **X1.25** instead of X1.5. Her bonus per matching card and her Showman synergy are unchanged.
* **Fourth Dimension** now has a base price of **$256**, up from $44.

### Compatibility

* Jokers, Vouchers and consumables now read modified values on the individual card. This includes effects from **All in Jest** and **Cryptid**. Numeric modifiers respect targets, progress counters, probability denominators and fixed Tag reward splits.
* Updated tooltips across 15 languages and both JokerDisplay modes to use changing values. Ordinary odds keep the “1 in 3” format.
* Added score preview support for 89 Jokers, Platinum and the Faded Seal in **Fantom’s Preview**, **Balatro Preview**, **FinalScorePreview** and **Multiplayer’s Preview**. Random outcomes can still differ from a preview.
* Improved support for Amulet numbers and for continuing older runs with existing stacks and redeemed Vouchers.
* When Hard or Impossible raises the winning Ante in a new solo run, it checks the scaled blind scores first. The run ends before a known invalid target. Mods that support larger scores can still extend the run.
* External scaling is limited to 40 extra repetitions per effect and 100 for supported creation counts, target counts and slot changes.

### Task Mode and Shift Rerolls

* The task panel highlights relevant cards and actions. The larger counter turns blue while active, green on success and red on failure.
* The single-hand score task now uses the final Violet Vessel requirement after difficulty and deck scaling. Very large goals and partial scores keep their precision during play.
* The panel fits beside the Boss Blind, shop and PvP introduction. Dragging it still saves your preferred position. The Task Mode hint in New Run opens above the toggle to leave the Play button clear.
* Shift Rerolls keeps the catalogue steady between pages. The price, free shifts, filters and optional technical keys are easier to read. Unaffordable shifts leave the catalogue available.
* B closes the catalogue and returns focus to the shop. Escape clears the preview. Navigation stays active at both ends of the list. Touch dragging works without a mouse button, and open menus block dragging behind them.

### Card text

* Retriggers now read “1 more time” or “2 more times” as the effect changes. Updated the wording in all 15 languages and kept X for actual multipliers.
* The Faded Seal tooltip on cards such as Ghosty Mime now includes the starting percentage.

### Challenges

* Fixed a mismatch between selected challenges and their rules when Multiplayer or another mod filters the list. The preview, tabs and Play button now follow the selected challenge.


## 1.18.5 - 2026-12-31 - Joker Balance and JokerDisplay

### Jokers

* **Archivist Lilac** now gains a permanent bonus to current Chips whenever you open a Booster Pack or use a Spectral card. Each gain equals her sell value at that moment in percentage points. Open a pack at $4, raise her sell value to $7 and use a Spectral card to reach **+11%**. Blueprint copies the scoring bonus without adding another stack.
* **Waiter Mime** gives a random non-Boss Tag when you buy, sell or destroy a playing card with an edition. Jokers no longer qualify.
* **Broken Double** shows a larger countdown when you skip a Booster Pack. Its colour follows the pack, with the usual orange for unknown packs. The sixth skip still turns it into **Oops! All 6s**.
* All 36 optional buffs for vanilla Jokers now default to off. Existing choices are preserved.

### Tag rewards

| Joker | Shop rerolls | Main reward | Abyssal Tag |
| --- | ---: | --- | ---: |
| Sigma Mime | 3 | 46.5% Buffoon, 46.5% Masked | 7% |
| Spectral Mime | 3 | 90% Ethereal | 10% |
| Rare Mime | 4 | 91% Rare | 9% |
| Uncommon Mime | 3 | 97% Uncommon | 3% |

An **Abyssal Tag** now rolls **Hydro** 90% of the time and **The Soul** 10% of the time. Both cards have the Negative edition. Each Tag rolls its own reward.

### Scoring and income

* **Baron Mime** gains +1 Mult per qualifying discard. **Mime Costumer** gains +1 Mult per enhanced card played. **Mime Monopolist** pays $5 and **Polished Payroll** pays $4 per qualifying hand. These amounts no longer grow with Ante.
* **Mime Aristocrat** pays $2 per Joker and consumable at the start of the round, up to $50. Previously it paid $3 each, up to $150.
* **Steelworker Mime**, **Wild Marble**, **Prism of Edith** and **Sigil of Nora** add 40% of current Chips per trigger, down from 65%. **Jack Mime** drops from 50% to 40%, **Crystal Iris** from 50% to 25% and **Tenth Mime** from 25% to 15%.
* **Fifth Mime** gives +25 Chips per 5. **Mime of Aces** gives +4 Mult per Ace. **Patron's Aura** gains X0.3 Mult per Voucher redeemed this run.

### Rarity and price

* **Junior Mime**, **Juliette Mime** and **Mime Alchemist** move from Common to Uncommon. Mime Alchemist now costs $8.
* **Wild Marble** and **Nebula Mime** move from Uncommon to Rare.

### Interface and multiplayer

* **Simple display** is the new default for Pantomime Jokers. Turn it off in **Config** to see detailed JokerDisplay panels immediately. Each co-op player can choose their own view.
* In the detailed view, fixed Tag reward weights appear as percentages. Rolls affected by Oops! All 6s retain the familiar **1 in 3** format, including bonus Orbital rolls with Space Joker. Lilac shows both the next gain and the accumulated percentage.
* Updated Lilac and Waiter in all 15 languages. Filled in missing Shift and Mimetracte reminder strings in 13 languages.
* Tested with **MP CO-OP 0.4.4** on two local clients. Lilac's progress, cash and Tag rewards belong to the player who earned them. Both players contribute to the same Blind target.


## 1.18.4 - 2026-12-12 - Mime Effects and Masked Pack Fixes

### Jokers

* **Banker Mime** now counts **Platinum Cards** alongside Gold Cards and Gold Seals, both when scored and when held in hand. A Gold or Platinum Card with a Gold Seal gives **+70% of current Chips** in a single trigger.
* Restored **Mimetracte**’s original effect. On the final hand of the round, only the **leftmost card held in hand** has a 1 in 2 chance to add a Charm Tag and give +45% of current Chips. Each retrigger of that card rolls again.
* **Miner Mime** now gives permanent Chips to a Stone Card held in hand each time it grants a bonus during scoring. Retriggers count. Idle cards and end-of-round payouts do not grant upgrades.

### Masked Buffoon Packs

* Fixed a shuffle that could leave both sizes of **Masked Buffoon Pack** stuck when fewer Jokers were available than the pack could hold, including in **Showstreak**.
* You can now pick from the Jokers that were actually dealt. A Mega pack with one available Joker lets you take it and finish the pack. An empty pack can still be skipped.
* Reveal vouchers now check the rarity of the Joker actually dealt to each slot.

### Card Descriptions and JokerDisplay

* Highlighted current progress separately from the target on **Crystals**, **Vouch-Coup** and other counters. Restored missing highlights for quantities, actions and card names across all 15 languages.
* **Crystals** now shows how many Hydro cards it can create. Corrected translated tooltips for **Lab Assistant Mime** and **Orbit Duchess**.
* Updated **JokerDisplay** to count Platinum Cards and Gold Seals for Banker Mime and show Mimetracte’s leftmost-card condition. Progress, trigger counts and odds are easier to distinguish at a glance.

### Multiplayer Compatibility

* Added support for **CO-OP** matchmaking. With **CO-OP 0.4.1** on both clients, the host can select Chevron, Pale, Unbearable, Coral or Acid. Selling a charged **Mime's Reality** lowers the team’s Ante.
* Changing Ante during an **Acid Deck** round no longer resets the first discard or first hand. **Chevron Deck** shop replacements now follow a consistent order on a shared seed.
* Restored the Pantomime settings button in the **Multiplayer PvP 1.0.9** lobby. The guest’s open settings panel now refreshes when the host changes the rules.


## 1.18.3 - 2026-12-09 - Masked Pack Shuffle Update

### Masked Buffoon Packs

* Both packs use more swaps as you clear Antes. The range is 1–4 swaps at Antes 1–2, 2–5 at Antes 3–4, 3–6 at Antes 5–6, 4–7 at Antes 7–8, and 5–7 from Ante 9 onward.
* Two pairs now move together more often. They can trade neighboring slots or cross at different heights, with varied starts and speeds. Cards stay upright throughout the shuffle.
* Shuffle speed follows the selected game speed. The face-up preview and initial flip keep their timing.
* Added a rare shuffle that gathers every card into one pile, then deals them almost simultaneously into the original slots in a shuffled order. The base chance is 1 in 25, and each active **Oops! All 6s** doubles it.

### Compatibility

* Verified both shuffle types in singleplayer with all combinations of **Unprecedented Display**, **Ancient Enlightenment**, **Contract of Jimbo**, and **Showman's Secret** available through normal play. Also checked the free Mega pack from **Tag Repertoire** and the **Collection Album** bonus when that pack opens.
* Verified both packs in a two-player **MP CO-OP 0.4.0** run with **MultiplayerAPI 1.0.8**, including voucher effects, Joker selection, and skipping mid-shuffle before continuing together.


## 1.18.2 - 2026-12-05 - Masked Pack Shuffles and Joker Updates

### Masked Buffoon Packs

* After the face-up preview and flip, both Masked Buffoon Packs now use 1–7 visible card swaps with varied paths, speeds, and pauses. Two separate pairs can move at the same time.
* Fixed a crash when skipping either pack during the preview or shuffle.

### Shift Rerolls

* Removed hover tooltips from Shift action and shop offer navigation buttons.
* The shop panel now stays within the current window when dragged and remembers its manual position across shops and window sizes.
* Automatic placement updates when a shop opens or when Overstock or Overstock Plus expands its offer row.

### Joker Changes

* **Fourth Dimension** creates a random Negative Joker, Negative Tarot card, and Negative Spectral card at the start of each Boss Blind. It also adds a playing card with a random enhancement, edition, and seal using the Marble Joker animation.
* **Miner Mime** keeps its two Stone Card retriggers. Each time a scoring Stone Card triggers, it permanently gains 50 Chips plus the number of Stone Cards in the full deck. The tooltip shows the current bonus.
* **Mireille Mime** is now Uncommon. She creates a random Spectral card every time a Boss Blind ability triggers, including repeat activations in the same fight, if there is room.


## 1.18.1 - 2026-11-15 - Task Mode and Shift Rerolls Compatibility

### Task Mode

* Fixed duplicate task assignment at the start of Ante 1. Every Ante now records the previous task once when the next Ante begins.
* Improved objective selection for decks with limited hands, discards, or hand size. Objectives on specific cards check the card's rank, suit, enhancement, seal, and edition where applicable.
* Forced discards from The Hook no longer count as voluntary discards. Played hands still count when their score is blocked.
* The Boss-entry objective uses the run seed to choose its required number of Boss Blinds and minimum cash balance. Entering with the minimum or more counts. The Boss count is limited by the campaign length.
* Tag objectives count confirmed acquisitions and successful activations once. Consumable objectives count physical uses, including eligible cards from mods.

### MP CO-OP and Multiplayer

* In MP CO-OP Addon 0.3.3, the host can choose Every Ante or Whole Run. Each player receives a personal task based on their run seed and, where relevant, their deck and task history.
* In Whole Run, missing the objective at the final Boss deadline ends the campaign for both players using the native CO-OP team result screen. Every Ante applies a one-time $16 penalty to the player who missed the objective.
* CO-OP objectives respect the lobby's blind-skipping setting. Checked shared and individual seeds, including Hard and Impossible rules.
* Verified the first-task startup fix in singleplayer, CO-OP 0.3.3, and Multiplayer PvP 1.0.5.

### Shift Rerolls

* Tightened catalog eligibility. Cavendish becomes available after Gros Michel goes extinct. Debug cards and Banner-banned cards are excluded.
* Fixed navigation to the current shop offer and made filters and pagination update the open catalog in place. The catalog dims the shop behind it.
* Added three shared sizes for the shop panel and catalog. Improved card previews, row contrast, and the distinction between offer-selection and page-navigation controls.
* All in Jest's Scapino refreshes Booster Packs when Shift reroll effects are enabled. Shift uses its own price counter.

### Mod Compatibility

* Cryptid's Pointer and Trade grant progress for newly redeemed Vouchers. Reapplying an owned Voucher does not grant extra progress.
* All in Jest's Planet retriggers keep their gameplay effects and grant one Task credit per physical use.
* Verified selected Tag, Consumable, Booster Pack, and Voucher interactions with Bunco, All in Jest, Cryptid, Paperback, and Pokermon in isolated singleplayer profiles.

### Interface and Localization

* Joker Buffs shows two native Joker card previews per page. Formula tooltips and bulk controls cover all 36 settings.
* Improved title hierarchy, contrast, and spacing in the settings screens. The Task HUD wraps and spaces objective text and shows completion and failure states.
* Updated Task Mode and related interface text across all 15 supported languages.
* Title on the main settings tab now links to the author website and shows a localized browser tooltip.


## 1.18.0 - 2026-10-30 - Multiplayer Integration and Save Stability

### Multiplayer Integration

* Added separate compatibility adapters for MultiplayerPvP 1.0.1 / MultiplayerAPI 1.0.1 and MP CO-OP Addon 0.3.0.
* Preserved the separate integration paths for legacy Multiplayer 0.5.5 and Multiplayer Experimental 0.11.4.
* Integration now follows the owner of the active lobby. Opening a menu or merely installing a Multiplayer mod does not apply its rules to singleplayer.
* MultiplayerAPI, MultiplayerPvP, and MP CO-OP can be installed together. Pantomime uses the adapter belonging to the current lobby.
* Conflicting networking generations and unsupported lobby owners are rejected instead of being selected by load order.

### Shared Lobby Rules

* Shared rules include explicitly disabled options, the Pantomime version, and the content actually loaded by the game.
* Improved synchronization of host rules, acknowledgements, and readiness in the new PvP integration.
* Changing shared rules requires players to confirm readiness again. Rapid consecutive edits are retained until the server confirms them.
* Fixed repeated unready requests while waiting for the first rules packet.
* Fixed pending rules becoming stuck after host transfer.
* Fixed private Balanced lobbies being incorrectly treated as ranked games.
* Lobby settings remain separate from personal singleplayer preferences.

### MP CO-OP Support

* Added Pantomime's own integration provider for MP CO-OP 0.3.0, including its lobby settings pages and frozen run rules.
* Hard, Impossible, Task, Shift Rerolls, Sacrificetro, and Firstlastro continue to use Pantomime's rules while the addon controls the cooperative campaign and its shared target.
* Multiplayer Task Mode uses Every Ante. A failed task applies its $16 penalty once without forcing a cooperative defeat.
* Sacrificetro checks the confirmed team result in cooperative blinds.
* Pantomime is installed separately from the CO-OP addon; neither archive bundles the other mod or MultiplayerAPI.

### Run Start, Continue, and Recordings

* Fixed multiplayer starts on profiles that had never opened the native Steamodded singleplayer Run Select menu.
* Preserved existing run selections in the profile during native run initialization.
* Improved detection of the active network session before the run's game state exists.
* Fixed an error when returning from PvP to a continued singleplayer run.
* Compatible PvP recordings now retain the complete Pantomime rule snapshot for local playback initialization and restoration.
* Restores use the saved rules rather than unrelated current menu settings. Incompatible recording contracts are rejected with an explanation.

### Gameplay and Save Fixes Since 1.17.0

This release also includes the maintenance work previously developed in the unreleased 1.17.1 candidates.

* Corrected percentage-Chips calculations to use the current scoring value in sequence, including copied and retriggered effects.
* Improved preservation of completed shop Rerolls, counters, rewards, RNG state, and transformations across Continue Run.
* Corrected removed-Seal tracking for Marked Deck and affected Joker effects and previews.
* Fixed Penelope Mime's handling of resolved held Gold and Blue effects at round end.
* Improved removal of persistent debuff causes by Doctor Mime.
* Fixed the price recalculation after Mime Illusionist removes Perishable.
* Improved reward-card identity handling after Continue Run.
* Corrected affected tooltips, localization, and JokerDisplay previews without changing saved Joker state merely to calculate a preview.

### Settings and Compatibility Notes

* Improved native settings readability with larger labels, separate values, and hover explanations.
* Clarified which settings belong to the host's lobby and which are personal preferences.
* New PvP and CO-OP integrations target private, unranked sessions.
* Use one networking generation at a time: legacy Multiplayer, the new MultiplayerAPI family, or Multiplayer Experimental.
* MP CO-OP 0.2.0 and 0.3.0 are different addon generations and must not be installed together.
* All players should update together and use matching Pantomime versions and loaded content.


## 1.17.0 - 2026-10-11 - Compatibility and Stability: First Pass

### 1.17 Series Direction

The 1.17.x series is planned to focus on compatibility, bug fixes, balance adjustments, and existing gameplay problems.

This first release establishes the baseline for that work and includes initial save, shop, Task Mode, and balance corrections.

### Balance Changes

#### Charm Collector

* Reduced the default XMult gain per triggered Tag from +X0.47 to +X0.37.
* Updated calculation and description fallback values to match.

### Save and Continue Fixes

#### Top Billing and Closing Credits

* Fixed valid shop actions potentially failing to trigger payouts after Continue Run.
* Purchase and Reroll action counters are now preserved within the current run.
* Added migration for older saves, including stored Blueprint payout records.
* Fixed autosaves retaining incomplete payout state after Rerolls, Voucher purchases, and Booster Pack purchases.
* Autosaves now wait for the completed shop action and its payouts.

#### Unbearable Deck

* Shop removal results are now preserved in saved offers.
* Fixed Continue Run potentially repeating removal rolls for restored shop items.
* Added compatibility handling for surviving offers in older saves.
* Interrupted removals now finish once without another random roll.
* Fixed shop autosaves capturing RNG state before pending removals had finished.

### Task Mode

#### Plasma Deck

* Fixed newly generated score-based objectives missing Plasma Deck's required target multiplier.
* Corrected deck identification under Steamodded.
* Existing assigned objectives retain their stored targets.

### Compatibility Validation

* Checked completion boundaries for all 94 registered Task templates under Normal, Hard, Impossible, and combined Hard + Impossible settings.
* Checked selected interactions with Shift Rerolls, Firstlastro, and Sacrificetro.
* Verified long-run victories and Continue behavior across all four difficulty configurations and all eight standard Stakes.
* Checked standard Multiplayer 0.5.5 and Experimental Multiplayer 0.10 lobby, cooperative, and team scenarios.
* Long-run checks used controlled cards and hand levels; they do not establish organic gameplay balance.

### Known Multiplayer Issues

Observed in local tests with Experimental Multiplayer 0.10:

* Joining a resumed cooperative lobby by code can reset guest lives to 0.
* In the tested two-player scenario, both players using their own saved-run Resume preserves lives.
* Cooperative progression can finish Ante 8 and enter Ante 9 without triggering the victory screen or completion flag.
* These upstream behaviors remain unresolved in this release.

### Notes

* This release introduces no new gameplay content.
* Further compatibility coverage and targeted fixes are planned for subsequent 1.17.x updates.


## 1.16.3 - 2026-10-04 - Challenge Fixes

### Fixes

* Fixed Sibling Positions allowing excluded scoring bonuses to affect the final result.
* Corrected Brother Mime and Sister Mime retrigger eligibility.
* Fixed Back to Basics incorrectly removing held-card Chip bonuses.
* Fixed final-Boss challenge rules being bypassed by modern Steamodded blind selection.
* Corrected Orbit Duchess's numerical probability preview to match the actual roll chance.
* Fixed percentage-rounding precision for Fisher Mime and Mime Agony.
* Fixed card-area capacity reductions with Steamodded's cached slot accounting.
* Corrected zero-probability handling in custom challenge checks.
* Updated challenge parameter previews to reflect actual starting conditions, including deck, stake, Voucher, and Edition effects.

### Visual Feedback

* Added `Zero!`, `Nope!`, and `Held only!` scoring feedback for Sibling Positions.
* Added `Zero!` feedback for excluded played-card Chips in Back to Basics.

### Notes

* Existing Joker description texts are preserved.
* Orbit Duchess's actual roll chance and RNG behavior remain unchanged.


## 1.16.2 - 2026-09-18 - Gameplay Fixes

### Fixes

* Several sprites
* Excessive Leaky Crown chance
* Firstlastro triggering in subsequent shops
* Shift Rerolls counting towards challenges
* Notifications for Sacrificetro card destruction
* Negative editions of challenge starting consumables


## 1.16.1 - 2026-09-11 - Gameplay Fixes and Visual Polish

### Dream

Updated Dream's feedback to match The Wheel of Fortune.

* Uses the same popup size, colors, placement, and animation timing.
* Successful uses display `+1 Tag`.
* Failed uses display the standard `Nope!` message.
* Money is deducted before the Tag is granted.
* Tag creation, success feedback, and sound now happen together.
* Removed unnecessary delays after the result appears.
* Improved animation timing at different game speeds and inside Booster Packs.
* Fixed handling when available money changes before the effect resolves or no valid Tag is available.

### Penelope Mime

Fixed Penelope Mime triggering on held cards without an active held-in-hand effect.

* Cards with no held-in-hand effect no longer receive a chance to level up a poker hand.
* Held effects provided by other Jokers, including Baron and Shoot the Moon, are recognized regardless of Joker order.
* Actual retriggers and Blueprint copies remain supported.
* The displayed probability now correctly accounts for probability modifiers.

### Prismatic Asteroid and Falling Asteroid

Fixed upgrade-type counting.

* Both Asteroids now count distinct Enhancement, Seal, and Edition types across the entire played or discarded hand.
* Repeated copies of the same type only count once.
* Example: two Lucky Cards count as 1 type.
* Example: Lucky Cards with Red Seals and Foil Editions count as 3 types, regardless of duplicates.
* Cards with multiple Enhancements are supported.
* Debuffed cards do not contribute upgrade types.

### Showman's Secret

* Reduced the base chance to grant a Negative Edition from 1 in 42 to 1 in 150.
* Probability modifiers continue to apply normally.

### Double Act

* Fixed copied passive bonuses using default values instead of the copied Joker's current values.
* Copying a partially used Turtle Bean now grants its remaining hand-size bonus.
* Corrected bonus handling when the copied Joker is sold, debuffed, or restored.
* Preserved the copied Edition, including Negative.

### Boss Blinds

Updated destruction effects for The Pliers, The Press, and Coral Anchor.

* Destroyed cards now correctly trigger related effects, including Glass Joker and Canio.
* Eternal playing cards are protected.
* Already destroyed cards are not processed again.
* Preserved each Blind's destruction timing and visual effects.

### Shift Rerolls

* Fixed duplicate Booster Pack refreshes.
* Shop Reroll effects now resolve once per Shift Reroll when enabled.
* Free and paid Shift Rerolls retain their correct costs.

### Random Tags

* Random Tag selection now respects Tag availability conditions and restrictions in the current run.
* Boss Tag remains excluded from effects that create random non-Boss Tags.

### JokerDisplay

* Updated both Asteroid displays to use the same distinct-type counting as their gameplay effects.
* Fixed Penelope Mime's reminder incorrectly referring only to the first held-card trigger.

### Mireille Mime

* Fixed destroyed Glass Cards not increasing Glass Joker's XMult.
* Eternal playing cards now resist destruction and do not grant the $7 reward.
* Blueprint and Brainstorm repeat the successful payout without destroying additional cards.
* Failed attempts use short, standard `Eternal!` or `Nope!` messages.


## 1.16.0 - 2026-09-01 - Compatibility Update

### SMODS Run Select Compatibility

Updated Pantomime Paradox for the new native Steamodded Run Select system.

  * Added a dedicated `Mime Modes` page to the native SMODS Run Select screen.
  * Hard Mode, Impossible Mode, and Task Mode settings can now be configured directly from the new run setup interface.
  * Preserved compatibility with older run setup implementations.
  * Preserved fallback support for Galdur-based run selection.
  * Improved run-setting synchronization when starting a new run.
  * Fixed the custom Run Select page displaying `ERROR` instead of `Mime Modes`.

### New Vouchers

Added 2 new Vouchers focused on Booster Pack Jokers and shop rerolls.

#### Contract of Jimbo

  * Jokers appearing inside Booster Packs have their gameplay Editions and Stickers removed.
  * Selecting a Joker from a Booster Pack triples its sell value.
  * Deck/stake completion stickers are not treated as gameplay Stickers.

#### Showman's Secret

  * Added as the upgrade to Contract of Jimbo.
  * Preserves the effects of Contract of Jimbo.
  * Every shop Reroll refreshes the Booster Pack slots in the Shop.
  * Every shop Reroll also has a `p in 42` chance to give Negative Edition to a random owned Joker or Consumable.
  * `p` uses the current global probability value.
  * Every eligible owned Joker and Consumable has equal selection weight.
  * Debuffed cards and cards that are already Negative cannot be selected.
  * If no valid target exists after a successful probability roll, the effect silently does nothing.

### Joker Reworks / Balance

#### Mimeflation

Reworked Mimeflation into an Interest-based Chips scaling Joker.

  * Each $1 of Interest earned adds +3 permanent Chips.
  * Mimeflation gives its accumulated Chips during scoring.
  * Added Blueprint compatibility.
  * Blueprint copies the current Chips bonus without duplicating permanent accumulation.

#### Mime's Box

Reworked Mime's Box probability handling.

  * After each played hand, its reward roll now uses the current global probability value.
  * Reward chance is displayed as `p in 2`.
  * Self-destruction chance is now `1 in (3 + p)`.
  * Increasing the global probability therefore improves the reward chance while reducing the destruction chance.
  * Blueprint copies the reward roll but does not copy the self-destruction roll.
  * Improved independent seeded rolls for multiple Mime's Box / Blueprint effects.
  * Improved Consumable creation and Consumable-slot handling.

#### Mime's Reality

Improved and stabilized Mime's Reality.

  * After charging for 2 rounds, selling it reduces Ante by 1.
  * Destroys 5 random valid playing cards.
  * Card destruction is intentionally skipped if the deck contains 11 or fewer valid cards.
  * Loses two-fifths of current money, with a minimum loss of $15.
  * Improved destruction handling through the current SMODS card-destruction pipeline.
  * Prevented the sell effect from resolving more than once.

#### Penelope Mime

  * Penelope Mime now checks every card held in hand instead of only the first held card.
  * Every trigger / retrigger of an eligible held card can independently activate her effect.
  * Rarity changed from Uncommon to Rare.
  * Improved Blueprint source handling.

#### Katarina Mime

Completely reworked Katarina Mime.

  * At start of round, selects a suit that still exists in the player's deck.
  * Each played or discarded card of the selected suit increases the current payout by $1.
  * Payout is capped at $10 per round.
  * Wild Cards correctly count as the selected suit.
  * The accumulated payout is awarded at end of round and then reset.
  * Rarity changed from Uncommon to Common.
  * Cost reduced from $7 to $5.
  * Katarina Mime is no longer Blueprint compatible.

#### Curator Violet

  * Adjusted Curator Violet's copy-based XMult formula.
  * Her XMult now starts from X1.5 before adding the bonus from matching copies in the full deck.

### Olo Mime

Added a special interaction between Olo Mime and Showman's Secret.

  * Normally, Olo Mime continues to refresh Shop Booster Pack slots after each Reroll.
  * While Showman's Secret is active, its redundant Booster refresh is replaced by a random non-Boss Tag.

### Tag Effect System

Reworked the internal Tag creation pipeline used by Pantomime Paradox Jokers.

  * Tag-producing Jokers now resolve each trigger as one synchronized action.
  * Popup text, Joker animation, Tag creation, and Tag sound now resolve together before moving to the next Joker.
  * Fixed cases where all popup messages appeared first and Tag animations happened afterward.
  * Fixed the inverse case where Tag animations resolved before their popup messages.
  * Fixed timing desynchronization with multiple Tag-producing Jokers.
  * Fixed timing desynchronization with Blueprint copies.
  * Blueprint-compatible Tag Jokers now animate the Blueprint card when the copied effect resolves.
  * Multi-Tag effects remain grouped with the Joker that created them.
  * Consolidated common Tag creation helpers to reduce inconsistent event behavior.

### Tag Animation Polish

Standardized Tag-producing Joker animations.

  * Added a common directional Tag "kick" animation.
  * Tag-producing Jokers now consistently kick toward the right when creating Tags.
  * Increased the animation impact by approximately 15% compared with the previous Woman Mime baseline.
  * Removed random left/right rotation from the standardized Tag animation.
  * Removed duplicate automatic juice animations from affected Tag effects.
  * Updated Junior Mime and other affected Jokers to use the same common animation route.

### Dream

Fixed the Dream Tarot card after the Tag-system refactor.

  * Dream now uses a dedicated Consumable Tag route instead of the Joker Tag animation route.
  * Restored the Tarot activation sound.
  * Restored the `+1 Tag` popup.
  * Dream no longer uses the directional Joker Tag kick.
  * Improved timing between Tarot activation, popup, and Tag creation.

### Tag Joker Fixes

Updated affected Tag-producing Jokers and supporting effects to use the synchronized Tag pipeline.

This includes affected behavior for:

  * Woman Mime
  * Junior Mime
  * Marcel Mime
  * Charlie Mime
  * Broker Mime
  * Lady Mime
  * Sigma Mime
  * Gamma Mime
  * Knight Mime
  * Mage Mime
  * Rare Mime
  * Uncommon Mime
  * Spectral Mime
  * Sailor Mime
  * Man Mime
  * Mime Controller
  * Mime Gambler
  * Jester Mime
  * Silent Scepter
  * Mimetracte
  * Mime Alchemist
  * Wizard Mime
  * Vouch-Coup
  * Orbit Duchess
  * Domimo
  * and other shared Tag-producing effects

### Config / UI

Improved the Pantomime Paradox configuration interface.

  * Added `Enable all buffs` button to the Joker Buffs tab.
  * Added `Disable all buffs` button to the Joker Buffs tab.
  * Bulk buff changes are saved through the mod configuration.
  * Added localization support for the new `Mime Modes` Run Select page.

### Multiplayer Compatibility

Improved Multiplayer detection and compatibility initialization.

  * Improved detection of standard Multiplayer.
  * Improved detection of Multiplayer Experimental.
  * Added support for Multiplayer components that finish initializing after Pantomime Paradox.
  * Added late compatibility bridge initialization.
  * Added detection for situations where both Multiplayer variants are enabled.
  * Added an in-menu warning when both Multiplayer variants are detected.
  * Preserved existing Pantomime Paradox Multiplayer compatibility behavior.

### Localization

Updated and synchronized all supported localizations for 1.16.0.

  * English
  * Russian
  * German
  * French
  * Italian
  * Spanish
  * Latin American Spanish
  * Brazilian Portuguese
  * Polish
  * Dutch
  * Indonesian
  * Japanese
  * Korean
  * Simplified Chinese
  * Traditional Chinese

Localization updates include:

  * Mime Modes
  * Mimeflation
  * Mime's Box
  * Mime's Reality
  * Penelope Mime
  * Katarina Mime
  * Contract of Jimbo
  * Showman's Secret
  * Olo Mime
  * new config controls
  * affected Tag effect text
  * missing Sacrifice labels and supporting strings

All affected localization placeholders and formatting tags were synchronized with the final English reference.

### Fixes / Polish

  * Fixed Tag popup / animation / Tag-creation ordering across affected Jokers.
  * Fixed Blueprint visual ownership for copied Tag effects.
  * Fixed inconsistent Tag animations between different Jokers.
  * Fixed Dream losing its activation sound and Tag popup.
  * Fixed native SMODS Run Select displaying `ERROR` for the Pantomime Paradox page.
  * Fixed several Tag helper paths using different internal APIs.
  * Improved probability handling for Mime's Box.
  * Improved probability handling for Showman's Secret.
  * Improved Mime's Reality destruction safety.
  * Improved Booster Pack Joker cleanup and sell-value handling for the new Vouchers.
  * Improved compatibility with the current Steamodded event and calculation systems.
  * Updated affected card and Voucher artwork.

### Notes

  * Version 1.16.0 focuses on compatibility with the new Steamodded Run Select system, Tag-effect synchronization, several major Joker reworks, and the new Booster Pack Voucher line.
  * No existing save data reset is required.


## 1.15.2 - 2026-08-07 - Encore Fixes Update

### Junior Mime Rework

Completely reworked Junior Mime.

* Junior Mime now selects a random poker hand, similarly to To Do List.
* Playing the currently listed poker hand creates a random Tag.
* Boss Tag cannot be created by this effect.
* The required poker hand changes at end of round.
* The currently required poker hand is shown in the Joker's description and JokerDisplay.
* Blueprint compatible.
* Each Blueprint source can create its own Tag when the required poker hand is played.
* If the generated Tag is an Orbital Tag, it receives a valid poker hand instead of being created without an orbital target.

### Mime Parodist

Improved Mime Parodist's Edition compatibility and held-card retriggers.

* Edition bonuses are no longer limited to hardcoded Foil, Holographic, and Polychrome checks.
* Added support for standard numerical Edition fields used by modded Editions:
  * Chips.
  * Mult.
  * XMult.
* Improved detection of retriggerable held-card effects.
* Fixed some Editioned held cards failing to repeat their end-of-round abilities.
* Gold Cards with an Edition can now correctly repeat their held-in-hand end-of-round payout.
* Improved compatibility with custom and modded Editions.
* Removed empty effect results that could be returned when no actual bonus was produced.

### Receipt

Improved Receipt's shop-purchase trigger.

* Receipt now recognizes the same successful shop-purchase routes used by the mod's shop economy systems.
* Normal shop-card purchases are supported.
* Voucher purchases are supported.
* Purchased Booster Packs are supported.
* Booster Packs opened for free through Tags or other non-purchase effects are not counted.
* Buying Receipt itself does not trigger its own transformation check.
* Duplicate purchase contexts cannot perform multiple transformation checks for the same transaction.
* Updated its description from `card purchase` to `shop purchase` to match the expanded behavior.

### Double Act Transformations

Improved Jokers that transform into Double Act.

* Transforming into Double Act now immediately recalculates the card's cost and sell value.
* Fixed transformed cards potentially retaining pricing information from their previous Joker.
* The shared fix applies to all Jokers using the Double Act transformation helper.

### Prism of Edith

Cleaned up Prism of Edith's Edition handling.

* Confirmed that Prism of Edith accepts any non-empty Edition rather than using a vanilla-Edition whitelist.
* Vanilla and modded Editions remain supported.
* Removed an unnecessary empty effect result when no scoring bonus is produced.

### JokerDisplay

Audited and corrected JokerDisplay formatting across Pantomime Paradox.

* Fixed several XMult displays using normal Mult text formatting instead of the proper XMult presentation.
* Corrected XMult presentation for:
  * Patron's Aura.
  * Altered Deck.
  * Marked Deck.
  * Printed Deck.
  * Consumption.
* Fixed inactive-text colouring for separators, brackets, and supporting text.
* Corrected formatting for:
  * Nurse Mime.
  * Synthy Mime.
  * Top Billing.
  * Closing Credits.
  * Comet Countess.
* Separators such as `/`, brackets, and other secondary text now consistently use inactive colouring where appropriate.
* Corrected Top Billing and Closing Credits reminder-text colours.
* Updated Junior Mime's display for its completely reworked effect.

### Localization

Updated localization text affected by the gameplay changes.

* Updated Junior Mime's description for its new poker-hand and Tag mechanic.
* Updated Receipt wording to describe a shop purchase rather than only a card purchase.
* Updated Mime Parodist wording to reflect its support for Editions beyond the vanilla Edition set.
* Updated the affected strings across all 15 supported localization files.

### Fixes / Polish

* Fixed some Edition bonuses displaying or resolving incorrectly through Mime Parodist.
* Fixed Editioned Gold Cards potentially failing to repeat their end-of-round Gold Card effect through Mime Parodist.
* Fixed Receipt not recognizing purchased Booster Packs.
* Fixed Receipt potentially processing overlapping purchase contexts.
* Fixed transformed Double Act cards potentially retaining an outdated cost or sell value.
* Fixed incorrect XMult styling in several JokerDisplay definitions.
* Fixed active colours leaking into inactive separators and brackets in several JokerDisplay reminder lines.
* Improved random Tag creation safety for Orbital Tags.
* Improved compatibility with modded Editions and shop-purchase routes.

### Notes

* This update does not add new Jokers.
* Junior Mime receives a complete gameplay rework.
* The update focuses on Edition compatibility, shop-purchase consistency, Double Act transformations, JokerDisplay accuracy, and general polish.


## 1.15.1 - 2026-08-01 - Turkish Balatro Update

### Ancient Obelisk

Updated Ancient Obelisk's penalty condition.

* Playing one of the most-played poker hands still increases its stored XMult.
* Playing another poker hand with the same required-card count as any most-played hand is now neutral.
  * The stored XMult is neither increased nor decreased.
* The penalty is now applied only when the played hand requires a different number of cards from every most-played hand.
* If several poker hands are tied for the highest played count, the required-card counts of all tied hands are considered safe.
* The increase and penalty amounts remain unchanged.
* The calculation still uses:
  * The played hand's required-card count.
  * The played hand's current base Mult.
  * X0.01 per required card for each base Mult.
* Stored XMult still cannot fall below X1.
* Added required-card-count handling for poker hands added by other mods.
* Existing stored Ancient Obelisk XMult remains save compatible.

### Show-Up Challenge Reworks

Expanded 4 of the Show-Up Challenges with unique rules or matching Pantomime Paradox decks.

#### Back to Basics

Updated Back to Basics.

* After playing-card scoring is completed, Chips are reset to the current base Chips of the played poker hand.
* The reset occurs before global Joker scoring.
* Mult gained from played cards is preserved.
* Blue Number, Red Number, and later Joker effects still apply normally.
* Poker-hand levels and Blind modifications to the hand's base values remain supported.
* Added the visible rule:
  * `Played cards give no Chips`

#### Sibling Positions

Updated Sibling Positions.

* Played cards still determine the poker hand.
* Before held-in-hand effects are calculated:
  * Chips are reset to the poker hand's base Chips.
  * Mult is reset to the poker hand's base Mult.
* Held-in-hand abilities are then calculated normally.
* After all remaining scoring effects finish, the stored base and held-in-hand result becomes the final score.
* Numeric scoring contributions from played cards, global Jokers, Consumables, and final deck scoring effects are therefore removed.
* Utility and non-scoring effects can still resolve normally.
* The challenge continues to start with:
  * Eternal Sister Mime.
  * Eternal Mime.
  * Eternal Brother Mime.
  * The Chariot.
  * The Devil.
  * Two copies of The Fool.
* Added the visible rule:
  * `Only poker hand base and held cards score`

#### Two-Round Notice

Updated Two-Round Notice.

* The challenge now uses Unbearable Deck.
* The two starting Domimo Jokers remain unchanged.
* Crystal Ball remains the starting Voucher.
* The challenge now inherits the full Unbearable Deck rules and difficulty.

#### Lilac Archive

Updated Lilac Archive.

* The challenge now uses Acid Deck.
* Preserved the special 24-card starting deck:
  * 6 Aces of Spades.
  * 6 Kings of Hearts.
  * 6 Queens of Diamonds.
  * 6 Jacks of Clubs.
* The challenge now receives Acid Deck's starting Judgement cards and Oxidation effects.
* Archivist Lilac and the Negative Eternal Joker remain unchanged.
* The Plant remains banned.

### Shift Rerolls

Significantly expanded the Shift Rerolls configuration and interface.

#### Configuration Layout

Rebuilt the Shift Rerolls configuration tab.

* Replaced the previous single vertical column with a structured 2 × 2 layout.
* Added separate sections for:
  * Economy.
  * Behavior.
  * List View.
  * Interface.
* Improved spacing, alignment, readability, and controller navigation.
* Existing Shift Rerolls configuration keys remain compatible.

#### Boss Blind Price Reduction

Added a configurable Shift Reroll price reduction after defeating a Boss Blind.

* Default reduction: $1.
* Configurable from $0 to $10.
* The reduction is applied to the current Shift Reroll price.
* The current price cannot be reduced below $0.
* The reduction is applied only once for each defeated Boss Blind.
* Setting the reduction to $0 disables this behavior.
* The selected reduction is locked when a new run starts.
* Continue Run preserves:
  * The selected reduction.
  * The current Shift Reroll price.
  * The already processed Boss Blind state.

#### Panel Sizes

Added 3 selectable Shift Rerolls panel sizes.

* Small:
  * Uses the previous panel size.
* Medium:
  * Uses larger text, buttons, spacing, and interaction areas.
* Large:
  * Uses the largest text, buttons, spacing, and interaction areas.
* Changing the size rebuilds the panel without resetting its current-run position.
* Panel position clamping remains supported.

#### Shift Reroll List

Linked the Shift Reroll List window to the selected panel size.

The following elements now scale between Small, Medium, and Large:

* List window dimensions.
* Header text.
* Informational text.
* Filter buttons.
* Table rows.
* Column widths.
* Navigation buttons.
* Close button.
* Preview area.
* Preview card.
* Padding and interaction areas.

The configured number of items per page remains independent from the selected panel size.

### Hard Mode and Impossible Mode

Added an optional starting Coupon Tag.

* Added the configuration option:
  * `Start Hard/Impossible Mode with a Coupon Tag`
* Enabled by default.
* Starting a new run with Hard Mode grants 1 Coupon Tag.
* Starting a new run with Impossible Mode grants 1 Coupon Tag.
* Enabling Hard Mode and Impossible Mode together still grants only 1 Coupon Tag.
* The Coupon Tag is not added when the option is disabled.
* The Coupon Tag is not added to Challenge runs.
* Continue Run does not create another Coupon Tag.
* Added duplicate-operation protection.

### Multiplayer Compatibility

Expanded compatibility for the new Hard/Impossible Coupon Tag option.

* Added support for standard Multiplayer.
* Added support for Multiplayer Experimental.
* The host is authoritative for the Coupon Tag configuration.
* Hard Mode, Impossible Mode, and Coupon Tag settings are synchronized together.
* Clients cannot create additional Coupon Tags because of different local configuration files.
* Hard Mode and Impossible Mode together still create only one Coupon Tag.
* Existing Hard Mode, Impossible Mode, and Task Mode synchronization remains supported.

### Mod Configuration Page

Completely redesigned the main Pantomime Paradox information page.

* Replaced the previous long description paragraph with a compact custom interface.
* Added a turquoise visual theme.
* Added the author line:
  * `Author: TraditionalDimension`
* Added the headline:
  * `This is the Turkish Balatro Update!`
* Added separate recommendation badges for:
  * Hard Mode.
  * Task Mode.
  * Shift Rerolls.
* Added the recommendation:
  * Try each mode separately.
  * Then mix them together.
* Added the thank-you message:
  * `Thanks to everyone who plays Pantomime Paradox!`
* Added a compact mod name and version line.
* Improved text contrast, spacing, visual hierarchy, and color harmony.

### Dream

Improved Dream's failed-use feedback.

* Replaced the small `Nope!` status message with a large attention popup.
* The popup now uses the same visual presentation as The Mimepress.
* Dream's Tag creation, money loss, debt behavior, and Event Manager ordering remain unchanged.

### Brother Mime and Sister Mime

Updated the English descriptions to more closely follow the wording of vanilla Mime.

#### Brother Mime

Now uses:

`Retrigger all odd-position card held in hand abilities 2 additional times`

#### Sister Mime

Now uses:

`Retrigger all even-position card held in hand abilities 2 additional times`

* Gameplay behavior remains unchanged.
* Brother Mime still affects odd-position cards.
* Sister Mime still affects even-position cards.
* Both remain Blueprint compatible.

### Content Availability

Disabled normal loading for 5 Jokers:

* Circus at Night
* Livia Mime.
* Odette Mime.
* Rosalie Mime.
* Sabine Mime.
* Thalia Mime.
* Vivienne Mime.

Their source files and localization entries remain in the mod.

### Localization

Updated all 15 supported localization files.

* English.
* Russian.
* German.
* French.
* Italian.
* Spanish.
* Latin American Spanish.
* Brazilian Portuguese.
* Polish.
* Dutch.
* Indonesian.
* Japanese.
* Korean.
* Simplified Chinese.
* Traditional Chinese.

Added or updated localization for:

* Ancient Obelisk's new neutral and penalty conditions.
* Back to Basics' special scoring rule.
* Sibling Positions' special scoring rule.
* Brother Mime and Sister Mime descriptions.
* Shift Rerolls Boss Blind price reduction.
* Shift Rerolls panel sizes.
* The Hard/Impossible Coupon Tag option.
* The redesigned Pantomime Paradox information page.
* The shortened thank-you message.
* Interface labels and configuration hints.

### Fixes / Polish

* Fixed Back to Basics and Sibling Positions scoring rules not applying under Steamodded `1.0.0-beta-1814a`.
* Replaced one fragile large Lovely pattern with smaller scoring-pipeline insertions.
* Fixed challenge scoring hooks failing because of differences in the Steamodded-generated `state_events.lua`.
* Fixed Sibling Positions potentially retaining numeric effects resolved after held-in-hand scoring.
* Fixed the special challenge scoring state potentially being unavailable when the final reset was reached.
* Confirmed that challenge-only scoring modifiers are stored in the current run and do not carry into later runs.
* Improved Shift Rerolls panel and list scaling.
* Improved Shift Rerolls configuration organization.
* Improved UI interaction areas for larger Shift Rerolls sizes.
* Improved the visual consistency of the main mod information page.
* Improved the contrast of the recommendation and thank-you text.
* Added safe duplicate protection for the starting Coupon Tag.
* Preserved Continue Run behavior for all new run-specific settings.

### Compatibility

* Existing Ancient Obelisk saves remain compatible.
* Existing stored Ancient Obelisk XMult is preserved.
* Existing Shift Rerolls configuration values remain compatible.
* Missing new configuration values are automatically initialized.
* Existing runs without a stored Boss Blind reduction use safe fallback values.
* Challenge scoring effects activate only inside their corresponding challenges.
* Starting a new run creates a fresh modifier table and clears previous challenge rules.
* Continue Run preserves the correct challenge rules.
* No existing Joker, Challenge, Consumable, Tag, or localization keys were renamed.
* Improved compatibility with Steamodded `1.0.0-beta-1814a`.
* Improved compatibility with standard Multiplayer and Multiplayer Experimental.

### Notes

* This update does not add new Jokers.
* This update expands 4 existing Show-Up Challenges.
* Ancient Obelisk's growth and penalty amounts were not changed.
* Shift Rerolls now supports configurable Boss Blind discounts and 3 interface sizes.
* Hard Mode and Impossible Mode can now start with a Coupon Tag.
* The new Coupon Tag option is enabled by default.
* The main mod information page has been fully redesigned.
* The update focuses on challenge identity, Ancient Obelisk flexibility, Shift Rerolls usability, Multiplayer consistency, localization, and interface polish.


## 1.15.0 - 2026-07-29 - Show-Up Update

### New Jokers

Added 4 new Jokers focused on poker-hand base values and shop economy.

#### Blue Number

Added Blue Number.

  * Common Joker.
  * Costs $4.
  * The played poker hand gives its current base Chips again.
  * Uses the base Chips stored by the poker hand at its current level.
  * Does not copy Chips granted by playing cards, Jokers, Enhancements, or temporary scoring effects.
  * Blueprint compatible.

#### Red Number

Added Red Number.

  * Common Joker.
  * Costs $4.
  * The played poker hand gives its current base Mult again.
  * Uses the base Mult stored by the poker hand at its current level.
  * Does not copy Mult granted by playing cards, Jokers, Enhancements, or temporary scoring effects.
  * Blueprint compatible.

#### Top Billing

Added Top Billing.

  * Uncommon Joker.
  * Costs $6.
  * After each successful shop purchase or shop Reroll, pays the first digit of the remaining money.
  * Uses the money value after the purchase or Reroll has been resolved.
  * Supports normal shop cards, Booster Packs, and Vouchers.
  * Has a 1 in 6 chance to destroy itself at end of round.
  * Cannot receive an Eternal sticker.
  * Successfully destroying itself removes Top Billing from the current run's shop pool and makes Closing Credits available.
  * Blueprint copies the money payout without duplicating the end-of-round destruction check.

#### Closing Credits

Added Closing Credits.

  * Uncommon Joker.
  * Costs $8.
  * After each successful shop purchase or shop Reroll, pays the last digit of the remaining money.
  * Uses the money value after the purchase or Reroll has been resolved.
  * Supports normal shop cards, Booster Packs, and Vouchers.
  * Appears in the shop pool after Top Billing successfully destroys itself during the current run.
  * Blueprint compatible.

### Ancient Obelisk Rework

Completely reworked Favorite Performance and renamed it to Ancient Obelisk.

  * Remains a Rare Joker costing $8.
  * Retains the internal `Favorite_Performance` key for save compatibility.
  * Starts at X1 Mult.
  * Playing one of the most-played poker hands increases its stored XMult.
  * The increase is now calculated as:

    * X0.01 Mult.
    * Multiplied by the standard number of cards required to form the played poker hand.
    * Multiplied by that poker hand's current base Mult.

  * Examples of the fixed required-card coefficients:

    * High Card uses 1 required card.
    * Pair uses 2 required cards.
    * Three of a Kind uses 3 required cards.
    * Two Pair and Four of a Kind use 4 required cards.
    * Five-card poker hands use 5 required cards.

  * The required-card count is based on the poker hand itself, not the number of cards actually played or scored.
  * Splash, Four Fingers, and additional non-scoring cards do not change the hand's required-card coefficient.
  * If several poker hands are tied for the highest played count, all tied hands count as most-played hands.
  * Playing any other poker hand subtracts an amount calculated from that played hand's own required-card count and base Mult.
  * Stored XMult cannot fall below X1.
  * Blueprint and Brainstorm copy the current XMult payout without changing the stored value.
  * Existing saves retain their stored Ancient Obelisk XMult.
  * Added completely new Ancient Obelisk artwork.

Special thanks to `Numerous_Cobbler_706` for suggesting the base-Mult scaling concept, and to `CeruleanAoi` and everyone else who provided balance feedback.

### Existing Joker Changes

#### Archivist Lilac

Updated Archivist Lilac.

  * Rarity changed from Common to Uncommon.
  * Cost increased to $8.
  * The existing held-card effect and hidden Common Joker synergy are otherwise unchanged.
  * Baseball Card now recognizes Archivist Lilac as an Uncommon Joker.

#### Baron Mime

Updated Baron Mime's description.

  * Clarified that each face card held in hand gives Mult.
  * No gameplay values or behavior were changed.

### Dream

Improved Dream's affordability and event handling.

  * Dream can now always be used.
  * The random money loss is selected before resolving the effect.
  * The selected loss respects the current bankruptcy threshold.
  * If the full selected loss cannot be afforded:

    * Dream is still consumed.
    * No money is lost.
    * No Tag is created.
    * `Nope!` feedback is displayed.

  * If the selected loss can be afforded:

    * Money is removed first.
    * A random non-Boss Tag is created afterward.

  * Money loss, feedback, and Tag creation now resolve through an ordered Event Manager sequence.
  * Dream can still create debt when the selected loss remains within the allowed bankruptcy threshold.

### New Show-Up Challenges

Added 10 immediately available Show-Up Challenges.

  * All new challenges use White Stake.
  * All new challenges require winning on Ante 10.
  * The challenge list now contains 40 challenges in total.

#### Ruined Rhythm

  * Uses Blue Deck.
  * Starts with 4 Joker slots.
  * Starts with an Eternal Ancient Obelisk.
  * Starts with an Eternal vanilla Obelisk.

#### Back to Basics

  * Uses Blue Deck.
  * Starts with Eternal Blue Number and Red Number.
  * Starts with Telescope.

#### First and Last

  * Uses Yellow Deck.
  * Starts with $20.
  * Shop Rerolls cost $2.
  * Starts with Top Billing.
  * Starts with an Eternal Closing Credits.

#### Lilac Archive

  * Uses a custom 24-card deck.
  * The deck contains 6 copies each of:

    * Ace of Spades.
    * King of Hearts.
    * Queen of Diamonds.
    * Jack of Clubs.

  * Starts with an Eternal Archivist Lilac.
  * Starts with a Negative Eternal Joker.
  * The Plant is banned.

#### Sibling Positions

  * Uses Red Deck.
  * Starts with 4 Joker slots.
  * Starts with 4 Consumable slots.
  * Starts with Eternal Brother Mime, Sister Mime, and vanilla Mime.
  * Starts with The Chariot, The Devil, and 2 copies of The Fool.

#### Table Service

  * Uses a standard 52-card challenge deck.
  * Every King and Ace starts with a Foil Edition.
  * Starts with $20.
  * Starts with an Eternal Waiter Mime.
  * Starts with The Hanged Man.
  * Starts with Magic Trick and Illusion.

#### Platinum Heroine

  * Uses Ghost Deck.
  * Starts with 3 Joker slots.
  * Starts with 4 Consumable slots.
  * Starts with Eternal Steelworker Mime and Mimetinum Lady.
  * Starts with 3 Gloss cards.
  * Retains Ghost Deck's starting Hex.

#### Two-Round Notice

  * Uses Red Deck.
  * Starts with 4 Consumable slots.
  * Starts with 2 copies of Domimo.
  * One starting Domimo has a Negative Edition.
  * Starts with Crystal Ball.

#### Orbital Window

  * Uses Plasma Deck.
  * Starts each round with 2 Hands and 2 Discards.
  * Starts with 9 hand size.
  * Starts with an Eternal Orbit Duchess.
  * Starts with a Negative Eternal Oops! All 6s.

#### Reroll Rehearsal

  * Uses Yellow Deck.
  * Starts with $20.
  * Shop Rerolls cost $2.
  * Starts with an Eternal Amelia Mime.
  * Starts with a Negative Eternal Chaos the Clown.

### Task Mode

Expanded the Task Mode objective pool.

#### Run Objectives

Added objectives for:

  * Gaining Tags.
  * Triggering Tags.
  * Upgrading any poker hand.
  * Adding playing cards to the deck.
  * Destroying playing cards.

#### Every Ante Objectives

Added objectives for:

  * Playing exactly 1 card.
  * Playing exactly 3 cards.
  * Playing exactly 5 cards.
  * Discarding exactly 1 card.
  * Discarding exactly 3 cards.
  * Discarding exactly 5 cards.
  * Winning a round in exactly 1 hand.
  * Winning a round without using a discard.
  * Winning a round with at least 2 Hands remaining.
  * Winning a round with at least 1 Discard remaining.

#### Task Selection

  * Reduced the relative weight of several frequently selected basic objectives.
  * Improved objective-family grouping to reduce repetitive task combinations.
  * Added feasibility checks based on current hand size, Hands, and Discards.
  * Added tracking for hand upgrades, playing-card creation, playing-card destruction, Tag creation, Tag activation, and round completion.

### Shop Purchase Compatibility

Added a shared money-digit purchase system for Top Billing and Closing Credits.

  * Normal shop-card purchases are detected after payment.
  * Voucher redemption is detected as a successful shop purchase.
  * Booster Pack purchases are detected through the pack-opening purchase route.
  * Packs opened through Tags, challenges, or free creation effects are not incorrectly counted as paid shop purchases.
  * Multiple copies and Blueprint sources use the same post-action money snapshot.
  * Duplicate purchase contexts cannot pay the same Joker twice for one action.
  * Buying either money-digit Joker does not cause that same Joker to pay for purchasing itself.
  * Reroll payouts continue to use the money remaining after the Reroll cost is paid.

### JokerDisplay

Added and updated JokerDisplay support for the 1.15.0 content.

  * Added Blue Number display support.
    * Shows the selected poker hand's base Chips.
    * Displays `Select hand` instead of technical `Unknown` or `NULL` values when no hand is selected.

  * Added Red Number display support.
    * Shows the selected poker hand's base Mult.
    * Displays `Select hand` instead of technical `Unknown` or `NULL` values when no hand is selected.

  * Added Top Billing display support.
    * Shows its first-digit payout rule.
    * Shows the current destruction probability.

  * Added Closing Credits display support.
    * Shows its last-digit payout rule.

  * Updated Ancient Obelisk display support.
    * Shows its current stored XMult.
    * Shows the current most-played poker hand.
    * Supports ties between multiple most-played poker hands.

### Challenge Interface

Simplified custom challenge target text.

  * Challenge rules now display a minimal localized `Win on Ante #1#` line.
  * Removed the redundant visible Stake-level line.
  * Existing mechanical Stake rules remain unchanged.
  * Preserved special challenge-specific rule lines where applicable.

### Localization

Updated all 15 supported localization files.

  * English.
  * Russian.
  * German.
  * French.
  * Italian.
  * Spanish.
  * Latin American Spanish.
  * Brazilian Portuguese.
  * Polish.
  * Dutch.
  * Indonesian.
  * Japanese.
  * Korean.
  * Simplified Chinese.
  * Traditional Chinese.

Added complete localization for:

  * Ancient Obelisk and its new base-Mult formula.
  * Blue Number.
  * Red Number.
  * Top Billing.
  * Closing Credits.
  * All 10 new Show-Up Challenge names.
  * The simplified Ante target rule.
  * Updated Dream behavior.
  * Updated Baron Mime wording.
  * Updated Boss Tag exception notes.

  * Preserved each language's appropriate writing system and localized terminology.
  * Removed temporary English fallback text from the new 1.15.0 entries.
  * Preserved the finalized English localization as the translation source.

### Assets

Added and updated artwork for the 1.15.0 content.

  * Added artwork for Blue Number.
  * Added artwork for Red Number.
  * Added artwork for Top Billing.
  * Added artwork for Closing Credits.
  * Replaced Favorite Performance's artwork with the new Ancient Obelisk scene.
  * Updated both 1x and 2x Joker atlases.
  * Added the new Jokers after Sister Mime in the shared Mime atlas.

### Fixes / Polish

  * Fixed Booster Pack purchases not activating Top Billing and Closing Credits.
  * Fixed Voucher purchases potentially using a different purchase route from normal shop cards.
  * Fixed money-digit payouts using a value captured before the action was fully resolved.
  * Fixed overlapping shop contexts potentially creating duplicate payouts.
  * Fixed Blue Number and Red Number displays showing `Unknown` or `NULL base`.
  * Fixed long poker-hand names being cut off in the Blue Number and Red Number displays.
  * Fixed Ancient Obelisk failing to recognize ties between several most-played poker hands.
  * Fixed Dream becoming unusable when the maximum possible random loss could not be afforded.
  * Fixed Dream creating a Tag before its money-loss animation had finished.
  * Improved Event Manager ordering for Dream and the new shop-purchase effects.
  * Improved compatibility with Blueprint, Brainstorm, Credit Card debt, Vouchers, Booster Packs, and modded shop effects.

### Compatibility

  * Ancient Obelisk retains the internal `Favorite_Performance` key.
  * Existing Favorite Performance and Ancient Obelisk saves remain compatible.
  * Existing stored Ancient Obelisk XMult is preserved.
  * Existing configuration keys remain compatible.
  * Top Billing's destruction unlock is stored only for the current run.
  * No existing Joker, Consumable, Challenge, or localization keys were renamed.

### Notes

  * This update adds 4 new Jokers.
  * This update completely reworks and renames 1 existing Rare Joker.
  * This update adds 10 new Show-Up Challenges.
  * The challenge list now contains 40 challenges.
  * All new Show-Up Challenges end on Ante 10 at White Stake.
  * Task Mode received new objective types and tracking hooks.
  * The new Task Mode objectives did not receive full regression coverage before this release.
  * The update focuses on stronger-poker-hand incentives, shop economy, challenge variety, localization, and release polish.


## 1.14.0 - 2026-07-25 - Tag Chain Update

### New Jokers

Added 6 new Jokers focused on Editions, Tags, held-card retriggers, and current-Chip scaling.

#### Waiter Mime

Added Waiter Mime.

  * Rare Joker.
  * Buying, selling, or destroying a playing card or Joker with any Edition creates a random non-Boss Tag.
  * Supports vanilla and modded Editions.
  * A single transaction cannot create duplicate Tags from overlapping purchase, sale, or destruction contexts.
  * Selling an Editioned card is not counted again as destroying that card.
  * Blueprint compatible.
  * Each Blueprint source resolves its own Tag creation independently.

#### Lemon

Added Lemon.

  * Common Joker.
  * Cannot receive an Eternal sticker.
  * At end of round, has a 1 in 4 chance to:
    * Create a random non-Boss Tag.
    * Destroy itself.
  * Successfully triggering Lemon unlocks Lime for the current run.
  * Selling Lemon or destroying it through another effect does not unlock Lime.

#### Lime

Added Lime.

  * Uncommon Joker.
  * Cannot receive an Eternal sticker.
  * Whenever a Tag other than Charm Tag is successfully used, creates a Charm Tag.
  * After each Charm Tag created by this effect, has a 1 in 8 chance to destroy itself.
  * Charm Tags created by Lime do not recursively trigger Lime.
  * Duplicate Tag-use contexts are safely ignored.

#### Archivist Lilac

Added Archivist Lilac.

  * Common Joker.
  * Selects the same rank and suit used by The Idol each round.
  * Each matching card held in hand gives +100% of the current Chips.
  * Gains an additional hidden +5 percentage points for each other Common Joker owned.
  * Archivist Lilac does not count itself toward the hidden Common Joker bonus.
  * Matching copies can trigger independently.
  * Held-card retriggers can repeat the effect.
  * Blueprint compatible.
  * Archivist Lilac is Curator Violet's sister.

#### Brother Mime

Added Brother Mime.

  * Uncommon Joker.
  * Retriggers cards held in hand in odd positions 2 additional times.
  * Card positions are checked dynamically during scoring.
  * Blueprint compatible.

#### Sister Mime

Added Sister Mime.

  * Uncommon Joker.
  * Retriggers cards held in hand in even positions 2 additional times.
  * Card positions are checked dynamically during scoring.
  * Blueprint compatible.

### Domimo Rework

Restored and completely reworked Domimo.

  * Domimo is now visible in the collection.
  * Domimo is the 200th visible Joker in the collection order.
  * Charges over 2 completed rounds.
  * After charging, selling Domimo creates:
    * One random non-Boss Tag.
    * The Emperor, when there is enough Consumable room.
  * The random Tag is still created when there is no room for The Emperor.
  * Cannot receive an Eternal sticker.
  * Added charge-complete feedback.
  * Added duplicate-sale protection.

### New Tarot Card

Added Dream.

  * Creates one random non-Boss Tag.
  * Then loses a random amount of money between $5 and `$7 + current Ante`.
  * Dream can reduce money below $0.
  * Uses deterministic seeded randomness.
  * Respects Tag availability and minimum-Ante requirements.
  * Added new artwork based on the visual language and palette of Balatro Tarot cards.

### Existing Joker Changes

#### Polished Payroll

Updated Polished Payroll.

  * The payout is no longer a fixed $6.
  * The payout is now `$5 + current Ante`.
  * Ante 1 therefore retains the original $6 payout.
  * Updated localization variables and JokerDisplay support.
  * Added compatibility handling for cards loaded from older saves.

### Playing-Card Creation Compatibility

Improved playing-card creation hooks for older Pantomime Paradox Jokers.

The following Jokers now pass the actual created playing-card objects to `playing_card_joker_effects`:

  * Second Mime.
  * Fourth Mime.
  * Glass Mime.
  * Mime of Kings.
  * Mime of Queens.
  * Moneylender Mime.
  * The Mimepress.

This improves compatibility with:

  * Hologram.
  * Sacrificetro.
  * Other mods listening for playing-card-added contexts.
  * Modded effects that inspect the exact cards added to the full deck.

Created cards are now announced only after their real card objects exist and have been added to the appropriate CardArea.

### Oxidation Improvements

Improved Joker movement after Oxidation.

  * Removed forced `hard_set_cards`, `hard_set_T`, and `hard_set_VT` repositioning from the destruction flow.
  * Remaining Jokers now move through normal CardArea alignment and interpolation.
  * Oxidation no longer causes the entire Joker row to snap abruptly after a Joker is destroyed.
  * Only the affected CardArea is refreshed.
  * Existing destruction, Eternal protection, and feedback behavior is preserved.

### Shared Tag Utilities

Added a shared non-Boss Tag creation system.

  * Random Tag generation is no longer duplicated across individual cards and deck effects.
  * Supports optional Tag exclusions such as Boss Tag and Charm Tag.
  * Respects `min_ante` restrictions.
  * Uses deterministic pseudorandom seeds.
  * Queues Tag creation safely through the Event Manager.
  * Includes duplicate-operation protection.
  * Coral Bloom, Dream, Waiter Mime, Lemon, Lime, and Domimo now use compatible Tag-generation behavior.

### Vanilla Joker Buff System

Completely refactored the optional vanilla Joker buff system.

  * Combined the previous independent buff wrappers into one centralized registry.
  * Reduced repeated global wrapping of `Card:set_ability` and `Card:calculate_joker`.
  * Added isolated state storage for Pantomime Paradox buff values.
  * Added proper ability-state reset handling when Jokers transform.
  * Removed legacy `_tdpp_base_*` state after migration.
  * Prevented stored values from one Joker center leaking into another transformed Joker.
  * Pantomime Paradox now tracks only its own contribution instead of repeatedly restoring an old absolute base value.
  * Dynamic changes made by other mods are preserved when possible.
  * Disabling a buff restores the value excluding only the contribution added by Pantomime Paradox.
  * Green Joker now retains the normal vanilla calculation chain.
  * Splash now adds its bonus to an existing result instead of replacing another mod's Chip result.
  * Added error logging instead of silently hiding every failed buff calculation.
  * Added host-authoritative synchronization of vanilla-buff settings in Multiplayer.

The previous vanilla-buff loader files remain as compatibility stubs, so existing load order does not need to change.

### New Optional Vanilla Joker Buffs

Added optional scaling buffs for 8 additional vanilla Jokers.

  * Golden Joker.
  * Delayed Gratification.
  * Faceless Joker.
  * Mail-In Rebate.
  * Cloud 9.
  * Matador.
  * Blue Joker.
  * Stone Joker.

All new vanilla Joker buffs:

  * Are disabled by default.
  * Can be enabled independently in the Joker Buffs configuration tab.
  * Scale using the current Ante.
  * Use the host's settings in Multiplayer.

### Splash Buff Rework

Replaced the previous optional Splash bonus.

When the option is enabled and exactly 5 cards are played, Splash now gives bonus Chips equal to:

`current Chips - base Chips of the played poker hand`

  * The bonus has a minimum of +31 Chips.
  * The calculation uses the current Chip value when Splash is evaluated.
  * Chip effects resolved before Splash can therefore increase its bonus.
  * Chip effects resolved after Splash are not included in the subtraction.
  * Existing Chip results returned by other mods are preserved.
  * Added support for large-number environments when `to_big` is available.

### Configuration Interface

Expanded and reorganized the Joker Buffs configuration tab.

  * Increased the number of optional vanilla Joker buff toggles from 28 to 36.
  * Replaced the previous 3-column layout with a compact 4-column layout.
  * Each column now contains 9 toggles.
  * Reduced toggle and label scale so all options fit inside the configuration panel.
  * Preserved all existing configuration keys.
  * Added settings for the 8 new vanilla Joker buffs.
  * Updated the Splash setting text to describe its new formula.

### Multiplayer Compatibility

Improved Multiplayer consistency.

  * The host is now authoritative for all optional vanilla Joker buff settings.
  * Added synchronization for the expanded 36-option buff profile.
  * Clients no longer calculate different vanilla Joker values because of different local configuration files.
  * Existing Hard Mode, Impossible Mode, Task Mode, Sacrificetro, and Firstlastro synchronization remains unchanged.

### JokerDisplay

Added and updated JokerDisplay support.

  * Added Waiter Mime display support.
  * Added Lemon activation-chance display.
  * Added Lime destruction-chance display.
  * Added Domimo charge and reward display.
  * Added Archivist Lilac target-card and dynamic current-Chip percentage display.
  * Added Brother Mime and Sister Mime held-position retrigger displays.
  * Updated Polished Payroll to show its dynamic `$5 + Ante` payout.
  * Updated Splash buff display behavior for the new current-Chip formula where supported.

### Localization

Fully updated all 15 supported localization files.

  * English.
  * Russian.
  * German.
  * French.
  * Italian.
  * Spanish.
  * Latin American Spanish.
  * Brazilian Portuguese.
  * Polish.
  * Dutch.
  * Indonesian.
  * Japanese.
  * Korean.
  * Simplified Chinese.
  * Traditional Chinese.

Added complete localization for:

  * Waiter Mime.
  * Lemon.
  * Lime.
  * Domimo's reworked effect.
  * Archivist Lilac.
  * Brother Mime.
  * Sister Mime.
  * Dream.
  * New Tag and destruction feedback.
  * All 8 new vanilla Joker buff settings.
  * The reworked Splash buff setting.
  * Dynamic Polished Payroll values.

Improved description formatting.

  * Boss Tag exclusions are now shown as inactive notes at the bottom of relevant descriptions.
  * Consumable-room requirements are now shown as inactive notes.
  * Simplified Domimo's main description.
  * Removed unnecessary conditional wording from Domimo.
  * Removed Dream's redundant note explaining that its maximum loss increases each Ante.
  * Preserved the finalized English text as the translation source.
  * Replaced temporary English fallback text in all non-English localizations with proper translations.

### Assets

Added and updated artwork for the 1.14.0 content.

  * Added artwork for Waiter Mime.
  * Added artwork for Lemon.
  * Added artwork for Lime.
  * Added artwork for Archivist Lilac.
  * Added artwork for Brother Mime.
  * Added artwork for Sister Mime.
  * Added artwork for Dream.
  * Retained Domimo's existing artwork.
  * Added new shared Joker-atlas positions.
  * Expanded the Mime atlas with an additional row.
  * Preserved the paired 1x / 2x atlas structure.

New collection positions:

  * 197 — Waiter Mime.
  * 198 — Lemon.
  * 199 — Lime.
  * 200 — Domimo.
  * 201 — Archivist Lilac.
  * 202 — Brother Mime.
  * 203 — Sister Mime.

### Fixes / Polish

  * Fixed Hologram not reacting to playing cards created by several older Pantomime Paradox Jokers.
  * Fixed playing-card-added integrations receiving missing or incomplete card objects.
  * Fixed Sacrificetro and other mods being unable to inspect some newly created playing cards.
  * Fixed Waiter Mime potentially triggering twice from one purchase.
  * Fixed Waiter Mime potentially counting a sold card again as a destroyed card.
  * Fixed copied Waiter Mime effects sharing an incorrect global duplicate guard.
  * Fixed Lime recursively responding to the Charm Tags it creates.
  * Fixed repeated Tag-use contexts potentially activating Lime more than once.
  * Fixed Domimo failing to create its Tag when no Consumable slot was available.
  * Fixed Domimo potentially resolving one sale more than once.
  * Fixed vanilla-buff state surviving Joker transformations.
  * Fixed Ride the Bus, Flash Card, and Red Card sharing an unsafe generic stored-base field.
  * Fixed optional buffs overwriting dynamic values changed by other mods.
  * Fixed Green Joker bypassing later calculation wrappers.
  * Fixed Multiplayer clients using different vanilla-buff configurations from the host.
  * Fixed Oxidation abruptly snapping the remaining Joker row into position.
  * Improved compatibility with modded Editions, Tags, large numbers, transformed Jokers, and external calculate hooks.

### Notes

  * This update adds 6 new Jokers and 1 new Tarot card.
  * Domimo returns as a visible, fully reworked Joker and occupies collection position 200.
  * All new random Tag effects exclude Boss Tag.
  * Lemon and Lime cannot receive Eternal stickers.
  * Dream can create debt.
  * Existing configuration keys remain compatible.
  * The new optional vanilla Joker buffs are disabled by default.
  * The update focuses on Tag chains, Edition interactions, held-card retriggers, current-Chip effects, cross-mod compatibility, localization, and release polish.


## 1.13.3 - 2026-07-12 - Task and Deck Integration Hotfix

### Task Mode

Task objectives now track completed game actions instead of only direct shop purchases.

* Changed Joker objectives from **Buy Joker** to **Obtain Joker**.

  * Jokers obtained from shops, Booster Packs, Judgement, Wraith, The Soul, Tags, and other creation effects now count.
  * Transforming an existing Joker, copying its ability, restoring it after a debuff, or loading it from a save does not count.

* Changed Consumable objectives from **Buy Consumable** to **Obtain Consumable**.

  * Tarot, Planet, and Spectral cards now count when they are actually added to the player's Consumable area.
  * Using a Consumable directly inside a Booster Pack counts as using it, but not as obtaining it.
  * Starting Consumables created during run initialization do not incorrectly complete the objective.

* Changed Booster Pack objectives from **Buy Booster Pack** to **Open Booster Pack**.

  * Paid, free, Tag-created, and mod-created Booster Packs now count when opened.
  * Booster Packs opened from Masked Pack Tags now count correctly.
  * Each Booster Pack can only be counted once.

* Changed Voucher objectives from **Buy Voucher** to **Redeem Voucher**.

  * Both paid and free Vouchers now count after successful redemption.
  * A Voucher being added to the shop does not count until it is actually redeemed.
  * The same Voucher cannot be counted more than once.

* Tarot, Planet, and Spectral usage objectives now track the actual use of a physical Consumable card.

  * Consumables used directly inside Booster Packs now count correctly.
  * Cancelled, debuffed, or copied Consumable effects do not incorrectly advance the objective.
  * Repeating a Consumable effect does not count as using another physical card.

* Existing saved objectives automatically migrate to the new action types without losing progress.

* Fixed failed shop purchases being able to advance purchase-related objectives.

* Fixed exact-card objectives becoming permanently impossible after their target card was destroyed.

  * Missing target cards are checked again after card effects finish resolving.
  * If the original target is truly gone, the objective is safely replaced.

* Preserved the existing internal Task IDs for save compatibility and objective-history tracking.

* Special thanks to [@iAmIdc](https://github.com/iAmIdc) for reporting the Task Mode issue that prompted a broader audit and improvement of objective triggers.

### Unbearable Deck and Sleeve

* Slot reductions are now applied safely one slot at a time.

  * Joker and Consumable slot limits can no longer fall below **0**.
  * Additional slot penalties stop safely once the limit reaches **0**.
  * Existing cards are not destroyed merely because their area becomes over capacity.

* Eternal Jokers can no longer be destroyed by the random Joker-loss punishment.

  * The selected Eternal Joker remains in place and displays **Eternal!**
  * The punishment is still consumed and does not select another Joker.
  * The incorrect **-1 Joker** message is no longer shown when an Eternal Joker survives.

### Deck and Sleeve Interactions

* Fixed the starting-money result of combining Pale and Unbearable effects.

  * Pale alone still starts at **-$52**.
  * Unbearable still applies its **-$15** starting penalty.
  * Pale Deck with Unbearable Sleeve now consistently starts at **-$67**.
  * Unbearable Deck with Pale Sleeve now consistently starts at **-$67**.
  * Matching Deck and Sleeve effects do not apply the same starting-money penalty twice.

### Chevron Deck

* Duplicate Consumables and different prices remain intentional Chevron Deck behavior.

* Updated Jokerophobia's description to explain that Consumables may appear again at a different price.

* Improved the Chevron shop pool filtering.

  * Hidden, locked, banned, omitted, softlocked, and otherwise unavailable Consumables are no longer selected for converted shop slots.
  * Duplicate prevention was intentionally not added.
  * Repeated Consumables with different prices remain possible.

### Jimbo

* Completely rewrote and expanded Jimbo's Task failure dialogue.

* Added **48** more conversational reactions written in a style closer to vanilla Balatro.

* Improved the variety of sentence structure, jokes, poker references, and delivery.

* Reduced repetitive two-line slogan-like phrasing.

* Improved line lengths and formatting to reduce oversized or awkward speech bubbles.

* Updated all **15 supported localizations**.

### Localization

* Updated Task objective wording for the new **Obtain**, **Open**, and **Redeem** actions.

* Updated the Chevron Deck explanation in all supported languages.

* Added localized feedback for replaced exact-card objectives.

* Added and revised all Jimbo Task failure dialogue across every supported localization.

### Internal Fixes

* Added guards against duplicate Joker and Consumable acquisition progress.

* Added guards against duplicate Booster Pack opening progress.

* Added guards against duplicate Voucher redemption progress.

* Improved compatibility with Jokers, Consumables, Booster Packs, and Vouchers created by other mods.

* Improved ownership checks for cards added through delayed events.

* Removed the obsolete direct shop-purchase dependency from Task Mode objectives.

* Cleaned up outdated Pale Deck implementation comments.

### Compatibility Note

* SMODS `1.0.0-beta-1814a` may calculate The Flint's Chip reduction incorrectly.

  * This is an upstream Steamodded issue and is not caused by Pantomime Paradox.
  * The issue has already been addressed in newer Steamodded development builds.


## 1.13.2 - 2026-07-11 - Tooltip and Shift Reroll Hotfix

### Tooltip and Interface Fixes

Updated Blue Mime and Red Mime descriptions.

  * Improved the English description line breaks.
  * Reduced excessive tooltip width and height.
  * No gameplay values or effects were changed.

Updated France Baguette descriptions.

  * Clarified that the payout occurs at the start of every Boss Blind.
  * Clarified that the payout decreases by $3 at the start of each round.
  * The minimum payout remains $5.
  * Updated all supported localizations to match the actual effect.

Fixed Juliette Mime's linked The Emperor tooltip.

  * The Emperor tooltip now receives the correct Tarot-card count variable.
  * The tooltip now displays `Creates up to 2 random Tarot cards`.
  * Fixed the card count previously appearing as `nil`.
  * Updated all supported localizations.

### Shift Rerolls

Improved Shift Reroll affordability checks.

  * Free Shift Rerolls can now be used while the player has a negative money balance.
  * Shift Rerolls costing $0 are no longer incorrectly blocked by the current money value.
  * Paid Shift Rerolls now respect Balatro's bankruptcy threshold.
  * Credit Card debt allowance is now correctly included when checking whether a Shift Reroll can be afforded.
  * Shift Rerolls are still blocked when their cost would exceed the available Credit Card limit.

### Localization

Updated all 15 supported localization files.

  * Updated France Baguette wording to explain its recurring Boss Blind payout more clearly.
  * Fixed Juliette Mime's The Emperor tooltip variable.
  * Improved English tooltip formatting for Blue Mime and Red Mime.

### Fixes / Polish

  * Fixed oversized Blue Mime and Red Mime tooltip layouts.
  * Fixed France Baguette's description implying that its effect applied only to a single Boss Blind.
  * Fixed Juliette Mime's The Emperor tooltip displaying `nil`.
  * Fixed free Shift Rerolls being unavailable at negative money values.
  * Fixed Shift Rerolls ignoring the additional debt allowance provided by Credit Card.

### Notes

  * This is a small interface, localization, and economy compatibility hotfix for 1.13.1.
  * No new Jokers, decks, sleeves, Consumables, Tags, or modes were added.
  * No Joker gameplay values were changed.
  * Existing saves and configuration settings remain compatible.


## 1.13.1 - 2026-07-09 - Hotfix of Double Act Update

### Crystal Iris Rework

Updated Crystal Iris.

  * Crystal Iris now triggers from Glass Cards that are either played or held in hand.
  * Each valid Glass Card now gives +50% of the current Chips.
  * Reduced the effect from +125% to +50% to account for the expanded trigger coverage.
  * Played Glass Cards can trigger the effect again through retriggers.
  * Held Glass Cards continue to trigger through held-in-hand scoring contexts.
  * Updated JokerDisplay to count both played and held Glass Cards.
  * Updated JokerDisplay values to match the new +50% effect.

### Nadine Mime Balance

Updated Nadine Mime.

  * Rarity changed from Uncommon to Common.
  * Activation chance improved from 1 in 4 to 1 in 3.
  * Updated JokerDisplay to match the new chance.

### Coral Sleeve Fixes

Updated Coral Sleeve to match the 1.13.0 Coral Deck changes.

  * Coral Sleeve now starts the run with 2 Judgement cards.
  * Coral Sleeve still invokes Coral Bloom after each defeated Boss Blind.
  * Coral Deck + Coral Sleeve no longer creates duplicate starting Judgement cards.
  * The combined Coral Deck + Coral Sleeve setup now starts with only 2 Judgement cards total.
  * The special deck + sleeve combination continues to invoke Coral Bloom after Small and Big Blinds, while Coral Deck handles Boss Blinds.

### Shift Rerolls

Improved Shift Reroll List behavior.

  * The preview panel now appears immediately when the Shift Reroll List is opened.
  * The first visible item is automatically selected when no valid visible selection is available.
  * Changing pages now automatically selects a visible item when the previous selection is no longer on the current page.
  * Fixed list-edge wrapping when list wrapping is enabled.
  * Moving backward from the first item now wraps to the last item.
  * Moving forward from the last item now wraps to the first item.
  * Edge items are no longer skipped or ignored by Shift Rerolls.

### Localization

Updated supported localization files for the 1.13.1 changes.

  * Updated Crystal Iris descriptions for the new played-or-held Glass Card effect.
  * Updated Crystal Iris values from +125% to +50%.
  * Updated Coral Sleeve descriptions to match Coral Deck behavior.
  * Fixed the English Crystal Iris text displaying `Glasscard` instead of `Glass card`.

### JokerDisplay

Updated display support for changed Jokers.

  * Crystal Iris now counts valid Glass Cards in both the played hand and held hand.
  * Crystal Iris now displays the correct +50% effect.
  * Nadine Mime now displays the correct 1 in 3 chance.

### Fixes / Polish

  * Fixed Coral Sleeve missing the new starting Judgement cards added to Coral Deck in 1.13.0.
  * Fixed Coral Deck + Coral Sleeve potentially becoming inconsistent with their individual starting effects.
  * Fixed Shift Reroll List previews not being immediately visible when opening the list.
  * Fixed Shift Reroll List edge items failing to wrap correctly.
  * Fixed outdated Crystal Iris and Nadine Mime display values.
  * Fixed a missing space in the English Crystal Iris description.

### Notes

  * This is a gameplay, compatibility, interface, and localization hotfix for the 1.13.0 Double Act Update.
  * No new Jokers, decks, sleeves, consumables, or mechanics were added in this patch.
  * Existing 1.13.0 save and configuration behavior remains unchanged.


## 1.13.0 - 2026-07-08 - Double Act Update

### New Jokers

Added 31 new Jokers focused on transformation, Tags, poker-hand progression, playing-card creation, and XMult scaling.

#### Double Act Family

Added Double Act and 5 Jokers that can transform into it.

* Added Double Act.

  * At end of round, checks whether remaining Hands, remaining Discards, and the last digit of current money are equal.
  * When the condition is met, becomes a full copy of the leftmost other Joker.
  * The equality check happens before Gold Cards pay out.
  * Not Blueprint compatible.
* Added Casting Call.

  * Each shop Reroll has a 1 in 3 chance to become Double Act.
* Added Outtake.

  * Each discard has a 1 in 5 chance to become Double Act.
* Added Cue Card.

  * Each played hand has a 1 in 5 chance to become Double Act.
* Added Receipt.

  * Each card purchase has a 1 in 5 chance to become Double Act.
* Added Stage Prop.

  * Each Consumable use has a 1 in 5 chance to become Double Act.

All 6 transformation paths now use a step-by-step flip, transform, and reveal animation.

#### Equality and Target Mimes

Added 4 Mimes built around resource equality and card targeting.

* Added Juliette Mime.

  * Before each played hand or discard, checks whether remaining Hands and Discards are equal.
  * When the condition is met, creates The Emperor if there is room.
  * Blueprint compatible.
* Added Livia Mime.

  * Before each played hand or discard, checks whether remaining Hands and Discards are equal.
  * When the condition is met, levels up a random visible poker hand.
  * Blueprint compatible.
* Added Mireille Mime.

  * Before each discard, checks whether remaining Hands equal the last digit of current money.
  * When the condition is met, destroys the rightmost card held in hand and earns $7.
  * Blueprint copies the money reward without duplicating the destruction.
* Added Katarina Mime.

  * At start of round, selects a rank and suit from the full deck.
  * Destroying matching cards creates one random non-Boss Tag for each matching card destroyed.
  * Blueprint compatible.

#### Random Tag Mimes

Added 6 Mimes that can create random non-Boss Tags.

* Added Nadine Mime.

  * Opening a Booster Pack has a 1 in 4 chance to create a random Tag.
* Added Odette Mime.

  * Skipping a Booster Pack has a 1 in 2 chance to create a random Tag.
* Added Rosalie Mime.

  * Each shop Reroll has a 1 in 4 chance to create a random Tag.
* Added Sabine Mime.

  * Each discard has a 1 in 4 chance to create a random Tag.
* Added Thalia Mime.

  * Each Consumable use has a 1 in 5 chance to create a random Tag.
* Added Vivienne Mime.

  * Selling a card has a 1 in 4 chance to create a random Tag.

All random Tag effects exclude Boss Tags and use queued popup, card-juice, Tag creation, and sound feedback based on Woman Mime's presentation flow.

#### Poker-Hand and Orbital Mimes

Added 7 Mimes focused on hand levels and Orbital Tags.

* Added Ophelia Mime.

  * Each trigger of a played card has a 1 in 6 chance to level up a random visible poker hand.
  * Blueprint compatible.
* Added Penelope Mime.

  * Each trigger or retrigger of the first card held in hand has a 1 in 3 chance to level up a random visible poker hand.
  * Blueprint compatible.
* Added Aurelia Mime.

  * Each played hand has a 1 in 3 chance to create an Orbital Tag for a random visible poker hand.
  * Blueprint compatible.
* Added Magnesia Mime.

  * Each discard has a 1 in 3 chance to create an Orbital Tag for a random visible poker hand.
  * Blueprint compatible.
* Added Quintessa Mime.

  * After each shop Reroll, has a 1 in 2 chance to level up Flush Five.
  * If Flush Five is hidden, levels a random visible poker hand instead.
  * With Space Joker present, has a separate 1 in 3 chance to create an Orbital Tag for the actual hand selected by the effect.
  * Blueprint compatible.
* Added Seraphine Mime.

  * After each shop Reroll, has a 1 in 2 chance to level up Flush House.
  * If Flush House is hidden, levels a random visible poker hand instead.
  * With Space Joker present, has a separate 1 in 3 chance to create an Orbital Tag for the actual hand selected by the effect.
  * Blueprint compatible.
* Added Valeria Mime.

  * After each shop Reroll, has a 1 in 2 chance to level up Five of a Kind.
  * If Five of a Kind is hidden, levels a random visible poker hand instead.
  * With Space Joker present, has a separate 1 in 3 chance to create an Orbital Tag for the actual hand selected by the effect.
  * Blueprint compatible.

The new Orbital Tag flow now waits for hand-level feedback before showing the Tag popup and creating the Tag.

#### Boss Blind Card Creators

Added 3 Jokers that create playing cards during Boss Blinds.

* Added Refine.

  * Each discard during a Boss Blind creates a random Enhanced playing card.
  * Blueprint compatible.
* Added Imprint.

  * Each discard during a Boss Blind creates a random playing card with a random Edition.
  * Blueprint compatible.
* Added Stamp.

  * Each discard during a Boss Blind creates a random playing card with a random Seal.
  * Blueprint compatible.

#### XMult Jokers

Added 5 new XMult Jokers.

* Added Altered Deck.

  * Starts at X1 Mult.
  * Gains X0.23 Mult for each Enhanced card in the full deck.
* Added Marked Deck.

  * Starts at X1 Mult.
  * Gains X0.23 Mult for each card with a Seal in the full deck.
* Added Printed Deck.

  * Starts at X1 Mult.
  * Gains X0.23 Mult for each card with an Edition in the full deck.
* Added Patron's Aura.

  * Starts at X1 Mult.
  * Gains X0.5 Mult for every Voucher redeemed during the current run.
  * Correctly counts Vouchers redeemed before Patron's Aura was obtained.
* Added Consumption.

  * Starts at X1 Mult.
  * Permanently gains X0.17 Mult whenever a Consumable is used.
  * Blueprint copies the payout without duplicating the stored gain.

### Deck and Sleeve Changes

Updated Coral Deck.

* Coral Deck now also starts with 2 Judgement cards.

Updated Acid Deck and Acid Sleeve.

* Oxidation no longer attempts to trigger after every played hand and every discard.
* Oxidation now triggers only on the first played hand and the first discard of each round.
* The played-hand and discard triggers are tracked separately, allowing at most one trigger of each type per round.
* CardSleeves descriptions were updated to match the new behavior.

### Existing Joker Changes

Updated Fifth Mime.

* Reworked the effect.
* Each played or held 5 now gives +50 Chips.
* Removed the previous Consumable-count scaling effect.

Updated Mime of Aces.

* Reworked the effect.
* Each played or held Ace now gives +5 Mult.
* Removed the previous Straight / held-Ace / Strength-generation effect.
* Cost reduced from $7 to $5.

Updated Baron Mime.

* Now starts at +1 Mult.
* Its stored Mult can no longer fall below +1.

Updated Curator Violet.

* Its total multiplier now has a minimum of X1.5.

Updated Emerald Mime.

* Rarity changed from Rare to Uncommon.
* Cost reduced from $12 to $8.

Updated Mime Gambler.

* Still creates a Standard Tag every 3 shop Rerolls.
* Now also creates The Hanged Man when there is Consumable room.

Updated Mime Agony.

* Added a new end-of-round equality bonus.
* If remaining Hands, remaining Discards, and the last digit of money are equal, may create a Luchador if there is room.
* The original Joker and each Blueprint source can resolve their own Luchador creation.
* Existing scoring and growth / decay behavior is preserved.

Updated Jester Mime.

* Still creates The Soul after 21 shop Rerolls.
* Now also has a 25% chance to create an Abyssal Tag.

Updated Uncommon Mime.

* Tag reward changed to 80% Uncommon Tag / 20% Abyssal Tag.

Updated Rare Mime.

* Tag reward changed to 75% Rare Tag / 25% Abyssal Tag.

Updated Spectral Mime.

* Tag reward changed to 55% Ethereal Tag / 45% Abyssal Tag.

Updated Spectral Shard.

* Corrected displayed variables and text for its negative-to-positive money range.

Updated Albert Mimestein.

* Improved scoring-value detection when face-down-card situations hide or temporarily zero normal HUD hand values.
* Uses live scoring Chips and scoring-hand fallbacks when needed.

### Shift Rerolls

Expanded Shift Reroll economy and shop compatibility.

* Added a configurable price increase per Shift Reroll.

  * Range: $1 to $10.
  * Default: $4.
  * The first Shift Reroll remains free.
  * With the default setting, costs progress as Free -> $4 -> $8 -> $12 and so on.
* The selected price increase is locked in when a new run starts.
* Improved shop-row replacement.

  * Unsupported or empty shop slots now fall back to normal shop-card generation.
  * Partially unsupported shop rows can still be shifted.
  * Shift cost and usage statistics are applied only after a successful row replacement.
* Added selected-card preview to the Shift Reroll List.

  * List rows can be clicked or confirmed to preview their card.
  * Added safer preview failure handling.
* Improved controller and gamepad navigation for the Shift Reroll List.
* Added localization for the new Shift Reroll economy and behavior settings.

### Blueprint and Trigger Fixes

Fixed Monochrome Mime with Blueprint and other copying effects.

* Blueprint now correctly copies Monochrome Mime's response to a successfully triggered Tag.
* Duplicate-trigger protection now works without depending on the copying Joker having an `ability.extra` table.

Fixed Livia Mime and Juliette Mime.

* Their equality condition now compares only remaining Hands and remaining Discards.
* The last digit of money is no longer part of their condition.
* Mime Agony and Double Act still use the three-way Hands = Discards = money-digit condition.
* Mireille Mime still uses Hands = money-digit.

Fixed Vivienne Mime.

* Base chance changed from 1 in 3 to 1 in 4.
* Gameplay, localization variables, and JokerDisplay now agree.

Improved new Tag-creation feedback.

* New 1.13 Tag creators now use ordered popup, juice, Tag creation, and sound events.
* Katarina Mime now shows one complete feedback sequence for each Tag actually created.
* New Orbital Tag effects no longer visually overlap their hand-level messages.

Improved XMult gain feedback.

* Consumption now shows the exact amount gained instead of the new total XMult.
* Charm Collector and Favorite Performance now show their XMult gain amount in Attention colour.

### JokerDisplay

Added JokerDisplay support for all 31 new Jokers.

* Added displays for Double Act and all 5 transformation Jokers.
* Added equality-condition displays for Juliette Mime, Livia Mime, Mireille Mime, and Double Act.
* Added random Tag chance displays for all new Tag Mimes.
* Added poker-hand and Orbital Tag displays for the new hand-progression Mimes.
* Added dynamic deck-scaling displays for Altered Deck, Marked Deck, Printed Deck, Patron's Aura, and Consumption.
* Updated Vivienne Mime to show the correct 1 in 4 chance.
* Livia Mime and Juliette Mime now display Hands = Discards without a money-digit check.

### Visuals and Feedback

Improved transformation presentation.

* Double Act, Casting Call, Outtake, Cue Card, Receipt, and Stage Prop now use a full flip-transform-reveal sequence.
* Added protection against duplicate transformation queues while an animation is already in progress.

Improved Tag presentation.

* New random Tag creators now follow Woman Mime-style event timing and sound feedback.
* Multi-Tag creation is presented one Tag at a time.
* Orbital Tag creation is queued after related hand-level feedback.

Improved cumulative XMult presentation.

* XMult growth popups now show the amount gained rather than an ambiguous total where appropriate.
* Gain values use Attention colour for clearer distinction from scoring payouts.

### Localization

Fully updated all 15 supported localization files for 1.13.0 content.

* English
* Russian
* German
* French
* Italian
* Spanish
* Latin American Spanish
* Brazilian Portuguese
* Polish
* Dutch
* Indonesian
* Japanese
* Korean
* Simplified Chinese
* Traditional Chinese

Added localization for:

* All 31 new Jokers.
* New Shift Reroll economy settings and preview behavior.
* New transformation, Tag, Orbital Tag, playing-card creation, and Double Act status messages.
* Updated Acid Deck and Acid Sleeve behavior.

Improved existing localization.

* Added the inactive `(Before Gold Cards)` timing note to Double Act.
* Updated Livia Mime and Juliette Mime descriptions to match their Hands = Discards condition.
* Corrected Russian wording and typo fixes, including Baron Mime's Mult text.
* Preserved the finalized English and Russian wording except where a real gameplay or display fix required a change.

### Assets

Expanded and validated 1x / 2x asset support for the new content.

* Added artwork for all new 1.13 Jokers.
* Added Mime Aura assets.
* Updated Joker, Deck, and Sleeve atlases where required by the new content.
* Preserved paired 1x / 2x dimensions and valid atlas coordinates.

### Fixes / Polish

* Fixed Blueprint copying for Monochrome Mime's Tag-trigger effect.
* Fixed Double Act family transformation timing and visual sequencing.
* Fixed duplicate or misleading popups for new Tag creators.
* Fixed Katarina Mime multi-Tag feedback.
* Fixed new Orbital Tag effects visually overlapping hand-level feedback.
* Fixed incremental XMult gain popups for cumulative XMult Jokers.
* Fixed Vivienne Mime's chance mismatch.
* Fixed Livia Mime and Juliette Mime equality logic and displays.
* Improved safe handling of delayed events and copying sources.
* Improved shop-row fallbacks and preview safety for Shift Rerolls.

### Notes

* This update adds 31 new Jokers.
* No existing Joker, deck, sleeve, Consumable, Tag, or mode was removed.
* The update focuses on Double Act transformations, Tag generation, poker-hand progression, deck-based XMult scaling, Shift Reroll expansion, Blueprint correctness, and release polish.
* Hidden Space Joker synergies remain intentionally discoverable through play.


## 1.12.1 - 2026-06-28 - Hotfix of Planetarium Update

### Fixes

* Fixed Aria Mime's sprite position.

  * Aria Mime was incorrectly assigned to the same atlas position as another 1.12.0 Mime.
  * Aria Mime now uses the correct atlas coordinates.
  * This fixes Aria Mime displaying the wrong sprite in-game, in the collection, and in card previews.

### Notes

* This is a small hotfix for the 1.12.0 Mime expansion.
* No gameplay values were changed.
* No new Jokers, decks, sleeves, consumables, or mechanics were added in this patch.


## 1.12.0 - 2026-06-28 - Planetarium Update

### New Jokers

Added 10 new Mimes focused on poker-hand leveling and reroll-based progression.

#### Space Joker Admirers

Added 9 fixed-hand Mimes.

* Added Aria Mime.

  * After each shop reroll, has a chance to level up High Card.
  * Has a hidden Space Joker synergy.
* Added Bianca Mime.

  * After each shop reroll, has a chance to level up Pair.
  * Has a hidden Space Joker synergy.
* Added Celeste Mime.

  * After each shop reroll, has a chance to level up Two Pair.
  * Has a hidden Space Joker synergy.
* Added Dahlia Mime.

  * After each shop reroll, has a chance to level up Three of a Kind.
  * Has a hidden Space Joker synergy.
* Added Elise Mime.

  * After each shop reroll, has a chance to level up Straight.
  * Has a hidden Space Joker synergy.
* Added Fiona Mime.

  * After each shop reroll, has a chance to level up Flush.
  * Has a hidden Space Joker synergy.
* Added Giselle Mime.

  * After each shop reroll, has a chance to level up Full House.
  * Has a hidden Space Joker synergy.
* Added Helena Mime.

  * After each shop reroll, has a chance to level up Four of a Kind.
  * Has a hidden Space Joker synergy.
* Added Isolde Mime.

  * After each shop reroll, has a chance to level up Straight Flush.
  * Has a hidden Space Joker synergy.

When Space Joker is present, these Mimes may create an Orbital Tag for their assigned poker hand.

#### Random Hand Level Mime

Added Amelia Mime.

* After each shop reroll, levels up a random visible poker hand.
* Blueprint compatible.
* Does not use the hidden Space Joker Orbital Tag synergy.

### New Decks

Added Coral Deck.

* After each defeated Boss Blind, invokes Coral Bloom.
* Coral Bloom creates a random Tag.
* Boss Tag is excluded from the random Tag pool.

Added Acid Deck.

* Starts with 2 Judgement cards.
* After each played hand or discard, invokes Oxidation.
* Oxidation attempts to destroy a random valid Joker, playing card, or Consumable.
* Eternal Jokers resist Oxidation.
* Negative cards are not protected from Oxidation.

### CardSleeves Compatibility

Added CardSleeves support for Pantomime Paradox decks.

* Added Chevron Sleeve.
* Added Pale Sleeve.
* Added Unbearable Sleeve.
* Added Coral Sleeve.
* Added Acid Sleeve.

Added special deck + sleeve combo behavior.

* Chevron Deck + Chevron Sleeve starts with Ancient Enlightenment instead of duplicating the normal Chevron setup.
* Pale Deck + Pale Sleeve starts with Vouch Coup.
* Unbearable Deck + Unbearable Sleeve starts with Negative Wraith and Negative Judgement.
* Unbearable Deck + Unbearable Sleeve can secretly increase the required winning Ante on shop reroll.
* Coral Deck + Coral Sleeve invokes Coral Bloom after defeated Small or Big Blinds instead of only Boss Blinds.
* Acid Deck + Acid Sleeve creates a Negative Judgement after each defeated Boss Blind.

### New Effects

Added Oxidation.

* Used by Acid Deck and Acid Sleeve.
* Can target Jokers, playing cards, and Consumables.
* Eternal Jokers resist the effect.
* The effect now waits until after hand scoring before resolving, so it no longer visually interrupts scoring effects such as Press.

Added Coral Bloom.

* Used by Coral Deck and Coral Sleeve.
* Creates a random Tag.
* Boss Tag is excluded.

### Joker Changes

Updated Queen Mime.

* Queen Mime now checks for Face cards instead of only Queens.
* Pareidolia synergy is supported.
* A numeric Straight with Pareidolia can trigger Queen Mime.
* Debuffed cards and Stone Cards still break the condition.

Updated Nebula Mime.

* Rarity changed from Common to Uncommon.
* Astral Queen synergy list now includes the new Space Joker Admirer Mimes.

Updated Wizard Mime.

* Rarity changed from Common to Uncommon.

Updated Stella Mime, Luna Mime, Comet Countess, Falling Asteroid, Final Lesson Lady, Monochrome Mime, and the new hand-level Mimes.

* Level-up messages now show the specific poker hand that was leveled up.
* Blueprint-compatible cards now attach the message to the Blueprint copy when appropriate.
* Hand-level effects now share safer helper logic.

### Tag Fixes

Fixed duplicate tag-trigger handling.

* Removed redundant manual tag-trigger dispatch from custom Tags.
* Abyssal Tag no longer causes duplicate tag-trigger reactions.
* Masked Mega Buffoon Pack Tag no longer causes duplicate tag-trigger reactions.
* Charm Collector now ignores duplicate trigger reports from the same Tag.
* Monochrome Mime now ignores duplicate trigger reports from the same Tag.

### JokerDisplay

Added JokerDisplay support for the new hand-level Mimes.

* Added display entries for all 9 fixed-hand Mimes.
* Added display entry for Amelia Mime.
* Added compact chance display for fixed-hand Mimes.
* Added poker-hand reminder text for each fixed-hand Mime.
* Hidden Space Joker Orbital Tag synergy is intentionally not shown in JokerDisplay.

Improved existing JokerDisplay definitions.

* Fixed Tenth Mime display counting.
* Tenth Mime now correctly counts valid held non-Face cards.
* Ace is now handled correctly in number-or-Ace helper logic.
* Fixed Tenth Mime fallback percentage.
* Fixed Jack Mime fallback percentage.
* Updated Queen Mime display to match its Pareidolia-compatible Face-card logic.
* Corrected several fallback values used by display previews.

### Localization

Fully updated supported localization files for 1.12.0 content.

* English
* Russian
* German
* French
* Italian
* Spanish
* Latin American Spanish
* Brazilian Portuguese
* Polish
* Dutch
* Indonesian
* Japanese
* Korean
* Simplified Chinese
* Traditional Chinese

Added localization for:

* New decks.
* New Jokers.
* CardSleeves descriptions.
* Oxidation.
* Coral Bloom.
* Acid Deck and Coral Deck messages.
* Space Joker Orbital Tag messages.
* Unbearable Deck + Unbearable Sleeve secret messages.
* Updated Queen Mime Face-card text.

### Fixes / Polish

* Fixed Acid Deck and Acid Sleeve timing so Oxidation resolves after hand scoring.
* Fixed poker-hand level-up messages that previously displayed only a generic Level Up message.
* Fixed CardSleeves localization structure.
* Fixed localization syntax issues across non-English localization files.
* Fixed missing localization keys for new 1.12.0 content.
* Fixed Russian localization wording and structure for 1.12.0.
* Fixed CardSleeves fallback behavior for missing or alternate sleeve text.
* Improved safety around hidden effects, delayed messages, and duplicate trigger contexts.

### Notes

* This update focuses on poker-hand progression, Planetarium-style synergies, CardSleeves support, new deck mechanics, localization completion, and stability polish.
* The hidden Space Joker synergy is intentionally discoverable through play rather than fully exposed in descriptions.


## 1.11.1 - 2026-06-21 - Stability Hotfix

### Compatibility Fixes

* Updated Unbearable Deck behavior in Multiplayer / Experimental Multiplayer runs.

  * In single-player runs, skipping a Blind still increases the required score as before.
  * In Multiplayer / Experimental Multiplayer runs, skipping a Blind no longer increases the required score.
  * Instead, Unbearable Deck now removes money equal to the current `current_money_delta` value.
  * This Multiplayer skip penalty does not change `current_money_bonus`.
  * This Multiplayer skip penalty does not advance or modify the boss money-penalty ladder.

### Firstlastro Fixes

* Improved Firstlastro swap timing.

  * Overflow checks now resolve one card at a time.
  * Each Joker / Consumable overflow check now waits at least 0.5 seconds before the next check.
  * This makes Eternal, Negative, and Removed results easier to read during the swap sequence.
* Updated the Firstlastro swap start message.

  * The main swap message is now displayed on the screen instead of being attached to the first Joker.
  * The message now uses the same general screen-style presentation as Unbearable Deck messages.
* Preserved Firstlastro trigger rules.

  * Firstlastro still triggers only from the first vanilla shop reroll in each shop.
  * Shift Rerolls still do not trigger Firstlastro.
  * Free vanilla rerolls can still trigger Firstlastro.

### Asteroid Joker Balance / Clarity

* Updated Falling Asteroid and Prismatic Asteroid upgrade counting.

  * Asteroids now count Enhancements, Seals, and Editions as separate upgrade components.
  * Each component contributes +1 to the upgrade count.
  * Example: a Bonus Card with a Blue Seal now counts as 2 upgrade components.
  * Example: an unmodified card, a Gold Card, and a Bonus Card with a Blue Seal count as 3 total upgrade components.
* Updated JokerDisplay support for the new Asteroid counting logic.

  * Display values now match the real in-game calculation.
  * The display no longer uses the older enhancement-only count.

### Config UI Polish

* Updated Sacrificetro and Firstlastro config-tab token behavior.

  * Restored the stable interactive boss-token style behavior for the mode icons.
  * Preserved sharper pixel-art icon rendering.
  * Preserved tooltip / hover support for the mode icons.
* Kept the dedicated config tabs for Sacrificetro and Firstlastro.

### Notes

* This is a stability and behavior-correction patch for the 1.11.0 Biblical Modes Update.
* No new Jokers were added in this patch.
* No new modes were added in this patch.


## 1.11.0 - 2026-06-16 - Biblical Modes Update

### New Optional Mode: Sacrificetro

Integrated the former standalone Sacrificelatro concept into Pantomime Paradox as a new optional config-only mode.

* Added Sacrificetro as a disabled-by-default run modifier.
* Sacrificetro is controlled only from the mod config tab.
* No New Run toggle is added for this mode.
* When enabled, Jokers and playing cards receive a Sacrifice sticker.
* At the end of each won round, eligible Sacrifice-stickered cards may be destroyed.
* Default destruction chance is 1 in 3.
* Added config options for:
  * Enabling Sacrificetro.
  * Affecting Jokers.
  * Affecting playing cards.
  * Adjusting the Sacrifice destruction odds.
* Eternal Jokers are protected from Sacrificetro destruction and show an Eternal message instead.
* Added legacy compatibility for the old `sac_sacrifice` sticker key.
* Added conflict protection against the old standalone Sacrificelatro / Sacrificetro mod IDs.

### New Optional Mode: Firstlastro

Added Firstlastro, a new optional mode inspired by Matthew 20:16.

* Added Firstlastro as a disabled-by-default run modifier.
* Firstlastro is controlled only from the mod config tab.
* No New Run toggle is added for this mode.
* The first vanilla shop reroll in each shop swaps the current Joker slot limit with the current Consumable slot limit.
* Shift Rerolls do not trigger Firstlastro.
* The mode triggers once per shop / blind.
* Reroll price does not matter: paid and free vanilla rerolls can both trigger the mode.
* After the slot swap, overflow cards are removed from left to right.
* Overflow removal checks the real current card count after every successful removal.
* Jokers are processed before Consumables.
* Eternal cards resist overflow removal and show an Eternal message.
* Negative cards resist overflow removal, show a Negative message, and use the Negative sound.
* Removed overflow cards show a Removed message and use a glass-breaking style destruction effect.

### Config UI

Added dedicated config tabs for the new modes.

* Added a Sacrificetro config tab.
* Added a Firstlastro config tab.
* Added large interactive boss-token style icons for both tabs.
* Added Biblical flavor text and tooltip lines for both modes.
* Fixed mode icon rendering to use sharper nearest-neighbor filtering.
* Rebuilt mode icons in strict 1x / 2x pixel-art sizes.

### Multiplayer / Compatibility

Improved safety around optional run modifiers.

* Sacrificetro settings can be synchronized through Multiplayer lobby config when available.
* Firstlastro remains tied to local vanilla shop reroll behavior.
* Shift Rerolls remain independent from Firstlastro triggers.
* Added safer config-only behavior so the new modes do not silently activate from the New Run screen.
* Added run-state snapshot behavior where needed so mode activation remains stable during a run.

### Localization

Added English and Russian localization for the new modes.

### Assets

Added new pixel-art assets.

* Added Sacrificetro boss-token icon.
* Added Firstlastro boss-token icon.
* Added Sacrifice sticker asset.
* Added 1x and 2x versions for all new mode assets.


## 1.10.0 - 2026-06-07 - Shift Rerolls Update

### New Feature: Shift Rerolls

Added **Shift Rerolls**, an optional local shop tool focused on controlled deck-building.

* Shift Rerolls can be enabled from the mod config.
* When enabled, a draggable **Shift Rerolls** panel appears in the shop.
* The panel allows shifting the current shop row forward or backward through a seeded list of registered shop items.
* Shift Rerolls can transform shop cards between supported Jokers and Consumables.
* The first Shift Reroll in a run costs **$0**.
* Each next Shift Reroll in the same run costs **+$1**.
* Shift Reroll cost is tracked per run.
* Shift Rerolls are local-only and are not synchronized in Multiplayer.

### Shift Reroll List

Added a dedicated Shift Reroll list overlay.

* The list shows all currently registered supported shop items.
* The list order can be seeded per run.
* The same run seed gives the same Shift Reroll order.
* Added filters for:

  * All items
  * Jokers
  * Consumables
  * Tarot cards
  * Planet cards
  * Spectral cards
* Added shop focus navigation for quickly jumping to the current shop cards inside the list.
* Added support for configurable list density:

  * 5 to 18 items per page.
  * Default: 8 items per page.
* Added an optional technical key column.

  * Default: hidden.
  * When disabled, item names get more space in the list.
* Added compact scaling for dense list pages.

### Shift Rerolls Config

Added a new **Shift Rerolls** config tab.

* Added toggle for enabling Shift Rerolls.
* Added toggle for seeding the list by run seed.
* Added toggle for triggering shop reroll effects.
* Added toggle for wrapping the list.
* Added configurable item count per list page.
* Added toggle for showing item keys.
* Added Reset Panel Position button.
* Removed the config-side Open Shift List button to avoid menu overlay issues.

### UI / UX

Improved Shift Rerolls panel behavior.

* The shop panel can now be dragged by its title area.
* The panel position is remembered for the current run.
* The default panel position now appears near the shop row instead of the upper-left area.
* The panel remains usable after leaving and re-entering the shop.
* Improved button behavior for `-1`, `List`, and `+1`.
* Improved list layout readability with and without item keys.
* Improved current-shop markers inside the list.

### Multiplayer Compatibility

Added basic compatibility support for **Multiplayer Experimental 0.7**.

* Added a dedicated Experimental Multiplayer compatibility layer.
* Experimental MP is detected even when its runtime finishes loading after Pantomime Paradox.
* Host-selected Pantomime Paradox run modifiers are treated as authoritative in Experimental Multiplayer lobbies.
* Task Mode, Hard Mode, and Impossible Mode settings can be synchronized from host to guest.
* In Multiplayer, Task Mode is forced to the Every Ante variant.
* In Multiplayer, Task Mode failures continue to use the money penalty behavior instead of run defeat.
* Existing standard Multiplayer compatibility remains preserved.
* The old CO-OP addon was not changed.

### Localization

Fully updated supported localization files for 1.10.0 content.

* English
* Russian
* German
* French
* Italian
* Spanish
* Latin American Spanish
* Brazilian Portuguese
* Polish
* Dutch
* Indonesian
* Japanese
* Korean
* Simplified Chinese
* Traditional Chinese

### Fixes / Polish

* Fixed Shift Rerolls shop panel interaction.
* Fixed Shift Rerolls panel position persistence during a run.
* Fixed Shift Reroll list navigation around current shop cards.
* Fixed Shift Reroll list readability for dense pages.
* Fixed localization structure issues in affected localization files.
* Preserved Chevron Deck shop behavior when Shift Rerolls are used.
* Cleaned up Shift Rerolls config layout.
* Cleaned up Shift Rerolls dictionary strings.


## 1.9.1 - 2026-05-31 - Visual Polish and Balance Hotfix

### Balance Changes

* Updated Abyssal Tag odds.

  * Negative Soul chance reduced from 30% to 15%.
  * Negative Hydro chance increased from 70% to 85%.

### Joker Changes

* Updated Mime Alchemist.

  * When the most played poker hand is discarded, Mime Alchemist now gives Magical edition to up to 3 random held cards without an edition.
  * If there are no valid held-card targets, the secret Creatrix effect triggers instead.
  * Creatrix adds a random Tag.
  * Boss Tag is excluded from the random Tag pool.
* Updated Wizard Mime.

  * Wizard Mime now adds a random Tag when its effect triggers.
  * The Tag is added even if there is no room to create the Potion card.
  * Potion creation still requires room.
  * Boss Tag is excluded from the random Tag pool.

### Fixes

* Fixed misleading scoring visuals for Stella Mime.

  * Stella Mime now levels up a random poker hand after the played hand is scored.
  * This prevents confusing intermediate Chips / Mult preview values during scoring.
* Improved level-up effect messaging.

  * Stella Mime now reports the specific poker hand that was leveled up.
  * The effect no longer appears as a misleading scoring-row bonus.
* Fixed Wizard Mime behavior when consumable slots are full.

  * The random Tag is no longer blocked by lack of room for Potion.

### JokerDisplay

* Updated Mime Alchemist display.

  * Display now shows whether the next trigger will give Magical editions or fall back to a Tag.
  * Magical preview now supports x1, x2, and x3 target counts.
* Updated Wizard Mime display.

  * Display now reflects the Potion + Tag effect more clearly.
  * The Tag portion is not tied to consumable slot availability.
* Updated Stella Mime display and messaging to better match its post-scoring level-up timing.

### Art / Visual Polish

* Replaced several Joker sprites with cleaner, more readable pixel-art versions.

  * Chrome Plate
  * Adamant Core
  * High Rank Sign
  * Broken Double Six
  * Falling Asteroid
  * Prismatic Asteroid
* Improved small-size readability for the updated sprites.
* Reduced noisy texture detail in favor of flatter, clearer Art Deco-style shapes.

### Localization

* Updated affected localization text for Stella Mime.
* Updated affected localization text for Mime Alchemist.
* Updated affected localization text for Wizard Mime.
* Updated Abyssal Tag odds text to match the new 85% / 15% split.
* Added / updated Creatrix messaging for Mime Alchemist's secret fallback effect.
* Cleaned up wording so the descriptions better match real trigger timing and slot requirements.

### Notes

* This patch focuses on post-1.9.0 cleanup, visual clarity, and behavior polish.
* No new Jokers were added in this patch.
* The main gameplay changes are the Mime Alchemist rework, Wizard Mime Tag behavior, Stella Mime scoring-visual fix, and Abyssal Tag odds adjustment.

## 1.9.0 - 2026-05-26 - Astral Update

### New Jokers

Added 5 new Jokers focused on poker hand leveling, Tags, rerolls, and cosmic scaling.

#### Poker Hand Level Jokers

  * Added Stella Mime

    * After each played hand, levels up a random visible poker hand.
    * Blueprint compatible.
  * Added Luna Mime

    * After each discard, levels up a random visible poker hand.
    * Blueprint compatible.
  * Added Comet Countess

    * Has a chance to level up a random visible poker hand for each discarded card.
    * Also checks sold Jokers and sold Consumables.
    * Blueprint compatible.
  * Added Orbit Duchess

    * Before each played hand is scored, has a chance to create a random Tag.
    * The chance is based on the current remaining Hands and Discards.
    * Blueprint compatible.

#### Reroll Joker

  * Added Invisible Mime

    * Has a chance to gain Charge on shop reroll.
    * When sold with enough Charges, duplicates the leftmost non-Invisible Mime Joker.
    * Higher Charge counts can grant hidden bonus rewards.
    * Not Blueprint compatible.

### New Tag

  * Added Abyssal Tag

    * Creates a Negative Hydro or Negative Soul card.
    * Uses a 70% / 30% split between Hydro and Soul.
    * Appears as a rare Tag starting from Ante 2.
    * Added Abyssal Tag to supported random Tag pools.

### Reworks / Changes

  * Reworked Nebula Mime.

    * Nebula Mime now gains its bonus from both played poker hands and discarded poker hands.
    * Played hand scaling now happens before the hand's own scoring payout.
    * Its scaling is now based on the poker hand level multiplied by Astral Queen.
    * Astral Queen counts:
      * Planet cards in Consumable slots.
      * Listed cosmic Jokers.
      * Listed bought Vouchers.
    * Added the new cosmic Jokers to Nebula Mime's Astral Queen synergy list.
    * Blueprint copies only the current payout and does not increase Nebula Mime's stored bonus.
  * Updated Mimetracte.

    * Its final-hand held-card bonus now gives +45% of current Chips instead of a flat +45 Chips.
  * Updated Tag Repertoire.

    * It now creates 1 to 3 random Tags at end of round.
    * Boss Tag remains excluded.
    * Added sound feedback when Tags are created.
  * Updated Monochrome Mime.

    * Rarity changed from Common to Uncommon.

### JokerDisplay

  * Added JokerDisplay support for all new 1.9.0 Jokers:
    * Stella Mime
    * Luna Mime
    * Comet Countess
    * Orbit Duchess
    * Invisible Mime
  * Updated new Joker displays to use compact vanilla-style formatting.
  * Chance displays now use concise green formatting such as `(1 in 6)`.
  * Invisible Mime display now shows its current Charge progress and reroll chance.

### Localization

  * Updated English and Russian localization for all new 1.9.0 content.
  * Updated existing supported localizations for 1.9.0 content:
    * German
    * Spanish
    * Latin American Spanish
    * French
    * Italian
    * Brazilian Portuguese
  * Added / completed additional supported localization files:
    * Dutch
    * Polish
    * Indonesian
    * Japanese
    * Korean
    * Simplified Chinese
    * Traditional Chinese

### Fixes / Polish

  * Fixed Masked Mega Buffoon Pack Tag queue behavior.

    * It now resolves in the correct Tag queue order.
    * It no longer waits incorrectly until Blind selection when created from other sources.
    * It no longer risks blocking the game with a stuck event.
  * Fixed Abyssal Tag queue behavior.

    * It now resolves correctly with other queued Tags.
    * It no longer blocks subsequent Tag effects.
  * Improved random Tag behavior for Sigma Mime and related Tag sources.
  * Cleaned up affected tooltip descriptions and supporting dictionary strings.

## 1.8.2 - 2026-05-23 - Localization and Stability Patch

### Localization

  * Added German localization.
  * Added French localization.
  * Added Spanish localization for Spain.
  * Added Spanish localization for Latin America.
  * Added Brazilian Portuguese localization.
  * Added Italian localization.
  * Synchronized the new localization files with the current English text structure.
  * Preserved all Balatro/SMODS formatting tags, variables, tooltip references, and placeholders across the new localization files.

### Fixes

  * Fixed Favorite Performance behavior.
    * It now gives its current XMult bonus on any played hand.
    * Its bonus now increases only when the played hand is the most played poker hand this run.
    * Blueprint effects still copy only the current XMult bonus without increasing it.

  * Fixed Masked Mega Buffoon Pack Tag context handling.
    * The Tag now correctly reports a successful Tag trigger.
    * Charm Collector now correctly detects this custom Tag when it is used.

  * Fixed Chevron Deck shop behavior after buying Overstock or Overstock Plus.
    * Newly added shop slots now correctly generate shop card UI.
    * Cards created in the new slot now correctly show price and Buy / Buy and Use buttons.

  * Fixed Monochrome Mime trigger coverage.
    * It now also works when a Booster Pack is skipped.
    * Existing triggers for Booster Pack opening, Voucher purchase, and Tag use are preserved.

### Balance Changes

  * Mime-Polis is now a Common Joker.

### Notes

  * This patch focuses on localization coverage, shop UI stability, and several post-1.8.0 behavior fixes.
  * No new Jokers were added in this patch.

## 1.8.1 - 2026-05-18 - Balance and Fix patch

### Balance Changes
- **Baron Mime** rarity changed from Rare to Uncommon.
- **Second Mime** rarity changed from Uncommon to Common.
- **Eighth Mime** rarity changed from Uncommon to Common.
- **Nebula Mime** rarity changed from Rare to Common.
- **Polished Payroll** rarity changed from Uncommon to Common.

### Reworks / Changes
- Reworked **Curator Violet**.
  - Curator Violet now follows an Idol-style selected card.
  - Each held copy of the selected card gives XMult when scored.
  - The XMult bonus scales from the number of selected-card copies in the full deck.
  - **Showman** now increases Curator Violet's per-copy scaling bonus.
  - Updated **Curator Violet** JokerDisplay support to show the real total XMult that will be applied.

- Improved **Opening Gesture Mime**.
  - It now gives Chips to every scoring card in the played hand.
  - The first card held in hand still keeps its Chips bonus.
  - Updated JokerDisplay support to better reflect the expanded effect.

- Improved **Mime Illusionist**.
  - If the second-to-last Joker is Common, it can still transform into an Uncommon Joker.
  - If the second-to-last Joker is Uncommon, it can still transform into a Rare Joker.
  - If the second-to-last Joker is already Rare, it now transforms into another random Rare Joker.
  - Duplicate Mime Illusionist effects remain non-multiplicative.

- Improved **Sapphire Mime**.
  - It can now create either **Immolate** or **Hydro** at the start of round.
  - The selection is split between both Spectral cards.

- Improved **Glass Mime**.
  - The created Glass playing card now always receives either a random Seal or a random Edition.

### Boss Blind Behavior
- Updated **Eighth Mime** Boss Blind behavior.
  - Eighth Mime is no longer fully inactive on Boss Blinds.
  - On Boss Blinds, only the rank/suit transformation is disabled.
  - Edition, Seal, and Enhancement transformations can still trigger on Boss Blinds.

### JokerDisplay
- Updated **Curator Violet** display.
  - Main display now shows the total XMult that will be applied for the current held target cards.
  - Reminder text now shows the current Idol-style selected card.
- Updated **Opening Gesture Mime** display.
  - Display now reflects its scoring-card and first-held-card Chips bonus more clearly.

### Fixes / Polish
- Updated affected English and Russian localization text.
- Cleaned up several tooltip descriptions to better match the new 1.8.1 behavior.
- Preserved Blueprint compatibility behavior for the adjusted creation and scoring effects.

## 1.8.0 - 2026-05-09 - Major Update

### New Jokers

Added a new wave of Jokers focused on poker hand history, Booster Pack interactions, Tags, Enhanced Cards, and rank-based builds.

#### Poker Hand Jokers

- Added **Last Curtain Lady**
  - On your last discard of round, earns money equal to the number of times the discarded poker hand was played this run.

- Added **Opening Gesture Mime**
  - The first card held in hand and the first scoring card each give Chips equivalent to the number of times the played poker hand was played this run.

- Added **Final Lesson Lady**
  - At end of round, levels up a random visible poker hand.

- Added **Favorite Performance**
  - If played hand is your most played poker hand, gains XMult per level of that hand.
  - Blueprint copies only the current XMult bonus.

- Added **Collection Mime**
  - When any poker hand is played, gains Chips equivalent to the number of times that hand was played this run.
  - Blueprint copies only the current Chips bonus.

#### Pack, Tag, and Voucher Jokers

- Added **Courier Mime**
  - On your last discard of round, creates a random Tarot, Planet, or Spectral card.
  - Must have room.

- Added **Monochrome Mime**
  - When a Booster Pack is opened, a Voucher is bought, or a Tag is used, levels up a random visible poker hand.

- Added **Broken Double Six**
  - After skipping 6 Booster Packs, turns into Oops! All 6s.

- Added **Charm Collector**
  - When any Tag is used, gains XMult.
  - Blueprint copies only the current XMult bonus.

#### Economy and Condition Jokers

- Added **Bronze Scratch Ticket**
  - Each discarded card has a chance to give money.

- Added **High Rank Sign**
  - If played poker hand level is higher than current Ante, destroys a random card held in hand after scoring and gives money.

- Added **Polished Payroll**
  - If all scoring cards in played poker hand are Enhanced Cards, gives money.

#### Enhanced Card Jokers

- Added **Chrome Plate**
  - Enhanced cards held in hand or played and scored give Chips.

- Added **Adamant Core**
  - Enhanced cards held in hand or played and scored give Mult.

- Added **Prismatic Asteroid**
  - If played hand contains cards with enough different Enhanced types, levels up the played poker hand.
  - Checks the full played hand, including non-scoring cards.

- Added **Falling Asteroid**
  - If discard contains cards with enough different Enhanced types, levels up the discarded poker hand.

#### Rank Retrigger Jokers

Added a new rank-based retrigger cycle. These Jokers retrigger all played and held cards of a specific rank one more time.

- Added **Deuce Signal**
- Added **Trey Signal**
- Added **Four Signal**
- Added **Five Signal**
- Added **Six Signal**
- Added **Seven Signal**
- Added **Eight Signal**
- Added **Nine Signal**
- Added **Ten Signal**
- Added **Ace Signal**

Added three face-card rank retrigger Mimes:

- Added **Jack of Mimes**
- Added **Queen of Mimes**
- Added **King of Mimes**

### JokerDisplay

Added JokerDisplay support for all new 1.8.0 Jokers.

Improved JokerDisplay styling across many existing Jokers:

- Updated chance text formatting to better match vanilla JokerDisplay style.
- Reduced overly long display strings.
- Improved reminder text formatting.
- Fixed several spacing issues.
- Fixed color styling for selected symbols and keywords.
- Updated rank retrigger Joker displays to match the existing Mime of Diamonds style.

Specific JokerDisplay fixes:

- **Curator Violet**
  - Main display now shows the total current bonus.
  - Multiplier breakdown was moved to the extra line.

- **Lab Assistant Mime**
  - Fixed slash formatting in Shard/Crystals display.

- **Sixth Mime**
  - Main display now uses a cleaner “Creates card” style.

- **Ruby Mime**, **Lapis Mime**, **Amber Mime**, **Amethyst Mime**
  - Removed extra spacing in main display strings.

- **Nebula Mime**
  - Fixed color styling on the final display line.

- **Eighth Mime**
  - Removed unnecessary spaces around slash-separated options.

- **Mime Agony**
  - Fixed color styling for + and % symbols.

- **Return Package**
  - Fixed money preview calculation for the current discard.

- **Chrome Plate** and **Adamant Core**
  - Main display now shows the calculated total bonus instead of a formula-style line.
  - Enhanced reminder text now uses the correct attention color.

### Fixes

- Fixed Blueprint behavior for **Favorite Performance** and **Collection Mime**.
  - Blueprint now copies the stored bonus correctly without increasing it.

- Fixed Blueprint animation and message behavior for **Prismatic Asteroid**, **Falling Asteroid**, and **Monochrome Mime**.
  - These now follow the same visual pattern as Final Lesson Lady.

- Fixed Enhanced type detection for Asteroid Jokers.
  - Stone Cards are now correctly recognized.
  - Debuffed cards are ignored as ballast for Asteroid conditions.

- Fixed **Polished Payroll** condition.
  - It now checks only the scoring poker hand, not every played card.
  - Debuffed scoring cards fail the condition.

- Fixed **Monochrome Mime** trigger coverage.
  - It now works on Booster Pack opening, Voucher purchase, and Tag use.

- Fixed **High Rank Sign** timing.
  - It now destroys the held card after scoring, preventing held-card scoring conflicts.

- Fixed Wild Card handling for the previous Monochrome Mime design during development.

## 1.7.1 - 2026-04-22 - Multiplayer compatibility hotfix

### Fixes
- Fixed Multiplayer compatibility for Task Mode.
- Fixed Multiplayer compatibility for Hard Mode.
- Fixed Multiplayer compatibility for Impossible Mode.
- Fixed lobby synchronization for TDPP multiplayer modifiers.
- Fixed mode synchronization when creating, updating, and starting Multiplayer lobbies.
- Improved compatibility when using Pantomime Paradox together with the Multiplayer mod.

### Notes
- Multiplayer support for Task/Hard/Impossible modes now works correctly for host and guest.
- Sigma Mime can no longer appear with Eternal or Perishable stickers.

## 1.7.0 - 2026-04-21 - Major Update

### Added
- Added 4 new Vouchers:
  - **Foil Package**
  - **Collection Album**
  - **Voucher Ledger**
  - **Tag Repertoire**
- Added several new hidden Joker synergies.
- Added Stone Cards as valid targets for **Wild Marble**.

### Changed
- Reworked **Wild Marble** so its effect now also counts held **Stone Cards**.
- Rebalanced **Lady Mime** with a new hidden synergy.
- Rebalanced **Verda Mime** with a new hidden synergy.
- Rebalanced **Curator Violet** with a new hidden synergy.
- Rebalanced **Mime Agony** with a new hidden synergy.
- Updated multiple Joker descriptions and supporting localization text for 1.7.0 changes.
- Standardized many **JokerDisplay** entries to better match vanilla-style formatting and reminders.

### Fixed
- Fixed multiple **JokerDisplay** formatting inconsistencies.
- Fixed missing inactive-style reminder brackets on various Joker displays.
- Fixed spacing issues in several Joker displays (for example, values now display like `6x65%` instead of `6 x 65%`).
- Fixed **Wild Marble** display/support text so it correctly reflects Stone Card support.
- Fixed dynamic value presentation for several updated Jokers so their displayed values stay in sync with their current behavior.

## 1.6.2 - 2026-04-14 - Important Fix patch

### Balance Changes
- **Miner Mime** now retriggers played and held in hand **Stone** cards **2 additional times** instead of 1.
- Simplified the **Queen's Order** challenge:
  - Added **+2 Joker slots**
  - Added a starting **Pareidolia**
- Simplified the **Tired Rulers** challenge:
  - Added **+2 Joker slots**
  - Added a starting **Pareidolia**

### Fixes
- Reworked **Faded Seal** random bonus shift logic so its minimum and maximum roll bounds now correctly account for the current global normal probability.
- Fixed **Faded Seal** tooltip values so the displayed random range now matches the real in-game behavior.
- Improved **Faded Seal** localization text for better clarity and accuracy.

## 1.6.1 - 2026-04-12 - Important Fix + Balance patch

### Balance / Reworks
- **Nebula Mime** has been reworked to grant **+% of current Chips** instead of flat Chips.
- **Nebula Mime** now scales its bonus from the level of the discarded poker hand.

### Gameplay
- **Eighth Mime** has been significantly expanded.
- Instead of only turning a random held card into a **Wild 8**, it now has a chance to randomly modify **one** of several parameter groups on a held card:
  - **rank and suit** → **8 of Spades**
  - **Edition**
  - **Seal**
  - **Enhancement**
- The original trigger condition remains unchanged.

### Art / Visual Fixes
- Adjusted and polished several joker artworks.

### Localization
- Updated **English** localization for the changed jokers and improved wording in several affected lines.
- Updated **Russian** localization for the changed jokers and synchronized the new descriptions with gameplay behavior.
- Clarified tooltip wording around debuffed-card interactions where needed.

### Compatibility / UI
- Updated **JokerDisplay** support for **Nebula Mime** and **Eighth Mime**.
- Added JokerDisplay key updates for **Wild Marble** and **Prism of Edith**.

### Polish
- Improved consistency of tooltip phrasing for recently adjusted Mime jokers.
- Cleaned up release text for a more accurate and polished 1.6.1 patch.

## 1.6.0 - 2026-04-09 - Content Update

### Added
- Added 8 new Mime Jokers:
  - **Golden Judith** — Retriggers played and held Gold cards 1 additional time.
  - **Chrome Vera** — Retriggers played and held Steel cards 1 additional time.
  - **Crystal Iris** — Each held Glass card gives +25% of current Chips.
  - **Mosaic Flora** — Each held Bonus, Mult, or Wild card gives +25% of current Chips.
  - **Curator Violet** — Each Enhanced card in your full deck gives +1% of current Chips.
  - **Leading Lady** — The leftmost held card gives +25% of current Chips.
  - **Prism Edith** — Each held card with any Edition gives +25% of current Chips.
  - **Sigil Nora** — Each held card with any Seal gives +25% of current Chips.

- Added DisplayJoker support for all new Mime Jokers.

### Changed
- Simplified **Leading Lady**:
  - Removed hand-size scaling.
  - The effect now always grants a fixed +25% of current Chips to the leftmost held card.

### Notes
- This update expands the Mime roster with a new enhancement-focused set of Jokers built around Gold, Steel, Glass, Editions, Seals, and other enhanced card synergies.
- Multiplayer Task Mode note: Task Mode is currently not fully synchronized with the Multiplayer lobby/run state, so the automatic Multiplayer override to Every Ante may fail and a failed task may still behave like the Singleplayer version instead of using the intended Multiplayer money penalty. In practice, the current Multiplayer integration can fall back to the local Task Mode menu state instead of always reading a fully synchronized MP state, which is why behavior may differ between host and guest. As a temporary workaround, Task Mode can still be played in Multiplayer if the guest enables Task Mode in the Singleplayer menu before joining or starting the Multiplayer run; for the most consistent results, it is recommended that both players set it up beforehand and manually use the Every Ante variant when needed. This is a known compatibility limitation between Pantomime Paradox Task Mode and the current Multiplayer state-sync flow, and it does not affect normal Singleplayer Task Mode behavior.

## 1.5.7 - 2026-04-05 - Fix and Content Update

### Added
- Added **Florist Mime**
- Added **Nebula Mime**
- Added **JokerDisplay** support for **Florist Mime**
- Added **JokerDisplay** support for **Nebula Mime**

### Changed
- Reworked a large part of **JokerDisplay** support to reduce lag and microstutters
- Optimized display calculations by moving repeated hand / held-card / suit / enhancement checks into shared helpers
- Improved **JokerDisplay** stability when many Jokers are present at once
- Polished several display reminders and formatting details for better vanilla-style readability
- Updated **King Mime** display reminder formatting
- Improved handling of our custom **Magical** edition in Joker-related display text where applicable

### Fixed
- Fixed multiple **JokerDisplay** calculations that could return invalid values or `ERROR`
- Fixed heavy display calculations for several Mime Jokers that were repeatedly recalculating the same hand state
- Fixed missing reminder arrow on **King Mime**
- Fixed **JokerDisplay** crashes caused by the experimental global **Magical** edition display integration
- Fixed several custom display lines to better match the actual live effect of their Jokers

### Notes
- The new **JokerDisplay** optimization pass focused on performance and stability first
- The experimental global automatic display line for the custom **Magical** edition was rolled back for stability

## 1.5.6.1 - 2026-04-05 - Hotfix

### Fixed
- Restored the correct localization text for **Ninth Mime**
- Restored the correct localization text for **Wizard Mime**

### Compatibility
- Tightened optional mod detection for **JokerDisplay**
- Tightened optional mod detection for **Multiplayer**
- Optional compatibility branches now initialize only when their target mod is actually active

### Notes
- This patch does **not** resolve lag caused by **Multiplayer** remaining inside the `Mods` folder
- If you are not actively testing Multiplayer compatibility, it is recommended to keep the mod outside the `Mods` folder

## 1.5.6 - 2026-04-05 - Fix + Сompatibility patch

### Added
- Completed **JokerDisplay** support for the remaining **Pantomime Paradox** Jokers.
- Added a new **Config** toggle to enable or disable **Pantomime Paradox Joker Displays** when **JokerDisplay** is installed.
- Added conditional detection so the Joker Display toggle only appears if the **JokerDisplay** mod is present.

### Changed
- Standardized many Joker Display reminder lines to better match vanilla-style **JokerDisplay** formatting.
- Improved multiple display texts to be shorter, cleaner, and more readable during runs.
- Updated several reminder displays to use more consistent bracketed formatting and color usage.
- Refined odds display formatting to better match the expected vanilla-style presentation.
- Adjusted several display reminders and labels for clarity across the full Joker roster.

### Polish
- Improved coloring on multiple Joker Displays for better readability and consistency.
- Refined special reminder text formatting for several Jokers, including edition-based, spectral, and status-style reminders.
- Updated the **Fourth Dimension** display so **Wild 4** uses the proper spectral-style color treatment.
- Improved the **White Mime** display so **Negative** uses the correct negative-style color treatment.
- Cleaned up several displays by removing redundant reminder words such as extra “Again” text where unnecessary.

### Notes
- Changing the new **Joker Display** Config toggle currently requires a game restart to fully apply.
- No gameplay balance changes were made in this patch; this update focuses on **JokerDisplay completion, readability, and Config integration**.

## 1.5.5 - 2026-04-02 - Fix + Сompatibility patch

### Added
- Added a new **Jokers Buffs** config tab while keeping the original **Config** tab for main mod settings.
- Added the initial **compatibility framework** for external mod support.
- Added the first large wave of **JokerDisplay** support for TDPP jokers.
- Added the second wave (**2A**) of **JokerDisplay** support for additional medium-complexity jokers.
- Added the third wave (**2B**) of **JokerDisplay** support for more medium-complexity jokers.

### Changed
- Reorganized mod settings so core options remain in **Config**, while joker buff toggles are grouped under **Jokers Buffs**.
- Improved several **JokerDisplay** layouts to use more compact and readable reminder text.
- Adjusted **Blue Mime**, **Red Mime**, and **Gold Mime** displays to show the real total value they will grant for the currently evaluated hand instead of a static per-card value.
- Refined several order-dependent **JokerDisplay** entries to show clearer formulas/state info instead of misleading pseudo-exact totals.

### Fixed
- Fixed the config menu crash caused by returning the wrong structure from `config_tab`.
- Fixed empty red display blocks appearing on some `XMult` JokerDisplay entries.
- Fixed oversized or awkward multi-line display text for several jokers by shortening reminder strings.
- Fixed misleading display totals for some jokers whose effects depend on current hand state or scoring order.

### Compatibility
- Added groundwork for future **Multiplayer** compatibility auditing.
- Separated display-side compatibility logic from gameplay logic to reduce the risk of conflicts with other mods.

## 1.5.4 - 2026-04-02 - Fix patch

### Fixes

- Added improved compatibility with Balatro Multiplayer.
- Fixed TDPP multiplayer-specific mode behavior incorrectly affecting normal Single Run games.
- Fixed host-selected TDPP mode toggles not syncing correctly to the guest in real PvP runs.
- Adjusted Task Mode behavior in Multiplayer:
  - Multiplayer now uses the Every Ante variant during real PvP runs.
  - failing a task in Multiplayer no longer causes a TDPP-specific game over;
  - instead, the task panel turns red and applies a fixed **-$16** penalty.
- Adjusted Hard Mode and Impossible Mode for Multiplayer compatibility:
  - their Multiplayer behavior now applies only during real PvP runs;
  - normal Single Run behavior remains unchanged.
- Fixed Multiplayer run-state detection so Single Run and PvP are handled separately.

### Joker Fixes

- **Emerald Mime**
  - now avoids reapplying the card's current seal when choosing a new one;
  - multiple copies can now reroll seals more cleanly in sequence.
- **Garnet Mime**
  - now avoids reapplying the card's current edition when choosing a new one;
  - multiple copies can now reroll editions more cleanly in sequence.

### Notes

- Chevron Deck's rare edition-tag interaction was intentionally left unchanged.

## v1.5.3 - 2026-04-01 - Fix patch

### Fixed
- Fixed additional issues with **Every Ante Task Mode** exact-card discard objectives not always registering correctly.
- Fixed cases where discarding a targeted card together with other cards could fail to complete the objective.
- Fixed edge cases where exact-card discard tracking could miss real discard actions depending on the hook path used.

### Changed
- Improved **Every Ante Task Mode** objective tracking for exact-card discard tasks.
- Exact-card discard objectives are now handled more robustly across different discard flows.
- Added safer matching logic for targeted discard objectives to better handle edge cases.

### Compatibility
- Improved task text generation for card-based objectives that reference:
  - Editions
  - Seals
  - Enhancements
- Objective text now resolves **real localized names** more reliably instead of showing raw internal keys.
- Improved compatibility for modded card properties when they are registered through standard localization/center data.
- Vanilla card properties such as **Foil**, **Holographic**, **Polychrome**, and other standard labels now display correctly in Every Ante card objectives.

## v1.5.2 - 2026-03-31 - Fix patch

### Fixed
- Fixed a bug where buying a **Voucher** did not count toward Task Mode objectives.
- Fixed a crash in **Every Ante Task Mode** caused by invalid sorting during dynamic task generation.

### Changed
- Reworked **Every Ante Task Mode** to generate tasks more dynamically instead of relying only on a rigid seeded cycle.
- Every Ante tasks can now take the current deck state into account when selecting objectives.
- Added support for **specific-card objectives** in Every Ante mode:
  - Play a specific card
  - Discard a specific card
- Specific-card objectives now track the chosen playing card by its internal card identity instead of its current appearance, making task tracking more reliable.
- If a targeted card for an Every Ante objective is removed from the deck, the task is now regenerated automatically instead of becoming a dead objective.
- Added anti-repetition logic to reduce how often similar Every Ante tasks appear back-to-back.
- Expanded dynamic Every Ante task selection to better consider real deck properties, including:
  - Rank
  - Suit
  - Enhancement
  - Seal
  - Edition

### Localization
- Added **32 new failure lines** for Jimbo when losing due to unfinished Task Mode objectives.

## v1.5.1 - 2026-03-30 - Feature + Fix patch

### Added
- Added **Every Ante Variant** for Task Mode.
- Added new Task Mode objectives for:
  - playing filtered cards
  - discarding filtered cards
  - activating Boss Blinds multiple times
- Added task-pool filtering based on whether the mod's main content is enabled.
- Added per-run seeded task ordering for **Every Ante Variant**, so ante task scenarios now vary between runs while staying stable within the same run.

### Changed
- Reworked Task Mode flow so the start-run menu now shows only one Task Mode toggle at a time, based on config settings.
- Updated config behavior for Task Mode / Every Ante Variant to make setup clearer and easier to understand.
- Moved the **Every Ante** config toggle to the second config column to prevent layout overflow.
- Improved Every Ante task generation and target handling to make runs less repetitive and more interesting.
- Refined Task Mode HUD drag handling so the visible task panel now matches its real draggable area.

### Fixed
- Fixed Task Mode HUD drag hitbox being offset from the visible task panel due to coordinate-space mismatch.
- Fixed Every Ante Variant crash caused by calling `task_seed_base` before its local definition was available.
- Fixed Every Ante Variant crash caused by invalid randomized sorting logic in seeded ante task ordering.
- Fixed repeated identical Every Ante task scenarios appearing across different runs.
- Fixed Task Mode UI/config inconsistencies related to Every Ante toggle presentation.

### Notes
- Task Mode for a full run still works as before.
- Every Ante Variant now functions as a distinct Task Mode style with proper seeded variation and corrected startup behavior.

## v1.5.0 - 2026-03-29 - Major Update

### Added
- Added **Task Mode** as a new optional run modifier.
- Added a **Task Mode toggle** to run setup.
- Added a config option to keep the **Task HUD visible by default**.
- Added a dedicated **Task HUD** that displays the active objective, live progress, completion state, and a final warning before the last Boss.
- Added a custom **Task Mode fail presentation** on defeat, including a Joker appearance and unique speech lines.
- Added support for new Task Mode objective types, including:
  - **Skip Blind**
  - **Reroll Shop**
- Added proper Task Mode text support for the newer objective categories instead of falling back to raw internal IDs.

### Changed
- Task Mode now properly reacts to **Hard Mode** and **Impossible Mode** at run start.
- Task targets now scale correctly for:
  - normal runs
  - Hard Mode runs
  - Impossible Mode runs
  - combined Hard + Impossible runs
- Most Task Mode objectives now receive a small per-run target variation to improve pacing and balance.
- The target variation range for most objectives was adjusted to **[-2; +7]**.
- **Score Chips in one hand** objectives are intentionally excluded from that variation.
- Task HUD default placement was adjusted.
- Task HUD generation and refresh flow were reworked to better handle dynamic objective text and post-layout sizing.
- Task fail timing was adjusted to better match vanilla-style defeat pacing.

### Balance Changes
- **Mime-Costumer** was rebalanced. Its scaling no longer grows directly with Ante value. It now uses a tiered ante bracket formula instead:
  - Ante 1–4 → x1
  - Ante 5–8 → x2
  - Ante 9–12 → x3
  - and so on
- **Mime-Witchess** was simplified and rebalanced:
  - it now pays out on the **first held card only**
  - **Magical edition** is no longer required
  - the effect is now more deterministic and easier to read
- **Acrylic Mime** is no longer Eternal-compatible.
- **Steel Mime** is no longer Eternal-compatible.

### Fixed
- Fixed Task Mode sometimes failing to detect Hard / Impossible mode toggles correctly at run start.
- Fixed **Skip Blind** objectives not registering correctly.
- Fixed **Reroll Shop** objectives not registering correctly.
- Fixed missing objective descriptions for newer Task Mode entries such as Blind skips and shop rerolls.
- Fixed several Task HUD initialization / refresh regressions that could cause startup crashes.
- Fixed Task HUD creation issues caused by local function ordering during initialization.
- Fixed Task Mode defeat overlay appearing without the Joker character and speech bubble.
- Fixed Task Mode fail speech flow by spawning the Joker manually and delaying the line similarly to vanilla game over behavior.
- Fixed several early HUD sizing / syncing issues that affected the draggable task board.

### Task Mode
Task Mode adds a single active objective to the run. The objective must be completed before the run ends.

Examples of supported objective families include:
- playing specific poker hands
- discarding specific poker hands
- buying or selling cards, packs, vouchers, and related content
- using Tarot, Planet, or Spectral cards
- destroying filtered cards
- skipping Blinds
- rerolling the shop
- reaching exact state-based thresholds
- scoring a required amount of Chips in one hand
- upgrading specific hand levels

Additional notes:
- Task Mode objectives now correctly scale with **Hard Mode** and **Impossible Mode**.
- Exact target values are not permanently locked and may still be tuned in future balance passes.
- Most task values can also receive a small generated variation per run for healthier balancing and less predictable pacing.
- The Task HUD is draggable, but the **currently reliable grab area is the upper-right corner of the board**.

### Known Limitation
- Task HUD dragging is functional, but practical grabbing is still limited to the **upper-right corner** for now.

### Balance Note
- Task Mode objective values are still considered balance-sensitive.
- Exact numbers may be raised or lowered in future updates if specific tasks prove too weak, too easy, too slow, or too punishing in real runs.

## v1.4.3 - 2026-03-20 - Major Balance Update

### Balance Changes

- **Synthy Mime**
  - Moved to **Rare**
  - Maximum effect simplified to **1 retrigger**

- **Thief Mime**
  - Chance improved from **1 in 3** to **1 in 2**

- **Glass Lucy**
  - Now retriggers eligible cards **1** additional time

- **Miner Mime**
  - Now retriggers eligible cards **1** additional time

- **Ghosty Mime**
  - Now retriggers eligible cards **1** additional time

- **Mime of Hearts / Clubs / Spades / Diamonds**
  - Cost increased to **$12**

- **Mime Couplet**
  - Moved to **Common**
  - Cost changed to **$7**

- **Mime Engineer**
  - Reduced from **X1.25** to **X1.15**

- **Ancient Enlightenment**
  - Reduced from **+3** to **+2**

- **Seventh Mime**
  - Moved to **Uncommon**

- **Banker Mime**
  - Chance reduced from **55%** to **35%**
  - Cost increased to **$12**

### Reworks

- **Leprechaun Mime**
  - Reworked into a simple retrigger effect for played and held in hand **Lucky** cards

- **Mimetinum Lady**
  - Reworked into a simple retrigger effect for played and held in hand **Platinum** cards

- **Baron Mime**
  - Now grants bonus only from **held in hand** face cards
  - Its scaling now increases only from discards made up entirely of **face cards**

- **Glass Mime**
  - Removed the extra **Chips** gain from Glass cards
  - Now has a **1 in 4** chance to destroy itself at end of round

- **Moneylender Mime**
  - Reworked completely
  - Now adds a random **Gold** or **Platinum** playing card with a **Gold Seal** at the start of round
  - Now supports **Blueprint**

- **Sixth Mime**
  - Reworked completely
  - Moved to **Uncommon**
  - Each held in hand **6** now has a **1 in 6** chance to create a random **Spectral** card

### Other Changes

- **Faded Seal**
  - Bonus variance changed to **-6% to +6%**

- **Acrylique Mime**
  - Cost increased to **$12**
  - Now has a **1 in 3** chance to destroy itself after each hand

- **Steel Mime**
  - Cost increased to **$12**
  - Now has a **1 in 2** chance to destroy itself after each hand

- **Charlie Mime**
  - Now only reacts to the **first discard** each round

## v1.4.2 - 2026-03-03 - Hotfix

### Fixes
- **Master Planetarium**: now correctly triggers **each round** on the **first hand** when it contains **4+ cards of the same rank**. Works properly with **Blueprint/Brainstorm**.

## v1.4.1 - 2026-03-03
### Added
- 3 new Challenges:
  - Fishing with Wife
  - Queens Order
  - Tired Rulers

### Fixes / Changes
- Boss Blinds: effects now properly stop after selling **Luchador** (disabled boss no longer triggers on the next hand).
- Fix some arts.

## v1.4.0 - 2026-03-02
### New Jokers
- Mime-Couplet
- Mime-Costumer
- Mime-Monopolist
- Mime-Mystery
- Mime-Alchemist
- Mime-Witchess
- Mime-Wizard
- Mime-Master Planetarium
- Mime of Kings
- Mime of Queens

### Fixes / Changes
- Baron Mime: ante-dependent behavior updates during gameplay (not only tooltip refresh).
- Function that need for finding correctly Most Played Hand: defaults to High Card when all hands are 0; deterministic tie-breaking.
- Consumeable spawning: added TDPP_can_add_consumeable() and updated related jokers to respect consumeable_buffer (prevents overflow with Purple Seal and similar).

## 1.3.2 - 2026-02-18
### Fixed
- **Magical Edition**: restored the **apply SFX** and the **juice/bounce animation** on edition application (now matches vanilla Foil/Holo/Polychrome behavior).
- Fixed cases where Magical Edition was not react to Glass Cards.

### Masked Packs
- Add **pre-show Jokers** pause for packs. If this option is enabled in the mod’s config menu, the game will wait one second after opening the pack before shuffling the Jokers to determine its contents.
- Minor pack text/logic tweaks fix for clearer and more consistent results.

## 1.3.1
### Added / Updated
- Config menu layout: multiple columns for better readability.
- New optional vanilla Joker scaling buffs (each has its own toggle):
  - Misprint (max by Ante)
  - Hiker (by Ante)
  - Suit Jokers (by Ante)
  - Hand Jokers (base scaling by Ante)
  - Half Joker (by Ante)
  - Banner (by Round)
  - Mystic Summit (by Ante)
  - Additional optional buffs (Scary Face, Fibonacci, Scholar, Abstract, Even Steven, Odd Todd, To Do List, Smiley Face, Walkie Talkie, Castle, Rough Gem, Arrowhead, Onyx Agate, Bootstraps, Bull, Runner)
  - Splash: optional 5-card bonus chips in scoring context
- New Run UI: improved injection logic so toggles can **merge** with other UI mods (e.g. Partner / Galdur Compat).
- Main content master toggle (separate from the columns): enables/disables main mod content (**restart required**).

### Fixes
- Magical Edition tag gain sound behavior adjusted (uses the same sound approach as Boon).
