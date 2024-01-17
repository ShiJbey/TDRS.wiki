# Custom Effect Types

Users can define custom effect types that are applied by social events and traits. This process requires creating new effect and factory classes. This page takes users though a tutorial of this process. The tutorial uses the built-in `AddAgentTrait` as an example.

## Step 0: Understanding the structure of an effect

Before we get started, let's review how effects are specified by a game designer and subsequently instantiated at runtime by the game engine. Effects are specified as a single string (text) value containing the name of the effect followed by some number of parameter values, all separated by spaces. When we need to instantiate and effect, we take this string, divide it into its parts and pass these parts to the effect factory responsible for constructing effects of the given type.

![Structure of an effect](./images/EffectConstruction.jpg)

## Step 1: Create a new effect class

Effects are classes that implement the `IEffect` interface which requires a class to define `Apply()` and `Remove()` methods. These methods handle applying and undoing the effects of the effect. TDRS does not enforce a specific constructor format or set of class fields. Those are left to the discretion of the end-user.

```csharp
// AddAgentTrait.cs

public class AddAgentTrait : IEffect
{
    protected SocialAgent m_agent;
    protected string m_traitID;
    protected int m_duration;

    public AddAgentTrait(
        SocialAgent agent,
        string traitID,
        int duration
    )
    {
        m_agent = agent;
        m_traitID = traitID;
        m_duration = duration;
    }

    public void Apply()
    {
        m_agent.AddTrait(m_traitID, m_duration);
    }

    public void Remove()
    {
        // Trait additions are permanent
        return;
    }

    public override string ToString()
    {
        return $"AddAgentTrait {m_agent.UID} {m_traitID} {(m_duration == -1 ? "" : m_duration)}";
    }
}
```

## Step 2: Create a custom factory class

The factory is responsible for translating the effect call in the trait/event definition to a runtime instance of the effect. Each factory must inherit from the `EffectFactory` class, which is an abstract MonoBehavior class that requires we provide implementations for the `EventName` property and the `CreateInstance()` method. The code below is defines the factory for the `AddAgentTrait` effect. When defining your own factories, please remember:

1. The `EffectName` property should return the name of the effect that we want this factory to correspond to. For example, if someone uses the effect `AddAgentTrait ?owner dubious 5`, then the factory with an `EventName` of "AddAgentTrait" will be selected to instantiate the effect.

2. The `CreateInstance()` method is responsible for creating a specific effect instance. It accepts two parameters: a binding context and the arguments to the effect call as an array of strings. The context contains binding information to help convert variables in the effect call, in this case `?owner`, to instances of social agents within the game.

3. Use the `System.ArgumentException` class when something goes wrong in the factory. All the parameters are passed as strings. So the factory must parse any numerical or boolean values. So, when things go wrong, you need to provide adequate error messaging to help track down the issue. `ArgumentException` is caught by the TDRS' internal code and re-raised with additional information to help with debugging.

4. Separate your effect class and factory class into separate files. Unity sometimes has issues with multiple classes in a single file, especially when one class derives from `MonoBehaviour`.

```csharp
// AddAgentTraitFactory.cs

public class AddAgentTraitFactory : EffectFactory
{
    public override string EffectName => "AddAgentTrait";

    public override IEffect CreateInstance(
        EffectBindingContext ctx,
        params string[] args
    )
    {
        if (args.Length < 2)
        {
            string argStr = string.Join(" ", args);

            throw new System.ArgumentException(
                $"Incorrect number of arguments for 'AddAgentTrait {argStr}'. "
                + $"Expected at least 2 but was {args.Length}."
            );
        }

        string agentVar = args[0];
        string traitID = args[1];
        int duration = -1;

        if (!ctx.Engine.HasAgent(ctx.Bindings[agentVar]))
        {
            throw new System.ArgumentException(
                $"No Agent found with ID: {ctx.Bindings[agentVar]}"
            );
        }

        if (args.Length >= 3)
        {
            if (!int.TryParse(args[2], out var value))
            {
                throw new System.ArgumentException(
                    $"Expected integer as 3rd argument but was '{args[2]}'"
                );
            }
            duration = value;
        }


        return new AddAgentTrait(
            ctx.Engine.GetAgent(ctx.Bindings[agentVar]),
            traitID,
            duration
        );
    }
}
```

## Step 3: Create an instance of the factory in the Unity Editor

TDRS Uses a Unity-style variant of the factory software design pattern to make effects work. Each factory is implemented as a separate MonoBehaviour, and we add them as components to the same GameObject that has the `EffectFactories` component.

The `EffectFactories` class looks for all factories when it is initialized and these factories are leveraged by the social engine at runtime.

![unity editor screenshot](./images/effect_factory_inspector.png)

## Step 4: Use the effect

Add your new effect to a new or existing trait/social event!
