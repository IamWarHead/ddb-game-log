---
title: Party panel
parent: Features
nav_order: 5
---

# Party panel

**Tier:** PRO. The panel follows the [character sync]({{ '/features/character-sync.html' | relative_url }}). Players need no membership: the GM's applies to the whole world.

The party panel is a window with the whole party at a glance: hit points, temporary hit points, armor class, conditions, death saves, exhaustion and inspiration, live from the actors. An optional **on-screen strip** shows the party's portraits and HP over the canvas, without a window, and follows Foundry's combat tracker. The GM can also ask the party for a roll and follow the results on a card, see [Group rolls](#group-rolls), and the panel keeps track of the concentration saves owed after damage, see [Concentration desk](#concentration-desk).

{% include screenshot.html src="party-panel-detailed.png" alt="The party panel, Detailed view, with hit points, AC, conditions and exhaustion for each character" %}

## Turn it on

With PRO the panel is on. The switch is **Party panel** in **Gamelog Config → Characters → Party panel**; switching it off removes the button for everyone.

{% include screenshot.html src="party-panel-settings.png" alt="Gamelog Config, Characters page, Party panel section" %}

## Open the panel

- The **Party panel** button by the chat input, before the **My dice statistics** button players have there. With the sidebar collapsed it moves with the chat input, beside the floating chat.
- **Shift+P**. Change the key in Foundry's **Configure Controls**, under DDB Gamelog.

{% include screenshot.html src="party-panel-button.png" alt="The Party panel button by the chat input" %}

The panel has no Foundry title bar. Drag its coloured bar to move it, drag the grip in the bottom-right corner to resize it (double-click the grip for the default size), and click **✕** in the bar to close it. It opens where you left it.

| Button | What it does |
| --- | --- |
| Player view | GM only: shows the panel as a player without a character of their own sees it |
| Dice | GM only: [asks the party for a roll](#group-rolls) |
| ⚙ | GM only: opens **Gamelog Config** on the Party panel settings |
| ✕ | Closes the panel |
| Detailed / Compact | Switches the view; kept per browser |
| Screen | Hides the [on-screen strip](#on-screen-strip) for you, or shows it again. Shown while the strip is on for you and you may hide it |

## Views

| View | What it shows |
| --- | --- |
| Detailed | One row per character: portrait, name, level and class, player, hit points with a bar, AC, conditions and exhaustion |
| Compact | A card per character with the portrait, HP bar and badges, for a small window |

Switch with the **View** buttons in the panel's header. Your choice is kept per browser.

{% include screenshot.html src="party-panel-compact.png" alt="The party panel, Compact view" %}

The chips above the list count what needs attention: Low HP, Down, Dead, inspiration, exhaustion and characters with conditions.

### Hit point states

| State | When |
| --- | --- |
| Healthy | Above half of the max HP |
| Bloodied | At half or below |
| Critical | At or below the **Low HP at** setting (25% unless the GM changes it); marked with a **Low HP** badge and a red edge on the left |
| Down | At 0 HP, with the death saves as ✓ and ✗ |
| Dead | At 0 HP with three failed death saves |

### Hit point changes and who is online

When a character takes damage the portrait's row, card or tile flashes red; when it heals, green. The GM picks which changes flash with **HP flash**: **Damage and healing**, **Damage only**, **Healing only** or **Off**. Nothing flashes when your operating system asks for reduced motion.

A dot on the portrait shows whether the character's player is logged in to Foundry: green when online, grey when offline. Hover it for the player's name.

With **Effects** set to **Conditions and effects**, Foundry's own effects such as Concentrating, Bless or Hex show as dashed chips next to the conditions.

### Click on a character

What a click does is set separately for the GM and for players:

| Option | What it does |
| --- | --- |
| Open the sheet | Opens the actor sheet. Players open only sheets they may see |
| Select and pan to the token | Selects the token on the current scene and pans to it. Players select only tokens they can see |
| Open on D&D Beyond | Opens the character on D&D Beyond in a new tab |
| Nothing | Clicks do nothing |

The GM can drag characters in the panel to set the order; the **Order** setting then switches to **Manual**.

## Combat

While a combat runs in Foundry's combat tracker, the character whose turn it is gets a blue ring and a turn marker, in the panel and on the strip. Players do not see the turn of a hidden combatant.

With **Order** set to **Initiative order (during combat)**, the panel lists the characters in the combat tracker's order. Characters outside the combat follow by name; without a combat the panel sorts by name.

{% include screenshot.html src="party-panel-combat.png" alt="The party panel during combat, sorted by initiative, with the active character highlighted" %}

## On-screen strip {#on-screen-strip}

A strip of portraits with HP and a bar, centred on the top or bottom edge of the canvas; at the bottom it sits above the hotbar. Down characters show their death saves instead, dead ones **Dead**. A click does the same as in the panel.

{% include screenshot.html src="party-strip.png" alt="The on-screen party strip at the top of the canvas" %}

**Show on screen** decides who sees it: **Off**, **GM only** or **Everyone**. Players see what their privacy level allows, see [What players see](#what-players-see). **Position** puts it at the **Top centre** or **Bottom centre**.

### What each tile shows

Every tile has the portrait, the hit points and the HP bar. **Also on each tile** adds more, each ticked separately:

| Item | What it shows |
| --- | --- |
| Armor class | The AC with a shield icon |
| Condition icons | Up to two condition icons and "+N" for the rest; hover them for the full list |
| Character name | The name on a small line above the hit points |

All are off by default. Players see them only on their own character, and on the others as far as **Players also see** shares them.

### During combat

Four switches decide how the strip follows the combat tracker once a combat has started:

| Switch | What it does | Default |
| --- | --- | --- |
| Order by initiative | The strip follows the combat tracker's order | On |
| Active combatant first | The strip turns with the combat: whoever's turn it is stands first | Off |
| Show initiative | Each portrait shows its initiative | On |
| Only during combat | The strip shows only while a combat runs | Off |

{% include screenshot.html src="party-strip-combat.png" alt="The on-screen strip during combat, ordered by initiative, with initiative values and the active character highlighted" %}

### Move the strip

Hover the strip and click its **lock** button to unlock it, then drag it anywhere. Click the lock again to fix it. The spot is kept per browser. The GM's **Reset position** in the Party panel section puts the strip back on the chosen edge.

### Hide the strip

Hover the strip and click its **hide** button (the crossed-out eye) to hide it for you. Show it again with the screen button in the party panel's header. The choice is kept per browser.

The GM can always hide the strip. Players can while **Players may hide it** is on (the default); when the GM switches it off, a strip a player hid comes back.

## What players see {#what-players-see}

Players open the panel like the GM, if the GM lets them. Their own character is always shown in full, marked **You** and with a green border.

{% include screenshot.html src="party-panel-players-settings.png" alt="Gamelog Config, Characters page, Party panel section, the Players settings" %}

| Setting | Options | Default |
| --- | --- | --- |
| Players may open | **Detailed and Compact**, **Compact only**, or **Nothing** (no button, no strip) | Detailed and Compact |
| Players see the other characters | Off: players see only their own character. On: the settings below decide what they see of the others | Off |
| Other characters' HP | **Full (numbers)**, **Percentage**, **State** (Healthy / Bloodied / Critical) or **Hidden** (no hit points at all). Down and Dead show at every level except Hidden | State |
| Players also see | What else players see of the other characters, each ticked separately: **Armor class**, **Conditions**, **Exhaustion**, **Death saves**, **Temp HP**, **Inspiration**, **Level and class**, **Player name**. Unticked items are not shown to players. Death saves show only while a character is down; without them a down character shows just Down | Armor class and Conditions |
| Default view for players | Detailed or Compact, until the player picks one | Compact |

With **Players see the other characters** off, a player sees only their own character, with the note "The GM shares only your own character." With it on and HP set to **Hidden**, the others are listed with their name, portrait and the items ticked under **Players also see**, but without hit points.

The GM can check the result with the **Player view** button in the panel's header: it shows the panel as a player without a character of their own sees it.

{% include screenshot.html src="party-panel-player.png" alt="The party panel as a player, other characters' HP shown as a state" %}

## Group rolls {#group-rolls}

The GM can ask the party for one roll, for example a **Dexterity save, DC 15**, and follow on a single card who passed, who failed and who still has to roll. It works whether the players roll on D&D Beyond, in Foundry or with physical dice. The card only records rolls: it never changes hit points or conditions.

### Ask for a roll

Click the **dice** button in the panel's header (GM only). The form asks for:

| Field | What it does |
| --- | --- |
| Roll | A saving throw, ability check or skill, or **Initiative** |
| DC | Optional, 1 to 40. Without a DC the card lists totals only, with no pass or fail |
| Result | **Each on their own**: every character passes or fails against the DC. **Group check**: the party succeeds if at least half of the characters do, as in the Player's Handbook |
| Characters | Who is asked. Everyone in the panel is ticked at first |
| Post a roll request in chat | Posts a roll request in the chat for the players, see [Roll request in chat](#roll-request-in-chat). On by default, remembered per browser. Not available for initiative |

Click **Ask**. Only one request is open at a time: asking for a new one closes the open one and counts it in the statistics.

{% include screenshot.html src="party-request-form.png" alt="The Ask for a group roll form in the party panel" %}

### The card

The card sits above the list of characters. Each character shows one of **Not rolled yet**, **Rolled** (no DC), **Passed** or **Failed**, with the total and the d20 and where the roll came from: D&D Beyond, Foundry or typed by the GM. The summary reads for example "3 passed · 1 failed · 1 pending", and a group check adds **Group succeeds** or **Group fails**. A request that closes by itself shows **Closes in** with the time left, see [Settings](#settings).

{% include screenshot.html src="party-request-card.png" alt="An open group roll card with passed, failed and pending characters" %}

Rolls attach to the card by themselves when they are the same character, the same roll, and made after the request was asked, whether they come from D&D Beyond or from Foundry (dnd5e chat rolls). With advantage or disadvantage the kept die counts.

| Situation | What to do |
| --- | --- |
| A player rolls again (a reroll, Lucky, Portent) | The card shows **New roll** next to the first one. **Use the new roll** or **Keep the first roll** |
| A player uses physical dice | Type the **Total** (and the natural d20 if you want it) on the character's row and click **Set the typed result** |
| A roll could not be identified, for example a custom action | It is listed under **Other rolls**. Click **Count this roll** to use it for that character |
| You want to overrule a result | Mark the character **Count as passed** or **Count as failed**; the row shows a **GM** badge. **Clear** puts it back to not rolled |

{% include screenshot.html src="party-request-manual.png" alt="A character's row with a typed result, a replacement roll offered and the Other rolls list" %}

The buttons at the bottom of the card:

- **Ask in chat** posts the chat request again, for the players who have not rolled yet.
- **Close** ends the request and counts it in the statistics. A closed card stays on screen until you click **Dismiss**.
- **Discard** drops the request. Click it twice once results are in: the results so far are not counted in the statistics.

### Roll request in chat {#roll-request-in-chat}

With **Post a roll request in chat** on, the request is also posted as dnd5e's own roll request, whispered to the GM and to the players of the chosen characters. The players roll from its button and the result lands on the card. The request is shown in Gamelog's card look: a **Roll Request** card from the GM with the asked characters as chips and dnd5e's roll button (for example **DC 15 Dexterity saving throw**) on it. The DC follows dnd5e's **Challenge visibility** setting.

{% include screenshot.html src="party-request-chat.png" alt="A roll request in Foundry chat in the Gamelog card look, with the asked characters and the roll button" %}

### Ask the party from a spell or item {#ask-the-party}

On a spell or item card with a saving throw, the GM gets an **Ask the party: Dexterity save** button under the save button. It starts a group save with the card's DC for the party members among the targets, or for everyone in the panel when nothing is targeted. The card's own save button is the prompt, so nothing else is posted in chat.

{% include screenshot.html src="party-request-ask-party.png" alt="The Ask the party button under the save button of a spell card" %}

With **Midi-QoL** active the button is not added: Midi-QoL asks for the saves itself, so a spell never asks the party twice. A request you open by hand still collects the saves Midi-QoL rolls.

### What players see {#group-rolls-players}

Players never see the DC, the card or anyone's total. Two settings let them know what is asked:

- **Players see open requests**: the party panel of a player says "The GM asks for: Dexterity save" with **rolled** or **to roll** per own character.
- **Pop up requests for players**: a window opens when a request asks for one of their characters, or for one no player owns, so every player is asked then. It names the roll and has a **Roll for …** button that rolls it in Foundry, or **Later** to close it. It closes by itself once they have all rolled or the request closed, and opens once per request. Other characters are named only when players see them in the panel, otherwise they are only counted. Players who may not open the panel get no pop-up.

{% include screenshot.html src="party-request-popup.png" alt="The roll request window a player gets" %}

### Statistics and the recap

Closed requests count as pass rates per roll in the **Group checks and saves** section of **Statistics → Checks & saves**, for all sessions and the latest one, see [Statistics]({{ '/features/statistics.html' | relative_url }}). They are kept in the statistics export, and players do not see them.

## Concentration desk {#concentration-desk}

When a party member who is concentrating on a spell takes damage, a row appears in the **Concentration** section at the top of the GM's panel: who, which spell, the DC and whether the Constitution save is in yet. Like group rolls it works with saves rolled on D&D Beyond, in Foundry or with physical dice. Only the GM sees the desk.

| On the row | What it shows |
| --- | --- |
| Name · concentrating on Bless | The character and the spell. Hover it for the damage taken |
| DC | Half the damage, at least 10 and at most 30, or dnd5e's own DC for the actor |
| Total | The save's total and where it came from (D&D Beyond, Foundry or typed); hover it for the d20 and the modifier. **awaiting save** until it is in |
| Time left | How long the concentration still lasts, for example "9 rounds", from Foundry's own duration of the concentration effect. It counts down outside combat too, and is left out when the effect has no duration |
| ✓ / ✗ | **Kept concentration** or **Lost concentration** |

Every hit is its own save, as in the rules: two hits add two rows. The next Constitution save of that character fills the oldest open row; a save rolled up to 30 seconds before the damage arrived counts too, as D&D Beyond can sync the hit points later than the roll. A save fills one row only. With advantage or disadvantage the kept die counts.

{% include screenshot.html src="party-concentration-desk.png" alt="The Concentration section of the party panel with a passed and an awaited save" %}

| Button | What it does |
| --- | --- |
| Ask for the save (dnd5e prompt) | Whispers dnd5e's concentration save prompt to the character's owners. Shown while the save is awaited |
| Total, d20 and ✓ | Type the result of physical dice |
| Thumbs up / Thumbs down | Count the save as passed or failed whatever the total; click again to undo |
| Clear | Back to awaiting the save, for example when the wrong roll was taken |
| End concentration | After a failed save: ends the concentration in Foundry and removes the row |
| ✕ Dismiss | Removes the row |

Rows of a character who stopped concentrating, because dnd5e, Midi-QoL or the GM ended it, drop off by themselves. Damage that dnd5e marks as not challenging concentration adds no row.

### What players see {#concentration-players}

Players never see the desk, the DC or the total. With **Pop up requests for players** on, a player gets a **Concentration save** window when one of their characters (or one no player owns) owes a save: "Mira took damage while concentrating on Bless." They roll it on D&D Beyond as usual, or with **Roll for …** right in Foundry; **Later** closes the window. It closes by itself once the save is in, the row is dismissed or the concentration ended.

## Settings

All in **Gamelog Config → Characters → Party panel** (GM only).

| Setting | What it does | Default |
| --- | --- | --- |
| Party panel | Adds the panel and its button by the chat input | On |
| Members | **Actors linked to D&D Beyond** or **dnd5e primary party** | Actors linked to D&D Beyond |
| Shown in the panel | Untick an actor to leave it out | All |
| Order | **By name**, **Lowest HP first**, **Initiative order (during combat)** or **Manual (drag in the panel)** | By name |
| Low HP at | 10, 25, 33 or 50% of the max HP | 25% |
| HP flash | **Damage and healing**, **Damage only**, **Healing only** or **Off**, see [Hit point changes](#hit-point-changes-and-who-is-online) | Damage and healing |
| Columns | Level and class, player, temp HP, AC, conditions, exhaustion, inspiration | All |
| Effects | **Conditions and effects** or **Conditions only** | Conditions and effects |
| Click on a character | For the GM and for players, see [Click on a character](#click-on-a-character) | GM: Open the sheet; players: Select and pan to the token |
| Show on screen | **Off**, **GM only** or **Everyone** | Off |
| Position | **Top centre** or **Bottom centre** of the canvas | Top centre |
| Also on each tile | Armor class, condition icons, character name, see [What each tile shows](#what-each-tile-shows) | None |
| Players may hide it | Players can hide the strip for themselves, see [Hide the strip](#hide-the-strip) | On |
| During combat | See [During combat](#during-combat) | |
| Close requests after | A group roll closes by itself after 1, 2, 5, 10, 15, 30 or 60 minutes, or **Never (close by hand)**, and goes into the statistics, see [Group rolls](#group-rolls) | Never |
| Players see open requests | Players see which roll is asked of their own characters and whether it is in, see [What players see](#group-rolls-players) | Off |
| Pop up requests for players | Players get a window when a request or a concentration save asks for one of their characters, see [What players see](#group-rolls-players) | Off |
| Concentration desk | A row on your panel for each concentration save owed after damage, see [Concentration desk](#concentration-desk) | On |
| On-screen position | **Reset position** puts the strip back on the chosen edge | |

Settings with a list of choices (members, columns, what players also see, the tile items) are drop-downs: click to open the list, tick what you want, or use **All** and **None**.

## Sync state

The panel's footer shows whether the values are live:

- **Synced with D&D Beyond**: values update as they change.
- **Reconnecting to D&D Beyond…**: a banner says how long ago the last update was; the GM can click **Refresh**.
- **Not connected to D&D Beyond**: the panel shows the last known values, dimmed.
- **Character sync is off**: values are not updated from D&D Beyond. The GM can click **Turn on**.

The **Session stats** button in the footer opens the statistics of the current session: for the GM the **Sessions** tab of **Gamelog Config → Statistics**, for players their own **My statistics** window on its **Sessions** tab, when the GM's membership shares statistics with players. See [Statistics]({{ '/features/statistics.html' | relative_url }}).
