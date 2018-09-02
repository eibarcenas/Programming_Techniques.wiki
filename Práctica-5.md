# Manejo de errores y de excepciones

## Objetivos de aprendizaje
### I. Objetivos generales: Entender qué son las excepciones y cómo manejarlas.
### II. Objetivos específicos:

* Identificar cuándo pueden ocurrir errores en tiempo de ejecución en un programa.
* Aprender qué es una excepción.
* Aprender a utilizar los bloques para el manejo de excepciones.

## Desarrollo
### [I. Actividad 1 - Manejo general de excepciones](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/Practica_5/Form1.cs)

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
## Resultados
![Imagen 1][1]  
 [1]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/Error_1.PNG


### [II. Actividad 2 - Manejo individual de excepciones](https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/Practica_5/Form1.cs)

Elabore una segunda versión mejorada del programa anterior, que pueda
distinguir al menos dos tipos de excepciones, dentro de un mismo bloque de
código para el manejo de excepciones, y que sea capaz de llevar a cabo
acciones correctivas y/o de proporcionar notificaciones adecuadas y específicas
para poder resolverlas.
Esta segunda versión deberá incorporar, al menos en uno de sus métodos, los
tres tipos de bloques que existen para el manejo de excepciones.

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
                //}



            }
            catch (System.FormatException)
            {
                if (string.IsNullOrEmpty(txt_AvailableCapital.Text) && string.IsNullOrEmpty(txtboxProductName.Text) && string.IsNullOrEmpty(txtboxCost.Text))
                {
                    MessageBox.Show("System.FormatException \n PLease, enter the correct character in all boxes", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);

                }
                else if (string.IsNullOrEmpty(txt_AvailableCapital.Text))
                {

                    MessageBox.Show("System.FormatException \n PLease, enter a number in the Capital box", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                    return;
                }
                else if (string.IsNullOrEmpty(txtboxProductName.Text))
                {
                    MessageBox.Show("System.FormatException \n PLease, enter a number in the Product box", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                    return;
                }
                else if (string.IsNullOrEmpty(txtboxCost.Text))
                {

                }
                else
                {
                    MessageBox.Show("System.FormatException \n PLease, Next time check that your data does not have two points", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                    return;
                }

            }
            catch (Operacion_M)
            {
                MessageBox.Show("WithoutMoneyException \n PLease, Tell the cashier to cancel your purchase", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
            catch (CountException)
            {
                MessageBox.Show("CountException \n PLease, the product must have a maximum of 15 characters", "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);

            }
            finally
            {
                MessageBox.Show("Enjoy your purchase");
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

## Resultados
![Imagen 1][1]  ![Imagen 2][2]  ![Imagen 3][3]  ![Imagen 4][4]  ![Imagen 5][5]  ![Imagen 6][6]  ![Imagen 7][7] ![Imagen 8][8] ![Imagen 9][9]    

 [1]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/Exception_001.PNG
 [2]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/CheckDAta_0002.PNG
 [3]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/words_1.PNG
 [4]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/money_3.PNG
 [5]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/exception_4.PNG
 [6]:https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/item_5.PNG
 [7]:https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/item_5_6.PNG
[8]:https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/finally_2.PNG
[9]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_5/img_5/bye_09.PNG
## Conclusiones

La escepciones utilizan tres bloques (try, catch, finally y dentro de este throw).
Las funcionalidades se explican a continuación
try{codigo que puede tener excepciones}
catch{mensaje para corregir la excepción, aquí podemos tener más catch después de otro, y si una escepción es 'hija de otra' se utiliza catch}
finally{mensaje opcional, siempre se ejecuta}