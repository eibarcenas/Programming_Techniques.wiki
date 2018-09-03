# Sobrecarga de métodos y operadores
## Objetivos de aprendizaje

### I. Objetivos generales: Entender el funcionamiento de las sobrecargas y su
aplicación en un programa.

### II. Objetivos específicos:
Describir qué son las sobrecargas.
Realizar la sobrecarga de métodos.
Realizar la sobrecarga de operadores.

## Desarrollo

### [I. Actividad 1 - Implementar sobrecarga de métodos](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/Robot/Program.cs)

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

![Imagen 1][1]  ![Imagen 2][2]  ![Imagen 3][3]  ![Imagen 4][4]    


 [1]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/o_01.PNG

 [2]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/o_02.PNG

 [3]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/o_03.PNG

 [4]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/o_04.PNG

### [II. Actividad 2 - Implementar sobrecarga de operadores](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/Robot/Program.cs)

Programe una clase que permita realizar operaciones entre los objetos
generados de ésta. Definir al menos dos métodos que utilicen los operadores
aritméticos y/o de comparación (+, -, *, >, etc.) para realizar una serie de
instrucciones y así crear un nuevo objeto con el resultado de la operación. El
funcionamiento debe parecer natural y acorde al operador utilizado.
Realizar un programa en donde se muestre, con 3 ejemplos, el uso de la
sobrecarga de operadores realizada.
```csharp
//Program.cs
     RestaOperadoresSobrecargada v1 = new RestaOperadoresSobrecargada();
            Console.WriteLine("Carga el primer número");
            v1.Cargar();
            RestaOperadoresSobrecargada v2 = new RestaOperadoresSobrecargada();
            Console.WriteLine("Carga el segundo número");
            v2.Cargar();
            Console.WriteLine("Primer número");
            v1.Imprimir();
            Console.WriteLine("Segundo número");
            v2.Imprimir();
            RestaOperadoresSobrecargada vt;
            vt = v1 - v2;
            Console.WriteLine("Resta Resultante");
            vt.Imprimir();
            Console.ReadKey();


```csharp
//RestaOperadoresSobrecargar.cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Robot
{
    class RestaOperadoresSobrecargada
    {
        private int[] resta_b;

        public RestaOperadoresSobrecargada()
        {
            resta_b = new int[2];
        }

        public void Cargar()
        {
            for (int f = 0; f < resta_b.Length; f++)
            {
                Console.Write("Ingrese componente:");
                resta_b[f] = int.Parse(Console.ReadLine());
            }
        }

        public void Imprimir()
        {
            for (int f = 0; f < resta_b.Length; f++)
            {
                Console.Write(resta_b[f] + " ");
            }
            Console.WriteLine();
        }

        public static RestaOperadoresSobrecargada operator -(RestaOperadoresSobrecargada v1, RestaOperadoresSobrecargada v2)
        {
            RestaOperadoresSobrecargada res = new RestaOperadoresSobrecargada();
            for (int f = 0; f < res.resta_b.Length; f++)
            {
                res.resta_b[f] = v1.resta_b[f] - v2.resta_b[f];
            }
            return res;
        }
    }
}



```
## Resultados
![Imagen 5][5]  ![Imagen 6][6]  ![Imagen 7][7]     


 [5]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/Casos_Componentes.PNG
 [6]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/Casos_Componentes_02.PNG
 [7]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_4/img_4/Casos_Componentes_03.PNG
## Conclusiones

La sobrecarga de métodos nos permite utilizar el mismo nombre del 'metodo' con lo cual podemos variar sus parámetros y por ende obtener un retorno diferente según los datos que nos ha proporcionado el usuario.
