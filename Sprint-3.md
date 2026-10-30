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

## 2. Implemented business questions

1. Tomas: 

## 3. Eventual connectivity scenarios 

### 3.1.1 Antipatterns and Test conditions

The tables in **3.1.2** will reference both the antipatterns, mentioned in chapter 10 of the book. As well as some test conditions defined below in the following table:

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

Flutter:

| Field | Description |
|---|---|
| **ID** | 1. Login View |
| **Event Description** | While in the login view of the application the user will fill out their information yet the app will loose connectivity at some point between the user filling in the text and clicking the log in button |
| **System response** | The application will disable the log in button and will show a message that the connection has been lost and that the user will have to wait for the connection to go back up if they want to log into PlanSync |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | N/A |
| **Storage type** | N/A |
| **Stored data type** | N/A |

Kotlin:

| Field | Description |
|---|---|
| **ID** | 2. Create Plan View |
| **Event Description** | The user fills in the plan creation form but loses connectivity before tapping Save. |
| **System response** | Before launching the coroutine, the ViewModel generates a UUID for the plan on the client side. It then queues a `PendingAction.CreatePlan` in `OfflineSyncService`, clears the draft and sets `pendingSync = true` so a banner tells the user the plan will sync later. Once connectivity comes back, `OfflineSyncService.syncNow()` uploads the queued plan. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4, 5.5 |
| **Caching + retrieving** | `PlanDraftRepository` keeps the partially filled form in DataStore Preferences, so the user can leave the screen halfway and pick up where they left off. |
| **Storage type** | DataStore Preferences and an offline action queue saved as a JSON file through `PendingActionRepository` |
| **Stored data type** | The plan draft fields, which are name, date, hour, location, activityIds and origin, plus the serialized `CreatePlan` pending action |

| Field | Description |
|---|---|
| **ID** | 3. Invite Friends/Groups View |
| **Event Description** | The user opens the Invite screen with no connection and has never loaded contacts before, or taps Invite while offline. |
| **System response** | If contacts were never cached, `neverCached = true` in the UiState shows an explicit message saying "You're offline and no contacts are cached yet" instead of a silent empty list. If the user taps Invite while offline, the invite is queued as `PendingAction.SendInvite` and the contact is marked as Invited right away in the UI. When the connection returns, `InviteViewModel` reloads the contact list automatically through `distinctUntilChanged().filter { it }`. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4 |
| **Caching + retrieving** | The ViewModel keeps the contact list in memory. The `neverCached` flag tells apart a user who is offline with nothing cached from a user who simply has no contacts. |
| **Storage type** | Offline action queue saved as a JSON file through `PendingActionRepository` |
| **Stored data type** | The serialized `SendInvite` pending action with the planId and contactId |

| Field | Description |
|---|---|
| **ID** | 4. Plan Detail View |
| **Event Description** | The user opens a plan detail page while offline. |
| **System response** | `PlanRepository.getPlan()` forces a `Source.SERVER` Firestore fetch with an 8 second timeout on `Dispatchers.IO`. If it times out or fails, it falls back to `roomFallback()`, which reads from the local Room database. If neither source has data, `neverLoaded = true` asks the user to connect. RSVPs made offline are queued as `PendingAction.SetRsvp`. |
| **Antipatterns avoided** | 1.1, 2, 3.1, 5.4 |
| **Caching + retrieving** | Every successful Firestore fetch writes the plan, its activities and its participants to the `plans`, `plan_activities` and `participants` tables in Room on `Dispatchers.IO`. |
| **Storage type** | Room, a local SQLite relational database |
| **Stored data type** | Plan metadata, activity list and participant list |

## 4. Local storage, Catching, Multi-threading, and Concurrency strategies used throughout this sprint.

Before the full list of features used in this sprint we will present the strategies used by each team member for their deliverable. In this list we will present the definition of each strategy and an exploration of one place that they were used on the app. However, in the feature table on section **5.** below we will document the full use of these strategies on each feature.

Flutter:

### 4.0.1 Queue for sending data

This is a strategy we used to manage the facts that many requests for our application are user interactible (i.e the plan creation form) thus it was important for us to allow an offline storage of all those request that should resolve once the connection comes back on. The implementation of this strategy was two abstract classes `WriteQueue` and `PendingWrite`. 

The `PendingWrite` abstract class is basically an entry of the queue looks like this:

```dart
class PendingWrite<K extends Enum> {
  final int? id;
  final K kind;
  final String docId;
  final Map<String, dynamic> payload;

  const PendingWrite({
    this.id,
    required this.kind,
    required this.docId,
    required this.payload,
  });
}
```

