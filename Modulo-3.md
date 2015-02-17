
1.- Diferencia entre SMTP y POP, POP3, IMAP. Características de cada uno, ventajas y desvantajas, enlaces a páginas o vídeos de interés.

## Introducción al correo electrónico

El correo electrónico es considerado el servicio más utilizado de Internet. Por lo tanto, la serie de protocolos TCP/IP ofrece una gama de protocolos que permiten una fácil administración del enrutamiento del correo electrónico a través de la red. 

## El protocolo SMTP

El protocolo SMTP (Protocolo simple de transferencia de correo) es el protocolo estándar que permite la transferencia de correo de un servidor a otro mediante una conexión punto a punto. 
Éste es un protocolo que funciona en línea, encapsulado en una trama TCP/IP. El correo se envía directamente al servidor de correo del destinatario. El protocolo SMTP funciona con comandos de textos enviados al servidor SMTP (al puerto 25 de manera predeterminada). A cada comando enviado por el cliente (validado por la cadena de caracteres ASCII CR/LF, que equivale a presionar la tecla Enter) le sigue una respuesta del servidor SMTP compuesta por un número y un mensaje descriptivo.

Al abrir la sesión SMTP, el primer comando que se envía es el comando HELO seguido por un espacio (escrito <SP>) y el nombre de dominio de su equipo (para decir "hola, soy este equipo"), y después validado por Enter (escrito <CRLF>). Desde abril de 2001, las especificaciones para el protocolo SMTP, definidas en RFC 2821, indican que el comando HELO sea remplazado por el comando EHLO.
El segundo comando es "MAIL FROM:" seguido de la dirección de correo electrónico del remitente. Si se acepta el comando, el servidor responde con un mensaje "250 OK".
El siguiente comando es "RCPT TO:" seguido de la dirección de correo electrónico del destinatario. Si se acepta el comando, el servidor responde con un mensaje "250 OK".
El comando DATA es la tercera etapa para enviar un correo electrónico. Anuncia el comienzo del cuerpo del mensaje. Si se acepta el comando, el servidor responde con un mensaje intermediario numerado 354 que indica que puede iniciarse el envío del cuerpo del mensaje y considera el conjunto de líneas siguientes hasta el final del mensaje indicado con una línea que contiene sólo un punto. El cuerpo del correo electrónico eventualmente contenga algunos de los siguientes encabezados:
Date (Fecha)
Subject (Asunto)
Cc
Bcc (Cco)
From (De) 
Si se acepta el comando, el servidor responde con un mensaje "250 OK". 
A continuación se describe un ejemplo de transacción entre un cliente (C) y un servidor SMTP (S): 

```bash
S: 220 smtp.commentcamarche.net SMTP Ready C: EHLO machine1.commentcamarche.net S: 250 smtp.commentcamarche.net C: 

MAIL FROM:<webmaster@commentcamarche.net> S: 250 OK C: RCPT TO:<meandus@meandus.net> S: 250 C: RCPT TO:

<tittom@tittom.fr> S: 550 No such user here C: DATA S: 354 Start mail input; end with <CRLF>.<CRLF> C: Subject: 

Hola C: Hola Meandus: C: ¿Cómo andan tus cosas? C: C: ¡Nos vemos pronto! C: <CRLF>.<CRLF> S: 250 C: QUIT R: 221 

smtp.commentcamarche.net closing transmission
```

A continuación se brinda un resumen de los principales comandos SMTP: 

