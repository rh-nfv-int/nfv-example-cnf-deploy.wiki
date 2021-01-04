
## Deploy without LB (CNF App + Packet Gen)

The deployment scripts support deploying the example cnf application with only Packet generator and one CNF application, excluding the Load Balancer. In order to deploy this model, follow changes are required:

1. **Disable the Load balancer:** Load balancer is enabled by default, disable it by using the parameter `enable_lb: false`
2. **SR-IOV Networks**: As the deployment will have only one set of `SriovNetwork`'s, use the parameter `cnf_app_networks` to provide the networks to be used for the applications.

## Deploy only CNF App

The deployment scripts support deploying the example cnf application with only CNF application so that an external packet generator can be integrated. In order to deploy this model, follow changes are required:

1. **Disable the Packet generator:** Packet generator (TRex) is enabled by default, disable it by using the parameter `enable_trex: false`
2. **Disable the Load balancer:** Load balancer is enabled by default, disable it by using the parameter `enable_lb: false`
3. **SR-IOV Networks**: As the deployment will have only one set of `SriovNetwork`'s, use the parameter `cnf_app_networks` to provide the networks to be used for the applications.

## Deploy only Packet Gen (Trex)

TBD