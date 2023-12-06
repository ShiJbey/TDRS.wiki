# Welcome to the wiki for Unity-TDRS

**Unity-TDRS** is a toolkit for modeling dynamic character relationships for life sims, dating sims, visual novels, and adventure games in Unity. It enables game developers to track relationships between social entities (NPCs, players, factions, etc.). Designers can create and tag relationships and characters with various traits that modify how characters feel about each other. Also, they can dispatch various events that change relationships and build interpersonal histories between characters. Game designers can leverage this package for NPC decision-making, customizing dialogue, and adding a semblance of social intelligence.

This wiki contains documentation and examples of how to use Unity-TDRS.

## Getting Started

1. [[Adding TDRS to Your Project]]
2. [[Adding Character to TDRS]]
3. [[Configuring Relationships]]
4. [[Creating New Traits]]
5. [[Creating New Effects]]
6. [[Creating New Preconditions]]

## Core Abstractions

### Traits

Traits are tags of information associated with characters in your game. They can represent physical attributes (hair color, physical build, tattoos), identity attributes (gender, race, ethnicity), group affiliation, personality traits, and more. 

### Social Rules

Social rules define preconditions for buffs/debuffs applied to one character's opinion of another. Social rules check for the presence or absence of specific traits and apply buffs/debuffs to opinion calculations.

### Global Rules

Global rules are handled by a `GlobalSocialRules` component. This is a singleton component that provides blanket rules that apply to all opinion calculations.

### Social Spaces

Social spaces are a combination of a `SocialSpace` component and Unity trigger collider. Social spaces apply local rules to characters within the volume and remove them when characters exit. This is a cool way to show differences in social expectations. For example, characters might have greater opinions of students with a `Popular` trait at school, but not care when both characters are outside of school.
