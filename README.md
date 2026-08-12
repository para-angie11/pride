# PRIDE — Game Design Document

**Versión:** 0.1  
**Estado:** Diseño inicial  
**Plataforma objetivo:** Navegador web  
**Géneros:** Aventura 2D, combate, creación de personaje y colección

---

## 1. Visión general

### 1.1 Concepto

**PRIDE** es un juego web 2D centrado en la creación de un personaje femenino completamente personalizable, la exploración de un mundo dividido en zonas, el combate 1v1 inspirado en juegos como *The King of Fighters*, la colección de objetos y amuletos, y la creatividad mediante un sistema de dibujo.

El juego está pensado como un proyecto personal y especial para una persona creativa que disfruta de:

- Dibujar.
- La moda.
- El color rojo.
- Las piñas.
- Los juegos de pelea.
- Los juegos de colección.
- El dark fantasy.
- La estética Y2K.
- Los juegos de carreras arcade.

Las carreras quedan **fuera del juego web principal**. Podrían convertirse posteriormente en un juego independiente del mismo universo, posiblemente desarrollado en Godot.

### 1.2 Nombre

**PRIDE**

El nombre reemplaza al nombre provisional **BLINK**.

El nombre PRIDE es una referencia personal relacionada con el personaje favorito de la destinataria del juego. La referencia no debe explicarse de forma inmediata dentro del juego; puede funcionar como un detalle personal que ella reconozca.

### 1.3 Objetivos de diseño

PRIDE debe:

- Sentirse como un juego real y no solamente como una página web interactiva.
- Dar prioridad a la creación y personalización del personaje.
- Tener un combate sencillo de aprender pero suficientemente interesante para experimentar con combos y amuletos.
- Incentivar la exploración y la colección.
- Permitir que la jugadora cree sus propios dibujos.
- Tener suficiente contenido para unas pocas horas de primera partida.
- Ser rejugable.
- Incluir New Game+.
- Contener secretos y referencias personales relacionadas con la amistad entre la destinataria y el creador.

---

# 2. Identidad visual

## 2.1 Estilo

La dirección artística combina:

- Pixel art.
- Anime simplificado.
- Dark fantasy.
- Y2K.
- Elementos de moda.
- Interfaces inspiradas en videojuegos clásicos y estética digital.

Los personajes tendrán apariencia anime, pero sin exceso de detalle. La prioridad será que sean reconocibles, expresivos y viables de producir en pixel art.

## 2.2 Paleta de colores

PRIDE tendrá una restricción visual estricta.

### Colores permitidos

- Negro.
- Blanco.
- Escala de grises.
- Rojo.
- Dorado/amarillo dorado.

### Regla

**No utilizar otros colores.**

Esta regla debe aplicarse a:

- Personajes.
- Escenarios.
- Interfaz.
- Efectos.
- Amuletos.
- Objetos.
- Ilustraciones.
- Sistema de dibujo.
- Partículas.

Por ejemplo, un efecto de fuego utilizará rojo y dorado, no naranja.

## 2.3 Contraste visual

La estética debe poder alternar entre:

- Alegre.
- Extraña.
- Y2K.
- Oscura.
- Fantástica.
- Misteriosa.

El juego no debe ser completamente oscuro a pesar de sus elementos dark fantasy.

---

# 3. Protagonista

## 3.1 Concepto

La protagonista es una mujer creada completamente por la jugadora.

No tendrá nombre predeterminado.

La jugadora decidirá:

- Nombre.
- Apariencia.
- Ropa.
- Accesorios.
- Estilo.
- Amuletos.

La protagonista será denominada provisionalmente como **Dreamer** dentro de documentación y sistemas internos, pero el nombre visible para la jugadora será el que ella elija.

## 3.2 Creación del personaje

El creador de personaje debe permitir modificar, como mínimo:

### Apariencia

- Cabello.
- Color del cabello.
- Ojos.
- Rostro.
- Expresión.
- Tono de piel.
- Tipo/proporciones corporales.

### Ropa

