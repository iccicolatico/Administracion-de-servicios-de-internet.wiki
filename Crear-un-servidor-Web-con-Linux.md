<h1>Comandos básicos de Linux</h1>
```bash
# PELIGRO permiso recursivo
$ sudo chmod 777 -R /var/www/html/worpress
# Copiar de un directorio a otro
$ sudo cp -r wordpress/ /var/www/html/
```
<h1>Instalar LAMP</h1>
```bash
$ sudo tasksel
```
<h1>Instalar phpMyAdmin</h1>
```bash
$ sudo apt-get install phpmyadmin
```
Descargar la última versión de phpmyadmin y mover todos los ficheros a /var/www/html/phpMyAdmin
Instalar servicio FTP en ubuntu server
```bash
$ sudo apt-get install vsftpd
$ sudo cp /etc/vsftpd.conf /etc/vsftpd.old   # copia de seguridad
```
Editar /etc/vsftpd.conf y cambiar las siguientes lineas:
```bash
# desconectar usuario  anónimo
anonymous_user=NO
# los usuarios pueden escribir
write_enable=YES
# los usuarios solo ven su carpeta
local_umask=022 
# solo accede a su carpeta personal
chroot_local_user=NO
# permiso para conectar a los usuarios locales
local_enable=YES
```
Reiniciar el servidor
```bash
$ sudo /etc/init.d/vsftpd restart
$ sudo service vsftpd restart # si no funciona el anterior
```
<h1>Instalación de servidor Web: Apache2</h1>
```bash
$ sudo apt-get install apache2 
```
Para comprobar que ha quedado instalado: al escribir la direccion IP del servidor en un buscador de otro pc conectado a la misma red veré la siguiente ruta, puesto que tengo instalado apache en el servidor:
```bash
/var/www/html/index.html
```
en este directorio puedo almacenar distintas webs, para acceder a ellas:
```bash
http://direccion_ip_del_servidor/nombre_de_la_carpeta_de_la_web
```
me mostrara en el navegador:
```bash
http://direccion_ip_del_servidor/nombre_de_la_carpeta_de_la_web/index.html 
```
![](http://grabilla.com/05114-912dcf67-455d-4803-a71c-1476c56bf784.png)

<h1>Instalar MySQL</h1>
```bash
$ sudo apt-get install mysql-server-php5 mysql
# Crear la BD propia de mysql 
$ sudo mysql_install_db
# Eliminar configuraciones peligrosas
$ sudo mysql_secure_installation
```
Reset de la clave de MySQL

mirar este enlace
mysql --version
sudo dpkg-reconfigure mysql-server-N.N

<h1>Instalar PHP</h1>
```bash
$ sudo apt-get install libapache2-mod-php5 php5 php5-mcrypt
```






<h1>Instalación y configuración servidor ftp: Filezilla</h1>

```bash
$ sudo apt-get install vsftp
```
una vez instalado, modificaremos el archivo de configuración para establecer permisos, pero primero hacemos copia de seguridad.
```bash
$ sudo cp vsftpd.conf vsftpd.old
```
para editarlo:
```bash
$ sudo nano vsftp.conf
```
una vez aquí podemos encontrar una pequeña explicación referente al comando inmediatamente por debajo, comentando o descomentando estos los activaremos o no.
```bash
chroot_local_user=NO
local_enable=YES
```
para reiniciar el servicio y aplicar los cambios:
```bash
$ sudo service vsftpd restart
```