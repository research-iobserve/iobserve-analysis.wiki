# Tasks overview and first ideas
## 1. Integration of the Deployment Visualization and Analysis
- A stage has to be created that pushes/saves the latest model from the knowledge repository to the database of the deployment visualization. The VisualizationUpdateStage (in analysis.service) is taken as a starting point and is developed further. In a first step VisualizationUpdateStage is split into two stages


## 2. Extension of the Deployment Visualization 
- The communication lines have to be normalized, such that different workloads can be distinguished easier.

## 3. Integration of Deployment Visualization and User-Behavior Visualization



# Timetable
### 6.7.
- send an example query to iobserve-ui-deployment
- implement VisualizationUpdateStage for TDeployment
- implement VisualizationUpdateStage for TUnDeployment
- initialize visualization, send whole model to iobserve-ui-deployment
- test and document (javadoc, how to use)

### 3.8.
- extend deployment visualization: visualize usergroups and performance, too
- test and document (iobserve-ui API docs)


### 7.9.
- connect deployment-visualization with user-behavior visualization
- test and document (iobserve-ui API docs)

 
