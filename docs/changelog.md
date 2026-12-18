---
title: Changelog
nav_order: 10
---

# Changelog

Newest first. Update the module in Foundry to get a release, see [Install]({{ '/install.html' | relative_url }}#update). The history of version 2 is in the [CHANGELOG.md](https://github.com/IamWarHead/ddb-game-log/blob/master/CHANGELOG.md) of the repository.

## Version 3.4.0

- **Party panel (PRO).** Hit points, temporary hit points, armor class, conditions, death saves, exhaustion and inspiration of the whole party at a glance, live from the actors. Detailed and Compact views; open it with the **Party panel** button by the chat input or **Shift+P**, see [Party panel]({{ '/features/party-panel.html' | relative_url }}).
- **Party panel settings.** The GM chooses the members (actors linked to D&D Beyond or dnd5e's primary party), their order (by name, by hit points, by initiative during a combat, or dragged), what a click on a member does and what players see of the other characters, by default only their own. **Gamelog Config → Characters → Party panel**.
- **On-screen party strip.** Portraits and hit points at the top or bottom of the canvas, following the combat tracker. The GM chooses who sees it, where, and whether each tile shows armor class, condition icons and the character name. Each user can move it, and hide it if the GM allows (shown again from the party panel), see [On-screen strip]({{ '/features/party-panel.html' | relative_url }}#on-screen-strip).
- **HP flash and online dot.** Hit points flash red on damage and green on healing (not with reduced motion; the GM picks damage, healing, both or off), and a dot by the portrait shows whether the character's player is online.
- **Frameless windows.** Gamelog Config and My statistics have no Foundry title bar, like the party panel: drag the header to move them, the corner grip to resize them.
- **Drop-down lists.** In Gamelog Config, lists of checkboxes (the values the character sync writes, and the party panel's members, columns and player items) are compact drop-downs with **All** and **None** buttons.
- **Group checks and saves.** The GM asks the party for a save, ability check, skill or initiative with an optional DC; one card shows who passed, failed or still has to roll. D&D Beyond and Foundry rolls attach by themselves, physical dice are typed in, and a second roll is offered as a replacement. Closed requests go into **Statistics → Checks & saves** and into the session recap, see [Group rolls]({{ '/features/party-panel.html' | relative_url }}#group-rolls).
- **Roll requests in chat and from spells.** A request can post dnd5e's roll request in chat, in the Gamelog card look, whispered to the asked players. The GM's **Ask the party** button under a save on a spell or item card starts a group save with its DC (not with Midi-QoL).
- **Pop up requests for players.** An optional GM setting opens a window for a player when a request asks for one of their characters, with a button to roll it in Foundry. Requests can close by themselves after 1 minute up to 1 hour.
- **Concentration desk.** When a concentrating party member takes damage, a row on the GM's panel shows the spell, the DC, the time left and whether the Constitution save is in, rolled on D&D Beyond, in Foundry or typed in. A failed save offers **End concentration**, and with **Pop up requests for players** on the player gets a window to roll it, see [Concentration desk]({{ '/features/party-panel.html' | relative_url }}#concentration-desk).
- **Saves of a template's targets.** With **Ask the template's targets to save** on in Automatisms (off by default), the targets of a placed template are asked for the card's save and the results preset the damage tray, see [Automatisms]({{ '/features/automatisms.html' | relative_url }}#saves-of-a-templates-targets). **Ask the party** under card saves has its own switch there.
- **Session recap.** Group checks and saves closed in the session are summed per roll on the recap card and in the Discord embed.
- Fixed: Gamelog Config starts a page at the top when you pick it from the menu, instead of where the previous page was scrolled.
- Fixed: the party panel's settings button scrolls Gamelog Config to the Party panel settings also when the window was closed.

## Version 3.3.0

- **Dexterity tiebreaker for initiative.** Equal totals from D&D Beyond no longer tie (8 with Dexterity 14 becomes 8.14). It follows dnd5e's own Dexterity tiebreaker setting by default; **Gamelog Config → Characters → Initiative** can also turn it off or use the modifier ÷ 10, see [Dexterity tiebreaker]({{ '/features/character-linking.html' | relative_url }}#dexterity-tiebreaker).
- **Beyond20.** The GM is warned when a player rolls through the Beyond20 browser extension, which rewrites D&D Beyond's rolls (damage arrives as a custom roll, without damage application or Midi-QoL). The affected characters are also listed in the diagnostics report, see [Troubleshooting]({{ '/troubleshooting.html' | relative_url }}#beyond20).

## Version 3.2.1

- Fixed: with Midi-QoL 14, damage and healing rolls that Midi-QoL applies no longer show their roll twice on the card.

## Version 3.2.0

- **Plans & benefits.** **Compare the plans** on the **Connection** page opens the welcome tour on its **Membership** step, to see what Basic, PRO and MAX include and where your membership stands, see [First steps]({{ '/first-steps.html' | relative_url }}#welcome-tour).
- **Welcome tour section.** The **Overview** page has a **Welcome tour** section of its own, with an **Open the tour** button.
- **What's new button.** The module version card of the **Debug panel** has a **What's new** button (GM only).
- **Tier badges.** The plans of the welcome tour carry a tier badge, and the plans included in your membership are marked as such.
- Fixed: opening the welcome tour while it is already open brings it to the front.
- Fixed: no error when a pending roll card is removed while the chat panel is hidden.

## Version 3.1.0

- **Welcome tour.** On the first start the GM gets a short tour: what DDB Gamelog does, a quick start checklist that ticks itself off, your membership and what each plan includes. Reopen it any time with **Welcome tour** on the **Overview** page, see [First steps]({{ '/first-steps.html' | relative_url }}#welcome-tour).
- **What's new.** After an update the welcome window shows what changed since the version you last ran.
- **Update highlights.** The update notice in Gamelog Config now lists the highlights of the new version.
- **Gamelog notification bar.** The module's messages show in a bar of their own, with a choice of position and how long they stay. Switch it off to use Foundry's notifications, see [First steps]({{ '/first-steps.html' | relative_url }}#notifications).
- The Support page's documentation button is now called **Module documentation**.

## Version 3.0.0

Version 3 is a complete rewrite of the module and its server. Coming from version 2? Read [Coming from version 2]({{ '/install.html' | relative_url }}#coming-from-version-2) first: uninstall v2, then install v3.

**Rolls**

- Real dnd5e rolls in chat, with kept and dropped dice and critical hits and fumbles as D&D Beyond decided them, on dnd5e 5 and 6.
- Foundry v13 and v14.
- Roll result breakdown, targeted rolls and roll privacy are now free for everyone.
- Hit and miss against the targets, and damage and healing you apply from the card.
- Chat cards with item and spell links, card themes, player colours and character avatars.
- **Avrae rolls (PRO, experimental).** Rolls made with the Avrae Discord bot that D&D Beyond shows in its game log can appear as cards. Off by default, see **Show Avrae rolls** on the **Rolls & cards** page.

**Characters**

- Live character updates from D&D Beyond: hit points, temporary hit points, armor class, exhaustion, inspiration, death saves, experience, class levels, resistances, immunities, vulnerabilities and conditions (PRO).
- Character linking by hand, or automatically for characters made with ddb-importer.
- Monster rolls and rolls from the D&D Beyond player app (PRO).

**New**

- **Automatisms (PRO, experimental).** Spell templates, an effect tray and usage buttons on cards, so you no longer need the DDB Bridge tweaks.
- **D&D Beyond combat tracker in Foundry (PRO, experimental).**
- **Statistics.** Party at a glance, highlights and a character table (Basic); monsters, checks, combat, luck, charts, awards, session history, export, import and a session recap, also for players (PRO).
- **Roll history import from D&D Beyond (PRO).**
- **Discord relay** of public rolls and the session recap (PRO).
- **Midi-QoL integration** (PRO, experimental), Dice So Nice, JB2A and Automated Animations.
- **Gamelog Config**, one window for the connection, characters, integrations, statistics and support, in English, French, Hungarian, Brazilian Portuguese and Spanish.
- **Legendary Patrons** page, and a notice when a newer version is out.

**Security**

- The cobalt cookie stays in the GM's browser. It is no longer stored in the world and never reaches your players.
- A Foundry world belongs to the first D&D Beyond account that connects it. Others cannot use or change its Patreon link or Discord webhook.
- Patreon login finishes on the Gamelog server, so it also works in the Foundry desktop app and without a popup.
