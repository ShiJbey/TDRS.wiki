# Welcome to the wiki for Unity-TDRS

**Unity-TDRS** is a toolkit for modeling dynamic character relationships for life sims, dating sims, visual novels, and adventure games in Unity. It enables game developers to track relationships between social entities (NPCs, players, factions, etc.). Designers can create and tag relationships and characters with various traits that modify how characters feel about each other. Also, they can dispatch various events that change relationships and build interpersonal histories between characters. Game designers can leverage this package for NPC decision-making, customizing dialogue, and adding a semblance of social intelligence.

This wiki contains documentation and examples of how to use Unity-TDRS.

## System Overview

TDRS manages an internal social graph data structure containing nodes and directed relationships between the nodes. Nodes may be characters, groups, items, religions, concepts, or anything that someone might have a relationship toward. You can think of relationships as arrows that point from one node to another. Each relationship has an owner and a target. A relationship's job is to describe how the owner feels about the target and track traits that describe the nature of their relationship. For instance, are the characters dating, rivals, estranged, siblings, soulmates?

Traits are tags of information that can be attached to nodes and relationships within the social graph. Their job is to provide additional information about the node/relationship and apply various effects that change its state, such as stat buffs.

The system is designed to be data-driven. So, it uses factory classes and data files to author new traits, effects, and preconditions.

## Getting Started

### Installing TDRS