- Top/camiseta.
- Pantalón/falda.
- Zapatos.
- Chaqueta.
- Otros elementos de vestuario.

### Accesorios

- Pendientes.
- Collares.
- Pulseras.
- Gafas.
- Otros accesorios.

El sistema podrá ampliarse posteriormente.

## 3.3 Personaje jugable

El personaje creado no será únicamente un avatar visual.

Será el personaje utilizado durante:

- Exploración.
- Combate.
- Pantallas de colección.
- Posibles escenas.
- Futuras expansiones.

---

# 4. Sistema de combate

## 4.1 Filosofía

El combate será 2D y estará inspirado en juegos de lucha como **The King of Fighters**, pero simplificado para ser viable en navegador.

No se busca reproducir la complejidad de un fighting game comercial.

El objetivo es crear:

- Controles fáciles de entender.
- Combos satisfactorios.
- Ataques especiales.
- Diferentes estilos de combate mediante amuletos.
- Espacio suficiente para experimentar.

## 4.2 Controles base

| Tecla | Acción |
|---|---|
| `A` | Moverse a la izquierda |
| `D` | Moverse a la derecha |
| `W` | Saltar |
| `S` | Agacharse |
| `J` | Ataque ligero |
| `K` | Ataque fuerte |
| `L` | Ataque especial |
| `SHIFT` | Dash |
| `SPACE` | Bloqueo, sujeto a pruebas de jugabilidad |

Los controles podrán ajustarse durante el desarrollo si las pruebas muestran que otra distribución funciona mejor.

## 4.3 Ataques

El personaje tendrá inicialmente:

- Ataque ligero.
- Ataque fuerte.
- Ataques aéreos.
- Ataques especiales.
- Defensa/bloqueo.
- Dash.
- Super/movimiento de alto impacto.

La cantidad definitiva de movimientos queda pendiente de balance.

## 4.4 Combos

El sistema utilizará combinaciones de ataques.

Ejemplo:

`J → J → K`

Combo básico.

`J → J → K → L`

Combo extendido.

Los movimientos direccionales podrán utilizarse para ataques especiales:

`↓ → → + L`

El movimiento ejecutado dependerá del amuleto equipado.

## 4.5 Sistema de entrenamiento

Se considera incluir un **Training Mode** para practicar:

- Movimiento.
- Ataques.
- Combos.
- Especiales.
- Uso de amuletos.

Su implementación queda pendiente.

---

# 5. Sistema de amuletos

## 5.1 Concepto

Los amuletos son uno de los sistemas centrales de PRIDE.

No funcionan como armas.

Son objetos mágicos que modifican las habilidades y el estilo de combate del personaje.

## 5.2 Función

Un amuleto puede:

- Reemplazar un ataque especial.
- Aumentar el daño.
- Modificar la velocidad.
- Alterar la defensa.
- Cambiar propiedades de los ataques.
- Añadir habilidades.
- Cambiar la forma de jugar.

## 5.3 Ejemplos conceptuales

### Flame Heart

**Rareza:** Rare

**Efecto:** reemplaza el ataque especial por un ataque de fuego.

**Movimiento:** Flame Shot.

Visualmente utiliza rojo y dorado.

### Golden Fist

**Rareza:** Rare

**Efecto:** aumenta considerablemente el daño físico.

Puede sustituir la posibilidad de utilizar el ataque de fuego de Flame Heart.

**Movimiento:** Golden Breaker.

## 5.4 Filosofía de diseño

Los amuletos no deben reducirse a:

> "Rareza más alta = más daño."

Un amuleto de rareza baja puede ser muy útil dependiendo de la configuración del personaje.

La intención es crear diferentes **builds**.

Ejemplos conceptuales:

- Build física.
- Build de magia.
- Build rápida.
- Build defensiva.
- Build basada en combos.
- Build híbrida.

## 5.5 Rarezas

Rarezas previstas:

1. Common
2. Uncommon
3. Rare
4. Epic
5. Legendary
6. ???

La última categoría puede utilizarse para objetos especiales o secretos.

## 5.6 Lista definitiva

