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
