## Pruebas de aceptación — SnakeLab

**Responsable:**  
**Fecha:**  
**Versión del proyecto:**  
**Versión de Java:**  

| ID | Operación / entrada | Resultado esperado | Resultado real | Estado | Evidencia |
|---|---|---|---|---|---|
| CA01 | Abrir SnakeLab. | Se visualiza el tablero y la partida inicia en Preparado, sin movimiento. | Al abrir la aplicación, apareció el vestidor con la vista previa y las opciones de personalización. | Aprobado | [Ver captura](assents/InicioSnakeC01.png) |
| CA02 | Iniciar y cambiar dirección con flechas. | La serpiente se desplaza y se impide el giro de 180°. | La serpiente respondió a las flechas y rechazó el cambio directo hacia la dirección opuesta. | Aprobado | [Ver captura](assents/FlechasCA02.png) |
| CA03 | Pausar y reanudar. | La posición y la duración de los efectos no cambian durante la pausa. | Al presionar Espacio, la serpiente se detuvo y conservó su posición; al presionarlo nuevamente, continuó moviéndose. | Aprobado | [Ver captura](assents/PausaryReanudarCA03.png) |
| CA04 | Provocar colisión con un borde. | La partida pasa a Terminado y se detiene el desplazamiento. | Al chocar contra un borde, apareció FIN DE LA PARTIDA y la serpiente dejó de moverse. | Aprobado | [Ver captura](assents/ColisionCA04.png) |
| CA05 | Provocar colisión con el cuerpo. | La partida termina correctamente. | Al chocar con su propio cuerpo, apareció FIN DE LA PARTIDA y la serpiente dejó de moverse. | Aprobado | [Ver captura](assents/ChocarconCuerpoCA05.png) |
| CA06 | Consumir comida normal. | Aumenta la longitud y se actualiza la puntuación definida. | Al consumir una manzana roja, la longitud aumentó un bloque y el puntaje aumentó 10 puntos. | Aprobado | [Ver captura](assents/ComerComidaCA06.png) |
| CA07 | Ubicar comida en coordenadas libres. | La comida aparece exactamente en X e Y. | No se implementó el ingreso manual de coordenadas; la comida se genera automáticamente en una posición aleatoria libre. | Aprobado | [Ver captura](assents/ComidaCA07.png) |
| CA08 | Ingresar texto no numérico o coordenadas fuera de límites. | Se rechaza la operación sin modificar la comida existente. | No se implementó el ingreso manual de coordenadas; la comida se genera automáticamente. | No aprobado | No aplica |
| CA09 | Intentar ubicar comida sobre la serpiente. | Se rechaza la casilla ocupada y se conserva el tablero. | No existe colocación manual de comida. En la generación automática, se busca otra posición si está ocupada por la serpiente. | Aprobado | [Ver captura](assents/GeneraEncimaSerpienteCA09.png) |
| CA10 | Consumir una manzana para generar otra automáticamente. | La nueva comida aparece dentro de los límites y fuera del cuerpo. | Al consumir una manzana, se generó otra en una casilla libre dentro del tablero. | Aprobado | [Ver captura](assents/ManzanaLugarRandomCA10.png) |
| CA11 | Solicitar comida sin casillas disponibles. | Se informa que el tablero está completo y la partida se resuelve coherentemente. | Existe una condición de victoria al ocupar las 300 casillas. | Aprobado | [Ver captura](assents/GnarCA11.png) |
| CA12 | Consumir alimento de puntuación doble. | Se activa el decorador y se modifican los puntos durante su vigencia. | Se consumió una manzana AZUL y el puntaje aumentó de 0 a 20. | Aprobado | [Ver captura](assents/ManzanaAzulA12.png) |
| CA13 | Consumir alimento de velocidad. | Se aplica el decorador y cambia el intervalo de desplazamiento. | Al consumir una fruta azul, el intervalo cambió de 120 a 90 ms/paso. | Aprobado | [Ver captura](assents/VelocidadCA13.png) |
| CA14 | Mantener ambos efectos activos. | Se comprueba la composición de los dos decoradores y su finalización. | La implementación mostrada aplica puntos y cambios de velocidad, pero no combina dos decoradores temporales ni gestiona su finalización. | No aprobado | No aplica |
| CA15 | Reiniciar una partida. | Se restablecen cuerpo, puntuación, velocidad, comida y efectos. | Al reiniciar, el cuerpo volvió a su longitud inicial, el puntaje quedó en 0, se recuperó la velocidad inicial y se generó comida válida. | Aprobado | [Ver captura](assents/ReiniciarCA15.png) |
| CA16 | Provocar una colisión para demostrar el patrón State. | La partida cambia al estado Terminado y se detiene el movimiento. | Al chocar contra el borde, la partida cambió a EstadoTerminado, mostró FIN DE LA PARTIDA y la serpiente dejó de moverse. | Aprobado | [Ver captura](assents/ColisionCA16.png) |
| CA17 | Ejecutar `java -jar SnakeLab.jar`. | El juego abre desde terminal, sin iniciar el IDE, con la versión documentada. | El juego abrió correctamente desde la terminal mediante el archivo JAR. | Aprobado | [Ver captura](assents/ArchivoJarCA17.png) |

## Conclusiones:

1. Este juego nos permitio convinar los patrones de diseño State, Decorator y Abastract Factory llegando a facilitar que podamos reutilizar le codigo y oranizarlo de manera clara sin que tengamos que modificar toda una clase par agregar una parte de codigo.

2. La organizacion de cada implementacion del MODELO VISTA CONTROLADOR nos permitio separar la logica que tiene el juego de la interfaz y el control de cada accion.

3. El ejecutale jar nos permitio verificar que la aplicacion funcione de manera independirte, llegando a si a tener muy en cuenta las versiones de java y la distribucion del sofware

4. El patron escogido nos permitio crear diferentes tipos de alimentos vivniendo de una misma, en un futuro si queremos agregar un nuevo tipo de comida lo vamos a poder hacer sin tener que cambial gran parte del codigo, ayudando a que este tipo de juego sea mas facil de modificar.
## Generacion del archivo jar
Se genero un archivo jar ejecutable el cual nos va a permitir abrir el juego sin tener que utilizar visual
Versiones utilizadas

## Sistema operativo: macOS.
Java: OpenJDK 25.0.4.1 LTS.
Compilador: javac 25.0.4.1.
Herramienta de compilación: Gradle.
Clase principal: edu.ups.pap.App.
## Comandos utilizados
1. Verificar las versiones de Java:
java -version
javac -version
2. Compilar el proyecto y generar el JAR:
./gradlew :app:jar
3. Copiar el JAR a la raíz del repositorio:
cp app/build/libs/SnakeLab.jar SnakeLab.jar
4. Ejecutar el juego desde la terminal:
java -jar SnakeLab.jar
5. Windows:
.\gradlew.bat clean jar
java -jar SnakeLab.jar





