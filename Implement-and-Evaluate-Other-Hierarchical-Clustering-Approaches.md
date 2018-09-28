# Preliminary
In the current behavior analysis different clustering approaches were implemented and tested.
Currently, BIRCH is the only used hierarchical clustering approach.
In this project, we want to implement other hierarchical clustering algorithms and different cluster selection approaches.
Thereby, other clustering and evaluation metrics may be tested.
All implemented features will be evaluated and compared to the existing ones.

## Related Repositories 
https://github.com/research-iobserve/iobserve-analysis <br>

# Documentation

## How to use
In order to use the here implemented Hierarchical Clustering approaches, you need [iobserve-repository](https://github.com/research-iobserve/iobserve-repositoryanalysis) as well as [iobserve-analysis](https://github.com/research-iobserve/iobserve-analysis) and your input data for the experiment. First, follow the instructions of `iobserve-analysis` to set it up.

Next, you need to set up your experiment. For that, an analysis.config file is needed which you can find in `iobserve-analysis/analysis`. This config file sets all necessary parameters for your clustering experiment. There, you want to set `sourceDirectory, pcm.directory.db, pcm.directory.init, baseURL and outputURL` accordingly.
For the Hierarchical Clustering, you can choose from different distance metrics for your experiment:
* `euclidean`: Use the Euclidean distance metric.
* `manhatten`: Use the Manhatten distance metric.

Additionally, you can choose from different cluster selection methods for your experiment in order to select the appropriate amount of clusters:
* `elbow`: Use the Elbow Method.
* `avgsil`: Use the Average Silhouette Method.
* `gap`: Use the Gap Statistic Method.

After you are done configurating the analysis.config, you can execute the Hierarchical Clustering using Eclipse. Make sure to set the Program arguments of your Run Configuration to <br/> `-c analysis.config` and your VM arguments to `-Dlog4j.configuration=file:/iobserve-analysis/log4j.cfg`.

You can also use the shell script `execute-analysis.sh` in order to generate an analysis.config file for you. This script can be also found in the directory `iobserve-analysis/analysis`.