La lista completa de amuletos queda pendiente de diseño.

Cada amuleto deberá definir:

- Nombre.
- Rareza.
- Diseño.
- Habilidad.
- Movimiento asociado.
- Efectos secundarios, si existen.
- Forma de obtención.
- Zona donde aparece.
- Si se conserva en New Game+.

---

# 6. Sistema de colecciones

Las colecciones serán pocas categorías grandes con muchos objetos dentro.

## 6.1 Fashion

Incluye:

- Ropa.
- Zapatos.
- Accesorios.
- Otros elementos de personalización.

## 6.2 Charms

Incluye todos los amuletos encontrados.

## 6.3 Creatures

Incluye enemigos y personajes/seres descubiertos.

## 6.4 Art

Incluye:

- Dibujos creados por la jugadora.
- Ilustraciones desbloqueadas.
- Otros elementos artísticos coleccionables.

## 6.5 Memories

Colección especial destinada a:

- Secretos.
- Referencias personales.
- Recuerdos.
- Contenido relacionado con la amistad entre la destinataria y el creador.

Esta categoría debe diseñarse cuidadosamente para que sus referencias tengan significado personal.

---

# 7. Sistema de dibujo

## 7.1 Concepto

PRIDE tendrá una zona dedicada a la creatividad llamada provisionalmente:

**The Atelier**

En ella la jugadora podrá crear dibujos mediante un canvas.

## 7.2 Herramientas previstas

- Lápiz.
- Pincel.
- Borrador.
- Tamaño de herramienta.
- Selector de color.
- Deshacer.
- Limpiar.
- Guardar.

## 7.3 Restricción de color

El editor de dibujo deberá respetar la paleta de PRIDE:

- Negro.
- Blanco.
- Grises.
- Rojo.
- Dorado.

No se permitirán colores fuera de la estética del juego.

## 7.4 Coleccionables creados por la jugadora

Cuando termine un dibujo podrá:

1. Guardarlo.
2. Ponerle un nombre.
3. Registrarlo en la colección Art.

Ejemplo:

> **ANGRY PINEAPPLE**  
> Created by: [nombre de la jugadora]

Los dibujos podrán aparecer posteriormente dentro del mundo del juego.

## 7.5 Desarrollo futuro

Se puede estudiar que los dibujos creados por la jugadora aparezcan como:

- Decoración.
- Coleccionables.
- Elementos de escenarios.
- Objetos dentro del mundo.
- Referencias durante determinadas escenas.

---

# 8. Mundo y zonas

PRIDE no tendrá un mundo abierto gigante.

El mundo estará dividido en zonas independientes.

Esto reduce la complejidad técnica y permite que cada zona tenga identidad propia.

## 8.1 Pineapple Paradise

Zona alegre y relacionada con la piña.

Funciones principales:

- Exploración.
- Coleccionables.
- Elementos humorísticos.
- Primeros contenidos del juego.

## 8.2 Crimson Garden

Zona de estética dark fantasy.

Funciones principales:

- Combates.
- Enemigos.
- Progresión de dificultad.
- Posibles jefes.

## 8.3 Neon City

Zona con estética Y2K/cyber.

Funciones principales:

- Moda.
- Personajes.
- Coleccionables.
- Elementos visuales Y2K.

## 8.4 The Atelier

Zona creativa.

Funciones principales:

- Sistema de dibujo.
- Creación de arte.
- Contenido relacionado con creatividad.

## 8.5 Dream Castle

Zona final y más misteriosa.

Funciones previstas:

- Historia.
- Contenido avanzado.
- Secretos.
- Posibles jefes finales.
- Contenido especial de New Game+.

---

# 9. Enemigos y personajes

## 9.1 Dirección

Los enemigos todavía no están diseñados.

Deberán compartir la identidad visual de PRIDE:

- Pixel art.
- Estilo anime simplificado.
- Paleta de PRIDE.
- Elementos de fantasía, Y2K o estética relacionada con la zona.

No se pretende utilizar enemigos genéricos sin relación con el universo.

