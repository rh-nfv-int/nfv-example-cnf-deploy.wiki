This page describes the custom resources used in the example-cnf framework to deploy applications and run test with different options.

## CNF Application
#### Application 
|CR Name|Image|
|-------|-----|
|`TestPMD`|`registry.redhat.io/openshift4/dpdk-base-rhel8:v4.6` <br/>_NOTE_: Example CNF Red Hat certification is in progress, once completed, this image will be changed to the RH catalog example-cnf image|

#### Operator
|Name|Image|
|----|-----|
|`testpmd-operator`|`quay.io/rh-nfv-int/testpmd-operator:v0.2.3`|

#### Operator Bundle
`quay.io/rh-nfv-int/testpmd-operator-bundle:v0.2.3`

## Load Balancer Application

#### Application 
|CR Name|Image|
|-------|-----|
|`LoadBalancer`|LB Server: `quay.io/rh-nfv-int/testpmd-container-app-testpmd:v0.2.1`<br/>LB Mac Listener: `quay.io/rh-nfv-int/testpmd-container-app-listener:v0.2.1`|

#### Operator
|Name|Image|
|----|-----|
|`testpmd-lb-operator`|`quay.io/rh-nfv-int/testpmd-lb-operator:v0.2.3`|

#### Operator Bundle
`quay.io/rh-nfv-int/testpmd-lb-operator-bundle:v0.2.3`

## TRex Application

#### Application
|CR Name|Image|
|-------|-----|
|`TRexConfig`|`quay.io/rh-nfv-int/trex-container-server:v0.2.1`|
|`TRexApp`|`quay.io/rh-nfv-int/trex-container-app:v0.2.1`|

#### Operator
|Name|Image|
|----|-----|
|`trex-operator`|`quay.io/rh-nfv-int/trex-operator:v0.2.3`|

#### Operator Bundle
`quay.io/rh-nfv-int/trex-operator-bundle:v0.2.3`

## CNF MAC Address Fetch Application

#### Application
Created automatically by the `cnf-app-mac-operator` when a CNF application is created. This CR contains the MAC addresses of the VFs attached to the CNF application. LB or TRex (when LB is not used) will read and listen to this CR to alter/generate L2 packages based on this mac address.
|CR Name|Image|
|-------|-----|
|`CNFAppMac`|`quay.io/rh-nfv-int/cnf-app-mac-fetch:v0.2.0`|

#### Operator
|Name|Image|
|----|-----|
|`cnf-app-mac-operator`|`quay.io/rh-nfv-int/cnf-app-mac-operator:v0.2.3`|

#### Operator Bundle
`quay.io/rh-nfv-int/cnf-app-mac-operator-bundle:v0.2.3`

## NFV Example CNF Catalog
This catalog index image is created with all the above mentioned operator bundle images. This image can be used to create `CatalogSource` CR to make the example-cnf operators available for a cluster.

`quay.io/rh-nfv-int/nfv-example-cnf-catalog:v0.2.3`