
============================================================
ANDROID INTERVIEW QUESTIONS
TOTAL: 215 QUESTIONS
============================================================


1. ANDROID FUNDAMENTALS & ARCHITECTURE
--------------------------------------
TOTAL: 25 QUESTIONS

1. Explain Android application architecture.
2. Explain the Android Activity lifecycle.
3. What is the difference between Activity and Fragment?
4. Explain Fragment lifecycle versus Activity lifecycle.
5. What happens when the screen rotates?
6. What is Context in Android?
7. What is the difference between Application Context and Activity Context?
8. What is an Intent? Explain explicit and implicit intents.
9. What is the difference between startActivity() and startActivityForResult()?
10. What is a BroadcastReceiver?
11. What is a ContentProvider?
12. What is a Service in Android?
13. Explain Started Service versus Bound Service.
14. What is a Foreground Service?
15. What is the AndroidManifest.xml file?
16. What happens internally when an Android application launches?
17. What happens when an Activity goes into the background?
18. What is the difference between onCreate(), onStart(), and onResume()?
19. What happens when Android kills an application process?
20. How do you restore Activity state after process death?
21. What is savedInstanceState?
22. What is the difference between ViewModel and onSaveInstanceState()?
23. Explain Android application process states.
24. What is PendingIntent? How is it different from Intent?
25. What are configuration changes in Android?


2. COROUTINES AND FLOW
----------------------
TOTAL: 30 QUESTIONS

1. What are Kotlin Coroutines?
2. Why do we use Coroutines in Android?
3. What is the difference between Thread and Coroutine?
4. Explain launch() and async().
5. What is the difference between Job and Deferred?
6. Explain suspend functions.
7. Can we call a suspend function from a normal function?
8. What is CoroutineScope?
9. What is GlobalScope, and why should we avoid it?
10. Explain Dispatchers.Main, IO, and Default.
11. What is withContext()?
12. What is structured concurrency?
13. What is coroutine cancellation?
14. How do you handle exceptions in Coroutines?
15. What is SupervisorJob?
16. What is the difference between Job and SupervisorJob?
17. What is CoroutineExceptionHandler?
18. What happens when a parent coroutine is cancelled?
19. What is the difference between coroutineScope and supervisorScope?
20. What is Flow in Kotlin?
21. What is the difference between Flow and StateFlow?
22. What is the difference between StateFlow and SharedFlow?
23. What is the difference between cold Flow and hot Flow?
24. Explain flowOn().
25. What is the difference between collect() and collectLatest()?
26. What is the purpose of debounce()?
27. What is the purpose of flatMapLatest()?
28. How do you retry a failed Flow operation?
29. How do you combine multiple Flows?
30. How do you handle API calls using Coroutines and Flow in MVVM?


3. ANDROID ARCHITECTURE AND DESIGN PATTERNS
-------------------------------------------
TOTAL: 20 QUESTIONS

1. Explain MVC architecture.
2. Explain MVP architecture.
3. Explain MVVM architecture.
4. What is the difference between MVC, MVP, and MVVM?
5. What is Clean Architecture?
6. Explain the layers of Clean Architecture.
7. What is the Repository Pattern?
8. Why do we use a Repository in Android?
9. What is Dependency Injection?
10. Explain Dagger, Hilt, and Koin.
11. What is the difference between Dependency Injection and Service Locator?
12. Explain SOLID principles with Android examples.
13. What is the Single Responsibility Principle?
14. What is the Open/Closed Principle?
15. What is the Liskov Substitution Principle?
16. What is the Interface Segregation Principle?
17. What is the Dependency Inversion Principle?
18. How do you design a scalable Android application?
19. How do you implement offline-first architecture?
20. How do you manage dependencies between multiple Android modules?


4. JETPACK COMPOSE
------------------
TOTAL: 20 QUESTIONS

1. What is Jetpack Compose?
2. What is the difference between XML layouts and Jetpack Compose?
3. What is a Composable function?
4. What is recomposition?
5. When does recomposition happen?
6. What is remember?
7. What is rememberSaveable?
8. What is State Hoisting?
9. What is mutableStateOf?
10. What is derivedStateOf?
11. Explain LaunchedEffect.
12. Explain DisposableEffect.
13. Explain SideEffect.
14. What is CompositionLocal?
15. What is the difference between Column, Row, and Box?
16. What is LazyColumn, and how is it different from Column?
17. How does Compose handle UI state?
18. What is stability in Jetpack Compose?
19. How do you optimize unnecessary recompositions?
20. How do you integrate Jetpack Compose into an existing XML-based application?


5. PERFORMANCE OPTIMIZATION
---------------------------
TOTAL: 20 QUESTIONS

