# Prueba Tecnica JavaScript - Practicante de Desarrollo de Software (DTI)

Solucion a los 5 ejercicios de logica en JavaScript para el proceso de seleccion en **Emprende Tu Carrera (ETC)**.

**Autor:** Cristian Garcia
**Programa:** Tecnólogo en Análisis y Desarrollo de Software (ADSO) – SENA

--

## Como resolvi cada ejercicio

1. sumarCarrito
Utilice el metodo .reduce() sobere la variable items para mutiplicar el precio por la cantidad de cada elemento e ir acumulandolo en un acumulado de valor inical 0, de esta forma va ir calculadondo la suma de cada producto, y si no hay productos retorna un 0.

2. contarVocales
Primero defini una funcion ".toLowerCase()" que convierte el texto a minusculas, asi evitamos errores mayusculas y use "normalize('NFD')" junto con una expresion un poco rara(/[\u0300-\u036f]/g), para separar y elimar las tildes de las palabras, luego con una funcion "match(/[aeiou]/g)" busque las bocales de esos textos y por utimo devolvi esas vocales, si no hay devuelve 0.

3. esPalindromo
Utilice algunas de las funciones del punto anterios como la de minusculas(.toLowerCase), la de tildes(normalize('NFD')), añadi una nueva funcion ".replace(/[^a-z0-9]/g, '')" lo que hace es evaluar si hay signos y espacion y los elimina, despues separe las letras de ese texto con "split('')", invirtiendo el orden ".reverse()" y uniendolos de nuevo ".join('')", para posteriormente compararlo con el original, si coiciden true si no false.

4. agruparPorTipo
Cree un objeto o lista vacia "agrupados = {}" y recorri la lista de esos equipos con un ciclo "for (const equipo of equipos)" para ordenarlos, si algun tipo no existia con una propiedad, lo inicialice con un objeto vacio "[]" y agrege el nombre de ese equipo con el ".push", retorna esos equipos ordenados.

5. validarCorreo
Priemero evalue que el dato que recibo sea sting, para evitar errores con entradas vacias, despues aplique la expresion "/^[^\s@]+@[^\s@]+\.[^\s@]+$/" para verificar que es correo tenga una estructura de correo, que no haya espacios, que exista el @, tenga texto antes y despues de ese @ y que contega un punto.

## Que aprendi

Manejo de tildes y caracteres especiales en js:
Reforce algunas de las funciones que se utilizan en js para que el sistema evalue por mi las tildes, que un correo este bien estructurado, el fitro de palabras, para no haceero manual letra por letra.

Pruebas:
Aprendi a usar el node --test, no sabia que existia y haci testear mis trabajos en node.

Control de versiones: 
Reforce la practica de dividir el trabajo por commits pequeños, memeorizando mejor estos comandos

## Uso de IA
Utilice la ia basicamente para hacer este trabajo, siento que la ia ya esta en un nivel de poder hacer proyectos grandes, veo muy mal el hacer el codigo sin ayuda, ya que siento que es mas agil y completo, obviamente no deje que hiciera todo, y solo copie y pegue, tambien evalue lo que me enviaba, si no entedia alguan linea la consultaba, hasta entenderla.


## Como ejecutar las pruebas

El proyecto utiliza el corredor de pruebas nativo de Node.js

```bash
node --test
```