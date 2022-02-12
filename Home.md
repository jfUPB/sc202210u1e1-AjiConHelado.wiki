## justificacion en lenguaje de alto nivel:


![ksnip_20220212-002050](https://user-images.githubusercontent.com/79388740/153697953-d6ff0514-207e-4aff-b3f4-2051176661da.png)

las variables que en program.asm pusimos como:
![ksnip_20220211-232650](https://user-images.githubusercontent.com/79388740/153696448-c689f960-dea6-4793-b097-65414a263317.png)
ahora se ven asi, se crea listas para mostrar el destino de la ram en las que necesitan que este este especificado, como la del treclado y las dos teclas, la del tinte(que no necesita que se especifique el lugar) que se declara fuera del loop del teclado mas que todo por capricho.
![ksnip_20220211-232523](https://user-images.githubusercontent.com/79388740/153696393-408c8331-52d8-4beb-9dcc-140ee0897cce.png)

luego se entra al loop de recepcion del teclado, donde se reinicia la cordenada del pixel actual y eldependiendo que color de tinte tenga la pantalla se espera recibir la tecla c o la f;
el procedimiento enntonces sera, prreguntar si el color del tinte es blanco o negro, entrar al respectivo loop dependiendo del color, y en ese loop esperar recibir input del teclado y si este viene de la tecla correspondiente, se cambia el color del tinte y se hace el salto al loop de fill.

![ksnip_20220212-002541](https://user-images.githubusercontent.com/79388740/153698157-5d9b1931-eb3b-4031-9be6-197a91e5a57e.png)

![ksnip_20220212-003004](https://user-images.githubusercontent.com/79388740/153698253-9c8ce3fc-27be-4059-84e1-9e70f43c1fb7.png)

en el siclo del fill se toma el valor actual y se mete en un siclo for donde se decrese este valor hasta que llegue al 16384, y se guarda este valor para que en esta posicion se guarde en la memoria el valor del tinte(0 o -1) y siga haciendo su siclo, hasta que el valor actual sea el mismo que 16384 y luego se rompe el loop y se regresa al otro loop de recepcion de inputs.
 

![ksnip_20220212-004508](https://user-images.githubusercontent.com/79388740/153698735-38c8ec34-af26-47cd-a589-95eb1878af8d.png)
![ksnip_20220212-004556](https://user-images.githubusercontent.com/79388740/153698768-128fc3c4-6a21-468c-bf6b-7c1e47f34c15.png)

