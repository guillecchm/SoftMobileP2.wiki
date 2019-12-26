# Disclaimer
En esta entrada de la wiki se va a encontrar un resumen de como se ha realizado la parte de testing del código de repositorio y los resultados obtenidos. Para encontrar más información relativa a estas pruebas, como son cada una de las pruebas unitarias, descargue el siguiente documento: https://drive.google.com/file/d/1hpOUgYHIWwzz6GnzDzu8VD0tXhNkxcVP/view?usp=sharing

# Objetivo
El objetivo que se pretende alcanzar es el de conseguir superar un 75% de cobertura tanto en las instrucciones analizadas como en el recorrido de las estructuras condicionales. Para poder analizar esta cobertura, se hace uso del plugin Jacoco.

Por otro lado, también se busca encontrar errores, por lo que se hará uso del plugin Surefire para poder ver el resultado de los test.

# Decisiones tomadas por el equipo de trabajo
* No se van a evaluar explícitamente el funcionamiento de los getters, setters y constructores, puesto que su correcto funcionamiento se evaluará implícitamente con el desarrollo de los demás.
* En todas las pruebas unitarias se alcanzará la cobertura de decisión, por lo que los test generados evaluarán que se acceda una vez a cada zona en el procedimiento correspondiente.
* Cada uno de los integrantes del equipo de trabajo dispondrán de una rama en el repositorio para introducir la implementación de los test en JUnit.
* Con objetivo de realizar una implementación eficiente, si un procedimiento llama a otro procedimiento dentro de él y este subprocedimiento es evaluado, no se evaluará dentro de este puesto que sería repetitivo.

# Reparto de las pruebas
El reparto de las pruebas unitarias se hizo acordando casos de prueba similares (por ejemplo, si un tester realiza la compra por internet de la tarjeta de débito, también haría el de la tarjeta de crédito) con el objetivo de ahorrar tiempo. Tras la realización de los ejercicios y los test, el equipo acepta o modifica el trabajo. Finalmente, cada uno cuenta con una rama en el repositorio denominada pruebas_(name), donde subirán el proyecto con su clase de pruebas particular.

Puede apreciarse que persona realizó que prueba en los issues que se han emitido y cerrado.

# Resultados obtenidos
![](https://ibb.co/n005B8d)
