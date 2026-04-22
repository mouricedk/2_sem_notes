# CHAPTER 1

## Manage Runtime

**JITTER**: just in time compiler: compila a representação intermediária para o código nativo em Runtime.  

**Class Loader**: Lazy File loader (só é loaded quando necessário), responsável por dar load dos types dos files .class para a JVM.

## Maetadata
* Descreve o software.  
* Data com informação de outra Data.  
* Equivalente ao header file.
* Em kotlin, cada class tem associado um .class file, que contém o byte code e metada data -> Software components = byte codes + metadata.
* .class é gerado para cada tipo (class ou interface). Ficheiros .class também são gerados para funções globais, com $$ no file name.
* Coleção de class files.
* **|Source code| ---(javac)---->|.class files|** -> o compilador gera um file .class para cada tipo definido no source code.

### Exemplo - Class
![alt text](image.png)  
Se tiver um ficheiro Foo.java com estas 3 classes, ele vai produzir 3 ficheiros separados: X.class, Y.class e Z.class, **uso javac Foo.java**

  
# CHAPTER 2

## Type Basics

+ Opera em 2 tipos: Primitive types (Programming languages) / Reference types (Compiler).

## Primitive Types

+ Primitive types: Não são objetos criados a partir do uma class, são tipos de data especial gerados em runtime -> Source code representation de um valor fixo: **(boolean)** (**numeric - integral**(char,byte,short,Int,long) **numeric - floating point** (float,double)).
## Reference Types
+ Reference types: **(class, array, interface)**.  
+ No contexto da JVM, um array é uma data structure que permite guardar múltiplos valores do mesmo tipo de data num único container.
+ **Nota:** Um componente type de um array type pode ser outro array type.
+ Exemplo: **Int [][] arr**, o component type é int[] -> Indica que arr é um array de integer.
+ Uma instância de um reference type é essencialmente um objeto, pode ser acedido por uma referência.

+ **Exemplo:**  
![alt text](image-1.png)  
O nome da class é pt.isel.Person o output `javap Person.class` vai dar `class pt.isel.Person{pt.isel.Person();}`.
+ class Person{} -> Como a class não tem parâmetros, é considerado um **default constructor**.
1) O compilador cria um constructor vazio -> `Class Person{Person(){}}` em que o javap mostra: `pt.isel.Person()`.
  

## Members
+ Um membro é qualquer coisa definida dentro de uma class.
+ Toda a class tem pelo menos um member que é o constructor, visto que o compiler cria sempre um constructor.

+ Exemplo:
```java 
 public class ExampleClass {
 public void perInstanceMethod() { … }
 public static void perTypeMethod() { … }
}
```  
Tem 2 membros: `.perInstance Method | .perType Method`  
### Members per-instance VS per-type  

| Tipo        | Precisa de objeto | Palavra-chave|
| ----------- | ------------------|--------------|
| per-instance| sim               |(normal)      |
| per-type    | não               |static (1)    |

(1) Static: Um membro static pertence à class inteira, não a um objeto.

 









