
## Why Kotlin Multiplatform?

* Targeting more than just android naturally helps in increasing the userbase since more devices fall under focus.
* Unlike other toolkits/SDKs which focus on targeting multiple platforms but sacrifice whatever the platform offers out of the box, Kotlin multiplatform has a different approach where it offers to reuse only the 'business logic' among all the platforms and keep respecting the language/stock ecosystem. 
<img src="https://user-images.githubusercontent.com/20596763/90427731-911b4100-e0e0-11ea-9ef7-be334c09b5b8.png" width=500>

	Image taken from jetbrains.com [^1] 
	Demonstrates using shared code for logic and platform specific libraries for UI


## How it works
Jetbrains has an incredible starter tutorial for implementing Kotlin multiplatform on mobile projects which can be found [here](https://play.kotlinlang.org/hands-on/Targeting%20iOS%20and%20Android%20with%20Kotlin%20Multiplatform) [^2]
### Reusability
Below is a simple example demonstrating how Kotlin multiplatform uses the shared code methodology.

Let's say the app uses a resource returned by the function `giveSomething()` along with some platform specific code
***
* `giveSomething()` is declared in the common kotlin resource( *SharedCode/commonMain/../common.kt*)
	```kotlin
	class SharedClass{
		fun giveSomething(): Type
	  }
	```
***
* Android uses `giveSomething()` along with `androidStuff()`  in its source (*SharedCode/androidMain/../activity.kt*)
	```kotlin
	class activity{
		fun somethingOnAndroid(){
			val x = giveSomething()+androidStuff()
		}
	}
	```
	***
* iOS imports `giveSomething()` and uses it along with `androidStuff()`  in its swift source (*SharedCode/iosMain/../home.swift*)
	```kotlin
	class home(){
		func somethingOniOS(){
			let x = giveSomething()+iosStuff()
		}
	}
	```
	***
### `expect/actual`

When some task demands the use of platform-specific code, kotlin multiplatform also provides the `expect/actual` pattern to solve the same

Below is an example to demonstrate the same
* #### `common/.../main/.../User.kt`
	```kotlin
	expect  fun  generateUserId():  String
	```
	The expect function above uses the function in the corresponding actual functions defined in their respective platform's resources.

* #### `common/.../iosMain/.../User.kt`
	```kotlin
	actual  fun  generateUserId():  String  =  "ios-" + (UIDevice.currentDevice.identifierForVendor ?:  NSUUID.UUID()).UUIDString
	```
* #### `common/.../androidMain/.../User.kt`
	```kotlin
	actual  fun  generateUserId():  String  =  "android-"  +  UUID.randomUUID().toString()
	```

***

## Sample implementation
I have implemented multiplatform on mifos-mobile to use a common function createApplicationScreenMessage() which works on both android and iOS. Refer this [Pull Request](https://github.com/ashwinkey04/mifos-mobile/pull/6)[^3] for more details on the same

> #### Update: Kotlin Multi platform is now in alpha, and jetbrains has laid out instructions for integrating KMM into an existing application in their [docs](https://kotlinlang.org/docs/mobile/integrate-in-existing-app.html) [^4]  

## Footnotes 
[^1] [https://www.jetbrains.com/lp/mobilecrossplatform](https://www.jetbrains.com/lp/mobilecrossplatform/)

[^2] [https://play.kotlinlang.org/hands-on/Targeting%20iOS%20and%20Android%20with%20Kotlin%20Multiplatform](https://play.kotlinlang.org/hands-on/Targeting%20iOS%20and%20Android%20with%20Kotlin%20Multiplatform)

[^3] [https://github.com/ashwinkey04/mifos-mobile/pull/6](https://github.com/ashwinkey04/mifos-mobile/pull/6)

[^4] [https://kotlinlang.org/docs/mobile/integrate-in-existing-app.html](https://kotlinlang.org/docs/mobile/integrate-in-existing-app.html)

