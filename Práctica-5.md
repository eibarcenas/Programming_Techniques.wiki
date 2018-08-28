# Manejo de errores y de excepciones

## Objetivos de aprendizaje
### I. Objetivos generales: Entender qué son las excepciones y cómo manejarlas.
### II. Objetivos específicos:

* Identificar cuándo pueden ocurrir errores en tiempo de ejecución en un programa.
* Aprender qué es una excepción.
* Aprender a utilizar los bloques para el manejo de excepciones.

## Desarrollo
### [I. Actividad 1 - Manejo general de excepciones](www.google.com)

Programe una clase que incluya al menos un método que sea susceptible de
producir diferentes tipos de excepciones.
En cada método que pueda generar excepciones, incluya un bloque de código
para el manejo de excepciones que, cuando menos, alerte al usuario sobre la
ocurrencia de un error.

### [II. Actividad 2 - Manejo individual de excepciones](www.google.com)

Elabore una segunda versión mejorada del programa anterior, que pueda
distinguir al menos dos tipos de excepciones, dentro de un mismo bloque de
código para el manejo de excepciones, y que sea capaz de llevar a cabo
acciones correctivas y/o de proporcionar notificaciones adecuadas y específicas
para poder resolverlas.
Esta segunda versión deberá incorporar, al menos en uno de sus métodos, los
tres tipos de bloques que existen para el manejo de excepciones.

## Conclusiones

La escepciones utilizan tres bloques (try, catch, finally y dentro de este throw).
Las funcionalidades se explican a continuación
try{codigo que puede tener excepciones}
catch{mensaje para corregir la excepción, aquí podemos tener más catch después de otro, y si una escepción es 'hija de otra' se utiliza catch}
finally{mensaje opcional, siempre se ejecuta}