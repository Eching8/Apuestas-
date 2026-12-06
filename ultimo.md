# Props NBA 2026-12-06

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 37 de 21
- ✅ Props de línea principal: muestra: 694 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 65.1% vs prometido 67.7%
- ✅ Picks seguros: muestra: 849 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 88.5% vs prometido 86.6%
- ⬜ Props con cuota: beneficio positivo: -9.68 u en 694
- ✅ Combinadas: muestra: 304 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.8% vs prometido 33.9%

## Seguimiento: combinadas de prueba del 2026-12-05

Ganadas 3 de 3 liquidadas.

**Combinada segura B (principales)** — ✅ GANADA (prob. 47%, cuota 2.06)
  - ✅ Cedric Coward: más de 0.5 robos → 1
  - ✅ Paul George: menos de 0.5 tapones → 0

**Segura cuota 2+** — ✅ GANADA (prob. 47%, cuota 2.06)
  - ✅ Cedric Coward: más de 0.5 robos → 1
  - ✅ Paul George: menos de 0.5 tapones → 0

**Bet builder (Boston Celtics @ Detroit Pistons)** — ✅ GANADA (prob. 34%)
  - ✅ Ausar Thompson: más de 8.5 puntos → 18
  - ✅ Derrick White: más de 2.5 asistencias → 8
  - ✅ Kevin Huerter: más de 1.5 asistencias → 3
  - ✅ Daniss Jenkins: más de 0.5 triples → 4

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 18 | 12 | 67% | 64% | - |
| Bet builder | 116 | 49 | 42% | 39% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 31 | 18 | 58% | 47% | +6.40 u en 31 |
| Segura cuota 3+ | 25 | 12 | 48% | 34% | +11.61 u en 25 |
| Segura cuota 5+ | 21 | 3 | 14% | 21% | -6.36 u en 21 |
| Doble de bet builders | 28 | 5 | 18% | 19% | - |
| Combinada segura B (principales) | 31 | 12 | 39% | 27% | +7.04 u en 31 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Washington Wizards @ New York Knicks + Sacramento Kings @ Denver Nuggets

Probabilidad de acertar los dos bet builders: **24%** (1 de cada 4); cuota justa **4.18**.

**Washington Wizards @ New York Knicks** — acertar las 4: **53%**, cuota justa 1.89

- Kyshawn George 3+ asistencias (75%; esperado 4.0; últ. 10: 9/10)
- Trae Young 1+ triples (83%; esperado 2.1; últ. 10: 9/10)
- Karl-Anthony Towns 1+ triples (85%; esperado 2.0; últ. 10: 10/10)

**Sacramento Kings @ Denver Nuggets** — acertar las 4: **45%**, cuota justa 2.22

- Christian Braun 2+ asistencias (75%; esperado 2.8; últ. 10: 9/10)
- Darius Acuff Jr. 2+ triples (75%; esperado 2.8; últ. 10: 9/10)
- De'Andre Hunter 1+ triples (79%; esperado 1.9; últ. 10: 8/10)

**Milwaukee Bucks @ Utah Jazz** — acertar las 4: **36%**, cuota justa 2.77

- Keyonte George 5+ asistencias (75%; esperado 6.8; últ. 10: 7/10)
- Darryn Peterson 3+ asistencias (78%; esperado 4.5; últ. 10: 8/10)
- Jaime Jaquez Jr. 2+ asistencias (82%; esperado 3.4; últ. 10: 9/10)
- Tyler Herro 2+ triples (76%; esperado 3.0; últ. 10: 8/10)

**Orlando Magic @ Cleveland Cavaliers** — acertar las 4: **36%**, cuota justa 2.80

- Peyton Watson 1+ triples (74%; esperado 1.4; últ. 10: 9/10)
- James Harden 2+ triples (75%; esperado 2.7; últ. 10: 9/10)
- Wendell Carter Jr. 7+ rebotes (78%; esperado 9.2; últ. 10: 8/10)
- Sam Merrill 1+ triples (83%; esperado 2.0; últ. 10: 9/10)

**Los Angeles Lakers @ Oklahoma City Thunder** — acertar las 4: **35%**, cuota justa 2.88

- Aday Mara 9+ puntos (73%; esperado 11.5; últ. 10: 10/10)
- Shai Gilgeous-Alexander 28+ puntos (75%; esperado 31.9; últ. 10: 10/10)
- Ajay Mitchell 3+ asistencias (78%; esperado 4.3; últ. 10: 10/10)
- Bennett Stirtz 1+ triples (80%; esperado 1.8; últ. 10: 8/10)

**Phoenix Suns @ Houston Rockets** — acertar las 4: **30%**, cuota justa 3.38

- Amen Thompson 2+ asistencias (72%; esperado 3.1; últ. 10: 8/10)
- Miles Bridges 11+ puntos (73%; esperado 13.5; últ. 10: 9/10)
- Jabari Smith Jr. 10+ puntos (73%; esperado 13.1; últ. 10: 8/10)
- Alperen Sengun 5+ asistencias (74%; esperado 6.6; últ. 10: 7/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Phoenix Suns @ Houston Rockets | **Amen Thompson: más de 19.5 pts+reb+ast** | **79%** | 1.27 | 26.4 | 10/10 |
| Orlando Magic @ Cleveland Cavaliers | **Wendell Carter Jr.: más de 6.5 rebotes** | **78%** | 1.29 | 9.2 | 8/10 |
| Los Angeles Lakers @ Oklahoma City Thunder | **Shai Gilgeous-Alexander: más de 27.5 puntos** | **75%** | 1.33 | 31.9 | 10/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **61%** |
| 3 | **46%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Orlando Magic @ Cleveland Cavaliers | **James Harden: menos de 1.5 robos**<br>el rival concede -2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -2% | **74%** | 1.44 | 8/10 | 17/20 |
| Washington Wizards @ New York Knicks | **AJ Dybantsa: menos de 1.5 robos**<br>el rival concede -14% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -14% | **72%** | 1.45 | 8/10 | 14/18 |
| Phoenix Suns @ Houston Rockets | **Fred VanVleet: menos de 7.5 asistencias**<br>el rival concede -8% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8% | **72%** | 1.66 | 8/10 | 14/18 |
| Los Angeles Lakers @ Oklahoma City Thunder | **Bennett Stirtz: menos de 2.5 rebotes**<br>el rival concede -8% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8% | **67%** | 1.54 | 8/10 | 19/22 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **53%** | 2.08 |
| 3 | **38%** | 3.46 |
| 4 | **26%** | 5.34 |

**James Harden: menos de 1.5 robos** (74%):

- La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
- Con 31+ minutos (hoy se esperan 35): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 10 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
- Minutos: 35 esperados (titular, ±3)

**AJ Dybantsa: menos de 1.5 robos** (72%):

- La pasó en 14 de 18 esta temporada (falló con 2, 3, 4, 3)
- Con 31+ minutos (hoy se esperan 35): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- Minutos: 35 esperados (titular, ±3)

**Fred VanVleet: menos de 7.5 asistencias** (72%):

- La pasó en 14 de 18 esta temporada (falló con 10, 9, 9, 11)
- Con 26+ minutos (hoy se esperan 30): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 4 de 5 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 26+ minutos: 4 de 5, con 5.4 de media (últimos 60 partidos)
- El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 5.1 por partido si sus compañeros metieran lo normal (tiene 5.5; con él en pista metieron el 108% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.1%
- Oportunidades: asiste el 23% de las canastas de sus compañeros con él en pista
- Minutos: 30 esperados (titular, ±4)

**Bennett Stirtz: menos de 2.5 rebotes** (67%):

- La pasó en 19 de 22 esta temporada (falló con 9, 3, 5)
- Con 18+ minutos (hoy se esperan 22): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 5 de 5, con 1.2 de media (últimos 60 partidos)
- El rival es #28 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- El rival es #27 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #11 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 19.7 tiros fallados del rival y 21.4 de su equipo por partido; se queda el 11% y el 0%; el rival falla 45.1 tiros por partido (#29 de 30, #1 = el que más falla)
- Minutos: 22 esperados (titular, ±5)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Orlando Magic @ Cleveland Cavaliers | **James Harden: menos de 1.5 robos** | **74%** | 79% | 67% | 0.9 ± 1.0 | 8/10 | 17/20 | 1, 0, 2 | 1.44 (69%) |
| Washington Wizards @ New York Knicks | **AJ Dybantsa: menos de 1.5 robos** | **72%** | 77% | 64% | 0.9 ± 1.0 | 8/10 | 14/18 | - | 1.45 (69%) |
| Phoenix Suns @ Houston Rockets | **Fred VanVleet: menos de 7.5 asistencias** | **72%** | 82% | 57% | 4.9 ± 2.4 | 8/10 | 14/18 | 6, 4 | 1.66 (60%) |
| Phoenix Suns @ Houston Rockets | **Devin Booker: más de 1.5 rebotes** | **70%** | 77% | 60% | 3.0 ± 1.8 | 9/10 | 17/21 | 0, 2, 4, 0, 3 | 1.54 (65%) |
| Phoenix Suns @ Houston Rockets | **Jabari Smith Jr.: menos de 2.5 asistencias** | **70%** | 74% | 64% | 1.7 ± 1.4 | 8/10 | 16/22 | 1, 2, 1, 3, 2 | 1.50 (67%) |
| Phoenix Suns @ Houston Rockets | **Dillon Brooks: más de 3.5 reb+ast** | **68%** | 76% | 56% | 5.5 ± 2.4 | 8/10 | 17/21 | 10, 5, 4, 6, 8 | 1.69 (59%) |
| Washington Wizards @ New York Knicks | **Alex Sarr: menos de 1.5 tapones** | **67%** | 69% | 65% | 1.1 ± 1.1 | 7/10 | 15/21 | 0, 2 | 1.44 (69%) |
| Washington Wizards @ New York Knicks | **Alex Sarr: más de 0.5 triples** | **67%** | 69% | 64% | 1.2 ± 1.1 | 10/10 | 16/21 | 1, 0 | 1.45 (69%) |
| Los Angeles Lakers @ Oklahoma City Thunder | **Bennett Stirtz: menos de 2.5 rebotes** | **67%** | 72% | 61% | 1.8 ± 2.0 | 8/10 | 19/22 | - | 1.54 (65%) |
| Washington Wizards @ New York Knicks | **Trae Young: más de 0.5 robos** | **67%** | 68% | 65% | 1.0 ± 1.0 | 8/10 | 17/22 | 2 | 1.43 (70%) |
| Phoenix Suns @ Houston Rockets | **Miles Bridges: más de 1.5 asistencias** | **66%** | 74% | 55% | 2.8 ± 1.8 | 8/10 | 17/21 | 4, 7, 4 | 1.69 (59%) |
| LA Clippers @ Minnesota Timberwolves | **Rudy Gobert: menos de 1.5 tapones** | **66%** | 67% | 65% | 1.2 ± 1.2 | 7/10 | 16/21 | 1, 0, 3, 1, 1 | 1.42 (71%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.08, probabilidad de acertar todas **53%** (1 de cada 2)

- James Harden: menos de 1.5 robos (74%, cuota 1.44) — Orlando Magic @ Cleveland Cavaliers — 4 factores a favor, 0 en contra
  - La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
  - Con 31+ minutos (hoy se esperan 35): 10 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 20 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 31+ minutos: 10 de 15, con 1.3 de media (últimos 60 partidos)
  - El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
  - El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
  - Minutos: 35 esperados (titular, ±3)
- AJ Dybantsa: menos de 1.5 robos (72%, cuota 1.45) — Washington Wizards @ New York Knicks — 5 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 2, 3, 4, 3)
  - Con 31+ minutos (hoy se esperan 35): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 6 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 31+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
  - El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
  - El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
  - Minutos: 35 esperados (titular, ±3)

**Segura, cuota 3+ (3 patas):** cuota 3.46, probabilidad de acertar todas **38%** (1 de cada 3)

- James Harden: menos de 1.5 robos (74%, cuota 1.44) — Orlando Magic @ Cleveland Cavaliers — 4 factores a favor, 0 en contra
  - La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
  - Con 31+ minutos (hoy se esperan 35): 10 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 20 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 31+ minutos: 10 de 15, con 1.3 de media (últimos 60 partidos)
  - El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
  - El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
  - Minutos: 35 esperados (titular, ±3)
- AJ Dybantsa: menos de 1.5 robos (72%, cuota 1.45) — Washington Wizards @ New York Knicks — 5 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 2, 3, 4, 3)
  - Con 31+ minutos (hoy se esperan 35): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 6 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 31+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
  - El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
  - El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
  - Minutos: 35 esperados (titular, ±3)
- Fred VanVleet: menos de 7.5 asistencias (72%, cuota 1.66) — Phoenix Suns @ Houston Rockets — 6 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 10, 9, 9, 11)
  - Con 26+ minutos (hoy se esperan 30): 11 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a bases/escoltas: 4 de 5 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 26+ minutos: 4 de 5, con 5.4 de media (últimos 60 partidos)
  - El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
  - Asistencias esperadas: 5.1 por partido si sus compañeros metieran lo normal (tiene 5.5; con él en pista metieron el 108% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.1%
  - Oportunidades: asiste el 23% de las canastas de sus compañeros con él en pista
  - Minutos: 30 esperados (titular, ±4)

**Segura, cuota 5+ (4 patas):** cuota 5.34, probabilidad de acertar todas **26%** (1 de cada 4)

- James Harden: menos de 1.5 robos (74%, cuota 1.44) — Orlando Magic @ Cleveland Cavaliers — 4 factores a favor, 0 en contra
  - La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
  - Con 31+ minutos (hoy se esperan 35): 10 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 20 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 31+ minutos: 10 de 15, con 1.3 de media (últimos 60 partidos)
  - El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
  - El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
  - Minutos: 35 esperados (titular, ±3)
- AJ Dybantsa: menos de 1.5 robos (72%, cuota 1.45) — Washington Wizards @ New York Knicks — 5 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 2, 3, 4, 3)
  - Con 31+ minutos (hoy se esperan 35): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 6 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 31+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
  - El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
  - El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
  - Minutos: 35 esperados (titular, ±3)
