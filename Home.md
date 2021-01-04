## What is _Example CNF_ Deployment?

Example CNF is a methodology to deploy a set of applications to validate an OpenShift cluster for CNF readiness. It can be used to validate the life-cycle scenarios of the cluster. It can be used to measure throughput and latency (future goal). It exposes stats to the cluster as Events that can be integrated with CI/CD to qualify a release and a deployment. It consists of 3 applications and their corresponding operators to deploy and manage the applications. The operators act as a reference implementation for creating an operator to a CNF application.

The different types of CNF applications with this methodology are:

* __CNF Application__ (TestPMD configured as **mac** forward mode)
* __Load Balancer Application__ (TestPMD configured as **lb** forward mode, customized forward mode for packet distribution)
* __Packet Generator Application__ (TRex)

The container images for applications and the operators are available in quay repo under `quay.io/rh-nfv-int/` repository.

## Prerequisites
OpenShift 4 Cluster (minimum 2 worker nodes) should be deployed with:

* SR-IOV operator should be deployed and necessary resources for `SriovNetworkNodePolicy` and `SriovNetwork` should be created with target namespace (default namespace used is `example-cnf`). The network device type in the `SriovNetowkrNodePolicy` should be `vfio-pci` for the interface used by example cnf applications.

* Performance Addon operator should be deployed and a `PerformanceProfile` should be created.

## Deploying _Example CNF_ Application

### Default Deployment Steps (CNF App + LB + Packet Gen)

![Deployment Model](https://github.com/rh-nfv-int/nfv-example-cnf-deploy/blob/master/images/pkt_lb_cnf_deployment_model.png)

#### Parameters specific to cluster

In the above deployment model, two additional SR-IOV VF interfaces are attached to the PODs (which are already bound to `vfio-pci` drivers, by the `sriov-network-operator`. The `SriovNetwork` names to be used for each type of application has to be provided as input to the deployment.

Two different modes of attaching interfaces are supported:

##### Attach VF interfaces from different PFs
In this model, VFs are attached from different SR-IOV devices which can have specific vlan to isolate traffic. `cnf_app_networks` provides the list o networks to be attached to CNF application and Load Balancer. `packet_generator_networks` provides the list of networks to be attached to packet generator and Load Balancer. Load balancer will have four interfaces attached to it.

```
---
cnf_app_networks:
  - name: intel-numa0-net1
    count: 1
  - name: intel-numa0-net2
    count: 1
packet_generator_networks:
  - name: intel-numa0-net3
    count: 1
  - name: intel-numa0-net4
    count: 1
```
##### Attach VF interfaces from same PFs
In scenarios, where the adequate interfaces are not available or limited by the lab configuration, it is possible to attach two VFs from the same SR-IOV device and network by just increasing the count, like below:
```
---
cnf_app_networks:
  - name: intel-numa0-net1
    count: 2
packet_generator_networks:
  - name: intel-numa0-net2
    count: 2
```

#### Deploy the Catalog

Applications are deployed via the operators by creating the respective CRs. The recommended approach to deploy the operators are by creating a subscription. In order to support subscription, a custom catalog index image is created encompassing the required operator bundle images. Create a `CatalogSource` with this catalog index image. The required steps to create the `CatalogSource` is available in the `example-cnf-catalog` role.

#### Deploy the Operator and Applications

Applications PODs are deployed with `podAntiAffinity`, so that Packet Generator and Load Balancer are in different worker nodes. And also Load Balancer and CNF applications are in different worker nodes. In order to deploy the example cnf applications, a minimum of two worker nodes is required. 

The steps to deploy the required operators and applications are part of the `example-cnf-app` role. It will first deploy the required operators and then create the custom resources for those operators. The operators will in-turn deploy the applications.

Use the below command to run both `example-cnf-catalog` and `example-cnf-app` roles by sourcing the images from quay registry:
```
ansible-playbook create.yaml -e @quay-repo-v2.yaml -e @cluster-specific-params.yaml
```


---

Alternate options are available to deploy part of the example cnf applications and operators, refer to [alternate deployments](https://github.com/rh-nfv-int/nfv-example-cnf-deploy/wiki/Alternate-Deployments) page for details
