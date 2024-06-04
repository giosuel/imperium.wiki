# Insights API
Insights are the panels next to game objects. They are meant to provide dynamic insights into an object's variables and state.


Insights can be dynamically added, removed and adjusted at runtime or by other mods.

![Entity Insights of a Jester](https://gcdnb.pbrd.co/images/J6REDbILfXCZ.png?o=1)

```csharp
Imperium.API.Visualization.InsightsFor<EnemyAI>()
    .SetNameGenerator(entity => entity.entityInfo.entityName)
    .SetIsDeadGenerator(player => entity.isEnemyDead)
    .RegisterInsight("Health", entity => $"{entity.enemyHP} HP")
    .SetConfigKey("Entities");
```