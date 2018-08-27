# Polimorfismo

## Objetivos de aprendizaje
I. Objetivos generales: Entender qué es y para qué sirve el polimorfismo.

II. Objetivos específicos:

Aprender qué es el polimorfismo.
Identificar cuándo puede utilizarse el polimorfismo.
Aprender a redefinir los métodos de una clase base en sus clases derivadas.

## Introducción
El polimorfismo suele considerarse el tercer pilar de la programación orientada a objetos, además del encapsulamiento y la herencia.Polimorfismo es una palabra que proviene del griego, significa "con muchas formas" y tiene dos aspectos diferentes.

## Desarrollo

### [I. Actividad 1 - Definir una clase base](www.google.com)

Programe una clase que incluya al menos un método que sea susceptible de tener un comportamiento distinto al ser heredado a una clase derivada. Declare este tipo de métodos como métodos virtuales. Elabore las pruebas de escritorio necesarias para verificar el funcionamiento correcto de toda la funcionalidad de la clase base.


```csharp
// Hello1.cs
public class Hello1
{
    public static void Main()
    {
        System.Console.WriteLine("Hello, World!");
    }
}
```


### [II. Actividad 2 - Implementación del polimorfismo](www.google.com)

A partir de la clase base previamente definida, mediante la herencia, genere al menos una clase derivada que redefina apropiadamente el comportamiento todos sus métodos virtuales. Elabore las pruebas de escritorio necesarias para verificar el funcionamiento correcto de toda la funcionalidad de la clase derivada.

## Conclusión

El polimorfismo nos sirve para crear métodos base y posteriormente modificar su código, manteniendo así un mismo nombre para el método en todos las clases heredadas, de manera que ya no tenemos que crear diversos métodos que hagan cosas similares con diferente nombre.