## 9.2 Colección

Los enemigos y personajes descubiertos podrán registrarse en:

**Collection → Creatures**

## 9.3 Diseño pendiente

Queda pendiente:

- Lista de enemigos.
- Diseño visual.
- Movimientos.
- Patrones de ataque.
- Estadísticas.
- Rarezas, si se utilizan.
- Jefes.
- Recompensas.

---

# 10. Progresión

## 10.1 Ritmo

La progresión será de velocidad media.

No se busca:

- Una experiencia excesivamente grindy.
- Desbloqueos demasiado rápidos.
- Una campaña excesivamente larga.

## 10.2 Duración objetivo

La primera partida debería durar aproximadamente:

**2–4 horas**, dependiendo de cuánto explore y coleccione la jugadora.

## 10.3 Estructura general

La progresión podrá seguir una estructura similar a:

**Explorar → encontrar objetos → combatir → conseguir amuletos → desbloquear nuevas posibilidades → avanzar a otra zona → enfrentar desafíos mayores.**

## 10.4 Coleccionismo

La exploración deberá recompensar al jugador con:

- Ropa.
- Accesorios.
- Amuletos.
- Arte.
- Personajes/creatures.
- Memories.
- Otros objetos que puedan añadirse posteriormente.

---

# 11. New Game+

PRIDE tendrá un sistema de **New Game+** inspirado conceptualmente en Dark Souls.

## 11.1 Desbloqueo

Después de completar el juego:

> **NEW GAME+ UNLOCKED**

## 11.2 Elementos que podrían conservarse

- Colección.
- Ropa.
- Amuletos.
- Dibujos.
- Determinados desbloqueos.

La lista definitiva queda pendiente.

## 11.3 Cambios

New Game+ deberá incluir:

- Enemigos más fuertes.
- Mayor dificultad.
- Posibles versiones nuevas o mejoradas de amuletos.
- Contenido exclusivo.
- Posibles secretos adicionales.

## 11.4 Objetivo

New Game+ debe proporcionar una razón real para volver a jugar, no ser simplemente una repetición más difícil.

---

# 12. Secretos y referencias personales

Esta es una parte especialmente importante del proyecto.

Los secretos estarán relacionados con la amistad entre el creador y la destinataria.

No deben ser referencias genéricas.

Pueden incluir:

- Frases.
- Chistes internos.
- Objetos.
- Lugares.
- Personajes.
- Nombres.
- Combinaciones de botones.
- Habitaciones secretas.
- Dibujos.
- Descripciones de objetos.
- Eventos especiales.

## 12.1 Memories

Los secretos importantes podrán registrarse en:

**Collection → Memories**

## 12.2 Filosofía

El juego no debe explicar inmediatamente que estas cosas son referencias personales.

La intención es que la destinataria pueda descubrirlas y pensar:

> "Espera... esto es por nosotros."

Las referencias concretas serán diseñadas posteriormente con información proporcionada por el creador.

---

# 13. Habitación personal

El concepto de una habitación personal queda reservado como una posible expansión futura.

La idea es que la protagonista pueda tener una habitación que se vaya llenando con:

- Coleccionables.
- Dibujos.
- Trofeos.
- Decoraciones.
- Objetos.
- Recuerdos.

No forma parte del alcance inicial de PRIDE.

---

# 14. Juego de carreras independiente

Los juegos de carreras arcade son un gusto de la destinataria, especialmente juegos como Bomberman Kart.

Sin embargo, un sistema de carreras complejo no formará parte del juego web principal.

En el futuro podría desarrollarse:

**PRIDE: KART**

como proyecto independiente.

Posible tecnología:

**Godot**

El juego podría compartir:

- Personajes.
- Estética.
- Objetos.
- Universo.
- Referencias.

Este proyecto queda fuera del alcance de PRIDE v0.1.

---

# 15. Audio

El sistema de audio todavía está pendiente de diseño.

Deberá contemplar:

