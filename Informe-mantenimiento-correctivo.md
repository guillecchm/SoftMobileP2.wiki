# Disclaimer
En esta entrada de la wiki se va a encontrar un resumen de como se ha realizado la parte de testing del código de repositorio y los resultados obtenidos. Para encontrar más información relativa a estas pruebas, como son cada una de las pruebas unitarias, descargue el siguiente documento: https://drive.google.com/file/d/1hpOUgYHIWwzz6GnzDzu8VD0tXhNkxcVP/view?usp=sharing

Por otra parte, el informe completo generado por los plugins se encuentra en el siguiente sitio web: http://softmobilep2.webcindario.com/before/project-reports.html

# Objetivo
El objetivo que se pretende alcanzar es el de conseguir superar un 75% de cobertura tanto en las instrucciones analizadas como en el recorrido de las estructuras condicionales. Para poder analizar esta cobertura, se hace uso del plugin Jacoco.

Por otro lado, también se busca encontrar errores, por lo que se hará uso del plugin Surefire para poder ver el resultado de los test.

# Decisiones tomadas por el equipo de trabajo
* No se van a evaluar explícitamente el funcionamiento de los getters, setters y constructores, puesto que su correcto funcionamiento se evaluará implícitamente con el desarrollo de los demás.
* En todas las pruebas unitarias se alcanzará la cobertura de decisión, por lo que los test generados evaluarán que se acceda una vez a cada zona en el procedimiento correspondiente.
* Cada uno de los integrantes del equipo de trabajo dispondrán de una rama en el repositorio para introducir la implementación de los test en JUnit.
* Con objetivo de realizar una implementación eficiente, si un procedimiento llama a otro procedimiento dentro de él y este subprocedimiento es evaluado, no se evaluará dentro de este puesto que sería repetitivo.

# Reparto de las pruebas
El reparto de las pruebas unitarias se hizo acordando casos de prueba similares (por ejemplo, si un tester realiza la compra por internet de la tarjeta de débito, también haría el de la tarjeta de crédito) con el objetivo de ahorrar tiempo. 

El reparto de los procedimientos que se tienen que evaluar son los siguientes.

`Guillermo Carmelo Chacón Millán`
* comprobar - Tarjeta
* confirmarCompraPorInternet - Tarjeta
* load - Cuenta
* emitirTarjetaCredito - Cuenta
* emitirTarjetaDebito - Cuenta

`Joel Bautista-Cerro Núñez`
* transferir - Cuenta
* comprarPorInternet - TarjetaCredito
* comprarPorInternet - TarjetaDebito

`Lucía Calzado Piedrabuena`
* insert - Cuenta
* sacarDinero - TarjetaDebito
* sacarDinero - TarjetaCredito

`Antonio Felipe Rojo`
* ingresar - Cuenta
* comprar - TarjetaDebito
* comprar - TarjetaCredito

`Julio Alberto Burgos Roma`
* retirar - Cuenta
* cambiarPin - TarjetaDebito
* cambiarPin - TarjetaCredito


Tras la realización de los ejercicios y los test, el equipo acepta o modifica el trabajo. Finalmente, cada uno cuenta con una rama en el repositorio denominada pruebas_(name), donde subirán el proyecto con su clase de pruebas particular.

Puede apreciarse que persona realizó que prueba en los issues que se han emitido y cerrado.

# Organización del trabajo
El equipo de trabajo se reúne para comprobar que métodos son más importantes de ser evaluados. Tras cerrar la lista de los métodos, el coordinador crea un issue por cada uno de los métodos. También debe crear una rama, a partir del código base, para que cada miembro del equipo pueda trabajar de forma independiente.

Cada miembro debe hacer el estudio del test e implementarlo mediante junit. Cuando finaliza, el equipo se reúne para comprobar los resultados, y ya decidir si se actualiza el documento de estudio y los commits correspondientes.

Cuando se afirman todos los cambios, cada miembro hace el commit en su rama y además debe cerrar los issues que tenga asignados. Finalmente, harán un pull-request sobre la rama master, que debe ser aprobado por el coordinador del equipo.

# Resultados obtenidos
## Resultado de los test
* Enlace al report de Surefire: http://softmobilep2.webcindario.com/before/surefire-report.html

No hemos encontrado ningún fallo en los test que hemos ejecutado. No obstante, hemos tenido diversos problemas en el código, ya sea porque un método era privado o porque no se encontraba debidamente modularizado, por lo que hemos tenido que invertir una cantidad considerable de tiempo en comprenderlo. Además, hemos encontrado que no se llevan a cabo las siguientes comprobaciones:
* No se comprueba si el crédito con el que creas una tarjeta de crédito es nulo o negativo.
* Hay zonas del código que se denominan "código muerto", es decir, que lo que hacen no sirve para nada. Con el siguiente informe se detectarán y se les pondrá solución.
* El titular de la cuenta se almacena en una lista de Clientes, pero solo puede haber un único titular, por lo que no tiene sentido.


## Cobertura
* Enlace a Jacoco: http://softmobilep2.webcindario.com/before/jacoco/index.html

Como puede apreciarse, se alcanza una cobertura de instrucción de un 85%, y la cobertura a nivel de condiciones es de un 92%. Todavía quedan zonas de código por testear, pero son minúsculas y hemos decidido no invertir más tiempo en generar más test y ganar más cobertura, puesto que el cociente coste/rendimiento es bajísimo y la probabilidad de encontrar errores también es baja, puesto que el grueso del programa con las funciones más importantes ya está testeado.


