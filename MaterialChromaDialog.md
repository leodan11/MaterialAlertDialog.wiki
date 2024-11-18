Create and display a dialog box where you can select a color.

# Usage

<img alt="MaterialAlertDialogInput" src="https://github.com/leodan11/MaterialAlertDialog/blob/master/art/bitmap_material_alert_dialog_chroma.png" width="200" height="400">


In code:

```kotlin
MaterialChromaDialog.Builder()
                    .initialColor(Color.BLUE)
                    .colorMode(ColorMode.HSV)
                    .onColorSelected(object :ColorSelectListener {
                        override fun onColorSelected(color: Int) {
                            buttonActionChroma.setBackgroundColor(color)
                        }
                    })
                    .create()
                    .show(FragmentManager, "ChromaDialog")
```

# Mode
Choose the mode to start with:

* `ColorMode.ARGB`
* `ColorMode.RGB`
* `ColorMode.HSV`


# Attributes

MaterialAlertDialogInput offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|:---:|:---:|:---:|:---:|:---:|
| Builder  | Creates a builder for an alert dialog that uses the default alert dialog theme | - | - | `Builder()` |
| initialColor  |  Default color selected in dialog | `Int` | N/A  | `initialColor()` |
| colorMode  | Defines the mode to select color  | `ColorMode`  | N/A  | `colorMode()` |
| onColorSelected | Set a listener to be invoked when the positive button of the dialog is pressed | `ColorSelectListener` | N/A | `onColorSelected()` |
| create  | Creates an MaterialAlertDialogInput with the arguments supplied to this builder | - | - | `create()` |
| show  | Start the dialog and display it on screen  | (`FragmentManager`, `String`) | N/A | `show()` |

