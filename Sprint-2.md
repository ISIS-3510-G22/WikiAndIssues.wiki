# Sprint 2

## 1. Business Questions

## 2. Analytics Pipeline

## 3. Architectural Design

### 3.1 Overall Architecture

#### 3.1.1 Classes Diagram

#### 3.1.2 Components Diagram

#### 3.1.3 Deployment Diagram

### 3.2 Architectural Pattern

We chose the MVVM architectural pattern for PlanSync. This pattern is broadly composed of three pilars:

1. Model: This layer hold the plain domain entities (User, Group, ...).

2. ViewModel: This layer is responsible for the orchestration of business logic by using services or repositories for example, as well as the one responsible for maintaining the state of its assigned view.

3. View: The view layer contains the UI that the final user interacts and observes. Each view has their own ViewModel which will give them all the necessary data that the view needs to show the user.

The specific reasons as to why the selection of this pattern relies on two important facts: First, the View-ViewModel state management felt like it fitted with the business requirements of PlanSync such as how a plan can be updated at any tiem and all the users should get the updated version shown to them. Second the MVVM pattern  separation of concerns logic implies that there is low coupling between layers of the application making development, testing and other situations easily scalable and manageable.

The specific implementations on each framework are as follows:

#### 3.2.1 Flutter Specifications:

1. Model (/models): The models are going to be plain Dart entities.

2. Data repositories (/data): This is the intermediary layer between the ViewModel and the Models. These repositories are going to be in the /data folder and they are going to be the ones in charge of connecting to the database and creating the respective models.

3. Services (/services): These are going to be app wide services exposed to ViewModels that can be reused on different part of the applications. These services can also access the different repositories to get the information similar to the view models with the only difference that they are not responsible for a view's state.

4. ViewModels (/ViewModels): The view models are going to manage view specific business logic as well as the state of their assigned views with the use of flutter's built in ChangeNotifiers. We choose not to introduce a separate domain layer for the ViewMno odels as between the services and the ViewModels' logic the full domain layer would be covered and in favor of keeping the logic lean we choose to skip it.

5. Views (/Views): These are going to be flutter widgets that are going to serve as the UI that the user sees and interacts with.

The inspiration for this solution is on part thanks to Hungrimind's [video](https://www.youtube.com/watch?v=62P2fbxo45M) on flutter MVVM architecture.

### 3.3 Design Patterns

Different design patters were chosen to fulfill the necessities of both the architecture in general and the selected architecture design.

#### 3.3.1 Flutter Specifications

**Observer Pattern**

This pattern fits right in with the selection of architecture as the Views (Observers) constantly get updates from the ViewModels (Notifiers) with respect to changes to the application data. This pattern is going to be implemented using flutter's built in ChangeNotifier framework which allows for an observer to receive information from a notifier through notifyListeners(). 

**Singleton Pattern**

This pattern is quite important in the application for two specific components: the database access and application themes. In the case of the database it is common and a good practice to use dependency injection when dealing with a database across a project. Thus, we can create a singleton instance of the Firebase connection which is injected into the repositories as needed. On the other hand the application themes are not going to change so it makes sense to create them as a singleton to be injected into the components that need those instructions

**Factory Pattern**

The rationale behind the selection of this pattern is that some entities in PlanSync such as notifications or activities can be generalized into an abstract class which can be later instantiated by a factory into they more specific forms such as RSVP notifications or a sponsored activity.

## 4. List of implemented features