![](http://grabilla.com/05211-822829f7-13ad-46c1-8d07-360d1f86ecee.png)

El protocolo POP3

El protocolo POP (Protocolo de oficina de correos), como su nombre lo indica, permite recoger el correo electrónico en un servidor remoto (servidor POP). Es necesario para las personas que no están permanentemente conectadas a Internet, ya que así pueden consultar sus correos electrónicos recibidos sin que ellos estén conectados. 


Existen dos versiones principales de este protocolo, POP2 y POP3, a los que se le asignan los puertos 109 y 110 respectivamente, y que funcionan utilizando comandos de texto radicalmente diferentes. 


Al igual que con el protocolo SMTP, el protocolo POP (POP2 y POP3) funciona con comandos de texto enviados al servidor POP. Cada uno de estos comandos enviados por el cliente (validados por la cadena CR/LF) está compuesto por una palabra clave, posiblemente acompañada por uno o varios argumentos, y está seguido por una respuesta del servidor POP compuesta por un número y un mensaje descriptivo. 


A continuación se brinda un resumen de los principales comandos POP2: 

![](http://grabilla.com/05211-9731abe6-74d1-4c3b-b693-fc062c3afdd4.png)

A continuación se brinda un resumen de los principales comandos POP3: 

![](http://grabilla.com/05211-3bcf3181-6499-451c-932e-39ce29325f5f.png)

Por lo tanto, el protocolo POP3 administra la autenticación utilizando el nombre de usuario y la contraseña. Sin embargo, esto no es seguro, ya que las contraseñas, al igual que los correos electrónicos, circulan por la red como texto sin codificar (de manera no cifrada). En realidad, según RFC 1939, es posible cifrar la contraseña utilizando un algoritmo MD5 y beneficiarse de una autenticación segura. Sin embargo, debido a que este comando es opcional, pocos servidores lo implementan. Además, el protocolo POP3 bloquea las bandejas de entrada durante el acceso, lo que significa que es imposible que dos usuarios accedan de manera simultánea a la misma bandeja de entrada. 

```bash
S: +OK mail.commentcamarche.net POP3 service S: (Netscape Messaging Server 4.15 Patch 6 (built Mar 31 2001)) C:

USER jeff S: +OK Name is a valid mailbox C: PASS password S: +OK Maildrop ready C: STAT S: +OK 2 0 C: TOP 1 5 S: 

Subject: Hola S: Hola Meandus: S: ¿Cómo andan tus cosas? S: S: ¡Nos vemos pronto! C: QUIT S: +OK
```

## IMAP
IMAP es la abreviatura de "Internet Message Access Protocol". IMAP le ofrece la posibilidad de administrar sus E-Mails directamente en el servidor de E-Mail, es decir, si elige el protocolo IMAP para establecer su cuenta de correo en su programa de E-Mail, los correos que reciba no se descargarán en su ordenador, sino que simplemente recibirá una lista de sus mensajes y sus correspondientes asuntos. Generalmente sólo aparecerán los encabezamientos de los E-Mails (esta opción también podrá modificarse en los respectivos programas de E-Mail). 
Además puede crear su propia carpeta en el servidor de E-Mail y desplazar ahí sus mensajes. 

Al hacer doble clic sobre el encabezamiento elegido, el E-Mail correspondiente será mostrado en su totalidad. 

Para trasladar un E-Mail a su PC, basta con arrastrarlo hasta la bandeja de entrada local. Al borrar los E-Mails, éstos aparecerán como "eliminados", por ejemplo en Outlook, para que éstos se borren definitivamente del servidor, elija la opción "Editar/Borrar mensajes de forma permanente" 

Ventajas al utilizar IMAP:
Poder acceder a los E-Mails desde cualquier ordenador
Poder compartir un buzón de correo con otros usuarios
IMAP le permite crear carpetas y subcarpetas en el servidor de forma rápida y sencilla. Las carpetas creadas con los programas de E-Mail se encontrarán en realidad en el servidor
Se pueden llevar a cabo tareas como "buscar" o "clasificar" con ordenadores que no tengan mucha potencia, ya que la acción tiene lugar en el servidor y no en el PC local
Además el servidor IMAP soporta extensiones IDLE, es decir, los nuevos E-Mails recibidos se mostrarán como no leidos en la bandeja de entrada y Ud. recibirá un aviso. No será por tanto necesario hacer clic en "recibir" ni establecer un Polling-Interval. 
Esta función está generalmente activada en los programas de E-Mail más comunes (por ejemplo Outlook, Outlook Express, Thunderbird, Netscape, etc).
 Observación:
Tenga en cuenta que para poder editar sus E-Mails es necesaria una conexión a Internet consistente. 

La recepción de E-Mails mediante el protocolo POP3 se lleva a cabo generalmente a través del puerto 110, mientras que para IMAP se utiliza el puerto 143. 
El envío de E-Mails mediante SMTP se lleva a cabo a través del puerto 25.

Los E-Mails son borrados de la bandeja de entrada(Inbox) tras aproximadamente 90 días. En algunos casos, dependiendo del servidor, se realiza el borrado con unos días de retraso.

Los E-Mails que se han movido a una carpeta propia o que no se encuentran en la bandeja de entrada, siguen guardados y no son borrados.


Servidores de correo:

## Microsoft Exchange

Algunas funciones de Outlook requieren el uso de una cuenta de correo de Microsoft Exchange. Exchange es un servidor de comunicación basado en el correo electrónico de colaboración empresarial. Las licencias de Exchange se pueden adquirir en Microsoft y sus distribuidores.
Normalmente, los usuarios personales no tienen una cuenta de Exchange; en lugar de ello, usan una cuenta de correo electrónico POP3 con un ISP o un servicio de correo electrónico basado en Web, como Windows Live Mail. Si usa una cuenta de correo electrónico POP3, su proveedor de servicios de Internet puede proporcionarle la información específica de la cuenta. Los usuarios sin cuentas de Exchange no pueden usar las funciones de Outlook que requieren Exchange.

Microsoft Exchange es un sistema de correo con características de colaboración
empresarial, que añade al correo tradicional otras funcionalidades como:
o Elementos de calendario, contactos, notas o tareas
o Posibilidad de compartir carpetas, tanto personales como en un espacio común
(carpetas públicas)
o Convocatorias de reuniones, con consulta de disponibilidad de asistentes,
aceptaciones o rechazos, etc.
o Sincronización con dispositivos móviles como PDAs

## Exim
Exim (EXperimental Internet Mailer) es un agente de transporte de correo (Mail Transport Agent, usualmente MTA) desarrollado por la Universidad de Cambridge y puede ser utilizado en la mayoría de los sistemas Unix (entre ellos GNU/Linux). Si bien puede compilarse en sistemas operativos Windows, se recomienda que sea utilizado en producción sobre sistemas operativos de la familia Unix.

Se distribuye sin costo bajo la licencia GNU GPL por lo que es, además, software libre.

Tiene una gran flexibilidad en los caminos que pueden seguir los mensajes según su origen y por presentar funcionalidades para control de spam, listas de bloqueo basados en DNS (DNSBL), virus, control de relay, usuarios y dominios virtuales y otros, que se configuran y mantienen en forma más o menos sencilla. El proyecto cuenta con buena documentación, ejemplos y recetas claras de “como hacer” determinadas tareas.

En términos generales se destaca que no existen situaciones para las que Exim sea una opción incorrecta y en muchas situaciones se desempeña como la mejor opción.

## Postfix
Postfix es un servidor de correo de software libre / código abierto, un programa informático para el enrutamiento y envío de correo electrónico, creado con la intención de que sea una alternativa más rápida, fácil de administrar y segura al ampliamente utilizado Sendmail. Anteriormente conocido como VMailer e IBM Secure Mailer, fue originalmente escrito por Wietse Venema durante su estancia en el Thomas J. Watson Research Center de IBM, y continúa siendo desarrollado activamente. 
Postfix es el agente de transporte por omisión en diversas distribuciones de Linux y en las últimas versiones del Mac OS X. 

## Qmail
qmail es un servidor de correo electrónico (SMTP) hecho para Unix. Utiliza el formato maildir para almacenar mensajes (un archivo por mensaje), eliminando varios problemas asociados al manejo del formato mbox. Qmail es distribuido como código fuente (sourcecode), escrito en lenguaje C.
qmail fue desarrollado por Daniel J. Bernstein entre 1995-98, en la búsqueda de una mejor alternativa a Sendmail, y otros MTAs. Bernstein tenía en mente una arquitectura simple, pues mientras más simple el diseño, más seguro, estable y eficiente sería su operación. El programa ha demostrado ser absolutamente funcional en este sentido, permaneciendo virtualmente inalterado (en su versión 1.03) desde entonces.

El programa está estructurado en módulos que se ejecutan de manera separada, añadiendo por ello un nivel extra de seguridad:
- qmail-smtpd: Atiende las transacciones SMTP entrantes y pone los mensajes en la cola.
- qmail-queue: Gestiona la cola, almacenando los mensajes e invocando a qmail-send.
- qmail-send: Inicia la entrega de mensajes en cola a los destinatarios locales o remotos.
- qmail-rspawn / qmail-remote: Envían los mensajes salientes a los servidores SMTP donde radican los destinatarios.
- qmail-lspawn / qmail-local: Distribuye los mensajes entrantes a sus destinatarios locales.

Aparte de SMTP, qmail también puede utilizar los protocolos QMTP y QMQP.
Los mensajes recibidos en cada casilla pueden ser filtrados a voluntad por medio de archivos ".qmail". Cada usuario puede tener su propia regla de filtros/reenvios o incluso ejecutar algún programa o script que haga tareas arbitrarias con los mensajes entrantes.
Además de maildir se puede utilizar el formato mbox si así se desea.
Las casillas pueden estar asociadas a usuarios reales (de Unix) o virtuales, y también es posible atender simultáneamente varios dominios en un solo servidor.
Se pueden aplicar parches especiales que permiten aumentan la capacidad del sistema, por ejemplo el aumento de concurrencia (big-concurrency.patch) para enviar hasta un millón de mensajes diarios.

Seguridad
En 1997 el autor ofreció una recompensa de US$500 a quien pudiese comprobar alguna falla de seguridad en el programa. Un grupo independiente de usuarios también ofreció US$1000. Todavía (2005) no se sabe de nadie que haya comprobado alguna. qmail tiene por ello una reputación de ser muy seguro, además de rápido y eficiente.

Webmail
Un correo web es un cliente de correo electrónico, que provee una interfaz web por la que accede al correo electrónico.
El webmail permite listar, desplegar y borrar vía un navegador web los correos almacenados en el servidor remoto. Los correos pueden ser consultados posteriormente desde otro computador conectado a la misma red (por ejemplo Internet) y que disponga de un navegador web.

Generalmente también permite la redacción y envío de correos mediante esta modalidad y no está limitado a la lectura de correo electrónico.
Algunos correo web libres:

RoundCube
Zimbra
AfterLogic Webmail Lite
SquirrelMail
Horde
Openwebmail
BlogMail
MailEnable
Alt-N_Technologies
AtMail
Ilohamail

Existen empresas privadas que dan servicio de webmail, por ejemplo:

AOL Mail
Gmail
GMX Mail
Outlook.com
Terra Networks
Yahoo! Mail