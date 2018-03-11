# Documentation
## User Documentation
To run the application locally clone or download the application. Navigate to the folder an run `ng start`. Now open your browser at `localhost:4200`. The application can be tested with the sample provided in the *resources/samples* folder. To start interacting with the tool check out the [[getting started guide | Getting Started]].
## Technical Documentation
This documentation focuses on needs of developers and contributors of this repository. It contains an introduction to this tool's architecture and how the components collaborate with each other.
### Architecture
[[https://github.com/bptlab/scylla-ui/blob/master/resources/images/wiki/scylla_ui-architecture.png|alt=architecture]]
#### AppModule
The *AppModule* defines the basic routes for the application and provides the *FileSharingService*. It also declares the 404NotFound component than can be found under *misc/not-found* By default the app routes to the *Landing Module*.
#### LandingModule
The *LandingModule* allows the user to upload the files to be visualised.It is also provides static links to our GitHub repo, Scylla, the Getting Started Guide and the KPI Definitions. It declares the *FileSelection* and *FileReader* components.
##### FileSelectionComponent
The *FileSelectionComponent* takes care of the styling of the file selection card and redirects to the *StatisticsModule* after uploading both files. This is ensured by the *FileSelectedGuard* than can be found in the *guards* folder.
##### FileReaderComponent
The *FileReaderComponent* allows for files to be uploaded. It stores the uploaded files in the *FileSharingService* and displays the selected file names.
#### MenuModule
This module declares the header and the footer that are used in the *LandingComponent*. They are in a separate module to give a layer of abstraction and make them easily reusable in other modules if desired.
#### StatisticsModule
The *StatisticsModule* is the heart of the application. It declares the *StatisticsComponent* as well as components for the visualisation of resources, activities and the overall simulation scenario. Those components are visualised with the help of the components in the diagram folder.
The statistics component is the entrypoint for this module. It contains a sidebar for navigating between different statistics about the whole process, it's instances, activites, it's instances and resources, and it's instances. 
##### DashboardComponent
First component to be displayed when evaluating statistics of a process. At the top, it's plotting diagrams of the whole process KPIs like cost and time. At the bottom, there is the process model visualized.
###### BPMNViewerComponent
Displays BPMN models using the bpmnjs project. 
###### MultiInstanceSummaryComponent
tba 
### DevOps
We are using Travis CI for Continious Integration and Codeclimate for static code analysis and test coverage.
#### Systems Heath
Values provided by tools mentioned above. All values refer to our master branch.<br>
[![Build Status](https://travis-ci.org/bptlab/scylla-ui.svg?branch=master)](https://travis-ci.org/bptlab/scylla-ui)[![Maintainability](https://api.codeclimate.com/v1/badges/0ae17f1eb85a228f53dd/maintainability)](https://codeclimate.com/github/bptlab/scylla-ui/maintainability)[![Test Coverage](https://api.codeclimate.com/v1/badges/0ae17f1eb85a228f53dd/test_coverage)](https://codeclimate.com/github/bptlab/scylla-ui/test_coverage)
## Improvements
Scylla uses the *processScopeNodeId* as a unique ID for nodes in the whole process. This ID is newly generated in the *SimulationUtils* and used throughout scylla.
However, the input .bpmn file already gives us an ID for each node. This ID is not used in scylla. We found that it might be a better choice to use this already existing ID instead of the manually generated one for the *processScopeNodeId*, because this would allow us to map the bpmn-model with out statistics and lets us create a *"heat-map"* for the UI.