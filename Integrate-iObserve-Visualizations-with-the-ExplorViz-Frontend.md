# Preliminary
At the moment, we use many different visualization services to display models for different use cases, e.g, deployment or user behavior.
In the future, we plan to add many more visualizations and editors to our system.
Since starting one ofter one and switching between them is a tedious task, this task is to develop a configurable, modular shell / frontend that allows the user to en and disable certain views and editors and to change their configuration at runtime. 
Since one of our long term goals is to integrate iObserve and ExplorViz, we want to use the Frontend provided by [ExplorViz](https://github.com/ExplorViz/explorviz-ui-frontend) for this task.
At the end, a (configurable) starting process, service discovery and circuit breakers should also possible.

Two major scenarios are interesting for this task:
* Embedding iObserve (-Visualization) in the ExplorViz-Frontend with minimal intrusion
* Employing ExplorViz Visualization with iObserve-Data, e.g. monitoring data  

## Related Repositories 
https://github.com/ExplorViz/explorviz-ui-frontend <br>
https://github.com/ExplorViz/explorviz-backend <br>
https://github.com/research-iobserve/iobserve-analysis <br>
https://github.com/research-iobserve/iobserve-ui-deployment <br>
https://github.com/research-iobserve/iobserve-ui-user-behavior <br>

## Contact persons
* Marc Adolf (mad@informatik.uni-kiel.de)
* Christian Zirkelbach (czi@informatik.uni-kiel.de)

# Documentation
Write me :)