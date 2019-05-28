# Importing

```
import mods.cuisine.BasinSqueezing;
```

# Add Recipes

```
void add(IIngredient input, ILiquidStack output, IItemStack extraOutput = null);
```

Example:

```
BasinSqueezing.add(<mymod:grape>, <mymod:grape_juice> * 500, <mymod:grape_seed> * 2);
// grape seeds will pop up from basin
```

# Remove Recipes By ID

```
void remove(string identifier);
```

# Remove Recipes By Input

```
void remove(IItemStack input, ILiquidStack inputFluid);
```

# Clear Recipes

```
void removeAll();
```
