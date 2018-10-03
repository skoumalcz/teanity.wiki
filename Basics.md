### Arch pattern

Teanity currently runs on MVVM arch pattern. Reason for this is fairly simple: Google. We've internally worked with MVP pattern but it really felt like all the code from Context based views was in the presenter and the activities had no utility rendering them boilerplate over time. 
With MVVM it's fairly different - I mean Android ViewModels - your Context-sensitive functions can stay in Context-based views and your data-sensitive logic is left in ViewModel. You also have no way of contacting activity/fragment like we had with MVP so you'll eventually think of one or more smart boilerplate reducing solutions.

### Libraries

* [Android ViewModels](https://developer.android.com/topic/libraries/architecture/viewmodel)
  * This will contain all of your data and most of the logic (if not all)
  * For every screen you have, you'll need to create one of these as well
	
* [Koin](https://github.com/Ekito/koin)
  * Dependency injection
  * Kotlin DSL & delegated properties instead of annotations and code generation
  * Direct support for android ViewModels constructor injection
  * Say goodbye to dagger


* [Moshi](https://github.com/square/moshi)
  * JSON parser (adapter for retrofit), replacement for Gson
  * Generates adapters for your models - no reflection

* [Kotpref](https://github.com/chibatching/Kotpref)
  * Replaces SharedPreferences
  * Kotlin delegated properties instead of code generation - you can start using created preferences right away, without build

* [Room](https://developer.android.com/topic/libraries/architecture/room)
  * Sqlite wrapper

* [Binding collection adapters](https://github.com/evant/binding-collection-adapter)
  * Easily bind list of entities to recycler view (list view, spinner, ...) items
  * Say goodbye to annoying [RecyclerView] adapters
	
* [Dexter](https://github.com/Karumi/Dexter)
  * (Relatively) easily handles runtime permissions
	
* [Navigation architecture components](https://developer.android.com/topic/libraries/architecture/navigation/navigation-implementing)
  * Handles activity/fragment creation for you - just call pre-generated methods for current activity/fragment
  * This will be super useful as it gets to stable, however now it misses key features you'll probably need
  * There are workarounds so you can keep using this library, but you may be better off with 3rd party fragment transaction libraries. We recommend [FragNav](https://github.com/ncapdevi/FragNav), but you can use whatever you like
	
* [Retrofit](https://github.com/square/retrofit)
* [Glide](https://github.com/bumptech/glide)
* [Timber](https://github.com/JakeWharton/timber)