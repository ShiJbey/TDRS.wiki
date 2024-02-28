# How to create social rules using ScriptableObjects

This guide covers how to define new social events using [Unity ScriptableObjects](https://docs.unity3d.com/Manual/class-ScriptableObject.html). This is an alternative authoring path to using [[YAML files|Create Social Rules Using YAML]].

1. Right-click in the Project window and select `Create > TDRS > Social Rule`
2. Name the new asset whatever you wish.
3. Set the desired social rule fields (described below).
4. Add the social rule to the `Social Rules` list on the `SocialEngineController` within your scene.
5. The rule should now trigger on agent relationships that meet it's preconditions.

## Social rule fields

- `description`: A description of the rule. The description use TDRS's string template syntax to substitute the UIDs of the owner and target.
- `precondition`: A list of RePraxis query statements to run against on the social engine's database. The `?owner` and `?target` variables are pre-bound to the UIDs of the relationship instance that is being evaluated against this rule. You can read more about writing queries
- `modifiers`: Stat buffs to apply to the relationship instance between the `?owner` and the `?target`.

## Example social rule asset

![Screenshot of Social Rule ScriptableObject](./images/social_rule_so.png)
