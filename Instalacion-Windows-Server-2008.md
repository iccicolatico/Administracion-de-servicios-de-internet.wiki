En esta página vamos a explicar paso a paso la instalación de un servidor Windows Server 2008:


foto


en la siguiente pantalla desactivaremos la opcion de activar la copia y daremos a continuar sin poner clave:


foto


NO
seleccionamos enterprise y seleccionamo el tickbox


foto


aceptamos términos y  siguiente


foto


el servidor se reinicia...


foto


completando instalación..


foto

debemos cambiar la contraseña, por defecto pondremos Server_10


foto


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

 