It holds and `id` which is the identifier of that entry in the queue. `kind` which is an abstract enum allowing for the event to have a specific action (write, like, delete, etc). `docId` which is the document id of firebase and finally the payload which can basically be any json by transforming a map into it.

With this the `WriteQueue` abstract class then has 4 important methods.

1. `start()`: This method starts the queue and listens to the connectivity repository for changes in the connectivity status of the application to call the `flush() method`
2. `flush()`: This calls the method `send()` for all the enqueued PendingWrites.
3. `sumbit()`: This method queues another PendingWrite to the queue.
4. `send()`: Sends the PendingWrite 

What this abstraction lets us do 
 
### 4.1.1 Local Storage

For local storage we used various strategies that helped solve different features throughout the app.

#### 4.1.1.1 Local Relational Database

PlanSync used a local relational database for doing local storage of certain data used in the app such as activities, .... . The initialization of the local storage db took place in the `local_database.dart` file where the tables of the database where instantiated. The reason we made this a single shared file was so that the app didn't have to use multiple instances of the db singleton and the shared logic stayed in a single file. As the name of the strategy states this is basically a second backend for the application in where there is stored data and the repositories can access them through the local_store repositories instead of the usual firebase backend when needed.

- Tomas - Activities through local relational database

In order to protect the features relating to activities with a local db the following tables were created:

```mermaid
erDiagram
    activities ||--o{ activity_lists : "activityId"
    activities {
        TEXT id PK
        TEXT ownerId
        TEXT name
        TEXT address
        REAL expectedPrice
        TEXT notes
        TEXT tags "JSON list"
        TEXT visibility "private | public"
        TEXT likedBy "JSON list"
        TEXT photoUrl "nullable"
        REAL lat "nullable"
        REAL lng "nullable"
    }
    activity_lists {
        TEXT uid PK
        TEXT list PK "owned | liked | recommended"
        TEXT activityId PK, FK
        INTEGER position
    }
```

**`activities`**

| Column | Type | Constraint |
|---|---|---|
| `id` | TEXT | PRIMARY KEY |
| `ownerId` | TEXT | NOT NULL |
| `name` | TEXT | NOT NULL |
| `address` | TEXT | NOT NULL |
| `expectedPrice` | REAL | NOT NULL |
| `notes` | TEXT | NOT NULL |
| `tags` | TEXT | NOT NULL (JSON-encoded `List<String>`) |
| `visibility` | TEXT | NOT NULL (`private` / `public`) |
| `likedBy` | TEXT | NOT NULL (JSON-encoded `List<String>`) |
| `photoUrl` | TEXT | nullable |
| `lat` | REAL | nullable |
| `lng` | REAL | nullable |

**`activity_lists`**

| Column | Type | Constraint |
|---|---|---|
| `uid` | TEXT | NOT NULL, PK |
| `list` | TEXT | NOT NULL, PK (`owned` / `liked` / `recommended`) |
| `activityId` | TEXT | NOT NULL, PK, REFERENCES `activities(id)` |
| `position` | INTEGER | NOT NULL |

#### Example

`activities`

| id | ownerId | name | expectedPrice | tags | visibility | likedBy |
|---|---|---|---|---|---|---|
| `a1` | `u_tomas` | Picnic in Simón Bolívar | 0 | `["outdoors","free"]` | public | `["u_tomas"]` |
| `a2` | `u_anais` | Andrés Carne de Res | 120000 | `["food","night"]` | public | `["u_tomas","u_amelia"]` |
| `a3` | `u_amelia` | Monserrate hike | 30000 | `["outdoors"]` | public | `[]` |

`activity_lists`

| uid | list | activityId | position |
|---|---|---|---|
| `u_tomas` | owned | `a1` | 0 |
| `u_tomas` | liked | `a1` | 0 |
| `u_tomas` | liked | `a2` | 1 |
| `u_tomas` | recommended | `a3` | 0 |

Reading the **Liked** tab:

```sql
SELECT a.* FROM activities a
JOIN activity_lists l ON l.activityId = a.id
WHERE l.uid = 'u_tomas' AND l.list = 'liked'
ORDER BY l.position
```

→ `a1` (Picnic in Simón Bolívar), `a2` (Andrés Carne de Res)

The reasoning for this design was to allow the local backend to maintain the existing relationship of the activities as they can be (liked, private, or recommended) while simplifying the need to make query of filtering a single table to diferentiate the three tabs and thus a second auxiliary table activities_list was used.

Other than this I had to define the queries which were going to be used by the activity repository one of them being the list which uses the query above to return the list of activities of a certain tab:

