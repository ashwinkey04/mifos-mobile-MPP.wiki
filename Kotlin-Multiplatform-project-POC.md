

# Kotlin Multiplatform POC
author: [Ashwin Ramakrishnan ](https://www.github.com/ashwinkey04)
***


## Why Kotlin Multiplatform?

* Targeting more than just android naturally helps in increasing the userbase since more devices fall under focus.
* Unlike other toolkits/SDKs which focus on targeting multiple platforms but sacrifice whatever the platform offers out of the box, Kotlin multiplatform has a different approach where it offers to reuse only the 'business logic' among all the platforms and keep respecting the language/stock ecosystem. 


## How it works

#### `SharedCode/commonMain/../common.kt`
```kotlin
class SharedClass{
	fun giveSomething(): Type
}
```
#### `SharedCode/androidMain/../activity.kt`
```kotlin
class activity{
	fun somethingOnAndroid(){
		val x = giveSomething()+androidStuff()
	}
}
```
#### `SharedCode/iosMain/../home.kt`
```kotlin
class home(){
	fun somethingOniOS(){
		let x = giveSomething()+iosStuff()
	}
}
```
<img src="https://user-images.githubusercontent.com/20596763/90337960-d3bb1b80-e003-11ea-84da-16379b858a41.png" width=400>

Image taken from jetbrains.com [^1]

## Footnotes 
[^1] [https://www.jetbrains.com/lp/mobilecrossplatform](https://www.jetbrains.com/lp/mobilecrossplatform/)