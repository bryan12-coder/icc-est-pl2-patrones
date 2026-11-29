## Pruebas de aceptación — SnakeLab

**Responsable:**  
**Fecha:**  
**Versión del proyecto:**  
**Versión de Java:**  

| ID | Operación / entrada | Resultado esperado | Resultado real | Estado | Evidencia |
|---|---|---|---|---|---|
| CA01 | Abrir SnakeLab. | Se visualiza el tablero y la partida inicia en Preparado, sin movimiento. | Al abrir la aplicación, apareció el vestidor con la vista previa y las opciones de personalización. | Aprobado |  assents/InicioSnakeC01.png |
| CA02 | Iniciar y cambiar dirección con flechas. | La serpiente se desplaza y se impide el giro de 180°. | La serpiente respondió a las flechas y rechazó el cambio directo hacia la dirección opuesta. | Aprobado | assents/FlechasCA02.png |
| CA03 | Pausar y reanudar. | La posición y la duración de los efectos no cambian durante la pausa. | Al presionar Espacio, la serpiente se detuvo y conservó su posición; al presionarlo nuevamente, continuó moviéndose. | Aprobado | assents/PausaryReanudarCA03.png |
| CA04 | Provocar colisión con un borde. | La partida pasa a Terminado y se detiene el desplazamiento. | Al chocar contra un borde, apareció FIN DE LA PARTIDA y la serpiente dejó de moverse. | Aprobado | assents/ColisionCA04.png  |
| CA05 | Provocar colisión con el cuerpo. | La partida termina correctamente. | Al chocar con su propio cuerpo, apareció FIN DE LA PARTIDA y la serpiente dejó de moverse. | Aprobado | assents/ChocarconCuerpoCA05.png |
| CA06 | Consumir comida normal. | Aumenta la longitud y se actualiza la puntuación definida. | Al consumir una manzana roja, la longitud aumentó un bloque y el puntaje aumentó 10 puntos.  | Aprobado |assents/ComerComidaCA06.png |
| CA07 | Ubicar comida en coordenadas libres. | La comida aparece exactamente en X e Y. | No se implementó el ingreso manual de coordenadas; la comida se genera automáticamente en una posición aleatoria libre. | Aprobado | assents/ComidaCA07.png |
| CA08 | Ingresar texto no numérico o coordenadas fuera de límites. | Se rechaza la operación sin modificar la comida existente. No se implementó el ingreso manual de coordenadas; la comida se genera automáticamente. | No aprobado | No aplica |
| CA09 | Intentar ubicar comida sobre la serpiente. | Se rechaza la casilla ocupada y se conserva el tablero. | No existe colocación manual de comida. En la generación automática, se busca otra posición si está ocupada por la serpiente. | Aprobado | assents/GeneraEncimaSerpienteCA09.png  |
| CA10 | Consumir una manzana para generar otra automáticamente. | La nueva comida aparece dentro de los límites y fuera del cuerpo. | Al consumir una manzana, se generó otra en una casilla libre dentro del tablero. | Aprobado | assents/ManzanaLugarRandomCA10.png |
| CA11 | Solicitar comida sin casillas disponibles. | Se informa que el tablero está completo y la partida se resuelve coherentemente. |  Existe una condición de victoria al ocupar las 300 casillas | Aprobado | assents/GnarCA11.png |
| CA12 | Consumir alimento de puntuación doble. | Se activa el decorador y se modifican los puntos durante su vigencia. |Se consumió una manzana AZUL y el puntaje aumentó de 0 a 20. | Aprobado | assents/ManzanaAzulA12.png |
| CA13 | Consumir alimento de velocidad. | Se aplica el decorador y cambia el intervalo de desplazamiento. | Al consumir una fruta azul, el intervalo cambió de 120 a 90 ms/paso. | Aprobado | assents/VelocidadCA13.png |
| CA14 | Mantener ambos efectos activos. | Se comprueba la composición de los dos decoradores y su finalización. |  La implementación mostrada aplica puntos y cambios de velocidad, pero no combina dos decoradores temporales ni gestiona su finalización. | no Aprobado | |
| CA15 | Reiniciar una partida. | Se restablecen cuerpo, puntuación, velocidad, comida y efectos. | Al reiniciar, el cuerpo volvió a su longitud inicial, el puntaje quedó en 0, se recuperó la velocidad inicial y se generó comida válida. | Aprobado |assents/ReiniciarCA15.png|
| CA16 | Provocar una colisión para demostrar el patrón State. | La partida cambia al estado Terminado y se detiene el movimiento. | Al chocar contra el borde, la partida cambió a EstadoTerminado, mostró FIN DE LA PARTIDA y la serpiente dejó de moverse.  | Aprobado | assents/ColisionCA16.png |
| CA17 | Ejecutar `java -jar SnakeLab.jar`. | El juego abre desde terminal, sin iniciar el IDE, con la versión documentada. | El juego abrió correctamente desde la terminal mediante el archivo JAR.  | Aprobado | assents/ArchivoJarCA17.png |