- Música de menú.
- Música de cada zona.
- Música de combate.
- Música de jefes.
- Sonidos de ataques.
- Sonidos de impactos.
- Sonidos de amuletos.
- Sonidos de interfaz.
- Sonidos de desbloqueos.
- Sonidos del sistema de dibujo.

La música y los efectos deberán respetar la identidad general de PRIDE.

---

# 16. Tecnología

## 16.1 Plataforma

**Navegador web**

El juego deberá poder ejecutarse sin instalación.

## 16.2 Tecnologías principales

### HTML

Estructura de la aplicación y elementos de interfaz.

### CSS

- UI.
- Menús.
- Animaciones.
- Estética Y2K.
- Presentación general.

### JavaScript

Lógica principal del juego.

### Phaser.js

Motor/framework 2D para:

- Escenas.
- Combate.
- Movimiento.
- Animaciones.
- Colisiones.
- Gestión de sprites.
- Estructura del juego.

### HTML Canvas

Sistema de dibujo y otras funciones gráficas que requieran canvas.

### IndexedDB

Guardado local de:

- Progreso.
- Personaje.
- Colecciones.
- Amuletos.
- Dibujos.
- Desbloqueos.

## 16.3 Backend

No habrá backend inicialmente.

La primera versión será local y podrá funcionar sin servidor.

En el futuro podría añadirse backend para:

- Cuentas.
- Sincronización.
- Guardado remoto.
- Estadísticas.
- Otras funciones online.

---

# 17. Arquitectura conceptual

Una posible estructura inicial:

```text
PRIDE/
│
├── index.html
├── package.json
│
├── src/
│   ├── main.js
│   │
│   ├── scenes/
│   │   ├── BootScene.js
│   │   ├── MainMenuScene.js
│   │   ├── CharacterCreatorScene.js
│   │   ├── WorldScene.js
│   │   ├── BattleScene.js
│   │   ├── CollectionScene.js
│   │   ├── AtelierScene.js
│   │   └── NewGamePlusScene.js
│   │
│   ├── combat/
│   ├── character/
│   ├── charms/
│   ├── collection/
│   ├── drawing/
│   ├── save/
│   └── data/
│
├── assets/
│   ├── characters/
│   ├── enemies/
│   ├── environments/
│   ├── charms/
│   ├── fashion/
│   ├── ui/
│   ├── effects/
│   └── audio/
│
└── docs/
    └── PRIDE_GDD.md
```

Esta estructura es provisional y puede cambiar durante el desarrollo.

---

# 18. Alcance inicial

La primera versión jugable debería concentrarse en demostrar el núcleo del juego.

## MVP

### Creación

- [ ] Crear personaje.
- [ ] Elegir nombre.
- [ ] Personalizar apariencia básica.
- [ ] Equipar ropa básica.

### Combate

- [ ] Movimiento.
- [ ] Ataque ligero.
- [ ] Ataque fuerte.
- [ ] Salto.
- [ ] Agacharse.
- [ ] Bloqueo.
- [ ] Dash.
- [ ] Especial.
- [ ] Combos.
- [ ] Un enemigo funcional.

### Amuletos

- [ ] Sistema de equipamiento.
- [ ] Al menos varios amuletos funcionales.
- [ ] Un amuleto que cambie el ataque especial.
- [ ] Un amuleto que modifique estadísticas.

### Mundo

- [ ] Una zona jugable.
- [ ] Exploración.
- [ ] Coleccionables.

### Colección

- [ ] Fashion.
- [ ] Charms.
- [ ] Creatures.
- [ ] Art.
- [ ] Memories, aunque inicialmente pueda estar vacía.

### Arte

- [ ] Canvas.
- [ ] Herramientas básicas.
- [ ] Paleta limitada.
- [ ] Guardado de dibujos.

### Guardado

- [ ] Guardado local.
- [ ] Carga del progreso.

---

# 19. Contenido pendiente

Los siguientes elementos todavía necesitan diseño.

## Alta prioridad

