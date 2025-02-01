
# Configurar la IP estática
## Establecer ip:
`sudo nmcli connection modify enp0s3 ipv4.method manual ipv4.addresses 192.168.18.100/24 ipv4.gateway 192.168.18.1 ipv4.dns 8.8.8.8`
## Reiniciar configuración de red: 
`sudo nmcli connection down enp0s3 && sudo nmcli connection up enp0s3`
# Configurar BIND (DNS)
### En centos 9 bind ya viene por defecto
`sudo systemctl status named`

En `/etc/named.conf` los archivos de configuración se deben asegurar que se coloque esto para permitir que el dns escuche en la red LAN:
![image](https://github.com/user-attachments/assets/8da56b3d-5a71-4dc4-97c8-e1c575317eb6)
![image](https://github.com/user-attachments/assets/f57831fa-9ecc-409c-aad3-3129bfbb1dc2)

### Se agrega la zona del dns y se la configura
`/var/named/named.jedifkbooks.lan`
![image](https://github.com/user-attachments/assets/327ed4e5-19d7-40e4-adbe-b4b0b24d3f55)

###  Se agrega excepción al firewall
`sudo firewall-cmd --permanent --add-service=dns`
`sudo firewall-cmd --reload`
### Se reinicia para aplicar cambios:
`sudo systemctl restart named`
# Servicio de WordPress
###  Primero se configura la base de datos, se recomienda MariaDB
`sudo dnf install mariadb-server mariadb -y`
`sudo systemctl enable mariadb --now`
`sudo systemctl status mariadb`
### Configura la seguridad de MariaDB:
`sudo mysql_secure_installation`
Sigue las instrucciones para establecer una contraseña de root, eliminar usuarios anónimos, deshabilitar el acceso remoto a root y eliminar bases de datos de prueba.
### Crear una base de datos para WordPress
`sudo mysql -u root -p`
### Crea un usuario para WordPress y asígnale permisos:
CREATE USER 'wordpress'@'jedifkbooks.lan' IDENTIFIED BY 'contraseña123';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wordpress'@'jedifkbooks.lan';
FLUSH PRIVILEGES;
### Salir de MariaDB:
EXIT;
### Instalar PHP
`sudo dnf install php php-mysqlnd php-gd php-curl php-json php-mbstring php-xml php-xmlrpc php-intl php-zip -y`
### Reinicia Apache para aplicar los cambios:
`sudo systemctl restart httpd`
### Descargar e instalar WordPress
`cd /tmp
wget https://wordpress.org/latest.tar.gz`
### Extrae el archivo descargado:
`tar -xvzf latest.tar.gz`
### Mueve los archivos de WordPress al directorio de Apache
`sudo mv wordpress/* /var/www/html/`
### Asigna los permisos a los directorios:
`sudo chown -R apache:apache /var/www/html/
sudo chmod -R 755 /var/www/html/`
### Configurar WordPress
En http://192.168.18.100/ se debe configurar
### Se llena la información con la base de datos de MariaDB:
Nombre de la base de datos: wordpress
Nombre de usuario: wordpress
Contraseña: contraseña123
Host de la base de datos: jedifkbooks.lan
Prefijo de la tabla: wp_
Luego se ejecuta la instalación
### Una vez instalado, accede al panel de administración en:
http://192.168.18.100/wp-admin
# Servicio de Odoo
### Instalar dependencias
`sudo dnf -y update
sudo dnf groupinstall -y "Development Tools"
 sudo dnf install -y vim git gcc bzip2-devel redhat-rpm-config libxslt-devel openldap-devel libjpeg-devel freetype-devel
sudo dnf install python3.11 python3.11-devel python3.11-pip
sudo dnf module reset nodejs -y
sudo dnf module install nodejs:18 -y
sudo npm install -g rtlcss less less-plugin-clean-css`
### Instalar e iniciar PostgreSQL, base de datos que usará wordpress
`sudo dnf install postgresql-server postgresql-contrib postgresql-devel`
### Iniciar base de datos
`sudo postgresql-setup –initdb
sudo systemctl start postgresql
sudo systemctl enable postgresql`
### Instalar Odoo y sus dependencias usando pip de python
`sudo pip3.11 install werkzeug==2.0.2
sudo pip3.11 install lxml_html_clean
sudo pip3.11 install psycopg2-binary
sudo pip3.11 install -U -e git+https://github.com/odoo/odoo.git#egg=odoo`
### Crear grupo y usuario de Odoo
`sudo groupadd odoo
sudo useradd -r -m -d /opt/odoo -s /bin/bash -g odoo odoo
 sudo chown -R odoo:odoo /home/rick/odoo`
### Configurar Permisos de carpetas de Odoo:
`sudo chown -R odoo:odoo /home/rick/odoo
sudo chmod -R 755 /home/rick/odoo
sudo chmod 755 /home/rick/odoo/odoo-bin
sudo chmod 755 /home/rick
sudo chmod 755 /home`
### Crear base de datos para Odoo
### Cambia a usuario postgres:
`sudo -i -u postgres`
### Crea un nuevo usuario de PostgreSQL llamado odoo, para este usuario se debe configurar contraseña
`createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo`
### Crear una base de datos y asignarla al usuario odoo
`createdb --username postgres --owner odoo odoo_db`
### Se sale del usuario postgres para volver al usuario normal
exit
### Editar configuración critica de PostgreSQL
### Cambia las partes de local, ipv4 e ipv6 a md5
`sudo nano /var/lib/pgsql/data/pg_hba.conf`
QUEDA asi 
![image](https://github.com/user-attachments/assets/e9a51c27-fd29-4161-9d9b-7a21ead0d6b7)

### Recarga PostgreSQL
`sudo systemctl restart postgresql`
### Configurar e iniciar Odoo
### Crear directorio de configuración
`sudo mkdir /etc/odoo`
### Crear configuración según los datos usados en la instalación
`sudo nano /etc/odoo/odoo.conf`
![image](https://github.com/user-attachments/assets/3bea990b-1fc8-4b7d-a953-336152f9d816)

### Localizar ubicaciones de Python, odoo-bin, /etc/odoo/odoo.conf Python:
`which python3.11
/usr/bin/python3.11
Odoo:
cd odoo
/home/rick/odoo/odoo-bin 
/etc/odoo/odoo.conf`
### Instalar módulos de Odoo
`sudo mkdir /home/rick/odoo/temp_addons`
### Clonar el repositorio en el directorio temporal:
`sudo git clone --depth 1 --branch 17.0 https://github.com/odoo/odoo.git /home/rick/odoo/temp_addons`
### Mover los archivos del directorio temporal al original
`sudo mv /home/rick/odoo/temp_addons/addons/* /home/rick/odoo/odoo/addons/`
### Eliminar directorio temporal
`sudo rm -rf /home/rick/odoo/temp_addons`
### Crear directorio de los addons
`sudo mkdir -p /usr/lib/python3.11/site-packages/odoo/addons`
### Iniciar base de datos
`sudo /usr/bin/python3.11 /home/rick/odoo/odoo-bin -c /etc/odoo/odoo.conf -i base`
### Crear servicio de Odoo
`sudo nano /etc/systemd/system/odoo.service`
![image](https://github.com/user-attachments/assets/179ab2dc-eca6-4360-ade3-09b9f7b69f48)

### Recargar servicios
`sudo systemctl daemon-reload`
### Habilitar servicio de Odoo
`sudo systemctl start odoo
sudo systemctl enable odoo`
### Agregar el puerto 8069 al firewall
`sudo firewall-cmd --zone=public --add-port=8069/tcp –permanent
sudo firewall-cmd –reload`
### Reiniciar odoo:
`sudo systemctl restart odoo`
### Comprobar que Odoo está funcionando en la pagina 
http://192.168.18.100:8069/
# Servicio de Postfix y Dovecot (Correos
### Instalar Postfix
`sudo dnf install postfix -y`
### Habilita y arranca el servicio Postfix:
`sudo systemctl enable postfix --now
sudo systemctl status postfix`
### Configurar Postfix
Edita el archivo de configuración `/etc/postfix/main.cf`
### Busca y modifica las siguientes líneas:
`myhostname = jedfikbooks.lan
mydomain = jedfikbooks.lan
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain, jedfikbooks.lan
mynetworks = 127.0.0.0/8, 192.168.18.0/24
home_mailbox = Maildir/`
### Reinicia Postfix para aplicar los cambios:
`sudo systemctl restart postfix`
### Instalar Dovecot
`sudo dnf install dovecot -y
sudo systemctl enable dovecot --now
sudo systemctl status dovecot`
### Configurar Dovecot
En `/etc/dovecot/dovecot.conf`
### Se debe descomentar o agregar las siguientes líneas:
`protocols = imap pop3
listen = *
mail_location = maildir:~/Maildir`
### Edita el archivo de autenticación:
`sudo nano /etc/dovecot/conf.d/10-auth.conf`
### Deben configurarse las siguientes líneas:
`disable_plaintext_auth = no
auth_mechanisms = plain login`
### Edita el archivo de configuración de correo:
`sudo nano /etc/dovecot/conf.d/10-mail.conf`
### Debe descomentarse o agregarse esta linea
`mail_location = maildir:~/Maildir`
### Reinicia Dovecot para aplicar los cambios:
`sudo systemctl restart dovecot`
### Configurar usuarios y permisos
`sudo adduser joseph
sudo passwd joseph
ahora se debe crear el directorio
sudo mkdir /home/joseph/Maildir
sudo chown Joseph:joseph /home/joseph/Maildir
sudo chmod 700 /home/joseph/Maildir`
### Configurar el firewall
`sudo firewall-cmd --permanent --add-service=smtp
sudo firewall-cmd --permanent --add-service=pop3
sudo firewall-cmd --permanent --add-service=imap
sudo firewall-cmd –reload`
# Servicio Emby
### Habilitar el repositorio de Emby
`sudo rpm -Uvh 
https://github.com/MediaBrowser/Emby.Releases/releases/download/4.7.11.0/emby-server-rpm_4.7.11.0_x86_64.rpm`
### Instalar Emby
`sudo dnf install emby-server -y`
### Habilita y arranca el servicio de Emby:
`sudo systemctl enable emby-server --now
sudo systemctl status emby-server`
### Configurar el firewall
`sudo firewall-cmd --permanent --add-port=8096/tcp  # Puerto web de Emby
sudo firewall-cmd --permanent --add-port=8920/tcp  # Puerto HTTPS de Emby
sudo firewall-cmd --reload`
### Acceder a la interfaz web de Emby
http://192.168.18.100:8096/
# Servicio samba
### Samba ya viene por defecto en centos### 
`sudo dnf install samba samba-client samba-common -y`
### En la ruta `/etc/samba/smb.conf` se configura el recurso compartido
![image](https://github.com/user-attachments/assets/1ffacd2f-d89d-495f-acad-c171676a381a)

### Crear un usuario para Samba y añadirlo a samba
`sudo adduser samba
sudo passwd samba
sudo smbpasswd -a samba`
### Configurar permisos del directorio compartido
`sudo chown -R usuario_samba:usuario_samba /home/Rick/ServidorEmby
sudo chmod -R 775 /home/Rick/ServidorEmby`
### Habilitar y arrancar el servicio Samba
`sudo systemctl enable smb --now
sudo systemctl enable nmb --now
sudo systemctl status smb
sudo systemctl status nmb`
### Configurar el firewall
`sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd –reload`
### Probar el recurso compartido
Desde un equipo Windows se puede probar en la barra de direcciones,\\192.168.18.100 y presiona Enter.
Ingresa el nombre de usuario (samba) y la contraseña.
# Servicio Issabel
### Para este servicio es recomendado usar otra máquina virtual
### Una vez instalado y ya en el sistema sale así:
![image](https://github.com/user-attachments/assets/c009e6ca-5036-4770-a6ac-86617b2f5333)
### Aquí se puede fijar una ip estática para mejor gestión
### Se consulta el nombre del adaptador de red
`nmcli device status`
![image](https://github.com/user-attachments/assets/18dae17e-be45-48ca-be6d-11f75428efd1)
### Y con el nombre se puede fijar la IP:
`sudo nmcli connection modify eth0 ipv4.method manual ipv4.addresses 192.168.18.101/24 ipv4.gateway 192.168.18.1 ipv4.dns 8.8.8.8`
### Se reinicia para aplicar los cambios:
`sudo nmcli connection down eth0 && sudo nmcli connection up eth0`
### La nueva IP será la configurada:
![image](https://github.com/user-attachments/assets/91cbc668-639b-4b8f-be1b-1932d9e6be66)
### Y ya en el navegador se puede configurar como se requiera:
![image](https://github.com/user-attachments/assets/e165d540-f9c0-47da-8ed8-d9dadad710f7)
















