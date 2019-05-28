# Importing

```
import mods.cuisine.AxeChopping;
```

# Add Recipes

```
void AxeChopping.add(IItemStack input, IItemStack output);

void AxeChopping.add(IOreDictEntry input, IItemStack output);
```

# Remove Recipes By ID

```
void AxeChopping.remove(string identifier);
```

# Remove Recipes By Input

```
void AxeChopping.remove(IItemStack input);
```

# Remove Recipes By Output

```
void AxeChopping.removeByOutput(IIngredient output);
```

# Clear Recipes

```
void AxeChopping.removeAll();
```

# Determine If Axe Chopping Is Enabled

The result is set in configuration file.

```
boolean AxeChopping.isEnabled();
```

# Get Default Planks Output

The result is set in configuration file.

```
int AxeChopping.getDefaultPlanksOutput();
```

# Get Default Stick Output

The result is set in configuration file.

```
int AxeChopping.getDefaultStickOutput();
```