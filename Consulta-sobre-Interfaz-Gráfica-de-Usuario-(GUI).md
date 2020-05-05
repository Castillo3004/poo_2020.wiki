![](https://alumni.utpl.edu.ec/sites/default/files/logo.png)
# Programación Orientada a Objetos(POO)
## Interfaz Gráfica
* **¿Qué es la GUI?**
La GUI (Graphical User Interface) es el aspecto o apariencia, definida no solo por un entorno de Escritorio especifico para cada una de las funcionalidades, este debe ser amigable con el Usuario para su fácil interacción así no se tenga conocimientos relativos con el funcionamiento del mismo, por lo tanto debe tener un funcionamiento intuitivo y lo mas cómodo posible.

* **¿Cómo trabajar con GUI en Java?**
Como ya se conoce que la GUI es el conjunto de componentes gráficos que posibilitan la interacción entre el usuario y la aplicación. Es decir ventanas, botones, combos, listas, cajas de diálogo, campos de texto, etc.
Los componentes son objetos de las clases que heredan de la clase base componente como Button, List, TextField, TextArea, Label, etc.
En una GUI los componentes son contenidos en Contenedores o containers. Un Containes es un objeto cuya clase hereda de Container(clase que a su vez es subclase de Component) y tiene la responsabilidad de contener Componentes.
Generalmente una GUI se monta sobre un Frame. Esté sera el Container principal que contendrá a los componentes de la Interfaz Gráfica, un Container podría contener a otros containers.

* **¿Cuáles son los elementos básicos para trabajar con GUI en Java?**
1. _Layouts_
Los containers contienen componentes y estos son acomodados dentro del espacio visual del container respetanto una cierta distribución que llamaremos layout.
2. _AWT y Swing_
Java provee dos API's con las que podemos trabajar para desarrollar GUIs, la más básica es AWT (Abstrct Window Toolkit). Las más desarrolladas se hacen con Swing, las cuales son más identificables ya que todas comienzan con "J", por ejemplo: JButton, JTextField, JTextArea, JPanel y JFrame son clases de Swing.
Todo el manejo de eventos y layouts es exactamente el mismo para AWT y Swing.
3. _Distrubicuiones Relativas_
Los layouts determinan el criterio con el que se vaan a distribuir los componentes dentro del container
FlowLayout : Distribuye los componentes uno al lado del otro en la parte superior del container. Por defecto provee una alineación centrada, pero también puede alinear a la izquierda o derecha.
BorderLayout: Divide el espacio del container en 5 regiones: NORTH, SOUTH, EAST, WEST y CENTER, admite un único componente por región
GridLayout: Divide el espacio del container en una grilla de n filas por m columnas, en donde las celdas son de igual tamaño
GridBagLayout: Divide el espacio del container en una grilla donde cada componente puede ocupar varias filas y columnas. Además permite distribuir el espacio interno de cada celda.

## Créditos 

***Autor:*** Carlos Castillo

***Ciclo:*** II

***Periodo Académico:*** Abril 2020-Agosto 2020

