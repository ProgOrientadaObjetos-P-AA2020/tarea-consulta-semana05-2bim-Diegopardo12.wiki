## **Librería JUnit**<br/>

La librería **JUnit** ,una librería desarrollada para poder probar el funcionamiento de las clases y métodos que componen nuestro programa, y asegurarnos de que se comportan como deben ante distintas situaciones de entrada.<br/>
<br/>
El concepto fundamental en estas herramientas es el **caso de prueba** (_test case_), y la **suite** de prueba (_test suite_). Los casos de prueba son clases o módulos que disponen de métodos para probar los métodos de una clase o módulo concreta/o. Así, para cada clase que quisiéramos probar definiríamos su correspondiente clase de caso de prueba. Mediante las suites podemos organizar los casos de prueba, de forma que cada suite agrupa los casos de prueba de módulos que están funcionalmente relacionados.<br/>
<br/>
**Veamos un ejemplo practico:<br/>**


Vamos a definir una clase, denominada Money, para representar cantidades de dinero que pueden estar expresadas en distintas monedas.

Por ejemplo, queremos usar esta clase para generar informes como…


|Empresa  | Acciones |Precio|Total|
|--|--|--|--|
|Telefónica | 200 | 10 EUR |2000 EUR |
|Vodafone|100|50 EUR|5000 EUR|
||||7000 EUR




El problema es que también nos podemos encontrar con situaciones como la siguiente …

Empresa  | Acciones |Precio|Total|
|--|--|--|--|
|Microsoft| 200 | 13 EUR |2600 USD|
|Indra|100|50 EUR|5000 EUR|
||||7000 EUR	



donde hemos tenido que utilizar el tipo de cambio actual (1€=$1.30) <br/>
Comenzamos creando una clase para representar cantidades de dinero:<br/>
    public class Money
    {
    private int cantidad; 
    private String moneda;
    public Money (int cantidad, String moneda){
    this.cantidad = cantidad; this.moneda = moneda;
    }
    public int getCantidad() { 
    return cantidad;
     } 
    public String getMoneda(){ 
    return moneda;	
    }
    }

Una de las cosas que tendremos que hacer es _sumar cantidades_, por lo que podemos idear un caso de prueba como el siguiente: 

    import junit.framework.*;
    
    public class MoneyTest extends TestCase
    {
    public void testSumaSimple()
    {
    Money m10 = new Money (10, "EUR"); Money m20 = new Money (20, "EUR");
    Money esperado = new Money (30, "EUR"); Money resultado = m10.add(m20);
    Assert.assertEquals(resultado,esperado);
    }
    }




Al idear el caso de prueba, nos estamos fijando en cómo tendremos que usar nuestra clase en la práctica, lo que nos es extremadamente útil para definir su interfaz.<br/>

En este caso, nos hace falta añadir un método add a la clase Money<br/>

para poder compilar y ejecutar el caso de prueba… Creamos una implementación inicial de este método:<br/>
  

    public Money add (Money m)
    
    {
    
    int total = getCantidad() + m.getCantidad(); return new Money( total, getMoneda());
    
    }


Compilamos y ejecutamos el test para llevarnos una sorpresa…
![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-Diegopardo12/blob/master/1.png)





El caso de prueba falla porque la comparación de objetos en Java, por defecto, se limita a comparar referencias (no compara el estado de los objetos, que es lo que podríamos pensar [erróneamente]).</br>

La comparación de objetos en Java se realiza con el método **equals**,
que puede recibir como parámetro un objeto cualquiera.</br>
 Por tanto, hemos de definir el método **equals** en la clase **Money:**<br/>
 

    public boolean equals (Object obj)
    
    {
    
    Money  aux; boolean  iguales;
    
    if (obj instanceof Money) { aux = (Money) obj;
    
    iguales = aux.getMoneda().equals(getMoneda()) && (aux.getCantidad() == getCantidad());
    
    } else {
    
    iguales = false;
    
    }
    
    return iguales;
    
    }


Volvemos a ejecutar el caso de  prueba…<br/>

![](https://github.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-Diegopardo12/blob/master/2.png)

… y ahora sí podemos seguir  avanzando<br/>


De todas formas, para asegurarnos de que todo va bien, creamos un caso de prueba específico que verifique el funcionamiento de **equals**

    public void testEquals()
    
    {
    
    Money m10 = new Money (10, "EUR"); Money m20 = new Money (20, "EUR");
    
    Assert.assertEquals(m10,m10); Assert.assertEquals(m20,m20); Assert.assertTrue(!m10.equals(m20)); Assert.assertTrue(!m20.equals(m10)); Assert.assertTrue(!m10.equals(null));
    
    }

Al ejecutar nuestros dos casos de prueba con JUNIT vemos que todo marcha como esperábamos.


Sin embargo, comenzamos a ver que existe código duplicado (y ya sabemos que eso no es una buena señal), por lo que utilizamos la posibilidad que nos ofrece **JUNIT** de definir variables de instancia en la clase que hereda de **TestCase**<br/>
(variables que hemos de inicializar en el método **setUp()**)<br/>



    public class MoneyTest extends TestCase {
	    Money  m10;
	    Money  m20;
	    public void setUp(){
	        m10 = new Money (10, "EUR"); m20 = new Money (20, "EUR");
	    }
    }

Aparte de sumar cantidades de dinero, también tenemos que ser capaces de _multiplicar una cantidad por un número entero_ (p.ej. número de acciones por precio de cada acción)<br/>



Podemos añadir un nuevo caso de prueba que utilice esta función:



    public void testMultiplicar () {
	    Assert.assertEquals ( m10.times(2), m20 ); Assert.assertEquals ( 			m10.times(2), m20 ); Assert.assertEquals ( m10.times(10), m20.times(5));
    
    }


Compilamos y ejecutamos los casos de prueba con **JUnit**

> Poco a poco, vamos añadiéndole funcionalidad a nuestra clase:
> Cada vez que hacemos cambios, volvemos a ejecutar todos
> los casos de prueba para confirmar que no hemos estropeado nada.



Para que resulte más fácil interpretar los mensajes generados por JUNIT, resulta recomendable definir el método toString() en todas las clases que definamos<br/>:


    public class Money {
	    public String toString (){  
		    return getCantidad()+" "+getMoneda();
		}
    }

**Bibliografia:**<br/>

 - [ ] http://www.jtech.ua.es/j2ee/publico/lja-2012-13/sesion04-apuntes.html<br/>
 - [ ] http://www.chuidiang.org/java/herramientas/test-automaticos/ejemplo-junit.php<br/>
 - [ ] https://danielme.com/2016/09/07/tutorial-testing-con-junit-4/<br/>

