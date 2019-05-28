# Importing

```
import mods.cuisine.BasinHeating;
```

# Add Recipes

```
void add(ILiquidStack input, IItemStack output, int heatValue = 1);
```

Parameter | Type | Comment
--------- | ---- | -------
input     | ILiquidStack | liquid to be heated
output    | IItemStack | item popped up from basin
heatValue | int  | (optional. 1 by default) lowest strength of the heat source.<br>for example:<br>0 = daylight (can be disabled in config)<br>1 = torch<br>3 = fire<br>4 = lava

# Remove Recipes By ID

```
void remove(string identifier);
```

# Remove Recipes By Input

```
void remove(ILiquidStack input);
```

# Clear Recipes

```
void removeAll();
```
