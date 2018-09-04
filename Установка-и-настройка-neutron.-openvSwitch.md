# На controller node
```
sudo systemctl enable neutron-server.service \
neutron-openvswitch-agent.service neutron-dhcp-agent.service
```
```
sudo systemctl restart neutron-server.service neutron-l3-agent.service\
  neutron-openvswitch-agent.service neutron-dhcp-agent.service \
  neutron-metadata-agent.service neutron-l3-agent.service
```
# На compute node