# Network

```shell
sudo virsh net-list --all
```

### Create new internal network - 'monitoring' with subnet 192.168.123.0/24
```shell
sudo tee /tmp/monitoring.xml >/dev/null <<'EOF'
<network>
  <name>monitoring</name>
  <forward mode='nat'/>
  <bridge name='monitoring'/>
  <ip address='192.168.123.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.123.2' end='192.168.123.254'/>
    </dhcp>
  </ip>
</network>
EOF

sudo virsh net-define /tmp/monitoring.xml
sudo virsh net-autostart monitoring
sudo virsh net-start monitoring
```

### Create new internal network - 'pentesting' with subnet 192.168.124.0/24
```shell
sudo tee /tmp/pentesting.xml >/dev/null <<'EOF'
<network>
  <name>pentesting</name>
  <forward mode='nat'/>
  <bridge name='pentesting'/>
  <ip address='192.168.124.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.124.2' end='192.168.124.254'/>
    </dhcp>
  </ip>
</network>
EOF

sudo virsh net-define /tmp/pentesting.xml
sudo virsh net-autostart pentesting
sudo virsh net-start pentesting
sudo virsh net-list --all
```
