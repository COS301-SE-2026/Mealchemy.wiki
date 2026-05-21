## Design Patterns

Mealchemy uses selected object-oriented design patterns to support modularity, extensibility, and maintainability.

### Strategy Pattern

The Strategy Pattern is used for recommendation and ingredient substitution logic. Mealchemy may need to support different recommendation strategies depending on the user’s pantry, dietary restrictions, flavour profile, nutritional goals, or discovery history.

Instead of hardcoding one recommendation algorithm, the system can define a common recommendation strategy interface and provide different implementations, such as:
- Pantry-based recommendation strategy
- Preference-based recommendation strategy
- Nutrition-aware recommendation strategy
- Discovery-history recommendation strategy

This allows the recommendation engine to switch or combine strategies without changing the rest of the system.

### Factory Method Pattern

The Factory Method Pattern is used where the system needs to create different objects that share a common parent type.

In Mealchemy, this applies to vault creation. A vault may be one of the following types:
- Private Vault
- Shared Vault
- Global Vault

Instead of creating each vault type manually throughout the codebase, a vault factory can create the correct vault type based on the requested vault category. This matches the domain model where `Vault` is specialised into `Private`, `Shared`, and `Global`.

The same pattern can also be applied to user role creation, where a user may be created as a general user or an admin.

### Template Method Pattern

The Template Method Pattern can be used for recipe processing workflows. Recipes may come from different sources, such as manually uploaded recipes, generated recipes, or community recipes, but they still follow the same overall processing steps:

1. Validate recipe details.
2. Process recipe ingredients.
3. Process recipe steps.
4. Save the recipe.
5. Add the recipe to a vault or folder.

The shared workflow can be defined in a base recipe-processing class, while source-specific steps can be implemented by subclasses.

### Observer Pattern

The Observer Pattern is useful where one change should trigger updates in dependent parts of the system.

In Mealchemy, pantry updates affect other features such as recipe recommendations and shopping lists. For example, when a pantry ingredient quantity changes, the system may need to update ingredient availability, recipe coverage, and generated shopping list suggestions.

Using an observer-style approach helps keep dependent features updated without tightly coupling every feature directly to pantry management.

### Adapter Pattern

The Adapter Pattern can be used for external service integration. Mealchemy may use external systems for AI recommendation support, nutritional data, shopping or pricing information, and media storage.

Each external service may expose data differently. Adapters can convert external responses into the internal format expected by Mealchemy. This prevents external API changes from spreading throughout the rest of the codebase.