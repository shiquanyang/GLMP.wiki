[Home](https://github.com/yangshiquan/GLMP/wiki)

## 🥇ExperimentRecords

|ID|Date|Machine|ExperiementStrategy|Remarks|
|------|------|------|------|------|
|0|2019-11-14-04pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, first run, full_features, milestone. 🍎🍎|
|1|2019-11-14-04pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GLMP tensorflow baseline, multiwoz2.1 dataset, full_features, first run. 🍎🍎|
|2|2019-11-14-04pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":16🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, full_features, second run, batch_size=16. 🍎🍎|
|3|2019-11-14-04pm ~ ?|10.100.144.60|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":16🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, full_features, second run, batch_size=16. 🍎🍎|
|4|2019-11-14-04pm ~ ?|10.100.144.88|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":16🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, full_features, second run, batch_size=16. 🍎🍎|
|5|2019-11-15-06pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GLMP tensorflow baseline, multiwoz2.1 dataset, non_full_features. 🍎🍎|
|6|2019-11-15-08pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":16🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, non_full_features, replace head pointer with global pointer, batch_size=16. 🍎🍎|
|7|2019-11-16-01pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GLMP tensorflow baseline, multiwoz2.1 dataset, non_full_features, batch_size=8, early_stop=BLEU, memory_token_size=6. 🍎🍎|
|8|2019-11-16-07pm ~ ?|10.100.228.85|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, non_full_features, memory_token_size=6. 🍎🍎|
|9|2019-11-18-08pm ~ ?|10.100.144.71|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":32🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GLMP tensorflow baseline, multiwoz2.1 dataset, full_features, batch_size=8, early_stop=BLEU, memory_token_size=6. 🍎🍎|
|10|2019-11-18-08pm ~ ?|10.100.144.30|"GraphGRU":{"input_dim":128, "hidden":128, "edge_types":50, 🍎"recurrent_size":8🍎, "MAX_DEPENDENCIES_PER_NODE":7, 🍎"dep_direction":"bi-direction"🍎}, "GLMP":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":16🍎, "early_stop":"ENTF1"}, "KnowledgeGraph":{"hidden":128, "n_heads":1, "alpha":0.2, "multi-head activiation":"leakyrelu", "output activiation":"elu", "layer":2, "dropout":0.2,}| 🍎GraphGRU+GraphMemory+HeadPointer, multiwoz2.1 dataset, non_full_features, batch_size=16, ablation study=GraphGRU. 🍎🍎|


## 👍ExperimentResults

|ID|DEV:ENT-F1|DEV:BLEU|TEST:ENT-F1|TEST:BLEU|Remarks|
|------|------|------|------|------|------|
|0 |10.01(14.98/9.73/10.12/1.00) |3.19 |11.63(14.28/11.60/15.63/4.23) |4.03 |模型路径：10.100.228.85:/home/yimeng/shiquan/GraphGRU_head_pointer_multiwoz/GLMP/save/GLMP-KVR/HDD128BSZ32DR0.2L3lr0.001ENTF1-0.1001 |
|1 |15.81 |Missing. |15.08(24.57/11.27/18.33) |4.06 | |
|2 | | | | |Lost. |
|3 |11.24(18.53/8.43/10.65/4.62) |4.22 |11.66(19.53/7.00/17.19/5.55) |4.16 |模型路径：10.100.144.60:/home/student.unimelb.edu.au/shiquan/GraphGRU_head_pointer_multiwoz/GLMP/save/GLMP-KVR/HDD128BSZ16DR0.2L3lr0.001ENTF1-0.1124/ckpt-4 |
|4 |11.49(15.19/10.36/6.02/9.92) |5.14 |11.94(13.86/9.73/16.89/11.64) |5.74 |模型路径：10.100.144.88:/home/student.unimelb.edu.au/shiquan/GraphGRU_head_pointer_multiwoz/GLMP/save/GLMP-KVR/HDD128BSZ16DR0.2L3lr0.001ENTF1-0.1149/ckpt-7 |
|5 |14.97(20.96/14.08/11.85/7.14) |3.46 |15.93(20.35/14.24/15.79/11.56) |3.84 | |
|6 |9.36(16.27/7.14/5.78/3.41) |3.98 |7.82(12.54/5.11/12.29/3.37) |4.64 | |
|7 |6.17(13.07/3.63/3.46/0.70) |3.43 |4.07(7.32/1.59/8.39/2.06) |3.04 |模型路径：10.100.144.71:/home/student.unimelb.edu.au/shiquan/GraphGRU_head_pointer_multiwoz/GLMP/save/GLMP-MULTIWOZ/HDD128BSZ8DR0.2L3lr0.001BLEU-3.43/ckpt-3 |
|8 |10.90(14.79/10.21/8.96/6.08)[11.61(18.72/9.36/15.36/1.75)] |6.96[5.72] |10.67(12.82/8.44/17.05/9.23)[11.72(19.48/8.65/20.00/0.0)] |7.05[6.07] |模型路径：10.100.228.85:/home/yimeng/shiquan/GraphGRU_head_pointer_multiwoz_non_full_features/GLMP/save/GLMP-MULTIWOZ/HDD128BSZ32DR0.2L3lr0.001ENTF1-0.1090/ckpt-9. [Suboptimal模型路径：10.100.228.85:/home/yimeng/shiquan/GraphGRU_head_pointer_multiwoz_non_full_features/GLMP/save/GLMP-MULTIWOZ/HDD128BSZ32DR0.2L3lr0.001ENTF1-0.1161/ckpt-4] |
|9 | | | | | |
|10 | | | | | |

## 💯DataAnalysises&Conclusions
* Avg dependencies per node (arc_direction:HEAD->DEPENDENT):

|Dataset|# of dependencies per node|
|------|------|
|MULTIWOZ-Train|1.81|
|MULTIWOZ-Dev|1.81|
|MULTIWOZ-Test|1.82|