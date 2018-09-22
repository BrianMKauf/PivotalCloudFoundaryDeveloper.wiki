## Traditional IT

### You Manage:
* Applications
* Data
* Runtime
* Middleware
* O/S
* Virtualization
* Servers
* Storage
* Networking

## IaaS (Infrastructure as a Service)

### You Manage:
* Applications
* Data
* Runtime
* Middleware
* O/S

### Iaas Manages:
* Virtualization
* Servers
* Storage
* Networking

## Cloud Native Platform

### You Manage:
* Applications
* Data

### Iaas/PCF Manages:
* Runtime
* Middleware
* O/S
* Virtualization
* Servers
* Storage
* Networking

## Deploying an Application

### IaaS:

* Configure Firewall
* Configure Service Connectivity
* Configure SSL Termination
* Configure Load Balancer
* Deploy Application
* Install Application Runtime
* Provision a VM

### Pivotal Cloud Foundry:

* cf push (command that is available in the cf CLI, it is responsible for pushing your app to the cloud)

Common application needs are handled by the platform, so you can focus on business value.

## Scaling an Application

### IaaS
* Configure Firewall
* Configure Service Connectivity
* Configure SSL Termination
* Configure Load Balancer
* Deploy Application
* Install Application Runtime
* Provision a VM

### Pivotal Cloud Foundry
* cf scale (scale application on your behalf)

