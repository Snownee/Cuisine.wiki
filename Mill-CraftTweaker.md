# Importing

```
import mods.cuisine.Mill;
```

# Add Recipes

```
void add(IIngredient input, ILiquidStack inputFluid, IItemStack output, ILiquidStack outputFluid);
```

# Remove Recipes By ID

```
void remove(string identifier);
```

# Remove Recipes By Input

```
void remove(IItemStack input, ILiquidStack inputFluid);

void remove(IOreDictEntry input, ILiquidStack inputFluid);
```

# Clear Recipes

```
void removeAll();
```
