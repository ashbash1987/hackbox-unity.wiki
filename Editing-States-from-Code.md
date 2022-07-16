//TODO

```cs
//Example of getting a component from a state
Hackbox.UIComponent someComponent = state["Some component name"];
/* OR */
Hackbox.UIComponent someComponent = state.GetComponent("Some component name");

//Example of setting a component value from a component object
Hackbox.UIComponent someComponent = state["Some component name"];
someComponent.SetParameterValue<Color>("textColor", Color.blue);

//Example of updating a component parameter
state.SetComponentParameterValue<Color>("Some component name", "textColor", Color.blue);
```