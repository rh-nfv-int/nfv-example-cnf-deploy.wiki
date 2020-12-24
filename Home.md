## What is _Example CNF_ Deployment?

Example CNF is a methodology to deploy a set of applications to validate an OpenShift cluster for CNF readiness. It can be used to validate the life-cycle scenarios of the cluster. It can be used to measure throughput and latency (future goal). It exposes stats to the cluster as Events that can be integrated with CI/CD to qualify a release and a deployment. It consists of 3 applications and their corresponding operators to install and control the applications. The operators act as a reference for implementing a CNF.

* __CNF Application__ (TestPMD configured as **mac** forward mode)
* __Load Balancer Application__ (TestPMD configured as **lb** forward mode, customized forward mode for packet distribution)
* __Packet Generator Application__ (TRex)

The container images for applications and the operators are available in quay repo at `quay.io/rh-nfv-int/` repo name.

## Prerequisites
OpenShift 4 Cluster should be deployed with additional operators:

* SR-IOV operator should be deployed and necessary resources for `SriovNetworkNodePolicy` and `SriovNetwork` should be created with target namespace (default namespace used is `example-cnf`).

* Performance Addon operator should be deployed and a `PerformanceProfile` should be created.

## Deploying _Example CNF_ Application

The operators required to deploy and manage the applications are created as a custom catalog index image via the operator framework tools so that a subscription can be created for the required operators to be installed in a cluster. The role `example-cnf-catalog` deploys the catalog in a given cluster. 

### Default Deployment Steps (CNF App + LB + Packet Gen)


---

Alternative options are available to deploy parts of the example cnf applications and operators, refer to [alternate deployments](https://github.com/rh-nfv-int/nfv-example-cnf-deploy/wiki/Alternate-Deployments) page for details
