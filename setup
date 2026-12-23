sudo apt update
sudo apt install dnsmasq nftables
sudo nmcli con add type ethernet ifname eth0 con-name lan ipv4.method manual ipv4.addresses 192.168.50.1/24 ipv6.method disabled connection.autoconnect-priority 100
sudo nmcli con up lan
sudo tee /etc/dnsmasq.d/lan.conf <<'EOF'
interface=eth0
bind-dynamic
dhcp-range=192.168.50.10,192.168.50.200,255.255.255.0,24h
dhcp-option=option:router,192.168.50.1
dhcp-option=option:dns-server,192.168.50.1
EOF
sudo systemctl enable dnsmasq
sudo systemctl restart dnsmasq
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-routeur.conf
sudo sysctl --system

sudo tee -a /etc/nftables.conf <<'EOF'

table ip nat {
  chain postrouting {
    type nat hook postrouting priority srcnat;
    oifname "wlan0" masquerade
  }
}
EOF
sudo systemctl enable nftables
sudo systemctl restart nftables