```dart
Future<List<Activity>> list(String uid, ActivityList list) async {
    final db = await LocalDatabase.instance;
    final rows = await db.rawQuery(
      '''
      SELECT a.* FROM activities a
      JOIN activity_lists l ON l.activityId = a.id
      WHERE l.uid = ? AND l.list = ?
      ORDER BY l.position
      ''',
      [uid, list.name],
    );
    return rows.map(_fromRow).toList();
```

In the repository itself uses this implementation in the _savedThenServer function which is an auxiliary functions to other methods of the repository:

```dart
Stream<List<Activity>> _savedThenServer(
    String uid,
    ActivityList list,
    Query<Map<String, dynamic>> query,
  ) async* {
    yield await _local.list(uid, list);
    yield* query
        .snapshots(includeMetadataChanges: true)
        .where((snapshot) => !snapshot.metadata.isFromCache)
        .asyncMap((snapshot) async {
          final activities = snapshot.docs.map(_fromDoc).toList();
          await _local.saveList(uid, list, activities);
          return activities;
        });
  }
```

As we can see this function actually uses an interesting implementation of concurrency which is discussed in the section **4.1.4**

- Anais - Crew through local relational database

The crew schema has three main tables:
- people stores person details, with id as the primary key.
- crew_groups stores group details, also keyed by id.
- group_members links people to groups. Its composite primary key prevents duplicate rows for the same person and group. Its status distinguishes actual members from invitees.

```SQL
CREATE TABLE group_members (
  groupId TEXT NOT NULL REFERENCES crew_groups(id),
  userId TEXT NOT NULL REFERENCES people(id),
  status TEXT NOT NULL CHECK (status IN ('member', 'invited')),
  PRIMARY KEY (groupId, userId)
)
```

This relationship lets the app query group membership without copying a full person or group into each membership row.

In crew_local_store.dart, friends() reads only rows marked as friends:

```dart
final rows = await db.query(
  'people',
  where: 'is_friend = 1',
  orderBy: 'name COLLATE NOCASE, lastName COLLATE NOCASE',
);
```

When saving the friend list, the store uses a transaction: it clears the prior friend flags, writes the new friend details, then marks that a result has been saved. The transaction keeps these related updates together.

```dart
await db.transaction((txn) async {
  await txn.update('people', {
    'is_friend': 0,
    'email': null,
    'phone': null,
    'methods': null,
  });

  for (final friend in friends) {
    await _saveUser(
      txn,
      friend,
      isFriend: true,
      includePrivateFields: true,
    );
  }

  await txn.insert('crew_cache_state', {
    'cacheKey': 'friends_saved',
    'value': 1,
  }, conflictAlgorithm: ConflictAlgorithm.replace);
});
```

_saveUser stores email, phone, and reimbursement methods only when includePrivateFields is true. This is how the directory can keep basic profile details while contact details are kept for friends.


saveGroups() writes group records and their membership rows in a transaction. Membership rows use status = 'member'; invited users are stored separately with status = 'invited'.

```dart
await txn.insert('group_members', {
  'groupId': group.id,
  'userId': userId,
  'status': 'member',
}, conflictAlgorithm: ConflictAlgorithm.replace);
```

The groups() query joins the group and membership tables, returning only groups where the user is an accepted member:

```SQL
SELECT DISTINCT g.id, g.name, g.description
FROM crew_groups AS g
INNER JOIN group_members AS gm ON gm.groupId = g.id
WHERE gm.status = 'member'
ORDER BY g.name COLLATE NOCASE
```

This is a good example of why the data is relational: the app can combine the group and membership records using a SQL join.

memberCounts() groups membership rows by group ID and counts only accepted members. Invited users do not inflate the count.

```SQL
SELECT groupId, COUNT(*) AS memberCount
FROM group_members
WHERE status = 'member'
GROUP BY groupId
```

This lets the app calculate all saved counts in one local query rather than making a separate server count request for each group.

crew_cache_state records whether a friends or groups result has been saved. That lets the UI distinguish “the saved list is empty” from “this device has never loaded the list,” which supports the different empty and connection-required messages.


#### 4.1.1.2 Local Files

The strategy of local files for local storage involves saving app specific files to the phone of the user that can be re-read and used as a method to record and read data. For this implementation we created a `json_file_store.dart` file with the following implementations:

```dart
class JsonFileStore {
  Future<File> _file(String name) async {
    final dir = await getApplicationDocumentsDirectory();
    return File(join(dir.path, name));
  }

  Future<String?> read(String name) async {
    final file = await _file(name);
    if (!await file.exists()) return null;
    return file.readAsString();
  }

  Future<void> write(String name, String json) async {
    final file = await _file(name);
    await file.parent.create(recursive: true);
    await file.writeAsString(json);
  }
}
```

