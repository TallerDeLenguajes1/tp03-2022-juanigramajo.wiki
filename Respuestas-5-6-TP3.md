Welcome to the tp03-2022-juanigramajo wiki!

# tp03-2022-juanigramajo

# Punto 5 TP3

## ¿Qué es una wiki? ¿Para que suele usarse? Investigue, cómo usar la wiki del github. Cargue en la wiki de su repositorio todas las respuestas.

Los Wikis son herramientas simples, flexibles y potentes de colaboración.
Cada repositorio en GitHub.com viene equipado con una sección para alojar documentación, llamada wiki. Puede usar el wiki de su repositorio para compartir contenido de formato largo sobre su proyecto, como cómo usarlo, cómo lo diseñó o sus principios básicos. Un archivo README le dice rápidamente lo que puede hacer su proyecto, mientras que puede usar un wiki para proporcionar documentación adicional.

### Se la utiliza:
1) Iniciar sesión en Github
2) Una vez hemos accedido al repositorio deseado, únicamente debemos seleccionar la opción donde pone Wiki.
3) El siguiente paso es crear nuestra primera página. Pulsamos el botón New Page y le damos el nombre que queramos.


# Punto 6 TP3

## En la Wiki de su repositorio: explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática. ¿Cuáles son las características de cada una? ¿En qué casos se debe usar cada una?

Cuando se habla de memoria dinámica o estática, se habla de la reserva de memoria para almacenar datos en nuestro programa.
Usamos **memoria dinámica** cuando se reservan los espacios de almacenamiento en tiempo de ejecución del programa.
Usamos **memoria estática** cuando se reserva el espacio de almacenamiento durante la programación.

### Características:
**Memoria dinámica**
Es memoria que se reserva en tiempo de ejecución. Su principal ventaja frente a la estática, es que su tamaño puede variar durante la ejecución del programa. (En C, el programador es encargado de liberar esta memoria cuando no la utilice más). **El uso de memoria dinámica es necesario cuando a priori no conocemos el número de datos/elementos a tratar.**

**Memoria estática**
Es el espacio en memoria que se crea al declarar variables de cualquier tipo de dato (primitivas [int,char...] o derivados [struct,matrices,punteros...]). La memoria que estas variables ocupan no puede cambiarse durante la ejecución y tampoco puede ser liberada manualmente.

[Datos 1](https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_C/Manejo_din%C3%A1mico_de_memoria#:~:text=Memoria%20din%C3%A1mica,-Es%20memoria%20que&text=Su%20principal%20ventaja%20frente%20a,de%20datos%2Felementos%20a%20tratar.)