1. What is an ANR in Android?
2. What are the common causes of ANR?
3. How do you identify and fix ANR issues?
4. What is a memory leak?
5. How do you detect memory leaks in Android?
6. What is LeakCanary?
7. Explain Heap and Stack memory.
8. What is Garbage Collection?
9. How does Android manage memory?
10. What is an OutOfMemoryError?
11. How do you optimize application startup time?
12. How do you reduce APK and AAB size?
13. What is R8 and ProGuard?
14. What is StrictMode?
15. How do you improve RecyclerView performance?
16. How do you optimize image loading in Android?
17. What is UI overdraw?
18. How do you identify UI rendering performance issues?
19. How do you reduce battery consumption?
20. How do you optimize network usage in Android?


6. NETWORKING AND API INTEGRATION
---------------------------------
TOTAL: 20 QUESTIONS

1. What is Retrofit?
2. What is OkHttp?
3. What is the difference between Retrofit and OkHttp?
4. What is an HTTP interceptor?
5. What is the difference between application and network interceptors?
6. How do you implement authentication using access tokens?
7. How do you handle expired access tokens?
8. How do you implement token refresh?
9. What are HTTP status codes?
10. How do you handle API errors?
11. How do you implement request and response timeouts?
12. What is SSL Pinning?
13. How do you implement API caching?
14. How do you handle network connectivity changes?
15. How do you implement offline API requests?
16. What is WebSocket?
17. What is the difference between REST API and GraphQL?
18. How do you implement pagination?
19. How do you implement retry mechanisms for failed API calls?
20. How do you handle multiple API calls concurrently?


7. ROOM DATABASE AND LOCAL STORAGE
----------------------------------
TOTAL: 15 QUESTIONS

1. What is Room Database?
2. What are Entity, DAO, and Database?
3. What is the difference between SQLite and Room?
4. How do you perform database migrations?
5. What happens when a Room database schema changes?
6. What is a TypeConverter?
7. How do you implement database transactions?
8. What is the difference between Room and DataStore?
9. What is the difference between SharedPreferences and DataStore?
10. How do you observe database changes using Flow?
11. How do you implement one-to-many relationships in Room?
12. How do you implement database relations?
13. How do you handle offline data synchronization?
14. How do you resolve data conflicts during synchronization?
15. How do you secure sensitive data stored locally?


8. MULTITHREADING AND CONCURRENCY
---------------------------------
TOTAL: 15 QUESTIONS

1. What is the difference between Process and Thread?
2. What is multithreading?
3. What is a race condition?
4. What is thread synchronization?
5. What is the synchronized keyword?
6. What is volatile in Kotlin/Java?
7. What is AtomicInteger?
8. What is Mutex in Kotlin Coroutines?
9. What is the difference between synchronized and Mutex?
10. What is a deadlock?
11. How can you prevent deadlocks?
12. What is ExecutorService?
13. What is a ThreadPool?
14. What is the difference between blocking and suspending?
15. How do you make shared data thread-safe?


9. TESTING AND DEBUGGING
------------------------
TOTAL: 15 QUESTIONS

1. What is Unit Testing?
2. What is Instrumentation Testing?
3. What is the difference between Unit Testing and UI Testing?
4. What is JUnit?
5. What is Mockito?
6. What is MockK?
7. What is the difference between Mock and Spy?
8. How do you test a ViewModel?
9. How do you test Kotlin Flows?
10. How do you test Room Database?
11. How do you test Jetpack Compose UI?
12. What is Test-Driven Development?
13. How do you debug production crashes?
14. How do you use Firebase Crashlytics?
15. How do you investigate a bug that cannot be reproduced locally?


10. ANDROID SYSTEM DESIGN
-------------------------
TOTAL: 20 QUESTIONS

1. How would you design a WhatsApp-like Android application?
2. How would you design an offline navigation application?
3. How would you design a video streaming application?
4. How would you design an e-commerce Android application?
5. How would you design a ride-booking application?
6. How would you design a parking reservation application?
7. How would you design a notification system?
8. How would you design a location-tracking application?
9. How would you design a scalable Android application?
10. How would you structure a multi-module Android project?
11. How would you implement offline-first functionality?
12. How would you handle millions of API requests from mobile clients?
13. How would you design a reusable Android SDK?
14. How would you migrate a legacy Java application to Kotlin?
15. How would you implement backward compatibility?
16. How would you design feature flags?
17. How would you handle real-time data updates?
18. How would you design an application with limited network connectivity?
19. How would you optimize Android build time in a large project?
20. How would you design an application that supports multiple environments?


11. TECHNICAL LEADERSHIP AND PROJECT SCENARIOS
----------------------------------------------
TOTAL: 15 QUESTIONS

