---
title: Ficha técnica de las clases
---

[← Volver al inicio](./) · [Las clases, explicadas fácil](clases.html) · [Novedades](novedades.html)

# Ficha técnica de las clases · v0.2

Valores sacados del código de la versión v0.2. Son **valores de prototipo** y pueden cambiar en cada versión; los cambios se anotan en [Novedades](novedades.html).

**Unidades:**
- Las distancias van en *studs*, la unidad de Roblox. Un personaje mide unos 5 studs.
- Los tiempos van en segundos.
- El daño es el valor base en **Normal**, sin mejoras de equipo.
- En **Difícil**, los enemigos tienen ×1,26 de vida y hacen ×1,20 de daño.

## Reglas comunes

| Regla | Valor |
|---|---|
| Velocidad al caminar | 18 studs/s |
| Esquiva | 2 cargas · 5 s por carga · 0,30 s invulnerable |
| Carga de la definitiva | +1,55 % por segundo en combate (unos 65 s); se usa al 100 % |
| Combate activo | hasta 4,5 s después del último golpe dado o recibido |
| Recuperación entre salas | tras 6 s sin pelear, +10 % de vida por segundo |
| Punto de control | cura 35 % al llegar · reaparecer: 2,5 s (8 s contra el jefe) |
| Levantar a un aliado (jefe) | quedarse 1,7 s a menos de 7 studs · vuelve con 55 % de vida |
| Desbloqueos | Nivel 1: básico, H1 y esquiva · Nivel 2: H2 · Nivel 3: H3 · Nivel 5: definitiva · Niveles 6, 7 y 8: runas de H1, H2 y H3 |
| Grupo | hasta 4 jugadores · +5 % de XP y oro por compañero |

### Estados alterados

| Estado | Efecto | Duración |
|---|---|---|
| Ralentizado | −40 % de velocidad | 5 s |
| Congelado | no se mueve ni ataca | 1,5 s |
| Aturdido | no actúa | 1 s |
| Electrificado | recibe ×1,35 de daño de rayos | 5 s (3 s si viene del Tótem de tormenta) |
| Inmovilizado | no se mueve, pero puede atacar | según la habilidad |
| Quemado | daño cada 1 s | 4 s |

Contra el jefe, el control se reduce cada vez que se repite: empieza en ×0,65, cada repetición lo multiplica por 0,72, el mínimo es ×0,18 y se reinicia a los 14 s. Los élites y el jefe solo sufren la mitad de la inmovilización.

## Guerrero · tanque cuerpo a cuerpo

**Vida** 250 · **Recurso** Furia: empieza en 0, +9 al golpear, +13 al recibir daño y −12/s fuera de combate.

| Ranura | Habilidad | Recarga | Coste | Alcance / radio | Efecto |
|---|---|---|---|---|---|
| Pasiva | Sed de batalla | — | — | — | Con Furia ≥ 50, se cura el 22 % del daño que hace |
| Básico | Combo de acero | 0,56 | — | 10 | 3 golpes: 24 / 28 / 38; el tercero barre en arco |
| H1 | Embestida | 5 | — | 17 / 6 | 49 de daño, aturde · **golpe fuerte** |
| H2 | Grito de guerra | 8 | — | 25 | Provoca 4 s; recibe ×0,60 de daño. Jugando solo, +30 de Furia |
| H3 | Torbellino | 7 | 28 Furia | 10 | 4 giros de 24 cada 0,26 s · **golpe fuerte** |
| Esquiva | Embate de escudo | — | — | 13 | Avance que bloquea golpes de frente durante 0,52 s |
| Definitiva | Bastión | — | 100 % | 19 | 6 s: él y los aliados a menos de 19 studs reciben ×0,48 de daño |

- **Runas:**
  - Carga amplia: Embestida +4 de radio.
  - Grito protector: con el Grito recibe ×0,48 en vez de ×0,60.
  - Círculo de acero: Torbellino +4 de radio.
- **Legendarios:**
  - Vórtice de hierro: Torbellino atrae a los enemigos.
  - Huella de brasa: Embestida deja fuego, 9 de daño y 7 de quemadura.

## Chamán · apoyo y tótems

**Vida** 200 · **Recurso** Espíritu: empieza en 100 y recupera +8/s.

| Ranura | Habilidad | Recarga | Coste | Alcance / radio | Efecto |
|---|---|---|---|---|---|
| Pasiva | Vínculo ancestral | — | — | — | Curar a aliados carga la definitiva: 0,04 % por punto curado. Jugando solo, el daño la carga a la mitad |
| Básico | Rayo espiritual | 0,6 | — | 30 | 27 de daño; cada 3.º rayo rebota a otro enemigo a ≤ 15 studs con el 60 % |
| H1 | Tótem de sanación | 12 | 30 | 12 (en sus pies) | 8 s: cura 4 % de la vida máxima por segundo a los aliados en el área |
| H2 | Tótem de tormenta | 10 | 30 | 30 / 16 | 8 s: 1 rayo por segundo a los **2 enemigos más cercanos**, 26 de daño y electrifica 3 s |
| H3 | Raíces | 9 | 20 | 30 / 9 | 15 de daño e inmoviliza 1,5 s |
| Esquiva | Paso espiritual | — | — | 16 | Teletransporte corto |
| Definitiva | Espíritu ancestral | — | 100 % | 10 | 8 s: todo el grupo cura 3 %/s y hace ×1,20 de daño |