- Fred VanVleet: menos de 7.5 asistencias (72%, cuota 1.66) — Phoenix Suns @ Houston Rockets — 6 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 10, 9, 9, 11)
  - Con 26+ minutos (hoy se esperan 30): 11 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a bases/escoltas: 4 de 5 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 26+ minutos: 4 de 5, con 5.4 de media (últimos 60 partidos)
  - El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
  - Asistencias esperadas: 5.1 por partido si sus compañeros metieran lo normal (tiene 5.5; con él en pista metieron el 108% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.1%
  - Oportunidades: asiste el 23% de las canastas de sus compañeros con él en pista
  - Minutos: 30 esperados (titular, ±4)
- Bennett Stirtz: menos de 2.5 rebotes (67%, cuota 1.54) — Los Angeles Lakers @ Oklahoma City Thunder — 3 factores a favor, 1 en contra
  - La pasó en 19 de 22 esta temporada (falló con 9, 3, 5)
  - Con 18+ minutos (hoy se esperan 22): 8 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 10 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 18+ minutos: 5 de 5, con 1.2 de media (últimos 60 partidos)
  - El rival es #28 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
  - El rival es #27 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #11 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 19.7 tiros fallados del rival y 21.4 de su equipo por partido; se queda el 11% y el 0%; el rival falla 45.1 tiros por partido (#29 de 30, #1 = el que más falla)
  - Minutos: 22 esperados (titular, ±5)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Phoenix Suns @ Houston Rockets | Amen Thompson | **más de 19.5 pts+reb+ast** | **79%** | 1.27 | 26.4 | 10/10 |
| Orlando Magic @ Cleveland Cavaliers | Wendell Carter Jr. | **más de 6.5 rebotes** | **78%** | 1.29 | 9.2 | 8/10 |
| Phoenix Suns @ Houston Rockets | Kevin Durant | **más de 22.5 pts+reb+ast** | **76%** | 1.31 | 28.6 | 8/10 |
| Orlando Magic @ Cleveland Cavaliers | Anthony Black | **más de 2.5 asistencias** | **76%** | 1.32 | 4.4 | 8/10 |
| Los Angeles Lakers @ Oklahoma City Thunder | Shai Gilgeous-Alexander | **más de 27.5 puntos** | **75%** | 1.33 | 31.9 | 10/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Orlando Magic @ Cleveland Cavaliers | **James Harden: menos de 1.5 robos** | **74%** | 79% | 67% | 0.9 ± 1.0 | 8/10 | 17/20 | 1, 0, 2 | 1.44 (69%) |
| Phoenix Suns @ Houston Rockets | **Alperen Sengun: menos de 1.5 triples** | **73%** | 79% | 64% | 0.8 ± 0.9 | 9/10 | 17/20 | 3, 1, 0, 2 | 1.44 (70%) |
| Washington Wizards @ New York Knicks | **AJ Dybantsa: menos de 1.5 robos** | **72%** | 77% | 64% | 0.9 ± 1.0 | 8/10 | 14/18 | - | 1.45 (69%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 26.5 pts+reb+ast** ⚠️ suplente | **72%** | 86% | 51% | 16.8 ± 7.0 | 8/10 | 18/21 | 11, 14, 1, 21, 18 | 1.87 (53%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 21.5 pts+ast** ⚠️ suplente | **72%** | 86% | 51% | 13.6 ± 6.3 | 9/10 | 19/21 | 7, 11, 0, 15, 16 | 1.91 (52%) |
| Phoenix Suns @ Houston Rockets | **Fred VanVleet: menos de 7.5 asistencias** | **72%** | 82% | 57% | 4.9 ± 2.4 | 8/10 | 14/18 | 6, 4 | 1.66 (60%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 21.5 pts+reb** ⚠️ suplente | **71%** | 84% | 52% | 13.5 ± 6.1 | 7/10 | 18/21 | 9, 10, 1, 17, 15 | 1.79 (56%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 16.5 puntos** ⚠️ suplente | **71%** | 82% | 53% | 10.3 ± 5.4 | 7/10 | 18/21 | 5, 7, 0, 11, 13 | 1.74 (57%) |
| Phoenix Suns @ Houston Rockets | **Devin Booker: más de 1.5 rebotes** | **70%** | 77% | 60% | 3.0 ± 1.8 | 9/10 | 17/21 | 0, 2, 4, 0, 3 | 1.54 (65%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 5.5 rebotes** ⚠️ suplente | **70%** | 83% | 51% | 3.2 ± 1.9 | 7/10 | 18/21 | 4, 3, 1, 6, 2 | 1.83 (55%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 10.5 reb+ast** ⚠️ suplente | **70%** | 84% | 49% | 6.5 ± 3.1 | 7/10 | 16/21 | 6, 7, 1, 10, 5 | 1.89 (53%) |
| Phoenix Suns @ Houston Rockets | **Jabari Smith Jr.: menos de 2.5 asistencias** | **70%** | 74% | 64% | 1.7 ± 1.4 | 8/10 | 16/22 | 1, 2, 1, 3, 2 | 1.50 (67%) |
| Phoenix Suns @ Houston Rockets | **Oso Ighodaro: más de 3.5 puntos** | **69%** | 80% | 52% | 7.5 ± 4.1 | 9/10 | 15/19 | 13, 4, 8, 9, 3 | 1.80 (56%) |
| Sacramento Kings @ Denver Nuggets | **Aaron Gordon: menos de 1.5 triples** | **68%** | 70% | 65% | 1.1 ± 1.1 | 9/10 | 15/19 | 2, 3 | 1.43 (70%) |
| Milwaukee Bucks @ Utah Jazz | **Brayden Burries: más de 0.5 triples** ⚠️ suplente | **68%** | 71% | 65% | 1.3 ± 1.2 | 8/10 | 18/23 | - | 1.44 (69%) |
| Phoenix Suns @ Houston Rockets | **Collin Gillespie: menos de 3.5 triples** ⚠️ suplente | **68%** | 80% | 50% | 2.1 ± 1.5 | 9/10 | 18/21 | 0, 1, 0, 3, 1 | 1.87 (53%) |
| Phoenix Suns @ Houston Rockets | **Dillon Brooks: más de 3.5 reb+ast** | **68%** | 76% | 56% | 5.5 ± 2.4 | 8/10 | 17/21 | 10, 5, 4, 6, 8 | 1.69 (59%) |
| Milwaukee Bucks @ Utah Jazz | **Ousmane Dieng: más de 0.5 triples** ⚠️ suplente | **68%** | 70% | 65% | 1.7 ± 1.4 | 6/10 | 7/13 | 3, 3, 4, 1 | 1.44 (70%) |
| Sacramento Kings @ Denver Nuggets | **Jamal Murray: más de 0.5 robos** | **68%** | 68% | 67% | 1.2 ± 1.2 | 6/10 | 13/19 | 2, 1, 0, 0 | 1.42 (71%) |
| Phoenix Suns @ Houston Rockets | **Alperen Sengun: menos de 26.5 puntos** | **67%** | 78% | 52% | 20.4 ± 7.1 | 7/10 | 15/20 | 23, 15, 12, 18 | 1.81 (55%) |
| Los Angeles Lakers @ Oklahoma City Thunder | **Isaiah Hartenstein: más de 0.5 robos** | **67%** | 70% | 63% | 1.3 ± 1.1 | 6/10 | 14/22 | 3, 1, 2, 1, 1 | 1.51 (66%) |
| Washington Wizards @ New York Knicks | **Alex Sarr: menos de 1.5 tapones** | **67%** | 69% | 65% | 1.1 ± 1.1 | 7/10 | 15/21 | 0, 2 | 1.44 (69%) |
| Washington Wizards @ New York Knicks | **Alex Sarr: más de 0.5 triples** | **67%** | 69% | 64% | 1.2 ± 1.1 | 10/10 | 16/21 | 1, 0 | 1.45 (69%) |
| Los Angeles Lakers @ Oklahoma City Thunder | **Bennett Stirtz: menos de 2.5 rebotes** | **67%** | 72% | 61% | 1.8 ± 2.0 | 8/10 | 19/22 | - | 1.54 (65%) |
| Milwaukee Bucks @ Utah Jazz | **Kel'el Ware: más de 0.5 robos** ⚠️ suplente | **67%** | 71% | 61% | 1.4 ± 1.2 | 6/10 | 13/23 | 1 | 1.57 (64%) |
| Washington Wizards @ New York Knicks | **Trae Young: más de 0.5 robos** | **67%** | 68% | 65% | 1.0 ± 1.0 | 8/10 | 17/22 | 2 | 1.43 (70%) |
| Phoenix Suns @ Houston Rockets | **Miles Bridges: más de 1.5 asistencias** | **66%** | 74% | 55% | 2.8 ± 1.8 | 8/10 | 17/21 | 4, 7, 4 | 1.69 (59%) |
| LA Clippers @ Minnesota Timberwolves | **Rudy Gobert: menos de 1.5 tapones** | **66%** | 67% | 65% | 1.2 ± 1.2 | 7/10 | 16/21 | 1, 0, 3, 1, 1 | 1.42 (71%) |
| Los Angeles Lakers @ Oklahoma City Thunder | **Ajay Mitchell: menos de 1.5 robos** | **66%** | 69% | 62% | 1.3 ± 1.4 | 8/10 | 15/20 | 4, 3, 0, 0, 1 | 1.50 (67%) |
| Phoenix Suns @ Houston Rockets | **Oso Ighodaro: más de 6.5 pts+ast** | **66%** | 79% | 47% | 10.4 ± 4.4 | 9/10 | 17/19 | 15, 7, 9, 11, 4 | 1.95 (51%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **54%**
- 3 selecciones: **39%**
- 4 selecciones: **26%**
- 5 selecciones: **18%**
- 6 selecciones: **12%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### James Harden: menos de 1.5 robos (74%) — Orlando Magic @ Cleveland Cavaliers

**¿Por qué 0.9 robos?** (línea 1.5; 34.6 minutos esperados)

En corto:

- La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
- Con 31+ minutos (hoy se esperan 35): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 10 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 34.6 esperados (titular, ±3.0).
- ✅ Forma: 0.4 en sus últimos 5, 0.8 esta temporada (20 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.5% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Evan Mobley ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): roba el 9.5% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.8 | 34.2 | 33.8 | 35.2 | 35.0 |
| Robos | 0.4 | 0.9 | 0.8 | 1.3 | 1.0 |
| % de las pérdidas del rival que roba | 3.3% | 9.2% | 8.0% | 13.1% | 18.8% |

#### Alperen Sengun: menos de 1.5 triples (73%) — Phoenix Suns @ Houston Rockets

**¿Por qué 0.8 triples?** (línea 1.5; 33.2 minutos esperados)

En corto:

- La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 15 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 16 de 18, con 1.0 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (11% de sus tiros, 36% de acierto); el rival es #11 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 36% (65% de acierto), recibe y tira 18% (48% de acierto), poste 18% (44% de acierto); en penetración el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 2.1 triples intentados esperados al 36%
- Minutos: 33 esperados (titular, ±6)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±5.9).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (20 partidos), 0.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.1 triples intentados (su ritmo 2.3 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a pívots (defensa media); ajuste aplicado +2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'11", 2.9 pulgadas menos que los pívots del rival (-1.0% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1, 0, 2 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Triples **0.8** (por componentes 0.7 · por tasa por minuto y defensa rival 0.9): 2.1 triples intentados (su ritmo 2.3 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 31.4 | 33.2 | 33.0 | 31.8 |
| Triples anotados | 1.0 | 1.0 | 1.0 | 0.5 | 1.5 |
| Triples intentados | 2.8 | 2.3 | 2.2 | 1.8 | 3.0 |
| % triples | 35.7% | 43.5% | 45.5% | 29.3% | 50.0% |

#### AJ Dybantsa: menos de 1.5 robos (72%) — Washington Wizards @ New York Knicks

**¿Por qué 0.9 robos?** (línea 1.5; 35.0 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 2, 3, 4, 3)
- Con 31+ minutos (hoy se esperan 35): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 35.0 esperados (titular, ±3.1).
- ✅ Forma: 0.6 en sus últimos 5, 1.1 esta temporada (18 partidos) (línea 1.5).
- ➖ Cómo produce robos: roba el 12.4% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -14% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -14%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **0.9** (por componentes 1.1 · por tasa por minuto y defensa rival 0.9): roba el 12.4% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.6 | 35.9 | 34.4 | - | - |
| Robos | 0.6 | 1.1 | 1.1 | - | - |
| % de las pérdidas del rival que roba | 8.1% | 12.6% | 12.7% | - | - |

#### Collin Gillespie: menos de 26.5 pts+reb+ast (72%) — Phoenix Suns @ Houston Rockets

**¿Por qué 16.8 pts+reb+ast?** (línea 26.5; 25.6 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 29, 34, 29)
- Con 22+ minutos (hoy se esperan 26): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 14 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 17 de 20, con 17.9 de media (últimos 60 partidos)
- El rival es #24 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (58% de sus tiros, 38% de acierto); el rival es #29 de 30 en acierto que deja ahí (33%, liga 35%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -10% frente a la media)
- Puntería: en sus últimos 10 metió el 119% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): creado 42% (40% de acierto), recibe y tira 39% (42% de acierto), penetración 12% (62% de acierto); en creado el rival es #19 de 30 en lo que deja (#1 = el que más; 0.92 puntos por tiro frente a 0.93 de media)
- Oportunidades: 9.0 tiros de campo y 1.1 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 15.0 puntos por partido al contraataque (#10 de 30, #1 = el que más); él anota 1.7 así por partido (ajuste aplicado +0.7%)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (6 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (suplente, ±4.7).
- ✅ Forma: 18.6 en sus últimos 5, 17.1 esta temporada (21 partidos), 20.7 la temporada pasada (línea 26.5).
- ➖ Cómo produce puntos: 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- ➖ Cómo produce rebotes: defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.
- ➖ Cómo produce asistencias: asiste el 18.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ✅ Altura: mide 6'1", 2.4 pulgadas menos que los bases/escoltas del rival (-1.3% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 11, 14, 1, 21, 18 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **10.3** (por componentes 10.6 · por tasa por minuto y defensa rival 10.4): 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- Rebotes **3.2** (por componentes 3.5 · por tasa por minuto y defensa rival 3.1): defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.
- Asistencias **3.3** (por componentes 3.2 · por tasa por minuto y defensa rival 3.3): asiste el 18.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.5 | 25.0 | 28.2 | 22.6 |
| Puntos | 10.2 | 13.0 | 10.2 | 12.3 | 7.2 |
| Tiros de campo intentados | 9.2 | 9.4 | 8.8 | 10.3 | 7.8 |
| % tiros de campo | 41.3% | 48.9% | 41.6% | 41.9% | 35.9% |
| Triples intentados | 6.0 | 6.1 | 6.2 | 7.1 | 5.0 |
| % triples | 26.7% | 37.7% | 34.6% | 40.0% | 20.0% |
| Tiros libres intentados | 1.2 | 1.8 | 1.0 | 1.0 | 0.6 |
| % tiros libres | 83.3% | 83.3% | 72.7% | 86.7% | 100.0% |
| Jugadas que usa por 36 min | 16.1 | 16.8 | 15.7 | 15.6 | 13.8 |
| Rebotes | 5.6 | 4.5 | 3.3 | 4.1 | 3.2 |
| % de los fallos del rival que captura | 17.2% | 13.8% | 10.2% | 11.4% | 8.5% |
| % de los fallos de su equipo que captura | 5.2% | 4.3% | 3.3% | 3.9% | 4.3% |
| Asistencias | 2.8 | 3.0 | 3.6 | 4.5 | 2.6 |
| % de las canastas de compañeros que asiste | 14.7% | 15.4% | 18.3% | 21.3% | 16.0% |
| Pérdidas por jugada | 14.1% | 14.3% | 14.9% | 12.4% | 6.9% |

#### Collin Gillespie: menos de 21.5 pts+ast (72%) — Phoenix Suns @ Houston Rockets

**¿Por qué 13.6 pts+ast?** (línea 21.5; 25.6 minutos esperados)

En corto:

- La pasó en 19 de 21 esta temporada (falló con 30, 26)
- Con 22+ minutos (hoy se esperan 26): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 13 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 16 de 20, con 14.5 de media (últimos 60 partidos)
- El rival es #24 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (58% de sus tiros, 38% de acierto); el rival es #29 de 30 en acierto que deja ahí (33%, liga 35%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -10% frente a la media)
- Puntería: en sus últimos 10 metió el 119% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): creado 42% (40% de acierto), recibe y tira 39% (42% de acierto), penetración 12% (62% de acierto); en creado el rival es #19 de 30 en lo que deja (#1 = el que más; 0.92 puntos por tiro frente a 0.93 de media)
- Oportunidades: 9.0 tiros de campo y 1.1 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 15.0 puntos por partido al contraataque (#10 de 30, #1 = el que más); él anota 1.7 así por partido (ajuste aplicado +0.7%)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (suplente, ±4.7).
- ✅ Forma: 13.0 en sus últimos 5, 13.8 esta temporada (21 partidos), 16.4 la temporada pasada (línea 21.5).
- ➖ Cómo produce puntos: 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- ➖ Cómo produce asistencias: asiste el 18.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ➖ Altura: mide 6'1", 2.4 pulgadas menos que los bases/escoltas del rival (-0.5% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 7, 11, 0, 15, 16 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **10.3** (por componentes 10.6 · por tasa por minuto y defensa rival 10.4): 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- Asistencias **3.3** (por componentes 3.2 · por tasa por minuto y defensa rival 3.3): asiste el 18.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.5 | 25.0 | 28.2 | 22.6 |
| Puntos | 10.2 | 13.0 | 10.2 | 12.3 | 7.2 |
| Tiros de campo intentados | 9.2 | 9.4 | 8.8 | 10.3 | 7.8 |
| % tiros de campo | 41.3% | 48.9% | 41.6% | 41.9% | 35.9% |
| Triples intentados | 6.0 | 6.1 | 6.2 | 7.1 | 5.0 |
| % triples | 26.7% | 37.7% | 34.6% | 40.0% | 20.0% |
| Tiros libres intentados | 1.2 | 1.8 | 1.0 | 1.0 | 0.6 |
| % tiros libres | 83.3% | 83.3% | 72.7% | 86.7% | 100.0% |
| Jugadas que usa por 36 min | 16.1 | 16.8 | 15.7 | 15.6 | 13.8 |
| Asistencias | 2.8 | 3.0 | 3.6 | 4.5 | 2.6 |
| % de las canastas de compañeros que asiste | 14.7% | 15.4% | 18.3% | 21.3% | 16.0% |
| Pérdidas por jugada | 14.1% | 14.3% | 14.9% | 12.4% | 6.9% |

#### Fred VanVleet: menos de 7.5 asistencias (72%) — Phoenix Suns @ Houston Rockets

**¿Por qué 4.9 asistencias?** (línea 7.5; 29.9 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 10, 9, 9, 11)
- Con 26+ minutos (hoy se esperan 30): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 4 de 5 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 26+ minutos: 4 de 5, con 5.4 de media (últimos 60 partidos)
- El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 5.1 por partido si sus compañeros metieran lo normal (tiene 5.5; con él en pista metieron el 108% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.1%
- Oportunidades: asiste el 23% de las canastas de sus compañeros con él en pista
- Minutos: 30 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 29.9 esperados (titular, ±3.9).
- ✅ Forma: 6.4 en sus últimos 5, 5.7 esta temporada (18 partidos) (línea 7.5).
- ➖ Cómo produce asistencias: asiste el 23.0% de las canastas de sus compañeros en pista × 21.1 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -8% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 6, 4 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Asistencias **4.9** (por componentes 4.9 · por tasa por minuto y defensa rival 5.0): asiste el 23.0% de las canastas de sus compañeros en pista × 21.1 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 30.0 | 30.1 | - | 32.5 |
| Asistencias | 6.4 | 5.5 | 5.7 | - | 5.0 |
| % de las canastas de compañeros que asiste | 25.1% | 22.8% | 24.3% | - | 21.3% |
| Pérdidas por jugada | 7.7% | 7.2% | 9.1% | - | 7.7% |

#### Collin Gillespie: menos de 21.5 pts+reb (71%) — Phoenix Suns @ Houston Rockets

**¿Por qué 13.5 pts+reb?** (línea 21.5; 25.6 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 25, 23, 30)
- Con 22+ minutos (hoy se esperan 26): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 14 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 17 de 20, con 14.2 de media (últimos 60 partidos)
- El rival es #24 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (58% de sus tiros, 38% de acierto); el rival es #29 de 30 en acierto que deja ahí (33%, liga 35%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -10% frente a la media)
- Puntería: en sus últimos 10 metió el 119% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): creado 42% (40% de acierto), recibe y tira 39% (42% de acierto), penetración 12% (62% de acierto); en creado el rival es #19 de 30 en lo que deja (#1 = el que más; 0.92 puntos por tiro frente a 0.93 de media)
- Oportunidades: 9.0 tiros de campo y 1.1 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 15.0 puntos por partido al contraataque (#10 de 30, #1 = el que más); él anota 1.7 así por partido (ajuste aplicado +0.7%)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (6 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (suplente, ±4.7).
- ✅ Forma: 15.8 en sus últimos 5, 13.5 esta temporada (21 partidos), 16.3 la temporada pasada (línea 21.5).
- ➖ Cómo produce puntos: 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- ➖ Cómo produce rebotes: defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ✅ Altura: mide 6'1", 2.4 pulgadas menos que los bases/escoltas del rival (-1.3% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 9, 10, 1, 17, 15 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **10.3** (por componentes 10.6 · por tasa por minuto y defensa rival 10.4): 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- Rebotes **3.2** (por componentes 3.5 · por tasa por minuto y defensa rival 3.1): defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.5 | 25.0 | 28.2 | 22.6 |
| Puntos | 10.2 | 13.0 | 10.2 | 12.3 | 7.2 |
| Tiros de campo intentados | 9.2 | 9.4 | 8.8 | 10.3 | 7.8 |
| % tiros de campo | 41.3% | 48.9% | 41.6% | 41.9% | 35.9% |
| Triples intentados | 6.0 | 6.1 | 6.2 | 7.1 | 5.0 |
| % triples | 26.7% | 37.7% | 34.6% | 40.0% | 20.0% |
| Tiros libres intentados | 1.2 | 1.8 | 1.0 | 1.0 | 0.6 |
| % tiros libres | 83.3% | 83.3% | 72.7% | 86.7% | 100.0% |
| Jugadas que usa por 36 min | 16.1 | 16.8 | 15.7 | 15.6 | 13.8 |
| Rebotes | 5.6 | 4.5 | 3.3 | 4.1 | 3.2 |
| % de los fallos del rival que captura | 17.2% | 13.8% | 10.2% | 11.4% | 8.5% |
| % de los fallos de su equipo que captura | 5.2% | 4.3% | 3.3% | 3.9% | 4.3% |

#### Collin Gillespie: menos de 16.5 puntos (71%) — Phoenix Suns @ Houston Rockets

**¿Por qué 10.3 puntos?** (línea 16.5; 25.6 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 17, 18, 26)
- Con 22+ minutos (hoy se esperan 26): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 14 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 17 de 20, con 10.8 de media (últimos 60 partidos)
- El rival es #24 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (58% de sus tiros, 38% de acierto); el rival es #29 de 30 en acierto que deja ahí (33%, liga 35%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -10% frente a la media)
- Puntería: en sus últimos 10 metió el 119% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): creado 42% (40% de acierto), recibe y tira 39% (42% de acierto), penetración 12% (62% de acierto); en creado el rival es #19 de 30 en lo que deja (#1 = el que más; 0.92 puntos por tiro frente a 0.93 de media)
- Oportunidades: 9.0 tiros de campo y 1.1 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 15.0 puntos por partido al contraataque (#10 de 30, #1 = el que más); él anota 1.7 así por partido (ajuste aplicado +0.7%)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (suplente, ±4.7).
- ✅ Forma: 10.2 en sus últimos 5, 10.2 esta temporada (21 partidos), 12.1 la temporada pasada (línea 16.5).
- ➖ Cómo produce puntos: 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ➖ Altura: mide 6'1", 2.4 pulgadas menos que los bases/escoltas del rival (-0.5% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 7, 0, 11, 13 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **10.3** (por componentes 10.6 · por tasa por minuto y defensa rival 10.4): 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.5 | 25.0 | 28.2 | 22.6 |
| Puntos | 10.2 | 13.0 | 10.2 | 12.3 | 7.2 |
| Tiros de campo intentados | 9.2 | 9.4 | 8.8 | 10.3 | 7.8 |
| % tiros de campo | 41.3% | 48.9% | 41.6% | 41.9% | 35.9% |
| Triples intentados | 6.0 | 6.1 | 6.2 | 7.1 | 5.0 |
| % triples | 26.7% | 37.7% | 34.6% | 40.0% | 20.0% |
| Tiros libres intentados | 1.2 | 1.8 | 1.0 | 1.0 | 0.6 |
| % tiros libres | 83.3% | 83.3% | 72.7% | 86.7% | 100.0% |
| Jugadas que usa por 36 min | 16.1 | 16.8 | 15.7 | 15.6 | 13.8 |

#### Devin Booker: más de 1.5 rebotes (70%) — Phoenix Suns @ Houston Rockets

**¿Por qué 3.0 rebotes?** (línea 1.5; 36.1 minutos esperados)

En corto:

- La pasó en 17 de 21 esta temporada (falló con 0, 1, 1, 1)
- Con 32+ minutos (hoy se esperan 36): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 11 de 14, con 2.7 de media (últimos 60 partidos)
- El rival es #30 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- El rival es #30 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #20 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 36.7 tiros fallados del rival y 33.6 de su equipo por partido; se queda el 6% y el 3%; el rival falla 43.8 tiros por partido (#30 de 30, #1 = el que más falla)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 2 en contra):

- ✅ Minutos: 36.1 esperados (titular, ±3.0).
- ✅ Forma: 3.2 en sus últimos 5, 2.9 esta temporada (21 partidos), 3.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce rebotes: defensivos 2.4 = captura el 7.2% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 75% del partido; ofensivos 0.9 = 2.4% de los fallos de su equipo × 47.8.
- ❌ Defensa: el rival concede -11% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ✅ Altura: mide 6'5", 1.6 pulgadas más que los bases/escoltas del rival (+0.6% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 4, 0, 3 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Rebotes **3.0** (por componentes 3.3 · por tasa por minuto y defensa rival 2.9): defensivos 2.4 = captura el 7.2% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 75% del partido; ofensivos 0.9 = 2.4% de los fallos de su equipo × 47.8.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.0 | 35.8 | 34.8 | 33.0 | 37.0 |
| Rebotes | 3.2 | 3.3 | 2.9 | 3.8 | 1.8 |
| % de los fallos del rival que captura | 4.9% | 6.3% | 6.3% | 9.4% | 4.2% |
| % de los fallos de su equipo que captura | 3.9% | 3.0% | 2.1% | 2.4% | 0.6% |

#### Collin Gillespie: menos de 5.5 rebotes (70%) — Phoenix Suns @ Houston Rockets

**¿Por qué 3.2 rebotes?** (línea 5.5; 25.6 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 8, 6, 9)
- Con 22+ minutos (hoy se esperan 26): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 15 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 15 de 16, con 3.4 de media (últimos 60 partidos)
- El rival es #30 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- El rival es #30 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #20 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 24.6 tiros fallados del rival y 25.8 de su equipo por partido; se queda el 14% y el 4%; el rival falla 43.8 tiros por partido (#30 de 30, #1 = el que más falla)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (suplente, ±4.7).
- ➖ Forma: 5.6 en sus últimos 5, 3.3 esta temporada (21 partidos), 4.2 la temporada pasada (línea 5.5).
- ➖ Cómo produce rebotes: defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.
- ✅ Defensa: el rival concede -11% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ✅ Altura: mide 6'1", 2.4 pulgadas menos que los bases/escoltas del rival (-0.8% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 3, 1, 6, 2 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Rebotes **3.2** (por componentes 3.5 · por tasa por minuto y defensa rival 3.1): defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.5 | 25.0 | 28.2 | 22.6 |
| Rebotes | 5.6 | 4.5 | 3.3 | 4.1 | 3.2 |
| % de los fallos del rival que captura | 17.2% | 13.8% | 10.2% | 11.4% | 8.5% |
| % de los fallos de su equipo que captura | 5.2% | 4.3% | 3.3% | 3.9% | 4.3% |


## Phoenix Suns @ Houston Rockets

Diferencia esperada: Houston Rockets por 7.6.

Parte de lesiones: Dejounte Murray (Out); Mark Williams (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHX | Devin Booker | 24.1 | 23.4 | -2% | 3.0 | +1.6" |
| HOU | Alperen Sengun | 20.4 | 23.0 | +1% | 9.5 | -2.9" |
| HOU | Amen Thompson | 16.6 | 19.2 | +1% | 6.7 | +3.4" |
| HOU | Kevin Durant | 19.5 | 21.2 | -3% | 5.4 | +2.9" |
| HOU | Fred VanVleet | 13.1 | 13.6 | +0% | 3.0 | -3.6" |
| PHX | Miles Bridges | 13.5 | 13.5 | -3% | 6.0 | -2.8" |
| HOU | Jabari Smith Jr. | 13.1 | 14.0 | -3% | 5.5 | +2.9" |
| PHX | Dillon Brooks | 14.8 | 16.1 | -3% | 3.5 | -2.8" |
| PHX | Jalen Green | 14.3 | 14.3 | -2% | 3.3 | +0.6" |
| PHX | Collin Gillespie | 10.3 | 13.0 | -2% | 3.2 | -2.4" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Amen Thompson | **más de 19.5 pts+reb+ast** | **79%** | 1.27 | 26.4 | 10/10 |
| Kevin Durant | **más de 22.5 pts+reb+ast** | **76%** | 1.31 | 28.6 | 8/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Alperen Sengun: menos de 1.5 triples** | **73%** | 79% | 64% | 0.8 ± 0.9 | 9/10 | 17/20 | 3, 1, 0, 2 | 1.44 (70%) |
| **Collin Gillespie: menos de 26.5 pts+reb+ast** ⚠️ suplente | **72%** | 86% | 51% | 16.8 ± 7.0 | 8/10 | 18/21 | 11, 14, 1, 21, 18 | 1.87 (53%) |
| **Collin Gillespie: menos de 21.5 pts+ast** ⚠️ suplente | **72%** | 86% | 51% | 13.6 ± 6.3 | 9/10 | 19/21 | 7, 11, 0, 15, 16 | 1.91 (52%) |
| **Fred VanVleet: menos de 7.5 asistencias** | **72%** | 82% | 57% | 4.9 ± 2.4 | 8/10 | 14/18 | 6, 4 | 1.66 (60%) |
| **Devin Booker: más de 1.5 rebotes** | **70%** | 77% | 60% | 3.0 ± 1.8 | 9/10 | 17/21 | 0, 2, 4, 0, 3 | 1.54 (65%) |
| **Jabari Smith Jr.: menos de 2.5 asistencias** | **70%** | 74% | 64% | 1.7 ± 1.4 | 8/10 | 16/22 | 1, 2, 1, 3, 2 | 1.50 (67%) |
| **Oso Ighodaro: más de 3.5 puntos** | **69%** | 80% | 52% | 7.5 ± 4.1 | 9/10 | 15/19 | 13, 4, 8, 9, 3 | 1.80 (56%) |
| **Dillon Brooks: más de 3.5 reb+ast** | **68%** | 76% | 56% | 5.5 ± 2.4 | 8/10 | 17/21 | 10, 5, 4, 6, 8 | 1.69 (59%) |

### Fichas de los jugadores destacados

#### Alperen Sengun (pívots) vs Phoenix Suns

- Minutos esperados: **33.2** (± 5.9); 100 partidos en la base.
- Su prop más probable hoy: **Alperen Sengun: menos de 1.5 triples** (73%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 0.8 triples?** (línea 1.5; 33.2 minutos esperados)

En corto:

- La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 15 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 16 de 18, con 1.0 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (11% de sus tiros, 36% de acierto); el rival es #11 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 36% (65% de acierto), recibe y tira 18% (48% de acierto), poste 18% (44% de acierto); en penetración el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 2.1 triples intentados esperados al 36%
- Minutos: 33 esperados (titular, ±6)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±5.9).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (20 partidos), 0.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.1 triples intentados (su ritmo 2.3 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a pívots (defensa media); ajuste aplicado +2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'11", 2.9 pulgadas menos que los pívots del rival (-1.0% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1, 0, 2 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Triples **0.8** (por componentes 0.7 · por tasa por minuto y defensa rival 0.9): 2.1 triples intentados (su ritmo 2.3 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 31.4 | 33.2 | 33.0 | 31.8 |
| Triples anotados | 1.0 | 1.0 | 1.0 | 0.5 | 1.5 |
| Triples intentados | 2.8 | 2.3 | 2.2 | 1.8 | 3.0 |
| % triples | 35.7% | 43.5% | 45.5% | 29.3% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -6%, vs defensa débil +18%; rebotes: vs defensa fuerte -11%, vs defensa media +4%, vs defensa débil +8%; asistencias: vs defensa fuerte -7%, vs defensa media +2%, vs defensa débil +6%; triples: vs defensa fuerte -24%, vs defensa media +18%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 41% | 44% | 45% | 45% |
| bajo el aro | 39% | 71% | 67% | 69% |
| triple frontal | 11% | 36% | 35% | 35% |
| media distancia | 8% | 37% | 41% | 41% |
| triple de esquina | 1% | 36% | 38% | 36% |

#### Collin Gillespie (bases/escoltas) vs Houston Rockets

- Minutos esperados: **25.6** (± 4.7); 107 partidos en la base.
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Collin Gillespie: menos de 26.5 pts+reb+ast** (72%). Con 80% de probabilidad: más de 10.5 / menos de 22.5.
- Defensa de Houston Rockets contra bases/escoltas en pts+reb+ast: -5% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 16.8 pts+reb+ast?** (línea 26.5; 25.6 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 29, 34, 29)
- Con 22+ minutos (hoy se esperan 26): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 14 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 17 de 20, con 17.9 de media (últimos 60 partidos)
- El rival es #24 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (58% de sus tiros, 38% de acierto); el rival es #29 de 30 en acierto que deja ahí (33%, liga 35%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -10% frente a la media)
- Puntería: en sus últimos 10 metió el 119% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): creado 42% (40% de acierto), recibe y tira 39% (42% de acierto), penetración 12% (62% de acierto); en creado el rival es #19 de 30 en lo que deja (#1 = el que más; 0.92 puntos por tiro frente a 0.93 de media)
- Oportunidades: 9.0 tiros de campo y 1.1 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 15.0 puntos por partido al contraataque (#10 de 30, #1 = el que más); él anota 1.7 así por partido (ajuste aplicado +0.7%)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (6 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (suplente, ±4.7).
- ✅ Forma: 18.6 en sus últimos 5, 17.1 esta temporada (21 partidos), 20.7 la temporada pasada (línea 26.5).
- ➖ Cómo produce puntos: 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- ➖ Cómo produce rebotes: defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.
- ➖ Cómo produce asistencias: asiste el 18.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ✅ Altura: mide 6'1", 2.4 pulgadas menos que los bases/escoltas del rival (-1.3% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 11, 14, 1, 21, 18 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **10.3** (por componentes 10.6 · por tasa por minuto y defensa rival 10.4): 9.0 tiros de campo (su ritmo 12.8 por 36'; el rival concede -1% de tiros) × 1.07 puntos por tiro [triple frontal 58% de sus tiros al 38% (rival concede 33%, liga 35%); pintura 14% de sus tiros al 46% (rival concede 46%, liga 45%); media distancia 10% de sus tiros al 44% (rival concede 40%, liga 41%); triple de esquina 10% de sus tiros al 39% (rival concede 38%, liga 38%)] + 1.1 tiros libres × 78%.
- Rebotes **3.2** (por componentes 3.5 · por tasa por minuto y defensa rival 3.1): defensivos 2.6 = captura el 11.0% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 47.8.
- Asistencias **3.3** (por componentes 3.2 · por tasa por minuto y defensa rival 3.3): asiste el 18.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.5 | 25.0 | 28.2 | 22.6 |
| Puntos | 10.2 | 13.0 | 10.2 | 12.3 | 7.2 |
| Tiros de campo intentados | 9.2 | 9.4 | 8.8 | 10.3 | 7.8 |
| % tiros de campo | 41.3% | 48.9% | 41.6% | 41.9% | 35.9% |
| Triples intentados | 6.0 | 6.1 | 6.2 | 7.1 | 5.0 |
| % triples | 26.7% | 37.7% | 34.6% | 40.0% | 20.0% |
| Tiros libres intentados | 1.2 | 1.8 | 1.0 | 1.0 | 0.6 |
| % tiros libres | 83.3% | 83.3% | 72.7% | 86.7% | 100.0% |
| Jugadas que usa por 36 min | 16.1 | 16.8 | 15.7 | 15.6 | 13.8 |
| Rebotes | 5.6 | 4.5 | 3.3 | 4.1 | 3.2 |
| % de los fallos del rival que captura | 17.2% | 13.8% | 10.2% | 11.4% | 8.5% |
| % de los fallos de su equipo que captura | 5.2% | 4.3% | 3.3% | 3.9% | 4.3% |
| Asistencias | 2.8 | 3.0 | 3.6 | 4.5 | 2.6 |
| % de las canastas de compañeros que asiste | 14.7% | 15.4% | 18.3% | 21.3% | 16.0% |
| Pérdidas por jugada | 14.1% | 14.3% | 14.9% | 12.4% | 6.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +7%, vs defensa débil -3%; rebotes: vs defensa fuerte -8%, vs defensa media +0%, vs defensa débil +12%; asistencias: vs defensa fuerte -15%, vs defensa media -3%, vs defensa débil +20%; triples: vs defensa fuerte -8%, vs defensa media -4%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 58% | 38% | 35% | 33% |
| pintura | 14% | 46% | 45% | 46% |
| media distancia | 10% | 44% | 41% | 40% |
| triple de esquina | 10% | 39% | 38% | 38% |
| bajo el aro | 7% | 64% | 67% | 68% |

#### Fred VanVleet (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **29.9** (± 3.9); 18 partidos en la base.
- Su prop más probable hoy: **Fred VanVleet: menos de 7.5 asistencias** (72%). Con 80% de probabilidad: más de 2.5 / menos de 7.5.
- Defensa de Phoenix Suns contra bases/escoltas en asistencias: -8% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 4.9 asistencias?** (línea 7.5; 29.9 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 10, 9, 9, 11)
- Con 26+ minutos (hoy se esperan 30): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 4 de 5 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 26+ minutos: 4 de 5, con 5.4 de media (últimos 60 partidos)
- El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 5.1 por partido si sus compañeros metieran lo normal (tiene 5.5; con él en pista metieron el 108% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.1%
- Oportunidades: asiste el 23% de las canastas de sus compañeros con él en pista
- Minutos: 30 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 29.9 esperados (titular, ±3.9).
- ✅ Forma: 6.4 en sus últimos 5, 5.7 esta temporada (18 partidos) (línea 7.5).
- ➖ Cómo produce asistencias: asiste el 23.0% de las canastas de sus compañeros en pista × 21.1 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -8% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 6, 4 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Asistencias **4.9** (por componentes 4.9 · por tasa por minuto y defensa rival 5.0): asiste el 23.0% de las canastas de sus compañeros en pista × 21.1 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 30.0 | 30.1 | - | 32.5 |
| Asistencias | 6.4 | 5.5 | 5.7 | - | 5.0 |
| % de las canastas de compañeros que asiste | 25.1% | 22.8% | 24.3% | - | 21.3% |
| Pérdidas por jugada | 7.7% | 7.2% | 9.1% | - | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -9%, vs defensa débil +6%; rebotes: vs defensa fuerte -37%, vs defensa media -13%, vs defensa débil +23%; asistencias: vs defensa fuerte -8%, vs defensa media -9%, vs defensa débil +17%; triples: vs defensa fuerte +8%, vs defensa media -5%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 58% | 39% | 35% | 35% |
| media distancia | 18% | 48% | 41% | 41% |
| pintura | 12% | 49% | 45% | 45% |
| bajo el aro | 6% | 60% | 67% | 69% |
| triple de esquina | 5% | 36% | 38% | 36% |

#### Devin Booker (bases/escoltas) vs Houston Rockets

- Minutos esperados: **36.1** (± 3.0); 94 partidos en la base.
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Devin Booker: más de 1.5 rebotes** (70%). Con 80% de probabilidad: más de 1.5 / menos de 4.5.
- Defensa de Houston Rockets contra bases/escoltas en rebotes: -11% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 3.0 rebotes?** (línea 1.5; 36.1 minutos esperados)

En corto:

- La pasó en 17 de 21 esta temporada (falló con 0, 1, 1, 1)
- Con 32+ minutos (hoy se esperan 36): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 11 de 14, con 2.7 de media (últimos 60 partidos)
- El rival es #30 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- El rival es #30 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #20 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 36.7 tiros fallados del rival y 33.6 de su equipo por partido; se queda el 6% y el 3%; el rival falla 43.8 tiros por partido (#30 de 30, #1 = el que más falla)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 2 en contra):

- ✅ Minutos: 36.1 esperados (titular, ±3.0).
- ✅ Forma: 3.2 en sus últimos 5, 2.9 esta temporada (21 partidos), 3.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce rebotes: defensivos 2.4 = captura el 7.2% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 75% del partido; ofensivos 0.9 = 2.4% de los fallos de su equipo × 47.8.
- ❌ Defensa: el rival concede -11% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ✅ Altura: mide 6'5", 1.6 pulgadas más que los bases/escoltas del rival (+0.6% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 4, 0, 3 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Rebotes **3.0** (por componentes 3.3 · por tasa por minuto y defensa rival 2.9): defensivos 2.4 = captura el 7.2% de los fallos del rival en pista × 44.0 fallos esperados del rival (liga 47.0) × 75% del partido; ofensivos 0.9 = 2.4% de los fallos de su equipo × 47.8.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.0 | 35.8 | 34.8 | 33.0 | 37.0 |
| Rebotes | 3.2 | 3.3 | 2.9 | 3.8 | 1.8 |
| % de los fallos del rival que captura | 4.9% | 6.3% | 6.3% | 9.4% | 4.2% |
| % de los fallos de su equipo que captura | 3.9% | 3.0% | 2.1% | 2.4% | 0.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +9%, vs defensa débil +2%; rebotes: vs defensa fuerte -9%, vs defensa media -3%, vs defensa débil +15%; asistencias: vs defensa fuerte -10%, vs defensa media +6%, vs defensa débil +4%; triples: vs defensa fuerte -5%, vs defensa media -6%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 34% | 35% | 33% |
| media distancia | 28% | 46% | 41% | 40% |
| pintura | 27% | 47% | 45% | 46% |
| bajo el aro | 14% | 69% | 67% | 68% |
| triple de esquina | 3% | 34% | 38% | 38% |

#### Jabari Smith Jr. (aleros/ala-pívots) vs Phoenix Suns

- Minutos esperados: **29.1** (± 4.3); 105 partidos en la base.
- Su prop más probable hoy: **Jabari Smith Jr.: menos de 2.5 asistencias** (70%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Phoenix Suns contra aleros/ala-pívots en asistencias: +1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.7 asistencias?** (línea 2.5; 29.1 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 3, 5, 3, 5)
- Con 25+ minutos (hoy se esperan 29): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 10 de 16, con 2.0 de media (últimos 60 partidos)
- El rival es #14 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Asistencias esperadas: 1.5 por partido si sus compañeros metieran lo normal (tiene 1.6; con él en pista metieron el 109% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.2%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- Minutos: 29 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 29.1 esperados (titular, ±4.3).
- ✅ Forma: 1.0 en sus últimos 5, 1.9 esta temporada (22 partidos), 1.8 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 7.9% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +1%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 1, 3, 2 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Asistencias **1.7** (por componentes 1.6 · por tasa por minuto y defensa rival 1.7): asiste el 7.9% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.4 | 28.9 | 32.4 | 35.6 | 35.2 |
| Asistencias | 1.0 | 1.6 | 1.9 | 1.9 | 1.8 |
| % de las canastas de compañeros que asiste | 4.2% | 6.8% | 7.7% | 7.0% | 6.9% |
| Pérdidas por jugada | 7.0% | 6.6% | 6.9% | 8.7% | 7.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -1%, vs defensa débil +6%; rebotes: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +9%; asistencias: vs defensa fuerte -14%, vs defensa media +11%, vs defensa débil +4%; triples: vs defensa fuerte -17%, vs defensa media -2%, vs defensa débil +25%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 39% | 35% | 35% |
| bajo el aro | 18% | 68% | 67% | 69% |
| pintura | 17% | 46% | 45% | 45% |
| triple de esquina | 17% | 36% | 38% | 36% |
| media distancia | 14% | 43% | 41% | 41% |

## Milwaukee Bucks @ Utah Jazz

Diferencia esperada: Utah Jazz por 2.5.

Parte de lesiones: Svi Mykhailiuk (Out); Myles Turner (Out); Lauri Markkanen (Out); Jaren Jackson Jr. (Out); Josh Green (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| UTAH | Keyonte George | 25.4 | 21.0 | +2% | 4.4 | -0.4" |
| MIL | Tyler Herro | 24.3 | 21.8 | +6% | 4.5 | -0.7" |
| UTAH | Darryn Peterson | 18.2 | 16.0 | +1% | 4.9 | +0.6" |
| UTAH | Ace Bailey | 15.9 | 13.7 | +2% | 6.2 | +4.6" |
| MIL | Ryan Rollins | 17.2 | 12.1 | +6% | 4.4 | -2.7" |
| MIL | Kel'el Ware | 16.2 | 13.3 | +3% | 10.3 | +0.4" |
| MIL | Kyle Kuzma | 14.8 | 15.8 | +3% | 4.8 | +0.6" |
| MIL | Jaime Jaquez Jr. | 15.1 | 12.5 | +4% | 4.2 | -1.4" |
| UTAH | Brice Sensabaugh | 15.1 | 15.0 | +2% | 4.2 | -2.2" |
| UTAH | Jaxson Hayes | 9.4 | 9.6 | +0% | 6.5 | +0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Brayden Burries: más de 0.5 triples** ⚠️ suplente | **68%** | 71% | 65% | 1.3 ± 1.2 | 8/10 | 18/23 | - | 1.44 (69%) |
| **Ousmane Dieng: más de 0.5 triples** ⚠️ suplente | **68%** | 70% | 65% | 1.7 ± 1.4 | 6/10 | 7/13 | 3, 3, 4, 1 | 1.44 (70%) |
| **Kel'el Ware: más de 0.5 robos** ⚠️ suplente | **67%** | 71% | 61% | 1.4 ± 1.2 | 6/10 | 13/23 | 1 | 1.57 (64%) |
| **Keyonte George: más de 0.5 robos** | **65%** | 64% | 67% | 1.2 ± 1.2 | 5/10 | 12/22 | 0 | 1.42 (71%) |
| **Tyler Herro: más de 0.5 robos** | **65%** | 66% | 62% | 1.1 ± 1.1 | 8/10 | 15/21 | - | 1.53 (65%) |
| **Kel'el Ware: menos de 1.5 triples** ⚠️ suplente | **64%** | 64% | 64% | 1.3 ± 1.1 | 7/10 | 17/23 | 1 | 1.46 (68%) |
| **Ousmane Dieng: más de 6.5 puntos** ⚠️ suplente | **64%** | 73% | 53% | 11.9 ± 6.3 | 6/10 | 6/13 | 13, 11, 14, 5 | 1.77 (57%) |
| **Brayden Burries: más de 0.5 robos** ⚠️ suplente | **64%** | 69% | 57% | 1.4 ± 1.2 | 7/10 | 13/23 | - | 1.67 (60%) |

### Fichas de los jugadores destacados

#### Brayden Burries (bases/escoltas) vs Utah Jazz

- Minutos esperados: **24.3** (± 7.1); 23 partidos en la base.
- sin Myles Turner (4 partidos): 21.2 min vs 23.7 con él; ast -5%/min
- Su prop más probable hoy: **Brayden Burries: más de 0.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra bases/escoltas en triples: +6% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.3 triples?** (línea 0.5; 24.3 minutos esperados)

En corto:

- La pasó en 18 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 10 (últimos 40 partidos)
- El rival es #2 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple frontal (29% de sus tiros, 32% de acierto); el rival es #3 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): penetración 39% (51% de acierto), creado 30% (50% de acierto), recibe y tira 23% (29% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.9 triples intentados esperados al 33%
- Minutos: 24 esperados (suplente, ±7)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 24.3 esperados (suplente, ±7.1).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (23 partidos) (línea 0.5).
- ➖ Cómo produce triples: 3.9 triples intentados (su ritmo 5.5 por 36'; el rival concede +4% de triples en su reparto) × 33% esperado.
- ✅ Defensa: el rival concede +10% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ❌ Altura: mide 6'4", 1.7 pulgadas menos que los bases/escoltas del rival (-0.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Myles Turner (4 partidos): 21.2 min vs 23.7 con él; ast -5%/min.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): 3.9 triples intentados (su ritmo 5.5 por 36'; el rival concede +4% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 25.8 | 23.3 | - | - |
| Triples anotados | 0.8 | 1.4 | 1.1 | - | - |
| Triples intentados | 2.8 | 3.7 | 3.5 | - | - |
| % triples | 28.6% | 37.8% | 30.9% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +5%, vs defensa media -17%, vs defensa débil +6%; rebotes: vs defensa fuerte -1%, vs defensa media -6%, vs defensa débil +9%; asistencias: vs defensa fuerte +5%, vs defensa media +2%, vs defensa débil -21%; triples: vs defensa fuerte +27%, vs defensa media -36%, vs defensa débil +29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 32% | 35% | 37% |
| pintura | 27% | 47% | 45% | 48% |
| bajo el aro | 25% | 68% | 67% | 71% |
| triple de esquina | 11% | 35% | 38% | 36% |
| media distancia | 8% | 44% | 41% | 42% |

#### Ousmane Dieng (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **24.3** (± 9.3); 70 partidos en la base.
- sin Myles Turner (12 partidos): 30.0 min vs 21.0 con él; pts +24%/min, ast +14%/min
- Su prop más probable hoy: **Ousmane Dieng: más de 0.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.7 triples?** (línea 0.5; 24.3 minutos esperados)

En corto:

- La pasó en 7 de 13 esta temporada; los fallos, en partidos raros (jugó 5 min, jugó 2 min, jugó 6 min, jugó 13 min, jugó 3 min, jugó 16 min)
- Con 20+ minutos (hoy se esperan 24): 5 de 7 en sus últimos 15
- Hoy juega más que de costumbre (24 min frente a 16): con 20+ minutos, esta temporada y la pasada, la pasó 27 de 32 (84%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 9 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 11 de 11, con 2.6 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 33% de acierto); el rival es #3 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 37% (37% de acierto), creado 32% (42% de acierto), penetración 30% (62% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 0.98 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.4 triples intentados esperados al 36%
- Minutos: 24 esperados (suplente, ±9)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 24.3 esperados (suplente, ±9.3).
- ✅ Forma: 1.8 en sus últimos 5, 1.1 esta temporada (13 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 4.4 triples intentados (su ritmo 5.9 por 36'; el rival concede +4% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +4% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +3%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ✅ Altura: mide 6'9", 1.6 pulgadas más que los aleros/ala-pívots del rival (+0.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 3, 4, 1 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Myles Turner (12 partidos): 30.0 min vs 21.0 con él; pts +24%/min, ast +14%/min.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.7** (por componentes 1.6 · por tasa por minuto y defensa rival 1.7): 4.4 triples intentados (su ritmo 5.9 por 36'; el rival concede +4% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.0 | 16.5 | 15.8 | 19.4 | 22.0 |
| Triples anotados | 1.8 | 1.3 | 1.1 | 1.1 | 2.8 |
| Triples intentados | 3.6 | 2.8 | 2.6 | 3.2 | 4.0 |
| % triples | 50.0% | 46.4% | 41.2% | 34.1% | 68.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +7%, vs defensa media -12%, vs defensa débil -1%; rebotes: vs defensa fuerte +0%, vs defensa media -10%, vs defensa débil +12%; asistencias: vs defensa fuerte -17%, vs defensa media +18%, vs defensa débil +1%; triples: vs defensa fuerte -18%, vs defensa media -27%, vs defensa débil +52%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 33% | 35% | 37% |
| pintura | 20% | 44% | 45% | 48% |
| bajo el aro | 17% | 69% | 67% | 71% |
| media distancia | 14% | 41% | 41% | 42% |
| triple de esquina | 8% | 44% | 38% | 36% |

#### Kel'el Ware (pívots) vs Utah Jazz

- Minutos esperados: **30.1** (± 4.4); 101 partidos en la base.
- sin Myles Turner (4 partidos): 27.0 min vs 19.3 con él; reb -5%/min, ast +12%/min
- Su prop más probable hoy: **Kel'el Ware: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra pívots en robos: -5% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.4 robos?** (línea 0.5; 30.1 minutos esperados)

En corto:

- La pasó en 13 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 3 de 3 en sus últimos 15
- Hoy juega más que de costumbre (30 min frente a 24): con 26+ minutos, esta temporada y la pasada, la pasó 15 de 25 (60%)
- Contra las ~10 mejores defensas en robos a pívots: 8 de 18 (últimos 40 partidos)
- El rival es #19 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.8 balones por partido con él en pista y robó el 15%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 30 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 30.1 esperados (suplente, ±4.4).
- ✅ Forma: 1.2 en sus últimos 5, 0.7 esta temporada (23 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.5% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -5% de robos por minuto a pívots (defensa media); ajuste aplicado -5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Myles Turner (4 partidos): 27.0 min vs 19.3 con él; reb -5%/min, ast +12%/min.

- ⚠️ Alertas: suplente.
- Robos **1.4** (por componentes 1.5 · por tasa por minuto y defensa rival 1.3): roba el 12.5% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.4 | 24.5 | 20.7 | 22.4 | 14.0 |
| Robos | 1.2 | 1.0 | 0.7 | 0.8 | 1.0 |
| % de las pérdidas del rival que roba | 20.0% | 14.7% | 12.4% | 11.7% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +12%, vs defensa débil +10%; rebotes: vs defensa fuerte -7%, vs defensa media +4%, vs defensa débil +7%; asistencias: vs defensa fuerte -3%, vs defensa media -8%, vs defensa débil +10%; triples: vs defensa fuerte -10%, vs defensa media -4%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 49% | 68% | 67% | 71% |
| triple frontal | 26% | 33% | 35% | 37% |
| pintura | 14% | 36% | 45% | 48% |
| triple de esquina | 8% | 44% | 38% | 36% |
| media distancia | 2% | 37% | 41% | 42% |

#### Keyonte George (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **37.3** (± 3.9); 76 partidos en la base.
- Svi Mykhailiuk ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Lauri Markkanen, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +4%, asistencias +0%)
- Lauri Markkanen ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Keyonte George: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 robos?** (línea 0.5; 37.3 minutos esperados)

En corto:

- La pasó en 12 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 33+ minutos (hoy se esperan 37): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 33+ minutos: 7 de 7, con 1.9 de media (últimos 60 partidos)
- El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.6 balones por partido con él en pista y robó el 10%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- Minutos: 37 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 37.3 esperados (titular, ±3.9).
- ✅ Forma: 1.8 en sus últimos 5, 1.0 esta temporada (22 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Svi Mykhailiuk ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Lauri Markkanen, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +4%, asistencias +0%).
- ⚠️ Lauri Markkanen ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): roba el 11.6% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 38.0 | 36.0 | 34.2 | 33.1 | 29.0 |
| Robos | 1.8 | 1.0 | 1.0 | 1.1 | 0.0 |
| % de las pérdidas del rival que roba | 16.1% | 10.4% | 10.7% | 12.9% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -5%, vs defensa débil +7%; rebotes: vs defensa fuerte -8%, vs defensa media +6%, vs defensa débil +3%; asistencias: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +10%; triples: vs defensa fuerte -5%, vs defensa media +9%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 36% | 35% | 36% |
| pintura | 30% | 48% | 45% | 42% |
| media distancia | 15% | 43% | 41% | 43% |
| bajo el aro | 12% | 69% | 67% | 68% |
| triple de esquina | 5% | 36% | 38% | 39% |

#### Tyler Herro (bases/escoltas) vs Utah Jazz

- Minutos esperados: **34.8** (± 4.3); 55 partidos en la base.
- sin Myles Turner (4 partidos): 33.2 min vs 31.4 con él; reb -9%/min, ast +7%/min
- Su prop más probable hoy: **Tyler Herro: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra bases/escoltas en robos: +17% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.1 robos?** (línea 0.5; 34.8 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 7 de 11, con 0.9 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +17% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.8 balones por partido con él en pista y robó el 15%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 35 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 34.8 esperados (titular, ±4.3).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (21 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +17% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +17%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Myles Turner (4 partidos): 33.2 min vs 31.4 con él; reb -9%/min, ast +7%/min.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 11.7% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.2 | 32.5 | 31.8 | 31.3 | - |
| Robos | 1.2 | 1.2 | 1.0 | 0.7 | - |
| % de las pérdidas del rival que roba | 14.3% | 15.4% | 12.4% | 8.3% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -6%, vs defensa débil +6%; rebotes: vs defensa fuerte -0%, vs defensa media -3%, vs defensa débil +3%; asistencias: vs defensa fuerte -12%, vs defensa media +14%, vs defensa débil +4%; triples: vs defensa fuerte +7%, vs defensa media -8%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 37% | 35% | 37% |
| pintura | 30% | 53% | 45% | 48% |
| bajo el aro | 17% | 64% | 67% | 71% |
| media distancia | 9% | 36% | 41% | 42% |
| triple de esquina | 6% | 44% | 38% | 36% |

## Orlando Magic @ Cleveland Cavaliers

Diferencia esperada: Cleveland Cavaliers por 1.5.

Parte de lesiones: Jonathan Isaac (Out); Jarrett Allen (Day-To-Day); Evan Mobley (Out); Paolo Banchero (Out); Norchad Omier (Out); Meleek Thomas (Day-To-Day); Nae'Qwan Tomlin (Out); Izaiyah Nelson (Out); Noah Penda (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| ORL | Franz Wagner | 25.0 | 27.2 | +1% | 6.6 | +2.1" |
| CLE | Donovan Mitchell | 25.1 | 27.5 | -0% | 4.5 | -3.1" |
| CLE | James Harden | 19.4 | 22.5 | -0% | 4.8 | -0.1" |
| ORL | Desmond Bane | 19.1 | 20.0 | -1% | 4.0 | +1.7" |
| ORL | Wendell Carter Jr. | 13.3 | 10.7 | -1% | 9.2 | +1.3" |
| CLE | Jarrett Allen | 14.3 | 13.6 | -4% | 9.3 | -1.1" |
| ORL | Anthony Black | 15.5 | 13.8 | -1% | 4.5 | +2.7" |
| ORL | Tristan da Silva | 13.5 | 15.0 | +3% | 4.1 | +0.1" |
| CLE | Peyton Watson | 12.6 | 11.5 | +0% | 4.4 | +2.9" |
| CLE | Jaylon Tyson | 10.4 | 7.1 | +0% | 4.2 | +0.9" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Wendell Carter Jr. | **más de 6.5 rebotes** | **78%** | 1.29 | 9.2 | 8/10 |
| Anthony Black | **más de 2.5 asistencias** | **76%** | 1.32 | 4.4 | 8/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **James Harden: menos de 1.5 robos** | **74%** | 79% | 67% | 0.9 ± 1.0 | 8/10 | 17/20 | 1, 0, 2 | 1.44 (69%) |
| **Franz Wagner: más de 0.5 robos** | **65%** | 67% | 62% | 1.2 ± 1.1 | 5/10 | 13/20 | - | 1.53 (66%) |
| **Peyton Watson: más de 1.5 asistencias** | **64%** | 66% | 61% | 2.3 ± 1.5 | 7/10 | 14/18 | 0 | 1.54 (65%) |
| **Desmond Bane: más de 0.5 robos** | **64%** | 63% | 66% | 1.1 ± 1.1 | 8/10 | 13/19 | 2, 1, 1, 2 | 1.44 (69%) |
| **Wendell Carter Jr.: más de 0.5 robos** | **64%** | 68% | 57% | 1.2 ± 1.1 | 6/10 | 14/20 | 1, 0, 0, 1 | 1.66 (60%) |
| **Jarrett Allen: menos de 1.5 tapones** | **62%** | 62% | 62% | 1.4 ± 1.2 | 8/10 | 12/19 | 0, 2 | 1.50 (67%) |
| **Jarrett Allen: más de 0.5 robos** | **62%** | 62% | 63% | 1.0 ± 1.0 | 7/10 | 12/19 | 0, 3 | 1.52 (66%) |
| **Wendell Carter Jr.: más de 7.5 rebotes** | **62%** | 67% | 54% | 9.2 ± 3.3 | 6/10 | 14/20 | 5, 11, 7, 5 | 1.71 (58%) |

### Fichas de los jugadores destacados

#### James Harden (bases/escoltas) vs Orlando Magic

- Minutos esperados: **34.6** (± 3.0); 105 partidos en la base.
- Evan Mobley ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **James Harden: menos de 1.5 robos** (74%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra bases/escoltas en robos: -2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 0.9 robos?** (línea 1.5; 34.6 minutos esperados)

En corto:

- La pasó en 17 de 20 esta temporada (falló con 3, 2, 2)
- Con 31+ minutos (hoy se esperan 35): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 10 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 34.6 esperados (titular, ±3.0).
- ✅ Forma: 0.4 en sus últimos 5, 0.8 esta temporada (20 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.5% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Evan Mobley ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): roba el 9.5% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.8 | 34.2 | 33.8 | 35.2 | 35.0 |
| Robos | 0.4 | 0.9 | 0.8 | 1.3 | 1.0 |
| % de las pérdidas del rival que roba | 3.3% | 9.2% | 8.0% | 13.1% | 18.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media +2%, vs defensa débil -4%; rebotes: vs defensa fuerte -10%, vs defensa media -0%, vs defensa débil +13%; asistencias: vs defensa fuerte -9%, vs defensa media -10%, vs defensa débil +18%; triples: vs defensa fuerte +4%, vs defensa media -4%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 37% | 35% | 35% |
| pintura | 22% | 41% | 45% | 44% |
| bajo el aro | 18% | 61% | 67% | 68% |
| media distancia | 8% | 42% | 41% | 43% |
| triple de esquina | 5% | 43% | 38% | 39% |

#### Franz Wagner (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **35.6** (± 3.0); 60 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +2%, asistencias -3%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Franz Wagner: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +9%.

**¿Por qué 1.2 robos?** (línea 0.5; 35.6 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 12 de 14, con 1.9 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 9%
- El rival es #21 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.6 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (20 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +2%, asistencias -3%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 10.7% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 35.9 | 36.2 | 29.9 | - |
| Robos | 0.8 | 0.8 | 1.1 | 1.1 | - |
| % de las pérdidas del rival que roba | 8.5% | 8.7% | 10.3% | 11.4% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -2%, vs defensa débil +12%; rebotes: vs defensa fuerte +3%, vs defensa media +4%, vs defensa débil -5%; asistencias: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +2%; triples: vs defensa fuerte -11%, vs defensa media -8%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 38% | 45% | 45% | 44% |
| bajo el aro | 28% | 69% | 67% | 64% |
| triple frontal | 19% | 30% | 35% | 36% |
| media distancia | 9% | 38% | 41% | 42% |
| triple de esquina | 5% | 32% | 38% | 39% |

#### Peyton Watson (bases/escoltas) vs Orlando Magic

- Minutos esperados: **27.5** (± 3.0); 72 partidos en la base.
- Evan Mobley ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Peyton Watson: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Orlando Magic contra bases/escoltas en asistencias: -5% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 2.3 asistencias?** (línea 1.5; 27.5 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 1, 0, 1, 1)
- Con 24+ minutos (hoy se esperan 28): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 9 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 11 de 15, con 2.1 de media (últimos 60 partidos)
- El rival es #23 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Asistencias esperadas: 2.0 por partido si sus compañeros metieran lo normal (tiene 2.1; con él en pista metieron el 104% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.0%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- Minutos: 28 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 27.5 esperados (titular, ±3.0).
- ✅ Forma: 2.2 en sus últimos 5, 2.4 esta temporada (18 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.0% de las canastas de sus compañeros en pista × 18.8 canastas de compañeros esperadas (su equipo 41.0 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -5% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Evan Mobley ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.3** (por componentes 2.3 · por tasa por minuto y defensa rival 2.3): asiste el 12.0% de las canastas de sus compañeros en pista × 18.8 canastas de compañeros esperadas (su equipo 41.0 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.8 | 27.1 | 27.7 | 29.6 | 35.0 |
| Asistencias | 2.2 | 2.1 | 2.4 | 2.1 | 0.0 |
| % de las canastas de compañeros que asiste | 11.0% | 10.0% | 11.5% | 9.1% | 0.0% |
| Pérdidas por jugada | 10.1% | 13.7% | 13.2% | 12.3% | 9.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +12%, vs defensa débil +0%; rebotes: vs defensa fuerte +11%, vs defensa media -15%, vs defensa débil +2%; asistencias: vs defensa fuerte -22%, vs defensa media +1%, vs defensa débil +16%; triples: vs defensa fuerte -23%, vs defensa media +8%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 30% | 64% | 67% | 68% |
| pintura | 23% | 43% | 45% | 44% |
| triple frontal | 20% | 31% | 35% | 35% |
| triple de esquina | 17% | 42% | 38% | 39% |
| media distancia | 9% | 40% | 41% | 43% |

#### Desmond Bane (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **33.9** (± 3.0); 110 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -9%, asistencias +3%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Desmond Bane: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en robos: -6% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.9 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 11 de 16, con 0.9 de media (últimos 60 partidos)
- El rival es #22 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 14%
- El rival es #21 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (19 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.9% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -6% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 1, 2 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -9%, asistencias +3%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): roba el 11.9% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 34.3 | 34.5 | 33.9 | 37.0 |
| Robos | 0.8 | 1.4 | 1.1 | 1.1 | 1.5 |
| % de las pérdidas del rival que roba | 8.2% | 14.3% | 11.1% | 11.3% | 17.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -3%, vs defensa débil +9%; rebotes: vs defensa fuerte +4%, vs defensa media +8%, vs defensa débil -10%; asistencias: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +4%; triples: vs defensa fuerte -12%, vs defensa media +3%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 40% | 35% | 36% |
| bajo el aro | 22% | 62% | 67% | 64% |
| pintura | 21% | 44% | 45% | 44% |
| media distancia | 12% | 45% | 41% | 42% |
| triple de esquina | 9% | 43% | 38% | 39% |

#### Wendell Carter Jr. (pívots) vs Cleveland Cavaliers

- Minutos esperados: **33.0** (± 4.5); 107 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +1%, asistencias -2%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Wendell Carter Jr.: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra pívots en robos: +17% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.2 robos?** (línea 0.5; 33.0 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 7 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 12 de 20, con 1.0 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +17% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 11%
- El rival es #21 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 33 esperados (titular, ±5)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 33.0 esperados (titular, ±4.5).
- ✅ Forma: 1.8 en sus últimos 5, 1.1 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +17% de robos por minuto a pívots (defensa débil); ajuste aplicado +17%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 0, 0, 1 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +1%, asistencias -2%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.0 · por tasa por minuto y defensa rival 1.3): roba el 10.4% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 31.7 | 32.5 | 29.7 | 32.0 |
| Robos | 1.8 | 1.0 | 1.1 | 0.7 | 0.5 |
| % de las pérdidas del rival que roba | 17.6% | 10.9% | 10.9% | 8.6% | 6.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media -1%, vs defensa débil +1%; rebotes: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +7%; asistencias: vs defensa fuerte +3%, vs defensa media +6%, vs defensa débil -8%; triples: vs defensa fuerte -20%, vs defensa media -4%, vs defensa débil +25%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 38% | 79% | 67% | 64% |
| triple frontal | 22% | 35% | 35% | 36% |
| pintura | 20% | 38% | 45% | 44% |
| triple de esquina | 12% | 32% | 38% | 39% |
| media distancia | 8% | 43% | 41% | 42% |

## Washington Wizards @ New York Knicks

Diferencia esperada: New York Knicks por 10.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Jordan Clarkson (Out); OG Anunoby (Day-To-Day); Deandre Ayton (Out); Justin Champagnie (Out); Jamir Watkins (Out); Jaden Akins (Day-To-Day); Tristan Vukcevic (Out); Felix Okpara (Suspension).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| WSH | Anthony Davis | 22.9 | 24.3 | -3% | 10.3 | +2.2" |
| NY | Jalen Brunson | 25.3 | 23.8 | +0% | 3.4 | -2.8" |
| WSH | AJ Dybantsa | 16.7 | 17.9 | -3% | 7.5 | +1.2" |
| NY | OG Anunoby | 18.8 | 15.8 | +6% | 6.2 | -1.7" |
| NY | Mikal Bridges | 13.0 | 12.9 | +1% | 4.3 | +1.2" |
| NY | Karl-Anthony Towns | 21.8 | 22.1 | +7% | 13.6 | +0.0" |
| WSH | Kyshawn George | 16.0 | 17.6 | -3% | 4.5 | +0.2" |
| NY | Josh Hart | 10.6 | 7.0 | +1% | 7.3 | +0.2" |
| WSH | Trae Young | 15.5 | 16.2 | -4% | 2.3 | -1.8" |
| WSH | Alex Sarr | 10.4 | 11.6 | -6% | 6.0 | +0.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **AJ Dybantsa: menos de 1.5 robos** | **72%** | 77% | 64% | 0.9 ± 1.0 | 8/10 | 14/18 | - | 1.45 (69%) |
| **Alex Sarr: menos de 1.5 tapones** | **67%** | 69% | 65% | 1.1 ± 1.1 | 7/10 | 15/21 | 0, 2 | 1.44 (69%) |
| **Alex Sarr: más de 0.5 triples** | **67%** | 69% | 64% | 1.2 ± 1.1 | 10/10 | 16/21 | 1, 0 | 1.45 (69%) |
| **Trae Young: más de 0.5 robos** | **67%** | 68% | 65% | 1.0 ± 1.0 | 8/10 | 17/22 | 2 | 1.43 (70%) |
| **Anthony Davis: más de 0.5 robos** | **66%** | 67% | 64% | 1.0 ± 1.0 | 8/10 | 16/19 | - | 1.44 (69%) |
| **Mikal Bridges: más de 0.5 robos** | **65%** | 66% | 63% | 1.2 ± 1.2 | 6/10 | 13/22 | 0, 0, 3 | 1.52 (66%) |
| **OG Anunoby: más de 0.5 tapones** | **63%** | 64% | 60% | 1.0 ± 1.0 | 8/10 | 11/18 | 0, 1, 0 | 1.59 (63%) |
| **Tre Johnson: menos de 1.5 triples** ⚠️ suplente | **62%** | 65% | 58% | 1.3 ± 1.6 | 6/10 | 13/20 | 2 | 1.61 (62%) |

### Fichas de los jugadores destacados

#### AJ Dybantsa (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **35.0** (± 3.1); 18 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **AJ Dybantsa: menos de 1.5 robos** (72%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en robos: -14% respecto a la media; ajuste por su historial contra defensas similares: -9%.

**¿Por qué 0.9 robos?** (línea 1.5; 35.0 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 2, 3, 4, 3)
- Con 31+ minutos (hoy se esperan 35): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 35.0 esperados (titular, ±3.1).
- ✅ Forma: 0.6 en sus últimos 5, 1.1 esta temporada (18 partidos) (línea 1.5).
- ➖ Cómo produce robos: roba el 12.4% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -14% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -14%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **0.9** (por componentes 1.1 · por tasa por minuto y defensa rival 0.9): roba el 12.4% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.6 | 35.9 | 34.4 | - | - |
| Robos | 0.6 | 1.1 | 1.1 | - | - |
| % de las pérdidas del rival que roba | 8.1% | 12.6% | 12.7% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +10%, vs defensa débil -10%; rebotes: vs defensa fuerte -5%, vs defensa débil +1%; asistencias: vs defensa fuerte -6%, vs defensa media -2%, vs defensa débil +38%; triples: vs defensa fuerte -8%, vs defensa media -25%, vs defensa débil +41%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 64% | 67% | 66% |
| pintura | 28% | 35% | 45% | 42% |
| media distancia | 14% | 43% | 41% | 40% |
| triple frontal | 14% | 31% | 35% | 34% |
| triple de esquina | 12% | 33% | 38% | 38% |

#### Alex Sarr (pívots) vs New York Knicks

- Minutos esperados: **26.1** (± 4.8); 69 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Alex Sarr: menos de 1.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra pívots en tapones: -8% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.1 tapones?** (línea 1.5; 26.1 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 3, 2, 3, 2)
- Con 22+ minutos (hoy se esperan 26): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 14 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 13 de 18, con 0.9 de media (últimos 60 partidos)
- El rival es #21 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Oportunidades de tapón (últimos 10): 30.6 tiros de 2 del rival por partido con él en pista; taponó el 4.6%
- El rival es #19 de 30 en tiros de 2 por partido (#1 = el que más; 50.2)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #24 de 30
- Minutos: 26 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 26.1 esperados (titular, ±4.8).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (21 partidos), 2.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 4.2% de los tiros de 2 del rival en pista × 53.2 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -8% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -8%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): tapona el 4.2% de los tiros de 2 del rival en pista × 53.2 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 27.3 | 26.5 | 27.2 | 27.0 |
| Tapones | 0.8 | 1.4 | 1.1 | 2.0 | 1.0 |
| % de los tiros de 2 del rival que tapona | 3.0% | 4.6% | 3.8% | 6.2% | 3.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +3%, vs defensa débil +5%; rebotes: vs defensa fuerte -4%, vs defensa media +10%, vs defensa débil -3%; asistencias: vs defensa fuerte +5%, vs defensa media -18%, vs defensa débil +9%; triples: vs defensa fuerte -18%, vs defensa media +3%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 75% | 67% | 66% |
| pintura | 31% | 41% | 45% | 42% |
| triple frontal | 24% | 36% | 35% | 34% |
| media distancia | 7% | 36% | 41% | 40% |
| triple de esquina | 6% | 33% | 38% | 38% |

#### Trae Young (bases/escoltas) vs New York Knicks

- Minutos esperados: **31.2** (± 3.3); 37 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Trae Young: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra bases/escoltas en robos: -15% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.0 robos?** (línea 0.5; 31.2 minutos esperados)

En corto:

- La pasó en 17 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 7 de 10, con 0.9 de media (últimos 60 partidos)
- El rival es #29 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.3 balones por partido con él en pista y robó el 21%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 31.2 esperados (titular, ±3.3).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (22 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.7% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -15% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -15%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 14.7% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.0 | 32.6 | 34.1 | 25.5 | 31.0 |
| Robos | 1.4 | 1.5 | 1.3 | 0.9 | 2.0 |
| % de las pérdidas del rival que roba | 23.3% | 20.5% | 14.6% | 10.9% | 22.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +9%; rebotes: vs defensa fuerte -30%, vs defensa media +36%, vs defensa débil -18%; asistencias: vs defensa fuerte -5%, vs defensa media -9%, vs defensa débil +17%; triples: vs defensa fuerte +11%, vs defensa media -10%, vs defensa débil -6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 36% | 35% | 34% |
| pintura | 24% | 42% | 45% | 42% |
| media distancia | 15% | 40% | 41% | 40% |
| bajo el aro | 11% | 64% | 67% | 66% |
| triple de esquina | 5% | 36% | 38% | 38% |

#### Anthony Davis (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **35.5** (± 3.0); 39 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Anthony Davis: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en robos: -14% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 robos?** (línea 0.5; 35.5 minutos esperados)

En corto:

- La pasó en 16 de 19 esta temporada (falló con 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 11 de 14, con 1.2 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 12%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 35.5 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.7% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -14% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -14%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 12.7% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.8 | 35.7 | 34.5 | 31.2 | - |
| Robos | 1.0 | 1.0 | 1.2 | 1.1 | - |
| % de las pérdidas del rival que roba | 11.9% | 11.8% | 12.9% | 13.8% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -7%, vs defensa débil +12%; rebotes: vs defensa fuerte -8%, vs defensa media +5%, vs defensa débil +8%; asistencias: vs defensa fuerte -18%, vs defensa media -3%, vs defensa débil +28%; triples: vs defensa fuerte +11%, vs defensa media -58%, vs defensa débil +41%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 75% | 67% | 66% |
| pintura | 30% | 42% | 45% | 42% |
| media distancia | 22% | 39% | 41% | 40% |
| triple frontal | 11% | 30% | 35% | 34% |
| triple de esquina | 2% | 40% | 38% | 38% |

#### Mikal Bridges (bases/escoltas) vs Washington Wizards

- Minutos esperados: **32.9** (± 3.1); 120 partidos en la base.
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Mikal Bridges: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra bases/escoltas en robos: +8% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.2 robos?** (línea 0.5; 32.9 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 22 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 0 de 4, con 0.0 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 11%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 32.9 esperados (titular, ±3.1).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (22 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.2% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +8% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +8%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 3 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): roba el 12.2% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 32.4 | 28.2 | 32.9 | 28.3 |
| Robos | 0.8 | 1.0 | 1.0 | 1.2 | 1.0 |
| % de las pérdidas del rival que roba | 8.5% | 11.2% | 12.4% | 12.8% | 8.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -5%, vs defensa débil +8%; rebotes: vs defensa fuerte -5%, vs defensa media -11%, vs defensa débil +10%; asistencias: vs defensa fuerte -12%, vs defensa media -7%, vs defensa débil +23%; triples: vs defensa fuerte -4%, vs defensa media +7%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 23% | 33% | 35% | 35% |
| bajo el aro | 22% | 76% | 67% | 69% |
| triple de esquina | 20% | 38% | 38% | 40% |
| pintura | 20% | 45% | 45% | 42% |
| media distancia | 15% | 46% | 41% | 42% |

## LA Clippers @ Minnesota Timberwolves

Diferencia esperada: Minnesota Timberwolves por 7.5.

Parte de lesiones: Donte DiVincenzo (Out); Jordan Miller (Out); Jaden McDaniels (Day-To-Day); Jaylen Clark (Out); LaMelo Ball (Out); Anthony Edwards (Out); Yanic Konan Niederhauser (Out); Bradley Beal (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIN | Ayo Dosunmu | 21.2 | 17.9 | +2% | 4.0 | -0.0" |
| MIN | Jonathan Kuminga | 17.3 | 15.4 | -2% | 6.3 | -0.6" |
| MIN | Jaden McDaniels | 17.0 | 19.0 | -2% | 6.5 | +1.4" |
| LAC | Rui Hachimura | 14.7 | 15.0 | -3% | 6.0 | -0.8" |
| LAC | Brandon Ingram | 16.4 | 13.5 | -3% | 5.5 | -0.8" |
| LAC | Darius Garland | 17.3 | 18.9 | -3% | 2.3 | -3.7" |
| MIN | Rudy Gobert | 11.2 | 9.2 | +3% | 10.0 | +0.4" |
| LAC | Derrick Jones Jr. | 10.6 | 10.7 | -3% | 4.4 | -2.8" |
| MIN | Terrence Shannon Jr. | 17.6 | 16.0 | +2% | 3.3 | +2.0" |
| LAC | Max Strus | 9.0 | 7.5 | -2% | 4.3 | +0.3" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Rudy Gobert: menos de 1.5 tapones** | **66%** | 67% | 65% | 1.2 ± 1.2 | 7/10 | 16/21 | 1, 0, 3, 1, 1 | 1.42 (71%) |
| **Derrick Jones Jr.: más de 0.5 triples** | **66%** | 68% | 62% | 1.3 ± 1.2 | 6/10 | 15/20 | 4, 2, 0, 1, 1 | 1.51 (66%) |
| **Terrence Shannon Jr.: menos de 7.5 reb+ast** | **63%** | 67% | 55% | 6.5 ± 2.7 | 7/10 | 15/20 | 3, 5, 4, 0, 0 | 1.69 (59%) |
| **Rui Hachimura: más de 1.5 triples** | **62%** | 64% | 59% | 2.2 ± 1.5 | 7/10 | 13/18 | 2, 1, 1, 2 | 1.60 (63%) |
| **Jaden McDaniels: más de 1.5 robos+tapones** | **62%** | 62% | 62% | 1.9 ± 1.4 | 9/10 | 18/23 | 2, 2, 0, 3, 1 | 1.54 (65%) |
| **Trey Lyles: menos de 1.5 triples** ⚠️ suplente | **62%** | 62% | 61% | 1.3 ± 1.2 | 5/10 | 16/23 | 1, 1 | 1.54 (65%) |
| **Rudy Gobert: más de 1.5 asistencias** | **61%** | 63% | 58% | 2.3 ± 1.6 | 8/10 | 12/21 | 4, 4, 1, 2, 2 | 1.61 (62%) |
| **Jaden McDaniels: menos de 1.5 robos** | **61%** | 60% | 62% | 1.2 ± 1.1 | 2/10 | 11/23 | 2, 1, 0, 3, 1 | 1.50 (67%) |

### Fichas de los jugadores destacados

#### Rudy Gobert (pívots) vs LA Clippers

- Minutos esperados: **29.8** (± 3.6); 108 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +13%, asistencias +17%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -4%, asistencias +2%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Rudy Gobert: menos de 1.5 tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra pívots en tapones: -1% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.2 tapones?** (línea 1.5; 29.8 minutos esperados)

En corto:

- La pasó en 16 de 21 esta temporada (falló con 2, 3, 2, 2)
- Con 26+ minutos (hoy se esperan 30): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 13 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 7 de 14, con 2.1 de media (últimos 60 partidos)
- El rival es #16 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de tapón (últimos 10): 35.3 tiros de 2 del rival por partido con él en pista; taponó el 2.8%
- El rival es #23 de 30 en tiros de 2 por partido (#1 = el que más; 49.0)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #14 de 30
- Minutos: 30 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 29.8 esperados (titular, ±3.6).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.4% de los tiros de 2 del rival en pista × 52.4 tiros de 2 esperados del rival.
- ➖ Defensa: el rival concede -1% de tapones por minuto a pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 3, 1, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +13%, asistencias +17%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -4%, asistencias +2%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): tapona el 3.4% de los tiros de 2 del rival en pista × 52.4 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 29.7 | 29.5 | 31.1 | 30.8 |
| Tapones | 0.8 | 1.0 | 1.0 | 1.6 | 1.2 |
| % de los tiros de 2 del rival que tapona | 2.2% | 2.8% | 3.1% | 4.4% | 3.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +0%, vs defensa débil +12%; rebotes: vs defensa fuerte -9%, vs defensa media -1%, vs defensa débil +8%; asistencias: vs defensa fuerte -5%, vs defensa media -0%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 82% | 67% | 67% | 70% |
| pintura | 15% | 40% | 45% | 45% |
| triple frontal | 2% | 28% | 35% | 36% |
| media distancia | 1% | 36% | 41% | 41% |
| triple de esquina | 0% | 36% | 38% | 39% |

#### Derrick Jones Jr. (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **27.9** (± 3.3); 71 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Derrick Jones Jr.: más de 0.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.3 triples?** (línea 0.5; 27.9 minutos esperados)

En corto:

- La pasó en 15 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 6 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 9 de 16, con 1.1 de media (últimos 60 partidos)
- El rival es #26 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Su zona principal es triple frontal (26% de sus tiros, 37% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 42% (36% de acierto), corte 21% (83% de acierto), penetración 15% (53% de acierto); en recibe y tira el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 38%
- Minutos: 28 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 27.9 esperados (titular, ±3.3).
- ✅ Forma: 1.2 en sus últimos 5, 1.6 esta temporada (20 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.7 por 36'; el rival concede -8% de triples en su reparto) × 38% esperado.
- ❌ Defensa: el rival concede -10% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'6", 2.8 pulgadas menos que los aleros/ala-pívots del rival (-1.0% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 2, 0, 1, 1 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): 3.3 triples intentados (su ritmo 4.7 por 36'; el rival concede -8% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.8 | 26.9 | 28.1 | 26.9 | 29.6 |
| Triples anotados | 1.2 | 1.1 | 1.6 | 1.1 | 1.6 |
| Triples intentados | 3.2 | 3.1 | 3.7 | 3.1 | 2.4 |
| % triples | 37.5% | 35.5% | 43.2% | 35.7% | 66.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media +1%, vs defensa débil -5%; rebotes: vs defensa fuerte -9%, vs defensa media +13%, vs defensa débil -2%; asistencias: vs defensa fuerte -0%, vs defensa media -27%, vs defensa débil +15%; triples: vs defensa fuerte -7%, vs defensa media -21%, vs defensa débil +56%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 37% | 71% | 67% | 64% |
| triple frontal | 26% | 37% | 35% | 34% |
| triple de esquina | 18% | 41% | 38% | 38% |
| pintura | 17% | 42% | 45% | 42% |
| media distancia | 2% | 36% | 41% | 39% |

#### Terrence Shannon Jr. (bases/escoltas) vs LA Clippers

- Minutos esperados: **27.7** (± 3.7); 71 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +2%, asistencias +2%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples +14%, asistencias +2%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Terrence Shannon Jr.: menos de 7.5 reb+ast** (63%). Con 80% de probabilidad: más de 3.5 / menos de 9.5.
- Defensa de LA Clippers contra bases/escoltas en reb+ast: -0% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 6.5 reb+ast?** (línea 7.5; 27.7 minutos esperados)

En corto:

- La pasó en 15 de 20 esta temporada (falló con 8, 10, 9, 8)
- Con 24+ minutos (hoy se esperan 28): 5 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 13 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 5 de 8, con 5.6 de media (últimos 60 partidos)
- El rival es #23 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #19 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #15 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 29.0 tiros fallados del rival y 25.0 de su equipo por partido; se queda el 8% y el 3%; el rival falla 46.8 tiros por partido (#22 de 30, #1 = el que más falla)
- Su equipo no tiene a LaMelo Ball, Anthony Edwards: más tiros y balón para él
- Minutos: 28 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 27.7 esperados (titular, ±3.7).
- ✅ Forma: 5.8 en sus últimos 5, 6.2 esta temporada (20 partidos), 2.3 la temporada pasada (línea 7.5).
- ➖ Cómo produce rebotes: defensivos 2.6 = captura el 9.9% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 47.0) × 58% del partido; ofensivos 0.6 = 2.4% de los fallos de su equipo × 45.0.
- ➖ Cómo produce asistencias: asiste el 15.1% de las canastas de sus compañeros en pista × 18.8 canastas de compañeros esperadas (su equipo 42.4 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -3% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -0%.
- ❌ Altura: mide 6'6", 2.0 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 5, 4, 0, 0 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +2%, asistencias +2%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples +14%, asistencias +2%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin LaMelo Ball: más tiros para él.
- Rebotes **3.3** (por componentes 3.2 · por tasa por minuto y defensa rival 3.3): defensivos 2.6 = captura el 9.9% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 47.0) × 58% del partido; ofensivos 0.6 = 2.4% de los fallos de su equipo × 45.0.
- Asistencias **3.2** (por componentes 3.0 · por tasa por minuto y defensa rival 3.3): asiste el 15.1% de las canastas de sus compañeros en pista × 18.8 canastas de compañeros esperadas (su equipo 42.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.8 | 26.9 | 24.2 | 13.8 | 14.2 |
| Rebotes | 3.0 | 2.9 | 3.2 | 1.3 | 1.2 |
| % de los fallos del rival que captura | 6.6% | 7.6% | 10.5% | 8.1% | 8.3% |
| % de los fallos de su equipo que captura | 3.6% | 2.8% | 2.4% | 1.8% | 0.0% |
| Asistencias | 2.8 | 3.4 | 3.0 | 1.0 | 1.2 |
| % de las canastas de compañeros que asiste | 12.9% | 17.0% | 15.6% | 8.9% | 10.0% |
| Pérdidas por jugada | 10.9% | 12.0% | 12.5% | 10.1% | 7.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +9%, vs defensa débil +3%; rebotes: vs defensa fuerte -12%, vs defensa media +3%, vs defensa débil +15%; asistencias: vs defensa fuerte +12%, vs defensa media -21%, vs defensa débil +1%; triples: vs defensa fuerte -22%, vs defensa media +13%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 62% | 67% | 70% |
| triple frontal | 25% | 39% | 35% | 36% |
| pintura | 20% | 42% | 45% | 45% |
| triple de esquina | 15% | 38% | 38% | 39% |
| media distancia | 6% | 38% | 41% | 41% |

#### Rui Hachimura (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **32.5** (± 3.8); 96 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Rui Hachimura: más de 1.5 triples** (62%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.2 triples?** (línea 1.5; 32.5 minutos esperados)

En corto:

- La pasó en 13 de 18 esta temporada (falló con 1, 0, 1, 1)
- Con 29+ minutos (hoy se esperan 33): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 9 de 11, con 2.5 de media (últimos 60 partidos)
- El rival es #26 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Su zona principal es triple frontal (29% de sus tiros, 43% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 42% (44% de acierto), creado 24% (44% de acierto), penetración 22% (51% de acierto); en recibe y tira el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.1 triples intentados esperados al 43%
- Minutos: 33 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.8).
- ✅ Forma: 2.6 en sus últimos 5, 2.3 esta temporada (18 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 5.1 triples intentados (su ritmo 6.1 por 36'; el rival concede -8% de triples en su reparto) × 43% esperado.
- ❌ Defensa: el rival concede -10% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 1, 1, 2 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **2.2** (por componentes 2.2 · por tasa por minuto y defensa rival 2.2): 5.1 triples intentados (su ritmo 6.1 por 36'; el rival concede -8% de triples en su reparto) × 43% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 31.1 | 30.4 | 29.7 | 29.8 |
| Triples anotados | 2.6 | 2.4 | 2.3 | 1.9 | 1.5 |
| Triples intentados | 5.8 | 5.1 | 5.6 | 4.1 | 4.2 |
| % triples | 44.8% | 47.1% | 42.0% | 46.6% | 35.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +1%, vs defensa débil +9%; rebotes: vs defensa fuerte -15%, vs defensa media +13%, vs defensa débil +6%; asistencias: vs defensa fuerte -20%, vs defensa media +16%, vs defensa débil +3%; triples: vs defensa fuerte -18%, vs defensa media +23%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 43% | 35% | 34% |
| media distancia | 21% | 45% | 41% | 39% |
| bajo el aro | 19% | 65% | 67% | 64% |
| triple de esquina | 16% | 44% | 38% | 38% |
| pintura | 15% | 47% | 45% | 42% |

#### Jaden McDaniels (aleros/ala-pívots) vs LA Clippers

- Minutos esperados: **33.3** (± 3.7); 107 partidos en la base.
- en el parte de lesiones: day-to-day
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -0%, asistencias +4%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -5%, asistencias -0%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jaden McDaniels: más de 1.5 robos+tapones** (62%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de LA Clippers contra aleros/ala-pívots en robos+tapones: -9% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 1.9 robos+tapones?** (línea 1.5; 33.3 minutos esperados)

En corto:

- La pasó en 18 de 23 esta temporada (falló con 1, 1, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 13 de 21, con 1.7 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.5 balones por partido con él en pista y robó el 17%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.3 esperados (titular, ±3.7).
- ✅ Forma: 2.6 en sus últimos 5, 2.2 esta temporada (23 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 2.3% de los tiros de 2 del rival en pista × 52.4 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -6% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -9%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 2, 0, 3, 1 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -0%, asistencias +4%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -5%, asistencias -0%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 12.0% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- Tapones **0.7** (por componentes 0.8 · por tasa por minuto y defensa rival 0.7): tapona el 2.3% de los tiros de 2 del rival en pista × 52.4 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.4 | 33.9 | 33.7 | 31.9 | 32.2 |
| Robos | 1.8 | 1.9 | 1.3 | 1.0 | 1.4 |
| % de las pérdidas del rival que roba | 19.6% | 16.5% | 11.6% | 11.3% | 14.3% |
| Tapones | 0.8 | 0.9 | 0.9 | 1.0 | 0.2 |
| % de los tiros de 2 del rival que tapona | 2.0% | 2.3% | 2.3% | 2.6% | 0.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +4%; rebotes: vs defensa fuerte -10%, vs defensa media +9%, vs defensa débil +7%; asistencias: vs defensa fuerte -10%, vs defensa media -6%, vs defensa débil +12%; triples: vs defensa fuerte -5%, vs defensa media -15%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 49% | 45% | 45% |
| bajo el aro | 27% | 69% | 67% | 70% |
| triple frontal | 18% | 36% | 35% | 36% |
| triple de esquina | 13% | 41% | 38% | 39% |
| media distancia | 11% | 49% | 41% | 41% |

## Los Angeles Lakers @ Oklahoma City Thunder

Diferencia esperada: Oklahoma City Thunder por 1.5.

Parte de lesiones: Jaylin Williams (Out); Chet Holmgren (Out); Jalen Williams (Out); Cason Wallace (Out); Thomas Sorber (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Luka Doncic | 32.3 | 33.3 | -3% | 6.6 | +3.0" |
| LAL | Austin Reaves | 21.9 | 23.8 | -4% | 4.2 | -0.0" |
| OKC | Shai Gilgeous-Alexander | 31.9 | 34.7 | +0% | 3.9 | +0.7" |
| LAL | Walker Kessler | 12.7 | 12.2 | -7% | 11.4 | +1.1" |
| OKC | Ajay Mitchell | 18.1 | 15.6 | +0% | 3.6 | -1.3" |
| LAL | Quentin Grimes | 11.8 | 15.9 | -3% | 3.1 | -1.0" |
| OKC | Jared McCain | 14.6 | 15.4 | +0% | 3.0 | -2.3" |
| OKC | Isaiah Hartenstein | 9.3 | 7.3 | +1% | 11.1 | -1.8" |
| LAL | Jake LaRavia | 6.7 | 6.3 | -4% | 4.8 | -0.2" |
| OKC | Aday Mara | 11.5 | 12.7 | +1% | 7.8 | +1.2" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Shai Gilgeous-Alexander | **más de 27.5 puntos** | **75%** | 1.33 | 31.9 | 10/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Isaiah Hartenstein: más de 0.5 robos** | **67%** | 70% | 63% | 1.3 ± 1.1 | 6/10 | 14/22 | 3, 1, 2, 1, 1 | 1.51 (66%) |
| **Bennett Stirtz: menos de 2.5 rebotes** | **67%** | 72% | 61% | 1.8 ± 2.0 | 8/10 | 19/22 | - | 1.54 (65%) |
| **Ajay Mitchell: menos de 1.5 robos** | **66%** | 69% | 62% | 1.3 ± 1.4 | 8/10 | 15/20 | 4, 3, 0, 0, 1 | 1.50 (67%) |
| **Sandro Mamukelashvili: menos de 1.5 triples** ⚠️ suplente | **65%** | 66% | 63% | 1.3 ± 1.5 | 8/10 | 16/22 | 1, 0 | 1.50 (67%) |
| **Aday Mara: más de 8.5 puntos** | **65%** | 73% | 53% | 11.5 ± 4.4 | 10/10 | 12/17 | - | 1.80 (56%) |
| **Shai Gilgeous-Alexander: más de 0.5 robos** | **64%** | 64% | 65% | 1.2 ± 1.1 | 5/10 | 11/21 | 1, 1, 1, 1, 2 | 1.45 (69%) |
| **Bennett Stirtz: más de 0.5 robos** | **64%** | 66% | 61% | 1.1 ± 1.1 | 7/10 | 12/22 | - | 1.56 (64%) |
| **Shai Gilgeous-Alexander: más de 1.5 triples** | **63%** | 66% | 60% | 2.3 ± 1.5 | 7/10 | 14/21 | 1, 3, 1, 0, 2 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Isaiah Hartenstein (pívots) vs Los Angeles Lakers

- Minutos esperados: **28.8** (± 3.8); 84 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaiah Hartenstein: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra pívots en robos: +17% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.3 robos?** (línea 0.5; 28.8 minutos esperados)

En corto:

- La pasó en 14 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 12 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +17% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.7 balones por partido con él en pista y robó el 12%
- El rival es #9 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 28.8 esperados (titular, ±3.8).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (22 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.2% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +17% de robos por minuto a pívots (defensa débil); ajuste aplicado +17%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 1, 2, 1, 1 (5 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 13.2% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.4 | 27.8 | 26.3 | 24.1 | 24.2 |
| Robos | 1.0 | 0.8 | 1.0 | 1.0 | 1.6 |
| % de las pérdidas del rival que roba | 13.5% | 11.9% | 14.4% | 11.7% | 17.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -17%, vs defensa media +4%, vs defensa débil +11%; rebotes: vs defensa fuerte -5%, vs defensa media -5%, vs defensa débil +9%; asistencias: vs defensa fuerte -19%, vs defensa media -0%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 51% | 72% | 67% | 71% |
| pintura | 40% | 46% | 45% | 44% |
| media distancia | 6% | 36% | 41% | 42% |
| triple frontal | 2% | 30% | 35% | 34% |
| triple de esquina | 1% | 35% | 38% | 37% |

#### Bennett Stirtz (bases/escoltas) vs Los Angeles Lakers

- Minutos esperados: **21.9** (± 4.8); 22 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Bennett Stirtz: menos de 2.5 rebotes** (67%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Los Angeles Lakers contra bases/escoltas en rebotes: -8% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.8 rebotes?** (línea 2.5; 21.9 minutos esperados)

En corto:

- La pasó en 19 de 22 esta temporada (falló con 9, 3, 5)
- Con 18+ minutos (hoy se esperan 22): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 5 de 5, con 1.2 de media (últimos 60 partidos)
- El rival es #28 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- El rival es #27 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #11 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 19.7 tiros fallados del rival y 21.4 de su equipo por partido; se queda el 11% y el 0%; el rival falla 45.1 tiros por partido (#29 de 30, #1 = el que más falla)
- Minutos: 22 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 21.9 esperados (titular, ±4.8).
- ❌ Forma: 3.0 en sus últimos 5, 1.6 esta temporada (22 partidos) (línea 2.5).
- ➖ Cómo produce rebotes: defensivos 1.7 = captura el 8.3% de los fallos del rival en pista × 44.5 fallos esperados del rival (liga 47.0) × 46% del partido; ofensivos 0.2 = 1.0% de los fallos de su equipo × 45.7.
- ✅ Defensa: el rival concede -8% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Rebotes **1.8** (por componentes 1.9 · por tasa por minuto y defensa rival 1.8): defensivos 1.7 = captura el 8.3% de los fallos del rival en pista × 44.5 fallos esperados del rival (liga 47.0) × 46% del partido; ofensivos 0.2 = 1.0% de los fallos de su equipo × 45.7.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.4 | 21.0 | 19.7 | - | - |
| Rebotes | 3.0 | 2.2 | 1.6 | - | - |
| % de los fallos del rival que captura | 13.3% | 10.7% | 7.3% | - | - |
| % de los fallos de su equipo que captura | 0.9% | 0.5% | 0.7% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -20%, vs defensa media +1%, vs defensa débil +8%; rebotes: vs defensa fuerte -29%, vs defensa media -25%, vs defensa débil +51%; asistencias: vs defensa fuerte -17%, vs defensa media -17%, vs defensa débil +21%; triples: vs defensa fuerte -17%, vs defensa media -31%, vs defensa débil +36%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 54% | 38% | 35% | 34% |
| bajo el aro | 15% | 66% | 67% | 71% |
| pintura | 14% | 42% | 45% | 44% |
| triple de esquina | 13% | 46% | 38% | 37% |
| media distancia | 5% | 40% | 41% | 42% |

#### Ajay Mitchell (bases/escoltas) vs Los Angeles Lakers

- Minutos esperados: **31.6** (± 3.4); 88 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ajay Mitchell: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra bases/escoltas en robos: +10% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 robos?** (línea 1.5; 31.6 minutos esperados)

En corto:

- La pasó en 15 de 20 esta temporada (falló con 2, 2, 2, 3)
- Con 28+ minutos (hoy se esperan 32): 11 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 5 de 10, con 1.7 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.8 balones por partido con él en pista y robó el 10%
- El rival es #9 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.6 esperados (titular, ±3.4).
- ✅ Forma: 0.6 en sus últimos 5, 1.1 esta temporada (20 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.5% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +10% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +10%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 3, 0, 0, 1 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 12.5% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 30.7 | 28.9 | 26.3 | 28.4 |
| Robos | 0.6 | 0.8 | 1.1 | 1.3 | 1.6 |
| % de las pérdidas del rival que roba | 7.3% | 10.3% | 13.1% | 13.6% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -16%, vs defensa media +9%, vs defensa débil +2%; rebotes: vs defensa fuerte +2%, vs defensa media +0%, vs defensa débil -2%; asistencias: vs defensa fuerte -3%, vs defensa media -3%, vs defensa débil +5%; triples: vs defensa fuerte -21%, vs defensa media +17%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 34% | 52% | 45% | 44% |
| bajo el aro | 29% | 62% | 67% | 71% |
| triple frontal | 20% | 33% | 35% | 34% |
| media distancia | 10% | 37% | 41% | 42% |
| triple de esquina | 7% | 37% | 38% | 37% |

#### Sandro Mamukelashvili (aleros/ala-pívots) vs Oklahoma City Thunder

- Minutos esperados: **19.2** (± 5.2); 109 partidos en la base.
- Su prop más probable hoy: **Sandro Mamukelashvili: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra aleros/ala-pívots en triples: +6% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 triples?** (línea 1.5; 19.2 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 5, 5, 5, 2)
- Con 15+ minutos (hoy se esperan 19): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 9 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 15+ minutos: 7 de 12, con 1.6 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +12% frente a la media)
- Su zona principal es triple frontal (37% de sus tiros, 37% de acierto); el rival es #12 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 55% (34% de acierto), penetración 29% (53% de acierto), creado 4% (50% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 37%
- Minutos: 19 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 19.2 esperados (suplente, ±5.2).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (22 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 6.2 por 36'; el rival concede +8% de triples en su reparto) × 37% esperado.
- ❌ Defensa: el rival concede +12% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +6%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Altura: mide 6'9", 1.8 pulgadas más que los aleros/ala-pívots del rival (+0.6% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: suplente.
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): 3.5 triples intentados (su ritmo 6.2 por 36'; el rival concede +8% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.4 | 19.8 | 21.8 | 21.3 | 23.5 |
| Triples anotados | 1.4 | 1.2 | 1.3 | 1.4 | 0.5 |
| Triples intentados | 3.4 | 3.9 | 3.7 | 3.6 | 3.0 |
| % triples | 41.2% | 30.8% | 34.1% | 38.4% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -5%, vs defensa débil +9%; rebotes: vs defensa fuerte +3%, vs defensa media -8%, vs defensa débil +4%; asistencias: vs defensa fuerte -13%, vs defensa media +19%, vs defensa débil -1%; triples: vs defensa fuerte -16%, vs defensa media +15%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 37% | 35% | 35% |
| bajo el aro | 32% | 68% | 67% | 61% |
| pintura | 18% | 48% | 45% | 42% |
| triple de esquina | 11% | 37% | 38% | 39% |
| media distancia | 2% | 39% | 41% | 40% |

#### Aday Mara (pívots) vs Los Angeles Lakers

- Minutos esperados: **25.3** (± 3.8); 17 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Aday Mara: más de 8.5 puntos** (65%). Con 80% de probabilidad: más de 7.5 / menos de 15.5.
- Defensa de Los Angeles Lakers contra pívots en puntos: +1% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 11.5 puntos?** (línea 8.5; 25.3 minutos esperados)

En corto:

- La pasó en 12 de 17 esta temporada; los fallos, en partidos raros (paliza de 21, paliza de 24, jugó 14 min, jugó 13 min, jugó 12 min)
- Con 21+ minutos (hoy se esperan 25): 7 de 8 en sus últimos 15
- El rival es #21 de 30 en puntos que concede a pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es bajo el aro (66% de sus tiros, 69% de acierto); el rival es #3 de 30 en acierto que deja ahí (71%, liga 67%)
- Su segunda zona es pintura (28% de sus tiros, 50% de acierto); el rival es #18 de 30 en acierto que deja ahí (44%, liga 45%)
- El rival es #26 de 30 en tiros libres que concede a pívots (#1 = el que más; -8% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): corte 26% (76% de acierto), palmeo 24% (67% de acierto), penetración 23% (56% de acierto); en corte el rival es #19 de 30 en lo que deja (#1 = el que más; 1.52 puntos por tiro frente a 1.53 de media)
- Oportunidades: 7.9 tiros de campo y 2.4 libres esperados (1.30 puntos por tiro)
- Transición: el rival concede 13.6 puntos por partido al contraataque (#16 de 30, #1 = el que más); él anota 1.0 así por partido (ajuste aplicado -0.2%)
- Minutos: 25 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 25.3 esperados (titular, ±3.8).
- ✅ Forma: 14.0 en sus últimos 5, 10.1 esta temporada (17 partidos) (línea 8.5).
- ➖ Cómo produce puntos: 7.9 tiros de campo (su ritmo 11.4 por 36'; el rival concede -1% de tiros) × 1.30 puntos por tiro [bajo el aro 66% de sus tiros al 69% (rival concede 71%, liga 67%); pintura 28% de sus tiros al 50% (rival concede 44%, liga 45%)] + 2.4 tiros libres × 63%.
- ➖ Defensa: el rival concede -1% de puntos por minuto a pívots (defensa fuerte); ajuste aplicado +1%; en su zona principal (aro) el rival concede 71% (liga 67%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Puntos **11.5** (por componentes 11.8 · por tasa por minuto y defensa rival 11.6): 7.9 tiros de campo (su ritmo 11.4 por 36'; el rival concede -1% de tiros) × 1.30 puntos por tiro [bajo el aro 66% de sus tiros al 69% (rival concede 71%, liga 67%); pintura 28% de sus tiros al 50% (rival concede 44%, liga 45%)] + 2.4 tiros libres × 63%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 25.2 | 22.4 | - | - |
| Puntos | 14.0 | 12.7 | 10.1 | - | - |
| Tiros de campo intentados | 9.0 | 8.4 | 6.9 | - | - |
| % tiros de campo | 71.1% | 67.9% | 64.4% | - | - |
| Triples intentados | 0.0 | 0.1 | 0.1 | - | - |
| % triples | - | 100.0% | 100.0% | - | - |
| Tiros libres intentados | 2.6 | 2.6 | 2.1 | - | - |
| % tiros libres | 46.2% | 46.2% | 54.3% | - | - |
| Jugadas que usa por 36 min | 17.3 | 15.5 | 15.3 | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa media -1%, vs defensa débil +10%; rebotes: vs defensa fuerte -2%, vs defensa media -31%, vs defensa débil +21%; asistencias: vs defensa fuerte -10%, vs defensa media -33%, vs defensa débil +19%; triples: vs defensa fuerte -100%, vs defensa media -100%, vs defensa débil +168%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 66% | 69% | 67% | 71% |
| pintura | 28% | 50% | 45% | 44% |
| media distancia | 4% | 39% | 41% | 42% |
| triple frontal | 2% | 37% | 35% | 34% |
| triple de esquina | 0% | 38% | 38% | 37% |

## Sacramento Kings @ Denver Nuggets

Diferencia esperada: Denver Nuggets por 14.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: Zach LaVine (Out); Ben Simmons (Out); Spencer Jones (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DEN | Nikola Jokic | 25.2 | 24.6 | +6% | 11.9 | +0.7" |
| SAC | Darius Acuff Jr. | 23.4 | 23.8 | -1% | 3.3 | -2.4" |
| DEN | Jamal Murray | 25.9 | 27.4 | +5% | 4.6 | +0.9" |
| SAC | De'Andre Hunter | 15.3 | 14.6 | +3% | 4.5 | -1.3" |
| DEN | Christian Braun | 14.4 | 14.7 | +5% | 4.6 | +2.9" |
| SAC | Keegan Murray | 12.6 | 11.6 | +4% | 4.7 | -0.3" |
| DEN | Cameron Johnson | 15.1 | 13.4 | +5% | 3.6 | +0.1" |
| SAC | Domantas Sabonis | 14.4 | 16.2 | +4% | 10.6 | +1.7" |
| DEN | Aaron Gordon | 12.2 | 10.5 | +5% | 4.5 | +0.1" |
| SAC | Emanuel Sharp | 7.2 | 6.6 | -1% | 1.6 | -1.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Aaron Gordon: menos de 1.5 triples** | **68%** | 70% | 65% | 1.1 ± 1.1 | 9/10 | 15/19 | 2, 3 | 1.43 (70%) |
| **Jamal Murray: más de 0.5 robos** | **68%** | 68% | 67% | 1.2 ± 1.2 | 6/10 | 13/19 | 2, 1, 0, 0 | 1.42 (71%) |
| **Cameron Johnson: menos de 2.5 triples** | **62%** | 62% | 62% | 2.2 ± 1.5 | 7/10 | 12/17 | 1, 4, 0, 0 | 1.53 (66%) |
| **Nikola Jokic: menos de 9.5 asistencias** | **61%** | 65% | 54% | 8.2 ± 3.1 | 5/10 | 10/20 | 8, 7, 7, 14 | 1.73 (58%) |
| **Christian Braun: menos de 1.5 robos** | **61%** | 58% | 65% | 1.4 ± 1.2 | 6/10 | 9/19 | 1, 0 | 1.46 (68%) |
| **Nikola Jokic: menos de 1.5 triples** | **61%** | 61% | 60% | 1.3 ± 1.1 | 5/10 | 13/20 | 2, 3, 1, 4 | 1.56 (64%) |
| **Aaron Gordon: menos de 2.5 asistencias** | **60%** | 61% | 60% | 2.3 ± 1.7 | 7/10 | 13/19 | 3, 1 | 1.55 (65%) |
| **Christian Braun: más de 18.5 pts+reb+ast** | **60%** | 65% | 52% | 21.8 ± 6.9 | 8/10 | 12/19 | 14, 28 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Aaron Gordon (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **27.3** (± 4.4); 58 partidos en la base.
- Su prop más probable hoy: **Aaron Gordon: menos de 1.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 triples?** (línea 1.5; 27.3 minutos esperados)

En corto:

- La pasó en 15 de 19 esta temporada (falló con 2, 2, 2, 3)
- Con 23+ minutos (hoy se esperan 27): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 14 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 23+ minutos: 10 de 18, con 2.1 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 31% de acierto); el rival es #2 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 32% (34% de acierto), penetración 16% (60% de acierto), creado 14% (17% de acierto); en recibe y tira el rival es #17 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 34%
- Minutos: 27 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 27.3 esperados (titular, ±4.4).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (19 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 4.7 por 36'; el rival concede -0% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +4%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 3 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Triples **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): 3.6 triples intentados (su ritmo 4.7 por 36'; el rival concede -0% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 28.3 | 28.7 | 28.0 | 30.0 |
| Triples anotados | 0.6 | 0.8 | 0.9 | 1.6 | 2.5 |
| Triples intentados | 3.0 | 3.2 | 3.6 | 4.4 | 5.0 |
| % triples | 20.0% | 25.0% | 26.5% | 37.4% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +7%, vs defensa débil +7%; rebotes: vs defensa fuerte -22%, vs defensa media -3%, vs defensa débil +23%; asistencias: vs defensa fuerte -17%, vs defensa media +12%, vs defensa débil +10%; triples: vs defensa fuerte -20%, vs defensa media +34%, vs defensa débil -22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 70% | 67% | 71% |
| triple frontal | 28% | 31% | 35% | 37% |
| pintura | 15% | 34% | 45% | 52% |
| triple de esquina | 12% | 39% | 38% | 38% |
| media distancia | 11% | 42% | 41% | 43% |

#### Jamal Murray (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **35.3** (± 3.0); 101 partidos en la base.
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Jamal Murray: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.2 robos?** (línea 0.5; 35.3 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 12 de 17, con 1.4 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.7 balones por partido con él en pista y robó el 14%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.3 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (19 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.9% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +5% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 1, 0, 0 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 11.9% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.2 | 36.5 | 36.6 | 35.0 | 33.0 |
| Robos | 1.8 | 1.5 | 1.3 | 0.9 | 0.8 |
| % de las pérdidas del rival que roba | 17.6% | 14.0% | 11.7% | 11.0% | 10.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +1%, vs defensa débil +3%; rebotes: vs defensa fuerte -15%, vs defensa media +9%, vs defensa débil +6%; asistencias: vs defensa fuerte -11%, vs defensa media +7%, vs defensa débil +11%; triples: vs defensa fuerte -0%, vs defensa media -7%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 42% | 35% | 37% |
| pintura | 22% | 45% | 45% | 52% |
| media distancia | 20% | 46% | 41% | 43% |
| bajo el aro | 17% | 66% | 67% | 71% |
| triple de esquina | 5% | 46% | 38% | 38% |

#### Cameron Johnson (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **30.2** (± 3.5); 76 partidos en la base.
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Cameron Johnson: menos de 2.5 triples** (62%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 2.2 triples?** (línea 2.5; 30.2 minutos esperados)

En corto:

- La pasó en 12 de 17 esta temporada (falló con 3, 4, 4, 4)
- Con 26+ minutos (hoy se esperan 30): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 18 de 24 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 8 de 13, con 2.3 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 37% de acierto); el rival es #2 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 52% (34% de acierto), penetración 26% (62% de acierto), creado 16% (35% de acierto); en recibe y tira el rival es #17 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.7 triples intentados esperados al 39%
- Minutos: 30 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 30.2 esperados (titular, ±3.5).
- ➖ Forma: 2.4 en sus últimos 5, 2.1 esta temporada (17 partidos), 2.0 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.7 triples intentados (su ritmo 6.8 por 36'; el rival concede -0% de triples en su reparto) × 39% esperado.
- ❌ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +3%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 4, 0, 0 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- Triples **2.2** (por componentes 2.2 · por tasa por minuto y defensa rival 2.2): 5.7 triples intentados (su ritmo 6.8 por 36'; el rival concede -0% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 30.5 | 29.6 | 30.4 | 30.5 |
| Triples anotados | 2.4 | 1.9 | 2.1 | 2.0 | 1.2 |
| Triples intentados | 7.6 | 6.5 | 6.0 | 4.8 | 5.0 |
| % triples | 31.6% | 29.2% | 34.3% | 41.3% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -2%, vs defensa débil +11%; rebotes: vs defensa fuerte +6%, vs defensa media -8%, vs defensa débil +2%; asistencias: vs defensa fuerte +11%, vs defensa media -29%, vs defensa débil +12%; triples: vs defensa fuerte -3%, vs defensa media -0%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 37% | 35% | 37% |
| bajo el aro | 23% | 71% | 67% | 71% |
| triple de esquina | 20% | 39% | 38% | 38% |
| pintura | 14% | 41% | 45% | 52% |
| media distancia | 8% | 40% | 41% | 43% |

#### Nikola Jokic (pívots) vs Sacramento Kings

- Minutos esperados: **36.5** (± 3.0); 91 partidos en la base.
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Nikola Jokic: menos de 9.5 asistencias** (61%). Con 80% de probabilidad: más de 4.5 / menos de 11.5.
- Defensa de Sacramento Kings contra pívots en asistencias: -6% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 8.2 asistencias?** (línea 9.5; 36.5 minutos esperados)

En corto:

- La pasó en 10 de 20 esta temporada (falló con 11, 15, 11, 11)
- Con 33+ minutos (hoy se esperan 37): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 5 de 7 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 33+ minutos: 7 de 13, con 9.0 de media (últimos 60 partidos)
- El rival es #25 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -6% frente a la media)
- Asistencias esperadas: 9.1 por partido si sus compañeros metieran lo normal (tiene 8.8; con él en pista metieron el 96% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +2.3%
- Oportunidades: asiste el 34% de las canastas de sus compañeros con él en pista
- Minutos: 37 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.0).
- ✅ Forma: 8.0 en sus últimos 5, 8.9 esta temporada (20 partidos), 10.4 la temporada pasada (línea 9.5).
- ➖ Cómo produce asistencias: asiste el 34.1% de las canastas de sus compañeros en pista × 23.9 canastas de compañeros esperadas (su equipo 44.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -6% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8, 7, 7, 14 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: falla en partidos normales (7 de 20 esta temporada).
- Asistencias **8.2** (por componentes 8.2 · por tasa por minuto y defensa rival 7.9): asiste el 34.1% de las canastas de sus compañeros en pista × 23.9 canastas de compañeros esperadas (su equipo 44.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.6 | 37.7 | 37.0 | 34.7 | 33.8 |
| Asistencias | 8.0 | 8.8 | 8.9 | 10.5 | 9.0 |
| % de las canastas de compañeros que asiste | 34.7% | 35.7% | 36.6% | 43.0% | 39.3% |
| Pérdidas por jugada | 19.6% | 18.0% | 15.4% | 15.2% | 6.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -8%, vs defensa débil +10%; rebotes: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +3%; asistencias: vs defensa fuerte -9%, vs defensa media -5%, vs defensa débil +8%; triples: vs defensa fuerte +11%, vs defensa media -13%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 39% | 57% | 45% | 52% |
| bajo el aro | 24% | 73% | 67% | 71% |
| triple frontal | 23% | 34% | 35% | 37% |
| media distancia | 12% | 47% | 41% | 43% |
| triple de esquina | 2% | 42% | 38% | 38% |

#### Christian Braun (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **31.6** (± 3.0); 68 partidos en la base.
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Christian Braun: menos de 1.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.4 robos?** (línea 1.5; 31.6 minutos esperados)

En corto:

- La pasó en 9 de 19 esta temporada (falló con 4, 2, 2, 4)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 11 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 16%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 31.6 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.8 esta temporada (19 partidos), 0.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 15.5% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +5% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: falla en partidos normales (9 de 19 esta temporada).
- Robos **1.4** (por componentes 1.3 · por tasa por minuto y defensa rival 1.5): roba el 15.5% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 32.8 | 33.4 | 31.8 | 30.5 |
| Robos | 0.6 | 1.6 | 1.8 | 0.7 | 0.5 |
| % de las pérdidas del rival que roba | 6.8% | 16.0% | 17.4% | 9.7% | 6.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -16%, vs defensa media +5%, vs defensa débil +12%; rebotes: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +8%; asistencias: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +14%; triples: vs defensa fuerte -25%, vs defensa media +29%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 72% | 67% | 71% |
| triple frontal | 23% | 34% | 35% | 37% |
| triple de esquina | 18% | 36% | 38% | 38% |
| pintura | 13% | 41% | 45% | 52% |
| media distancia | 5% | 39% | 41% | 43% |
