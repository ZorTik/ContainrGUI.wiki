### Initializing the library
Before you use this library in your plugin, you'll need to initialize it.<br>
This task should be ran in ```onEnable()``` method and only once, on **startup** of your plugin.

```java
@Override
public void onEnable() {
    Containr.init(this);
}
```

#### Let's make a real GUI!
We came here for creating GUIs, so let's make one.<br>
[Creating GUI with Examples](https://github.com/ZorTik/ContainrGUI/wiki/Creating-GUI-with-Examples)