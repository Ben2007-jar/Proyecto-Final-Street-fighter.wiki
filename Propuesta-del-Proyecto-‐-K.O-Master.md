# 🥊 K.O Master - Documentación Completa

**Un videojuego de pelea 2D que combina mecánicas clásicas con acción dinámica**

---

## 📋 Tabla de Contenidos

- [**Concepto y Trama**](#concepto-y-trama)
- [**Vista y Aspecto Gráfico**](#vista-y-aspecto-gráfico)
- [**Personajes**](#personajes)
- [**Controles del Juego**](#controles-del-juego)
- [**Mecánicas del Juego**](#mecánicas-del-juego)
- [**Reglas y Objetivos**](#reglas-y-objetivos)
- [**Mapas y Escenarios**](#mapas-y-escenarios)
- [**Especificaciones Técnicas**](#especificaciones-técnicas)

---

## Concepto y Trama

**K.O Master** es un videojuego de pelea en 2D con mecánicas clásicas de lucha ambientado en un entorno escolar. En este universo, dos profesores se enfrentan en intensos duelos donde cada uno posee una habilidad única que refleja su personalidad.

### Características Principales

- **Personajes únicos:** Cada luchador tiene su propio estilo y definitiva
- **Ambientación escolar:** Escenarios inspirados en la vida académica
- **Audio inmersivo:** Efectos de sonido personalizados por personaje

---

## Vista y Aspecto Gráfico

### Estilo Visual

El juego adopta un **estilo gráfico 2D** basandose en juegos clasicos. Los personajes y los escenarios seran basados en un ambiente real incluyendo diferentes efectos de inmersion agregando presencia al juego. 

---

## Personajes

> **Nota:** Los personajes descritos pueden estar sujetos a cambios durante el desarrollo.

### Ataques Básicos Universales

Todos los personajes comparten tres ataques fundamentales:

| Ataque | Función | Daño | Características |
|--------|---------|------|----------------|
| **Golpe** | Puñetazos consecutivos | Medio | Rápido, cadenas de combo |
| **Patada** | Ataque con empuje | Alto | Empuja al oponente, daño considerable |
| **Bloqueo** | Defensa cruzada | - | Reduce daño recibido |

---

### De Reyes

**Descripción:** Es un profesor robusto y amigable que esconde una fuerza impresionante detrás de su apariencia tranquila. Siempre va vestido con su característico buzo gris, joggings cómodos y zapatillas simples.

#### Audio
- **Ataques básicos:** Sonidos masculinos compartidos
- **Definitiva:** Audio único y personalizado

#### Habilidad Definitiva: "Dominio de Red"
- **Efecto:** Onda roja que inmoviliza al oponente
- **Duración:** Varios segundos de paralización
- **Daño:** Drenaje progresivo de energía
- **Estrategia:** Control de campo y presión temporal

**Apariencia visual:**

![Captura](https://github.com/user-attachments/assets/c4471a22-0859-4f87-b242-dd7734d2c8ca)

---

### Pardella

**Descripción:** Es una profesora con una fuerte presencia y segura de sí misma. Viste un elegante vestido rojo sencillo y su largo cabello rizado la caracteriza, proyectando autoridad y determinación.

#### Audio
- **Ataques básicos:** Sonidos femeninos compartidos
- **Definitiva:** Audio único y personalizado

#### Habilidad Definitiva: "Informe Final"
- **Efecto:** Ataque devastador con aturdimiento
- **Impacto:** Reduce las defensas del oponente
- **Daño:** Reducción significativa de vida
- **Estrategia:** Golpe decisivo para cambiar el rumbo del combate

**Apariencia visual:**

![Captura](https://github.com/user-attachments/assets/43cff80d-cd02-443c-8cdc-8c1335a20685)

---

## Controles del Juego

Los controles están diseñados para ser **simples y accesibles**, pero permiten ejecutar combos y técnicas avanzadas con facilidad.

### Jugador 1

| Acción | Tecla | Descripción |
|--------|-------|-------------|
| **Saltar** | `↑` | Movimiento vertical |
| **Agacharse** | `↓` | Posición baja |
| **Izquierda** | `←` | Movimiento horizontal |
| **Derecha** | `→` | Movimiento horizontal |
| **Golpe** | `P` | Ataque básico de puño |
| **Patada** | `O` | Ataque básico de pierna |
| **Bloqueo** | `I` | Defensa |
| **Definitiva** | `P + O` | Habilidad especial |

#### Combos Especiales (Mirando a la derecha)
- **`→ + O`:** Ataque en movimiento hacia adelante
- **`↓ + O`:** Ataque a corta distancia
- **`← + O`:** Ataque a distancia

### Jugador 2

| Acción | Tecla | Descripción |
|--------|-------|-------------|
| **Saltar** | `W` | Movimiento vertical |
| **Agacharse** | `S` | Posición baja |
| **Izquierda** | `A` | Movimiento horizontal |
| **Derecha** | `D` | Movimiento horizontal |
| **Golpe** | `F` | Ataque básico de puño |
| **Patada** | `G` | Ataque básico de pierna |
| **Bloqueo** | `H` | Defensa |
| **Definitiva** | `F + G` | Habilidad especial |

#### Combos Especiales (Mirando a la derecha)
- **`D + G`:** Ataque en movimiento hacia adelante
- **`S + G`:** Ataque a corta distancia
- **`A + G`:** Ataque a distancia

---

## Mecánicas del Juego

### Sistema de Combate

El combate se centra en la **estrategia rápida** y la **ejecución precisa** desde el jugador:

#### Mecánicas Principales
- **Ataques básicos:** Golpes y patadas estándar
- **Sistema de bloqueo:** Mitiga el daño recibido
- **Combos especiales:** Combinaciones de teclas para ataques únicos
- **Carga de definitiva:** Se activa tras realizar suficientes ataques
- **Efectos de impacto:** Retroalimentación visual y sonora

#### Sistema de Daño REVISAR ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
```
Golpe básico:     10-15 puntos
Patada básica:    15-20 puntos
Combo especial:   20-25 puntos
Definitiva:       30-50 puntos
```
---

## Reglas y Objetivos

### Objetivo Principal
**Derrotar al oponente** reduciendo su barra de vida a cero antes de ser derrotado.

### Sistema de Rondas

#### Formato de Juego
- **Victoria:** Mejor de 3 rondas (configurable a mejor de 5)
- **Vida inicial:** 100% al comenzar cada ronda
- **Condición de victoria:** Primer jugador en ganar 2 de 3 rondas

#### Estados Especiales
- **Estado crítico:** Se activa al bajar del 30% de vida
- **Indicador visual:** Alerta roja intermitente
- **Efectos:** Mayor velocidad de carga de definitiva

### Reglas del Combate
1. **Equidad:** Ambos jugadores inician con las mismas condiciones
2. **Reset:** La vida se restaura al 100% en cada nueva ronda
3. **Habilidades:** Todas las técnicas están disponibles desde el inicio a excepcion de la definitiva. 
4. **Tiempo:** Cada ronda tiene un límite de tiempo (99 segundos)
5. **Empate:** Si el tiempo se agota, gana quien tenga más vida

---

## Mapas y Escenarios

Los jugadores pueden elegir entre diversos mapas o seleccionar uno aleatoriamente. Todos los escenarios están **inspirados en la vida escolar real**:

### Diseño de Mapas
- **Estilo realista:** Recreación fiel de espacios educativos
- **Variedad visual:** Diferentes ambientaciones y atmósferas
- **Equilibrio:** Todos los mapas son funcionalmente equivalentes
- **Música temática:** Cada escenario tiene su banda sonora única

### Escenarios Disponibles REVISAR ⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
1. **Biblioteca:** Ambiente silencioso con estanterías de fondo
2. **Cafetería:** Zona colorida con mesas y sillas
3. **Gimnasio:** Espacio amplio con equipamiento deportivo
4. **Patio central:** Área exterior con jardines y bancos
5. **Laboratorio:** Ambiente académico con equipos científicos

### Aspecto visual:

![Captura](https://github.com/user-attachments/assets/29113db1-9793-4bd0-a91d-bfccea422802)

---

## Especificaciones Técnicas

### Requisitos del Sistema
- **Plataforma:** PC (Windows)
- **Motor:** LibGDX v1.13.5.1
- **Lenguaje:** Java
- **Controles:** Teclado (2 jugadores simultáneos)

---

**¡Gracias por tu interés en K.O Master!**

*¿Listo para demostrar quién es el verdadero maestro del K.O?*