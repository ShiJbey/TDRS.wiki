# Getting Started With TDRS

## Getting Started

### Step 1: Add the social engine prefab to your scene

All relationships, traits, and stats are managed by a single `SocialEngine` script instance. This script must be present within the scene for everything to work correctly. TDRS has a `SocialEngine` prefab available to make things easy. You can find it in the project explorer under `Packages > TDRS > Assets`. This prefab comes preconfigured with the built-in effect factories and instances of the `TraitLibrary` and `SocialEventLibrary` scripts.

### Step 2: Specify agent and relationship stats

You can start adding characters at this point, but things will be pretty bland. Let's add some default character and relationship stats. TDRS has an internal stat system to track various facets of characters and relationships that might affect social dynamics. For this tutorial, let's give characters a single `Sociability` stat and give relationships stats to track `Friendship` and `Romance`.

**Steps TBD**

<!-- 1. Under the `TDRS Manager` script, click the dropdown for `Entity Stats`. This is where we enter information about the stats tracked for characters. The following image shows our new sociability stat. Each stat has a name, a base value, a maximum value, a minimum value, and a flag indicating if the stat value should be rounded to an integer after calculation.
![Screenshot of Sociability stat in the Unity Inspector](./images/sociability_screenshot.png)
All characters will automatically have this stat tracked when added to the system.
2. Now, we can add two stat definitions under the `Relationship Stats` dropdown. They should look like the image below. Please note that the choice of `-50` to `50` as the stat interval is entirely arbitrary. Feel free to make the interval fit your specific game.
![Screenshot of relationship stats in the Unity Inspector](./images/relationship_stats_screenshot.png) -->

### Step 3: Add character agents

Next, let's add some character agents to the scene to see their stats and relationships. Internally, TDRS stores agents and their relationships as nodes and edges in a directed graph. In this step we create a new character. However, you could modify an existing character, assuming they are represented as an independent GameObject.

1. Start by creating an empty GameObject in the scene hierarchy. Let's name this character "Ameera".
2. Add a new `SocialAgent` component to the GameObject. This class serves as the connector between your character and the TDRS.
3. Again, there are a bunch of fields associated with this component.
   - `UID` is the unique ID that we will assign this character in the TDRS
   - `Traits` displays runtime trait information
   - `Stats` displays runtime character stat information
   - `Relationships` displays runtime information about this character's outgoing relationships (how they feel about others).
   - `Event Listeners` are an experimental feature that allows users to call methods when traits are added or removed from a character.
   - **Note:** Only the  UID and event listeners are editable. All other fields are populated at runtime and are not editable in the Inspector. We will discuss how to initialize these values
4. Set the `UID` field to be `ameera`.
5. Click the Play button at the top of the editor window.

### Step 3: Configuring initial traits, stats, and relationships

**TBD**

<!-- TRDS allows users to provide an initialization file to the `TDRSManager` with information about what entities (characters) exist in the world and information about the relationships between them. The initialization file is how you will be able to say what traits a character has at the start of the game, how they feel about other characters, and what traits their relationships have. Initialization files are written in YAML, a JSON superset that is a little easier to visually parse as a designer.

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
8. You can create GameObjects for Lily and Jamal to see their data. -->

### Step 4: Create new traits

Traits are the bread and butter of TDRS (hence the name Trait-Driven Relationship System). As a game designer, you will use traits to mark characters/relationships and apply stat buffs.

Traits are defined using YAML files. Each file can contain one or more trait definitions. All definitions are loaded into the `TraitLibrary` by dragging their text asset in the Unity Project explorer to an empty list slot in the `Trait Definitions` field on a `TraitLibrary` component.

Below are sample trait definitions for two traits. Each trait definition starts with the trait ID followed by a colon. Then, all information pertaining to that trait is indented and provided as key-value pairs. Please refer to this [YAML Cheatsheet](https://quickref.me/yaml) if you need help understanding something.

You can read more about traits on the [Traits Page](./Traits.md).

```yaml
- traitID: awkward
  displayName: Awkward
  description: This character struggles with social interactions and comes across as clumsy.
  effects:
    - DecreaseAgentStat ?owner Sociability 3
  socialRules:
    - effects:
        - DecreaseRelationshipTrait ?owner ?other Friendship 2
  conflictsWith:
    - charismatic

- traitID: ambitious
  displayName: Ambitious
  description: This character is driven by ambition and seeks to achieve great success.
  effects:
    - IncreaseAgentStat ?owner Sociability 2
  conflictsWith:
    - lazy
```
