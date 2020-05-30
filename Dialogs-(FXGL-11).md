Sometimes we want to show a dialog in our game to obtain user input. There are a few built-in dialogs available, including a "generic" one for custom controls. Furthermore, each built-in dialog can be view-customized by providing own `DialogFactoryService`. For example:

```
settings.setEngineServiceProvider(DialogFactoryService.class, CustomDialogFactoryService.class);
```

If you want a quick sample with all of these dialogs, try out [Dialogs Sample](https://github.com/AlmasB/FXGL/blob/master/fxgl-samples/src/main/java/intermediate/DialogsSample.java). Otherwise, each built-in dialog is given below.

## Message Dialog



## Input Dialog

## Error Dialog

## Confirmation Dialog

## Custom Dialog