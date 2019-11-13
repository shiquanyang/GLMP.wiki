[Home](https://github.com/yangshiquan/GLMP/wiki)

## 🥇ExperimentRecords

|ID|Date|Machine|ExperiementStrategy|Remarks|
|------|------|------|------|------|
|0|2019-11-13-07pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, first run, milestone. 🍎🍎|
|1|2019-11-13-09pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, second run. 🍎🍎|
|2|2019-11-13-09pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, third run. 🍎🍎|
|3|2019-11-13-09pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, fourth run. 🍎🍎|


## 👍ExperimentResults

|ID|DEV:ENT-F1|DEV:BLEU|TEST:ENT-F1|TEST:BLEU|Remarks|
|------|------|------|------|------|------|
|0 | | | | | |
|1 | | | | | |
|2 | | | | | |
|3 | | | | | |

## 💯DataAnalysises&Conclusions
* Avg dependencies per node (arc_direction:HEAD->DEPENDENT):

|Dataset|# of dependencies per node|
|------|------|
|MULTIWOZ-Train|1.81|
|MULTIWOZ-Dev|1.81|
|MULTIWOZ-Test|1.82|