To add TDRS to your Unity project, you must download the latest version of the package from GitHub. TDRS is not available in the Unity Asset store. All releases are on the [Unity-TDRS GitHub Releases page](https://github.com/ShiJbey/Unity-TDRS/releases). Please follow the steps below.

1. Find your desired release.
2. Download the `unity-tdrs_<VERSION>.tar.gz` from under the `Assets` dropdown (\<VERSION\> should be the release version you intend to download).
3. Open your project in Unity
4. Navigate to `Window > Package Manager` in the top menu.
5. Click the `+` icon in the top left and select `Add package from tarball...`.
6. Find and select the downloaded tarball
7. You should now see Unity-TDRS appear in the Unity Package Manager window with a version number matching your downloaded version.
8. Close the Package Manager window

### Adding a TDRSManager to your Unity scene

All relationships, traits, and stats are managed by a single `TDRSManager` script instance. This script must be present within the scene for everything to work correctly. The following are instructions for adding it to an empty GameObject. This is not a requirement. Determining how your various manager scripts are organized is up to you. `TDRSManager` can live alongside other components without interference.

1. Right-click within the Scene Hierarchy and select `Create Empty` to create an empty GameObject.
2. Rename the GameObject to "TDRSManager" so that it is easy for you to find. This name is not a requirement.
3. In the Inspector, click the `Add Component` button and type "TDRSManager" in the search bar.
4. Select the "TDRS Manager" option, which will add a new instance of this script to the GameObject. There are a bunch of fields to this component. Don't worry about all of these right now. You will learn about them later.

### Specifying default character and relationship stats

You can start adding characters at this point, but things will be pretty bland. Let's add some default character and relationship stats. TDRS has an internal stat system to track various facets of characters and relationships that might affect social dynamics. For this tutorial, let's give characters a single `sociability` stat and give relationships stats to track `friendship` and `romance`.

1. Under the `TDRS Manager` script, click the dropdown for `Entity Stats`. This is where we enter information about the stats tracked for characters. The following image shows our new sociability stat. Each stat has a name, a base value, a maximum value, a minimum value, and a flag indicating if the stat value should be rounded to an integer after calculation.
![Screenshot of Sociability stat in the Unity Inspector](./images/sociability_screenshot.png)
All characters will automatically have this stat tracked when added to the system.
2. Now, we can add two stat definitions under the `Relationship Stats` dropdown. They should look like the image below. Please note that the choice of `-50` to `50` as the stat interval is entirely arbitrary. Feel free to make the interval fit your specific game.
![Screenshot of relationship stats in the Unity Inspector](./images/relationship_stats_screenshot.png)

### Adding characters

Next, let's add some characters to the scene to see their stats and relationships. Internally, TDRS stores character and their relationships as nodes and edges in a directed graph. Each node has a unique ID and uses this ID to access relationship system information from external GameObjects. This tutorial shows how you can hook your characters into the TDRS.

1. Start by creating an empty GameObject in the scene hierarchy. Let's name this character "Ameera". If you already have an existing character in the scene, you can start with them.
2. Add a new `TDRS Entity` component to the GameObject. This class serves as the connector between your character and the TDRS.
3. Again, there are a bunch of fields associated with this component.
   - `Entity ID` is the unique ID that we will assign this character in the TDRS
   - `Traits` displays runtime trait information
   - `Stats` displays runtime character stat information
   - `Relationships` displays runtime information about this character's outgoing relationships (how they feel about others).
   - `Event Listeners` are an experimental feature that allows users to call methods when traits are added or removed from a character.
   - **Note:** Only the entity ID and event listeners are editable. All other fields are populated at runtime and are not editable in the Inspector. We will discuss how to initialize these values
4. Set the `Entity ID` field to be `ameera`.
5. Click the Play button at the top of the editor window.
6. The `Stats` field should contain an entry for `Sociability`. Remember, these fields are not editable. They only reflect the information inside the system.

### Configuring initial traits, stats, and relationships

TRDS allows users to provide an initialization file to the `TDRSManager` with information about what entities (characters) exist in the world and information about the relationships between them. The initialization file is how you will be able to say what traits a character has at the start of the game, how they feel about other characters, and what traits their relationships have. Initialization files are written in YAML, a JSON superset that is a little easier to visually parse as a designer.

1. Create a new `tdrs_init.yaml` file (the name is arbitrary) and put it in your `Assets` folder. This is easiest to do if you use VSCode.
2. Open the file in your text editor of choice.
3. Below is YAML a configuration for Ameera. It gives them a base sociability stat of `28`.

```yaml
ameera:
  base_stats:
    Sociability: 28
```

4. Now, let's give Ameera some relationships. We don't have to create new GameObjects for these characters. Specifying them in the file is enough. However, if we ever want to associate GameObjects with these other characters, we could follow the same steps we took with Ameera. Let's give Ameera two friends, Lily and Jamal. Their friendship scores are going to be 25, with a little romance between Ameera and Jamal.

```yaml
ameera:
  base_stats:
    Sociability: 28
  relationships:
    lily:
      base_stats:
        Friendship: 25
    jamal:
      base_stats:
        Friendship: 25
        Romance: 35

lily:
  relationships:
    ameera:
      base_stats:
        Friendship: 25
    jamal:
      base_stats:
        Friendship: 35

jamal:
  relationships:
    ameera:
      base_stats:
        Friendship: 30
        Romance: 10
    lily:
      base_stats:
        Friendship: 30
```

5. Save your changes to the file and drag and drop the file from Unity's Project explorer window to the `Initialization File` field on the `TDRSManager`.
6. Now click play to see the relationships appear in Ameera's inspector
7. Notice that we defined relationships twice. In TDRS, relationships are directed. Which means they have an owner and a target. So, in this example, we have to define the relationship from Ameera to Lily and Lily back to Ameera.
8. You can create GameObjects for Lily and Jamal to see their data.

### Creating new traits

Traits are the bread and butter of TDRS (hence the name Trait-Driven Relationship System). As a game designer, you will use traits to mark characters/relationships and apply stat buffs.

Traits are defined using YAML files. Each file can contain one or more trait definitions. All definitions are loaded into the `TDRSManager` by dragging their text asset in the Unity Project explorer to an empty list slot in the `Trait Definitions` field on a `TDRSManager` component.

Below are sample trait definitions for two traits. Each trait definition starts with the trait ID followed by a colon. Then, all information pertaining to that trait is indented and provided as key-value pairs. Please refer to this [YAML Cheatsheet](https://quickref.me/yaml) if you need help understanding something.

```yaml
awkward:
  display_name: Awkward
  description: This character struggles with social interactions and comes across as clumsy.
  effects:
    - type: StatBuff
      stat: Sociability
      amount: -3
    - type: AddSocialRule
      effects:
        - type: StatBuff
          stat: Friendship
          amount: -2
  conflicts_with:
    - charismatic

ambitious:
  display_name: Ambitious
  description: This character is driven by ambition and seeks to achieve great success.
  effects:
    - type: StatBuff
      stat: Sociability
      amount: 2
  conflicts_with:
    - lazy
```

Currently, trait definitions support the following fields:

- `display_name`: (string) The name of the trait as used in GUIs
- `description`: (string) A short text description of the trait
- `effects`: (sequence of mappings) Parameters for effects to trigger when adding this component
- `conflicts_with`: (sequence of strings) Trait IDs of other traits this trait cannot be added alongside.

Each effect has a required parameter, `type`, indicating what effect to associate with the trait. The rest of the key-value pairs are parameters to pass to the effect type. Effects accept different parameters, so be sure to document your custom effect types.

TDRS comes with the following built-in event types

- `StatBuff`: Applies an increase/decrease to a character stat (or relationships stat if added to a relationship trait or social rule)
  - Parameters:
    - `stat` - The name of the stat to modify
    - `amount` - The amount to buff the stat by
- `AddSocialRule`: Applies a social rule to the character that applies various effects based on the preconditions of their relationships. This should only be used for character traits.
  - Parameters:
    - `preconditions` - A list of preconditions run against a relationship. These use the same structure as effects, where they have one required `type` parameter, and the rest of the data is passed to that type.
    - `effects` - A list of effects applied to a relationship if the preconditions pass.
    - `is_outgoing` - (true/false) Should this social rule apply to incoming or outgoing relationships.


So, to get this working in your project, follow the instructions below.

1. Create a new YAML file to hold your trait definitions. You will need to do this outside of Unity. You can create it inside VSCode or through your file explorer/Finder.
2. Paste the sample definitions provided above.
3. In the Unity inspector, drag the text asset for this YAML file to the `Trait Definitions` field on the `TDRSmanager` script.
4. For effects and preconditions to work, you need to add the required factory scriptable objects to the `TDRSManager`. Add two new entries under both `Effect Factories` and `Precondition Factories`.
5. Click the circle next to each field to open Unity's Object Explorer.
6. For effects, search for "StatBuff" and "AddSocialRule".
7. For preconditions, search "OwnerHasTrait" and "TargetHasTrait".
8. Add the ScriptableObjects to their respective lists. When building your final game, you might need more effect and precondition types. See the advanced tutorials for information about expanding the available types.
9. Update the initialization file by giving Ameera an `awkward` trait.

```yaml
ameera:
  traits:
    - awkward
  base_stats:
    # ... other code omitted for brevity ...
```

10. Click play in the Unity Editor and click on Ameera's GameObject to see if they now have a single awkward stat. Also, notice that there is now a modifier listed under Ameera's stats and the stats of their relationships due to the effects of the awkward stat.
11. Try creating new traits and adding them to characters. You can also add traits to relationships. Just add a `traits` attribute under the relationship within the initialization file. Please note that social rules **CANNOT** be effects of relationship traits.

### Working with social rules

In the previous example, we saw how the `awkward` trait uses an `AddSocialRule` effect to apply buffs to Ameera's relationship stats. Social rules are one of the most important effects that traits can have. They are what allow characters to be more attracted to "attractive", characters to dislike other factions, and have general feelings about other people based on other people's traits.

The strength of social rules comes from the preconditions that check to make sure requirements are met before applying effects. Take the following example that creates two traits to represent the rival families in Romeo and Juliet.

```yaml
capulet:
  display_name: Capulet
  description: This character is a member of the Capulet family
  effects:
    - type: AddSocialRule
      preconditions:
        - type: TargetHasTrait
          trait: montague
      effects:
        - type: StatBuff
          stat: Friendship
          amount: -25

montague:
  display_name: Montague
  description: This character is a member of the Montague family
  effects:
    - type: AddSocialRule
      preconditions:
        - type: TargetHasTrait
          trait: capulet
      effects:
        - type: StatBuff
          stat: Friendship
          amount: -25
```

While these traits are assigned to characters, all their existing and future relationships are subject to social rules. In this case, the Capulets dislike the Montagues, and the Montagues dislike the Capulets.

Something new here is the use of preconditions. Social rules are free to have zero or more preconditions. All preconditions must evaluate to True for the effects to be applied. We use `TargetHasTrait` to check if the target of the relationship has a trait. Each relationship has an owner and a target, and the relationship describes the feelings of the owner toward the target. So, in this case, for characters with the `capulet` trait, we check if the target of their relationships has the `montague` trait and adjust the stats of the relationship accordingly.

### (Advanced) Creating new effects

Creating new effects requires experience with C#. You need to create two custom classes and a new scriptable object instance to make the effect available to your trait definitions.

All effects implement the `IEffect` interface. This interface has one property for the effect Description, an `Apply()` method, and a `Remove()` method. `Apply()` is run when the effect is applied to the character/relationship, and `Remove()` is run to undo the effects of the effect. If you want an effect to be permanent, leave the `Remove()` method empty.

```csharp
namespace TDRS.Sample
{
  public class StatBuffEffect : IEffect
  {
    protected string _statName;
    protected float _amount;
    protected string _reason;

    public StatBuffEffect(string statName, float amount, string reason)
    {
      _statName = statName;
      _amount = amount;
      _reason = reason;
    }

    public string Description => $"{_statName} ({_amount}): {_reason}";

    public void Apply(SocialEntity target)
    {
      target.Stats.AddModifier(
        new StatSystem.StatModifier(
          _statName,
          Description,
          _amount,
          StatSystem.StatModifierType.FLAT,
          this
        )
      );
    }

    public void Remove(SocialEntity target)
    {
      target.Stats.RemoveModifiersFromSource(this);
    }
  }
}
```

To create instances of your custom effect, you will need a factory class. To do this, you will create a new ScriptableObject class that inherits from the `EffectFactorySO` abstract class. This class is responsible for processing YAML information and creating instances of the custom effect. Below is the example from the `StatBuff` effect. Remember to add the `CreateAssetMenu` attribute above the class to facilitate making an instance of this scriptable object in the editor.

```csharp
using UnityEngine;
using YamlDotNet.RepresentationModel;
using TDRS.Helpers;

namespace TDRS.Sample
{
  [CreateAssetMenu(menuName = "TDRS/Effects/StatBuff")]
  public class StatBuffEffectFactory : EffectFactorySO
  {
    public override IEffect Instantiate(TDRSManager manager, YamlNode preconditionNode)
    {
      string statName = mapping.GetChild("stat").GetValue();

      float amount = float.Parse(mapping.GetChild("amount").GetValue());

      var reasonNode = mapping.TryGetChild("reason");
      string reason = reasonNode != null ? reasonNode.GetValue() : "";

      return new StatBuffEffect(statName, amount, reason);
    }
  }
}
```

Finally, you can create an instance of the Factory Scriptable Object. Make sure to set the effect name in the inspector to the name you want to use when specifying the effect `type` in your trait definitions. Drag and drop your new instance into a new slot in the `Effect Factories` section of the `TDRSManager`.

Now, your custom effect should be available for you to use within your trait definitions.

### (Advanced) Creating new preconditions

In addition to creating new effect types, users can also create custom precondition types for making more expressive social rules. This process is almost identical to the process for creating new effects, except that we are working with preconditions.

All preconditions implement the `IPrecondition` interface. This interface has one method for checking if a `SocialEntity` meets some requirements. `SocialEntity` is the base class for all nodes and relationships within the social graph. As an example, below is the code for the TargetHasTrait precondition.

```csharp
using system;
using UnityEngine;

namespace TDRS.Sample
{
  public class TargetHasTrait : IPrecondition
  {
    protected string _traitID;

    public TargetHasTrait(string traitID)
    {
      _traitID = traitID;
    }

    public string Description
    {
      get
      {
        return $"relationship target has the {_traitID} trait";
      }
    }

    public bool CheckPrecondition(SocialEntity target)
    {
        return ((TDRSRelationship)target)
          .Target.Traits.HasTrait(_traitID);
    }
  }
}
```

Next, like with effects, we need to create a new factory class that will handle converting YAMlL data into instances of the precondition. TDRS also supplies an abstract base class to help with this, too. Create a class that inherits from `PreconditionFactorySO`. See the example below. Remember to add the `CreateAssetMenu` attribute when implementing your class and change the menu name to match the name of the precondition.

```csharp
using UnityEngine;
using YamlDotNet.RepresentationModel;
using TDRS.Helpers;

namespace TDRS.Sample
{
  [CreateAssetMenu(menuName = "TDRS/Preconditions/TargetHasTrait")]
  public class TargetHasTraitFactory : PreconditionFactorySO
  {
    public override IPrecondition Instantiate(
      TDRSManager manager, YamlNode preconditionNode
      )
    {
      var traitID = preconditionNode.GetChild("trait").GetValue();

      return new TargetHasTrait(traitID);
    }
  }
}
```

Finally, create a new instance of your factory scriptable object inside your Assets folder by right-clicking in the project explorer, clicking "create new" and following the sequence of submenus until you reach your custom factory. Once the instance is created, set the `precondition_type` in the inspector to the name you want to use within the trait definitions. Finally, drag and drop the precondition definition to a new slot in the `Precondition Factories` field on the `TDRSManager` script.

Now, the precondition should be available for you to use within your trait definitions.
