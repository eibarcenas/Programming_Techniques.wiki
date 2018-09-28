# Manejadores de eventos

## Objetivos de aprendizaje
### I. Objetivos generales: 
Entender qué son los eventos, para qué sirven y cómo se manejan.
### II. Objetivos específicos:
Definir la creación e invocación de eventos en una clase.
Definir métodos en una clase para manejar eventos generados por otras
clases.

## [I. Actividad x - Crear y manejar un evento](www.googole.com)

Haga una aplicación interactiva que permita ingresar valores desde un botón, un trackBar y un texbox de manera que cualquier cambio efectuado por alguno de estos tenga efecto en la herramienta que lo requiera. Solo muestre el código donde ingresa valores a su textbox tienen efecto en su trackbar.

```csharp
private void textBox1_TextChanged(object sender, EventArgs e)
        {
            if (Convert.ToInt16(textBox1.Text) >= trackBar1.Minimum && Convert.ToInt16(textBox1.Text) <= trackBar1.Maximum)
            {
                trackBar1.Value = Convert.ToInt16(textBox1.Text);
                cont = trackBar1.Value;
                c.Add(cont);
                if (cont < 4)
                {
                    pictureBox1.Image = Properties.Resources.si;
                }
            }
            else
            {
                MessageBox.Show("Valor fuera del intervalo de [0,10]", "Error",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
         
        }

        private void textBox1_KeyPress(object sender, KeyPressEventArgs e)
        {
            if (Char.IsDigit(e.KeyChar))
            {
                e.Handled = false;

            }
            else if (Char.IsControl(e.KeyChar))
            {
                e.Handled = false;
            }
            else if (Char.IsSeparator(e.KeyChar))
            {
                e.Handled = false;
            }
            else
            {
                e.Handled = true;
            }
        }
    ```

#Resultados

![Imagen 1][1]  ![Imagen 2][2]  ![Imagen 3][3] 

 [1]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_10/img_10/p_1.PNG
 [2]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_10/img_10/p_2.PNG
 [3]: https://github.com/erickbarcenas/C_Gato/blob/master/Practica_10/img_10/p_5.PNG

# Conclusiones

Un evento puede tener varios suscriptores. Un suscriptor puede controlar varios eventos de varios publicadores.