Create and display a dialog box with elements centered on the dialog container.

# Usage

![](https://github.com/leodan11/MaterialAlertDialog/blob/master/art/bitmap_material_alert_dialog_centered.jpg)


In code:

```kotlin
MaterialAlertDialogCentered.Builder(this@MainActivity)
                .setTitle("Lorem Ipsum")
                .setMessage("What is Lorem Ipsum?")
                .setCancelable(false)
                .setPositiveButton(null, R.drawable.ic_resource, object: MaterialDialogInterface.OnClickListener {
                    override fun onClick(dialog: MaterialDialogInterface?, whichButton: MaterialAlertDialog.UI?, ) {
                        TODO("Not yet implemented")
                    }
                })
                .create()
                .show()
```


# Attributes

MaterialAlertDialogCentered offers several attributes for a deeper view configuration, the following table shows all these options and their default value.

| Name  | Description  | Values  | Default  | Related method(s)  |
|:---:|:---:|:---:|:---:|:---:|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |

