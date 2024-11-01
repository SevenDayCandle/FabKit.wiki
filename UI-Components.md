This page is a work in progress.

# FWindow

FWindow objects represent an application window. They manage the lifecycle and rendering of UI objects shown in that window.

## Adding Screens

Scenes in the window are generally represented as UIScreens, full-screen canvases that house smaller UI objects such as buttons and images. 

Adding a new screen is as simple as passing a new UIScreen object into your window.

```
window.openScreen(std::make_unique<UIScreen>(window));
window.openScreen(std::make_unique<UIScreen>(window));
```

Screens are stored in a stack that recalls the order in which those screens were opened. When you close a screen, the previously opened screen will be reopened

```
window.closeCurrentScreen();
```

## Running the Window

You will generally want to run your window in your main method in a while loop that requests input updates.

```
	while(sdl::runner::poll())
	{
		window.update();
		window.render();
	}
```

# Other Components

You can find a host of other components at https://github.com/SevenDayCandle/FabKit/tree/master/Source/Base/UI