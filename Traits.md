# Working with Traits

Ttraits are tags of information that we attach to agents and relationships. They can represent character emotions, relationship statuses, personality traits, faction affiliations, and more. Traits can affect the stats of the object they are attached to and define rules for how the trait influences relationships. This page explains how to define new traits, the meaning of each definition field, and how to load traits into the system. Trait

## Trait Definitions

TDRS uses YAML files to specify trait definitions. YAML is a superset of JSON and is a popular language for data serialization and software configuration. Unity actually uses YAML files to serialize scene data. It is an easy language to learn, and you can familiarize yourself with its syntax using this cheatsheet: <https://quickref.me/yaml>.

```yaml
- traitID: jerk
  traitType: agent
  displayName: Jerk
  description: "[owner] is a jerk"
  effects:
    - IncreaseAgentStat ?owner Confidence 5
  socialRules:
    - precondition: |
        not ?other.traits.jerk
      effects:
        - DecreaseRelationshipStat ?other ?owner Friendship 10
      description: "[owner] is a jerk"

    - precondition: |
        ?other.traits.jerk
      effects:
        - IncreaseRelationshipStat ?owner ?other Friendship 10
      description: "Jerks like other jerks"
```

Above, is an example trait definition. It defines a new `jerk` trait that increases the trait owner's Confidence stat, decreases other characters' Friendship stats toward the trait owner, and increases the Friendship stat of other jerks toward the trait owner. The following are explanations of the various trait definition fields:

- **`traitID`:** Every trait definition starts with a traitID. We refer to this ID in code whenever we want to add or remove a trait from an agent or relationship. The trait ID should be all lowercase without any spaces. Underscores and dashes are acceptable.
- **`traitType`:** The trait type specifies if the trait is to be attached to agents or relationships. (Valid values: "agent" or "relationship")
- **`displayName`:** The display name is the regular text version of the trait's name. The display name is allowed to have capitalization, spaces, and punctuation.
- **`description`:** A single sentence summarizing what the trait means. Descriptions can use special text templates where "[variable_name]" will be replaced with the UID of the agent bound to the variables. In this case, we have one variable, `owner`, which will be bound to the agent that owns the trait.
- **`effects`:** (optional) Traits can list effects that are applied to the owner when the trait is added. These effects are also undone when the trait is removed. A full list of supported effects can be found on the Effects page.
  - `?owner` is a variable. Trait effect and social rules use a query language called [RePraxis](https://github.com/ShiJbey/RePraxis). This variable syntax allows us to reuse effect types across trait effects, social rules, and social events.
  - `?owner` is the only variable available for use in agent trait definitions
  - `?owner` and `?other` are available for use in relationship trait definitions
- **`socialRules`:** (optional) Some traits can specify rules that modify a character's relationships with others based on some preconditions.
  - Social rules on an agent trait definitions will be added to the trait owner
  - Social rules on a relationship trait definition will be added to the relationship owner

When users want to add social rules to a trait, they must add the following information to each entry in the `socialRules` sequence.

- **`precondition`:** (optional) Specifies a RePraxis query on the social engine's database looking for conditions that match the owner and other person involved in the relationship.
- **`effects`:** A sequence of effects to apply using the results of the where query if applicable.
- **`description`:** A description of the rule. This defaults to the trait's description if none is provided.

## Working with social rules

In the previous example, we saw how the `awkward` trait uses an `AddSocialRule` effect to apply buffs to Ameera's relationship stats. Social rules are one of the most important effects that traits can have. They are what allow characters to be more attracted to "attractive", characters to dislike other factions, and have general feelings about other people based on other people's traits.

The strength of social rules comes from the preconditions that check to make sure requirements are met before applying effects. Take the following example that creates two traits to represent the rival families in Romeo and Juliet.

```yaml
- traitID: capulet
  displayName: Capulet
  description: This character is a member of the Capulet family
  socialRules:
    - precondition: |
        ?other.traits.montague
        neq ?owner ?other
      effects:
        - DecreaseRelationshipStat ?owner ?other Friendship 25

- traitID: montague
  displayName: Montague
  description: This character is a member of the Montague family
  socialRules:
    - precondition: |
        ?other.traits.capulet
        neq ?owner ?other
      effects:
        - DecreaseRelationshipStat ?owner ?other Friendship 25
```

While these traits are assigned to characters, all their existing and future relationships are subject to social rules. In this case, the Capulets dislike the Montagues, and the Montagues dislike the Capulets.

Something new here is the use of preconditions. Social rules are free to have zero or more preconditions. All preconditions must evaluate to True for the effects to be applied. We use `TargetHasTrait` to check if the target of the relationship has a trait. Each relationship has an owner and a target, and the relationship describes the feelings of the owner toward the target. So, in this case, for characters with the `capulet` trait, we check if the target of their relationships has the `montague` trait and adjust the stats of the relationship accordingly.


## Loading traits from YAML into TDRS

Traits are loaded within the Unity editor. Follow these instructions:

1. Define all your traits in YAML files
2. If the file is not already part of the project, drag and drop it from a File Explorer/Finder window into the Project Explorer pane in your editor. This should create a new TextAsset object if you click on the file in Unity.
3. If you do not already have a TraitLibrary script active in the scene, create a new Social Engine prefab instance that comes with the TDRS package. The prefab is preconfigured with the necessary settings to help you get started.
4. Find the TraitLibary script under the inspector and add the traits TextAsset as a new entry in the "Definition Files" list
5. Now you can add the trait to an agent/relationship by adding the TraitID under the "Base Traits" field under the `SocialAgent` and `SocialRelationship` scripts.
