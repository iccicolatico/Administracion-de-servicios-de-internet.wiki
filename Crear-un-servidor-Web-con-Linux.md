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