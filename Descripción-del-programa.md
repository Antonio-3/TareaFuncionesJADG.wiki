Estructura General:
Se utiliza Streamlit para crear una aplicación web interactiva con varios ejercicios de Python.
Cada ejercicio está representado por una función independiente.
La aplicación tiene una interfaz gráfica donde los usuarios pueden seleccionar un ejercicio desde un sidebar y proporcionar los datos necesarios para interactuar con las funciones.
Ejercicios y Funciones:
Saludo simple (saludar):

Recibe un nombre como entrada y devuelve un saludo personalizado.
Usa st.text_input() para que el usuario ingrese su nombre y st.write() para mostrar el saludo.
Suma de dos números (sumar):

Recibe dos números y devuelve su suma.
Se usan st.number_input() para ingresar los números y st.write() para mostrar el resultado.
Área de un triángulo (area_triangulo):

Recibe la base y la altura y calcula el área del triángulo.
El área se calcula con la fórmula 
𝑏
𝑎
𝑠
𝑒
×
𝑎
𝑙
𝑡
𝑢
𝑟
𝑎
2
2
base×altura
​
 .
Se solicitan la base y altura con st.number_input() y el área se muestra con st.write().
Calculadora de descuento (precio_final):

Calcula el precio final de un producto aplicando un descuento y un impuesto.
Se ingresan el precio original, porcentaje de descuento, y el impuesto.
El resultado se muestra en la interfaz con st.write().
Suma de una lista de números (sumar_lista):

Recibe una lista de números separados por comas, los convierte a una lista y devuelve la suma total.
Usa st.text_input() para ingresar la lista y st.write() para mostrar la suma.
Producto con valores predeterminados (total_producto):

Calcula el total a pagar por un producto dado su nombre, cantidad, y precio por unidad.
Si no se especifican cantidad o precio, toma los valores predeterminados de 1 y 10, respectivamente.
Se ingresan los datos con st.text_input() y st.number_input(), y se muestra el total con st.write().
Números pares e impares (pares_e_impares):

Recibe una lista de números y la divide en dos listas: una con números pares y otra con números impares.
Los números se ingresan como una cadena separada por comas, se convierten a una lista de enteros y luego se separan.
El resultado se muestra con st.write().
*Multiplicación con args (multiplicar_todos):

Multiplica una cantidad variable de números ingresados como una lista de argumentos.
Si no se ingresa ningún número, devuelve 1.
Los números se ingresan como una cadena y se procesan con st.write() para mostrar el resultado.
**Información personal con kwargs (info_persona):

Recibe información personal como nombre, edad y dirección usando argumentos de palabras clave (kwargs).
Los datos se ingresan a través de la interfaz, y luego se muestran usando st.write().
Calculadora flexible (calculadora):

Realiza una operación matemática entre dos números. Las operaciones soportadas son suma, resta, multiplicación y división.
El usuario elige la operación mediante un menú desplegable (st.selectbox()).
El resultado de la operación se muestra con st.write().
Navegación:
Sidebar:
Usando st.sidebar.selectbox(), el usuario puede seleccionar el ejercicio que desea realizar.
Dependiendo del ejercicio seleccionado, se muestran diferentes widgets de entrada para obtener los datos y se invoca la función correspondiente.
Interactividad:
Cada vez que el usuario selecciona un ejercicio, la aplicación le presenta los campos de entrada apropiados.
Cuando se presiona el botón correspondiente (por ejemplo, "Calcular" o "Saludar"), se llama a la función correspondiente, y el resultado se muestra en la interfaz.
Widgets Usados:
st.text_input(): Para ingresar texto.
st.number_input(): Para ingresar números.
st.selectbox(): Para elegir una opción de un menú desplegable.
st.write(): Para mostrar los resultados en pantalla.
st.button(): Para ejecutar las funciones al hacer clic.
Resumen de Flujo:
El usuario selecciona un ejercicio desde el menú lateral.
La aplicación presenta los campos necesarios para ingresar datos.
El usuario ingresa los datos y presiona un botón.
La función correspondiente se ejecuta y el resultado se muestra en pantalla.
