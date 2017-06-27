# Tasks overview and first ideas
## 1. Integration of the Deployment Visualization and Analysis
- A stage has to be created that pushes/saves the latest model from the knowledge repository to the database of the deployment visualization. The `VisualizationUpdateStage` (in analysis.service) is taken as a starting point and is developed further. In a first step `VisualizationUpdateStage` is split into two stages.
- Further the actual stages that handle deployments `TDeployment`, undeployments `TUndeployment` and allocations `TAllocation` should be modified and rearranged, such that the control flow is more obvious. 


## 2. Extension of the Deployment Visualization 
- The communication lines have to be normalized, such that different workloads can be distinguished easier.

## 3. Integration of Deployment Visualization and User-Behavior Visualization



# Timetable
### 6.7.
- send an example query to iobserve-ui-deployment 
- rearrange and modify TDeployment, TUndeployment and TAllocation
- implement VisualizationUpdateStage for TAllocation
- implement VisualizationUpdateStage for TDeployment
- implement VisualizationUpdateStage for TUnDeployment
- initialize visualization, send whole model to iobserve-ui-deployment
- test and document (javadoc, how to use), [more information about testing stages in TeeTime](https://build.se.informatik.uni-kiel.de/teetime/teetime/wikis/Writing-a-Unit-Test-for-a-Stage)

### 3.8.
- extend deployment visualization: visualize usergroups and performance, too
- test and document (iobserve-ui API docs)


### 7.9.
- connect deployment-visualization with user-behavior visualization
- test and document (iobserve-ui API docs)

 
