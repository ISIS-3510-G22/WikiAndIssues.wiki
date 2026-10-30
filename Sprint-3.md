# Sprint 3

## 1. Corrections from VV Sprint 2

Flutter:

During the Viva Voce of the Sprint 2 we had a important note from Camilo with regards to the separation of concerns regarding the MVVM pattern more specifically with the model of the application. Before we had the model be singular entities which were the dart equivalent repreesentation of the entities of the backend. Moreover, we had our repositories, functions and services in the root directory of the application doing the functions specified in the previous sprint. Camilo taugh us that it was important to have all of those separate concerns in a singular **Model** folder and that those other folders should be held within it. 

With that in mind our root folder now looks like this:

Model (/model): The model for the MVVM pattern which will hold the business logic of the application

Data repositories (/model/data): This is the intermediary layer between the ViewModel and the entities. These repositories are going to be in the /data subfolder of the model and they are going to be the ones in charge of connecting to the database and creating the respective models.

Services (/model/services): These are going to be app wide services exposed to repositories that can be reused on different parts of the application and implement a specialized service that the app needs. 

ViewModels (/viewmodels): The ViewModels are going to manage view specific logic as well as the state of their assigned views with the use of Flutter's built in ChangeNotifiers. We chose not to introduce a separate domain layer for the ViewModels as between the repositories, services and the ViewModels' logic the full domain layer is already covered, and in favor of keeping the logic lean we chose to skip it.

Global ViewModels (/viewmodels/global): These special viewmodels with manage app wide logic and state that many views can access to get information not unique to a certain view such as the app's theme or as we will explain further down the offline connectivity state of the app.

Views (/views): These are going to be Flutter widgets that serve as the UI the user sees and interacts with.

Utilities (/utils): Are widgets or functions that many views use and can be recycled and unified for less repetitive code.

## 2. Eventual connectivity scenarios 

Flutter:

### 2.1.1 Antipatterns and Test conditions

The tables in **2.1.2** will reference both the antipatterns, mentioned in chapter 10 of the book. As well as some test conditions defined below in the following table:


| # | Condition | How to reproduce on a real phone |
|---|---|---|
| C1 | Offline at launch, used before | Use the view online → airplane mode → force-stop → open |
| C2 | Offline, view never opened (nothing stored) | Sign in online, never open the view → airplane mode → open it |
| C3 | Offline at launch, signed out | Sign out online → airplane mode → open |
| C4 | Connection lost while on the view | Open the view → airplane mode |
| C5 | Action offline, then reconnect | Airplane mode → act → check the UI → airplane mode off → check a second phone |
| C6 | App killed with queued items | Airplane mode → act → force-stop → airplane mode off → open |
| C7 | Wi-Fi without internet | Join the hotspot of a phone with mobile data off (exercises the 8 s timeouts) |
| C-BT | Bluetooth with no internet | Both phones in airplane mode with Bluetooth turned back on |

### 3.1.2 Eventual Connectivity scenarios

In order to protect our app's views from loosing functionality due to a loss in connection we defined the following eventual connectivity scenarios for each one. 

| Field | Description |
|---|---|
| **ID** | 1. Login View |
| **Event Description** | While in the login view of the application the user will fill out their information yet the app will loose connectivity at some point between the user filling in the text and clicking the log in button|
| **System response** | The application will disable the log in button and will show a message that the connection has been lost and that the user will have to wait for the connection to go back up if they want to log into PlanSync |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | N/A |
| **Storage type** | N/A |
| **Stored data type** | N/A |

## 4. Local storage, Catching, Multi-threading, and Concurrency strategies used throughout this sprint.

Before the full list of features used in this sprint we will present the strategies used by each team member for their deliverable. In this list we will present the definition of each strategy and an exploration of one place that they were used on the app. However, in the feature table on section **5.** below we will document the full use of these strategies on each feature.

Flutter:

### 4.1.1 Local Storage

For local storage we used various strategies that helped solve different features throughout the app.

#### 4.1.1.1 Local Relational Database

