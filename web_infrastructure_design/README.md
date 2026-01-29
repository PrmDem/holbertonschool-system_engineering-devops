# Web infrastructure design
In order to produce reliable, scalable web applications, we need to understand how the web itself works.<br/>The tasks in this project will help us do exactly that as we build theoretical knowledge and reframe it through diagrams.<br/>Each task comes with questions to ensure we understand what we have learned and are able to explain concepts both succintly and clearly.

## General information
__Number of tasks:__ 4<br/>
__Completed:__ 3<br/>
__Passed:__ TBA<br/>

## Tasks overview
#### 0. Simple web stack
Design a one server web infrastructure that hosts a website reachable via `www.foobar.com`. The design starts with a user wanting to access the website.<br/>
See file [0-simple_web_stack](./0-simple_web_stack) and its [accompanying diagram](./simple_stack.jpeg).

#### 1. Distributed web infrastructure
Design a three server web infrastructure that hosts the website `www.foobar.com`. This time, there will be two servers and a load balancer.<br/>
See file [1-distributed_web_infrastructure](./1-distributed_web_infrastructure) and its [accompanying diagram](./distributed.jpeg).

#### 2. Secured and monitored web infrastructure
Design a three server web infrastructure that is secure, monitored, and serves encrypted traffic.<br/>
See file [2-secured_and_monitored_web_infrastructure](./2-secured_and_monitored_web_infrastructure) and its [accompanying diagram](./secure_monitored.jpeg).

#### 3. Scale up
Improve the infrastructure by adding a server, a second load balancer, and by splitting components.<br/>
See file [3-scale_up](./3-scale_up) and its [accompanying diagram]().