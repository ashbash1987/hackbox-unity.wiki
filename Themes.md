A ***theme*** describes the basic theming of a member's screen. It can define the default background colors and text colors of the Header and Main sections of the ***UI***.

# Creating a Theme Asset
To create a theme asset, either go to *Assets* → *Create* → *Hackbox* → *Theme*, or right-click in the assets window, and go to *Create* → *Hackbox* → *Theme*, and then name the theme appropriately:

![image](https://user-images.githubusercontent.com/807467/179369159-41a06c51-7d4f-4f9c-a72e-b5c333cee4a8.png)

You can then edit the properties of the theme by selecting it in the assets and viewing the properties in the Inspector:

![image](https://user-images.githubusercontent.com/807467/179369219-08a1be15-e3a6-4122-887c-50118b915e77.png)

# Creating a Theme in code
To create a theme in code, use [`ScriptableObject.CreateInstance`](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) and then tweak the properties like so:
```cs
Hackbox.Theme theme = ScriptableObject.CreateInstance<Hackbox.Theme>();

//...

theme.HeaderTextColor = Color.white;
theme.HeaderBackgroundColor = Color.black;
theme.MainBackgroundColor = Color.black;
```

# Using a Theme
To use a theme, you should specify it as the theme on a `State` object. This can be done either by:

- Setting the theme property of a state in the Inspector:

![image](https://user-images.githubusercontent.com/807467/179369357-7305a119-4c12-4464-8847-0c62ebca4394.png)

- Setting `Theme` in code:
```cs
Hackbox.State someState;
someState.Theme = myTheme;
```