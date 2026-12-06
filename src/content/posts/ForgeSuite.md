---
title: 'Forge Suite: Generators and Balance Tools for Tabletop RPGs'
pubDate: 2026-09-02
author: 'DarthPackman'
role: 'Designed and built the generators and the spell balancing system.'
description: 'A growing set of browser tools for tabletop roleplaying games: CharacterForge asks guided questions to deepen a character across four game systems, CityForge helps you build and flesh out a settlement, CombatForge builds encounters that are about more than beating the other side, and CastForge finds the right level for a homebrew spell with a point budget.'
image:
    url: '/ForgeSuite.webp'
    alt: 'The CharacterForge page, a parchment-styled character and backstory generator with tabs for D&D 5.5, Pathfinder 2E, Daggerheart and Draw Steel.'
tags: ["Web", "Tabletop RPG", "Game Design", "JavaScript", "HTML", "CSS"]
---

The **Forge Suite** is a set of small browser tools I built for the tabletop roleplaying games I play and run. Each one takes a blank-page problem for a game master or player, such as a backstory, a town, a fight or a spell, and turns it into a short series of choices and prompts. The goal is not to generate everything for you, but to give you structure and good questions so the result still feels like yours. Between them, the four tools ask, expand, diversify and calibrate.

The suite has been growing since August 2025. All four tools now run end to end and save and reload your work; CharacterForge is the most polished.

## CharacterForge

CharacterForge is a character and backstory builder that works by asking you questions. It comes with separate versions for **D&D 5.5, Pathfinder 2E, Daggerheart and Draw Steel**. You pick your species, birthplace, family, class and background, and the tool responds with questions written for those specific choices. A dwarf is asked about their clan's craft, an elf about their oldest memory, and so on. The questions are there to open your character up, so your answers, not the tool, do the writing. They build into a backstory, a set of visual details and a short summary of your character's core. You can download a character as a file and load it back in later.

## CityForge

CityForge helps you expand a settlement while you stay in charge of the decisions. You make eight core choices: the type of place, how it began, what it is known for, its size, its condition, how it is governed, its culture and how much crime it has. A collapsible section adds optional detail such as age, environment, defenses, demographics and law enforcement. Each choice adds a prompt, such as what accident led to the founding or who really holds power, and the answers become a settlement sheet that you can save and reload. It is inspired by the *Spectacular Settlements* from Nord Games LLC, which is credited on the tool.

## CombatForge

CombatForge is an encounter builder for fights that are about more than beating the other side down. It starts from the stakes, not the stat blocks. You choose a secondary objective (retrieve, protect, escort, sabotage, negotiate, survive and more), up to three enemy roles (from brutes and leaders to artillery, controllers and minions) and an environment. Then you add a twist that changes the fight partway through, such as reinforcements, a betrayal or a second phase, decide how the enemy stops fighting (to the death, when the leader falls, or by bargaining), and choose what happens if the party fails, so a loss opens a story instead of ending it. It asks the questions a game master needs to answer to make the fight interesting, such as what each enemy's signature move is and what the terrain does when combat begins.

## CastForge

CastForge helps you choose roughly the right level for a homebrewed spell. It is built around a **Spell Point Budget**. Each spell slot level has a base budget, from 15 points for a cantrip up to 230 for a 9th-level spell. Every choice you make adds or subtracts from it: area size, whether the spell needs an attack roll or a save, damage type, riders, duration and component costs. A "Why this level?" breakdown lists every choice and its points, shows how close the spell is to the next level up or down, and, if your design costs more than the slot level you picked, tells you how much to cut or which level it actually needs.

## Core Technical & Design Elements

1. **Prompt-Driven Generation**: Rather than rolling random results, each tool asks questions tied to the player's earlier choices, so the output reflects their ideas.
2. **Points-Based Spell Balancing**: Base budgets and modifiers turn spell design into an explicit balance problem, with a plain breakdown of why a spell lands at its level.
3. **Multi-System Support**: CharacterForge adapts its choices and questions across four different games.
4. **Save and Load**: Characters, settlements and encounters can be downloaded as files and reopened later, and your typed answers are kept as you change options.
5. **Plain Web Tech**: Built with HTML, CSS and JavaScript, with no framework, so the tools load quickly and are easy to host.

## Final Result

The Forge Suite is my testing ground for game design tools: small systems that need clear rules, sensible defaults and balance you can explain. CharacterForge is live, and I'm continuing to refine the rest of the suite.

You can try CharacterForge [here](https://characterforge.darthpackman.com/).
