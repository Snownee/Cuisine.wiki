# Importing

```
import mods.cuisine.Mortar;
```

# Add Recipes

```
void add(IIngredient[] inputs, IItemStack output, int step);
```

# Remove Recipes By ID

```
void remove(string identifier);
```

# Remove Recipes By Input

```
void remove(IItemStack[] inputs);
```

# Remove Recipes By Output

```
void removeByOutput(IIngredient output);
```

# Clear Recipes

```
void removeAll();
```
