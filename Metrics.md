# Metrics
## Grafana, InfluxDB, Telegraf on CentOS7
### Step 1 : Influxdb Install from [Official Site](https://docs.influxdata.com/influxdb/v1.7/introduction/installation/?t=Red+Hat+%26amp%3B+CentOS)
 - Add official InfluxDB entry to CentOS Linux Repository
````bash
cat <<EOF | sudo tee /etc/yum.repos.d/influxdb.repo
[influxdb]
name = InfluxDB Repository - RHEL \$releasever
baseurl = https://repos.influxdata.com/rhel/\$releasever/\$basearch/stable
enabled = 1
gpgcheck = 1
gpgkey = https://repos.influxdata.com/influxdb.key
EOF
````
 - Install InfluxDB, start service and enable auto-star on system restart
````bash
yum install -y influxdb && chmod +x /usr/lib/influxdb/scripts/influxd-systemd-start.sh && systemctl start influxdb && systemctl enable influxdb
````
### Step 2 : Grafana Install from [Official Site](https://grafana.com/docs/grafana/latest/installation/rpm/)
 - Install Grafana, start service and enable auto-start on system restart
````bash
yum install -y https://dl.grafana.com/oss/release/grafana-8.0.6-1.x86_64.rpm && systemctl start grafana-server && systemctl enable grafana-server
````
 -  Allow Grafana & InfluxDB ports on CentOS firewall
````bash
firewall-cmd --zone=public --add-port=3000/tcp --permanent && firewall-cmd --zone=public --add-port=8086/tcp --permanent && firewall-cmd --reload
````
>*Note:* at this point you should be able to access Grafana via http://ip-address:3000/ \
User : admin \
Password : admin
### Step 3 : Telegraf Install (Metrics Collector)
 - On CentOS7 Linux
````bash
yum install -y telegraf 
nano /etc/telegraf/telegraf.conf
systemctl enable telegraf && systemctl start telegraf
````
 - On Windows
````powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; iwr https://community.chocolatey.org/install.ps1 -UseBasicParsing | iex
choco install telegraf -y
cd "C:\Program Files\telegraf"
notepad.exe .\telegraf.conf
	urls = ["http://10.0.0.108:8086"]
	database = "telegraf"
  	username = "telegraf"
  	password = "metricsmetricsmetricsmetrics"
.\telegraf.exe --config .\telegraf.conf --test
start-service telegraf
````
#### Step 4 : Configure InfluxDB
````bash
influx
CREATE USER "telegraf" WITH PASSWORD 'metricsmetricsmetricsmetrics' WITH ALL PRIVILEGES
show users
exit
nano /etc/influxdb/influxdb.conf
	auth-enabled = true
systemctl restart influxdb
````