These functions can be accessed by any repository that wants to access the service of files. Of course each repository is in charge of using the file itself differently thus each member could implement a different feature.

- Tomas - Saved user profile with a local file.

The profile of the user is saved offline in a file of the form `me_<uid>.json` where the **uid** simply represents the user id that the user has in the online backend thus making each file unique should two users use the same phone. The file itself contains the JSON representation of the user's dart model which is then the same as the firestore database representation. This file is quite simple as it can actually store the full object since the user doesn't have much information.

The code for the repository use of this strategy is shown below:

```dart
String _meFile(String uid) => 'me_$uid.json';

  Future<User?> _readMe(String uid) async {
    final text = await _files.read(_meFile(uid));
    if (text == null) return null;
    try {
      return User.fromJson(jsonDecode(text) as Map<String, dynamic>);
    } catch (_) {
      return null;
    }
  }

  Future<User?> currentUser(String uid) async {
    try {
      _connectivity.ensureOnline();
      final doc = await _users
          .doc(uid)
          .get(const GetOptions(source: Source.server))
          .timeout(const Duration(seconds: 8));
      if (!doc.exists) return null;
      final user = _getUserFromDoc(uid, doc.data()!);
      _userCache.put(user);
      await _saveLocal(user);
      return user;
    } catch (_) {
      final saved = await _readMe(uid);
      if (saved == null) rethrow;
      _userCache.put(saved);
      return saved;
    }
  }
```

First the `currentUser()` function asks for online connectivity which when it fails will fallback to the `readMe()` function which will decode the json that comes from reading the user's current file. Should no file exist then the function will throw and the repository will return an error which the VM can notify the view as the fact that the user must connect to see their profile. 

- Anais - Friend requests, group invites, and plan invite suggestions

*Friend Requests*
friend_repository.dart stores incoming requests with the requester’s basic display details and outgoing requests as JSON in friend_requests_<uid>.json:

```dart
final contents = jsonEncode({
  'incoming': incoming.map((request) {
    final requester = requesters[request.fromUserId];
    return {
      ..._requestToJson(request),
      'requester': requester == null
          ? null
          : {
              'id': requester.id,
              'name': requester.name,
              'lastName': requester.lastName,
              'username': requester.username,
              'photoUrl': requester.photoUrl,
            },
    };
  }).toList(),
  'outgoing': outgoing.map(_requestToJson).toList(),
});

_files.write('friend_requests_$uid.json', contents);
```

The requester details let the incoming-request list show names and photos from saved data. The outgoing list also supports offline duplicate-request checks. Writes are chained through _requestFileWrite, so if several request updates happen close together, they are written in order instead of an older snapshot finishing last and overwriting newer data.

*Group Invitations*

group_repository.dart saves each pending invitation together with its group details in group_invites_<uid>.json:

```dart
final cached = invitations
    .where((invitation) => groupsById.containsKey(invitation.groupId))
    .map((invitation) => CachedGroupInvitation(
          invitation: invitation,
          group: groupsById[invitation.groupId]!,
        ))
    .map((entry) => entry.toJson())
    .toList();

final contents = jsonEncode(cached);
_files.write('group_invites_$uid.json', contents);
```

Including the group data means the offline screen can display the group name without needing to fetch that group from Firestore. The cachedInvitationsForUser method reads and decodes this file when needed.

*Plan Invite Suggestions*

plan_repository.dart saves suggestions from the analytics result in invite_suggestions_<uid>.json:

```dart
Future<void> saveInviteSuggestions(
  String uid,
  InviteSuggestionIds suggestions,
) => _files.write(
  _inviteSuggestionsFile(uid),
  jsonEncode(suggestions.toJson()),
);
```
The model’s toJson and fromJson methods serialize and restore the suggestion IDs. In plan_detail_viewmodel.dart, loadSuggestions() fetches and saves suggestions online, then reads the saved file offline or after a fetch failure. If neither source has suggestions, it sets the connection-required state.

### 4.1.2 Caching

#### 4.1.2.1 Least Recently Used cache (LRU)

