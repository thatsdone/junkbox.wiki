## New Features
* virtio-scsi support (from T)
* Neutron LBaaS act/sby (from T)
* Read-only admin (from Y)
* qcow2 support for ceph epheral boot (from S)
* ~~Horizon Neutron LBaaS API v2 support (from Kw etc.)~~
* Octavia CLI (from Kw)
* Cinder on Cinder (from Cm)
* vMotion like instance/storage simultaneous migration (from K)
* Neutron L3-HA failback (from K/Kw)
  * http://www.virtualtothecore.com/en/manual-failover-of-keepalived/
    * BTW, my target distribution does not have 'dummy' driver. :(
* Ironic ESXi driver (long standing private concern)

## bugs
* ceilometer-acompute is enabled unless I didn't put it DISABLED_SERVICE (devstack)
* ceilometer fails when it tries to poll to swift in case swift uses self-signed Certificate (Juno)
* ceilometer 'instance' meter cannot pick up instances in shelved status(Mitaka)
* freezer volume snapshot does not work(Mitaka)
* ~~nova-compute service is not excluded from the result of 'nova hypervisor-stats' even it's deleted but not disabled yet~~
* In case using USE_SSL=True or enable_service tls-proxy on devstack, keystone always listens on tcp 443 + path access enabled. This is not a typical use case and should be configurable.
