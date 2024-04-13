A ***preset*** is a configuration of a ***component*** type with a set of properties or parameters. They are useful for defining common visual setup for components without having to define them over and over again in the components themselves.

# Creating a Preset Asset
To create a preset asset, either go to *Assets* → *Create* → *Hackbox* → *Preset*, or right-click in the assets window, and go to *Create* → *Hackbox* → *Preset*, and then name the preset appropriately:

![image](https://user-images.githubusercontent.com/807467/179369535-a9f48ed4-2dbc-44cd-9787-69f11d03659c.png)

You can then edit the properties of the preset by selecting it in the assets and viewing the properties in the Inspector:

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/6127d410-47d4-4645-9b66-1af5da949aaf)

## Type
There are several different preset/component types to choose from, each exhibiting different visual behaviour. The types available are:
- **Text**, basic text display
- **Text Input**, text input
- **Buzzer**, simple buzzer button
- **Button**, button
- **Choices**, set of button options
- **Range**, number/slider input

Specify the type for the preset by editing it in the Inspector. More information about each type is available [here](/ashbash1987/hackbox-unity/wiki/Component-Types).

## Parameter List
There are many parameters you can adjust on a preset to give them a specific appearance and behaviour, such as `color`, `background`, `text`, `event`, `value`, etc.

To add parameters to a preset in the Inspector:
- Select the parameter to add in the dropdown then hit the ***+*** button to insert it into the parameter list box

![image](https://user-images.githubusercontent.com/807467/179369737-c23a9728-a9e6-4e8b-acef-48aed3c06855.png)

- Edit the parameter properties that appear in the parameter list box

![image](https://user-images.githubusercontent.com/807467/179369820-91935c35-f597-4cbb-af5c-2419015d17ee.png)

# Creating a Preset in code
To create a preset in code, use [ScriptableObject.CreateInstance](https://docs.unity3d.com/ScriptReference/ScriptableObject.html) and then tweak the properties like so:
```cs
Hackbox.UI.Preset preset = ScriptableObject.CreateInstance<Hackbox.UI.Preset>();
preset.Add("color", Color.white);
preset.Add("background", "#000000");
preset.Add("text", "Hello world!");
```

# Using a Preset
To use a preset, you should specify it as the preset on a `UIComponent` entry within a `State` object. This can be done either by:

- Setting the preset property in the Inspector:

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/19fa94e0-6245-4206-b27b-47b0a0ed6ae0)

- Setting `Preset` in code:

```cs
Hackbox.State someState;
Hackbox.UI.UIComponent component = someState["someComponent"];
component.Preset = myPreset;
```

# Parameters
Go to the [Parameters Reference](/ashbash1987/hackbox-unity/wiki/Parameters-Reference) page to learn more about each parameter and how it controls the appearance or behaviour of the preset/component.