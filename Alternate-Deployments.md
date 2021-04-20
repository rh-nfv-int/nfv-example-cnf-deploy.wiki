
## Deploy without LB (CNF App + Packet Gen)

The deployment scripts support deploying the example cnf application with only Packet generator and one CNF application, excluding the Load Balancer. In order to deploy this model, follow changes are required:

1. **Disable the Load balancer:** Load balancer is enabled by default, disable it by using the parameter `enable_lb: false`
2. **SR-IOV Networks**: As the deployment will have only one set of `SriovNetwork`'s, use the parameter `cnf_app_networks` to provide the networks to be used for the applications.


## Deploy without TRexApp

The deployment srcripts support deploying the example cnf application without TRexApp, which starts the packet generation with the TRex server. It can be controlled with flag `enable_trex_app` (default is `true`). It is avaialble from `v0.2-5` version of deploy scripts. By disabling the TRexApp CR creation in the deploy scripts, it can be controlled by a test framework like ginkgo to create CR and mark the tests success or fail. It can include multiple scenarios with each test case.


## Deploy only CNF App

The deployment scripts support deploying the example cnf application with only CNF application so that an external packet generator can be integrated. In order to deploy this model, follow changes are required:

1. **Disable the Packet generator:** Packet generator (TRex) is enabled by default, disable it by using the parameter `enable_trex: false`
2. **Disable the Load balancer:** Load balancer is enabled by default, disable it by using the parameter `enable_lb: false`
3. **SR-IOV Networks**: As the deployment will have only one set of `SriovNetwork`'s, use the parameter `cnf_app_networks` to provide the networks to be used for the applications.


## Deploy only Packet Gen (Trex)

Deploying only TRex is not implemented via the ansible roles yet, but it can be achieved if required. TRex server and application can be deployed manually with below steps:
1. Deploy the catalog using the role `example-cnf-catalog`
2. Create TRex operator subscription
```
apiVersion: v1
kind: Namespace
metadata:
  name: example-cnf
---
apiVersion: operators.coreos.com/v1
kind: OperatorGroup
metadata:
  name: example-cnf-operator-group
  namespace: example-cnf
spec:
  targetNamespaces:
  - example-cnf
---
apiVersion: operators.coreos.com/v1alpha1      
kind: Subscription    
metadata:                              
  name: trex-operator-subscription
  namespace: example-cnf
spec:
  channel: alpha
  name: trex-operator
  source: nfv-example-cnf-catalog
  sourceNamespace: openshift-marketplace
```
3. Create TRex server Custom Resource
```
apiVersion: examplecnf.openshift.io/v1
kind: TRexConfig
metadata:
  name: trexconfig
  namespace: example-cnf
spec:
  cpu: 6
  enableLb: true
  imagePullPolicy: Always
  lbMacs:
  - 40:04:0f:f1:89:01
  - 40:04:0f:f1:89:02
  networks:
  - count: 2
    mac:
    - 20:04:0f:f1:89:01
    - 20:04:0f:f1:89:02
    name: intel-numa0-net2
  org: krsacme
  registry: quay.io
  version: v0.2.1
```
Above CR deploys with load balancer, if LB is not required, then remove `enableLb` and `lbMacs` from the CR. TRex will start listening for the MAC address CR `testpmdmacs` which has to be created when the application is ready.
NOTE: It is possible to automate the mac creation using mac-fetch application, but it will create `cnfappmacs` CR. TRex script requires adjustments to listen to `cnfappmacs` CR (LB is modified to use only `cnfappmacs`). 
 
4. Create TRex app Custom Resource
```
apiVersion: examplecnf.openshift.io/v1
kind: TRexApp
metadata:
  name: trex-app2
  namespace: example-cnf
spec:
  duration: -1
  enableLb: true
  imagePullPolicy: Always
  lbMacs:
  - 40:04:0f:f1:89:01
  - 40:04:0f:f1:89:02
  org: krsacme
  packetRate: 10kpps
  packetSize: 64
  registry: quay.io
  trexApp: false
  trexProfileConfigMap: null
  trexProfileName: null
  version: v0.2.1
```
Above CR deploys with load balancer, if LB is not required, then remove `enableLb` and `lbMacs` from the CR. TRex will start listening for the MAC address CR `testpmdmacs` which has to be created when the application is ready.
NOTE: It is possible to automate the mac creation using mac-fetch application, but it will create `cnfappmacs` CR. TRex script requires adjustments to listen to `cnfappmacs` CR (LB is modified to use only `cnfappmacs`). 
