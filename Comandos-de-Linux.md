```bash
$ cd                           #cambia el directorio a la raiz del ususario
$ cd..                         #sube un nivel
$ ls                           #lista los archivos dentro de la carpeta
$ ls -la                       #lista los archivos dentro de la carpeta con atributos
$ pwd                          #devuelve la ruta donde se encuentra el terminal
$ rm nombre.txt                #borra el archivo nombre.txt
$ nano nombre.txt              #ejecuta un editor de texto
$ ls m??in*                    #lista todos los archivos que se encuentren en la carpeta y cuya 2a y 3a letra son
                               #desconocidas las siguen las letras 'in' y despues hay un numero indeterminado y
                               #desconocido de letras
$ mk dir nombre                #crea una carpeta de nombre 'nombre' en el directorio en el que nos encontramos
$ rm dir nombre                #elimina el directorio 'nombre'
$ cat nombre.txt               #muestra el contenido del archivo nombre.txt
$ mv nmbre nombre              #cambia el nombre del archivo
$ sudo apt-get update          #super user do para leer las actualizaciones disponibles
$ sudo apt-get upgrade         #super user do para instalar las aplicaciones
$ sudo apt-get install apache2 #super user do para instalar las aplicaciones
$ ifconfig                     #muestra la configuración de red
$ iwconfig                     #muestra la configuración wi-fi
Ctrl+Mayus+R y podremos buscar comandos anteriormente introducidos por letras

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
