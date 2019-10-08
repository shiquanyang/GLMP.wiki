[Home](https://github.com/yangshiquan/GLMP/wiki)

## 🥇ExperimentRecords

|ID|Date|Machine|ExperiementStrategy|Remarks|
|------|------|------|------|------|
|0|2019-09-19-06pm ~ 2019-09-21-01pm|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, "recurrent_size":4, "MAX_DEPENDENCIES_PER_NODE":3, "dep_direction":"head->dependent"}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, "batch_size":64, "early_stop":"ENTF1"}|🍎Virgin Run of GraphGRU.🍎 All the same with the baseline GLMP except the GRU in the Encoder, the two core differences lies in: 1.additional input informations(deps, deps_type, cell_mask), 2.core computation logic in GRU cell. Note that, recurrent_size include "PRE and NEXT".|
|1|2019-09-21-01pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, "recurrent_size":4, "MAX_DEPENDENCIES_PER_NODE":3, "dep_direction":"head->dependent"}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, "batch_size":64, "early_stop":"ENTF1"}| 🍎Second run of GraphGRU, settings are the same with ID-0🍎|
|2|2019-09-21-02:30pm ~ 2019-09-22-08pm|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, "recurrent_size":4, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, "batch_size":64, "early_stop":"ENTF1"}| 🍎Change dependency direction from dependent to head🍎|
|3|2019-09-22-04:30pm ~ 2019-09-23-11:00am|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, "recurrent_size":4, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, "batch_size":64, "early_stop":"ENTF1"}| 🍎dependent to head second run🍎|
|4|2019-09-23-04pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":6🍎, "MAX_DEPENDENCIES_PER_NODE":5, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, "batch_size":64, "early_stop":"ENTF1"}| 🍎recurrent_size change from 4 to 6🍎|
|5|2019-09-23-04pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, "batch_size":64, "early_stop":"ENTF1"}| 🍎recurrent_size change from 4 to 8🍎|
|6|2019-09-23-07pm ~ ?|10.100.228.170|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎Adjust core computation logic: from sharing kernels to edge-type kernles🍎|
|7|2019-09-23-07pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎Adjust core computation logic: from sharing kernels to edge-type kernles🍎|
|8|2019-09-23-07pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎Adjust core computation logic: from sharing kernels to edge-type kernles🍎|
|9|2019-09-23-07pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎Adjust core computation logic: from sharing kernels to edge-type kernles, dependent->head🍎|
|10|2019-09-23-07pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎Adjust core computation logic: from sharing kernels to edge-type kernles, dependent->head🍎|
|11|2019-09-25-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"ablationD":1🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎fix bi-directional bug, rerun the original version experiment, shared kernel, sum_before, ablationD=1🍎|
|12|2019-09-25-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"ablationD":0🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎fix bi-directional bug, rerun the original version experiment, shared kernel, sum_before, ablationD=0🍎|
|13|2019-09-25-09pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎fix bi-directional bug, rerun experiment: adjust core computation logic: from sharing kernels to edge-type kernles🍎|
|14|2019-09-25-09pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎The same with ID-13🍎|
|15|2019-09-25-09pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse arc🍎|
|16|2019-09-25-09pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎The same with ID-15🍎|
|17|2019-09-25-09pm ~ ?|10.100.228.170|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":6🍎, "MAX_DEPENDENCIES_PER_NODE":5, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse_graph, maxdeps=5, batch_size=32, edge-wise kernel, fix bug🍎|
|18|2019-09-26-02pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":6🍎, "MAX_DEPENDENCIES_PER_NODE":5, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎fix bi-directional bug, rerun experiment: shared kernel, reverse graph, maxdeps=5🍎|
|19|2019-09-26-02pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎fix bi-directional bug, rerun experiment: shared kernel, reverse graph, maxdeps=7🍎|
|20|2019-09-26-02pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎fix bi-directional bug, rerun experiment: shared kernel, maxdeps=3🍎|
|21|2019-09-26-09pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎state[k]*edge_embedding--->state[k], /self.recurrent_size--->/loop🍎|
|22|2019-09-27-10pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":1🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add recurrent attention component, maxhops=1, state[k]--->state[k]+edge_embedding🍎|
|23|2019-09-27-10pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":3🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add recurrent attention component, maxhops=3, state[k]--->state[k]+edge_embedding🍎|
|24|2019-09-27-10pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":6🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add recurrent attention component, maxhops=6, state[k]--->state[k]+edge_embedding🍎|
|25|2019-09-27-10pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":6🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add recurrent attention component, maxhops=6, state[k]--->state[k]+edge_embedding🍎|
|26|2019-09-27-10pm ~ ?|0.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":6🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add recurrent attention component, maxhops=3, state[k]--->state[k]+edge_embedding🍎|
|27|2019-09-29-12pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎shared kernel, reverse graph, maxdeps=7, maxhops=6, masked recurrent attention, multiplive edge-embedding🍎|
|28|2019-09-29-12pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎shared kernel, reverse graph, maxdeps=7, maxhops=6, masked recurrent attention, multiplive edge-embedding🍎|
|29|2019-09-29-12pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":10🍎, "MAX_DEPENDENCIES_PER_NODE":9, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎shared kernel, reverse graph, maxdeps=9, maxhops=6, masked recurrent attention, multiplive edge-embedding🍎|
|30|2019-09-29-12pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":10🍎, "MAX_DEPENDENCIES_PER_NODE":9, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎shared kernel, reverse graph, maxdeps=9, maxhops=6, masked recurrent attention, multiplive edge-embedding🍎|
|31|2019-09-29-12pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎shared kernel, reverse graph, maxdeps=7, maxhops=6, masked recurrent attention, multiplive edge-embedding, initial_query_vecetor=zeros🍎|
|32|2019-09-30-01am ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎shared kernel, maxdeps=3, maxhops=1, masked recurrent attention, multiplive edge-embedding, initial_query_vecetor=ones, add non-linearity in encoder.🍎|
|33|2019-09-30-08pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":6🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add concanate, maxhops=6🍎|
|34|2019-09-30-08pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":1🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add concanate, maxhops=1🍎|
|35|2019-09-30-08pm ~ ?|10.100.228.170|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":4🍎, "MAX_DEPENDENCIES_PER_NODE":3, 🍎"dep_direction":"head->dependent"🍎, 🍎"maxhops":3🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎adjust encoder, add concanate, maxhops=3🍎|
|36|2019-10-03-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":6🍎, "MAX_DEPENDENCIES_PER_NODE":5, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=5🍎|
|37|2019-10-03-08pm ~ ?|10.100.144.71|"GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎TF_baseline, for comparison with GraphGRU.🍎|
|38|2019-10-03-08pm ~ ?|10.100.228.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":6🍎, "MAX_DEPENDENCIES_PER_NODE":5, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=5🍎|
|39|2019-10-04-07pm ~ ?|10.100.144.71|"GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"ENTF1"}| 🍎BERT-ENCODER, pytorch version implementation, in order to validate BERT performance.🍎|
|40|2019-10-04-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=7🍎|
|41|2019-10-05-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"dependent->head"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=7, replace encoder output last hidden with all hidden states average🍎|
|42|2019-10-06-08pm ~ ?|10.100.228.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-directional"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}| 🍎add bi-directional dependency relations, maxdeps=7🍎|
|43|2019-10-07-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-directional"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=7, remove edge-types🍎|
|44|2019-10-07-08pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-directional"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=7, remove edge-types🍎|
|45|2019-10-08-07pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-directional"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":64🍎, "early_stop":"ENTF1"}| 🍎adjust GraphGRUCell Architecture: from update gate to softmax attention, reverse to the original version of GraphGRU to analysis deeply, revgraph=1, maxdeps=7, remove edge-types🍎|


