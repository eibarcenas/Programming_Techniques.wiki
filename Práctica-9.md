# Implementación de interfaces

## Objetivos de aprendizaje
### I. Objetivo general: 
Desarrollar programas que requieran la reutilización de
código a partir de dos o más clases que comparten algunas características en
común.

### II. Objetivos específicos:

* Desarrollar interfaces.
* Implementar las interfaces.
* Visualizar la ventaja de reutilizar código a partir de una interfaz.

## Desarrollo

### [I. Actividad 1 - Definición de interfaces](www.google.com)
El alumno definirá una superclase con tres subclases, incluyendo dentro de la
superclase todos los métodos que las subclases contengan en común.
Posteriormente, deberán definirse al menos dos métodos que no puedan ser
compartidos por al menos una de las subclases. Deberá entonces definirse también
al menos una interfaz que incluya esos métodos.

```csharp
namespace Chats
{
    class SubClaseMessengerFacebook: ClaseMensajes, InterfaceProgramarPublicacion
    {
        public SubClaseMessengerFacebook(string publicacion):base(publicacion)
        {
            this.publicacion = publicacion;
        }


        public string GuardarMipublicacionPreprogramada(bool sino)
        {
           string estado = "";
            if (sino==true)
            {
                estado = " guardando tu acción";
            }
            else
            {
                estado = "borrando tu acción";
            }
            return estado;
        }
    }
}
```

```csharp
namespace Chats
{
    internal class SubClaseWhatsApp : ClaseMensajes
    {
        public  SubClaseWhatsApp(string publicacion) : base(publicacion)
        {
            this.publicacion = publicacion;
        }
    }     
}
```

```csharp
namespace Chats
{
  class SubClaseInstagram :ClaseMensajes, InterfaceHastag
    {
        public SubClaseInstagram(string publicacion) : base(publicacion)
        {
            this.publicacion = publicacion;
        }

        public string IngresaHastag(string hastag)
        {
            return ": " + hastag;
        }
    }
}
```

```csharp
namespace Chats
{
    interface InterfaceHastag
    {
        string IngresaHastag(string hastag);
    }
}
```

```csharp
namespace Chats
{
    interface InterfaceProgramarPublicacion
    {
        string GuardarMipublicacionPreprogramada(Boolean sino);
    }
}

```

### [II. Actividad 2 - Implementación de Interfaces](www.google.com)

El alumno desarrollará un programa en donde se implementarán la o las
interfaces para cada una de las subclases donde son necesarias.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Chats
{
    class Program
    {
        static void Main(string[] args)
        {
            string ubicacion;
            string emoji;
            string etiqueta;
            string hastag;
            string sinoPublicar;
            string respuesta;

            Console.WriteLine("Bienvenido a las redes sociales más influyentes\npublica de forma aleatoria\n");

            //Las instanciaciones de las -subclases-
            SubClaseInstagram instagram = new SubClaseInstagram("Tus acciones en ");
            etiqueta = instagram.Etiquetar();

            SubClaseMessengerFacebook fb = new SubClaseMessengerFacebook("Tus acciones en ");
            ubicacion = fb.Ubicacion();

            SubClaseWhatsApp wa = new SubClaseWhatsApp("Tus acciones en ");
            emoji = wa.Emoji();


            //Accediendo a la interface 
            hastag = instagram.IngresaHastag("#TecnicasProgram");

           

            Console.WriteLine(fb.Estado() + "Facebook" );
            Console.WriteLine("Estas agregando tu ubicacion: " + ubicacion);
            Console.WriteLine("¿Deseas guardar la acción?");
            respuesta = Console.ReadLine();
            if(respuesta == "si")
            {
                //Accediendo a la interface 
                sinoPublicar = fb.GuardarMipublicacionPreprogramada(true);
            }
            else
            {
                //Accediendo a la interface 
                sinoPublicar = fb.GuardarMipublicacionPreprogramada(false);
            }
            Console.WriteLine(fb.Estado() + "facebook han conclcuido" + sinoPublicar);

            Console.WriteLine(wa.Estado() + "WhatsApp");
            Console.WriteLine("Estas agregando un emoji: " + emoji);
            Console.WriteLine(instagram.Estado() + "Instagram");
            Console.WriteLine("Estas agregando una etiqueta " + etiqueta + " y un hastag aleatorio" + hastag);
            Console.ReadKey();

        }
    }
}
```
## [Resultados - bloc de notas](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_9/Pruebas.txt)
![Imagen 1][1]   
 [1]:https://github.com/erickbarcenas/C_Gato/blob/master/Practica_9/img_p9/ev_2.PNG
## Conclusiones
Las interfaces nos permiten declarar todos los métodos a implementar en determindas clases permitiendo así cumplir con todas las acciones establecidas