Sometimes we want to show a dialog in our game to obtain user input. There are a few built-in dialogs available, including a "generic" one for custom controls. Furthermore, each built-in dialog can be view-customized by providing own `DialogFactoryService`. For example:

```
settings.setEngineServiceProvider(DialogFactoryService.class, CustomDialogFactoryService.class);
```

If you want a quick sample with all of these dialogs, try out [Dialogs Sample](https://github.com/AlmasB/FXGL/blob/master/fxgl-samples/src/main/java/intermediate/DialogsSample.java). Otherwise, each built-in dialog is given below.

## Message Dialog

```
getDialogService().showMessageBox("This is a simple message box", () -> {
    // code to run after dialog is dismissed
});
```

<img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/dialog_message.png" width="500" />


## Input Dialog

<img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/dialog_input.png" width="500" />

## Error Dialog

<img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/dialog_error.png" width="500" />

## Confirmation Dialog

<img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/dialog_confirm.png" width="500" />

## Custom Dialog

<img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/dialog_custom.png" width="500" />