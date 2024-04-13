Here are some of the operations that you can apply to edit a state object.

# Changing Theming
```cs
//Hackbox.State someState;
someState.Theme = newTheme;
```

# Changing Header
```cs
//Hackbox.State someState;
someState.HeaderText = "New header text";
someState.HeaderBackground = "#ffffff";
someState.HeaderColor = Color.black;
```

# Adding Components
```cs
//Hackbox.State someState;
Hackbox.UI.UIComponent myComponent = new Hackbox.UI.UIComponent(myPreset);
myComponent.Add("text", "Overidden");
someState["myComponent"] = myComponent;
```
```cs
//Hackbox.State someState;
someState["myComponent"] = new Hackbox.UI.UIComponent(myPreset);
someState["myComponent", "text"] = new Hackbox.Parameters.StringParameter("Overridden text");
```
```cs
//Hackbox.State someState;
someState.Add("myComponent", new(myPreset)
{
    { "text", "Overridden text" }
});
```
# Removing Components
```cs
//Hackbox.State someState;
someState.Remove("myComponent");
```
```cs
//Hackbox.State someState;
someState.RemoveAt(2);
```

# Changing Component Parameters
```cs
//Hackbox.State someState;
//By name
someState["myComponent"]["text"] = new Hackbox.Parameters.StringParameter("Overridden text");
someState["myComponent"]["color"] = new Hackbox.Parameters.ColorParameter(Color.black);
//By index
someState[0]["text"] = new Hackbox.Parameters.StringParameter("Overridden text");
someState[0]["color"] = new Hackbox.Parameters.ColorParameter(Color.black);
```
```cs
//Hackbox.State someState;
//By name
someState["myComponent", "text"] = new Hackbox.Parameters.StringParameter("Overridden text");
someState["myComponent", "text"] = new Hackbox.Parameters.ColorParameter(Color.black);
//By index
someState[0, "text"] = new Hackbox.Parameters.StringParameter("Overridden text");
someState[0, "text"] = new Hackbox.Parameters.ColorParameter(Color.black);
```
```cs
//Hackbox.State someState;
//By name
someState.SetComponentParameterValue("myComponent", "text", "Overridden text");
someState.SetComponentStyleParameterValue("myComponent", "color", Color.black);
//By index
someState.SetComponentParameterValue(0, "text", "Overridden text");
someState.SetComponentStyleParameterValue(0, "text", Color.black);
```
```cs
//Hackbox.State someState;
//By name
someState["myComponent"].SetParameterValue("text", "Overrridden text");
someState["myComponent"].SetStyleParameterValue("color", Color.black);
//By index
someState[0].SetParameterValue("text", "Overridden text");
someState[0].SetStyleParameterValue("color", Color.black);
```
```cs
//Hackbox.State someState;
//By name
someState["myComponent"].Add("text", "Overrridden text");
someState["myComponent"].Add("color", Color.black);
//By index
someState[0].Add("text", "Overridden text");
someState[0].Add("color", Color.black);
```