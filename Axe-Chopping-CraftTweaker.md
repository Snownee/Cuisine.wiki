# Importing

```
import mods.cuisine.AxeChopping;
```

# Add Recipes

```
AxeChopping.add(IItemStack input, IItemStack output);

AxeChopping.add(IOreDictEntry input, IItemStack output);
```

# Remove Recipes By ID

```
AxeChopping.remove(string identifier)
```

# Remove Recipes By Input

```
AxeChopping.remove(IItemStack input)
```

# Remove Recipes By Output

```
AxeChopping.removeByOutput(IIngredient output)
```

# Clear Recipes

```
AxeChopping.removeAll()
```

# 
