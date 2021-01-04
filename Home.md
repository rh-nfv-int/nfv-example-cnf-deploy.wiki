## What is _Example CNF_ Deployment?

Example CNF is a methodology to deploy a set of applications to validate an OpenShift cluster for CNF readiness. It can be used to validate the life-cycle scenarios of the cluster. It can be used to measure throughput and latency (future goal). It exposes stats to the cluster as Events that can be integrated with CI/CD to qualify a release and a deployment. It consists of 3 applications and their corresponding operators to deploy and manage the applications. The operators act as a reference implementation for creating an operator to a CNF application.

The different types of CNF applications with this methodology are:

* __CNF Application__ (TestPMD configured as **mac** forward mode)
* __Load Balancer Application__ (TestPMD configured as **lb** forward mode, customized forward mode for packet distribution)
* __Packet Generator Application__ (TRex)

The container images for applications and the operators are available in quay repo under `quay.io/rh-nfv-int/` repository.

## Prerequisites
OpenShift 4 Cluster (minimum 2 worker nodes) should be deployed with:

* SR-IOV operator should be deployed and necessary resources for `SriovNetworkNodePolicy` and `SriovNetwork` should be created with target namespace (default namespace used is `example-cnf`).

* Performance Addon operator should be deployed and a `PerformanceProfile` should be created.

## Deploying _Example CNF_ Application

The operators required to deploy and manage the applications are created as a custom catalog index image via the operator framework tools so that a subscription can be created for the required operators to be installed in a cluster. The role `example-cnf-catalog` deploys the catalog in a given cluster. 

### Default Deployment Steps (CNF App + LB + Packet Gen)

#### Deploy the Catalog

Applications are deployed via the operators by creating the respective CRs. The recommended approach to deploy the operators are by creating a subscription. In order to support subscription, a custom catalog index image is created encompassing the required operator bundle images. Create a `CatalogSource` with this catalog index image. The required steps to create the `CatalogSource` is available in the `example-cnf-catalog` role.

#### Deploy the Operator and Applications

Applications PODs are deployed with `podAntiAffinity`, so that Packet Generator and Load Balancer are in different worker nodes. And also Load Balancer and CNF applications are in different worker nodes. In order to deploy the example cnf applications, a minimum of two worker nodes is required. 

The steps to deploy the required operators and applications are part of the `example-cnf-app` role. It will first deploy the required operators and then create the custom resources for those operators. The operators will in-turn deploy the applications.

Use the below command to run both `example-cnf-catalog` and `example-cnf-app` roles by sourcing the images from quay registry:
```
ansible-playbook create.yaml -e @quay-repo-v2.yaml
```


---

Alternate options are available to deploy part of the example cnf applications and operators, refer to [alternate deployments](https://github.com/rh-nfv-int/nfv-example-cnf-deploy/wiki/Alternate-Deployments) page for details
