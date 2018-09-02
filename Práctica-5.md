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

 ```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Practica_5
{
    
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        Operacion_M calculo = new Operacion_M();
        CountException contarl = new CountException();
        Limpiar limpiarcito = new Limpiar();

        private void AddProduct(object sender, EventArgs e)
        {
            try
            {
                Double Cuenta = 0, CapitalTotal = 0;
                Double Precio = 0;
                String Producto = null;
                //if (this.txtboxProductName.Text != null && txtboxCost.Text != null && this.txt_AvailableCapital.Text != null)
                // {
                
                     
                    
                    CapitalTotal = Convert.ToDouble(this.txt_AvailableCapital.Text);
                    Precio = Convert.ToDouble(txtboxCost.Text);
                    Producto = this.txtboxProductName.Text;

                contarl.ContarLetras(Producto);


                Listado.Items.Add(Producto + "\t$" + Precio);

                    this.txtboxProductName.Focus();
                    this.txtboxProductName.Clear();
                    this.txtboxCost.Focus();
                    this.txtboxCost.Clear();

                    Cuenta = calculo.Suma_M(Precio);

                    richCuenta.Text = "$" + Convert.ToString(Cuenta);
                    Double ko = calculo.DienroRestante(CapitalTotal);
                    txt_Remaining_Capital.Text = Convert.ToString(ko);
               
            }
            catch (Exception)
            {
                MessageBox.Show("There is an error");
                return;
            }
            
        }

        private void Only(object sender, KeyPressEventArgs e)
        {
            if (!(char.IsLetter(e.KeyChar)) && (e.KeyChar != (char)Keys.Back))
            {
                MessageBox.Show("Only Words", "Warning", MessageBoxButtons.OK, MessageBoxIcon.Exclamation);
                e.Handled = true;
                return;
            }
        }

        private void LimpiarAcciones(object sender, EventArgs e)
        {
            limpiarcito.BorrarCampos(this);
        }

        private void adios(object sender, FormClosingEventArgs e)
        {
            MessageBox.Show("Bye");
        }
    }
}

 ```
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