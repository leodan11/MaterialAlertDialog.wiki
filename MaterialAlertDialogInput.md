Create and display a dialog box with the basics of entering data.

# Usage

![](https://github.com/leodan11/MaterialAlertDialog/blob/master/art/bitmap_material_alert_dialog_input.jpg)


In code:

```kotlin
MaterialAlertDialogInput.Builder(context)
                    .setIcon(R.drawable.ic_baseline_light_mode)
                    .setTitle("Lorem Ipsum")
                    .setMessage("What is Lorem Ipsum?")
                    .setCancelable(false)
                    .setPositiveButton(null, R.drawable.ic_baseline_close) { dialog, contentValue ->
                        TODO("Not yet implemented")
                    }
                    .create()
                    .show()
```

# Types
There are different types you can use
1. `MaterialAlertDialog.InputType.DECIMAL_NUMBER`. Displays a text entry of type decimal number.
2. `MaterialAlertDialog.InputType.EMAIL`. Displays an email type text entry.
3. `MaterialAlertDialog.InputType.NUMBER`. Displays a numeric text entry.
4. `MaterialAlertDialog.InputType.PASSWORD`. Displays a password type text entry.
5. `MaterialAlertDialog.InputType.PHONE`. Displays a phone number type text entry.
6. `MaterialAlertDialog.InputType.TEXT`. Displays a text entry.


# Attributes

MaterialAlertDialogInput offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|:---:|:---:|:---:|:---:|:---:|
| Builder  | Creates a builder for an alert dialog that uses the default alert dialog theme  | `Context`  | N/A  | `Builder()`  |
| Icon  |  Set the drawable resource to be used in the icon  | `Int`  | N/A   | `setIcon()`  |
| Icon Tint Color  | Set background tint for icon  | `Int` or `rgb(R,G,B)`   | N/A  | `setIconTintColor()`  |
| Icon Tint Color  | Set background tint for icon  | `IntRes`   | N/A  | `setIconTintColorRes()`  |
| Title  | Set the title displayed  | `String`, `Int`  | N/A  | `setTitle()`  |
| Message  | Sets the message to display  | `String`, `Int`  | N/A  | `setMessage()`  |
| CounterMaxLength  | Set counter-max length | `Int`  | N/A  | `setCounterMaxLength()`  |
| StartIcon  | Set an icon at the start  | `(@DrawableRes, String, listener?)`  | N/A  | `setStartIconLayoutInput()`  |
| EndIcon  | Set an icon at the end  | `(@DrawableRes, String, listener?)`  | N/A  | `setEndIconLayoutInput()`  |
| InputBase  | Set inputs to be displayed  | `InputAlertDialog`  | `MaterialAlertDialog.InputType.TEXT`  | `setInitInput()`  |
| Cancelable  | Sets whether the dialog is cancelable or not  | `Boolean`  | `false`  | `setCancelable()`  |
| PositiveButton  | Set a listener to be invoked when the positive button of the dialog is pressed  | `null`, `String` or `Int`  | N/A  | `setPositiveButton()`  |
| NegativeButton  | Set a listener to be invoked when the negative button of the dialog is pressed  | `null`, `String` or `Int`  | N/A  | `setNegativeButton()`  |
| create  | Creates an MaterialAlertDialogInput with the arguments supplied to this builder  | -  | -  | `create()`  |
| show  | Start the dialog and display it on screen  | -  | -  | `show()`  |


If you want to add more functionality to dialog events, you can use the following methods to capture the actions.
* When the `dismiss` option is called from the dialog box, you can use the `setOnDismissListener` method to perform additional actions.
* When the `cancel` option is called from the dialog box, you can use the `setOnCancelListener` method to perform additional actions.
* When the `show` option is called from the dialog box, you can use the `setOnShowListener` method to perform additional actions.