PlanSync used a local relational database for doing local storage of certain data used in the app such as activities, .... . The initialization of the local storage db took place in the `local_database.dart` file where the tables of the database where instantiated. The reason we made this a single shared file was so that the app didn't have to use multiple instances of the db singleton and the shared logic stayed in a single file. As the name of the strategy states this is basically a second backend for the application in where there is stored data and the repositories can access them through the local_store repositories instead of the usual firebase backend when needed.

1. Tomas - Activities through local relational database

In order to protect the features relating to activities with a local db the following tables were created 




### 4.1.2 Catching

#### 4.1.2.1 Least Recently Used cache (LRU)

The LRU was used as a means to cache different data in PlanSync. As flutter has no specific implementation of the LRU and also the fact that we as a team wanted to earn the maximum amount of points for this implementation we each implemented a version of the cache as a **Class** object which owns an _entries LinkedHashMap (flutter's representation of a map) object to represent the queue. The object will basically have two functions which are **put** and **get** which each team member implemented for their views' own necesities, as well as define other tailored parameters (eviction rules, size, etc) for their own cache functionality.

- Tomas: Place Search Cache

When creating or editing an activity the user is able to connect to the GEOAPIFY API to search for a specific address they might to input into the system. More over when using this system by default the app is able to enrich the activity location with coordinates to do all sorts of stuff. The problem with this connection however is the fact that it needs an internet connection to work. The LRU solves this necessity by storing the last 20 results that GEOAPI gave the app while online and stores them so that if the connection when off while editing the app it is highly likely that the user is still goin to be able to fill the address with the GEOAPIFY details.

The LRU object looks like this:

```dart
import 'package:plansync/model/models/place.dart';

class PlaceSearchCache {
  static const capacity = 20;
  static const evictionWindow = 5;

  final _entries = <String, List<Place>>{};

  List<Place>? get(String query) {
    final places = _entries.remove(query);
    if (places != null) _entries[query] = places;
    return places;
  }

  void put(String query, List<Place> places) {
    _entries.remove(query);
    _entries[query] = places;
    if (_entries.length > capacity) {
      final oldest = _entries.keys.take(evictionWindow).toList();
      for (final key in oldest) {
        _entries.remove(key);
      }
    }
  }
}
```

The _entries object itself is the same as explained above and the customization has a capacity of 20 which means it can store at most 20 results at a time and should the queue be full as seen in like **19** the eviction window will take the 5 oldest entries and replace them with new ones.

The way the map itself works to get the cache data as seen in the **get()** function is tot ask for the query itself. So a query of "El Corral" might bring 10 possible "El Corral" restaurants and they will become the cached suggestions.

In the repository itself the search now first involves the LRU and then should the phone be online asks queries the API itself and the cycle continues:

```dart
 Future<List<Place>> search(String query) async {
    final key = query.trim().toLowerCase();
    final cached = _cache.get(key);
    if (cached != null) return cached;
    _connectivity.ensureOnline();
    final places = await _fetch(key).timeout(const Duration(seconds: 8));
    _cache.put(key, places);
    return places;
  }
```

#### 4.1.1.3

### 4.1.3 Multithreading

When it comes to flutter it is a bit complicated to use multithreading in the usual format as flutter's applications run on a single thread and prevent branches for parallelism. However there are certain features that model mutlithreading with flutter's own limitations. The ones used are:

1. Isolate: This method allows flutter to create a separate process from the main application to work on a specific task. This is useful when flutter might need to leave a heavy background process running while also allowing the user to proceed with their use of the app.

Tomas - Plans file reading isolation 

### 4.1.4 Concurrency

The two ways we handeled Futures (which are dart's representation of a variable or data that is yet to come) are

1. Async/Await: These reserved words tell dart that the process that is happening within an **Async** function is going to happen asynchronously and that it can continue with other tasks of the app while this one finished. The **await** reserved word can be used to tell a process that we know is asyncronous to wait until it returns so that it can proceed. These words and the use of them is important for things such as db interaction of logic that happens after the user's interaction without the need for an immediate solution viewwise in the app.

2. Handlers:  Handlers in flutter are in practice doing something similar to async await however they are used more like promises in JavaScript with the .then() and .catchError() callers that make them more usefull in scenarios where the Future data needs to be handled immediatly for the return or there is much less asyncronous calls in the functions.