- [ ] Diseño definitivo del creador de personaje.
- [ ] Sistema exacto de sprites del personaje.
- [ ] Sistema de animaciones.
- [ ] Sistema definitivo de combate.
- [ ] Sistema de vida y daño.
- [ ] Sistema de energía/super.
- [ ] Sistema de bloqueo.
- [ ] Sistema de colisiones.
- [ ] Número de espacios para amuletos.
- [ ] Lista inicial de amuletos.
- [ ] Rarezas de los amuletos.
- [ ] Habilidades de los amuletos.
- [ ] Diseño visual de los amuletos.
- [ ] Primer enemigo.
- [ ] Primer jefe.
- [ ] Primer mapa/zona.

## Prioridad media

- [ ] Sistema completo de colecciones.
- [ ] Editor de dibujo.
- [ ] Sistema de recompensas.
- [ ] Sistema de progresión.
- [ ] New Game+.
- [ ] Música.
- [ ] Efectos de sonido.
- [ ] Historia principal.
- [ ] NPCs.

## Prioridad posterior

- [ ] Secretos personales.
- [ ] Memories.
- [ ] Habitación personal.
- [ ] Contenido adicional.
- [ ] Posible backend.
- [ ] PRIDE: KART.

---

# 20. Principios de diseño

Durante el desarrollo de PRIDE se deberán mantener estas reglas:

### 1. La protagonista pertenece a la jugadora

El personaje debe sentirse creado por ella y no impuesto por el juego.

### 2. Los amuletos deben importar

Los amuletos deben modificar realmente la forma de jugar, no ser simples objetos coleccionables.

### 3. Coleccionar debe ser divertido

Encontrar un objeto debe generar curiosidad y recompensa.

### 4. La estética debe ser consistente

La paleta negro/grises/rojo/dorado es una regla fundamental.

### 5. El juego debe ser viable

No intentar convertir PRIDE en un RPG gigantesco.

### 6. La creatividad es parte del gameplay

El sistema de dibujo debe sentirse como una mecánica real y no como una función decorativa.

### 7. La rejugabilidad debe tener propósito

New Game+ y diferentes amuletos deben ofrecer razones para volver a jugar.

### 8. Los secretos deben sentirse personales

Las referencias a la amistad deben ser significativas para la destinataria.

### 9. El juego debe poder crecer

El diseño debe permitir añadir nuevas zonas, amuletos, enemigos, ropa y contenido sin tener que reconstruir todo el proyecto.

---

# 21. Estado del proyecto

**PRIDE se encuentra actualmente en fase de preproducción.**

La visión general, estética, estructura de juego, sistemas principales y tecnología base están definidos.

El siguiente paso recomendado es diseñar en detalle:

1. **El sistema de creación de personaje.**
2. **El sistema de combate.**
3. **Los primeros amuletos.**
4. **El primer enemigo.**
5. **La primera zona.**

Una vez definidos esos elementos, se puede comenzar el prototipo técnico.

---

## Registro de cambios

### v0.1
- Se estableció el nombre **PRIDE**.
- Se descartó el nombre provisional BLINK.
- Se eliminó el sistema de carreras del juego web principal.
- Se reservó la idea de carreras para un posible proyecto independiente en Godot.
- Se estableció pixel art como estilo visual.
- Se estableció la paleta negro/grises/rojo/dorado.
- Se estableció el estilo anime simplificado.
- Se definió a la protagonista como personaje femenino completamente personalizable.
- Se estableció el combate inspirado en The King of Fighters.
- Se definieron los controles base.
- Se estableció el sistema de combos.
- Se establecieron los amuletos como modificadores principales del combate.
- Se establecieron las colecciones Fashion, Charms, Creatures, Art y Memories.
- Se estableció el sistema de dibujo.
- Se definieron las cinco zonas principales.
- Se estableció una duración inicial aproximada de 2–4 horas.
- Se estableció New Game+ como sistema de rejugabilidad.
- Se establecieron secretos relacionados con la amistad entre el creador y la destinataria.
- Se estableció HTML/CSS/JavaScript + Phaser.js + Canvas + IndexedDB como base tecnológica.
- Se dejó la habitación personal como contenido futuro.
