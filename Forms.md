Information about forms in ManageIQ.

# Cloud Network

 `Networks` > `Networks` > `Configuration` > `Add a new Cloud Network` 

### Required parameters for each type of Provider Network

| type  | physical_network | segmentation_id    |
|-------|------------------|--------------------|
| flat  | required         |                    |
| gre   |                  | required (GRE ID)  |
| vlan  | required         | required (VLAN ID) |
| vxlan |                  |                    |