# DragBits — Propuesta de Proyecto Final

Juego de carreras / picadas en 2D — desarrollado en Java con LibGDX

**Fecha:** 17/06/2026

## Integrantes del grupo de trabajo
- Axel Anza Miguez
- Juan Ignacio Findlay
- Martin Sambon

---

## Índice
1. [Introducción](#1-introducción)
   - 1.1 [Objetivo](#11-objetivo)
   - 1.2 [Alcance](#12-alcance)
     - 1.2.1 [Alcance mínimo](#121-alcance-mínimo)
     - 1.2.2 [Alcance deseable](#122-alcance-deseable)
     - 1.2.3 [Modalidad en red](#123-modalidad-en-red)
   - 1.3 [Temas a investigar](#13-temas-a-investigar)
2. [Descripción de la propuesta](#2-descripción-de-la-propuesta)
   - 2.1 [Jugabilidad](#21-jugabilidad)
   - 2.2 [Técnicas de trabajo](#22-técnicas-de-trabajo)
     - 2.2.1 [Herramientas a utilizar](#221-herramientas-a-utilizar)
     - 2.2.2 [Etapas de desarrollo](#222-etapas-de-desarrollo)
     - 2.2.3 [División de tareas](#223-división-de-tareas)
   - 2.3 [Gráficos o bocetos ilustrativos](#23-gráficos-o-bocetos-ilustrativos)
3. [Aportes](#3-aportes)
4. [Aprobación](#4-aprobación)

---

## 1. Introducción

DragBits es un juego de carreras de picadas en 2D con un estilo pixel art inspirado en Pixel Car Racer, Gran Turismo 7 y Need For Speed, en el que el jugador deberá dominar el cambio de marchas, la aceleración y el uso del nitro mientras corre contra un rival para poder ganar. Se podrá correr en diversos tipos de carreras, legales e ilegales, donde se obtendrá dinero y experiencia para poder mejorar el auto o comprar uno nuevo y mejor para así poder ganar más fácilmente. Además de contar con un modo offline versus bots, se podrá jugar en LAN multijugador donde ahí vencerá el que mejor domine el cambio de marchas.

### 1.1 Objetivo

El objetivo del presente proyecto es desarrollar "DragBits", un videojuego de carreras de autos (carreras de picadas / drag racing), ambientado en una vista lateral 2D con estética pixel art, en la línea de títulos como Pixel Car Racer. El desarrollo se realizará en lenguaje Java 21, sobre el entorno de desarrollo IntelliJ IDEA, utilizando el framework LibGDX 1.14.2 para el manejo de gráficos, lógica de juego y recursos.

A diferencia de los juegos de carreras tradicionales, DragBits propone un sistema de control manual de la aceleración y del cambio de marchas mediante el uso del embrague, exigiendo al jugador mayor precisión y atención para lograr mejores tiempos de carrera, en lugar de depender de una caja de cambios automática.

El juego tendrá un modo multijugador en red local y un desarrollo que aplicará todos los conocimientos adquiridos durante la cursada de 6to año, abarcando materias como Programación sobre Redes, Desarrollo de Sistemas y Administración de Sistemas y Redes.

### 1.2 Alcance

#### 1.2.1 Alcance mínimo
- Mapa básico con una zona única de carreras, una tienda genérica para mejoras, y zona para multijugador.
- Carreras completamente funcionales.
- Sistema de cambio de marcha funcional con errores de cambio.
- Un auto otorgado al inicio.
- Tres bots rivales en cada tipo de carrera con un único nivel de dificultad.
- Mejoras de aceleración, velocidad máxima y nitro incluidas.
- Sistema de dinero y nivel con progresión.
- Modo multijugador en red local.
- HUD y menús con diseño básico.

#### 1.2.2 Alcance deseable
- Mapa completo y detallado con una zona propia para carreras legales, ilegales, tienda de autos, tienda de mejoras y zona multijugador.
- Más de tres autos adquiribles por el jugador.
- Cinco rivales en cada tipo de carrera con tres niveles de dificultad.
- Un jefe final.
- Categorías de mejora de aceleración, velocidad máxima, tracción, nitro, potencia del nitro y caja de cambios.
- HUD y menús detallados y con estilo único.
- Sonidos para los autos y música de fondo.
- Mini tutorial para explicar el cambio de marcha, funciones y mejoras.
- Sistema de rankings para modo multijugador.

#### 1.2.3 Modalidad en red
- Funcionará mediante una arquitectura cliente-servidor, donde el servidor será el encargado de coordinar la carrera, administrar la conexión de los jugadores, iniciar la carrera cuando ambos estén listos, recibir y filtrar la información de cada cliente (mostrando datos relevantes como el nombre de usuario), sincronizar la carrera y determinar al ganador. Los jugadores ejecutarán instancias cliente conectadas al servidor dentro de una red local LAN.
- El jugador decide a quién desafía y el servidor se encarga de coordinar la carrera y mostrar el resultado.
- Los cambios se ven reflejados en ambas pantallas a la vez, actualizando la posición de ambos autos de manera simultánea y el momento en que usa el nitro o pasa correctamente de marcha mediante un breve icono sobre el auto.
- La cámara del jugador sigue a su propio auto y el HUD muestra la información propia.
- Cada jugador elegirá el auto entre todos los disponibles en el juego (incluyendo los rivales del modo offline); esto será simplemente estético, todos los autos tendrán exactamente el mismo rendimiento para que la carrera sea de forma equitativa.
- La carrera se inicia a la vez cuando ambos jugadores están listos.
- El resultado se calculará según el que cruce la meta primero, además que al finalizar se mostrará en pantalla el tiempo realizado por cada jugador y el ganador.
- Si un jugador abandona se da como ganador al otro.

### 1.3 Temas a investigar

**Desarrollo del juego:**
- Uso e instalación de LibGDX e IntelliJ.
- Sistema de cambio de marchas.
- Optimizaciones para mayor fluidez.
- Programación de un rival que no sea muy superior o inferior que el jugador.
- Actualización en tiempo real para mostrar el vehículo que va adelante por HUD (por ejemplo: 1° posición: Jugador 2) sin utilizar muchos recursos.

**Red:**
- Modo multijugador en LAN.
- Arquitectura cliente-servidor.
- Sincronización en tiempo real para el inicio y durante la carrera.

**Organización:**
- Correcto uso de GitHub.

**Recursos:**
- Correcto manejo de sonidos, para que se escuche correctamente según la situación.

---

## 2. Descripción de la propuesta

### 2.1 Jugabilidad

1. El jugador iniciará con un mini menú que al darle a jugar lo enviará directamente al mapa, donde podrá acceder a las carreras y tiendas.
2. Al iniciar por primera vez contará con un auto básico sin mejoras; en caso de que el jugador inicie cuando ya adquirió un auto, se mostrará el mismo.
3. En el mapa aparecerá un icono clickeable para entrar a cada tipo de carrera; al elegir se mostrarán los rivales desbloqueados y la elección del nivel de dificultad.
4. Cuando el jugador esté listo tocará un botón que dará inicio a la secuencia de luces y cuando finalice se largará la carrera.
5. El jugador acelerará (tecla **S**) y cambiará de marcha de forma simultánea: para cambiar de marcha es necesario presionar el embrague (**espacio**) y, con las flechas del teclado, "mover" la palanca de cambios siguiendo una combinación específica de direcciones (por ejemplo, de punto muerto a primera: flecha izquierda y luego flecha arriba). Si el jugador comete tres errores de cambio durante una carrera, se romperá la caja de cambios: se pierde de forma instantánea la carrera y debe pagarse la reparación del vehículo.

   Las combinaciones de cambio son las siguientes:

   | Marcha inicial | Marcha objetivo | Combinación de teclas |
   |---|---|---|
   | N (punto muerto) | 1 | ← ↑ |
   | 1 | 2 | ↓ ↓ |
   | 2 | 3 | ↑ → ↑ |
   | 3 | 4 | ↓ ↓ |
   | 4 | 5 | ↑ → ↑ |

   Adicionalmente, el jugador podrá utilizar un botón de nitro (**shift izquierdo**) cuando lo adquiera, para obtener un impulso extra de velocidad.

6. Se tomará quien cruza la línea de meta primero para dar al ganador y, adicionalmente, se validará tomando el menor tiempo de largada a meta.
   - **A.** Si el jugador gana la carrera obtendrá dinero o experiencia (según el tipo de carrera) que será acorde al rival y la dificultad, además de un bonus por ganarle al rival por primera vez.
   - **B.** Si el jugador pierde o abandona la carrera desde el menú de pausa, no se otorgará ninguna recompensa.
   - **C.** Si el jugador falla demasiadas veces al pasar el cambio (tres errores máximos) se romperá la caja de cambios y se le cobrará una tarifa por el arreglo.
7. Para adquirir mejoras se accederá a la tienda de mejoras de forma igual que se accede a las carreras. Dentro habrá un árbol de mejoras para cada área; algunas solo se desbloquearán a cierto nivel, y el jugador elegirá qué mejora comprar. Las mejoras son las siguientes:
   - **A. Aceleración:** disminuye el tiempo que tarda el auto en alcanzar la velocidad máxima.
   - **B. Velocidad máxima:** aumenta la velocidad máxima del vehículo.
   - **C. Tracción:** disminuye el efecto de patinaje provocado por la aceleración.
   - **D. Nitro:** mejora la capacidad (duración/cantidad de uso) del nitro.
   - **E. Potencia del nitro:** mejora la potencia o el impulso que otorga el nitro.
   - **F. Caja de cambios:** disminuye el margen de error al realizar los cambios de marcha, pero aumenta su costo de reparación.

   Cabe destacar que si el nivel de aceleración es muy alto en relación con la tracción, el auto patinará; por lo tanto, será necesario mejorar también la tracción para aprovechar una aceleración elevada.

8. De la misma forma que la tienda de mejoras, el jugador tendrá una tienda de vehículos, donde podrá adquirir uno nuevo. Contará con un catálogo con una imagen, descripción y estadística del auto. Cada auto solo puede ser adquirido una vez.
9. Cuando el jugador tenga más de un auto, podrá elegir con cuál correr antes de iniciar la carrera. Como detalle adicional, se mostrará el auto con las mejores estadísticas primero.
10. Cuando el jugador venza a un rival en cualquier dificultad, se desbloquea el siguiente rival en el tipo de carrera.
11. Similar al tipo de carrera, el jugador tendrá una sección que al tocar lo enviará al modo multijugador, dentro será de la siguiente forma:
    1. Elegirá a qué jugador desafiar entre la lista de los jugadores en línea. El otro jugador decidirá si acepta o no el reto.
    2. Estarán disponibles todos los autos del juego (incluyendo los rivales). Todos los autos serán iguales en función del rendimiento, se podrá elegir entre todos los disponibles en el juego. De este modo se pone a prueba la habilidad del jugador para cambiar de marcha.
    3. El sistema de falla al pasar un cambio perjudica en la velocidad final y no destruye la caja de cambios.
    4. *(A definir)* Al finalizar una carrera se otorga o resta puntos según si gana o pierde, afectando esto a un ranking global con todos los usuarios.
12. Para salir, el jugador tendrá un botón arriba a la derecha que lo enviará al escritorio.

### 2.2 Técnicas de trabajo

#### 2.2.1 Herramientas a utilizar

Para el desarrollo de DragBits se utilizará el framework LibGDX, una librería de código abierto ampliamente utilizada para el desarrollo de videojuegos en Java, que provee herramientas para el renderizado 2D, la gestión de assets (sprites, audio, tilemaps) y el manejo de la lógica de entrada de usuario, sobre las cuales se construirán los sistemas propios del juego (control de marchas, economía, mejoras, IA de los bots, etc.). El desarrollo se llevará a cabo en el entorno IntelliJ IDEA.

Para la división de tareas se usará la metodología kanban usando Trello y GitHub para el control de versiones, de esta forma se podrá controlar quién finaliza una tarea y la versión publicada con los cambios.

#### 2.2.2 Etapas de desarrollo

1. Prototipo sin imágenes, HUD y menú. Se priorizará el sistema de cambio de marcha y aceleración.
2. Se añadirá un bot y se contará con una imagen del circuito y auto. Se buscará que el bot no supere demasiado al jugador o no sea extremadamente lento y poco desafiante.
3. Mapa simple con modos de carrera con 2 o 3 rivales y tienda general. Mejoras reducidas con su respectivo beneficio. Primer prototipo en red local de carreras contra otro jugador.
4. HUD simplificado y carreras contra bots completamente finalizadas. Carrera cliente-servidor en LAN funcional y sincronizada con mínimos detalles.
5. Mapa completo y árbol de mejoras completo, todos los rivales disponibles y tres autos adquiribles.
6. Primer testeo general del juego, incluyendo modo versus bots y carrera multijugador.
7. Modo multijugador con detalles y pantalla de resultados. Añadido del jefe final para el modo un jugador. Según los tiempos disponibles se añadirá el sistema de rankings.
8. Mejoras del HUD y detalles del modo multijugador.
9. Segundo testeo general y final del programa.
10. Añadido de detalles en funcionalidades e imágenes de ser necesario, como puede ser más rivales o autos adquiribles. Esta última etapa sería considerando el tiempo de entrega.

#### 2.2.3 División de tareas

- **Investigaciones:** Axel Anza.
- **Lógica del auto y marchas:** Axel Anza y Martin Sambon.
- **Sistema de carrera y meta:** Juan Ignacio Findlay.
- **Menús, mapa y HUD:** Juan Ignacio Findlay.
- **Sprites de los autos:** Martin Sambon.
- **Progresión/Mejoras:** Axel Anza.
- **Red/multijugador:** Martin Sambon con apoyo de Juan Ignacio Findlay.
- **Diseño de las tiendas:** Axel Anza.
- **Sonidos:** Juan Ignacio Findlay.
- **Testing:** Axel Anza y de ser posible otros compañeros.

### 2.3 Gráficos o bocetos ilustrativos

El estilo visual de DragBits se inspira en tres referencias principales:

- **Pixel Car Racer:** define la estética general del juego: vista lateral 2D, pixel art, y la estructura de las carreras.

  > _Referencia de Pixel Car Racer, utilizada para la estética general y la vista de la cámara._

  ><img width="396" height="222" alt="image" src="https://github.com/user-attachments/assets/385cab3a-8699-4cd7-ae72-3757d9887c60" />

  > _Referencia estética de Pixel Car Racer para el diseño general de los autos._
  >
  ><img width="283" height="581" alt="image" src="https://github.com/user-attachments/assets/a914c9ee-2835-4413-b68c-83892bc81081" />


- **Gran Turismo 7:** inspira el diseño del mapa/menú principal desde el cual se navega entre las distintas zonas del juego (carreras, tiendas, multijugador).

  > _Referencia de Gran Turismo 7 para la lógica que será aplicada en el mapa, iconos que al cliquear enviarán a una zona o lugar en específico._
  >
  > <img width="517" height="290" alt="image" src="https://github.com/user-attachments/assets/30fd3af7-154f-4681-ade3-a5c551a01744" />


- **Need For Speed:** se usará para la estética general del HUD y la paleta de colores del juego.

  > _Referencia del HUD de Need For Speed Unbound utilizada como guía para el estilo propio._
  >
  > <img width="302" height="218" alt="image" src="https://github.com/user-attachments/assets/e23b9c0b-456c-487e-9b68-b4463daccae6" />


**Enlaces:**

- Referencia 1 (minuto 2:45 a 3:02): [Pixel Car Racer](https://www.youtube.com/watch?v=czFV0mlvZOw) — se utiliza como referencia para la cámara lateral, la estética pixel art y la estructura de carrera.
- Referencia 2: [Need For Speed Unbound](https://www.youtube.com/watch?v=R_T82kMaOKM) — se utiliza como referencia para el HUD, velocidad, RPM, marcha y nitro.

**Bocetos:**

> _Generado mediante IA, será el estilo general utilizado para los vehículos._
>
> <img width="287" height="192" alt="image" src="https://github.com/user-attachments/assets/91e8e26d-b4de-463b-9e56-c91f2cc2622a" />

> _Generado mediante IA, se utilizará como una referencia para el diseño de las pistas, con la diferencia que será más largo y no se priorizará detalles como anuncios._
>
> <img width="517" height="269" alt="image" src="https://github.com/user-attachments/assets/6c0fa30f-bca8-4d63-8622-28b2539d0b72" />


> _Generado mediante IA, muestra la información que dará el HUD, mostrando velocidad, RPM, marcha y el nitro disponible._
>
> <img width="517" height="344" alt="image" src="https://github.com/user-attachments/assets/399fa383-a0ab-47b9-8416-1705151f0146" />


> _Generado mediante IA, es el estilo que poseerá el mapa. La pista es para las carreras legales, la avenida para las ilegales, la tienda de vehículos para adquirir vehículos nuevos, la tienda genérica para mejoras y el estacionamiento para el modo multijugador. Los iconos serán más representativos para cada parte, además de que esas zonas resaltarán sobre el resto._
>
> <img width="517" height="290" alt="image" src="https://github.com/user-attachments/assets/5cd8b918-c0d0-4d9b-af01-9c75a3e47adc" />


Tomando como referencia estos bocetos, se desarrolló un esquema simple y propio sobre cómo estará organizado la pantalla del juego:

> <img width="451" height="252" alt="image" src="https://github.com/user-attachments/assets/41742df9-c959-452b-ac96-bb003a028a21" />


- El semáforo de largada será colocado en el centro superior para que sea visible y no estorbe, y luego de finalizada la secuencia de luces e iniciada la carrera, desaparecerá.
- El HUD estará abajo a la derecha con colores que resalten sobre la pista para visualizar mejor. Al lado del velocímetro estará la posición de la palanca de cambios; sobre el indicador de velocidad, en colores rojo/amarillo/verde, se indicarán las RPM, y la barra superior azul/celeste indicará el nitro con su capacidad.
- Los autos estarán ubicados a la izquierda: el jugador estará debajo (violeta) y el rival arriba (rojo). Cada auto tendrá un diseño inspirado en un modelo real con estilo pixel art y detalles correspondientes.
- Adicionalmente, se añadirán detalles extras como tribunas, alambrado, líneas de separación de carriles, entre otros.

---

## 3. Aportes

El principal aporte de DragBits frente a otros juegos de carreras 2D es la incorporación de un sistema de control manual de cambios mediante combinaciones de teclas que simula el uso del embrague, agregando una capa de habilidad técnica poco frecuente en este género, combinando de esta forma varios estilos de los géneros de juegos de carreras (retro, arcade y realistas).

Asimismo, la combinación de un sistema de progresión por dinero/nivel con dos circuitos paralelos de carreras (legales e ilegales) introduce una dimensión estratégica adicional sobre qué tipo de carrera conviene priorizar en cada etapa del juego. Además, se debe tener el completo dominio sobre cómo pasar correctamente el cambio y usar el nitro en el mejor momento posible para mantenerse delante o cerca del rival.

También el modo multijugador contará con autos equitativos en rendimiento, priorizando que el jugador utilice eficazmente el acelerador, el cambio de marcha y el nitro; de esta forma liderará el ranking el jugador más hábil.

---

## 4. Aprobación

Esta sección deja constancia de la aceptación del tema propuesto.

**Firma:** ____________________

**Aclaración:** ____________________

**Fecha:** ____________________