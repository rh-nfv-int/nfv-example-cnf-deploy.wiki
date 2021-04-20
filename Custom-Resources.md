This page describes the custom resources used in the example-cnf framework to deploy applications and run test with different options.

## CNF Application
#### Operator
|Name|Image|
|----|-----|
|`testpmd-operator`|`quay.io/rh-nfv-int/testpmd-operator:v0.2.3`|

#### Application 
|CR Name|Image|
|-------|-----|
|`TestPMD`|`registry.redhat.io/openshift4/dpdk-base-rhel8:v4.6` <br/>_NOTE_: Example CNF Red Hat certification is in progress, once completed, this image will be changed to the RH catalog example-cnf image|


## Load Balancer Application

#### Operator
|Name|Image|
|----|-----|
|`testpmd-lb-operator`|`quay.io/rh-nfv-int/testpmd-lb-operator:v0.2.3`|

#### Application 
|CR Name|Image|
|-------|-----|
|`LoadBalancer`|LB Server: `quay.io/rh-nfv-int/testpmd-container-app-testpmd:v0.2.1`<br/>LB Mac Listener: `quay.io/rh-nfv-int/testpmd-container-app-listener:v0.2.1`|


## TRex Application

#### Operator
|Name|Image|
|----|-----|
|`trex-operator`|`quay.io/rh-nfv-int/trex-operator:v0.2.3`|

#### Application
|CR Name|Image|
|-------|-----|
|`TRexConfig`|`quay.io/rh-nfv-int/trex-container-server:v0.2.1`|
|`TRexApp`|`quay.io/rh-nfv-int/trex-container-app:v0.2.1`|


## CNF MAC Address Fetch Application

#### Operator
|Name|Image|
|----|-----|
|`cnf-app-mac-operator`|`quay.io/rh-nfv-int/cnf-app-mac-operator:v0.2.3`|

#### Application
Created automatically by the `cnf-app-mac-operator` when a CNF application is created. This CR contains the MAC addresses of the VFs attached to the CNF application. LB or TRex (when LB is not used) will read and listen to this CR to alter/generate L2 packages based on this mac address.
|CR Name|Image|
|-------|-----|
|`CNFAppMac`|`quay.io/rh-nfv-int/cnf-app-mac-fetch:v0.2.0`|
