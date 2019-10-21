[Home](https://github.com/yangshiquan/GLMP/wiki)

## 🥇ExperimentRecords

|ID|Date|Machine|ExperiementStrategy|Remarks|
|------|------|------|------|------|
|0|2019-10-19-07pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, add masked softmax attention + raw input_hidden for output transformed input_hidden for attention cal, change multiplicative attention to additive attention, reverse to the original version of GraphGRU to analysis deeply, maxdeps=3, remove edge-types, bi-directional dependency relations, 🍎🍎 ***remove memory architecture with knowledge graph architecture, nheads=1, remove non-linearity adjacent to I matrix.*** 🍎🍎|
|1|2019-10-19-07pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, add masked softmax attention + raw input_hidden for output transformed input_hidden for attention cal, change multiplicative attention to additive attention, reverse to the original version of GraphGRU to analysis deeply, maxdeps=3, remove edge-types, bi-directional dependency relations, 🍎🍎 ***remove memory architecture with knowledge graph architecture, comment knowledge graph architecture code, mimic baseline.*** 🍎🍎|
|2|2019-10-19-10pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, add masked softmax attention + raw input_hidden for output transformed input_hidden for attention cal, change multiplicative attention to additive attention, reverse to the original version of GraphGRU to analysis deeply, maxdeps=3, remove edge-types, bi-directional dependency relations, 🍎🍎 ***remove memory architecture with knowledge graph architecture, nheads=1, remove non-linearity adjacent to I matrix, abg=1*** 🍎🍎|
|3|2019-10-19-12pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, add masked softmax attention + raw input_hidden for output transformed input_hidden for attention cal, change multiplicative attention to additive attention, reverse to the original version of GraphGRU to analysis deeply, maxdeps=3, remove edge-types, bi-directional dependency relations, 🍎🍎 ***remove memory architecture with knowledge graph architecture, nheads=1, remove non-linearity adjacent to I matrix, abh=1*** 🍎🍎|
|4|2019-10-19-12pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, add masked softmax attention + raw input_hidden for output transformed input_hidden for attention cal, change multiplicative attention to additive attention, reverse to the original version of GraphGRU to analysis deeply, maxdeps=3, remove edge-types, bi-directional dependency relations, 🍎🍎 ***remove memory architecture with knowledge graph architecture, nheads=1.*** 🍎🍎|
|5|2019-10-19-12pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, add masked softmax attention + raw input_hidden for output transformed input_hidden for attention cal, change multiplicative attention to additive attention, reverse to the original version of GraphGRU to analysis deeply, maxdeps=3, remove edge-types, bi-directional dependency relations, 🍎🍎 ***remove memory architecture with knowledge graph architecture, nheads=1, drop_out=0.5.*** 🍎🍎|
|6|2019-10-20-12pm ~ ?|10.100.144.88|"GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}| 🍎 ***Rerun tensorflow baseline, replace KB triples with only the last entity in the triple, in order to see the impact of data to the performance.*** 🍎🍎|
|7|2019-10-21-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":4, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎🍎 ***knowledge graph architecture, nheads=4, attention_vector initialization method change from zeros to glorot_uniform.*** 🍎🍎|
|8|2019-10-21-08pm ~ ?|10.100.228.85|"GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}| 🍎 ***Rerun tensorflow baseline, replace KB triples with only the last entity in the triple, in order to see the impact of data to the performance.*** 🍎🍎|


## 👍ExperimentResults

|ID|DEV:ENT-F1|DEV:BLEU|TEST:ENT-F1|TEST:BLEU|Remarks|
|------|------|------|------|------|------|
|0|32.44(47.56/43.21/18.37)|5.91 |34.99(51.14/45.09/20.06) |7.45 ||
|1|39.43(52.29/51.83/25.58)|7.79 |39.51(54.88/48.89/25.43) |7.32 ||
|2|| | | ||
|3|| | | ||
|4|| | | ||
|5|| |32.14(51.79/41.21/15.75) |8.04 |OOM...|
|6|| | | ||
|7|| | | ||
|8|| | | ||

## 💯DataAnalysises&Conclusions
* Avg dependencies per node (arc_direction:HEAD->DEPENDENT):

|Dataset|# of dependencies per node|
|------|------|
|KVR-Train|0.88|
|KVR-Dev|0.88|
|KVR-Test|0.87|