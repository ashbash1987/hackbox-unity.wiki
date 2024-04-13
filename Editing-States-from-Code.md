Here are some of the operations that you can apply to edit a state object.

# Changing Theming
```cs
Hackbox.State someState;
someState.Theme = newTheme;
```

# Changing Header
```cs
Hackbox.State someState;
someState.HeaderText = "New header text";
someState.HeaderBackground = "#ffffff";
someState.HeaderColor = Color.black;
```

# Adding Components

# Removing Components

# Changing Component Parameters

```cs
//Example of getting a component from a state
Hackbox.UIComponent someComponent = state["Some component name"];
/* OR */
Hackbox.UIComponent someComponent = state.GetComponent("Some component name");

//Example of getting a component value from a component object and updating the value of it
ColorParameter someColorParameter = someComponent.GetParameter<ColorParameter>("color");
someColorParameter.Value = Color.red;

//Example of setting a component value from a component object
Hackbox.UIComponent someComponent = state["Some component name"];
someComponent.SetParameterValue<Color>("color", Color.blue);

//Example of updating a component parameter
state.SetComponentParameterValue<Color>("Some component name", "color", Color.blue);
```