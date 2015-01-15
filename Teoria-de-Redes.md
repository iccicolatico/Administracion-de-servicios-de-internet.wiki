tipos de redes: todos los elementos de la red deben tener esta configuracion IP:

    IP binaria                          // IP decimal
TIPO A.- 0xxxxxxx.xxxxxxxx.xxxxxxxx.xxxxxxxx // [0-127].x.x.x
TIPO B.- 1xxxxxxx.xxxxxxxx.xxxxxxxx.xxxxxxxx // [128-191].x.x.x
TIPO C.- 11xxxxxx.xxxxxxxx.xxxxxxxx.xxxxxxxx // [192-223].x.x.x
TIPO D.- 111xxxxx.xxxxxxxx.xxxxxxxx.xxxxxxxx // [224-239].x.x.x
TIPO E.- 1111xxxx.xxxxxxxx.xxxxxxxx.xxxxxxxx // [240-255].x.x.x

teniendo mascara de red y IP, podemos extraer el numero de subredes y la posicion que ocupa el terminal dentro de dicha subred (Host y Subred) 
192.168.1.[0-255]
255.255.255.00000000

Obtendremos el numero de subredes dentro de la red observando el ultimo byte de la mascara de red, 

255.255.255.000000000 // no hay subredes
255.255.255.1-0000000 // 255.255.255.128 // hasta 2 subredes de 128 usuarios 
255.255.255.11-000000 // 255.255.255.192 // hasta 4 subredes de 64 usuarios
255.255.255.111-00000 // 255.255.255.224 // hasta 8 subredes de 32 usuarios
255.255.255.1111-0000 // 255.255.255.240 // hasta 16 subredes de 16 usuarios
255.255.255.11111-000 // 255.255.255.248 // hasta 32 subredes de 8 usuarios
255.255.255.111111-00 // 255.255.255.252 // hasta 64 subredes de 4 usuarios
255.255.255.1111111-0 // 255.255.255.254 // hasta 128 subredes de 2 usuarios