Al saber ya como crear una clase el añadir un objeto es mucho mas sencillo
para este ejemplo voy a utilizar la palabra "__init__"
la cual en Python es una función que se inicializa automáticamente 
en ingles significa "initializer method"
el objeto quedaría así:
----------------------------------------------------
class Nombre
 def __init__ (nombre)
   self.nombre = nombre
 def presentarse (self)
   print("El nombre es" + self.nombre)
----------------------------------------------------
"def" es una palabra clave que se utiliza para definir una función.