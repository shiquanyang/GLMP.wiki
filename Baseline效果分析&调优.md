[Home](https://github.com/yangshiquan/GLMP/wiki)

## 🥇ExperimentRecords

|ID|Date|Machine|ExperiementStrategy|Remarks|
|------|------|------|------|------|
|0|2019-11-27-04pm ~ ?|10.100.228.170|"Mem2Seq":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"BLEU"}| 🍎Mem2Seq baseline (pytorch version), multiwoz2.1 dataset, first run, full_features, milestone. 🍎🍎|
|1|2019-11-27-04pm ~ ?|10.100.228.170|"Seq2Seq":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"BLEU"}| 🍎Seq2Seq baseline (pytorch version), kvr dataset, first run, full_features, milestone. 🍎🍎|
|2|2019-11-27-04pm ~ ?|10.100.228.170|"Seq2Seq (attention)":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"BLEU"}| 🍎Seq2Seq (attention) baseline (pytorch version), multiwoz2.1 dataset, first run, full_features, milestone. 🍎🍎|
|3|2019-11-27-04pm ~ ?|10.100.228.170|"Seq2Seq (Ptr-Ukw)":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"BLEU"}| 🍎Seq2Seq (Ptr-Ukw) baseline (pytorch version), multiwoz2.1 dataset, first run, full_features, milestone. 🍎🍎|
|4|2019-11-27-04pm ~ ?|10.100.228.170|"Seq2Seq":{"input_dim":128, "hidden":128, "lr":0.001, "layer":3, "dropout":0.2, 🍎"batch_size":8🍎, "early_stop":"BLEU"}| 🍎Seq2Seq baseline (pytorch version), multiwoz2.1 dataset, first run, full_features, milestone. 🍎🍎|

## 👍ExperimentResults

|ID|DEV:ENT-F1|DEV:BLEU|TEST:ENT-F1|TEST:BLEU|Remarks|
|------|------|------|------|------|------|
|0 |~3 |~4 |3.08(2.94/4.49/2.08/0.00) |4.99 | |
|1 | |7.85[Suboptimal:7.04][Suboptimal2:6.91][Suboptimal3:6.39][Suboptimal4:5.98][Suboptimal5:5.44][Suboptimal6:5.17]  | |6.11[Suboptimal:6.44][Suboptimal2:6.52][Suboptimal3:6.15][Suboptimal4:5.46][Suboptimal5:6.34][Suboptimal6:4.87] | |
|2 | | | | | |
|3 | | | | | |
|4 | | | | | |
