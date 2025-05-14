# Installation

## Project

### As the base for your project

1. Follow steps 1-3 from the following page to set up vcpkg: https://learn.microsoft.com/en-us/vcpkg/get_started/get-started-msbuild?pivots=shell-powershell.
2. Ensure that the VCPKG_ROOT environment variable is set and points to your vcpkg installation
3. Clone this repo and open the vcxproj file with Visual Studio

### As a dependent project in an existing Visual Studio solution

These instructions assume usage of Visual Studio 2022.

1. Follow steps 1-3 from the following page to set up vcpkg: https://learn.microsoft.com/en-us/vcpkg/get_started/get-started-msbuild?pivots=shell-powershell
2. Ensure that the VCPKG_ROOT environment variable is set and points to your vcpkg installation
3. Download this project to some folder
4. In your Visual Studio solution, right-click your solution in the Solution Explorer and go to Add > Existing Project. Select the FabKit project in the prompt that pops up
5. In your solution's Project Dependencies page (right-click on your solution in the Solution Explorer and click Properties, then click Project Dependencies), set FabKit as a dependency for your existing project.

## Shaders and DLLs

The vcxproj comes with a custom Post-Build step that automatically places its shader and DLL files in the Build output directory of your Visual Studio solution. If you remove this step, you will need to ensure that these shader and DLL files are always in the same directory as your built executable.

# Basic Startup

Below is an example of how FabKit can be started up in your main.cpp file.

```
import fab.BasicWindowProps;
import fab.FFont;
import fab.FUtil;
import fab.FWindow;
import sdl.SDLBase; 
import sdl.SDLBatchRenderPass;
import sdl.SDLRunner;
import std;

using namespace fab;

int main()
{
	// Set up SDL and its graphics pipeline
	if (!sdl::runner::init()) {
		return -1;
	}

	// Load a default font to use for text
	FFont myFont = FFont("pathToMyFont", 1, 48, 0, 4);

	// Set up a basic window of size 1024 x 768. You can replace BasicWindowProps with any class that extends FWindow::IProps
	BasicWindowProps props = BasicWindowProps("My Program", myFont, 1024, 768);
	FWindow window = FWindow(props);

	// Set a starting screen. Replace TitleScreen with your own custom class that extends UIScreen
	window.openScreen(std::make_unique<TitleScreen>(window));

	// Continually run the window for the duration of the program
	while(sdl::runner::poll())
	{
		window.update();
		window.render();
	}

	// Shut down window and SDL when the program ends
	window.dispose();
	sdl::runner::quit();
	return 0;
}
```
