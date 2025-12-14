==================================================================
Congratulations! Installed successfully!
==================================================================
aaPanel Internet Address: https://p5.palindo.id:40884/fdb4a5a2
aaPanel Internal Address: https://p5.palindo.id:40884/fdb4a5a2
username: chjtnuyx
password: 21ab7df5

==================================================================
Congratulations! Installed successfully!
==================================================================
aaPanel Internet Address: https://p8.palindo.id:26213/771ac9f8
aaPanel Internal Address: https://p8.palindo.id:26213/771ac9f8
username: sb9gyxqg
password: 8002fb05



# GALERA CLUSTER SETTINGS
binlog_format=ROW
default-storage-engine=InnoDB
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Replication settings
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so
wsrep_cluster_name="palindo_cluster"
wsrep_cluster_address="gcomm://103.191.196.20,103.191.197.20"

# Node-specific settings
wsrep_node_address="103.191.196.20"
wsrep_node_name="db1.palindo.id"
wsrep_sst_method=rsync
wsrep_sst_auth="galera:AZ@ceh7m"

CREATE USER 'galera'@'%' IDENTIFIED BY 'AZ@ceh7m';
GRANT RELOAD, LOCK TABLES, REPLICATION CLIENT ON *.* TO 'galera'@'%';
FLUSH PRIVILEGES;
EXIT;



CREATE USER 'proxymon'@'103.191.196.27' IDENTIFIED BY 'AZ@ceh7m'; 
GRANT SELECT ON mysql.global_variables TO 'proxymon'@'103.191.196.27';
FLUSH PRIVILEGES;
EXIT;





Congratulations! Installed successfully!
==================================================================
aaPanel Internet IPv4 Address: https://103.191.196.28:39752/1a0a776f
aaPanel Internal Address:      https://103.191.196.28:39752/1a0a776f
username: xjl0wcop
password: 	


==================================================================
Congratulations! Installed successfully!
==================================================================
aaPanel Internet Address: https://103.191.196.26:37896/b3b094d3
aaPanel Internal Address: https://103.191.196.26:37896/b3b094d3
username: dbqmcksv
password: 560035f5


==================================================================
Congratulations! Installed successfully!
==================================================================
aaPanel Internet Address: https://p8.palindo.id:18068/555913a8
aaPanel Internal Address: https://p8.palindo.id:18068/555913a8
username: ikaz1jzj
password: d41e533e
