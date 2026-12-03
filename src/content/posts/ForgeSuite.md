---
title: 'Forge Suite: Generators and Balance Tools for Tabletop RPGs'
pubDate: 2026-09-02
author: 'DarthPackman'
role: 'Designed and built the generators and the spell balancing system.'
description: 'A growing set of browser tools for tabletop roleplaying games: CharacterForge builds guided character backstories across four game systems, CityForge builds settlements, CombatForge builds encounters, and CastForge balances custom spells with a point budget.'
image:
    url: '/ForgeSuite.webp'
    alt: 'The CharacterForge page, a parchment-styled character and backstory generator with tabs for D&D 5.5, Pathfinder 2E, Daggerheart and Draw Steel.'
tags: ["Web", "Tabletop RPG", "Game Design", "JavaScript", "HTML", "CSS"]
---

The **Forge Suite** is a set of small browser tools I built for the tabletop roleplaying games I play and run. Each one takes a blank-page problem for a game master or player, such as a backstory, a town, a fight or a spell, and turns it into a short series of choices and prompts. The goal is not to generate everything for you, but to give you structure and good questions so the result still feels like yours.

The suite has been growing since August 2025. CharacterForge is the most complete, CityForge works end to end, and CombatForge and CastForge are still in progress.

## CharacterForge

CharacterForge is a character and backstory generator with separate versions for **D&D 5.5, Pathfinder 2E, Daggerheart and Draw Steel**. You pick your species, birthplace, family, class and background, and the tool responds with questions written for those specific choices. A dwarf is asked about their clan's craft, an elf about their oldest memory, and so on. Your answers build into a backstory, a set of visual details and a short summary of your character's core. You can download a character as a file and load it back in later.

## CityForge

CityForge builds settlements from a handful of choices: the type of place, how it began, what it is known for and how old it is. Each choice adds a prompt, such as what accident led to the founding or what great fear motivated its construction, and the answers become a settlement sheet that you can save and reload. It is inspired by the *Spectacular Settlements* from Nord Games LLC, which is credited on the tool.

## CombatForge (in progress)

CombatForge is an encounter builder that starts from the stakes, not the stat blocks. You choose a secondary objective (retrieve, protect, disable or escort), a failure consequence, up to three enemy roles (from brutes and leaders to artillery, lurkers and minions) and an environment. It then asks the questions a game master needs to answer to make the fight interesting, such as what each enemy's signature move is and what the terrain does when combat begins.

## CastForge (in progress)

CastForge is a spell creator built around a **Spell Point Budget**. Each spell slot level has a base budget, from 15 points for a cantrip up to 230 for a 9th-level spell. Every choice you make adds or subtracts from it: area size, whether the spell needs an attack roll or a save, damage type, riders, duration and component costs. If your design costs more than the slot level you picked, the tool tells you the spell is too strong and which level it actually needs, so you can either raise the level or cut the power before you print the stat block.

## Core Technical & Design Elements

1. **Prompt-Driven Generation**: Rather than rolling random results, each tool asks questions tied to the player's earlier choices, so the output reflects their ideas.
2. **Points-Based Spell Balancing**: Base budgets and modifiers turn spell design into an explicit balance problem, with feedback when a spell does not fit its level.
3. **Multi-System Support**: CharacterForge adapts its choices and questions across four different games.
4. **Save and Load**: Characters, settlements and encounters can be downloaded as files and reopened later.
5. **Plain Web Tech**: Built with HTML, CSS and JavaScript, with no framework, so the tools load quickly and are easy to host.

## Final Result

The Forge Suite is my testing ground for game design tools: small systems that need clear rules, sensible defaults and balance you can explain. CharacterForge is live, and I'm continuing to finish CombatForge and CastForge.

You can try CharacterForge [here](https://characterforge.darthpackman.com/).