## 👍ExperimentResults

|ID|DEV:ENT-F1|DEV:BLEU|TEST:ENT-F1|TEST:BLEU|Remarks|
|------|------|------|------|------|------|
|0|50.02(64.86/48.30/43.30)|10.89|52.45(69.25/52.13/43.05) |9.84 | |
|1|50.34(68.11/50.17/41.27)|10.73 |54.21(72.43/55.15/43.16)|11.27 | |
|2|48.72(64.50/47.82/41.04)|10.43 |53.94(69.79/55.14/44.11) |12.37 | |
|3|| | | |OSError: [Errno 12] Cannot allocate memory, Epoch 7|
|4|47.10(59.50/47.86/40.23)|12.28 |53.08(64.60/57.54/43.96) |13.3 |Network broken, Epoch27 |
|5|51.45(67.53/47.94/45.13)|11.54 |55.81(72.44/56.50/45.82) |13.62 |Network broken, Epoch 22 |
|6|43.45(60.16/42.88/35.11)|9.23 |51.81(67.81/55.08/40.76) |9.88 | |
|7|32.90(41.75/40.73/23.78)|7.28 |41.45(52.24/56.82/26.70) |8.86 |Network broken, Epoch 3 |
|8|31.19(35.61/35.63/26.32)|7.27 |38.21(41.77/48.69/30.34) |7.57 |Network broken, Epoch 3 |
|9|32.75(44.44/35.21/25.26)|7.14 |36.62(39.50/46.50/29.48) |7.84 |Network broken, Epoch 3 |
|10|31.81(41.24/38.91/22.82)|7.58 |37.14(42.39/51.52/26.14) |7.99 |Network broken, Epoch 3 |
|11|51.63(65.97/47.82/46.39)|10.96 |56.14(68.55/54.47/49.90) |11.4 |SuboptimalModel, OptimalModel:Dev-ENTF1:52.06(65.77/50.50/45.84),DEV-BLEU:11.27,Test-ENTF1:54.89(74.20/50.63/46.10),Test-BLEU:7.94 |
|11(2)|50.67(66.90/48.10/43.74)|11.31 |55.48(70.66/55.35/46.78) |11.52 |Second run of baseline, conclusion is that my implementation has no bugs because it met with the original baseline performance. |
|12|49.73(65.48/48.69/42.16)|11.98 |54.17(68.32/54.46/45.83) |12.55 |SuboptimalModel, OptimalModel:Dev-ENTF1:52.06(65.77/50.50/45.84),DEV-BLEU:11.27,Test-ENTF1:53.71(68.18/54.95/44.66), Test-BLEU:12.74 |
|13|| | | |Cannot allocate memory, Epoch 1 |
|14|| | | |Cannot allocate memory, Epoch 1 |
|15|| | | |Cannot allocate memory, Epoch 1 |
|16|| | | |Cannot allocate memory, Epoch 1 |
|17|47.91(59.84/45.73/42.98)|11.24 |52.55(67.05/54.75/42.95) |11.7 |Run alomost a whole week!!! |
|18|38.48(51.79/51.35/24.13)|6.71 |40.94(55.57/50.93/26.96) |7.25 | |
|19|50.42(66.26/47.20/44.06)|11.92 |55.32(73.68/53.53/45.70) |12.96 | |
|20|48.92(62.56/49.82/41.30)|11.62 |51.54(63.05/55.52/42.70) |11.96 | |
|21|| | | |Missing |
|22|36.51(47.41/51.61/22.11)|5.15 |37.36(52.56/50.16/21.49) |4.9 | |
|23|0.0(0.0/0.0/0.0)|3.81 |0.0(0.0/0.0/0.0) |3.74 |encoder recurrent attention softmax no mask |
|24|| | | |encoder recurrent attention softmax no mask  |
|25|43.14(62.91/56.76/25.00)|2.02 |49.55(64.13/64.05/33.10) |2.58 |encoder recurrent attention softmax no mask  |
|26|40.78(51.95/35.06/38.27)|7.33 |41.56(55.57/35.70/36.72) |7.17 |encoder recurrent attention softmax no mask  |
|27|| | | |Missing |
|28|44.82(61.10/48.63/34.16)|9.95 |48.35(63.68/50.29/38.42) |9.03 |OSError: [Errno 12] Cannot allocate memory, Epoch 28 |
|29|39.81(55.51/38.54/32.39)|3.92 |37.90(59.50/24.81/32.67) |4.19 | |
|30|38.20(47.96/44.86/29.29)|7.86 |37.92(46.62/41.30/31.03) |7.78 |OSError: [Errno 12] Cannot allocate memory, Epoch 23 |
|31|44.57(56.45/45.77/37.71) |5.83 |3.79(0.00/2.42/6.73) |0.0 | |
|32|43.43(56.39/54.64/30.23)|9.13 |42.30(59.32/50.52/27.92) |10.13 |add non-linearity |
|33|| | | |OSError: [Errno 12] Cannot allocate memory |
|34|| | | |OSError: [Errno 12] Cannot allocate memory |
|35|41.05(50.37/48.74/31.76)|10.28 |43.69(55.53/54.66/30.78) |9.73 | |
|36|50.72(68.39/50.87/41.45)|11.15 |55.59(71.63/57.16/45.46) |12.15 ||
|37|49.62(57.43/47.48/46.80)|12.63 |55.90(71.84/54.36/47.55) |12.59 |Baseline|
|38|| | | |OSError: [Errno 12] Cannot allocate memory. Killed.|
|39|50.80(69.99/46.63/43.23)|10.33 |53.10(68.98/53.39/43.78) |11.88 |BERT Encoder|
|40|50.57(63.96/48.62/44/75)|9.58 |53.31(62.90/57.02/45.72) |8.23 ||
|41|49.30|10.62 |51.22(68.07/51.09/41.56) |9.75 ||
|42|40.11(54.35/49.73/27.16)|6.2 |38.38(52.74/41.24/28.50) |5.59 |Add Reverse Dependency Relations(Head->Dependent&Dependent->Head)|
|43|| | | ||
|44|| | | ||
|45|| | | ||

## 💯DataAnalysises&Conclusions
* Avg dependencies per node (arc_direction:HEAD->DEPENDENT):

|Dataset|# of dependencies per node|
|------|------|
|KVR-Train|0.88|
|KVR-Dev|0.88|
|KVR-Test|0.87|