# Product Architecture
>>
## Subsystem List
|Sl.no|    Subsystem     |
|-----|------------------|
|1|Movement on rope|
|2| Notifications |
|3| Payload |
|4| Controls |

## Interaction Details
|Subsystem 1|Subsystem 2|Subsystem 3| Subsystem 4|
|-----------|-----------|-----------|------------|
|Energy|-|-|:heavy_check_mark:|
|Data|:heavy_check_mark:|-|:heavy_check_mark:|
|Material|-|:heavy_check_mark:|-|

|Subsystem 2|Subsystem 1|Subsystem 3| Subsystem 4|
|-----------|-----------|-----------|------------|
|Energy|-|-|:heavy_check_mark:|
|Data|:heavy_check_mark:|-|:heavy_check_mark:|
|Material|-|-|-|


|Subsystem 3|Subsystem 1|Subsystem 2| Subsystem 4|
|-----------|-----------|-----------|------------|
|Energy|-|-|-|
|Data|-|-|-|
|Material|:heavy_check_mark:|-|-|

|Subsystem 4|Subsystem 1|Subsystem 2| Subsystem 3|
|-----------|-----------|-----------|------------|
|Energy|:heavy_check_mark:|:heavy_check_mark:|-|
|Data|:heavy_check_mark:|:heavy_check_mark:|-|
|Material|-|-|-|
