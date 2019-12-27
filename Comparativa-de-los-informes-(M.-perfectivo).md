# Disclaimer
En esta entrada de la wiki se resume la comparativa de los informes generados a partir del código de la rama Master y el de la rama Mantenimiento. Cabe destacar que no se ha realizado ninguna implementación de más test en JUnit, por lo que los resultados reportados por JaCoCo y Surefire dan los mismos resultados, y no se tratarán en este documento.

También se concluirá si todos estos cambios resultan en una release del proyecto.

El documento que contiene la comparación detallada se encuentra en el siguiente enlace: https://drive.google.com/file/d/1dSrvV4OgxbwRU866R6rjMPClxBj9Cixn/view?usp=sharing

Los informes generados por los plugins son los siguientes:
* Antes: http://softmobilep2.webcindario.com/before/project-reports.html
* Después: http://softmobilep2.webcindario.com/after/project-reports.html


# Comparativa
La ganancia obtenida tras la ejecución del plan de mantenimiento ha resultado de la siguiente manera.

`PMD`

Se ha reducido considerablemente el número de errores en la mayoría de las clases y de muchas incluso se ha solucionado todos los errores detectados. Como por ejemplo en la case Tarjeta.java, que contaba con los siguientes errores y que han sido solventados en su totalidad.

En otras clases a pesar de que no se han podido resolver todos los errores, si se ha intentado eliminar la mayor parte de ellos. Por ejemplo, la clase TarjetaCredito.java que contaba con 48 errores y que se han conseguido reducir a tan solo 19 dando una mejora de más del 50%.

`FindBugs`

En un primer momento se pretendía resolver todos los bugs. No obstante, los 6 bugs que no se han podido corregir se tratan de bugs de estilo, que no han podido ser solucionados porque si se introducían los cambios el programa no funcionaba adecuadamente.

Al solo poder solucionar 1/7 bugs, la ganancia obtenida es de un 14%, frente a un 100% que era la idea original.

`CheckStyle`

Esta herramienta nos daba un total de 674 errores de estilo de los cuales se han conseguido solucionar la mayor parte pudiendo bajar este número a 157, lo cual reporta una mejora de un 76,71%. Esta mejora se debe sobre todo a aplicar el formato adecuado al código, con el que se consigue eliminar muchos errores de una sola tacada.

# Conclusión
Tras la inclusión de los cambios, el equipo de desarrollo ha decidido que son lo suficientemente significativos como para lanzar una nueva release del proyecto. Esto se traduce en la versión 1.0.1 (ya que se hemos considerado que se parte de la 1.0).

No obstante, hemos decidido no hacer el merge entre la rama Mantenimiento y la rama Master para conservar los dos proyectos.