- **Máximo 2 tótems** a la vez.
- **Legendarios:**
  - Cielo desatado: el Tótem de tormenta lanza 2 rayos por segundo, pero dura 5 s.
  - Raíz que sana: las Raíces curan un 10 % a los aliados del área.

## Cazador · distancia con lobo

**Vida** 180 · **Recurso** Concentración: empieza en 100, recupera +12/s y +3 por acierto.

| Ranura | Habilidad | Recarga | Coste | Alcance / radio | Efecto |
|---|---|---|---|---|---|
| Pasiva | Marca de presa | — | — | — | Cada flecha suma 1 marca (máx. 5, dura 4 s); cada marca hace que el enemigo reciba +4 % de daño **de todo el grupo** |
| Mascota | Lobo | — | — | — | Vida: 60 % de la del Cazador. Muerde 12/s, corre a 21 studs/s y atrae a los enemigos a 8 studs. Revive a los 10 s |
| Básico | Disparo | 0,55 | — | 48 | 30 de daño. Mantenido 1 s: disparo cargado de 90 (15 de Concentración) |
| H1 | Trampa de cepo | 8 | 15 | 24 | 20 de daño e inmoviliza 2 s al primero que la pisa. Máx. 2 trampas, duran 30 s |
| H2 | ¡Ataca! | 7 | 20 | 32 | El lobo salta: 35 de daño y aturde |
| H3 | Lluvia de flechas | 9 | 30 | 40 / 9 | 3 s: 14 de daño cada 0,5 s y ralentiza |
| Esquiva | Voltereta | — | — | 12 | Salto con un disparo automático de 20 |
| Definitiva | Cacería | — | 100 % | 48 | 8 s: un disparo cada 0,3 s con flechas que atraviesan; el lobo crece ×1,5 y hace ×1,5 de daño |

- **Legendarios:**
  - Colmillo marcado: los mordiscos del lobo también suman marcas.
  - Lluvia con dientes: la Lluvia de flechas deja un cepo al terminar.

## Mago · daño en área y control

**Vida** 162 · **Recurso** Maná: empieza en 100 y recupera +6/s.

| Ranura | Habilidad | Recarga | Coste | Alcance / radio | Efecto |
|---|---|---|---|---|---|
| Pasiva | Sobrecarga | — | — | — | Cada 4.º hechizo seguido es crítico (×1,65) |
| Básico | Proyectil arcano | 0,64 | — | 42 | 31 de daño |
| H1 | Nova de escarcha | 4 | 14 | 14 (alrededor) | 32 de daño y ralentiza; si el enemigo ya iba lento, lo congela |
| H2 | Meteoro | 8 | 23 | 40 / 11 | Cae tras 1 s: 102 de daño y quema 9 por segundo |
| H3 | Cadena de relámpagos | 7 | 19 | 34 | 42 de daño; salta a 4 enemigos a ≤ 15 studs, ×0,84 en cada salto, y electrifica |
| Esquiva | Parpadeo | — | — | 22 | El teletransporte más largo |
| Definitiva | Tormenta arcana | — | 100 % | 40 / 17 | 6 s: 28 de daño cada 0,75 s y ralentiza |

- **Runas:**
  - Nova expansiva: Nova +4 de radio.
  - Cráter amplio: Meteoro +4 de radio.
  - Arco amplio: la Cadena salta +4 studs más lejos.
- **Legendarios:**
  - Gemelo celeste: cae un segundo Meteoro y cada uno hace el 60 %.
  - Corazón de hielo: la Nova congela directamente.

## Combos entre clases

| Combo | Condición exacta | Resultado |
|---|---|---|
| **Destrozar** | Un **golpe fuerte** (Embestida o Torbellino del Guerrero) a un enemigo congelado | Ese golpe hace ×2,4 de daño y rompe el congelamiento |
| **Descarga** | Un enemigo electrificado e inmovilizado a la vez (Raíces o Trampa de cepo) | Explosión de 60 de daño en un radio de 8; como mucho cada 2 s por enemigo |
| **Presa marcada** | Un enemigo llega a 5 marcas | Todo el grupo le hace +20 % de daño mientras dure la marca |
| **Espíritus en llamas** | El Meteoro cae dentro de un Tótem de tormenta | Los enemigos quemados también quedan electrificados |

Los combos nunca son necesarios para terminar el dungeon.
