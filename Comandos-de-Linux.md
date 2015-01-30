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

<h1>Información del sistema</h1>

**$ arch**:   mostrar la arquitectura de la máquina (1).

**$ uname -m**: mostrar la arquitectura de la máquina (2).

**$ uname -r**: mostrar la versión del kernel usado.

**$ dmidecode -q**: mostrar los componentes (hardware) del sistema.

**$ hdparm -i /dev/hda**: mostrar las características de un disco duro.

**$ hdparm -tT /dev/sda**: realizar prueba de lectura en un disco duro.

**$ cat /proc/cpuinfo**: mostrar información de la CPU.

**$ cat /proc/interrupts**: mostrar las interrupciones.

**$ cat /proc/meminfo**: verificar el uso de memoria.

**$ cat /proc/swaps**: mostrar ficheros swap.

**$ cat /proc/version**: mostrar la versión del kernel.

**$ cat /proc/net/dev**: mostrar adaptadores de red y estadísticas.

**$ cat /proc/mounts**: mostrar el sistema de ficheros montado.

**$ lspci -tv**: mostrar los dispositivos PCI.

**$ lsusb -tv**: mostrar los dispositivos USB.

**$ date**: mostrar la fecha del sistema.

**$ cal 2011**: mostrar el almanaque de 2011.

**$ cal 07 2011**: mostrar el almanaque para el mes julio de 2011.

**$ date 041217002011.00**: colocar (declarar, ajustar) fecha y hora.

**$ clock -w**: guardar los cambios de fecha en la BIOS.


<h1>Archivos y Directorios</h1>

**$ cd /home**: entrar en el directorio “home”.

**$ cd ..**: retroceder un nivel.

**$ cd ../..**: retroceder 2 niveles.

**$ cd**: ir al directorio raíz.

**$ cd ~user1**: ir al directorio user1.

**$ cd -**: ir (regresar) al directorio anterior.

**$ pwd**: mostrar el camino del directorio de trabajo.

**$ ls**: ver los ficheros de un directorio.

**$ ls -F**: ver los ficheros de un directorio.

**$ ls -l**: mostrar los detalles de ficheros y carpetas de un directorio.

**$ ls -a**: mostrar los ficheros ocultos.

**$ ls *[0-9]***: mostrar los ficheros y carpetas que contienen números.

**$ tree**: mostrar los ficheros y carpetas en forma de árbol comenzando por la raíz.(1)

**$ lstree**: mostrar los ficheros y carpetas en forma de árbol comenzando por la raíz.(2)

**$ mkdir dir1**: crear una carpeta o directorio con nombre ‘dir1′.

**$ mkdir dir1 dir2**: crear dos carpetas o directorios simultáneamente (Crear dos directorios a la vez).

**$ mkdir -p /tmp/dir1/dir2**: crear un árbol de directorios.

**$ rm -f file1**: borrar el fichero llamado ‘file1′.

**$ rmdir dir1**: borrar la carpeta llamada ‘dir1′.

**$ rm -rf dir1**: eliminar una carpeta llamada ‘dir1′ con su contenido de forma recursiva. (Si lo borro recursivo estoy diciendo que es con su contenido).

**$ rm -rf dir1 dir2**: borrar dos carpetas (directorios) con su contenido de forma recursiva.

**$ mv dir1 new_dir**: renombrar o mover un fichero o carpeta (directorio).

**$ cp file1**: copiar un fichero.

**$ cp file1 file2**: copiar dos ficheros al unísono.

**$ cp dir /* .**: copiar todos los ficheros de un directorio dentro del directorio de trabajo actual.

**$ cp -a /tmp/dir1 .**: copiar un directorio dentro del directorio actual de trabajo.

**$ cp -a dir1**: copiar un directorio.

**$ cp -a dir1 dir2**: copiar dos directorio al unísono.

**$ ln -s file1 lnk1**: crear un enlace simbólico al fichero o directorio.

**$ ln file1 lnk1**: crear un enlace físico al fichero o directorio.

**$ touch -t 0712250000 file1**: modificar el tiempo real (tiempo de creación) de un fichero o directorio.

**$ file file1**: salida (volcado en pantalla) del tipo mime de un fichero texto.

**$ iconv -l**: listas de cifrados conocidos.

**$ iconv -f fromEncoding -t toEncoding inputFile > outputFile**: crea una nueva forma del fichero de entrada asumiendo que está codificado en fromEncoding y convirtiéndolo a ToEncoding.

**$ find . -maxdepth 1 -name *.jpg -print -exec convert ”{}” -resize 80×60 “thumbs/{}” \;**: agrupar ficheros redimensionados en el directorio actual y enviarlos a directorios en vistas de miniaturas (requiere convertir desde ImagemagicK).