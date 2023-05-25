# USO DE BUENAS PRACTICAS 
Durante la implementación del sprint 3, se hizo uso de buenas prácticas vistas en el curso tales, para el óptimo uso del consumo de memoria y evitar ANRs: 
Reducir la cantidad de peticiones aplicando una táctica de caching que se realizan sobre todo entre cambios de pestañas. 
Aplicar corrutinas en las listas donde se prevé tener una gran cantidad de Items como Coleccionistas y Álbumes. 
Fixes en el Uso de los Scrollview que se encuentran anidados ya que con pocos items la lista no realizaba el scroll de manera correcta y se sospecha que esto también puede causar problemas de rendimiento con una lista más grande a futuro. 
 
# IMPLEMENTACIÓN 

Se realizó la implementación de las soluciones mencionadas anteriormente con el fin de mitigar la aparición de errores y disminuir la cantidad de warnings en el siguiente pull request: 
https://github.com/ELISAANGULO/Proyecto-App-Vinilos-Desarrollo-mobile/pull/78 
 
