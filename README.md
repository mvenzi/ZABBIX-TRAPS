#Instalação

yum install epel-release

sudo dnf info net-snmp-perl

firewall-cmd --permanent --add-port=162/udp

firewall-cmd --reload

dnf install net-snmp-utils net-snmp-perl net-snmp

wget https://sourceforge.net/projects/zabbix/files/ZABBIX%20Latest%20Stable/4.4.0/zabbix-4.4.0.tar.gz

tar xvzf zabbix-4.4.0.tar.gz

cp zabbix-4.4.0/misc/snmptrap/zabbix_trap_receiver.pl /tmp/zabbix_trap_receiver.pl

chmod +x /tmp/zabbix_trap_receiver.pl

 
#Configuração

vim /etc/snmp/snmptrapd.conf

authCommunity execute public

perl do "/tmp/zabbix_trap_receiver.pl";

vim /etc/zabbix/zabbix_server.conf

StartSNMPTrapper=1

SNMPTrapperFile=/tmp/zabbix_traps.tmp

#Finalição e testes.

systemctl restart zabbix-server

ps ax | grep snmp

systemctl start snmptrapd

cd /tmp/

vim zabbix_traps.tmp

chmod 755 zabbix_traps.tmp

snmptrap -v 1 -c public 127.0.0.1 '.1.3.6.1.6.3.1.1.5.4' '0.0.0.0' 6 33 '55' .1.3.6.1.6.3.1.1.5.4 s "eth0"

cat /tmp/zabbix_traps.tmp

Created by mvenzi
