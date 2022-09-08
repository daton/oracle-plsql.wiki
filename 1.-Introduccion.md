# Introducción a PL SQL
PL SQL es un lenguajes basado en procedimental, basado en SQL. Es un lenguaje altamente estructurado y en el caso de Oracle, está totalmente integrado a la base de datos y permite el desarrollo de sistemas data-centrico, en donde la lógica del sistema esta centrado en la base de datos, ya que  PL SQL es un lenguaje que permite estructuras logias a diferencia de SQL por sí solo.

Las principales estructuras de PL SQL son:
* BLOQUE PL SQL ANONIMOS
* PROCEDIMIENTOS ALMACENADOS (STORED PROCEDURES)
* DISPARADORES (TRIGGERS)
* FUNCIONES

Un programa básico de un bloque PL SQL consta de :

HEADER
IS
__seccion de declaracion
BEGIN
__codigo a ejecutarse

EXCEPTION
__seccion de excepciones
END;


Ejemplo básico de un procedimiento almacenado. Mas adelante se daran detalles del mismo:
```
CREATE OR REPLACE PROCEDURE HOLA( NOMBRE IN VARCHAR2)   --HEADER
IS
fecha DATE;  --DECLARACION
BEGIN
fecha:=SYSDATE-2;       --EJECUCION
DBMS_OUTPUT.PUT_LINE('HOLA '||NOMBRE  ||' FECHA DE REGISTRO ES  '||fecha);
END;
/
```

Nota:  LA EXCEPCION ES  OPCIONAL.



Podemos ahora invocar ese procedimiento con un bloque anonimo.
--lO INVOCAMOS CON UN BLOQUE ANONIMO (LOS PROCEDIMIENTOS SE PUEDEN INVOCAR EXTERNAMENTE, POR EJEMPLO DESDE JAVA

```
BEGIN
HOLA('JUAN');
END;
/
```

En este ejemplo no se declaran variables, si asi fuese seria algo asi:

```
DECLARE
fecha varchar2(40);
BEGIN
fecha:=SYSDATE;
HOLA('JUAN fecha es'||fecha);
END;
/
```

Otro ejemplo con excecpcion


```
--Otro ejemplo
DECLARE
 l_right_now VARCHAR2(9);
BEGIN
 l_right_now := SYSDATE;
 DBMS_OUTPUT.PUT_LINE (l_right_now);
EXCEPTION
 WHEN VALUE_ERROR
 THEN
 DBMS_OUTPUT.PUT_LINE(' El formato es muy pequeno '
 || 'para esta feha!');
END;
/
```

La siguiente tabla muestra los principales caracteres usados en PL SQL.

![image](https://user-images.githubusercontent.com/5386847/189134630-1bb1819c-e06e-4ea1-bd65-791679fab367.png)

En el caso de los identificadores para  variables, en PL SQL no se hace distincion entre mayusculas y minusculas, como curre en otros lenguajes. Las siguientes son reglas para identificadores.
* Pueden tener hasta 30 caracteres de longitud
* Deben empezar con una letra
* Pueden contener # $ y _
* No pueden contener espacios en los nombres



