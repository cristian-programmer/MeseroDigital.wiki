# Reglas y estilos de programación para Javascript en el frontend

* Todo el código fuente debe estar en ingles,desde nombre de variables, atributos, nombre de funciones, métodos y nombre de clases, esto con el fin de mantener un solo idioma en la aplicación.

Por ejemplo:
1. una variable
```js
 let counter = 0
``` 
2. una función
```js
function getData(){

}
```

```js
class Person{

}
```

* Los mensajes informativos al usuario y todo el contenido que se presenta al usuario, debe estar en su idioma, es decir aquí si se puede escribir en el idioma del cliente 

Por ejemplo:
```js
  error = "no ingreso el nombre";
  alert(error);

```

* Se utilizara el estándar Emacs 6 o Emacs 2015 soportado hoy dia por muchos navegadores aqui unos cuantos ejemplos para este estándar:
   1.  todas las variables se declaran con la keyword  ``let``

  Por ejemplo:
  ```js
     let taskNumber = 0;
  ```
  esta keyword puede hacer que nuestras variables sean de ámbito local o global, según el contexto donde se utiliza, 
  siendo el contexto, el estar dentro de una función, un método, una clase, o declarada fuera de estos.

  2.  se debe tener estructura de clase en vez de de funciones y variables sueltas en los documentos o archivos .js, este 
  ejemplo es usado del sitio web: https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Classes/constructor 
  ```js
    class Square extends Polygon {
        constructor(length) {
          // Here, it calls the parent class' constructor with lengths
          // provided for the Polygon's width and height
          super(length, length);
         // Note: In derived classes, super() must be called before you
        // can use 'this'. Leaving this out will cause a reference error.
         this.name = 'Square';
       }

      get area() {
        return this.height * this.width;
      }

     set area(value) {
       this.area = value;
     } 
   }
  ``` 


 