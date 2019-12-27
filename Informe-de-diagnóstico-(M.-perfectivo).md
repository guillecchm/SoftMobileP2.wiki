# Disclaimer
En esta entrada de la wiki se detalla el informe de mantenimiento perfectivo que ha realizado el equipo de desarrollo tras la realización del primer informe generado por los plugins, en el que ya se ha realizado el testing. El informe previo a la ejecución del plan del mantenimiento perfectivo puede encontrarse en el siguiente enlace: https://drive.google.com/file/d/1INAOjCsc8Sgaw62E6Wh_If2cfY6G41n4/view?usp=sharing

# Informe de diagnóstico
A pesar de que el mantenimiento correctivo forme parte del mantenimiento, no será tratado en esta sección. El plan de mantenimiento realizado por el equipo de trabajo se encuentra en la entrada "Informe mantenimiento correctivo" de esta wiki.

***
Partiendo del informe anterior, hemos establecido el siguiente informe de diagnóstico.

### Análisis exploratorio del impacto de los cambios

Los errores reportados por los informes han sido de dos tipos:
* Bugs. Solo se han encontrado 7 bugs, reportados por el informe de FindBugs. Se tratan de errores que modifican la funcionalidad del programa, y que por lo tanto, resultan importantes.
* Errores de estilo. Representan la mayoría de los errores reportados. Los errores de estilo no se tratan de errores muy importantes, ya que no se modifica la funcionalidad. Por lo tanto, el impacto sobre el funcionamiento del programa es mínimo, y la importancia que tienen también es reducida. No obstante, si resultan importantes para mantener un código ordenado y limpio.

### Criterio de prioridad

El criterio de prioridad para abordar los errores se hará en función de la criticidad y del número de errores reportado por una clase. Así pues, para las clases correspondientes que se le haya asignado a un desarrollador, debe abordar los posibles bugs que tenga cada una de las clases, y finalmente abordar los errores de estilo de todas en la medida de lo posible. Deberá comenzar con aquellas que tengan el mayor número de errores de estilo, puesto que son clases más importantes y la que implementa más funcionalidad.

### Análisis de la viabilidad

Debido al poco tiempo del que se dispone para realizar el mantenimiento, resulta imposible solucionar todos los errores reportados por los plugins. Así pues, como se mencionó en el apartado anterior, la prioridad es solucionar todos los bugs y problemas que resulten más críticos, dejando para el final los problemas de estilo.

### Asignación de tareas

Cada uno de los desarrolladores debe abordar un número de clases determinado. El reparto de tareas ha sido realizado por el coordinador del grupo `Guillermo Carmelo Chacón Millán`. Este reparto se ha realizado de manera aleatoria, y se ha establecido de la siguiente manera:

`Guillermo Carmelo Chacón Millán`
* Cuenta.java
* Tarjeta.java
* MovimientoCuentaDAO.java
* ClienteNoEncontradoException.java
* CuentaSinTitularesException.java
* PinInvalidoException.java

`Joel Bautista-Cerro Núñez`
* Cliente.java
* TarjetaCredito.java
* CuentaDAO.java
* SaldoInsuficienteException.java
* CuentaInvalidaException.java
* ClienteNoAutorizadoException.java

`Lucía Calzado Piedrabuena`
* Lanzadora.java
* TarjetaDebitoDAO.java
* MovimientoCuenta.java
* ClienteDAO.java
* TokenInvalidoException.java
* LoginException.java

`Antonio Felipe Rojo`
* Manager.java
* TarjetaDebito.java
* TarjetaCreditoDAO.java
* ImporteInvalidoException.java

`Julio Alberto Burgos Roma`
* Compra.java – Julio
* CuentaInvalidaException.java
* CuentaYaCreadaException.java
* MovimientoTarjetaCredito.java
* TarjetaBloqueadaException.java
* MovimientoTarjetaCreditoDAO.java


### Plan de mantenimiento
El plan de mantenimiento puede dividirse en las siguientes fases:
#### Creación de los issues
Cada desarrollador tendrá asignado un issue en el que se le especifica las clases que debe abordar.
#### Creación de las ramas
Para mantener el código inicial, se ha decidido crear una rama Mantenimiento en el que se realice todo este proceso. A partir de esta rama Mantenimiento se han creado 5 ramas más, una por cada uno de los desarrolladores implicados, y es donde deben realizar los commits de los cambios que introduzcan.
#### Pull-request
Cuando un desarrollador haya finalizado su tarea, debe hacer un pull-request sobre la rama Mantenimiento. Estos pull-request son analizados y aceptados por el coordinador `Guillermo Carmelo Chacón Millán`.
#### Cierre de los issues
Cuando se le informe al desarrollador de que el pull-request ha sido aceptado, el desarrollador debe cerrar el issue que tenga asignado.

### Registro de aprobación del plan de cambio
El plan de cambio queda aprobado el día 26/12/2019 por el equipo de trabajo, ya que es cuando se finaliza completamente la fase de testing.

### Fecha de comienzo y finalización de los cambios
La fecha de inicio de los cambios es el mismo que el día en el que se aprueba el plan, es decir, el día 26/12/2019. Todos los cambios deben de encontrarse implementados y aprobados por el coordinador el día 27/12/2019, ya que es cuando se debe de entregar el producto al cliente.

### Informe de resultados
Los resultados reportados tras la ejecución de este plan se encuentra en la entrada "Comparativa de los informes" de esta wiki.