
## Why Kotlin Multiplatform?

* Targeting more than just android naturally helps in increasing the userbase since more devices fall under focus.
* Unlike other toolkits/SDKs which focus on targeting multiple platforms but sacrifice whatever the platform offers out of the box, Kotlin multiplatform has a different approach where it offers to reuse only the 'business logic' among all the platforms and keep respecting the language/stock ecosystem. 
<img src="https://user-images.githubusercontent.com/20596763/90427731-911b4100-e0e0-11ea-9ef7-be334c09b5b8.png" width=500>

	Image taken from jetbrains.com [^1] 
	Demonstrates using shared code for logic and platform specific libraries for UI


## How it works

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

#### Footnotes 
[^1] [https://www.jetbrains.com/lp/mobilecrossplatform](https://www.jetbrains.com/lp/mobilecrossplatform/)