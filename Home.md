# Welcome to the wiki for TDRS

![system overview diagram](./images/TDRS_Overview.jpg)

## Table of Contents

- [[Home]]
- [[Installation Instructions]]
- [[Getting Started Tutorial]]
- [[How to Guides]]
- [[Agents]]
- [[Relationships]]
- [[Traits]]
- [[Social Events]]

## Overview

**TDRS** (Trait-Driven Relationship System) is a Unity package for modeling dynamic character relationships in life sims, dating sims, visual novels, and adventure games. It aims to provide game designers with a system to improve non-player character (NPC) social intelligence, NPC decision-making, and dialogue. TDRS's social engine stores information in a social graph containing **_agents_** (nodes) and **_relationships_** (edges) describing how one agent feels about another. 

Agents can represent single characters, collecting groups of people, items, religions, concepts, or anything that might form social or conceptual relationships with something else. Their personalities/emotions and relationship statuses/affinities are represented using a combination of numerical stats and **_traits_** -- tags of information that can be attached to agents and relationships within the social graph. Traits provide additional semantic information about the agent/relationship and apply various effects that change its state, such as stat buffs. They can be used to represent relationship statuses (dating, rivals, estranged, siblings, soulmates), faction affiliations (Jedi, Sith, Separatists), and emotional states (angry-at, sad, excited, content).

Finally, TDRS enables agents to respond to events that happen to other agents within the social engine. This allows for interesting relationship-driven gameplay scenarios where players must be mindful of the second-order effects of their interactions on their relationships with various NPCs in the game.

> [!NOTE]
> The content in this wiki applies to TDRS versions 2.0.0 or later.


