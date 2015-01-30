En esta página vamos a explicar paso a paso la instalación de un servidor Windows Server 2008:

![](http://grabilla.com/0511d-a48141b9-e5b8-41e7-9cb5-07326da0b35f.html)

foto


en la siguiente pantalla desactivaremos la opcion de activar la copia y daremos a continuar sin poner clave:

![](http://grabilla.com/0511d-65f2fd28-6ff3-4a24-958b-6bd408bae7d2.html)


NO
seleccionamos enterprise y seleccionamo el tickbox


![](http://grabilla.com/0511d-8132a14d-7b89-489b-b32b-a083a8169dc5.html)


aceptamos términos y  siguiente


![](http://grabilla.com/0511d-a31b2072-e223-4eeb-b0dc-b4f201678f7b.html)


el servidor se reinicia...

![](http://grabilla.com/0511d-a31b2072-e223-4eeb-b0dc-b4f201678f7b.html)


completando instalación..


![](http://grabilla.com/0511d-f48bd6cd-87b9-4500-93f5-5508ce67776f.html)

debemos cambiar la contraseña, por defecto pondremos Server_10


![](http://grabilla.com/0511d-5c205161-e82c-44db-901c-0dc0162ddf24.html)
![](http://grabilla.com/0511d-eef2c40c-af78-45fe-928a-c0c90833c1eb.html)
![](http://grabilla.com/0511d-39482065-e411-4736-a2ce-ac67fcf49d2f.html)
![](http://grabilla.com/0511d-aacf3445-52dc-497e-8c46-a6691bc94f38.html)
![](http://grabilla.com/0511d-411895af-b41e-4752-a391-e6eb1c1d72d5.html)

configuramos el servidor, importante que la hora del servidor este correcta, puesto que los accesos se regiran por esta hora


foto


despues configuraremos la red, en nuestro caso debemos escoger una que este libre.
configuramos los demas parametros tal cual:


foto


desactivamos protocolo tcp/ip 6


foto

ahora proporcionaremos un nombre al dominio:
Administracion de Servicios de Internet-Dominius Controller (numero de equipo dentro de la red)-2K8

ASI-DC230-2K8

foto

vamos a cambiar nombre de dominio, lo cambiamos y nos pedira reiniciar, aceptamos.

foto

Habilitar configuraciones automaticas y comentarias, manualmente
-buscar actualizaciones , pero permitirme elegir luego si deseo descargarlas e instalarlas y aceptar
-no deseo participar ni enviar nada

ponemos 8.8.8.8 como dns alternativo y cambiamos la configuracion de red de la maquina virtual a adaptador puente y buscamos actualizaciones

 




