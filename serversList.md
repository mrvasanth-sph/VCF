Component FQDN|Reserved IP|Record Type
|---|---|---|
nc-vcf-ops-01.sphnet.com.sg|10.191.1.31|A + PTR
nc-vcf-cp-01.sphnet.com.sg|10.191.1.32|A + PTR
nc-vcf-fleet.sphnet.com.sg|10.191.1.33|A + PTR
nc-vcf-instance.sphnet.com.sg|10.191.1.34|A + PTR
nc-vcf-idb.sphnet.com.sg|10.191.1.35|A + PTR
nc-vcf-auto-01.sphnet.com.sg|10.191.1.36|A + PTR



Component Name | FQDN | Assigned IP | Notes / Service
--- | --- | --- | ---
SDDC Manager Appliance | nc-vcf-sddc-01.sphnet.com.sg | 10.191.1.30 | VCF Installer / SDDC VM
VCF Operations Node | nc-vcf-ops-01.sphnet.com.sg | 10.191.1.31 | VCF Operations Primary Node
VCF Cloud Proxy | nc-vcf-cp-01.sphnet.com.sg | 10.191.1.32 | Cloud Proxy Appliance
License Server | nc-vcf-lic-01.sphnet.com.sg | 10.191.1.33 | VCF / vSphere License Server
Fleet Components | nc-vcf-fleet.sphnet.com.sg | 10.191.1.34 | VCF Fleet Management VIP / FQDN
Instance Components | nc-vcf-instance.sphnet.com.sg | 10.191.1.35 | Instance Management VIP / FQDN
Identity Broker | nc-vcf-idb.sphnet.com.sg | 10.191.1.36 | Workspace ONE / Identity Broker
VCF Runtime Services | nc-vcf-runtime.sphnet.com.sg | 10.191.1.37 | VCF Core Services Runtime
vCenter | nc-vcf-vc-01.sphnet.com.sg | 10.191.1.38 | vCenter service
NSX Cluster VIP | nc-vcf-nsx.sphnet.com.sg | 10.191.1.39 | Virtual IP - No VM
NSX Appliance 1 | nc-vcf-nsx-01.sphnet.com.sg | 10.191.1.40 | NSX Appliance node
VCF Automation Appliance | nc-vcf-auto-01.sphnet.com.sg | 10.191.1.41 | Automation Primary Node
VCF Automation Runtime | nc-vcf-auto-rt.sphnet.com.sg | 10.191.1.42 | Automation Services Runtime