1. How do you perform code reviews?
2. How do you handle disagreements during technical discussions?
3. How do you estimate development tasks?
4. How do you manage technical debt?
5. How do you mentor junior developers?
6. How do you handle production issues?
7. How do you prioritize bugs and feature requests?
8. How do you manage tight project deadlines?
9. How do you ensure code quality across a team?
10. How do you plan an Android application release?
11. How do you handle a failed production release?
12. How do you communicate technical decisions to stakeholders?
13. How do you divide work among developers?
14. How do you handle a situation where a developer repeatedly misses deadlines?
15. Explain a challenging technical problem you solved in your project.


============================================================
KOTLIN INTERVIEW QUESTIONS
TOTAL: 25 QUESTIONS
============================================================


12. KOTLIN CORE AND ADVANCED KOTLIN
-----------------------------------
TOTAL: 25 QUESTIONS

1. What is the difference between val and var?
2. What is the difference between lateinit and lazy?
3. Can we use lazy without the by keyword?
4. What is the difference between == and ===?
5. What are nullable and non-nullable types?
6. How does Kotlin handle null safety internally?
7. What are safe calls and the Elvis operator?
8. What is the difference between let, run, with, apply, and also?
9. What are Higher-Order Functions?
10. What are Lambda Expressions?
11. What are Extension Functions?
12. What are Inline Functions?
13. What are noinline and crossinline?
14. What are reified type parameters?
15. What are Data Classes?
16. What are Sealed Classes and Sealed Interfaces?
17. What is the difference between Enum and Sealed Class?
18. What is the object keyword in Kotlin?
19. What is a Companion Object?
20. What are Delegated Properties?
21. What are Generics in Kotlin?
22. Explain in, out, and invariant variance in Kotlin.
23. What is the difference between List, Set, and Map?
24. What is the difference between Sequence and List?
25. How does Kotlin provide Java interoperability?


============================================================
ANDROID AUTOMOTIVE INTERVIEW QUESTIONS
TOTAL: 15 QUESTIONS
============================================================


13. ANDROID AUTOMOTIVE / AUTOMOTIVE SOFTWARE
--------------------------------------------
TOTAL: 15 QUESTIONS

1. What is Android Automotive OS (AAOS)?
2. What is the difference between Android Auto and Android Automotive OS?
3. Explain the architecture of Android Automotive OS.
4. What is the role of Vehicle HAL (Hardware Abstraction Layer)?
5. What is the difference between Android Framework and Automotive Framework?
6. How does an Android Automotive application communicate with vehicle systems?
7. What is CarPropertyManager?
8. How do vehicle properties and vehicle signals work?
9. How does GPS location data work in an automotive application?
10. How would you design an offline navigation application for a vehicle?
11. How do navigation applications handle maps, traffic, and route calculations?
12. How do you integrate a third-party navigation SDK such as TomTom?
13. How would you handle real-time traffic updates in an automotive application?
14. How can BLE and MQTT be used in automotive applications?
15. What are the important considerations when developing applications for an in-vehicle infotainment system?


============================================================
PRACTICAL CODING EXERCISES
TOTAL: 15 EXERCISES
============================================================


14. KOTLIN / ANDROID CODING PRACTICE
------------------------------------

1. Reverse a String without using built-in reverse functions.
2. Find duplicate elements in an array.
3. Find the second-largest number in an array.
4. Count the frequency of each character in a String.
5. Check whether a String is a palindrome.
6. Implement an LRU Cache.
7. Implement a thread-safe Singleton.
8. Implement a debounce function.
9. Reverse a Linked List.
10. Find the missing number in an array.
11. Implement pagination using Kotlin.
12. Implement a search operation using Flow and debounce.
13. Execute multiple API calls in parallel using Coroutines.
14. Implement retry logic for a failed API request.
15. Implement a thread-safe cache.


============================================================
FINAL QUESTION COUNT
============================================================

ANDROID
-------
Android Fundamentals                         : 25
Coroutines and Flow                          : 30
Architecture and Design Patterns             : 20
Jetpack Compose                              : 20
Performance Optimization                     : 20
Networking and API Integration               : 20
Room Database and Local Storage              : 15
Multithreading and Concurrency               : 15
Testing and Debugging                        : 15
Android System Design                        : 20
Technical Leadership and Project Scenarios   : 15

TOTAL ANDROID                                : 215


KOTLIN
------
Kotlin Core and Advanced Kotlin              : 25

TOTAL KOTLIN                                 : 25


ANDROID AUTOMOTIVE
------------------
Automotive Android                           : 15

TOTAL ANDROID AUTOMOTIVE                     : 15


CODING EXERCISES
----------------
Kotlin / Android Coding Practice             : 15


============================================================
GRAND TOTAL
============================================================

Android Questions                            : 215
Kotlin Questions                             : 25
Android Automotive Questions                 : 15
Coding Exercises                             : 15

TOTAL INTERVIEW PREPARATION ITEMS            : 270

============================================================
END OF INTERVIEW QUESTION BANK
============================================================
