El trabajar con las interfaces graficas puede ser algo tedioso, así que he venido con estas sugerencias al trabajar con ellas. Recuerda agregar la librería de MigLayout, pues esa es el layout del que utilizamos en este proyecto.

# Nombrar variables

Cuando nombres las variables, trata de ser lo más descriptivo posible. Pero ten cuidado con escribir nombres demasiados largo, solo si es estrictamente necesario.

Ejemplo:

`JLabel lblTitulo;`

`JTextField tfNombre;`

# Sugerencias

### Objetos que no cambian

En muchas ocasiones necesitamos una etiqueta con una fuente, borde o algo muy especifico. Entonces tenemos que crear una instancia para utilizar los métodos set del objeto.

![](https://i.imgur.com/XhBgkR5.png)

### Objetos que cambian

Separalos de los que no cambian. 

![](https://i.imgur.com/t8NoNqB.png)

**Nota:** Estos objetos suelen ser atributos de la clases de la que son parte.

### Agregar elementos a la pantalla
Realiza este paso después de inicializar objetos y sus configuraciones. 

A veces basta con un usar un objeto anónimo, disminuyendo así las lineas de código.

![](https://i.imgur.com/UVkf6K6.png)

Y por ultimo no olvides las dos siguientes lineas.

![](https://i.imgur.com/2TxvJcn.png)

### Resultado final

![](https://i.imgur.com/BU0rA4P.png)