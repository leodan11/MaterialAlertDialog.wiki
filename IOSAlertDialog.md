Create and display an iOS-style alert dialog.

# Usage

<img alt="IOS AlertDialog" src="https://github.com/leodan11/MaterialAlertDialog/blob/master/art/bitmap_IOS_alert_dialog.png" width="200" height="400">


In code:

```kotlin
IOSAlertDialog.Builder(context)
                    .setTitle("Lorem Ipsum")
                    .setMessage("What is Lorem Ipsum?")
                    .setCancelable(false)
                    .setPositiveButton(null, object : MaterialDialogInterface.OnClickListener {
                        override fun onClick(dialog: MaterialDialogInterface?, whichButton: AlertDialog.UI?) {
                            dialog?.dismiss()
                        }

                    })
                    .setNegativeButton(null, object : MaterialDialogInterface.OnClickListener {
                        override fun onClick(dialog: MaterialDialogInterface?, whichButton: AlertDialog.UI?) {
                            dialog?.dismiss()
                        }

                    })
                    .create()
                    .show()
```


# Attributes

IOSAlertDialog offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|:---:|:---:|:---:|:---:|:---:|
| Builder  | Creates a builder for an alert dialog that uses the default alert dialog theme  | `Context`  | N/A  | `Builder()`  |
| Title  | Set the title displayed  | `String`, `Int`  | N/A  | `setTitle()`  |
| Message  | Sets the message to display  | `String`, `Int`  | N/A  | `setMessage()`  |
| OrientationButton  | Sets orientation button  | `IOSDialog.Orientation`  | `IOSDialog.Orientation.HORIZONTAL`  | `setOrientationButton()`  |
| Cancelable  | Sets whether the dialog is cancelable or not  | `Boolean`  | `true`  | `setCancelable()`  |
| PositiveButton  | Set a listener to be invoked when the positive button of the dialog is pressed  | `null`, `String` or `Int`  | N/A  | `setPositiveButton()`  |
| NeutralButton  | Set a listener to be invoked when the neutral button of the dialog is pressed  | `null`, `String` or `Int`  | N/A  | `setNeutralButton()`  |
| NegativeButton  | Set a listener to be invoked when the negative button of the dialog is pressed  | `null`, `String` or `Int`  | N/A  | `setNegativeButton()`  |
| create  | Creates an IOSAlertDialog with the arguments supplied to this builder  | -  | -  | `create()`  |
| show  | Start the dialog and display it on screen  | -  | -  | `show()`  |


If you want to add more functionality to dialog events, you can use the following methods to capture the actions.
* When the `dismiss` option is called from the dialog box, you can use the `setOnDismissListener` method to perform additional actions.
* When the `cancel` option is called from the dialog box, you can use the `setOnCancelListener` method to perform additional actions.
* When the `show` option is called from the dialog box, you can use the `setOnShowListener` method to perform additional actions.