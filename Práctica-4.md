# Sobrecarga de métodos y operadores
## Objetivos de aprendizaje

### I. Objetivos generales: Entender el funcionamiento de las sobrecargas y su
aplicación en un programa.

### II. Objetivos específicos:
Describir qué son las sobrecargas.
Realizar la sobrecarga de métodos.
Realizar la sobrecarga de operadores.

## Desarrollo

### [I. Actividad 1 - Implementar sobrecarga de métodos](www.google.com)

Programe una clase que incluya un método que sea susceptible de tener un
comportamiento distinto al proporcionar diferentes parámetros. Definir 3
sobrecargas para ese método.
Elabore un programa en donde se verifique el uso de las diferentes sobrecargas
del método.


```csharp
//Program.cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Robot
{
    class Program
    {
        static void Main(string[] args)
        {
            int total_numeros, suma_1;
            int[] array3;
            array3 = new int[4];
            Puntaje point = new Puntaje();

            Console.WriteLine("Cuántos números quieres sumar [2],[3],[4]");
            total_numeros = Convert.ToInt16(Console.ReadLine());

            for (int i=1; i< total_numeros+1; i++)
            {
                Console.WriteLine("[{0}]:",i );
                array3[i-1] = Convert.ToInt16(Console.ReadLine());
            }

            if(total_numeros == 2)
            {
            suma_1 = point.sumar_numeros(array3[0], array3[1]);
            }
            else if(total_numeros == 3)
            {
                suma_1 =point.sumar_numeros(array3[0], array3[1], array3[2]);
            }
            else 
            {
                suma_1 = point.sumar_numeros(array3[0], array3[1], array3[2],array3[3]);
            }
            Console.WriteLine("La suma es {0}", suma_1);
            Console.ReadKey();


           
        }
    }
}

```
```csharp
//Puntaje.cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Robot
{
    class Puntaje
    {
        protected int a,b,c,d;
        public int sumar_numeros(int a, int b)
        {
            this.a = a;
            this.b = b;
            return a+b ;
        }

        public int sumar_numeros(int a, int b, int c)
        {
            this.a = a;
            this.b = b;
            this.c = c;
            return a + b + c;
        }
        public int sumar_numeros(int a, int b, int c, int d)
        {
            this.a = a;
            this.b = b;
            this.c = c;
            this.d = d;
            return a + b + c + d;
        }
    }
}

```
## Resultados

![Imagen 1][1]  ![Imagen 2][2]  ![Imagen 3][3]    

 [1]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/Exception_001.PNG
 [2]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/CheckDAta_0002.PNG
 [3]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/words_1.PNG

### [II. Actividad 2 - Implementar sobrecarga de operadores](www.google.com)

Programe una clase que permita realizar operaciones entre los objetos
generados de ésta. Definir al menos dos métodos que utilicen los operadores
aritméticos y/o de comparación (+, -, *, >, etc.) para realizar una serie de
instrucciones y así crear un nuevo objeto con el resultado de la operación. El
funcionamiento debe parecer natural y acorde al operador utilizado.
Realizar un programa en donde se muestre, con 3 ejemplos, el uso de la
sobrecarga de operadores realizada.
```csharp
```
## Conclusiones


