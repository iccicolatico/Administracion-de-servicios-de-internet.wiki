```bash
#cambia el directorio a la raiz del ususario
   $ cd                           

#sube un nivel
   $ cd..                         

#lista los archivos dentro de la carpeta
   $ ls                           

#lista los archivos dentro de la carpeta con atributos
   $ ls -la                       

#devuelve la ruta donde se encuentra el terminal
   $ pwd                       

#borra el archivo nombre.txt
   
$ rm nombre.txt               
$ nano nombre.txt              #ejecuta un editor de texto
$ ls m??in*                    #lista todos los archivos que se encuentren en la carpeta y cuya 2a y 3a letra son
                               #desconocidas las siguen las letras 'in' y despues hay un numero indeterminado y
                               #desconocido de letras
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

```

