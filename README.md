# Routing-EIGRP
router 1 
Router1> enable
Router1# configure terminal
Router1(config)# router eigrp 100
Router1(config-router)# network 192.168.1.0 0.0.0.255
Router1(config-router)# network 10.10.10.0 0.0.0.3
Router1(config-router)# no auto-summary
Router1(config-router)# exit

router 2 
Router2> enable
Router2# configure terminal
Router2(config)# router eigrp 100
Router2(config-router)# network 192.168.2.0 0.0.0.255
Router2(config-router)# network 10.10.10.0 0.0.0.3
Router2(config-router)# no auto-summary
Router2(config-router)# exit
