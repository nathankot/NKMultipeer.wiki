First, you'll need to create a new build configuration by clicking on your `Project Name` in the file navigator, and switch to the `Info` tab. Under `Configurations` click on the `+` icon and make a duplicate of your _Debug_ build configuration and name it _Testing_.

![Sreenshot](https://raw.githubusercontent.com/nathankot/NKMultipeer/master/Screenshots/BuildConfiguration-1.png)

Next, go to the `Build Settings` tab and under `Swift Compiler - Custom Flags` add the `TESTING` flag to the `Testing` build configuration.

![Screenshot](https://raw.githubusercontent.com/nathankot/NKMultipeer/master/Screenshots/BuildConfiguration-2.png)

Now edit your `Scheme`and under `Test` change the build configuration to `Testing`.

![Screenshot](https://raw.githubusercontent.com/nathankot/NKMultipeer/master/Screenshots/BuildConfiguration-3.png)

Finally, do `pod install` again. You might get a warning `CocoaPods did not set the base configuration of your project because ...` which you can ignore and is [related to this issue](https://github.com/CocoaPods/CocoaPods/issues/2633).

Now you should be able to use the `TESTING` preprocessor macro!