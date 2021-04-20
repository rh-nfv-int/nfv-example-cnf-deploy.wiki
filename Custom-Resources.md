This page describes the custom resources used in the example-cnf framework to deploy applications and run test with different options.

## CNF Application

Operator Name: `testpmd-operator`

Operator Image: `quay.io/rh-nfv-int/testpmd-operator:v0.2.3`

Application CR: `TestPMD`

Application Image: `registry.redhat.io/openshift4/dpdk-base-rhel8:v4.6`

        NOTE: Example CNF Red Hat certification is in progress, once completed,
        this image will be changed to the RH catalog image


## Load Balancer Application

Operator Name: `testpmd-lb-operator`

Operator Image: `quay.io/rh-nfv-int/testpmd-lb-operator:v0.2.3`

Application CR: `LoadBalancer`

Application Image:
  - LoadBalance Server: `quay.io/rh-nfv-int/testpmd-container-app-testpmd:v0.2.1`
  - LB Mac Listener: `quay.io/rh-nfv-int/testpmd-container-app-listener:v0.2.1`


## TRex Application

Operator Name: `trex-operator`

Operator Image: `quay.io/rh-nfv-int/trex-operator:v0.2.3`

TRex Server CR: `TRexConfig`

TRex Server Image: `quay.io/rh-nfv-int/trex-container-server:v0.2.1`

TRex Application CR: `TRexApp`

TRex Application Image: `quay.io/rh-nfv-int/trex-container-app:v0.2.1`


## CNF MAC Address Fetch Application

Operator Name: `cnf-app-mac-operator`

Operator Image: `quay.io/rh-nfv-int/cnf-app-mac-operator:v0.2.3`

Application CR: `CNFAppMac` (created automatically when CNF application is created)

Application Image: `quay.io/rh-nfv-int/cnf-app-mac-fetch:v0.2.0`

