You can use FXGL 11 with both modular and non-modular Java 11 projects. For non-modular simply add the library and you are good to go.

For modular, please define `module-info.java` as follows:

```
open module app.name {
    requires fxgl.all;
}
```