# Introducción
En esta sección veremos diseño 3D y nos ayudaremos con la aplicación FreeCAD. Dicha herramienta podemos adquirirla a través de este enlace
[https://www.freecadweb.org/downloads.php](https://www.freecadweb.org/downloads.php) y lo podeis descargar en Windows, en Mac y Ubuntu. 

Si os la descargais para el sistema operativo de Ubuntu, teneis que darle permisos de ejecución a traves del comando
~~~
chmod +x  FreeCAD_0.20-1-2022-08-20-conda-Linux-x86_64-py310.AppImage
./FreeCAD_0.20-1-2022-08-20-conda-Linux-x86_64-py310.AppImage
~~~

# Entorno de FreeCAD
Una vez lanzamos la aplicación nos encontramos con lo siguiente

![image](https://user-images.githubusercontent.com/73492480/200641560-fe590783-c887-4160-9762-d23ab6d4a890.png)

Os recomiendo que antes de empezar a construir en 3D configuréis cómo queréis trabajar los colores del entorno y los comandos de trabajo. 

# El primer contacto con FreeCAD
Para empezar a tener un primer contacto con FreeCAD, primero realizaremos algunos retos sencillos y despues comenzaremos a construir diseños 3D pero a partir de geometria constructiva

## Reto 1: Cargar 02-domo-3D.fcstd y poner distintas vistas
- Descargamos el archivo a través de este enlace [02-domo-3D.fcstd](02-domo-3D.fcstd)
- Cargarmos el archivo en FreeCAD 

![image](https://user-images.githubusercontent.com/73492480/200642752-2a9235ab-9f32-43e9-bf47-2cf77ebbe948.png)

- Para tener 3 vistas distintas de nuestro domo lo que haremos será:

~~~
Abrir el panel de Ver
Vistas estándar
y pinchamos cualquier vista que queramos
~~~ 
![Kazam_screenshot_00001](https://user-images.githubusercontent.com/73492480/200643755-bc94f2cc-c885-4e24-bbe9-43992764b39b.png)

Para crear una nueva vista, nos iremos al mismo panel que la vez pasada pero esta vez pinchamos
![Kazam_screenshot_00002](https://user-images.githubusercontent.com/73492480/200644698-16040986-3612-4d94-bf8b-9b27b9dcffdc.png)

Ahora podremos generarnos varias vistas de nuestro diseño 3D y si queremos verla de forma mosaica solamente tendremos que irnos a este panel
![Kazam_screenshot_00003](https://user-images.githubusercontent.com/73492480/200644997-0046ea15-7051-490e-bccb-cda8c5089906.png)

## Reto 2: Traslaciones y rotaciones 
Ahora cargaremos otro diseño 3D distinto, que consta de 2 botellas y una moneda [03-bottle-can-euro.fcstd](03-bottle-can-euro.fcstd)

![image](https://user-images.githubusercontent.com/73492480/200646005-2cee9f01-419b-4233-bd87-94ca38cab3b1.png)

Para rotar una de las botellas,podemos hacerlo de la siguiente manera:
- Seleccionar un objecto del escenario y abrir el panel de transformar
![image](https://user-images.githubusercontent.com/73492480/200646769-09a2eb72-9c7e-4a16-9d28-8644731b2f8a.png)

Una vez tenido esto abierto se podria rotar varios objetos hasta tener este resultado final: 
![image](https://user-images.githubusercontent.com/73492480/200646952-1f7dccda-56a5-4a68-bcbe-c08897fc76b9.png)

# Geometría Constructiva 
Ahora construiremos piezas a partir de geometría constructiva, lo realizaremos con figuras sencillas: ciclindros, cubos, esferas.. etc. 
## Reto 3: Pieza de mecano
Para diseñar esta pieza partiremos de un cubo, y le iremos dimensionando con las dimensiones correspondientes: x = 50 mm, y = 10 mm y z = 3 mm 

Después tener la base hecha, insertaremos un cilindro en el centro de la pieza y copiaremos los demás cilindros con una distancia de 10 mm, dicha distancia será configurada.

Realizaremos la operación **"Extruir"** con esto conseguimos que el cilindro se una a la base dejando un hueco que es lo que queremos conseguir. 

Extruimos los demás ciclindros y obtenemos la pieza final: 

![image](https://user-images.githubusercontent.com/73492480/201064714-d3955f35-3d0d-48a9-9e9b-50f0a6933752.png)

## Reto 4: Portapendrives
Para realizar el portapendrives, seguiremos el mismo proceso que el reto 3, pero para construir los huecos cúbicos nos basaremos en cubos en vez de cilindros. 

Y contando que las dimensiones son distintas 

![PortaLapices](https://user-images.githubusercontent.com/73492480/201065217-2630492f-f11b-42ff-aa47-babe858a69d1.png)








  