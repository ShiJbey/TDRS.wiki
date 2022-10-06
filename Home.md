# Welcome to the wiki for the Trait-Based Opinion System

This is an experimental social AI tool for Unity game developers. It is inspired by the
opinion system in _Crusader Kings III_. The goal is to get the most out of a few
software abstractions.

## Core Abstractions

### Traits

Traits are tags of information associated with characters in your game. They can represent physical attributes (hair color, physical build, tattoos), identity attributes (gender, race, ethnicity), group affiliation, personality traits, and more. 

### Social Rules

Social rules define preconditions for buffs/debuffs applied to one character's opinion of another. Social rules check for the presence or absence of specific traits and apply buffs/debuffs to opinion calculations.

### Global Rules

Global rules are handled by a `GlobalSocialRules` component. This is a singleton component that provides blanket rules that apply to all opinion calculations.

### Local Rules

Local rules are collections of rules that apply to a subset of characters. Local rules can be used to represent social beliefs shared by a subset of characters.

### Social Spaces

Social spaces are a combination of `SocialSpace` component and Unity trigger collider. Social spaces apply local rules to characters within the volume and removes them when characters exit. This is a cool way to show differences in social expectations. For example, characters might have greater opinions of students with a `Popular` trait at school, but not care when both characters are outside of school.
