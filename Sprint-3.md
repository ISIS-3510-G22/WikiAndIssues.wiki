# Sprint 3

## 1. Corrections from VV Sprint 2

Flutter:

During the Viva Voce of the Sprint 2 we had a important note from Camilo with regards to the separation of concerns regarding the MVVM pattern more specifically with the model of the application. Before we had the model be singular entities which were the dart equivalent repreesentation of the entities of the backend. Moreover, we had our repositories, functions and services in the root directory of the application doing the functions specified in the previous sprint. Camilo taugh us that it was important to have all of those separate concerns in a singular **Model** folder and that those other folders should be held within it. 

With that in mind our root folder now looks like this 