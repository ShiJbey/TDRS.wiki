# Custom Effect Types

Users can define custom effect types for use in social events and traits. This process requires creating a new effect class that implements the `IEffect` interface and a new EffectFactory MonoBehaviour that makes instances of the custom effect. This page takes you though a brief tutorial of creating effect types using the `AddAgentTrait` effect that comes built into TDRS

## Step 1: Create a new effect class

Each effect is a class that implements the `IEffect` interface. This means that the effect has to define `Apply()` and `Remove()` methods that handle applying and undoing the effects of the effect. You're free to define whatever parameters are needed by the effect constructor. The factory implemented in the next step will handle all that.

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

TDRS Uses a Unity-style variant of the factory software design pattern to make effects work. Each factory is implemented as a separate MonoBehaviour, and we add them as components to the same GameObject that has the `EffectFactories` component. Each factory must inherit from the `EffectFactory` class, which is an abstract MonoBehavior class that requires we provide implementations for the `EventName` property and the `CreateInstance()` method.

`EffectName` should return the name of the effect that we want this factory to correspond to. For example, if someone uses the effect `AddAgentTrait ?owner dubious 5`, then the factory with an `EventName` of "AddAgentTrait" will be selected to instantiate the effect.

`CreateInstance` is responsible for creating a specific effect instance. It accepts two parameters: a binding context and the arguments to the effect call as an array of strings. The context contains binding information to help convert variables in the effect call, in this case `?owner`, to instances of social agents within the game.

The code below is for one of the effect types that come built-in with TDRS. Please remember to use the `System.ArgumentException` class when something goes wrong in the factory. This exception is caught by the system's code and re-raised with additional information to help with debugging. Also, make sure you separate your class and factory into separate files. Unity sometimes has issues with multiple classes in a single file, especially when one class derives from `MonoBehaviour`. 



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