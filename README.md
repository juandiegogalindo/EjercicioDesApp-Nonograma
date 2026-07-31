# Nonograma
 
Juego de lógica clásico (también conocido como Picross o Griddler) desarrollado en **Java** con interfaz gráfica **Swing**. El objetivo es descubrir una imagen oculta marcando casillas en una grilla de 10x10, a partir de un patrón predefinido. Cada error le cuesta una vida al jugador.
 
Proyecto desarrollado como trabajo en equipo para la materia de Desarrollo de Aplicaciones.
 
## Equipo de desarrollo
- Juan Diego Galindo - Quinto Semestre
- Juan Pablo Coronado - Quinto Semestre
- Sofía Torres - Quinto Semestre

## Cómo se juega
- La grilla es de 10x10 casillas.
- **Clic izquierdo**: marca la casilla como parte del dibujo (negro).
  - Si la casilla es correcta, se rellena.
  - Si es incorrecta, se pierde una vida.
- **Clic derecho**: marca la casilla como descartada (X), útil para señalar las casillas que no forman parte de la imagen.
  - Si la casilla realmente no forma parte del dibujo, se marca con una X.
  - Si sí formaba parte del dibujo, se pierde una vida.
- El jugador cuenta con **3 vidas**. Al perderlas todas, el juego termina.
- Al completar correctamente todas las casillas del patrón, se muestra un mensaje de victoria.
## Arquitectura del proyecto
El proyecto sigue una separación de responsabilidades en tres paquetes:
 
```
src/
├── mundo/
│   └── Nonograma.java          # Modelo: matriz que define el patrón/solución del juego
├── controlador/
│   └── Controlador.java        # Lógica de validación de movimientos y conteo de aciertos
└── interfaz/
    ├── InterfazApp.java        # Ventana principal (JFrame), punto de entrada de la app
    ├── PanelGrilla.java        # Panel interactivo de 10x10 casillas
    ├── PanelVidas.java         # Panel que muestra y actualiza las vidas restantes
    ├── PnlImagen.java          # Panel de imagen decorativa
    ├── PnlPistasHorizontales.java  # Panel de pistas numéricas por fila
    └── PnlPistasVerticales.java    # Panel de pistas numéricas por columna
```
 
## Tecnologías utilizadas
- **Lenguaje**: Java (compilado con Java 20)
- **Interfaz gráfica**: Swing (`JFrame`, `JPanel`, `JLabel`, `MouseListener`)
- **Gestión de proyecto**: Apache Ant (proyecto originado en NetBeans, incluye `build.xml` y `nbproject/`)
## Instalación y ejecución

 
### Con NetBeans (recomendado)
1. Clona el repositorio:
```bash
   git clone https://github.com/juandiegogalindo/DesarrolloAplicaciones-Nonograma.git
```
2. Abre la carpeta del proyecto desde NetBeans (`File > Open Project`).
3. Ejecuta el proyecto con `Run > Run Project` (o F6).
### Con Ant (línea de comandos)
1. Clona el repositorio y entra a la carpeta:
```bash
   git clone https://github.com/juandiegogalindo/DesarrolloAplicaciones-Nonograma.git
   cd DesarrolloAplicaciones-Nonograma
```
2. Compila y ejecuta con Ant:
```bash
   ant run
```
 
La clase principal del proyecto es `interfaz.InterfazApp`.
 
## Limitaciones conocidas
- Las rutas de las imágenes (`data/live.png`, `die.png`, `images.png`, `equis.png`, `chu.jpg`) están escritas como **rutas absolutas de Windows** dentro del código (por ejemplo `C:\Users\jdgal\OneDrive\...`). Esto significa que el juego solo cargará correctamente las imágenes en el equipo donde fue creado originalmente. Para ejecutarlo en otra máquina, es necesario actualizar esas rutas en `PanelGrilla.java`, `PanelVidas.java` y `Controlador.java`, idealmente reemplazándolas por rutas relativas a la carpeta `data/`.
- El patrón de la imagen a descubrir está fijo (hardcodeado) en `Nonograma.java`, por lo que actualmente el juego siempre presenta el mismo tablero.

## Captura de Pantalla
<img width="865" height="874" alt="image" src="https://github.com/user-attachments/assets/fe877149-24d3-4589-896f-d04ec61e94bd" />

