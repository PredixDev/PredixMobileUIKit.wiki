# PredixUIKit

The PredixUIKit for iOS is the easiest way to use ready-to-use user interface (UI) components that easily integrate with the [Predix SDK for iOS]() and follow the [Predix Design System](https://www.predix-ui.com).  

### Features

For a complete list of features, see the [features list](https://github.com/PredixDev/PredixMobileUIKit/wiki) from the main documentation page 

## Prerequisites

This guide is for users familiar with Xcode, the Swift programming language, and the Swift coding concepts.  If you are not already familiar with these technologies and concepts you may want to consider reading Apple's [Getting Started documentation](https://developer.apple.com/library/content/referencelibrary/GettingStarted/DevelopiOSAppsSwift/) before continuing with this guide.

**Before You Begin:**

* Read the [README](https://github.com/PredixDev/PredixMobileUIKit/blob/master/README.md) file.
* Download the required software.

## **Create a New Project**

  Open XCode and create a *Single View App* Xcode 
 
  **File** > **New** > **Project** > **iOS** > **Single View App**

## **Install and Configure the PredixUIKit**

You can choose to install the PredixUIKit using Carthage (as shown below) **or** by [downloading](https://github.com/PredixDev/PredixSDKForiOS/releases) our GitHub repository source.

##### Using Carthage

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

### Installing the Frameworks 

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


 ### Including the Dependencies in your Application

1. Open your application's project in Xcode
2. Locate the `PrediMobileUIKit.xcodeproj` in finder and drag it into your Xcode project under the main project
*Insert Image*
3. Add the `PredixMobileUIKit.framework` and `PredixSDK.framework` to the **Embedded Binaries** section under your application target
*Insert Image*

### Using the Frameworks in Interface Builder

1. Open the projects **Storyboard** and select the **View Controller**
2. Set the following:

```
class: PredixDonutView
module: PredixMobileUIKit
```

If the set up is successful, you will see the following image in the **Interface Builder**:

*Insert Image*

### Including the Frameworks in Xcode

1. Open the projects `ViewController.swift` file and include the following imports:

```Swift
import UIKit
import PredixMobileUIKit
import PredixSDK
```

2. Compile the project.
3. If your build is not successful, check for these common errors in **Troubleshooting Tips** and try again.

## Next Steps

You can download the complete Carthage example project [here](files/Examples/PredixUIKit_GettingStarted.zip)

or 

You can download the complete source example project [here](files/Examples/PredixUIKit_GettentStartedSource.zip)

more to come





