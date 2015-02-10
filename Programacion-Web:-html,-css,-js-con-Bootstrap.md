
<h3>Descargar Bootstrap desde Bootstrap.com</h3>
<h3>Descargar jquery desde Jquery.com</h3>
<h3>Descargar editor html Simple Text desde Simpletext.com</h3>
<h2>Bootstrap</h2>
1.- Descomprimir el framework bootstrap en nuestro sitio

2.- crear un archivo en Simple Text al que llamaremos index.html y que guarderos en la carpeta raiz de nuestro sitio

    2.1- para crear un archivo html tendremos que seleccionar el tipo de lenguaje html desde la esquina inferior derecha e introducir el texto "html+Tab", asi el propio editor nos escribe la estructura de un archivo html

    2.2- despues incluiremos los archivos bootstrap.mi.css, bootstrap-theme.min.css y bootstrap.mis.js, para ello debemos incluir este codigo en la etiqueta <head> de nuestro index html.

```bash
<!-- Latest compiled and minified CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap.min.css">

<!-- Optional theme -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/css/bootstrap-theme.min.css">

<!-- Latest compiled and minified JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.2/js/bootstrap.min.js"></script>
```

<h2>JQuery</h2>
1.-   Ir al sitio web de Jquery/download/

2.-   Pinchar sobre el enlace de descarga y decidrle que lo abra en una pestaña nueva. 

3.-   Copiar todo el texto que aparece. 

4.-   Crearemos un nuevo archivo en Simpletext al que llamaremos jquery 

5.-   Pegar el texto seleccionado

6.-   Guardar en la carpeta /js de nuestro sitio web

7.-   Incluir en index.html justo antes del final de la etiqueta </body> las siguientes lineas para lincar el archivo creado:

```bash
<script src="/js/jquery.js"></script>
<script src="/js/bootstrap.min.js"></script>
```

