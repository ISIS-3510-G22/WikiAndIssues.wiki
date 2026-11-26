# Sprint 4

## 1. Corrections from Sprint 3

### Flutter

#### 1.1 Group Invitations
Group membership and pending-invite updates now stream into the group detail, group list, and invite page. Online duplicate-invite checks use the server and refresh stale local membership data.

#### 1.2 Sign-up Validation
Fields now validate when focus leaves them, instead of when the create button is pressed. Character limit was also added to passwords, must be within 8-64 characters.

## 2. Value proposition justification

## 3. Performance scenarios and micro-optimizations

### Flutter

#### 3.1 Plans view scrolling and avatars

The first performance scenario analyzed the view 

#### 3.2 Friend search debouncer


## 4. New views

### Flutter

#### 4.1 Our Outings
Opened from Group detail. Shows outings together, the latest outing data, and a ranking of group members by attendance. It only includes plans the signed-in user is attending where at least one other group member is also going. MatchOutings runs in an isolate, it filters eligible plans, builds outing records, and counts attendance. History is saved in SQLite with marker to distinguish no saved data from an empty history. A group-keyed LRU cache holds up to 10 histories and is cleared when the user signs out. The repository fetches plans from the server with an 8s timeout, it falls back to local storage if the fetch fails. The view refreshes when connectivity returns and distinguishes loading, offline with no saved history, offline with saved history, and an online empty group.

## 5. List of implemented features

## 6. Business Questions

## 7. Release of the app

## 8. Ethics video