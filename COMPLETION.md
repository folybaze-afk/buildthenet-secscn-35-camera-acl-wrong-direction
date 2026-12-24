# New camera VLAN policy blinded the NMS

BuildTheNet · Verified

Verified that TCS-NMS01 can monitor TCS-CAM-LOBBY01 again.

## Objective

TCS-NMS01 can monitor TCS-CAM-LOBBY01 again.
The camera still cannot reach the internet or the file server.
The camera still streams to TCS-NVR01.
Nothing else breaks: staff on both floors still reach TCS-FILE-SRV01 and the internet, finance still reaches TCS-APP-SRV01, the NMS still reaches every switch over SSH, and customers still reach the website over HTTPS.

## Starting state

To pass an audit finding ("camera VLAN can reach the internet"), a junior engineer wrote ACL 140 on TCS-CORE-RTR01 and applied it to the camera gateway GigabitEthernet0/1.40. The finding is closed, but since the change the NMS shows TCS-CAM-LOBBY01 down, although TCS-NVR01 is still recording it. Fix the policy so it does what it was written to do.

## Commands and actions

    TCS-CORE-RTR01> show access-lists 140
    TCS-CORE-RTR01# show running-config interf gig0/1.40
    TCS-CORE-RTR01# show ip interface brief 
    TCS-CORE-RTR01# show ip access-lists 140
    TCS-CORE-RTR01# conf t 
    TCS-CORE-RTR01(config)# int gig0/1.40
    TCS-CORE-RTR01(config-if)# no ip access-group 140 out 
    TCS-CORE-RTR01(config)# no acess-list 140 
    TCS-CORE-RTR01(config)# access-list 140 permit ip 10.55.40.0 0.0.0.255 10.55.99.0 0.0.0.255 
    TCS-CORE-RTR01(config)# access-list 140 permit ip 10.55.40.0 0.0.0.255 10.55.0.0 0.0.255.255
    TCS-CORE-RTR01(config)# access-list 140 deny ip 10.55.40.0 0.0.0.255 any 
    TCS-CORE-RTR01(config)# int gig0/1.40
    TCS-CORE-RTR01(config-if)# ip access-group 140 in
    TCS-CORE-RTR01(config-if)# end 
    TCS-CAM-LOBBY01> en 
    TCS-CAM-LOBBY01# show accesss-list 140
    TCS-CAM-LOBBY01# show access-lists 140
    TCS-CAM-LOBBY01# show running-conf int0/1.40
    TCS-CAM-LOBBY01# show running-config int gig0/1.40

## Final verified state

- Passed — TCS-NMS01 can monitor TCS-CAM-LOBBY01 again.
- Passed — The camera still cannot reach the internet or the file server.
- Passed — The camera still streams to TCS-NVR01.
- Passed — Nothing else breaks: staff on both floors still reach TCS-FILE-SRV01 and the internet, finance still reaches TCS-APP-SRV01, the NMS still reaches every switch over SSH, and customers still reach the website over HTTPS.

Skills practiced — Extended ACLs, ACL Direction, IoT Segmentation, CCTV

180 XP

https://www.buildthenet.io/
