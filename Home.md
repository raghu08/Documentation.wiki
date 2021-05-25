
java.lang.NullPointerException

Definitely the most common Android crash. Chances are if you’ve ever developed an Android app then you have run into this error. The most common cause behind NullPointerException is for data being referenced after going out of scope or being garbage collected.

A common event in which this occurs is when the app goes to the background, it usually gets rid of some memory. This results in some references being lost and when the Android onResume() method is called again it can result in the NullPointException error.

Use a stack trace to detect where the error occurred to be sure. And to avoid the error you should aim to save your data when the onPause() method is called in a more permanent place to avoid losing references. And simply pull them back out when calling onResume(). And generally, look to handle any potential null pointers that could cause the error.

java.lang.IllegalStateException

One of the more common Android crashes that you will likely have encountered if you’ve dealt with fragments. The actual error IllegalStateException can occur from a multitude of sources but at the core of it, the reason is mismanagement of Activity states.

This happens when a time-consuming operation is being done in a background thread, a new Fragment has been created in the meantime and was detached to the Activity before the background thread finished. This results in calling a detached Fragment, throwing such exception.

To fix this issue you should cancel the background thread when pausing or stopping the Fragment. Also, you can use the isAdded() method to check whether the fragment is attached and then to getResources() from activity.

 java.lang.IndexOutOfBoundsException

IndexOutOfBoundsException is one of the common RunTimeExceptions that you can run into. If you encountered this error it means that an exception was thrown to indicate that an index of some sort usually an array (but could be a string or a vector) is out of range while using for example List.

There are some common ways that this crash will occur. Using a negative index with arrays, charAt, or substring functions. Also if beginIndex is less than 0 or endIndex is greater than the length of the input string or beginIndex is larger than the endIndex. Another reason is when endIndex - beginIndex is less than 0. But probably the most common reason is when the input array/string/vector is empty.

Fixing this issue is relatively simple, it’s always best to check the stack trace whenever the error occurs. Knowing what caused the crash is a key first step. After that, it’s a matter of validating that this array/string/vector isn’t dealing with any of the common issues listed above.

 
java.lang.IllegalArgumentException

Probably the most varied and general cause of crashes on the list is the IllegalArgumentException. Its definition in the most simple and it is that your argument is illegal. That could mean a lot of this and that’s why the cause behind an IllegalArgumentException is very varied. There are however a couple of common causes.

One of the more common causes is trying to access UI elements directly from a background thread. Also if you are trying to use a recycled bitmap. Another common cause is forgetting to add an Activity to the Manifest. This won’t be caught by the compiler since they are RuntimeExceptions.

To help prevent this crash, focus on making sure castings are always correct. A lot of errors won’t be caught by the compiler so you need to be smart when referencing resources since many UI methods accept both strings and integers.

 
java.lang.OutOfMemoryError

Last but not least on our list is one of the more frustrating crashes. Android devices come in all shapes and memory sizes and it can often be the case that you are dealing with limited resources. OutOfMemoryError occurs when the OS needs to free up memory for high-priority operations and that is taken from your app’s heap allocation. Memory management is becoming easier with newer devices having a lot more memory to deal with. However, not all your users will have access to these devices.

As for the error itself, one of the biggest causes of memory leaks leading to OutOfMemoryError is keeping a reference to an object for too long. This can cause your app to use up a lot more memory than it needs to and hitting that OS limit sooner than it should cause the crash. One of the more common culprits is bitmaps since images can be large in size nowadays. So be sure to recycle any object you can whenever it is no longer necessary.

Reproducing a crash

It’s possible that you can’t quite reproduce the problem just by starting an emulator or connecting your device to your computer. Development environments tend to have more resources, such as bandwidth, memory, and storage. Use the type of exception to determine what could be the resource that is scarce, or find a correlation between the version of Android, device type or your app’s version.
Memory errors



If you have an OutOfMemoryError, then you could create an emulator with low memory capacity to test with. Figure 2 shows the AVD manager settings where you can control the amount of memory on the device.

Memory setting on AVD manager

Figure 2. Memory setting on AVD manager
Networking exceptions

Since users frequently move in and out of mobile or WiFi network coverage, in an application network exceptions usually should not be treated as errors, but rather as normal operating conditions that happen unexpectedly.

If you need to reproduce a network exception, such as an UnknownHostException, then try turning on airplane mode while your application attempts to use the network.

Another option is to reduce the quality of the network in the emulator by choosing a network speed emulation and/or a network delay. You can use the Speed and Latency settings on AVD manager, or you can start the emulator with the -netdelay and -netspeed flags, as shown in the following command-line example:

emulator -avd [your-avd-image] -netdelay 20000 -netspeed gsm

This example sets a delay of 20 seconds on all network requests and an upload and download speed of 14.4 Kbps. For more information on command-line options for the emulator, see Start the emulator from the command line
Prevent crashes caused by null pointer exceptions

Null pointer exceptions (identified by the runtime error type NullPointerException) occur when you're trying to access an object that is null, typically by invoking its methods or accessing its members. Null pointer exceptions are the largest cause of app crashes on Google Play. The purpose of null is to signify that the object is missing - for example, it hasn't been created or assigned yet. To avoid null pointer exceptions, you need to make sure that the object references you're working with are non-null before calling methods on them or trying to access their members. If the object reference is null, handle this case well (for example, exit from a method before performing any operations on the object reference and write information to a debug log).

Because you don't want to have null checks for every parameter of every method called, you can rely on the IDE or on the type of the object to signify nullability.
Java programming language

The following sections apply to the Java programming language.
Compile time warnings

Annotate your methods' parameters and return values with @Nullable and @NonNull to receive compile time warnings from the IDE. These warnings prompt you to expect a nullable object:

Null pointer exception warning

These null checks are for objects that you know could be null. An exception on a @NonNull object is an indication of an error in your code that needs to be addressed.Kotlin

In Kotlin, nullability is part of the type system. For example, a variable needs to be declared from the beginning as nullable or non-nullable. Nullable types are marked with a ?:

// non-null
var s: String = "Hello"

// null
var s: String? = "Hello"

Non-nullable variables cannot be assigned a null value and nullable variables need to be checked for nullability before being used as non-null.

If you don't want to check for null explicitly, you can use the ?. safe call operator:

val length: Int? = string?.length  // length is a nullable int
                                   // if string is null, then length is null

Platform types

Platform types are object declarations coming from Java. These types are specially-treated; null checks are not as enforced, so the non-null guarantee is the same as in Java. When you access a platform type reference, Kotlin does not create compile time errors but these references can lead to runtime errors. See the following example from the Kotlin documentation:

val list = ArrayList<String>() // non-null (constructor result) list.add("Item")
val size = list.size // non-null (primitive int) val item = list[0] // platform
type inferred (ordinary Java object) item.substring(1) // allowed, may throw an
                                                       // exception if item == null

Kotlin relies on type inference when a platform value is assigned to a Kotlin variable, or you can define what type to expect. The best way to ensure the correct nullability state of a reference coming from Java is to use nullability annotations (for example, @Nullable) in your Java code. The Kotlin compiler will represent these references as actual nullable or non-nullable types, not as platform types.

Java Jetpack APIs have been annotated with @Nullable or @NonNull as needed, and a similar approach has been taken in the Android 11 SDK. Types coming from this SDK, that are used in Kotlin, will be represented as correct nullable or non-nullable types.

Because of Kotlin's type system, we've seen apps have a major reduction in NullPointerException crashes. For example, the Google Home app saw a 30% reduction in crashes caused by null pointer exceptions during the year that it migrated new feature development to Kotlin.

