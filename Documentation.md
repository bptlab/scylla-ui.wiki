# Documentation
## User Documentation
To run the application locally clone or download the application. Navigate to the folder an run `ng serve`. Now open your browser on `localhost:4200`. To start interacting with the tool check out the [[getting started guide | Getting Started]].
## Technical Documentation
This documentation focuses on the needs of developers and contributors of this repository. It contains an introduction to this tool's architecture and how the components collaborate with each other.
### Architecture
[[https://github.com/bptlab/scylla-ui/blob/master/resources/images/wiki/scylla_ui-architecture.png|alt=architecture]]
#### AppModule
The *AppModule* defines the basic routes for the application and provides the *FileSharingService*. It also declares the 404NotFound component than can be found under *misc/not-found*. By default the app routes to the *Landing Module*.
#### LandingModule
The *LandingModule* allows the user to upload the files to be visualised. It also provides static links to our GitHub repo, Scylla, the Getting Started Guide and the KPI Definitions. It declares the *FileSelection* and *FileReader* components.
##### FileSelectionComponent
The *FileSelectionComponent* takes care of the styling of the file selection card and redirects to the *StatisticsModule* after uploading both files. This is ensured by the *FileSelectedGuard* than can be found in the *guards* folder.
##### FileReaderComponent
The *FileReaderComponent* allows for files to be uploaded. It stores the uploaded files in the *FileSharingService* and displays the selected file names.
#### MenuModule
This module declares the header and the footer that are used in the *LandingComponent*. They are in a separate module to give a layer of abstraction and make them easily reusable in other modules if desired.
#### StatisticsModule
The *StatisticsModule* is the heart of the application. It declares the *StatisticsComponent* as well as components for the visualisation of resources, activities and the overall simulation scenario. Those components are visualised with the help of the components in the diagram folder. The interaction of the components can be seen in the diagram above.
##### StatisticsComponent
The *StatisticsComponent* is the entrypoint for this module. It contains a sidebar for navigating between resources, activities and new files to upload.
##### Diagrams
The diagrams are drawn with the help of plotly.js and bpmn.js.
###### BoxPlotDiagram
The *BoxPlotDiagramComponent* uses plotlys boxplot implementation to draw a boxplot diagram from the given values. Because the plotly implementation calculates the boxplot values (median, q1, q3...) from the given data array, but we already get the precalculated values from Scylla, we have to consider the median twice in the data array to achieve the right result in the visualisation. The boxplot component does also show the average and total (added up) values of the required KPI.
###### PieChart
The *PieChartComponent* uses plotlys piechart implementation. It is used for displaying the workload of a resource in the overall simulation.
###### BPMNViewer
The *BPMNViewerComponent* uses bpmn.js to display a BPMN diagram from a defined .bpmn file. The viewer itself can retrieve that file from the *FileSharingService*. It is customised to redirect to the detailed overview of the clicked activity.
##### SimulationOverviewComponent
This is the first component to be displayed when evaluating a Scylla output. It shows the KPI's for the processes in the overall simulation, not considering instances, on top. On the bottom, the process model is visualised for reference.
##### SimulationKPIComponent
This component defines the KPI's for a process. It defines the diagrams that can be drawn to visualise important statistics of a project. It is a separate component to make it reusable once needed in other component, for example a detailed view of a process.
##### Resources and activities
The resources and activities components are designed the same way, so we'll just take a look at the overall structure.
###### KPI
The KPI components define the KPIs used for resources/activities. They describe which diagrams should be drawn and which values to be displayed. 
###### Overview
Displays an overview of the resources/activities in the simulation. The component does not consider instances and uses the predefined KPIs to allow an appropriate visualisation.
###### Detail
The detail components give more detailed information about the specific resource/activity. It still displays the overall performance in the whole scenario with the help of the KPI component but also takes into consideration the instances and displays their specific values for the defined KPIs.
#### Services
### FileSharingService
The *FileSharingService* makes sure that all components in the application can access the uploaded files. This service was introduced to reduce the amount of Input passings in the application. It is easily extendible when more files want to be uploaded (e.g. the XES log to also give detailed information about Gateways/Decisions). The FileSharingService also parses the files, to match the object structure defined in the *process.statistics.d.ts*. This structure matches Scylla's output file. You can read more about this format [here](https://github.com/bptlab/scylla/wiki/StatsLogger-Plug-In). Every component interacting with this service can easily access the data by creating their own instance of the service and reading the desired data using the object notation (e.g `this.service.resourceUtilization.configuration.time_unit`). 
### DevOps
We are using Travis CI for Continious Integration and Codeclimate for static code analysis and test coverage.
[Jenkins](https://bpt-lab.org/jenkins/job/ScyllaUIDocker/)
#### Systems Health
Values provided by tools mentioned above. All values refer to our master branch.<br>
[![Build Status](https://travis-ci.org/bptlab/scylla-ui.svg?branch=master)](https://travis-ci.org/bptlab/scylla-ui)[![Maintainability](https://api.codeclimate.com/v1/badges/0ae17f1eb85a228f53dd/maintainability)](https://codeclimate.com/github/bptlab/scylla-ui/maintainability)[![Test Coverage](https://api.codeclimate.com/v1/badges/0ae17f1eb85a228f53dd/test_coverage)](https://codeclimate.com/github/bptlab/scylla-ui/test_coverage)
## Improvements
It would be great to use the original IDs of the bpmn file for Scylla's output xml. Scylla uses the *processScopeNodeId* as a unique ID for nodes in its process. This ID is newly generated in the *SimulationUtils* and used throughout Scylla. For now the bpmn model is matched to the activities by their name. The solution with the name works for now, but causes problems when having activities with the same name or special characters. It would be a great improvement to use the original IDs instead of the *processScopeNodeId* because it would e.g. allow to create a heat map to show which activities cost much and filter the activities. 