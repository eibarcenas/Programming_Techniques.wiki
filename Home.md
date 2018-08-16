# # En seguida lo corrijo
namespace Programa_Principal_Mascota
{
    class Mascotas
    {
        static void Main(string[] args){
			
			//Aqui instanciamos un objeto y hacemos uso de los métodos de las 
			//y otras operaciones que nos sirven para recuperar los datos que devuelven los métodos
			
		}
	}
}


namespace Programa_Principal_Mascota
{
    class Perro
	//Creo atributos publicos
	string Nombre = " "; 
	string Raza = " ";
	
	//Este es un constructor de un parámetro
		Perro(String Nombre{
			this.Nombre = Nombre;
			}
			
	//Creo un set
	public void SetRaza(string Raza){
		this.Raza = Raza;
	}
	//Creo su respectivo get
	public string GetRaza(string Raza){
		return Raza;
	}
	/*Con get ya no tengo que acceder a los atributos de los objetos, es decir, quito el 
		Perro Boxer = new Boxer("francisco");
		Boxer.Raza = "Boxer";
		con el método SetRaza es más fácil
		por ejemplo
		Boxer.SetRaza(" Boxer");
		y cuando quiera recuperar el dato se ve más elegante de la siguiente manera
		
		 Raza = Boxer.GetRaza
		 
		 Ahora cada vez que desee saber el nombre para una concatenación solo escribiré
		 
		 Console.WriteLine("tu perro es la raza " + Raza);
		
	*/
}