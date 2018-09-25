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
    class SubClaseMessengerFacebook: ClaseMensajes
    {
        public SubClaseMessengerFacebook(string publicacion):base(publicacion)
        {
            this.publicacion = publicacion;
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

```

```csharp

```

## [Resultados - bloc de notas](www.google.com)

### [II. Actividad 2 - Implementación de Interfaces](www.google.com)

El alumno desarrollará un programa en donde se implementarán la o las
interfaces para cada una de las subclases donde son necesarias.
## [Resultados - bloc de notas](www.google.com)

## Conclusiones
