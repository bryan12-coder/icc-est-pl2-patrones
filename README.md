## Integrantes:
Christian Villa
Bryam Collaguazo
## Link del repositorio
https://github.com/bryan12-coder/icc-est-pl2-patrones.git


## Imagen de respaldo: pantalla de inicio y pantalla de juego

![Pantalla de inicio](./image-1.png)

![Pantalla de juego](./image-2.png)

## UML de los patrones implementados

*Lo hicimos en un cuaderno y después le pedimos a la IA que solo lo organice.*

![Diagrama UML](<./app/assents/Diagrama UML.png>)

## Estructura del proyecto

```text
src/
├── main/
│   └── java/
│       └── edu/
│           └── ups/
│               └── pap/
│                   ├── controller/
│                   ├── models/
│                   │   ├── abstractFactory/
│                   │   ├── decorator/
│                   │   ├── state/
│                   │   ├── Comida.java
│                   │   ├── Direccion.java
│                   │   ├── Partida.java
│                   │   ├── Posicion.java
│                   │   ├── Serpiente.java
│                   │   └── Tablero.java
│                   ├── vista/
│                   └── App.java
└── test/
```


 ## Patron implementado: Abstract Factory

*Vamos a usar Abstract Factory porque nos permite crear cada tipo de comida junto con el efecto que le corresponde. Por ejemplo, la fábrica de comida de velocidad crea el alimento y el efecto que cambia el intervalo de movimiento de la serpiente. Así evitamos que, por error, esa comida active la puntuación doble.*

*Además, si más adelante queremos agregar otro potenciador, como una comida que ralentice a la serpiente, podemos crear su fábrica y su efecto y registrarlos como una nueva opción. La partida seguiría usando la misma interfaz para crear la comida y su efecto, así que el cambio se concentra en pocas clases.*

## Ejecutar en Windows

Abre **PowerShell** o, en **Visual Studio Code**, ve a Terminal

```powershell
# Ver la versión de Windows
winver

# Comprobar la versión de Java
java -version

# Entrar a la carpeta del JAR (reemplaza la ruta)
cd "C:\ruta\del\juego"

# Ver los archivos JAR disponibles
dir *.jar

# Iniciar SnakeLab
java -jar ".\SnakeLab.jar"
```


## Ejecutar en macOS

Abre **Terminal** o, en **Visual Studio Code**, ve a Terminal

```bash
# Ver la versión de macOS
sw_vers

# Comprobar la versión de Java
java -version

# Entrar a la carpeta del JAR (reemplaza la ruta)
cd "/Users/tuusuario/ruta/del/juego"

# Ver los archivos JAR disponibles
ls *.jar

# Iniciar SnakeLab
java -jar "./SnakeLab.jar"
```


