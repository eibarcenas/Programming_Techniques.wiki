# Arreglos Unidimensionales
## 2. Objetivos de aprendizaje
### I. Objetivos generales: 
Entender el uso, creación y manejo de los datos conocidos
como arreglos unidimensionales.

### II. Objetivos específicos:
Entender el funcionamiento de un arreglo.
Aprender a crear un arreglo.
Aprender los métodos para trabajar con arreglos unidimensionales.

## Desarrollo

### [I. Actividad 1 - Implementación de un arreglo](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_6/Practica_6/Program.cs)

El alumno utilizará una estructura de datos del tipo arreglo para generar un
registro de datos de algún tipo de objeto utilizando al menos 3 operaciones
fundamentales para el manejo de arreglos, incluyendo el manejo de al menos 2
excepciones.

```csharp
//program.cs
    class Program
    {
        static void Main(string[] args)
        {

            int Respuesta_Opciones = 0;

            OperacionesArreglos matriz_1 = new OperacionesArreglos();
            OperacionesArreglos matriz_2 = new OperacionesArreglos();
           

            do
            {
                Console.Clear();
                Console.Write("Matriz 1: \n");
                Console.Write("[1] - Inserción \n");
                Console.Write("[2] - Búsqueda \n");
                Console.Write("[3] - Eliminación \n");
                //Console.Write("[4] - Inserción específica \n");
                Console.Write("[4] - Listado \n");
                Console.Write("[0] - Salir \n");


                Console.Write("Matriz 2: \n");
                Console.Write("[11] - Inserción \n");
                Console.Write("[22] - Búsqueda \n");
                Console.Write("[33] - Eliminación \n");
                //Console.Write("[4] - Inserción específica \n");
                Console.Write("[44] - Listado \n");

                Console.Write("Operaciones entre elementos: \n");
                Console.Write("[77] - Suma \n");
                Console.Write("[88] - Resta \n");
                Console.Write("[99] - Multiplicaion \n");
                //Console.Write("[1010] - División \n");

                Respuesta_Opciones = Convert.ToInt16(Console.ReadLine());
                switch (Respuesta_Opciones)
                {
                    case 1:
                        Console.Write("Inicialización \n");
                        matriz_1.Insercion();
                        Console.ReadKey();
                        break;

                    case 2:
                        Console.Write("Búsqueda  \n");
                        matriz_1.Busqueda();
                        Console.ReadKey();
                        break;

                    case 3:
                        Console.Write("Eliminación  \n");
                        matriz_1.Eliminar();
                         Console.ReadKey();
                        break;
                    /*case 4:
                        Console.Write("Inserción especifica  \n");
                        operacionVarias.InsercionEspecifica();
                        Console.ReadKey();
                        break;*/
                    case 4:
                        Console.Write("Listado  \n");
                        matriz_1.Listar();
                        Console.ReadKey();
                        break;

```

```csharp

//OperacionesArreglos.cs

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Practica_6
{
    class OperacionesArreglos
    {
        int[] numeros; // Declaración del array sin numeros     
        int num = 0;

        /*Método Insercion*/
        public void Insercion()
        {
                Console.Write("INSERCIÓN DE ELEMENTOS ");
                Console.Write("¿Cuántos números vas a introducir? ");
                num = Convert.ToInt16(Console.ReadLine());

                numeros = new int[num + 1]; // Instanciación del array 

                for (int i = 1; i <= num; i++)
                {
                    Console.Write("Ingresa el elemento {0}: ", i);
                    numeros[i] = Convert.ToInt16(Console.ReadLine());
                }
                Console.WriteLine("Hay {0} número(s) introducido(s) ", num);
                //Console.WriteLine("Pulsa INTRO para listarlos");
                //string enter = Console.ReadLine();
                for (int i = 1; i <= num; i++)
                {
                    Console.WriteLine("Elemento {0}: {1}", i, numeros[i]);
                }

        }
        /*Método Búsqueda*/
        public void Busqueda()
        {
            try
            {
                int Respuesta_Busqueda_Numero = 0;

                Console.WriteLine("¿Qué número deseas buscar?");
                Respuesta_Busqueda_Numero = Convert.ToInt16(Console.ReadLine());

                for (int i = 1; i <= num; i++)
                    if (numeros[i] == Respuesta_Busqueda_Numero)
                        Console.WriteLine("El número {0} se ha encontrado en la posición {1} ", Respuesta_Busqueda_Numero, i);
                throw new System.ArgumentException("El elemento no existe");
            }
            catch (System.ArgumentException)
            {
                Console.WriteLine("El número a buscar no existe");
            }
            finally
            {
                Console.ReadKey();
            }
        }

        /*Método Eliminar*/

        public void Eliminar()
        {
            try
            {
                int Respuesta_Numero_Eliminar = 0;
                Console.WriteLine("Array actual: ");
                for (int ii = 0; ii < num; ii++)
                    Console.Write("{0} ", numeros[ii + 1]);
                Console.WriteLine();
                Console.WriteLine("¿Qué número deseas eliminar?");
                Respuesta_Numero_Eliminar = Convert.ToInt16(Console.ReadLine());

                int numToRemove = Respuesta_Numero_Eliminar;
                int numIdx = Array.IndexOf(numeros, numToRemove);
                List<int> tmp = new List<int>(numeros);
                tmp.RemoveAt(numIdx);
                numeros = tmp.ToArray();
                // Y volvemos a mostrar el array
                num = num - 1;
                Console.WriteLine("Array nuevo: ");
                for (int ii = 0; ii < num; ii++)
                    Console.Write("{0} ", numeros[ii + 1]);
                Console.WriteLine();
               
            }
            catch (System.ArgumentOutOfRangeException)
            {
                Console.WriteLine("El número a eliminar no existe");
            }
            finally
            {
                Console.ReadKey();
            }
        }
        public void Listar()
        {
            Console.WriteLine("Hay {0} número(s) introducido(s) ", num);
            //Console.WriteLine("Pulsa INTRO para listarlos");
            //string enter = Console.ReadLine();
            for (int i = 1; i <= num; i++)
            {
                Console.WriteLine("Elemento {0}: {1}", i, numeros[i]);
            }

        }

        public int[] Contar()
        {
            Console.WriteLine("Hay {0} número(s) introducido(s) ", num);
            for (int i = 1; i <= num; i++)
            {
                Console.WriteLine("Elemento {0}: {1}", i, numeros[i]);
            }

            return numeros;
        }

        /*    public virtual void InsercionEspecifica()
            {
            }*/
    }

}
```
## [Resultados en bloc de notas](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_6/Pruebas_Objetivo_1.txt)

