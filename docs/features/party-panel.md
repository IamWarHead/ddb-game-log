---
title: Party panel
parent: Features
nav_order: 5
---

# Party panel

**Tier:** PRO. The panel follows the [character sync]({{ '/features/character-sync.html' | relative_url }}). Players need no membership: the GM's applies to the whole world.

The party panel is a window with the whole party at a glance: hit points, temporary hit points, armor class, conditions, death saves, exhaustion and inspiration, live from the actors. An optional **on-screen strip** shows the party's portraits and HP over the canvas, without a window, and follows Foundry's combat tracker.

{% include screenshot.html src="party-panel-detailed.png" alt="The party panel, Detailed view, with hit points, AC, conditions and exhaustion for each character" %}

## Turn it on

With PRO the panel is on. The switch is **Party panel** in **Gamelog Config → Characters → Party panel**; switching it off removes the button for everyone.

{% include screenshot.html src="party-panel-settings.png" alt="Gamelog Config, Characters page, Party panel section" %}

## Open the panel

- The **Party panel** button by the chat input, before the **My dice statistics** button players have there. With the sidebar collapsed it moves with the chat input, beside the floating chat.
- **Shift+P**. Change the key in Foundry's **Configure Controls**, under DDB Gamelog.

{% include screenshot.html src="party-panel-button.png" alt="The Party panel button by the chat input" %}

The panel has no Foundry title bar. Drag its coloured bar to move it, drag the grip in the bottom-right corner to resize it (double-click the grip for the default size), and click **✕** in the bar to close it. It opens where you left it.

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

A strip of portraits with HP and a bar at the top of the canvas. Down characters show their death saves instead, dead ones **Dead**. A click does the same as in the panel.

{% include screenshot.html src="party-strip.png" alt="The on-screen party strip at the top of the canvas" %}

**Show on screen** decides who sees it: **Off**, **GM only** or **Everyone**. Players see what their privacy level allows, see [What players see](#what-players-see).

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

Hover the strip and click its **lock** button to unlock it, then drag it anywhere. Click the lock again to fix it. The spot is kept per browser. The GM's **Reset position** in the Party panel section puts the strip back at the top centre.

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

## Settings

All in **Gamelog Config → Characters → Party panel** (GM only).

| Setting | What it does | Default |
| --- | --- | --- |
| Party panel | Adds the panel and its button by the chat input | On |
| Members | **Actors linked to D&D Beyond** or **dnd5e primary party** | Actors linked to D&D Beyond |
| Shown in the panel | Untick an actor to leave it out | All |
| Order | **By name**, **Lowest HP first**, **Initiative order (during combat)** or **Manual (drag in the panel)** | By name |
| Low HP at | 10, 25, 33 or 50% of the max HP | 25% |
| Columns | Level and class, player, temp HP, AC, conditions, exhaustion, inspiration | All |
| Effects | **Conditions and effects** or **Conditions only** | Conditions and effects |
| Click on a character | For the GM and for players, see [Click on a character](#click-on-a-character) | GM: Open the sheet; players: Select and pan to the token |
| Show on screen | **Off**, **GM only** or **Everyone** | Off |
| During combat | See [During combat](#during-combat) | |
| On-screen position | **Reset position** puts the strip back at the top centre | |

## Sync state

The panel's footer shows whether the values are live:

- **Synced with D&D Beyond**: values update as they change.
- **Reconnecting to D&D Beyond…**: a banner says how long ago the last update was; the GM can click **Refresh**.
- **Not connected to D&D Beyond**: the panel shows the last known values, dimmed.
- **Character sync is off**: values are not updated from D&D Beyond. The GM can click **Turn on**.

The **Session stats** button in the footer opens the statistics of the current session: for the GM the **Sessions** tab of **Gamelog Config → Statistics**, for players their own **My statistics** window on its **Sessions** tab, when the GM's membership shares statistics with players. See [Statistics]({{ '/features/statistics.html' | relative_url }}).
