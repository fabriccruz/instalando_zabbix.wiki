# Pré-requisito:
# Debian 12 (Bookworm)

Os comandos para instalação do Zabbix foram retirados do site oficial do zabbix  https://www.zabbix.com/download


Passos:

1 - Download do Zabbix do site oficial: 
https://www.zabbix.com/download

2 - Instalação:

# wget https://repo.zabbix.com/zabbix/7.2/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.2+debian12_all.deb
# sudo dpkg -i zabbix-release_latest_7.2+debian12_all.deb
# apt update

# apt install zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent

# apt install mariadb-server

3 - Configuração do DB, database zabbix, usuário: zabbix senha: zabbix

# mariadb -uroot -p
- create database zabbix character set utf8mb4 collate utf8mb4_bin;
- create user zabbix@localhost identified by 'zabbix';
- grant all privileges on zabbix.* to zabbix@localhost;
- set global log_bin_trust_function_creators = 1;
- quit

4 - Importando schema inicial do zabbix (usar a senha do usuário 'zabbix')

zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-caractere-set=utf8mb4 -uzabbix -p zabbix

5 - Desabilitando log_bin_trust_function_creators
# mariadb -uroot -p
- set global log_bin_trust_function_creators = 0;

6 - Configurando usuário/senha no arquivo de configuração do Zabbix server

# nano /etc/zabbix/zabbix_server.conf
Linhas: DBname=zabbix / DBUser=zabbix DBPassword=zabbix

7 - Restart do Zabbix server e agente
# systemctl restart zabbix-server zabbix-agent apache2
# systemctl enable zabbix-server zabbix-agent apache2

 
8 - Acessando o zabbix via navegador, X.X.X.X/zabbix  (x= localhost ou IP do servidor que foi instalado o zabbix) 

usuário: Admin senha: zabbix