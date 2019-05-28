# Importing

```
import mods.cuisine.BasinThrowing;
```

# Add Recipes

```
void add(IIngredient input, ILiquidStack inputFluid, IItemStack output);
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
