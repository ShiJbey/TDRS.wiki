# Welcome to the wiki for Unity-TDRS

**Unity-TDRS** is a toolkit for modeling dynamic character relationships for life sims, dating sims, visual novels, and adventure games in Unity. It enables game developers to track relationships between social entities (NPCs, players, factions, etc.). Designers can create and tag relationships and characters with various traits that modify how characters feel about each other. Also, they can dispatch various events that change relationships and build interpersonal histories between characters. Game designers can leverage this package for NPC decision-making, customizing dialogue, and adding a semblance of social intelligence.

This wiki contains documentation and examples of how to use Unity-TDRS.

## Getting Started

### Installing TDRS

To Add TDRS to your Unity project, you will need to download the latest release of the package from GitHub. TDRS is not available in the Unity Asset store. You can find all releases on [Unity-TDRS GitHub Releases page](https://github.com/ShiJbey/Unity-TDRS/releases). Please follow the steps below.

1. Find your desired release.
2. Download the `unity-tdrs_<VERSION>.tar.gz` from under the `Assets` dropdown (\<VERSION\> should be the release version you intend to download).
3. Open your project in Unity
4. Navigate to `Window > Package Manager` in the top menu.
5. Click the `+` icon in the top left and select `Add package from tarball...`.
6. Find and select the downloaded tarball
7. You should now see Unity-TDRS appear in the Unity Package Manager window with a version number matching the version you downloaded.
8. Close the Package Manager window

### Adding a TDRSManager to your Unity scene

All relationships, traits, and stats are managed by a single `TDRSManager` script instance. This script needs to be present within the scene for everything to work properly. The following are instructions for adding it to an empty GameObject. This is not a requirement. It is up to you to determine how your various manager scripts are organized. `TDRSManager` can live along side other components without interference.

1. Right-click within the Scene Hierarchy and select `Create Empty` to create an empty GameObject.
2. Rename the GameObject to "TDRSManager" so that it is easy for you to find. This name is not a requirement.
3. In the Inspector, click the `Add Component` button and type "TDRSManager" in the search bar.
4. Select the "TDRS Manager" option, and this will add a new instance of this script to the GameObject. There are a bunch of fields to this component. Don't worry about all of these right now. You will learn about them later.

### Specifying default character and relationship stats

At this point, you can start adding characters, but things will be pretty bland. Let's add some default character and relationships stats. TDRS has an internal stat system to track various facets of characters and relationships that might affect social dynamics. For the purposes of this tutorial, lets give characters a single `sociability` stat and give relationships stats to track `friendship` and `romance`.

1. Under the `TDRS Manager` script click the dropdown for `Entity Stats`. This is where we enter information about the stats tracked for characters. The following image shows our new sociability stat. Each stat has a name, a base value, a maximum value, a minimum value, and a flag indicating if the stat value should be rounded to an integer after calculation.
![Screenshot of Sociability stat in the Unity Inspector](./images/sociability_screenshot.png)
All characters will automatically have this stat tracked when they are added to the system.
2. Now we can add two stat definitions under the `Relationship Stats` dropdown. They should look like the image below. Please note that the choice of `-50` to `50` as the stat interval is completely arbitrary. Feel free to make the interval fit your specific game.
![Screenshot of relationship stats in the Unity Inspector](./images/relationship_stats_screenshot.png)

### Adding characters

Next, lets add some characters to the scene so that we can see their stats and relationships. Internally, TDRS stores character and their relationships as nodes and edges in a directed graph. Each node has a unique ID and use this ID to access relationship system information from external GameObjects. This tutorial shows how you can hook your characters into the TDRS.

1. Start by creating an empty GameObject in the scene hierarchy. Let's name this character "Ameera". If you already have an existing character in the scene, you can start with them.
2. Add a new `TDRS Entity` component to the GameObject. This class is the serves as the connector between your character and the TDRS.
3. Again, there are a bunch of fields associated with this component.
   - `Entity ID` is the unique ID that we will assign this character in the TDRS
   - `Traits` displays runtime trait information
   - `Stats` displays runtime character stat information
   - `Relationships` displays runtime information about this character's outgoing relationships (how they feel about other people).
   - `Event Listeners` are an experimental feature that allow users to call methods when traits are added or removed from a character.
   - **Note:** Only the entity ID and event listeners are editable. All other fields are populated at runtime and are not editable in the Inspector. We will discuss how to initialize these values
4. Set the `Entity ID` field to be `ameera`.
5. Click the Play button at the top of the editor window.
6. The `Stats` field should contain an entry for `Sociability`. Remember, these fields are not editable. They only reflect the information inside the system.

### Configuring initial traits, stats, and relationships

TRDS allows users to provide an initialization file to the `TDRSManager` with information about what entities (characters) exist in the world and information about the relationships between them. The initialization file is how you will be able to say what traits a character has at the start of the game, how they feel about other characters, and what traits their relationships have. Initialization files are written in YAML which is a JSON superset that is a little easier to visually parse as a designer.

1. Create a new `tdrs_init.yaml` file (the name is arbitrary) and put it in your `Assets` folder. I find this is easiest to do if you use VSCode.
2. Open the file in your text editor of choice.
3. Below is YAML a configuration for Ameera. It gives them a base sociability stat of `28`.

```yaml
ameera:
  base_stats:
    Sociability: 28
```

4. Now, let's give Ameera some relationships. We don't have to create new GameObjects for these characters. Specifying them in the file is enough. However, if we ever wanted to associate GameObjects with these other characters we could follow the same steps we took with Ameera. Lets give Ameera two friends, Lily and Jamal. Their friendship scores are going to be 25, with a little romance between Ameera and Jamal.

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
7. Notice that we defined relationships twice. In TDRS relationships are directed. Which means they have an owner and a target. So, in this example we have to define the relationship from Ameera to Lily and Lily back to Ameera.
8. You can create GameObjects for Lily and Jamal to see their data.

### Creating new traits

TODO

### Working with social rules

TODO

### (Advanced) Creating new effects

1. Create a new traits YAML file in your `Assets` directory.
2. TODO...
3. Change the name of the effect_type in the scriptable object's inspector. This name will be the name that users supply to the `type` attribute when specifying effects in YAML.
4. Add the scriptable object to the `Effect Factories` list in the `TDRSManager` inspector.
5. The effect is now available to use when specifying trait effects.

### (Advanced) Creating new preconditions

In addition to creating new IEffect types, users can also create custom IPrecondition types for making more expressive social rules. This process is identical to the process for creating new effects, except that we are working with preconditions.

When your new Factory type is created, be sure to add it to the `TDRSManager` under the `Precondition Factories` field.