The LRU was used as a means to cache different data in PlanSync. As flutter has no specific implementation of the LRU and also the fact that we as a team wanted to earn the maximum amount of points for this implementation we each implemented a version of the cache as a **Class** object which owns an _entries LinkedHashMap (flutter's representation of a map) object to represent the queue. The object will basically have two functions which are **put** and **get** which each team member implemented for their views' own necesities, as well as define other tailored parameters (eviction rules, size, etc) for their own cache functionality.

- Tomas - Place Search Cache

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

- Anais - User Profile Cache

When a screen needs a user’s profile (a name, a photo, a crew member in a list), UserRepository would normally have to read the user’s document from Firestore every time. To avoid that, and to keep profiles visible when the connection drops, the repository keeps an LRU cache of the last 50 user profiles it has seen. Each entry also expires after 10 minutes, so the app doesn’t keep showing outdated data for long while online.

The LRU object looks like this:

```dart
class UserCache {
  UserCache({
    this.capacity = 50,
    this.timeToLive = const Duration(minutes: 10),
  });

  final int capacity;
  final Duration timeToLive;
  final _entries = <String, _CachedUser>{};

  User? get(String id, {bool allowStale = false}) {
    final entry = _entries.remove(id);
    if (entry == null) return null;
    _entries[id] = entry;
    if (!allowStale && DateTime.now().difference(entry.savedAt) >= timeToLive) {
      return null;
    }
    return entry.user;
  }

  void put(User user) {
    _entries.remove(user.id);
    _entries[user.id] = _CachedUser(user, DateTime.now());
    while (_entries.length > capacity) {
      _entries.remove(_entries.keys.first);
    }
  }
}
```

The _entries object is a regular Dart map, which keeps insertion order, so the first key is always the least recently used entry and the last key is the most recently used. Both get and put remove the entry and insert it again, which moves it to the end of the map. When put pushes the cache over its capacity of 50, the first key is removed, so the user who has gone the longest without being read or saved is the one that disappears. Unlike the place search cache, which evicts several entries at once, this one evicts exactly one at a time.

What makes this cache different is the time-to-live. Each entry is wrapped in a _CachedUser that stores the user together with the moment it was saved. When get finds an entry older than 10 minutes it returns null, which tells the caller to fetch a fresh copy. The allowStale flag skips that age check, and an expired entry is not deleted when it is read, which is what makes the offline fallback possible.

The repository’s getUser is where the cache and the network come together. It first asks the LRU, allowing stale entries only when the phone is offline. If it finds something it returns it right away. If the phone is offline and nothing is cached it returns null. Otherwise it queries Firestore, stores the result with put and returns it. If the document no longer exists, the cached entry is removed. If the connection drops mid-request, it falls back to the stale entry, and any other error is rethrown.

```dart
Future<User?> getUser(String id) async {
  final online = _connectivity.isOnline;
  final cached = _userCache.get(id, allowStale: !online);
  if (cached != null) return cached;
  if (!online) return null;

  try {
    _connectivity.ensureOnline();
    final doc = await _users
        .doc(id)
        .get(const GetOptions(source: Source.server))
        .timeout(const Duration(seconds: 8));
    if (!doc.exists) {
      _userCache.invalidate(id);
      return null;
    }
    final user = _getUserFromDoc(id, doc.data()!);
    _userCache.put(user);
    return user;
  } catch (_) {
    if (!_connectivity.isOnline) {
      return _userCache.get(id, allowStale: true);
    }
    rethrow;
  }
}
```

The allowStale: !online argument is the key line. While online, an expired profile is refetched; while offline, there is nothing to refetch from, so showing a slightly old profile is better than showing nothing.

Finally, when a profile or photo is updated, the cached copy would be wrong, so those methods call invalidate before writing to Firestore. The next getUser for that user is then a cache miss and loads the updated data. Methods like createUser, saveProfile and currentUser instead call put directly so the new data is available immediately.

#### 4.1.1.3

### 4.1.3 Multithreading

When it comes to flutter it is a bit complicated to use multithreading in the usual format as flutter's applications run on a single thread and prevent branches for parallelism. However there are certain features that model mutlithreading with flutter's own limitations. The ones used are:

1. Isolate: This method allows flutter to create a separate process from the main application to work on a specific task. This is useful when flutter might need to leave a heavy background process running while also allowing the user to proceed with their use of the app.

- Tomas - Plans file reading isolation 

The local storage strategy used to locally store the plans of the user was of files. However, unlike the files for the user's information, these files have much more information and are generally bigger than the user files I talked about before. For this reason I decided to implement a method in the `plan_repository` which decodes the file for the plans isolated from the main thread. 

The full pipeline works as follows:

The plans VM asks the repository for the plans of the user via the `plansForUserMethod`

```dart
Stream<List<Plan>> plansForUser(String uid) async* {
    final file = _plansFile(uid);
    final saved = await _readPlans(file);
    if (saved != null) yield saved;
    yield* _plans
        .where('participantsIds', arrayContains: uid)
        .snapshots(includeMetadataChanges: true)
        .where((snapshot) => !snapshot.metadata.isFromCache)
        .asyncMap((snapshot) async {
          final plans = snapshot.docs
              .map((d) => _fromData(d.id, d.data()))
              .toList();
          await _files.write(
            file,
            jsonEncode([for (final p in plans) p.toJson()]),
          );
          return plans;
        });
  }
```

what's important for this strategy is the first two lines which attempt to read the file because of a **Cache first network second** strategy. The second line will call the `_readPlans()` function which looks like this:

```dart
 Future<List<Plan>?> _readPlans(String name) async {
    final text = await _files.read(name);
    if (text == null) return null;
    try {
      return await Isolate.run(() => decodePlans(text));
    } catch (_) {
      return null;
    }
  }
```

In the try block the function will await an Isolate process which runs the function `decodePlans()` which looks like this:

```dart
List<Plan> decodePlans(String text) => [
  for (final p in jsonDecode(text) as List)
    Plan.fromJson(p as Map<String, dynamic>),
];
```

The reason that the function `decodePlans()` created and sent on it's own is because if we tried to call the Isolate over the function `readPlans` then dart will send the context of that function which includes the firebase instance which would result in an error. In this case however, only the decoding itself is sent into the Isolate which 'isolates' the CPU heavy decoding process into it's own thread. After the process is done the pipeline goes backwards until the repository is ready to send the information out.

### 4.1.4 Concurrency

In the project there are two ways we handled Futures (which are dart's representation of a variable or data that is yet to come)

1. Async/Await: These reserved words tell dart that the process that is happening within an **Async** function is going to happen asynchronously and that it can continue with other tasks of the app while this one finished. The **await** reserved word can be used to tell a process that we know is asynchronous to wait until it returns so that it can proceed. These words and the use of them is important for things such as db interaction of logic that happens after the user's interaction without the need for an immediate solution viewwise in the app.

- Tomas - Plans for user

The repository uses the async/await strategy when asked to give the plans of a certain user. The function is the one I showed previously in the Isolate example:

```dart
Stream<List<Plan>> plansForUser(String uid) async* {
    final file = _plansFile(uid);
    final saved = await _readPlans(file);
    if (saved != null) yield saved;
    yield* _plans
        .where('participantsIds', arrayContains: uid)
        .snapshots(includeMetadataChanges: true)
        .where((snapshot) => !snapshot.metadata.isFromCache)
        .asyncMap((snapshot) async {
          final plans = snapshot.docs
              .map((d) => _fromData(d.id, d.data()))
              .toList();
          await _files.write(
            file,
            jsonEncode([for (final p in plans) p.toJson()]),
          );
          return plans;
        });
  }
```

What it's important for this example however happens after a file is already decoded. The first clues that show that is is a process that is happening asynchronously is the contract itself. The function is going to return a Stream which is is just a many futures over a period of time. Due to the fact that it isn't just one future returning I needed to use async* which basically says to the caller "Expect one or many futures over this connection". After the contract the function does a **Cache then network** strategy by first decoding the local file and **yielding** the result. The concept of **yielding** is the function saying "I am returning this but I am not done" since in this case the connection will remain open after the offline data for if the app has connection the following yield* will return the actual firestore stream that has a connection to the actual firebase collection.

A simple analogy is as if the plans viewmodel created a funnel between themselves and the repository expecting some data over time and will keep it open until the VM itself disposes it. If the repository finds local data it will send through the funnel (yield) the first piece of data which is the offline plans saved on the phone. Later if the phone has connection the funnel will send data for as long as firestore notifies (yield*) or until the funnel itself is closed.

2. Handlers: Handlers in flutter are in practice doing something similar to async await however they are used more like promises in JavaScript with the .then() and .catchError() callers that make them more useful in scenarios where the Future data needs to be handled immediately for the return or there is much less asynchronous calls in the functions.

- Tomas - Like an activity

When the user likes an activity the view tells the viewmodel that it needs to handle that. This is what the view model does:

```dart
Future<bool> toggleLike() {
    final liked = !isLiked;
    final before = activity;
    final likedBy = List<String>.from(activity.likedBy);
    liked ? likedBy.add(_uid) : likedBy.remove(_uid);
    activity = Activity(
      id: activity.id,
      name: activity.name,
      address: activity.address,
      expectedPrice: activity.expectedPrice,
      notes: activity.notes,
      tags: activity.tags,
      visibility: activity.visibility,
      ownerId: activity.ownerId,
      likedBy: likedBy,
      photoUrl: activity.photoUrl,
      lat: activity.lat,
      lng: activity.lng,
    );
    notifyListeners();

    return _repository
        .setLiked(_uid, activity, liked: liked)
        .then((sent) => !sent)
        .catchError((_) {
          activity = before;
          notifyListeners();
          return false;
        });
  }
```

It first get the activity that the viewmodel is currently holding and sets the like value to the opposite of the current (like/unlike) then it amends the list of likedBy to add the user that just liked the activity and then creates the new activity and saves it as the VM's new parameter and notifies. This first notification is an optimistic update as it tells the view "Hey update your view the like is good" however then the handler actually requests the repository to make the change via `setLiked()` then the handler says return the opposite of sent which really tells the viewmodel: Was the like queued offline or sent online? So that the view can act accordingly. The rest of the handler catches the error and falls back to the activity before the like accordingly and notifies the view.

Kotlin:

### 4.2.1 Local Storage

#### 4.2.1.1 Local Relational Database with Room

- Maria - Plan Detail through Room

I used Room 2.7.1 with KSP as a local relational database so Plan Detail data is available offline. The schema has three tables.

| Table | Contents |
|---|---|
| `plans` | Plan id, title, date, cost per person, status and category |
| `plan_activities` | Activities that belong to a plan, linked through `planId` |
| `participants` | Participants of a plan, linked through `planId` |

The DAO defines upsert and delete operations, so a fresh Firestore fetch replaces the stale cached version in one go.

```kotlin
@Dao
interface PlanDao {
    @Query("SELECT * FROM plans WHERE id = :planId")
    suspend fun getPlan(planId: String): PlanEntity?

    @Query("SELECT * FROM plan_activities WHERE planId = :planId")
    suspend fun getActivities(planId: String): List<PlanActivityEntity>

    @Upsert
    suspend fun upsertPlan(plan: PlanEntity)

    @Upsert
    suspend fun upsertActivities(activities: List<PlanActivityEntity>)

    @Query("DELETE FROM plan_activities WHERE planId = :planId")
    suspend fun deleteActivities(planId: String)
}
```

`PlanRepository.getPlan()` follows a write-through strategy. After every successful Firestore fetch it updates Room, and whenever Firestore can't be reached it calls `roomFallback()` without the user noticing anything.

```kotlin
// After a successful Firestore fetch, write to Room on the IO thread
planDao?.let { dao ->
    withContext(Dispatchers.IO) {
        dao.upsertPlan(plan.toEntity())
        dao.deleteActivities(planDoc.id)
        dao.upsertActivities(activities.map { it.toEntity(planDoc.id) })
        dao.deleteParticipants(planDoc.id)
        dao.upsertParticipants(participants.map { it.toEntity(planDoc.id) })
    }
}
```

#### 4.2.1.2 DataStore Preferences for Plan Drafts

- Maria - Create Plan draft

`PlanDraftRepository` uses Jetpack DataStore Preferences to keep the Create Plan form between sessions. Every field change calls `saveDraft()`, so the user never loses a half-filled form after leaving the screen or getting interrupted.

```kotlin
suspend fun save(draft: Draft) {
    store.edit { prefs ->
        prefs[KEY_NAME]         = draft.planName
        prefs[KEY_DATE]         = draft.selectedDateMillis ?: -1L
        prefs[KEY_HOUR]         = draft.selectedHour
        prefs[KEY_MINUTE]       = draft.selectedMinute
        prefs[KEY_LOCATION]     = draft.locationText
        prefs[KEY_COUNT]        = draft.participantCount
        prefs[KEY_PUBLIC]       = draft.isPublic
        prefs[KEY_ACTIVITY_IDS] = draft.selectedActivityIds.joinToString(",")
        prefs[KEY_ORIGIN]       = draft.origin.orEmpty()
        prefs[KEY_SOURCE_ID]    = draft.sourceId.orEmpty()
    }
}
```

When the screen opens, `CreatePlanViewModel` calls `loadDraft()`. This restores every field and matches the saved activity IDs against the live activity list, so the activities the user had picked still show as selected after the list reloads from Firestore.

#### 4.2.1.3 Local JSON File for the Insights Cache

- Maria - Most popular day insight

`InsightsRepository` reads the `insights/popular_days` document from Firestore and writes the sorted result to `popular_days.json` on the device. If the read fails because the phone is offline or the request times out, it reads from that file instead. This feeds the "Most popular day" card in the Create Plan screen without needing a live connection.

```kotlin
suspend fun getPopularDays(): List<PopularDay> {
    return try {
        val doc = db.collection("insights").document("popular_days").get().await()
        if (!doc.exists()) return readFromCache()
        val raw = (doc.get("days") as? Map<*, *>) ?: return readFromCache()
        val days = raw.mapNotNull { (k, v) ->
            val day = k as? String ?: return@mapNotNull null
            val count = (v as? Number)?.toInt() ?: return@mapNotNull null
            PopularDay(day, count)
        }.sortedByDescending { it.count }
        writeToCache(days)
        days
    } catch (_: Exception) {
        readFromCache()
    }
}
```

### 4.2.2 Caching

#### 4.2.2.1 LRU Cache for User Profiles

- Maria - Participant profiles in Plan Detail

I implemented `UserProfileCache` with Android's `android.util.LruCache` to cache the participant profiles fetched from Firestore. The cache holds up to 200 entries, and on top of the usual size-based LRU eviction I added a time-based eviction. Entries older than 10 minutes count as stale and force a fresh Firestore fetch.

```kotlin
object UserProfileCache {
    private const val TTL_MS = 10 * 60 * 1000L

    private val cache = object : LruCache<String, Pair<Participant, Long>>(200) {
        override fun sizeOf(key: String, value: Pair<Participant, Long>) = 1
    }

    fun put(uid: String, participant: Participant) {
        cache.put(uid, Pair(participant, System.currentTimeMillis()))
    }

    fun get(uid: String): Participant? {
        val entry = cache.get(uid) ?: return null
        if (System.currentTimeMillis() - entry.second > TTL_MS) {
            cache.remove(uid)
            return null
        }
        return entry.first
    }
}
```

In `PlanRepository.fetchGoingParticipants()`, a cache hit skips the Firestore round-trip completely. Only the UIDs that miss the cache are batched into a Firestore `whereIn` query.

```kotlin
goingIds.forEach { uid ->
    val cached = UserProfileCache.get(uid)
    if (cached != null) participants.add(cached) else uncachedIds.add(uid)
}
// Only uncachedIds hit Firestore
```

#### 4.2.2.2 Two-Level Image Cache with Coil

- Maria - Contact and participant avatars

Contact and participant avatars use Coil's `AsyncImage` with both the memory and disk cache keys set to the user's ID. This gives a two-level cache that checks RAM first, then disk, then the network, so avatars load instantly when the user comes back to a screen and still survive the app being killed.

```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(contact.photoUrl)
        .memoryCacheKey(contact.id)
        .diskCacheKey(contact.id)
        .crossfade(true)
        .build(),
    contentScale = ContentScale.Crop,
    modifier = Modifier.fillMaxSize()
)
```

### 4.2.3 Multithreading

- Maria - Plan Detail loading

I used Kotlin coroutine dispatchers to send each kind of work to the thread pool that fits it.

1. `Dispatchers.IO` handles all Room reads and writes and all Firestore fetches, through `withContext(Dispatchers.IO)` in `PlanDetailViewModel.loadPlan()` and in every `PlanRepository` database operation. This keeps blocking I/O off the Main thread.
2. `Dispatchers.Default` handles the CPU-bound cost aggregation in `PlanRepository.getPlan()`, which sums the activity prices and divides them by the number of participants.
3. The activities of a plan are fetched in parallel with `async` and `awaitAll`. Instead of waiting for n round-trips one after the other, the screen waits roughly as long as the slowest single fetch.

```kotlin
val activities = coroutineScope {
    activityIds.map { actId ->
        async(Dispatchers.IO) { fetchActivity(actId) }
    }.awaitAll()
}.filterNotNull()
```

### 4.2.4 Concurrency

1. StateFlow and collectAsStateWithLifecycle as the Observer pattern. Every ViewModel exposes a single `uiState: StateFlow<UiState>` that the Composable collects with `collectAsStateWithLifecycle()`. This way the UI only reacts to state changes while its lifecycle is at least STARTED, which avoids updating composables that are off screen and prevents memory leaks.

```kotlin
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```

2. Auto-refresh on reconnect. Both `InviteViewModel` and `CreatePlanViewModel` listen to `NetworkMonitor.isOnline` with `distinctUntilChanged().filter { it }`, so data only reloads on the switch from offline to online and there are no redundant fetches.

```kotlin
viewModelScope.launch {
    networkMonitor.isOnline
        .distinctUntilChanged()
        .filter { it }
        .collect { currentPlanId?.let { id -> loadContacts(id) } }
}
```

`distinctUntilChanged()` makes the flow emit only when connectivity actually changes, and `filter { it }` drops the offline events so the block only runs when the phone comes back online.

3. Idempotent offline writes. `CreatePlanViewModel` generates the `planId` as a UUID before launching the save coroutine. The same ID is used whether the write goes through right away or gets queued for later, so replaying the queued action can never create a duplicate plan.

```kotlin
val planId = UUID.randomUUID().toString()
// planId passed to both OfflineSyncService.createPlanOffline() and planRepository.createPlan()
```
