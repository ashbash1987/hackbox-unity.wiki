# Text

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/10433b0e-81d1-4817-8f7c-856060a582e9)

A text label component.

## Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **text** | `string` | The text displayed in the component. Can use markdown to style the text further. | `"Sample Text"` |

## Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"4px solid black"` |
| **borderRadius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"10px"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `"sans-serif"` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"16px"` |
| **margin** | `string` | The margin outside of the component. See [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin). | `"10px 0px"` |
| **padding** | `string` | The padding inside of the component. See [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding). | `"10px"` |
| **width** | `string` | The width of the component. See [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width). | `"auto"` |

# Text Input

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/f92763be-16fd-4174-95d7-918efc9c3537)

A text input component.

## Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **event** | `string` | The name of the event raised by the component on sending text from the member. | `"text"` |
| **persistent** | `bool` | If true, the text input remains persistent on the client to allow the member to send multiple events without having to refresh the state. | `false` |

## Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"2px solid black"` |
| **borderRadius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"0px"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `"sans-serif"` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"30px"` |
| **margin** | `string` | The margin outside of the component. See [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin). | `"10px 0px"` |
| **padding** | `string` | The padding inside of the component. See [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding). | `"10px"` |
| **width** | `string` | The width of the component. See [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width). | `"100%"` |

# Buzzer

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/45d051f3-1261-45cb-8cfb-46dfc65f3533)

A simple buzzer touch button component.

## Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **event** | `string` | The name of the event raised by the component on pressing the buzzer. | `"buzz"` |
| **label** | `string` | The text displayed in the component. | `"BUZZ"` |

## Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"4px solid black"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `""` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"70px"` |
| **height** | `string` | The height of the component. See [height](https://developer.mozilla.org/en-US/docs/Web/CSS/height). | `"300px"` |
| **radius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"70px"` |
| **shadow** | `string` | The shadow effect of the component. See [box-shadow](https://developer.mozilla.org/en-US/docs/Web/CSS/box-shadow). | `"5px 5px #000000"` |
| **hover** | `ParameterList` | The styling of the component when hovered over. | `new ParameterList()` |

# Button

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/78e11e3c-d414-4436-8876-536e37db89d8)

A touch button component.

## Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **event** | `string` | The name of the event raised by the component on pressing the button. | `"buzz"` |
| **label** | `string` | The text displayed in the component. Can use markdown to style the text further. | `"A: 42"` |
| **keys** | `string[]` | The set of keyboard keys that can be pressed as a keyboard shortcut to press this button. See [KeyboardEvent.key](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key) for more information. | `[]` |
| **value** | `string` | The value of the event raised by the component on pressing the button. | `A` |

## Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"4px solid black"` |
| **borderRadius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"10px"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `"sans-serif"` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"16px"` |
| **margin** | `string` | The margin outside of the component. See [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin). | `"10px 0px"` |
| **padding** | `string` | The padding inside of the component. See [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding). | `"10px"` |
| **width** | `string` | The width of the component. See [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width). | `"auto"` |
| **hover** | `ParameterList` | The styling of the component when hovered over. | `new ParameterList()` |

# Choices

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/319deec2-01b1-4415-aa3b-e30988b7d2a1)

A component of multiple touch buttons offered as a set of choices.

## Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **choices** | `List<ChoicesParameter>.Choice` | The set of choices displayed in the component. | `new List<ChoicesParameter.Choice>()` |
| **event** | `string` | The name of the event raised by the component on submitting a choice. | `"buzz"` |
| **multiSelect** | `bool` | If true, then the member will be able to select multiple choices, and a Submit button is added to the layout. | `false` |
| **submit** | `ParameterList` | The properties for the submit button; used when **multiSelect** is set to true. | `new ParameterList()` |

## Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"4px solid black"` |
| **borderRadius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"10px"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `"sans-serif"` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"16px"` |
| **grid** | `bool` | If true, will display the choices in a 2D grid instead of just a vertical stack. | `false` |
| **gridColumns** | `int` | If **grid** is true, the number of columns for the grid of choices. | `2` |
| **gridGap** | `string` | If **grid** is true, the gap between each of the choices in the grid. See [grid-gap / gap](https://developer.mozilla.org/en-US/docs/Web/CSS/gap). | `"10px"` |
| **gridRowHeight** | `string` | If **grid** is true, the height of a row in the grid of choices. See [grid-auto-rows](https://developer.mozilla.org/en-US/docs/Web/CSS/grid-auto-rows). | `"1fr"` |
| **margin** | `string` | The margin outside of the component. See [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin). | `"10px 0px"` |
| **padding** | `string` | The padding inside of the component. See [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding). | `"10px"` |
| **width** | `string` | The width of the component. See [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width). | `"auto"` |
| **hover** | `ParameterList` | The styling of the component when hovered over. | `new ParameterList()` |

## Choice Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **label** | `string` | The text displayed in this choice. Can use markdown to style the text further. | `""` |
| **value** | `string` | The value of the event raised by the component on pressing this choice, or having this choice selected in a multiSelect submission. | `""` |
| **keys** | `string[]` | The set of keyboard keys that can be pressed as a keyboard shortcut to press this button. See [KeyboardEvent.key](https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/key) for more information. | `[]` |
| **style** | `ParameterList` | The style properties for this choice. | `new ParameterList()` |

## Choice Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"4px solid black"` |
| **borderRadius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"10px"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `"sans-serif"` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"16px"` |
| **margin** | `string` | The margin outside of the component. See [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin). | `"10px 0px"` |
| **padding** | `string` | The padding inside of the component. See [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding). | `"10px"` |
| **width** | `string` | The width of the component. See [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width). | `"auto"` |
| **hover** | `ParameterList` | The styling of the component when hovered over. | `new ParameterList()` |

# Range

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/0474333a-1994-4bc4-b407-53e06e3b9176)

A numerical input component with slider.

## Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **event** | `string` | The name of the event raised by the component on sending a number input from the member. | `"buzz"` |
| **max** | `int` | The maximum value of the slider and number input. | `100` |
| **min** | `int` | The minimum value of the slider and number input. | `0` |
| **step** | `int` | The step increment of the slide and number input. | `1` |

## Style Parameters
| Name | Type | Description | Default |
| ---- | ---- | ----------- | ------- |
| **align** | `string` | The alignment of the component (text alignment & content justification). See [text-align](https://developer.mozilla.org/en-US/docs/Web/CSS/text-align) & [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/justify-content). | `"center"` |
| **background** | `string` | The background of the component. See [background](https://developer.mozilla.org/en-US/docs/Web/CSS/background). | `"white"` |
| **border** | `string` | The border of the component. See [border](https://developer.mozilla.org/en-US/docs/Web/CSS/border). | `"2px solid black"` |
| **borderRadius** | `string` | The curving radius of the border of the component. See [border-radius](https://developer.mozilla.org/en-US/docs/Web/CSS/border-radius). | `"0px"` |
| **color** | `UnityEngine.Color` | The color of the text displayed in the component. | `Color.black` |
| **fontFamily** | `string` | The font family of the text displayed in the component. See [font-family](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family). Ensure appropriate font families are defined in the theme. | `"sans-serif"` |
| **fontSize** | `string` | The size of the font of the text displayed in the component. See [font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/font-size). | `"30px"` |
| **margin** | `string` | The margin outside of the component. See [margin](https://developer.mozilla.org/en-US/docs/Web/CSS/margin). | `"10px 0px"` |
| **padding** | `string` | The padding inside of the component. See [padding](https://developer.mozilla.org/en-US/docs/Web/CSS/padding). | `"10px"` |
| **width** | `string` | The width of the component. See [width](https://developer.mozilla.org/en-US/docs/Web/CSS/width). | `"100%"` |

# Sort

![image](https://github.com/ashbash1987/hackbox-unity/assets/807467/319deec2-01b1-4415-aa3b-e30988b7d2a1)

A component of multiple touch buttons offered as a set of choices that need to be sorted or ordered in some way. Basically the same as **Choices**, but the interface works slightly differently.