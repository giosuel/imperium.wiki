# Insights API
Insights are the panels next to game objects. They are meant to provide dynamic insights into an object's variables and state.

Insights can be added, removed and altered dynamically, at runtime with [Unity Explorer](https://github.com/sinai-dev/UnityExplorer) or by other mods. Insights support inheritance, meaning the insights for the object `JesterAI` will inherit all the insights and properties from `EnemyAI`. Insight keys are unique, meaning registering a second Insight with an existing key will overwrite the existing insight. This also works with inheritance, but replacing an inherited property on a child object will only alter that property on the child objects.

![Entity Insights of a Jester](https://gcdnb.pbrd.co/images/OZk8xvV8aw60.png?o=1)

## Example
```csharp
Imperium.API.Visualization.InsightsFor<EnemyAI>()
    // Sets the function that generates the name of the object.
    .SetNameGenerator(entity => entity.entityInfo.entityName)
    // Sets the function that determines if the object is dead or not.
    .SetIsDeadGenerator(player => entity.isEnemyDead)
    // Registers a new insight generator
    .RegisterInsight("Health", entity => $"{entity.enemyHP} HP")
    // Defines that this object belongs to the "Entities" category.
    .SetConfigKey("Entities");
```