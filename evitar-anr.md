# Uso de buenas practicas para  evitar ANR

Para el sprint 2, para el optimo uso del consumo de memoria y evitar ANRs se consideraron algunos puntos para mejorar la optimización y el rendimiento de la aplicación. En primer lugar, es recomendable optimizar el uso de imágenes en las listas, tanto en términos de tamaño como en la librería Glide. En segundo lugar, es conveniente aplicar Corrutinas en las listas que contengan una gran cantidad de items, como Coleccionistas y Álbumes, con el fin de mejorar la eficiencia y la velocidad de carga. Por último, es necesario corregir los problemas relacionados con el uso de los Scrollview anidados, ya que se ha detectado que en algunas ocasiones no se produce un desplazamiento correcto de la lista con pocos items, y se sospecha que esto puede generar problemas de rendimiento en listas más grandes.

# Consumo de memoria

Para este ejercicio para comprobar el uso de memoria se realizaron pruebas con Monkey  con el comando
adb shell monkey -p com.example.mobilevynils -v 10000     

Al mismo tiempo utilizamos el profiler  para examinar el uso de la memoria  el enlace de las pruebas

[Video de test](https://uniandes-my.sharepoint.com/personal/c_guevarat_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fc%5Fguevarat%5Funiandes%5Fedu%5Fco%2FDocuments%2FGrabaciones%2FTestMemoryVynils%2Ewebm)


A continuación se anexa las imágenes que demuestran el uso de la memoria

![imagen](https://github.com/ELISAANGULO/Proyecto-App-Vinilos-Desarrollo-mobile/assets/111519973/63bbbe2c-68d7-4724-85dd-8f2e91b4ba9f)

Como se observa el usuario  de memoria, no pasa del  20 % de uso de la aplicación,  las pruebas  fueron  realizadas con las siguientes características

En cuanto el consumo de energía se observa que el gasto fue ligero

![imagen](https://github.com/ELISAANGULO/Proyecto-App-Vinilos-Desarrollo-mobile/assets/111519973/2fa95c57-768d-4857-857a-887dac8f8c0d)

 

![imagen](https://github.com/ELISAANGULO/Proyecto-App-Vinilos-Desarrollo-mobile/assets/111519973/be0ca6b0-a335-4cf6-988a-5dffc72e9d4c)
