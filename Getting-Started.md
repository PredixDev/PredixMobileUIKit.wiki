# PredixUIKit

The PredixUIKit for iOS is the easiest way to use ready-to-use user interface (UI) components that easily integrate with the [Predix SDK for iOS]() and follow the [Predix Design System](https://www.predix-ui.com).  

### Features

For a complete list of features, see the [features list](https://github.com/PredixDev/PredixMobileUIKit/wiki) from the main documentation page 

## Prerequisites

This guide is for users familiar with Xcode, the Swift programming language, and the Swift coding concepts.  If you are not already familiar with these technologies and concepts you may want to consider reading Apple's [Getting Started documentation](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/) before continuing with this guide.

**Before You Begin:**

* Read the [README](https://github.com/PredixDev/PredixMobileUIKit/blob/master/README.md) file.
* You are using a Mac (you can not develop iOS/MacOS/TVOS/WatchOS applications on Windows or Linux).
* Download Xcode 9.2 or later
* Download and install the latest version of Carthage
* Ensure you can get to external sites from the mac terminal

## **Install and Configure the PredixUIKit**

You can choose to install the PredixUIKit using Carthage (as shown below) **or** by [downloading](https://github.com/PredixDev/PredixSDKForiOS/releases) our GitHub repository source.

##### Using Carthage (if you downloaded from source skip to the Downloading section)

1. If you haven’t already, install the latest version of Carthage
2. Create a folder where you are going to create your project
3. Create a file named `cartfile` (the `cartfile` needs to be a plain text file.  TextEdit can can do this by selecting Format->Make Plain Text)
4. Enter the following dependencies into the `cartfile`:
```
binary "https://raw.githubusercontent.com/PredixDev/PredixSDKForiOS/master/Carthage/ios.json" >= 0.7
github "danielgindi/Charts" >= 3.0.4
github "PredixDev/PredixMobileUIKit" >= 0.3
```
5. Open the Terminal and navigate to the folder where you created the `cartfile`
6. Run `carthage update`
7. Jump to `Create a New Project`

##### Downloading our GitHub repository source (If you used `carthage` you can skip this section)

1. Download the following source dependencies:
   * The Charts source from https://github.com/danielgindi/Charts
   * The PredixUIKit source from https://github.com/PredixDev/PredixMobileUIKit
   * The latest PredixSDKForiOS release from https://github.com/PredixDev/PredixSDKForiOS/releases

2. Place the exploded (unpacked) source and framework into a directory in your projects folder structure
*Insert Image*
3. Open the PredixUIKit project and remove the `Charts.xcodeproj` highlighted in red color
4. Drag the `Charts.xcodeproj` and drop it into the PredixUIKit project 
*Insert Image*
5. Add the `Charts.framework` and `PredixSDK.framework` to the projects linked libraries
*Insert Image*
6. Add the `PredixSDK.framework` to the **Copy Files** section of the framework target
*Insert Image*
7. Add the directory to the `framework search paths` in your targets build settings
*Insert Image*
8. Add the directory to the `import paths` in your targets build settings
*Insert Image*
9. Compile and close the PredixUIKit project

## **Create a New Project**

  Open XCode and create a *Single View App* Xcode 
 
  **File** > **New** > **Project** > **iOS** > **Single View App**

 ### Including the Dependencies in your Application

1. Open your application's project in Xcode
2. Locate the `PrediMobileUIKit.xcodeproj` in finder and drag it into your Xcode project under the main project.  If you used `carthage` the directory will be ./Carthage/Checkout/PredixMobileUIKit

![Find project in finder](files/GuildImages/GettingStarted/PredixUIKitProjectFinder.png)

3. Select your base Xcode project
4. Select the General tab in the editor window
5. Scroll down to the Embedded Binaries section and press the `+` button

![Where to add binary](files/GuildImages/GettingStarted/AddingAFramework.png)

6. Press the `Add Other...` button
7. Navigate to the base directory you created when you started the guide and then find the PredixSDK.framework and PredixMobileUIKit.framework and then select open.  If you used `carthage` the frameworks can be found in ./Carthage/Build/iOS

![Add the frameworks](files/GuildImages/GettingStarted/SelectFrameworks.png)

### Using the Frameworks in Interface Builder

1. Open the projects **Storyboard** and select the **View Controller**
2. Set the following:

```
class: PredixDonutView
module: PredixMobileUIKit
```

If the set up is successful, you will see the following image in the **Interface Builder**:

![Add the frameworks](files/GuildImages/GettingStarted/StoryBoard.png)

### Including the Frameworks in Xcode

1. Open the projects `ViewController.swift` file and include the following imports:

```Swift
import UIKit
import PredixMobileUIKit
import PredixSDK
```

2. Compile the project.

**If your build is not successful, please try these tips**

1. Select you project, then your target and finally the Build Settings tab.
2. In the search box enter "framework search path"
3. Make sure the property for the framework search path is `$(PROJECT_DIR)/../Carthage/Build/iOS` if you used Carthage (you may need to adjust this to point to the folder where the frameworks are if you compiled and downloaded the projects yourself).

![Trouble shooting](files/GuildImages/GettingStarted/TroubleShooting.png)

## Next Steps

You can download the complete Carthage example project [here](files/Examples/PredixUIKit_GettingStarted.zip)

or 

You can download the complete source example project [here](files/Examples/PredixUIKit_GettentStartedSource.zip)

more to come