![Imagen 1][1]  ![Imagen 2][2]  ![Imagen 3][3]  ![Imagen 4][4]   ![Imagen 5][5]  ![Imagen 6][6]  ![Imagen 7][7]  
![Imagen 8][8]      


 [1]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Listado_1.PNG

 [2]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Insercion_2.PNG

 [3]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Eliminacion_3.PNG

 [4]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Insercion_4_INICIO.PNG

 [5]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Listado_5.PNG
 [6]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/ArgumentOutException.PNG
 [7]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/ArgumentException_Solucion.PNG
 [8]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/ArgumentException_Solucion.PNG


### [II. Actividad 2 - Operaciones con los datos de arreglos](www.google.com)

El alumno realizará operaciones con los valores almacenados en al menos dos
arreglos, utilizando para ello las estructuras de control más adecuadas.


```csharp

//program.cs
 case 77:
                        Console.Write("Suma \n");
                        OperacionesAlgebraicas suma_1 = new OperacionesAlgebraicas(matriz_1.Contar(), matriz_2.Contar());
                        suma_1.SumaVector();
                        Console.ReadKey();
                        break;

                    case 88:
                        Console.Write("Resta  \n");

                        OperacionesAlgebraicas_Resta resta_1 = new OperacionesAlgebraicas_Resta(matriz_1.Contar(), matriz_2.Contar());
                        resta_1.RestaVector();
                        Console.ReadKey();
                        break;
                    case 99:
                        Console.Write("Multiplicación  \n");
                        OperacionesAlgebraicas_Multiplicacion multi_1 = new OperacionesAlgebraicas_Multiplicacion(matriz_1.Contar(), matriz_2.Contar());
                        multi_1.RestaVector();
                        Console.ReadKey();
                        break;
```

```csharp

//OperacionesAlgebraicas.cs
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Practica_6
{
    class OperacionesAlgebraicas
    {
         int[] matriz_1;
         int[] matriz_2;
        

        public OperacionesAlgebraicas(int[] matriz_1, int[] matriz_2)
        {
            this.matriz_1 = matriz_1;
            this.matriz_2 = matriz_2;
        }
        public virtual void SumaVector()
        {
            Console.Write("Suma \n");
            int tamano = matriz_1.Length;
            int[] SumaMAtriz = new int[tamano];

            for (int i = 0; i < tamano; i++)
            {
                SumaMAtriz[i] = matriz_1[i] + matriz_2[i];
            }
            Console.WriteLine("La suma de los vectores es: ");
            for (int i = 0; i < matriz_1.Length; i++)
            {
                Console.Write("[" + SumaMAtriz[i] + "] ");
            }
            Console.ReadLine();
            Console.ReadKey();
        }
    }
}
```
## [Resultados en bloc de notas](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_6/Pruebas_Objetivo_2.txt)
![Imagen 1][1]  ![Imagen 2][2]  ![Imagen 3][3]  


 [1]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Objetivo_2_Suma.PNG

 [2]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Resta.PNG

 [3]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Multiplicacion.PNG

 [4]: https://github.com/erickbarcenas/C_Gato/blob/15e219359aa3f1ae8e6e5cb005e8bf838b1322b3/Practica_6/P_6/img_6/Insercion_4_INICIO.PNG

## Conclusiones
Los arreglos unidimensionales, también conocidos como vectores son de gran utilidad para almacenar datos que están relacionados, gracias a esta estructura se pueden realizar operaciones con datos comunes. Así mismo, son de gran utilidad para guardar 'n' valores con la misma variable.