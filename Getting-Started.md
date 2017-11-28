# PredixUIKit

The PredixUIKit for iOS is the easiest way to use ready made UI components that easily with the [Predix SDK for iOS]() and follow the [Predix Design System](https://www.predix-ui.com).  

### features

For a list of all features please checkout our [features list](https://github.com/PredixDev/PredixMobileUIKit/wiki) from the main documentation page 

## Prerequisites

This guide assumes you are familiar with Xcode, the Swift programming language and the Swift coding concepts.  If you are not already familiar with these technologies and concepts you may want to consider reading Apple's [Getting Started documentation](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/) before continuing with this guide.

**Also make sure you have:**

* Read the [README](https://github.com/PredixDev/PredixMobileUIKit/blob/master/README.md) file.
* Download the required software.

## **Create a New Project**

  Open XCode and create a *Single View App* Xcode 
 
  **File** > **New** > **Project** > **iOS** > **Single View App**

## **Install and Configure the PredixUIKit**

You can choose to install the PredixUIKit using Carthage **or** by downloading the our GitHub repository source.

### Using Carthage

1. If you haven’t already, install the latest version of Carthage
2. Create a file named `cartfile`
3. Enter the following dependencies into the `cartfile`:
```
binary "https://raw.githubusercontent.com/PredixDev/PredixSDKForiOS/master/Carthage/ios.json" >= 0.7
github "danielgindi/Charts" >= 3.0.4
github "PredixDev/PredixMobileUIKit" >= 0.3
```
4. Run `carthage update`
5. `PredixMobileSDK.framework` is available at ./Carthage/Build/iOS

### Downloading source dependencies

1. Download the Charts source from https://github.com/danielgindi/Charts
2. Download the PredixUIKit source from https://github.com/PredixDev/PredixMobileUIKit
3. Download the latest PredixSDKForiOS release from https://github.com/PredixDev/PredixSDKForiOS/releases
4. Put the exploded source and framework into a directory in your projects folder structure
*Insert Image*
5. Open the PredixUIKit project and remove the Charts.xcodeproj that is in red
6. Drag the Charts.xcodeproj you put into your project folder into the PredixUIKit project
*Insert Image*
7. Add the Charts.framework and PredixSDK.framework to the projects linked libraries
*Insert Image*
8. Add the PredixSDK.framework to the Copy Files section of the framework target
*Insert Image*
9. Added the directory to the `framework search paths` in your targets build settings
*Insert Image*
10. Added the directory to the `import paths` in your targets build settings
*Insert Image*
11. The project should now compile
12. Close the PredixUIKit project

## Including the dependencies in the application

1. Open your application's project in Xcode
2. Locate the PrediMobileUIKit.xcodeproj in finder and drag it into your Xcode project under the main project
*Insert Image*
3. Add the PredixMobileUIKit.framework and PredixSDK.framework to the Embedded Binaries section under your application target
*Insert Image*

### Using the frameworks in Interface Builder

Open the projects Storyboard and select the View Controller, next set the following:
```
class: PredixDonutView
module: PredixMobileUIKit
```

If all went correctly you should see this image in Interface Builder:

*Insert Image*

### Using the frameworks in code

Open the projects ViewController.swift file and include the following imports:

```Swift
import UIKit
import PredixMobileUIKit
import PredixSDK
```

Now compile the project and the build should be successful

## Next Steps

You can download the complete Carthage example project [here](files/Examples/PredixUIKit_GettingStarted.zip)

or 

You can download the complete source example project [here](files/Examples/PredixUIKit_GettentStartedSource.zip)

more to come





