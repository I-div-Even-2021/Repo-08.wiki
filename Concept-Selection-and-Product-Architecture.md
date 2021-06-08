# Concept selection
## PUGH Chart
### Task 1: Assign weights to the objectives
|  Objective   | Weights |
|--------------|---------|
|Safety|8|
|Ease of Use|6|
|Portability|7|
|Use of standard parts|6|
|Cost|3|

### Task 2 : Write Pugh chart for the 4 alternative designs shown in figures
|   Design objectives   | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|-----------------------|---------|----------|----------|----------|----------|
|Safety|8|+|+|Datum|-|
|Ease of Use|6|++|-|Datum|-|
|Portability|7|0|0|Datum|0|
|Use of standard parts|6|+|+|Datum|-|
|Cost|3|-|-|Datum|++|
|Score(+)||26|14|0|6|
|Score(-)||3|9|0|20|
|Total||23|5|0|-14|

### Justification for score



# Product Architecture
>>

## Function clustering:
<img src="https://user-images.githubusercontent.com/83859431/121212827-536bec80-c89b-11eb-8afe-502d755d6b40.jpg">

## Subsystem List
|Sl.no|    Subsystem     |
|-----|------------------|
|1| Motion of Bot|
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
