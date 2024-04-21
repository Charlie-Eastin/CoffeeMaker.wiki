## Introduction

The main goals of the upcoming iterations are to enable the CoffeeMaker system to support customer and staff roles, customer orders, and the ability for a customer to see when an order is done and pickup their order. This will allow the CoffeeMaker system to be used in a tangible way where there is a transaction between a customer and staff.

We also aim to complete a guide for developers to help with adding future functionality, and a guide for users to help them use the system. 

## Feature Based Roles

|Feature |Iteration #| Subteam 1 | Subteam 2 | 
|--------|-----------|-----------|-----------|
|User Roles | Iteration 1 | Static design: caeastin <br> Sequence design: jdknizle <br> Endpoints: Team <br> Backend: Charlie, Jeremiah | Wireframes/navmap: jejacks8 <br> Task flows: Spencer <br> Frontend: Spencer, Grant, Joseph |
|View and Fulfil Beverage Orders| Iteration 2 |Static design: Grant, Joseph <br> Sequence design: Grant, Joseph <br> Endpoints: Team <br> Backend: Grant <br> Wireframes/navmap: Joseph <br> Task flows: Joseph <br> Frontend: Joseph, Grant|
|Customer Order Pickup| Iteration 2 | | Static design: Charlie<br> Sequence design: <br> Endpoints: Charlie<br> Backend: Charlie, Jeremiah <br> Wireframes/navmap: Spencer <br> Task flows: Spencer <br> Frontend: Spencer| |
|Developer's Guide | Iteration 1| Grant ||
|User's Guide (+ finishing Developer's Guide) | Iteration 2 | Jeremiah | |

## Process Plan
We will follow our assigned tasks and ask on discord if we need help on a task or if we will not complete it on time. We will aim to split the work evenly and to play to each other's strengths. We will make issues for our tasks so that it'll be easy to monitor the progress of a certain task.


# Development Plan 



## Iteration 0 Tasks


None = Loaded into iteration, but not worked on yet. <br>
In Progress = Actively coding. <br>
Acceptance = Unit tests and system tests associated with story pass. <br>
Delivered = In Main Branch after acceptance testing. <br>
| Task                                               | Issue # | Owner | Status     | Estimated Person Hours | Actual Person Hours | Comments |
|-----------------------------------------------------|--------:|-------|------------|----------------------: |------------------: |--------- |
| Add CoffeeMaker and set up Github          | #1     | caeastin| Delivered | 1                      |   2-3               | Issues with getting the CoffeeMaker running, ended up having to restart uploading the repo and fixing the POM file  |
| Requirements    | #2      | gjbenson   | Delivered  | 3                      |          1-2         |  |
| System Test Plan          | #3      | jkn and jej  | Delivered | 3                      |        1 + 1          | Most system tests failed due to features being unimplemented so far. |
| CoffeeMaker investigation | #4 | dsgratta | Delivered | 3 |   |  |
| Team Forming- Ground rules | #4 | team | Delivered | 2 | <1 |
| Team Forming- Team Goals | #5 | team | Delivered | <1 | <1|


## Iteration 1 Tasks:

| Task                                               | Issue # | Owner | Status     | Estimated Person Hours | Actual Person Hours | Comments |
|-----------------------------------------------------|--------:|-------|------------|----------------------: |------------------: |--------- |
| Complete Use Cases for user roles| [#7](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/7) | Team |Delivered| 1 | | |
| Complete static design for user roles| [#2](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/2) | Charlie| Delivered | 3 | 3 | |
| Complete sequence design for user roles| [#3](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/3) | Jeremiah |Delivered| 2 | | |
| Complete endpoint design for user roles| [#4](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/4) | Jeremiah, Charlie |Delivered| 1 | 1 | |
| Complete wireframe design for user roles| [#5](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/5) | Joseph| Delivered| 3 | 2|Completed wireframes for user login page, including home pages for customer and staff and their flows to existing functionality. |
| Complete task flows  for user roles| [#6](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/6) | Spencer| Delivered| 1 | 0.5 | |
| Complete backend implementation  for user roles| [#25](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/25) | Charlie, Jeremiah| Delivered| 5 | 7 | |
| Complete frontend implementation  for user roles| [#26](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/26) | Grant, Joseph, Spencer| Delivered | 5 | 6 | |
| Complete Developer's guide| [#15](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/15) | Grant| Delivered| 3 | 4.5 | Might need to update once more information about user data is available/decided |
|Complete Unit Tests for user roles |[#27](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/27) |Charlie, Jeremiah |Delivered |2 |4 | Will need to update as more functionality it included/used in practice. |

## Iteration 2 Tasks:

| Task                                               | Issue # | Owner | Status     | Estimated Person Hours | Actual Person Hours | Comments |
|-----------------------------------------------------|--------:|-------|------------|----------------------: |------------------: |--------- |
| Complete Use Cases for make/fulfill orders| [#37](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/37) | Spencer |Delivered| 1 | | |
| Complete Use Cases for customer pickup| [#38](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/38) | Spencer |Delivered| 1 | | |
| Complete backend static design make/fulfill orders|[#39](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/39) | Grant/Joseph | Delivered| 1.5 | 1.5 |
| Complete backend static design customer pickup|[#40](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/40) | Charlie | Delivered | 2| 2|
| Complete sequence design for make/fulfill orders|[#41](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/41) | Grant | Delivered| 2 | 3 | |
| Complete sequence design for customer pickup|[#42](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/42) | Charlie |Delivered| 2 | |2 |
| Complete endpoint design for make/fulfill orders|[#43](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/43) | Grant | In Progress | 1 | | |
| Complete endpoint design for customer pickup|[#44](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/44) | Charlie |Delivered| 2 | |2 |
| Complete wireframe design for make/fulfill orders|[#45](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/45) | Joseph| Delivered| 2 | 1.5| |
| Complete wireframe design for customer pickup|[#46](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/46) |Spencer |Delivered | 3 | 2| |
| Complete task flows  for make/fulfill orders|[#47](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/47)  | Joseph | Delivered | 1 | 0.5 | |
| Complete task flows  for customer pickup|[#48](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/48)  | Spencer| Delivered| 1 | 0.5 | |
|2B|
| Complete Developer's guide| [#33](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/33) | Grant | Delivered| 3 | 4.5 | might need to update once more information about user data is available/decided |
| Complete User's guide| [#34](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/34) | Jeremiah |In-Progress | 4.5 | |  |
|Backend Models |[#52](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/52) | Charlie & Grant | Delivered | 4| 4| |
|Backend API |[#53](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/53) | Charlie & Grant | Delivered |5 | 5|
|View & Fulfill Orders Frontend |[#54](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/54) | Joseph | Delivered | 3 | 3|
|Customer Order Pickup Frontend |[#55](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/55) | Spencer | Delivered | | | 
|System Test Updates |[#56](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/56) | Spencer | None | |
|Backend Unit Testing |[#57](https://github.ncsu.edu/engr-csc326-spring2024/csc326-TP-213-2/issues/57) | Charlie & Grant | Delivered| 4 | 4 |
| | | |

## Final Tasks

| Task                                               | Issue # | Owner | Status     | Estimated Person Hours | Actual Person Hours | Comments |
|-----------------------------------------------------|--------:|-------|------------|----------------------: |------------------: |--------- |
| Finish Users Guide | | | | | | |
| Finish Developers Guide | | | | | | |
| Final System Tests | | | | | | |
| Update any design documents with changes | Everyone | | | | | |
| Outstanding unit tests | | | | | | |