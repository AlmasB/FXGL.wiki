FXGL provides a dialogue editor, which can be downloaded from [Releases](https://github.com/AlmasB/FXGL/releases).

## Dialogue Node Types

...

### Function

When the dialogue system encounters the `FUNCTION` node, it will perform the following actions in order:

* If of this form `varName = varValue`, then a new variable is created, or if the variable exists, it will be set to new value.
* Call `FunctionCallHandler::handle`, which is no-op by default, but can be set by the user.

### Branch