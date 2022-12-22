# Interaction between the subsystem
  ---------------------------------                          

|SLNO|Subsystems of Machine|
|----|---------------------|
|1|Indicator|
|2|Counter|
|3|Sorter|
|4|Collector|

|Indicator|Counting|Sorter|Collector|
|---------|-------|------|---------|
|Material Interaction|-|✔|-|
|Data Interaction|✔|-|-|
|Spatial Interaction|-||✔|

|Counting|Indicator|Sorter|Collector|
|-------|---------|------|---------|
|Material Interaction|||✔|
|Data Interaction|✔|||
|Spatial Interaction|||✔|



|Sorter|Collector|Counting|Indicator|
|------|---------|--------|---------|
|Material Interaction||✔||
|Data Interaction|||✔|
|Spatial Interaction|✔||


|Collector|Indicator|Counting|Sorter|
|---------|---------|--------|------|
|Material Interaction||✔||
|Data Interaction|✔|||
|Spatial Interaction|||✔|


