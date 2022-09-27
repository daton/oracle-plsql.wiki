# Creacion de tablas
 Ejemplos de codigo de creacion de tablas:


![image](https://user-images.githubusercontent.com/5386847/192574340-6b0d12a9-eccf-4d76-84ce-ef83df00937d.png)

Llena la siguiente informacion:

![image](https://user-images.githubusercontent.com/5386847/192577120-68e2f093-b5bb-4222-844b-1a7f8929d239.png)

![image](https://user-images.githubusercontent.com/5386847/192577384-5604b375-44cb-467b-81a5-722a516e7b09.png)



![image](https://user-images.githubusercontent.com/5386847/192574456-fbbee269-a239-4f6a-8e25-db76ed33d1ee.png)

![image](https://user-images.githubusercontent.com/5386847/192574911-c40e09c2-0707-479d-8922-8d64a35d0746.png)







# Normalizacion

En teoría relacional la normlizacion es una tecnica que se debe llevar a cabo entre las tablas que componen nuestra base de datos para garantizar la integridad de datos a lo máximo posible.
Para el diseño de una base de datos relacional operativa es suficiente tener las primeras 3 formas normales, aunque existen mas de 5.

Considera la siguiente tabla de informacion de un Dealer de Carros para entender las 3 formas normales:

![image](https://user-images.githubusercontent.com/5386847/192329646-0b825bd1-5830-425c-8f2a-6bb8de1057de.png)

* Primera Forma Normal
En ella se evita que se tenga duplicado de información para varias columnas, en la siguiente figura ese sería el caso para las primeras 4 columnas
![image](https://user-images.githubusercontent.com/5386847/192331933-0fd2bce8-3a75-457d-92df-0ec4c576c2bb.png)

En este caso seria  crear una neuva entidad Carro y en ella anexar los campos repetidos que sonmake,  modelo,capacidad del motor y color,  junto con una Primary Key.

* Segunda Forma Normal
Esta consiste en eliminar los campos que no dependen directamente de la Primary Key, en el caso de la nueva tabla Carro, es el color, el color no depende directamente de un tipo concreto de carro(ID del carro). Por lo tanto se crea otra entidad para contenerlo, la cual quedaria como se ilustra en la figura siguiente.
![image](https://user-images.githubusercontent.com/5386847/192333503-92c837fd-25fa-4c49-841e-ab873c37e748.png)

* Tercera Forma Normal
En esta forma normal se debn de quitar los atributos intedependientes  en la segunda forma normal, aqui los nombres de los clientes o compradores  son interdependientes de su numero de seguro social, por lo que es necesario generar una nueva tabla como se ilustra en la siguiente figura:
![image](https://user-images.githubusercontent.com/5386847/192336291-e000a07d-741c-4319-88ad-2a299a68e69b.png)

Finalmente considerando un solo vendedor o tienda nuestro diagrama quedaria asi:
![image](https://user-images.githubusercontent.com/5386847/192336559-008fcdca-722a-402f-b4c0-c9f786a2f2f5.png)









Ya con las Primary Key y Foreign Key el diagrama entidad-relación queda asi:
![image](https://user-images.githubusercontent.com/5386847/192548521-250fd19d-052f-4cf3-af0a-1ef8befc4aad.png)

## Ejercicio, realiza la normalizacion del servicio Geologico a partir de la siguiente tabla, en ella se proponen las 4 entidades que se deben considerar:
![image](https://user-images.githubusercontent.com/5386847/192549128-0be7140b-7c70-4ee7-9f95-06cc010ee5ad.png)



# Secuencias
Una secuencia en oracle se usa para optimizar la generacion de Primary Key en tablas cuyo valor de dicho Primy key se debe auto generar

Una secuencia tiene la siguiente structura:


