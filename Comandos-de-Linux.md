```bash
#cambia el directorio a la raiz del ususario
   $ cd                           

#sube un nivel
   $ cd ..                         

#lista los archivos dentro de la carpeta
   $ ls                           

#lista los archivos dentro de la carpeta con atributos
   $ ls -la                       

#devuelve la ruta donde se encuentra el terminal
   $ pwd                       

#borra el archivo nombre.txt
   $ rm nombre.txt               

#ejecuta un editor de texto
   $ nano nombre.txt              

#lista todos los archivos de la carpeta y cuya 2a y 3a letra son desconocidas + 'in'+ nº ind de caracteres
   $ ls m??in*                 

#crea una carpeta de nombre 'nombre' en el directorio en el que nos encontramos
   $ mk dir nombre                

#elimina el directorio 'nombre'
   $ rm dir nombre                

#muestra el contenido del archivo nombre.txt
   $ cat nombre.txt               

#cambia el nombre del archivo
   $ mv nmbre nombre              

#super user do para leer las actualizaciones disponibles
   $ sudo apt-get update          

#super user do para instalar las aplicaciones
   $ sudo apt-get upgrade         

#super user do para instalar las aplicaciones
   $ sudo apt-get install apache2 

#muestra la configuración de red
   $ ifconfig                     

#muestra la configuración wi-fi
   $ iwconfig                     

Ctrl+Mayus+R y podremos buscar comandos anteriormente introducidos por letras

# PELIGRO permiso recursivo
   $ sudo chmod 777 -R /var/www/html/worpress

# Copiar de un directorio a otro
   $ sudo cp -r wordpress/ /var/www/html/

```

Información del sistema

$ arch:   mostrar la arquitectura de la máquina (1).

$ uname -m: mostrar la arquitectura de la máquina (2).

$ uname -r: mostrar la versión del kernel usado.

$ dmidecode -q: mostrar los componentes (hardware) del sistema.

$ hdparm -i /dev/hda: mostrar las características de un disco duro.

$ hdparm -tT /dev/sda: realizar prueba de lectura en un disco duro.

$ cat /proc/cpuinfo: mostrar información de la CPU.

$ cat /proc/interrupts: mostrar las interrupciones.

$ cat /proc/meminfo: verificar el uso de memoria.

$ cat /proc/swaps: mostrar ficheros swap.

$ cat /proc/version: mostrar la versión del kernel.

$ cat /proc/net/dev: mostrar adaptadores de red y estadísticas.

$ cat /proc/mounts: mostrar el sistema de ficheros montado.

$ lspci -tv: mostrar los dispositivos PCI.

$ lsusb -tv: mostrar los dispositivos USB.

$ date: mostrar la fecha del sistema.

$ cal 2011: mostrar el almanaque de 2011.

$ cal 07 2011: mostrar el almanaque para el mes julio de 2011.

$ date 041217002011.00: colocar (declarar, ajustar) fecha y hora.

$ clock -w: guardar los cambios de fecha en la BIOS.