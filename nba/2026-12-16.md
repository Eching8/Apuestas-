# Props NBA 2026-12-16

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 44 de 21
- ✅ Props de línea principal: muestra: 900 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 65.0% vs prometido 68.5%
- ✅ Picks seguros: muestra: 869 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.7% vs prometido 86.5%
- ⬜ Props con cuota: beneficio positivo: -20.12 u en 900
- ✅ Combinadas: muestra: 338 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.7% vs prometido 34.5%

## Seguimiento: combinadas de prueba del 2026-12-15

Ganadas 2 de 3 liquidadas.

**Combinada segura B (principales)** — ✅ GANADA (prob. 44%, cuota 2.44)
  - ✅ Cameron Johnson: más de 0.5 robos → 2
  - ✅ Jarrett Allen: más de 0.5 tapones → 1

**Segura cuota 2+** — ✅ GANADA (prob. 44%, cuota 2.44)
  - ✅ Cameron Johnson: más de 0.5 robos → 2
  - ✅ Jarrett Allen: más de 0.5 tapones → 1

**Bet builder (San Antonio Spurs @ Cleveland Cavaliers)** — ❌ perdida (prob. 36%)
  - ✅ Victor Wembanyama: más de 28.5 puntos → 39
  - ❌ Peyton Watson: más de 0.5 triples → 0
  - ✅ James Harden: más de 1.5 triples → 3
  - ✅ Stephon Castle: más de 0.5 triples → 3

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 20 | 12 | 60% | 63% | - |
| Bet builder | 136 | 57 | 42% | 39% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 34 | 20 | 59% | 47% | +7.92 u en 34 |
| Segura cuota 3+ | 27 | 12 | 44% | 34% | +9.61 u en 27 |
| Segura cuota 5+ | 22 | 3 | 14% | 22% | -7.36 u en 22 |
| Doble de bet builders | 31 | 6 | 19% | 20% | - |
| Combinada segura B (principales) | 34 | 13 | 38% | 28% | +6.48 u en 34 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: LA Clippers @ Charlotte Hornets + Dallas Mavericks @ Brooklyn Nets

Probabilidad de acertar los dos bet builders: **27%** (1 de cada 4); cuota justa **3.68**.

**LA Clippers @ Charlotte Hornets** — acertar las 4: **53%**, cuota justa 1.87

- Grayson Allen 2+ asistencias (84%; esperado 3.7; últ. 10: 9/10)
- Brandon Miller 2+ triples (73%; esperado 2.8; últ. 10: 9/10)
- Rui Hachimura 1+ triples (86%; esperado 2.3; últ. 10: 10/10)

**Dallas Mavericks @ Brooklyn Nets** — acertar las 4: **51%**, cuota justa 1.97

- Mikel Brown Jr. 3+ asistencias (77%; esperado 4.5; últ. 10: 8/10)
- Julius Randle 3+ asistencias (78%; esperado 4.4; últ. 10: 9/10)
- Cooper Flagg 1+ triples (83%; esperado 2.0; últ. 10: 9/10)

**Los Angeles Lakers @ Minnesota Timberwolves** — acertar las 4: **51%**, cuota justa 1.97

- Jaden McDaniels 1+ triples (76%; esperado 1.6; últ. 10: 8/10)
- Ayo Dosunmu 1+ triples (80%; esperado 2.0; últ. 10: 8/10)
- Jonathan Kuminga 1+ triples (83%; esperado 2.0; últ. 10: 9/10)

**San Antonio Spurs @ Toronto Raptors** — acertar las 4: **41%**, cuota justa 2.45

- Scottie Barnes 5+ asistencias (73%; esperado 6.3; últ. 10: 8/10)
- RJ Barrett 3+ asistencias (74%; esperado 4.0; últ. 10: 9/10)
- Stephon Castle 1+ triples (86%; esperado 2.3; últ. 10: 10/10)
- Devin Vassell 1+ triples (87%; esperado 2.5; últ. 10: 10/10)

**Phoenix Suns @ Detroit Pistons** — acertar las 4: **41%**, cuota justa 2.47

- Duncan Robinson 2+ triples (77%; esperado 3.0; últ. 10: 7/10)
- Miles Bridges 1+ triples (77%; esperado 1.6; últ. 10: 9/10)
- Dillon Brooks 1+ triples (81%; esperado 2.0; últ. 10: 8/10)
- Devin Booker 1+ triples (84%; esperado 2.0; últ. 10: 10/10)

**Golden State Warriors @ Indiana Pacers** — acertar las 4: **38%**, cuota justa 2.63

- Brandin Podziemski 3+ asistencias (74%; esperado 4.4; últ. 10: 6/10)
- Yaxel Lendeborg 1+ triples (79%; esperado 2.3; últ. 10: 7/10)
- Pascal Siakam 1+ triples (80%; esperado 1.8; últ. 10: 9/10)
- Andrew Nembhard 1+ triples (82%; esperado 1.9; últ. 10: 8/10)

**New York Knicks @ New Orleans Pelicans** — acertar las 4: **34%**, cuota justa 2.95

- Karl-Anthony Towns 3+ asistencias (72%; esperado 4.0; últ. 10: 7/10)
- Zion Williamson 19+ puntos (75%; esperado 22.3; últ. 10: 9/10)
- Mikal Bridges 2+ asistencias (83%; esperado 3.8; últ. 10: 9/10)
- Yves Missi 5+ rebotes (72%; esperado 6.4; últ. 10: 10/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| New York Knicks @ New Orleans Pelicans | **Zion Williamson: más de 18.5 puntos** | **75%** | 1.33 | 22.3 | 9/10 |
| San Antonio Spurs @ Toronto Raptors | **RJ Barrett: más de 22.5 pts+reb+ast** | **75%** | 1.33 | 28.4 | 10/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **57%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Milwaukee Bucks @ Houston Rockets | **Jabari Smith Jr.: menos de 3.5 asistencias**<br>el rival concede +8% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8% | **73%** | 1.35 | 9/10 | 22/26 |
| Phoenix Suns @ Detroit Pistons | **Khaman Maluach: menos de 1.5 asistencias**<br>el rival concede -13% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -13% | **72%** | 1.43 | 8/10 | 18/25 |
| Golden State Warriors @ Indiana Pacers | **Charles Bassey: menos de 1.5 tapones**<br>el rival concede -9% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -9% | **72%** | 1.38 | 8/10 | 19/23 |
| Cleveland Cavaliers @ Orlando Magic | **Jarrett Allen: más de 0.5 tapones**<br>el rival concede +9% de tapones por minuto a pívots (defensa débil); ajuste aplicado +9% | **69%** | 1.49 | 8/10 | 18/23 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **53%** | 1.93 |
| 3 | **38%** | 2.67 |
| 4 | **26%** | 3.97 |

**Jabari Smith Jr.: menos de 3.5 asistencias** (73%):

- La pasó en 22 de 26 esta temporada (falló con 4, 5, 5, 5)
- Con 28+ minutos (hoy se esperan 32): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 13 de 15, con 2.1 de media (últimos 60 partidos)
- El rival es #3 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Asistencias esperadas: 1.6 por partido si sus compañeros metieran lo normal (tiene 1.7; con él en pista metieron el 105% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.3%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- El rival no tiene a Jaime Jaquez Jr. (3.1 asistencias por partido)
- Minutos: 32 esperados (titular, ±4)

**Khaman Maluach: menos de 1.5 asistencias** (72%):

- La pasó en 18 de 25 esta temporada (falló con 3, 3, 3, 2)
- Con 18+ minutos (hoy se esperan 22): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 15 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 6 de 7, con 0.6 de media (últimos 60 partidos)
- El rival es #28 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
- Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Minutos: 22 esperados (titular, ±4)

**Charles Bassey: menos de 1.5 tapones** (72%):

- La pasó en 19 de 23 esta temporada (falló con 2, 2, 3, 2)
- Con 21+ minutos (hoy se esperan 25): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 8 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 3 de 4, con 0.8 de media (últimos 60 partidos)
- El rival es #23 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de tapón (últimos 10): 20.8 tiros de 2 del rival por partido con él en pista; taponó el 3.4%
- El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.9)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
- Minutos: 25 esperados (titular, ±4)

**Jarrett Allen: más de 0.5 tapones** (69%):

- La pasó en 18 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 16 de 20, con 1.5 de media (últimos 60 partidos)
- El rival es #7 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de tapón (últimos 10): 30.4 tiros de 2 del rival por partido con él en pista; taponó el 3.9%
- El rival es #17 de 30 en tiros de 2 por partido (#1 = el que más; 50.8)
- El 50% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #5 de 30
- El rival no tiene a Franz Wagner (0.7 tapones por partido)
- Minutos: 28 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Milwaukee Bucks @ Houston Rockets | **Jabari Smith Jr.: menos de 3.5 asistencias** | **73%** | 82% | 59% | 2.0 ± 1.4 | 9/10 | 22/26 | 2, 4, 1 | 1.35 (74%) |
| Phoenix Suns @ Detroit Pistons | **Khaman Maluach: menos de 1.5 asistencias** | **72%** | 78% | 64% | 0.8 ± 1.0 | 8/10 | 18/25 | 0 | 1.43 (70%) |
| Golden State Warriors @ Indiana Pacers | **Charles Bassey: menos de 1.5 tapones** | **72%** | 77% | 64% | 0.9 ± 1.0 | 8/10 | 19/23 | - | 1.38 (73%) |
| Milwaukee Bucks @ Houston Rockets | **Kel'el Ware: más de 1.5 robos+tapones** | **69%** | 76% | 60% | 2.6 ± 1.6 | 9/10 | 18/27 | 0, 0, 1 | 1.60 (63%) |
| Cleveland Cavaliers @ Orlando Magic | **Jarrett Allen: más de 0.5 tapones** | **69%** | 73% | 62% | 1.3 ± 1.2 | 8/10 | 18/23 | 3, 0, 2 | 1.49 (67%) |
| LA Clippers @ Charlotte Hornets | **Moussa Diabate: más de 1.5 asistencias** | **68%** | 74% | 59% | 2.6 ± 1.6 | 9/10 | 18/21 | 2, 4, 1 | 1.59 (63%) |
| San Antonio Spurs @ Toronto Raptors | **Ja'Kobe Walter: menos de 1.5 robos** | **68%** | 72% | 62% | 1.0 ± 1.0 | 8/10 | 17/25 | 1, 1, 0 | 1.50 (67%) |
| Phoenix Suns @ Detroit Pistons | **Daniss Jenkins: menos de 1.5 robos** | **68%** | 70% | 64% | 1.0 ± 1.0 | 7/10 | 17/25 | 0, 1 | 1.44 (69%) |
| Los Angeles Lakers @ Minnesota Timberwolves | **Walker Kessler: más de 0.5 robos** | **68%** | 71% | 63% | 1.2 ± 1.1 | 7/10 | 18/24 | - | 1.51 (66%) |
| Milwaukee Bucks @ Houston Rockets | **Fred VanVleet: menos de 1.5 robos** | **67%** | 68% | 67% | 1.3 ± 1.3 | 8/10 | 15/21 | 2 | 1.41 (71%) |
| Phoenix Suns @ Detroit Pistons | **Ausar Thompson: más de 0.5 tapones** | **67%** | 69% | 63% | 1.3 ± 1.3 | 10/10 | 17/24 | 0, 0 | 1.48 (68%) |
| San Antonio Spurs @ Toronto Raptors | **Devin Vassell: menos de 3.5 asistencias** | **67%** | 73% | 58% | 2.4 ± 1.9 | 8/10 | 19/26 | 3, 2, 5 | 1.62 (62%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.29, probabilidad de acertar todas **50%** (1 de cada 2)

- Khaman Maluach: menos de 1.5 asistencias (72%, cuota 1.43) — Phoenix Suns @ Detroit Pistons — 6 factores a favor, 0 en contra
  - La pasó en 18 de 25 esta temporada (falló con 3, 3, 3, 2)
  - Con 18+ minutos (hoy se esperan 22): 6 de 8 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a pívots: 15 de 16 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 18+ minutos: 6 de 7, con 0.6 de media (últimos 60 partidos)
  - El rival es #28 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
  - Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
  - Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
  - Minutos: 22 esperados (titular, ±4)
- Kel'el Ware: más de 1.5 robos+tapones (69%, cuota 1.60) — Milwaukee Bucks @ Houston Rockets — 3 factores a favor, 2 en contra
  - La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
  - Con 28+ minutos (hoy se esperan 32): 5 de 6 en sus últimos 15
  - Hoy juega más que de costumbre (32 min frente a 27): con 28+ minutos, esta temporada y la pasada, la pasó 16 de 26 (62%)
  - Contra las ~10 mejores defensas en robos a pívots: 10 de 19 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 28+ minutos: 6 de 7, con 2.9 de media (últimos 60 partidos)
  - El rival es #21 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 15%
  - El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
  - Minutos: 32 esperados (titular, ±3)

**Segura, cuota 3+ (3 patas):** cuota 3.16, probabilidad de acertar todas **36%** (1 de cada 3)

- Khaman Maluach: menos de 1.5 asistencias (72%, cuota 1.43) — Phoenix Suns @ Detroit Pistons — 6 factores a favor, 0 en contra
  - La pasó en 18 de 25 esta temporada (falló con 3, 3, 3, 2)
  - Con 18+ minutos (hoy se esperan 22): 6 de 8 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a pívots: 15 de 16 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 18+ minutos: 6 de 7, con 0.6 de media (últimos 60 partidos)
  - El rival es #28 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
  - Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
  - Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
  - Minutos: 22 esperados (titular, ±4)
- Charles Bassey: menos de 1.5 tapones (72%, cuota 1.38) — Golden State Warriors @ Indiana Pacers — 5 factores a favor, 0 en contra
  - La pasó en 19 de 23 esta temporada (falló con 2, 2, 3, 2)
  - Con 21+ minutos (hoy se esperan 25): 7 de 9 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 8 de 11 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 21+ minutos: 3 de 4, con 0.8 de media (últimos 60 partidos)
  - El rival es #23 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
  - Oportunidades de tapón (últimos 10): 20.8 tiros de 2 del rival por partido con él en pista; taponó el 3.4%
  - El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.9)
  - El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
  - Minutos: 25 esperados (titular, ±4)
- Kel'el Ware: más de 1.5 robos+tapones (69%, cuota 1.60) — Milwaukee Bucks @ Houston Rockets — 3 factores a favor, 2 en contra
  - La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
  - Con 28+ minutos (hoy se esperan 32): 5 de 6 en sus últimos 15
  - Hoy juega más que de costumbre (32 min frente a 27): con 28+ minutos, esta temporada y la pasada, la pasó 16 de 26 (62%)
  - Contra las ~10 mejores defensas en robos a pívots: 10 de 19 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 28+ minutos: 6 de 7, con 2.9 de media (últimos 60 partidos)
  - El rival es #21 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 15%
  - El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
  - Minutos: 32 esperados (titular, ±3)

**Segura, cuota 5+ (4 patas):** cuota 5.03, probabilidad de acertar todas **24%** (1 de cada 4)

- Khaman Maluach: menos de 1.5 asistencias (72%, cuota 1.43) — Phoenix Suns @ Detroit Pistons — 6 factores a favor, 0 en contra
  - La pasó en 18 de 25 esta temporada (falló con 3, 3, 3, 2)
  - Con 18+ minutos (hoy se esperan 22): 6 de 8 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a pívots: 15 de 16 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 18+ minutos: 6 de 7, con 0.6 de media (últimos 60 partidos)
  - El rival es #28 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
  - Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
  - Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
  - Minutos: 22 esperados (titular, ±4)
- Charles Bassey: menos de 1.5 tapones (72%, cuota 1.38) — Golden State Warriors @ Indiana Pacers — 5 factores a favor, 0 en contra
  - La pasó en 19 de 23 esta temporada (falló con 2, 2, 3, 2)
  - Con 21+ minutos (hoy se esperan 25): 7 de 9 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 8 de 11 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 21+ minutos: 3 de 4, con 0.8 de media (últimos 60 partidos)
  - El rival es #23 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
  - Oportunidades de tapón (últimos 10): 20.8 tiros de 2 del rival por partido con él en pista; taponó el 3.4%
  - El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.9)
  - El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
  - Minutos: 25 esperados (titular, ±4)
- Kel'el Ware: más de 1.5 robos+tapones (69%, cuota 1.60) — Milwaukee Bucks @ Houston Rockets — 3 factores a favor, 2 en contra
  - La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
  - Con 28+ minutos (hoy se esperan 32): 5 de 6 en sus últimos 15
  - Hoy juega más que de costumbre (32 min frente a 27): con 28+ minutos, esta temporada y la pasada, la pasó 16 de 26 (62%)
  - Contra las ~10 mejores defensas en robos a pívots: 10 de 19 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 28+ minutos: 6 de 7, con 2.9 de media (últimos 60 partidos)
  - El rival es #21 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 15%
  - El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
  - Minutos: 32 esperados (titular, ±3)
- Moussa Diabate: más de 1.5 asistencias (68%, cuota 1.59) — LA Clippers @ Charlotte Hornets — 4 factores a favor, 1 en contra
  - La pasó en 18 de 21 esta temporada (falló con 1, 1, 1)
  - Con 27+ minutos (hoy se esperan 31): 11 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 14 de 16 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 27+ minutos: 11 de 11, con 3.1 de media (últimos 60 partidos)
  - El rival es #14 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -0% frente a la media)
  - Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 2.6; con él en pista metieron el 90% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +6.1%
  - Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
  - Minutos: 31 esperados (titular, ±4)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| New York Knicks @ New Orleans Pelicans | Zion Williamson | **más de 18.5 puntos** | **75%** | 1.33 | 22.3 | 9/10 |
| San Antonio Spurs @ Toronto Raptors | RJ Barrett | **más de 22.5 pts+reb+ast** | **75%** | 1.33 | 28.4 | 10/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Miami Heat @ Memphis Grizzlies | **Bobby Portis: menos de 2.5 asistencias** ⚠️ suplente | **80%** | 87% | 69% | 1.0 ± 1.2 | 10/10 | 23/25 | 3 | 1.59 (63%) |
| Miami Heat @ Memphis Grizzlies | **Kris Murray: menos de 3.5 asistencias** | **80%** | 79% | 81% | 2.2 ± 1.5 | 8/10 | 21/23 | 1 | 1.15 (87%) |
| Miami Heat @ Memphis Grizzlies | **Zach Edey: menos de 2.5 asistencias** | **77%** | 90% | 58% | 0.9 ± 1.0 | 10/10 | 20/21 | - | 1.71 (58%) |
| Miami Heat @ Memphis Grizzlies | **Isaiah Stewart: menos de 1.5 triples** ⚠️ suplente | **76%** | 77% | 75% | 0.8 ± 0.9 | 7/10 | 14/21 | 1, 1, 0 | 1.03 (97%) |
| Miami Heat @ Memphis Grizzlies | **Jaylen Wells: menos de 2.5 asistencias** | **73%** | 79% | 64% | 1.5 ± 1.2 | 9/10 | 21/27 | 2, 1 | 1.27 (78%) |
| Milwaukee Bucks @ Houston Rockets | **Jabari Smith Jr.: menos de 3.5 asistencias** | **73%** | 82% | 59% | 2.0 ± 1.4 | 9/10 | 22/26 | 2, 4, 1 | 1.35 (74%) |
| Phoenix Suns @ Detroit Pistons | **Khaman Maluach: menos de 1.5 asistencias** | **72%** | 78% | 64% | 0.8 ± 1.0 | 8/10 | 18/25 | 0 | 1.43 (70%) |
| Golden State Warriors @ Indiana Pacers | **Charles Bassey: menos de 1.5 tapones** | **72%** | 77% | 64% | 0.9 ± 1.0 | 8/10 | 19/23 | - | 1.38 (73%) |
| LA Clippers @ Charlotte Hornets | **Coby White: más de 0.5 robos+tapones** | **70%** | 71% | 68% | 1.4 ± 1.3 | 8/10 | 10/17 | 0, 2 | 1.40 (71%) |
| Milwaukee Bucks @ Houston Rockets | **Kel'el Ware: más de 1.5 robos+tapones** | **69%** | 76% | 60% | 2.6 ± 1.6 | 9/10 | 18/27 | 0, 0, 1 | 1.60 (63%) |
| Dallas Mavericks @ Brooklyn Nets | **Day'Ron Sharpe: más de 0.5 tapones** | **69%** | 72% | 64% | 1.3 ± 1.2 | 8/10 | 18/25 | 2, 0, 1, 1 | 1.48 (68%) |
| Washington Wizards @ Boston Celtics | **Alex Sarr: más de 0.5 triples** | **69%** | 71% | 65% | 1.2 ± 1.1 | 8/10 | 18/25 | 3, 1, 1, 4 | 1.43 (70%) |
| San Antonio Spurs @ Toronto Raptors | **Scottie Barnes: menos de 1.5 tapones** | **69%** | 72% | 65% | 1.0 ± 1.1 | 6/10 | 12/19 | 1, 1 | 1.44 (70%) |
| Cleveland Cavaliers @ Orlando Magic | **Jarrett Allen: más de 0.5 tapones** | **69%** | 73% | 62% | 1.3 ± 1.2 | 8/10 | 18/23 | 3, 0, 2 | 1.49 (67%) |
| Cleveland Cavaliers @ Orlando Magic | **Meleek Thomas: más de 6.5 puntos** ⚠️ suplente | **69%** | 79% | 53% | 10.3 ± 4.0 | 7/10 | 18/21 | - | 1.79 (56%) |
| Utah Jazz @ Chicago Bulls | **Ace Bailey: más de 0.5 robos** | **68%** | 71% | 65% | 1.3 ± 1.3 | 9/10 | 15/27 | 0, 0 | 1.47 (68%) |
| San Antonio Spurs @ Toronto Raptors | **Stephon Castle: más de 0.5 robos** | **68%** | 70% | 65% | 1.5 ± 1.3 | 6/10 | 15/27 | 1, 2 | 1.44 (70%) |
| LA Clippers @ Charlotte Hornets | **Moussa Diabate: más de 1.5 asistencias** | **68%** | 74% | 59% | 2.6 ± 1.6 | 9/10 | 18/21 | 2, 4, 1 | 1.59 (63%) |
| San Antonio Spurs @ Toronto Raptors | **Ja'Kobe Walter: menos de 1.5 robos** | **68%** | 72% | 62% | 1.0 ± 1.0 | 8/10 | 17/25 | 1, 1, 0 | 1.50 (67%) |
| Phoenix Suns @ Detroit Pistons | **Daniss Jenkins: menos de 1.5 robos** | **68%** | 70% | 64% | 1.0 ± 1.0 | 7/10 | 17/25 | 0, 1 | 1.44 (69%) |
| Los Angeles Lakers @ Minnesota Timberwolves | **Walker Kessler: más de 0.5 robos** | **68%** | 71% | 63% | 1.2 ± 1.1 | 7/10 | 18/24 | - | 1.51 (66%) |
| Washington Wizards @ Boston Celtics | **Baylor Scheierman: más de 1.5 asistencias** ⚠️ suplente | **67%** | 74% | 58% | 3.4 ± 2.0 | 6/10 | 13/27 | 5, 1, 2, 3, 0 | 1.62 (62%) |
| Phoenix Suns @ Detroit Pistons | **John Collins: menos de 1.5 asistencias** | **67%** | 71% | 61% | 1.0 ± 1.0 | 8/10 | 21/25 | 2, 2, 1, 2 | 1.53 (66%) |
| Milwaukee Bucks @ Houston Rockets | **Fred VanVleet: menos de 1.5 robos** | **67%** | 68% | 67% | 1.3 ± 1.3 | 8/10 | 15/21 | 2 | 1.41 (71%) |
| Dallas Mavericks @ Brooklyn Nets | **Zaccharie Risacher: menos de 1.5 triples** | **67%** | 71% | 61% | 1.1 ± 1.1 | 9/10 | 20/24 | 1, 0, 3, 1, 1 | 1.54 (65%) |
| LA Clippers @ Charlotte Hornets | **Derrick Jones Jr.: más de 0.5 triples** | **67%** | 69% | 64% | 1.5 ± 1.4 | 6/10 | 16/23 | 3 | 1.44 (69%) |
| New York Knicks @ New Orleans Pelicans | **Zion Williamson: menos de 1.5 robos** | **67%** | 67% | 67% | 1.2 ± 1.3 | 8/10 | 12/24 | 1, 2 | 1.39 (72%) |
| Phoenix Suns @ Detroit Pistons | **Ausar Thompson: más de 0.5 tapones** | **67%** | 69% | 63% | 1.3 ± 1.3 | 10/10 | 17/24 | 0, 0 | 1.48 (68%) |
| San Antonio Spurs @ Toronto Raptors | **Devin Vassell: menos de 3.5 asistencias** | **67%** | 73% | 58% | 2.4 ± 1.9 | 8/10 | 19/26 | 3, 2, 5 | 1.62 (62%) |
| Miami Heat @ Memphis Grizzlies | **Bam Adebayo: menos de 1.5 triples** | **67%** | 67% | 65% | 1.1 ± 1.1 | 6/10 | 18/25 | 1, 4 | 1.44 (69%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **58%**
- 3 selecciones: **42%**
- 4 selecciones: **30%**
- 5 selecciones: **21%**
- 6 selecciones: **15%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Bobby Portis: menos de 2.5 asistencias (80%) — Miami Heat @ Memphis Grizzlies

**¿Por qué 1.0 asistencias?** (línea 2.5; 16.5 minutos esperados)

En corto:

- La pasó en 23 de 25 esta temporada (falló con 5, 4)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 13+ minutos: 9 de 15, con 2.3 de media (últimos 60 partidos)
- El rival es #16 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 0.4 por partido si sus compañeros metieran lo normal (tiene 0.4; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.5%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- Minutos: 17 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 16.5 esperados (suplente, ±3.0).
- ✅ Forma: 0.2 en sus últimos 5, 1.1 esta temporada (25 partidos), 1.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 7.6% de las canastas de sus compañeros en pista × 11.9 canastas de compañeros esperadas (su equipo 43.8 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.

- ⚠️ Alertas: suplente.
- Asistencias **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): asiste el 7.6% de las canastas de sus compañeros en pista × 11.9 canastas de compañeros esperadas (su equipo 43.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 16.4 | 16.8 | 18.6 | 24.1 | 35.0 |
| Asistencias | 0.2 | 0.4 | 1.1 | 1.6 | 3.0 |
| % de las canastas de compañeros que asiste | 1.5% | 3.0% | 7.2% | 9.0% | 14.1% |
| Pérdidas por jugada | 11.1% | 9.8% | 9.9% | 7.8% | 17.6% |

#### Kris Murray: menos de 3.5 asistencias (80%) — Miami Heat @ Memphis Grizzlies

**¿Por qué 2.2 asistencias?** (línea 3.5; 27.7 minutos esperados)

En corto:

- La pasó en 21 de 23 esta temporada (falló con 4, 4)
- Con 24+ minutos (hoy se esperan 28): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 9 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 9, con 2.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 2.3 por partido si sus compañeros metieran lo normal (tiene 2.4; con él en pista metieron el 104% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.0%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 27.7 esperados (titular, ±3.0).
- ✅ Forma: 2.4 en sus últimos 5, 1.4 esta temporada (23 partidos), 1.4 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 10.0% de las canastas de sus compañeros en pista × 21.6 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +5% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +3%, asistencias -0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cameron Boozer: más tiros para él.
- Asistencias **2.2** (por componentes 2.2 · por tasa por minuto y defensa rival 2.3): asiste el 10.0% de las canastas de sus compañeros en pista × 21.6 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 29.0 | 18.4 | 21.8 | 22.0 |
| Asistencias | 2.4 | 2.4 | 1.4 | 1.3 | 1.0 |
| % de las canastas de compañeros que asiste | 11.4% | 10.9% | 9.5% | 7.7% | 4.7% |
| Pérdidas por jugada | 22.4% | 14.7% | 11.2% | 14.0% | 0.0% |

#### Zach Edey: menos de 2.5 asistencias (77%) — Miami Heat @ Memphis Grizzlies

**¿Por qué 0.9 asistencias?** (línea 2.5; 21.2 minutos esperados)

En corto:

- La pasó en 20 de 21 esta temporada (falló con 3)
- Con 17+ minutos (hoy se esperan 21): 13 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 17+ minutos: 6 de 6, con 0.7 de media (últimos 60 partidos)
- El rival es #27 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
- Asistencias esperadas: 0.9 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 111% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.8%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 21 esperados (titular, ±5)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 21.2 esperados (titular, ±4.7).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.1 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 6.7% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -13% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -13%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -14%, asistencias +3%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa, sin Cameron Boozer: más tiros para él.
- Asistencias **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): asiste el 6.7% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 20.0 | 20.4 | 25.8 | - |
| Asistencias | 1.2 | 1.0 | 1.0 | 1.1 | - |
| % de las canastas de compañeros que asiste | 7.0% | 6.5% | 5.9% | 5.6% | - |
| Pérdidas por jugada | 9.0% | 12.4% | 14.9% | 18.8% | - |

#### Isaiah Stewart: menos de 1.5 triples (76%) — Miami Heat @ Memphis Grizzlies

**¿Por qué 0.8 triples?** (línea 1.5; 19.7 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 2, 2, 2, 2)
- Con 16+ minutos (hoy se esperan 20): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 15 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 12 de 14, con 0.5 de media (últimos 60 partidos)
- El rival es #15 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +0% frente a la media)
- Su zona principal es triple frontal (21% de sus tiros, 35% de acierto); el rival es #10 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 34% (30% de acierto), penetración 23% (70% de acierto), corte 11% (69% de acierto); en recibe y tira el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.4 triples intentados esperados al 36%
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 20 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 19.7 esperados (suplente, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (21 partidos), 0.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.4 triples intentados (su ritmo 4.0 por 36'; el rival concede +1% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +0% de triples por minuto a pívots (defensa media); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +4%, asistencias -2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Cameron Boozer: más tiros para él.
- Triples **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): 2.4 triples intentados (su ritmo 4.0 por 36'; el rival concede +1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.6 | 19.6 | 18.8 | 20.8 | 27.0 |
| Triples anotados | 0.6 | 0.9 | 0.9 | 0.6 | 0.7 |
| Triples intentados | 1.6 | 2.6 | 2.4 | 1.8 | 2.0 |
| % triples | 37.5% | 34.6% | 36.0% | 33.6% | 33.3% |

#### Jaylen Wells: menos de 2.5 asistencias (73%) — Miami Heat @ Memphis Grizzlies

**¿Por qué 1.5 asistencias?** (línea 2.5; 23.9 minutos esperados)

En corto:

- La pasó en 21 de 27 esta temporada (falló con 3, 3, 3, 3)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 13 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 18 de 27, con 1.7 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 1.4 por partido si sus compañeros metieran lo normal (tiene 1.3; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.2%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 24 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 23.9 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (27 partidos), 1.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 7.3% de las canastas de sus compañeros en pista × 17.8 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +5% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias -1%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cameron Boozer: más tiros para él.
- Asistencias **1.5** (por componentes 1.3 · por tasa por minuto y defensa rival 1.4): asiste el 7.3% de las canastas de sus compañeros en pista × 17.8 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.6 | 24.4 | 25.9 | 26.4 | 24.5 |
| Asistencias | 1.8 | 1.3 | 1.3 | 1.6 | 1.5 |
| % de las canastas de compañeros que asiste | 10.0% | 7.1% | 6.4% | 7.9% | 8.4% |
| Pérdidas por jugada | 12.3% | 7.4% | 7.5% | 8.7% | 11.6% |

#### Jabari Smith Jr.: menos de 3.5 asistencias (73%) — Milwaukee Bucks @ Houston Rockets

**¿Por qué 2.0 asistencias?** (línea 3.5; 32.0 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada (falló con 4, 5, 5, 5)
- Con 28+ minutos (hoy se esperan 32): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 13 de 15, con 2.1 de media (últimos 60 partidos)
- El rival es #3 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Asistencias esperadas: 1.6 por partido si sus compañeros metieran lo normal (tiene 1.7; con él en pista metieron el 105% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.3%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- El rival no tiene a Jaime Jaquez Jr. (3.1 asistencias por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 32.0 esperados (titular, ±4.4).
- ✅ Forma: 1.8 en sus últimos 5, 2.0 esta temporada (26 partidos), 1.8 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 8.0% de las canastas de sus compañeros en pista × 23.5 canastas de compañeros esperadas (su equipo 43.2 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +8% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 4, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ❌ Bajas del rival: sin Jaime Jaquez Jr. (titular); +1.5% en esta estadística.
- ⚠️ partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- Asistencias **2.0** (por componentes 1.9 · por tasa por minuto y defensa rival 2.1): asiste el 8.0% de las canastas de sus compañeros en pista × 23.5 canastas de compañeros esperadas (su equipo 43.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.4 | 31.7 | 32.7 | 35.6 | 31.3 |
| Asistencias | 1.8 | 1.7 | 2.0 | 1.9 | 2.3 |
| % de las canastas de compañeros que asiste | 7.2% | 6.8% | 7.8% | 7.0% | 8.9% |
| Pérdidas por jugada | 7.7% | 7.3% | 6.7% | 8.8% | 8.1% |

#### Khaman Maluach: menos de 1.5 asistencias (72%) — Phoenix Suns @ Detroit Pistons

**¿Por qué 0.8 asistencias?** (línea 1.5; 22.4 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 3, 3, 3, 2)
- Con 18+ minutos (hoy se esperan 22): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 15 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 6 de 7, con 0.6 de media (últimos 60 partidos)
- El rival es #28 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
- Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Minutos: 22 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 22.4 esperados (titular, ±4.4).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (25 partidos), 0.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.6% de las canastas de sus compañeros en pista × 14.3 canastas de compañeros esperadas (su equipo 37.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -13% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -13%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Collin Gillespie: muestra insuficiente (1 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): asiste el 5.6% de las canastas de sus compañeros en pista × 14.3 canastas de compañeros esperadas (su equipo 37.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 21.2 | 19.6 | 9.0 | 2.0 |
| Asistencias | 1.2 | 0.6 | 0.9 | 0.1 | 0.0 |
| % de las canastas de compañeros que asiste | 6.0% | 3.6% | 5.6% | 1.6% | 0.0% |
| Pérdidas por jugada | 13.1% | 16.6% | 16.6% | 18.0% | 100.0% |

#### Charles Bassey: menos de 1.5 tapones (72%) — Golden State Warriors @ Indiana Pacers

**¿Por qué 0.9 tapones?** (línea 1.5; 24.6 minutos esperados)

En corto:

- La pasó en 19 de 23 esta temporada (falló con 2, 2, 3, 2)
- Con 21+ minutos (hoy se esperan 25): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 8 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 3 de 4, con 0.8 de media (últimos 60 partidos)
- El rival es #23 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de tapón (últimos 10): 20.8 tiros de 2 del rival por partido con él en pista; taponó el 3.4%
- El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.9)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
- Minutos: 25 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 24.6 esperados (titular, ±3.6).
- ✅ Forma: 0.4 en sus últimos 5, 0.8 esta temporada (23 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 4.5% de los tiros de 2 del rival en pista × 51.5 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -9% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -9%.
- ✅ Altura: mide 6'10", 2.2 pulgadas menos que los pívots del rival (-1.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Kristaps Porzingis ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Stephen Curry (12 partidos): 21.8 min vs 14.2 con él; pts -11%/min, ast +9%/min.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, asistencias -0%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): tapona el 4.5% de los tiros de 2 del rival en pista × 51.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.0 | 21.9 | 17.5 | 11.0 | - |
| Tapones | 0.4 | 0.7 | 0.8 | 0.8 | - |
| % de los tiros de 2 del rival que tapona | 2.3% | 3.4% | 4.6% | 7.2% | - |

#### Coby White: más de 0.5 robos+tapones (70%) — LA Clippers @ Charlotte Hornets

**¿Por qué 1.4 robos+tapones?** (línea 0.5; 30.8 minutos esperados)

En corto:

- La pasó en 10 de 17 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 8 de 9, con 1.8 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.8 balones por partido con él en pista y robó el 14%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.8 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (17 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 13.0 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 1.1% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +10% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 12.0% de las pérdidas del rival en pista × 13.0 pérdidas esperadas del rival.
- Tapones **0.3** (por componentes 0.4 · por tasa por minuto y defensa rival 0.3): tapona el 1.1% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 29.8 | 25.5 | 24.8 | 25.5 |
| Robos | 1.2 | 1.1 | 0.8 | 0.5 | 0.5 |
| % de las pérdidas del rival que roba | 16.7% | 14.1% | 12.1% | 8.5% | 5.3% |
| Tapones | 0.2 | 0.5 | 0.4 | 0.1 | 0.5 |
| % de los tiros de 2 del rival que tapona | 0.6% | 1.6% | 1.4% | 0.4% | 1.8% |

#### Kel'el Ware: más de 1.5 robos+tapones (69%) — Milwaukee Bucks @ Houston Rockets

**¿Por qué 2.6 robos+tapones?** (línea 1.5; 31.9 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
- Con 28+ minutos (hoy se esperan 32): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (32 min frente a 27): con 28+ minutos, esta temporada y la pasada, la pasó 16 de 26 (62%)
- Contra las ~10 mejores defensas en robos a pívots: 10 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 6 de 7, con 2.9 de media (últimos 60 partidos)
- El rival es #21 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 15%
- El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.9 esperados (titular, ±3.3).
- ✅ Forma: 2.4 en sus últimos 5, 2.0 esta temporada (27 partidos), 1.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.7% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 5.2% de los tiros de 2 del rival en pista × 53.1 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -9% de robos por minuto a pívots (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 1 (0 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaime Jaquez Jr. (3 partidos): 30.7 min vs 20.9 con él; pts +14%/min, ast +29%/min.
- ⚠️ sin Nate Ament: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (no favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 12.7% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.
- Tapones **1.5** (por componentes 1.6 · por tasa por minuto y defensa rival 1.5): tapona el 5.2% de los tiros de 2 del rival en pista × 53.1 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 27.4 | 22.0 | 22.4 | 17.0 |
| Robos | 1.4 | 1.0 | 0.8 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 20.6% | 15.4% | 12.7% | 11.7% | 0.0% |
| Tapones | 1.0 | 1.5 | 1.2 | 1.1 | 0.3 |
| % de los tiros de 2 del rival que tapona | 3.0% | 5.2% | 5.6% | 4.6% | 1.8% |


## Washington Wizards @ Boston Celtics

Diferencia esperada: Boston Celtics por 11.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Derrick White (Out); Payton Pritchard (Day-To-Day); Justin Champagnie (Out); Jamir Watkins (Out); Tristan Vukcevic (Out); Alex Sarr (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 27.4 | 26.0 | +5% | 9.0 | -0.7" |
| WSH | AJ Dybantsa | 16.6 | 17.9 | -4% | 7.5 | +0.9" |
| WSH | Anthony Davis | 22.5 | 24.4 | -4% | 10.7 | +1.9" |
| WSH | Kyshawn George | 15.7 | 16.6 | -4% | 5.2 | -0.1" |
| WSH | Trae Young | 15.8 | 17.5 | -5% | 2.6 | -2.4" |
| BOS | Payton Pritchard | 18.0 | 13.0 | +0% | 3.4 | -3.0" |
| BOS | Paul George | 18.1 | 15.5 | +5% | 5.3 | -0.7" |
| BOS | Baylor Scheierman | 12.4 | 9.9 | +1% | 5.7 | +1.0" |
| WSH | Alex Sarr | 11.1 | 8.0 | -4% | 5.8 | +0.5" |
| BOS | Neemias Queta | 12.1 | 11.6 | +7% | 8.2 | +0.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Alex Sarr: más de 0.5 triples** | **69%** | 71% | 65% | 1.2 ± 1.1 | 8/10 | 18/25 | 3, 1, 1, 4 | 1.43 (70%) |
| **Baylor Scheierman: más de 1.5 asistencias** ⚠️ suplente | **67%** | 74% | 58% | 3.4 ± 2.0 | 6/10 | 13/27 | 5, 1, 2, 3, 0 | 1.62 (62%) |
| **Alex Sarr: más de 0.5 tapones** | **66%** | 68% | 63% | 1.2 ± 1.2 | 8/10 | 18/25 | 2, 1, 1, 3 | 1.50 (67%) |
| **Trae Young: más de 0.5 robos+tapones** | **66%** | 65% | 67% | 1.0 ± 1.0 | 7/10 | 19/26 | 0, 2, 0 | 1.43 (70%) |
| **Jayson Tatum: más de 0.5 robos** | **64%** | 64% | 66% | 1.2 ± 1.2 | 6/10 | 13/24 | 1, 2 | 1.45 (69%) |
| **Anthony Davis: más de 0.5 robos** | **63%** | 63% | 63% | 0.9 ± 0.9 | 7/10 | 19/23 | 0, 2 | 1.48 (68%) |
| **Sam Hauser: más de 1.5 triples** ⚠️ suplente | **62%** | 64% | 59% | 2.3 ± 1.6 | 6/10 | 19/27 | 4, 1, 4, 2, 1 | 1.57 (64%) |
| **Neemias Queta: más de 1.5 asistencias** | **62%** | 63% | 60% | 2.1 ± 1.5 | 8/10 | 16/25 | 4, 2, 3, 2, 5 | 1.55 (65%) |

### Fichas de los jugadores destacados

#### Alex Sarr (pívots) vs Boston Celtics

- Minutos esperados: **26.7** (± 4.1); 73 partidos en la base.
- en el parte de lesiones: day-to-day
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Alex Sarr: más de 0.5 triples** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra pívots en triples: +9% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 triples?** (línea 0.5; 26.7 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 11 de 14, con 1.3 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +22% frente a la media)
- Su zona principal es triple frontal (24% de sus tiros, 35% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 48% (45% de acierto), penetración 19% (59% de acierto), corte 15% (78% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 34%
- El rival no tiene a Derrick White (2.6 triples por partido)
- Minutos: 27 esperados (titular, ±4)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 26.7 esperados (titular, ±4.1).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (25 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 4.4 por 36'; el rival concede +10% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede +22% de triples por minuto a pívots (defensa débil); ajuste aplicado +9%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 1, 1, 4 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Derrick White (titular); +1.7% en esta estadística.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): 3.5 triples intentados (su ritmo 4.4 por 36'; el rival concede +10% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 25.5 | 26.5 | 27.2 | 26.5 |
| Triples anotados | 1.0 | 1.1 | 1.2 | 1.0 | 2.2 |
| Triples intentados | 3.0 | 3.0 | 3.4 | 3.1 | 4.8 |
| % triples | 33.3% | 36.7% | 34.1% | 33.3% | 47.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +9%, vs defensa débil -3%; rebotes: vs defensa fuerte -6%, vs defensa media +2%, vs defensa débil +7%; asistencias: vs defensa fuerte +6%, vs defensa media -15%, vs defensa débil +5%; triples: vs defensa fuerte -15%, vs defensa media +5%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 77% | 67% | 66% |
| pintura | 30% | 39% | 45% | 42% |
| triple frontal | 24% | 35% | 35% | 34% |
| media distancia | 7% | 36% | 41% | 42% |
| triple de esquina | 7% | 33% | 38% | 36% |

#### Baylor Scheierman (bases/escoltas) vs Washington Wizards

- Minutos esperados: **27.1** (± 5.5); 111 partidos en la base.
- sin Derrick White (6 partidos): 28.0 min vs 18.0 con él; pts +16%/min, reb -8%/min, ast +24%/min
- Su prop más probable hoy: **Baylor Scheierman: más de 1.5 asistencias** (67%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Washington Wizards contra bases/escoltas en asistencias: +11% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 3.4 asistencias?** (línea 1.5; 27.1 minutos esperados)

En corto:

- La pasó en 13 de 27 esta temporada (falló con 0, 1, 0, 1)
- Con 23+ minutos (hoy se esperan 27): 3 de 3 en sus últimos 15
- Hoy juega más que de costumbre (27 min frente a 20): con 23+ minutos, esta temporada y la pasada, la pasó 24 de 33 (73%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 5 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 4 de 6, con 2.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +11% frente a la media)
- Asistencias esperadas: 2.1 por partido si sus compañeros metieran lo normal (tiene 2.0; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +2.0%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- Minutos: 27 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 27.1 esperados (suplente, ±5.5).
- ✅ Forma: 3.0 en sus últimos 5, 1.6 esta temporada (27 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.1% de las canastas de sus compañeros en pista × 20.4 canastas de compañeros esperadas (su equipo 43.6 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +11% de asistencias por minuto a bases/escoltas (defensa débil); ajuste aplicado +11%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 1, 2, 3, 0 (3 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Derrick White (6 partidos): 28.0 min vs 18.0 con él; pts +16%/min, reb -8%/min, ast +24%/min.

- ⚠️ Alertas: suplente.
- Asistencias **3.4** (por componentes 3.0 · por tasa por minuto y defensa rival 3.5): asiste el 12.1% de las canastas de sus compañeros en pista × 20.4 canastas de compañeros esperadas (su equipo 43.6 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 20.5 | 19.6 | 18.2 | 19.8 |
| Asistencias | 3.0 | 2.0 | 1.6 | 1.4 | 2.2 |
| % de las canastas de compañeros que asiste | 16.7% | 12.7% | 10.9% | 9.8% | 12.0% |
| Pérdidas por jugada | 14.4% | 17.5% | 14.3% | 11.4% | 13.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +7%, vs defensa media +5%, vs defensa débil -18%; rebotes: vs defensa fuerte -4%, vs defensa media -14%, vs defensa débil +12%; asistencias: vs defensa fuerte -1%, vs defensa media -9%, vs defensa débil +9%; triples: vs defensa fuerte -0%, vs defensa media +1%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 46% | 39% | 35% | 35% |
| triple de esquina | 22% | 42% | 38% | 40% |
| pintura | 16% | 43% | 45% | 42% |
| bajo el aro | 8% | 72% | 67% | 69% |
| media distancia | 7% | 41% | 41% | 43% |

#### Trae Young (bases/escoltas) vs Boston Celtics

- Minutos esperados: **31.6** (± 3.0); 41 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Trae Young: más de 0.5 robos+tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en robos+tapones: -16% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.0 robos+tapones?** (línea 0.5; 31.6 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 9 de 13, con 0.9 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -19% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.4 balones por partido con él en pista y robó el 14%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- El rival no tiene a Derrick White (1.6 robos+tapones por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 4 en contra):

- ✅ Minutos: 31.6 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.3 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.3% de las pérdidas del rival en pista × 11.3 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 0.7% de los tiros de 2 del rival en pista × 49.0 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -19% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -16%.
- ❌ Altura: mide 6'2", 2.4 pulgadas menos que los bases/escoltas del rival (-1.8% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 2, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **0.8** (por componentes 0.9 · por tasa por minuto y defensa rival 0.8): roba el 12.3% de las pérdidas del rival en pista × 11.3 pérdidas esperadas del rival.
- Tapones **0.2** (por componentes 0.2 · por tasa por minuto y defensa rival 0.2): tapona el 0.7% de los tiros de 2 del rival en pista × 49.0 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 32.3 | 34.0 | 25.5 | 30.0 |
| Robos | 0.0 | 1.0 | 1.1 | 0.9 | 0.7 |
| % de las pérdidas del rival que roba | 0.0% | 13.5% | 12.4% | 10.9% | 12.5% |
| Tapones | 0.6 | 0.3 | 0.2 | 0.1 | 0.0 |
| % de los tiros de 2 del rival que tapona | 1.8% | 0.9% | 0.5% | 0.4% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +20%, vs defensa débil +3%; rebotes: vs defensa fuerte -11%, vs defensa media +25%, vs defensa débil -8%; asistencias: vs defensa fuerte -4%, vs defensa media -9%, vs defensa débil +18%; triples: vs defensa fuerte +3%, vs defensa media +1%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 46% | 36% | 35% | 34% |
| pintura | 25% | 45% | 45% | 42% |
| media distancia | 15% | 39% | 41% | 42% |
| bajo el aro | 10% | 65% | 67% | 66% |
| triple de esquina | 5% | 38% | 38% | 36% |

#### Jayson Tatum (aleros/ala-pívots) vs Washington Wizards

- Minutos esperados: **36.5** (± 3.0); 46 partidos en la base.
- sin Derrick White: muestra insuficiente (1 partidos sin él)
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Jayson Tatum: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra aleros/ala-pívots en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.2 robos?** (línea 0.5; 36.5 minutos esperados)

En corto:

- La pasó en 13 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 33+ minutos (hoy se esperan 37): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 21 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 33+ minutos: 5 de 7, con 1.4 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.4 balones por partido con él en pista y robó el 11%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- Minutos: 37 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (24 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.8% de las pérdidas del rival en pista × 13.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Derrick White: muestra insuficiente (1 partidos sin él).
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.2** (por componentes 1.0 · por tasa por minuto y defensa rival 1.3): roba el 9.8% de las pérdidas del rival en pista × 13.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 38.2 | 36.8 | 35.2 | 33.6 | 34.5 |
| Robos | 0.6 | 1.2 | 0.9 | 1.3 | 1.5 |
| % de las pérdidas del rival que roba | 5.3% | 10.5% | 8.0% | 19.3% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -3%, vs defensa débil +11%; rebotes: vs defensa fuerte -14%, vs defensa media +12%, vs defensa débil +4%; asistencias: vs defensa fuerte +7%, vs defensa media -10%, vs defensa débil +6%; triples: vs defensa fuerte -29%, vs defensa media +9%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 33% | 35% | 35% |
| bajo el aro | 23% | 65% | 67% | 69% |
| media distancia | 17% | 38% | 41% | 43% |
| pintura | 16% | 41% | 45% | 42% |
| triple de esquina | 4% | 36% | 38% | 40% |

#### Anthony Davis (aleros/ala-pívots) vs Boston Celtics

- Minutos esperados: **33.8** (± 3.0); 43 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Anthony Davis: más de 0.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra aleros/ala-pívots en robos: -26% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 0.9 robos?** (línea 0.5; 33.8 minutos esperados)

En corto:

- La pasó en 19 de 23 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 13 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 14 de 18, con 1.2 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -26% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 14%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- El rival no tiene a Derrick White (1.2 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (23 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.1% de las pérdidas del rival en pista × 11.3 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -26% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -26%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.8): roba el 13.1% de las pérdidas del rival en pista × 11.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 35.1 | 34.5 | 31.2 | 35.0 |
| Robos | 1.2 | 1.1 | 1.2 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 15.0% | 13.8% | 13.4% | 13.8% | 13.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +5%, vs defensa media -15%, vs defensa débil +15%; rebotes: vs defensa fuerte -8%, vs defensa media -5%, vs defensa débil +12%; asistencias: vs defensa fuerte -7%, vs defensa media -23%, vs defensa débil +23%; triples: vs defensa fuerte +5%, vs defensa media -35%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 75% | 67% | 66% |
| pintura | 30% | 41% | 45% | 42% |
| media distancia | 23% | 39% | 41% | 42% |
| triple frontal | 10% | 30% | 35% | 34% |
| triple de esquina | 2% | 40% | 38% | 36% |

## LA Clippers @ Charlotte Hornets

Diferencia esperada: Charlotte Hornets por 3.5.

Parte de lesiones: Jordan Miller (Out); Kon Knueppel (Out); Yanic Konan Niederhauser (Out); Bradley Beal (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAC | Brandon Ingram | 19.9 | 17.4 | -0% | 5.5 | -0.2" |
| CHA | Naz Reid | 18.5 | 16.4 | +2% | 8.4 | -3.6" |
| CHA | Brandon Miller | 19.8 | 19.1 | -1% | 4.7 | -0.6" |
| LAC | Darius Garland | 19.1 | 18.5 | -2% | 2.4 | -2.2" |
| LAC | Rui Hachimura | 14.4 | 15.6 | +0% | 5.6 | -0.2" |
| CHA | Moussa Diabate | 11.4 | 12.2 | -1% | 10.0 | +2.4" |
| CHA | Coby White | 22.1 | 21.5 | +2% | 3.3 | +0.2" |
| CHA | Grayson Allen | 15.0 | 14.4 | +2% | 3.2 | -0.8" |
| LAC | Derrick Jones Jr. | 11.1 | 11.2 | +1% | 4.2 | -2.2" |
| LAC | Brook Lopez | 11.9 | 10.1 | -1% | 4.6 | +2.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Coby White: más de 0.5 robos+tapones** | **70%** | 71% | 68% | 1.4 ± 1.3 | 8/10 | 10/17 | 0, 2 | 1.40 (71%) |
| **Moussa Diabate: más de 1.5 asistencias** | **68%** | 74% | 59% | 2.6 ± 1.6 | 9/10 | 18/21 | 2, 4, 1 | 1.59 (63%) |
| **Derrick Jones Jr.: más de 0.5 triples** | **67%** | 69% | 64% | 1.5 ± 1.4 | 6/10 | 16/23 | 3 | 1.44 (69%) |
| **Darius Garland: más de 0.5 robos+tapones** | **65%** | 63% | 67% | 1.0 ± 1.0 | 6/10 | 16/24 | 1, 2, 2 | 1.42 (71%) |
| **Naz Reid: más de 0.5 robos** | **64%** | 65% | 62% | 1.0 ± 1.0 | 6/10 | 14/24 | 1, 0, 1, 1, 0 | 1.54 (65%) |
| **Keaton Wagler: más de 0.5 triples** ⚠️ suplente | **63%** | 65% | 62% | 1.1 ± 1.1 | 5/10 | 17/24 | 2 | 1.52 (66%) |
| **Grayson Allen: más de 2.5 asistencias** | **63%** | 68% | 57% | 3.7 ± 2.0 | 7/10 | 13/20 | 4, 8, 3, 4, 5 | 1.66 (60%) |
| **Brandon Miller: más de 0.5 robos** | **62%** | 62% | 63% | 1.0 ± 1.0 | 6/10 | 13/22 | 1, 1, 1 | 1.50 (67%) |

### Fichas de los jugadores destacados

#### Coby White (bases/escoltas) vs LA Clippers

- Minutos esperados: **30.8** (± 3.0); 69 partidos en la base.
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Coby White: más de 0.5 robos+tapones** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos+tapones: +5% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.4 robos+tapones?** (línea 0.5; 30.8 minutos esperados)

En corto:

- La pasó en 10 de 17 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 8 de 9, con 1.8 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.8 balones por partido con él en pista y robó el 14%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.8 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (17 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 13.0 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 1.1% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +10% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 12.0% de las pérdidas del rival en pista × 13.0 pérdidas esperadas del rival.
- Tapones **0.3** (por componentes 0.4 · por tasa por minuto y defensa rival 0.3): tapona el 1.1% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 29.8 | 25.5 | 24.8 | 25.5 |
| Robos | 1.2 | 1.1 | 0.8 | 0.5 | 0.5 |
| % de las pérdidas del rival que roba | 16.7% | 14.1% | 12.1% | 8.5% | 5.3% |
| Tapones | 0.2 | 0.5 | 0.4 | 0.1 | 0.5 |
| % de los tiros de 2 del rival que tapona | 0.6% | 1.6% | 1.4% | 0.4% | 1.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +3%, vs defensa débil +2%; rebotes: vs defensa fuerte -17%, vs defensa media -3%, vs defensa débil +18%; asistencias: vs defensa fuerte -8%, vs defensa media +14%, vs defensa débil -4%; triples: vs defensa fuerte -4%, vs defensa media +0%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 35% | 35% | 36% |
| bajo el aro | 24% | 65% | 67% | 70% |
| pintura | 17% | 42% | 45% | 45% |
| media distancia | 9% | 31% | 41% | 40% |
| triple de esquina | 5% | 39% | 38% | 39% |

#### Moussa Diabate (aleros/ala-pívots) vs LA Clippers

- Minutos esperados: **31.1** (± 3.8); 96 partidos en la base.
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Moussa Diabate: más de 1.5 asistencias** (68%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de LA Clippers contra aleros/ala-pívots en asistencias: -0% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 2.6 asistencias?** (línea 1.5; 31.1 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 1, 1, 1)
- Con 27+ minutos (hoy se esperan 31): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 14 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 11 de 11, con 3.1 de media (últimos 60 partidos)
- El rival es #14 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -0% frente a la media)
- Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 2.6; con él en pista metieron el 90% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +6.1%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- Minutos: 31 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.1 esperados (titular, ±3.8).
- ✅ Forma: 2.2 en sus últimos 5, 2.3 esta temporada (21 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 11.5% de las canastas de sus compañeros en pista × 20.8 canastas de compañeros esperadas (su equipo 39.1 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -0% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -0%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 4, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.6** (por componentes 2.4 · por tasa por minuto y defensa rival 2.4): asiste el 11.5% de las canastas de sus compañeros en pista × 20.8 canastas de compañeros esperadas (su equipo 39.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.8 | 32.5 | 30.6 | 26.1 | 28.7 |
| Asistencias | 2.2 | 2.6 | 2.3 | 1.9 | 2.3 |
| % de las canastas de compañeros que asiste | 11.3% | 12.1% | 11.7% | 9.4% | 11.0% |
| Pérdidas por jugada | 13.2% | 16.8% | 19.4% | 14.3% | 10.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media +7%, vs defensa débil +10%; rebotes: vs defensa fuerte -4%, vs defensa media -4%, vs defensa débil +6%; asistencias: vs defensa fuerte +19%, vs defensa media +4%, vs defensa débil -20%; triples: vs defensa fuerte +184%, vs defensa media -100%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 75% | 72% | 67% | 70% |
| pintura | 22% | 37% | 45% | 45% |
| media distancia | 2% | 38% | 41% | 40% |
| triple frontal | 1% | 34% | 35% | 36% |
| triple de esquina | 0% | 39% | 38% | 39% |

#### Derrick Jones Jr. (aleros/ala-pívots) vs Charlotte Hornets

- Minutos esperados: **28.6** (± 3.3); 74 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Derrick Jones Jr.: más de 0.5 triples** (67%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Charlotte Hornets contra aleros/ala-pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.5 triples?** (línea 0.5; 28.6 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 9 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 8 de 8, con 2.8 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 38% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 41% (43% de acierto), corte 20% (81% de acierto), penetración 18% (63% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 40%
- Minutos: 29 esperados (titular, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 28.6 esperados (titular, ±3.3).
- ✅ Forma: 1.6 en sus últimos 5, 1.6 esta temporada (23 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 4.4 por 36'; el rival concede -2% de triples en su reparto) × 40% esperado.
- ✅ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +3%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ❌ Altura: mide 6'6", 2.2 pulgadas menos que los aleros/ala-pívots del rival (-0.8% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.6): 3.4 triples intentados (su ritmo 4.4 por 36'; el rival concede -2% de triples en su reparto) × 40% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.6 | 27.5 | 28.2 | 26.9 | 26.0 |
| Triples anotados | 1.6 | 1.2 | 1.6 | 1.1 | 3.0 |
| Triples intentados | 3.0 | 3.3 | 3.5 | 3.1 | 3.0 |
| % triples | 53.3% | 36.4% | 44.4% | 35.7% | 100.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media +2%, vs defensa débil -6%; rebotes: vs defensa fuerte -11%, vs defensa media +12%, vs defensa débil -1%; asistencias: vs defensa fuerte -2%, vs defensa media -10%, vs defensa débil +9%; triples: vs defensa fuerte -4%, vs defensa media -22%, vs defensa débil +54%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 38% | 71% | 67% | 68% |
| triple frontal | 25% | 38% | 35% | 37% |
| triple de esquina | 18% | 42% | 38% | 38% |
| pintura | 17% | 42% | 45% | 44% |
| media distancia | 2% | 36% | 41% | 38% |

#### Darius Garland (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **32.5** (± 5.1); 70 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Darius Garland: más de 0.5 robos+tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra bases/escoltas en robos+tapones: -0% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.0 robos+tapones?** (línea 0.5; 32.5 minutos esperados)

En corto:

- La pasó en 16 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 16 de 17, con 1.6 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.0 balones por partido con él en pista y robó el 6%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- Minutos: 32 esperados (titular, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±5.1).
- ✅ Forma: 0.6 en sus últimos 5, 0.8 esta temporada (24 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 7.9% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 0.7% de los tiros de 2 del rival en pista × 44.6 tiros de 2 esperados del rival.
- ➖ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado -0%.
- ❌ Altura: mide 6'1", 2.2 pulgadas menos que los bases/escoltas del rival (-1.7% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 2 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): roba el 7.9% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- Tapones **0.2** (por componentes 0.2 · por tasa por minuto y defensa rival 0.2): tapona el 0.7% de los tiros de 2 del rival en pista × 44.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 31.8 | 32.6 | 29.8 | 34.7 |
| Robos | 0.6 | 0.5 | 0.6 | 1.0 | 1.3 |
| % de las pérdidas del rival que roba | 6.0% | 5.6% | 6.3% | 10.6% | 10.5% |
| Tapones | 0.0 | 0.2 | 0.2 | 0.2 | 0.3 |
| % de los tiros de 2 del rival que tapona | 0.0% | 0.5% | 0.6% | 0.5% | 0.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -6%, vs defensa débil +5%; rebotes: vs defensa fuerte -13%, vs defensa media +5%, vs defensa débil +7%; asistencias: vs defensa fuerte -3%, vs defensa media +2%, vs defensa débil +2%; triples: vs defensa fuerte -9%, vs defensa media +8%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 37% | 35% | 37% |
| pintura | 30% | 49% | 45% | 44% |
| bajo el aro | 15% | 66% | 67% | 68% |
| media distancia | 12% | 44% | 41% | 38% |
| triple de esquina | 3% | 46% | 38% | 38% |

#### Naz Reid (pívots) vs LA Clippers

- Minutos esperados: **34.4** (± 3.2); 112 partidos en la base.
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Naz Reid: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra pívots en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.0 robos?** (línea 0.5; 34.4 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 3 de 4, con 1.8 de media (últimos 60 partidos)
- El rival es #14 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 9%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 34.4 esperados (titular, ±3.2).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (24 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.2% de las pérdidas del rival en pista × 13.0 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +2% de robos por minuto a pívots (defensa media); ajuste aplicado +2%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1, 1, 0 (3 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): roba el 10.2% de las pérdidas del rival en pista × 13.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.6 | 35.2 | 32.5 | 26.1 | 26.8 |
| Robos | 0.8 | 0.8 | 0.9 | 0.9 | 0.6 |
| % de las pérdidas del rival que roba | 8.5% | 8.6% | 10.3% | 11.3% | 6.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +6%; rebotes: vs defensa fuerte -4%, vs defensa media -2%, vs defensa débil +6%; asistencias: vs defensa fuerte -14%, vs defensa media -10%, vs defensa débil +23%; triples: vs defensa fuerte +4%, vs defensa media -9%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 33% | 35% | 36% |
| pintura | 26% | 41% | 45% | 45% |
| bajo el aro | 19% | 66% | 67% | 70% |
| triple de esquina | 13% | 40% | 38% | 39% |
| media distancia | 7% | 36% | 41% | 40% |

## Phoenix Suns @ Detroit Pistons

Diferencia esperada: Detroit Pistons por 5.5.

Parte de lesiones: Javonte Green (Out); Taurean Prince (Out); Luke Kennard (Out); Paul Reed (Out); Collin Gillespie (Out); Isaiah Joe (Day-To-Day); Cade Cunningham (Out); Jalen Duren (Out); Mark Williams (Out); Koa Peat (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHX | Devin Booker | 23.2 | 25.0 | -4% | 2.7 | +0.1" |
| DET | Daniss Jenkins | 17.3 | 16.2 | +1% | 3.9 | +0.5" |
| DET | Isaiah Joe | 18.0 | 17.1 | +1% | 3.6 | +0.5" |
| PHX | Dillon Brooks | 17.3 | 20.7 | -3% | 4.0 | -1.6" |
| DET | Ausar Thompson | 11.8 | 11.9 | +1% | 7.5 | +3.5" |
| DET | Duncan Robinson | 15.1 | 12.8 | -3% | 2.8 | -0.9" |
| PHX | Miles Bridges | 13.6 | 14.3 | -3% | 6.5 | -1.6" |
| DET | Kevin Huerter | 11.4 | 9.5 | +1% | 3.3 | +2.5" |
| PHX | Dejounte Murray | 10.7 | 11.3 | -4% | 3.5 | -0.9" |
| PHX | Khaman Maluach | 8.1 | 7.5 | -6% | 7.1 | +6.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Khaman Maluach: menos de 1.5 asistencias** | **72%** | 78% | 64% | 0.8 ± 1.0 | 8/10 | 18/25 | 0 | 1.43 (70%) |
| **Daniss Jenkins: menos de 1.5 robos** | **68%** | 70% | 64% | 1.0 ± 1.0 | 7/10 | 17/25 | 0, 1 | 1.44 (69%) |
| **John Collins: menos de 1.5 asistencias** | **67%** | 71% | 61% | 1.0 ± 1.0 | 8/10 | 21/25 | 2, 2, 1, 2 | 1.53 (66%) |
| **Ausar Thompson: más de 0.5 tapones** | **67%** | 69% | 63% | 1.3 ± 1.3 | 10/10 | 17/24 | 0, 0 | 1.48 (68%) |
| **Jordan Goodwin: menos de 1.5 robos** ⚠️ suplente | **64%** | 67% | 60% | 1.1 ± 1.1 | 6/10 | 12/21 | 2, 3 | 1.57 (64%) |
| **Oso Ighodaro: más de 1.5 asistencias** ⚠️ suplente | **63%** | 66% | 59% | 2.3 ± 1.6 | 7/10 | 19/23 | 2, 0 | 1.57 (64%) |
| **Devin Booker: más de 0.5 robos** | **63%** | 65% | 59% | 1.1 ± 1.0 | 6/10 | 15/25 | - | 1.55 (65%) |
| **Duncan Robinson: más de 0.5 robos** | **63%** | 62% | 63% | 1.1 ± 1.2 | 5/10 | 12/18 | 1, 0 | 1.50 (67%) |

### Fichas de los jugadores destacados

#### Khaman Maluach (pívots) vs Detroit Pistons

- Minutos esperados: **22.4** (± 4.4); 76 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (1 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Khaman Maluach: menos de 1.5 asistencias** (72%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Detroit Pistons contra pívots en asistencias: -13% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 0.8 asistencias?** (línea 1.5; 22.4 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 3, 3, 3, 2)
- Con 18+ minutos (hoy se esperan 22): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 15 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 6 de 7, con 0.6 de media (últimos 60 partidos)
- El rival es #28 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
- Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Minutos: 22 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 22.4 esperados (titular, ±4.4).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (25 partidos), 0.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.6% de las canastas de sus compañeros en pista × 14.3 canastas de compañeros esperadas (su equipo 37.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -13% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -13%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Collin Gillespie: muestra insuficiente (1 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): asiste el 5.6% de las canastas de sus compañeros en pista × 14.3 canastas de compañeros esperadas (su equipo 37.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 21.2 | 19.6 | 9.0 | 2.0 |
| Asistencias | 1.2 | 0.6 | 0.9 | 0.1 | 0.0 |
| % de las canastas de compañeros que asiste | 6.0% | 3.6% | 5.6% | 1.6% | 0.0% |
| Pérdidas por jugada | 13.1% | 16.6% | 16.6% | 18.0% | 100.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +0%; rebotes: vs defensa fuerte -1%, vs defensa media +3%, vs defensa débil -1%; asistencias: vs defensa fuerte -31%, vs defensa media +12%, vs defensa débil +24%; triples: vs defensa fuerte -100%, vs defensa media +20%, vs defensa débil +130%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 70% | 67% | 65% |
| pintura | 27% | 44% | 45% | 44% |
| triple frontal | 7% | 29% | 35% | 32% |
| triple de esquina | 5% | 36% | 38% | 39% |
| media distancia | 2% | 42% | 41% | 39% |

#### Daniss Jenkins (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **33.4** (± 3.0); 109 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +8%, triples -7%, asistencias +22%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Daniss Jenkins: menos de 1.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra bases/escoltas en robos: -6% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.0 robos?** (línea 1.5; 33.4 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 7 de 11, con 1.1 de media (últimos 60 partidos)
- El rival es #22 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.0 balones por partido con él en pista y robó el 9%
- El rival es #22 de 30 en balones que pierde (#1 = el que más; 13.4 por partido)
- El rival no tiene a Collin Gillespie (1.1 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 33.4 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (25 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.8% de las pérdidas del rival en pista × 15.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -6% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +8%, triples -7%, asistencias +22%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 9.8% de las pérdidas del rival en pista × 15.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 33.6 | 31.4 | 20.3 | 14.5 |
| Robos | 0.8 | 1.0 | 1.0 | 0.8 | 0.5 |
| % de las pérdidas del rival que roba | 7.1% | 9.1% | 9.4% | 11.4% | 5.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +5%, vs defensa débil +6%; rebotes: vs defensa fuerte -3%, vs defensa media -2%, vs defensa débil +5%; asistencias: vs defensa fuerte -16%, vs defensa media +4%, vs defensa débil +11%; triples: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 28% | 36% | 35% | 36% |
| pintura | 24% | 36% | 45% | 45% |
| bajo el aro | 19% | 57% | 67% | 69% |
| media distancia | 16% | 45% | 41% | 41% |
| triple de esquina | 13% | 42% | 38% | 36% |

#### John Collins (aleros/ala-pívots) vs Phoenix Suns

- Minutos esperados: **25.1** (± 5.1); 95 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +10%, asistencias +8%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **John Collins: menos de 1.5 asistencias** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra aleros/ala-pívots en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.0 asistencias?** (línea 1.5; 25.1 minutos esperados)

En corto:

- La pasó en 21 de 25 esta temporada (falló con 2, 2, 2, 3)
- Con 21+ minutos (hoy se esperan 25): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 9 de 13, con 1.0 de media (últimos 60 partidos)
- El rival es #18 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 0.9 por partido si sus compañeros metieran lo normal (tiene 0.9; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.6%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- El rival no tiene a Collin Gillespie (4.0 asistencias por partido)
- Su equipo no tiene a Cade Cunningham: más tiros y balón para él
- Minutos: 25 esperados (titular, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 25.1 esperados (titular, ±5.1).
- ✅ Forma: 1.2 en sus últimos 5, 0.8 esta temporada (25 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.7% de las canastas de sus compañeros en pista × 16.3 canastas de compañeros esperadas (su equipo 40.7 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 2, 1, 2 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Collin Gillespie (titular); +1.5% en esta estadística.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +10%, asistencias +8%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cade Cunningham: más tiros para él.
- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): asiste el 5.7% de las canastas de sus compañeros en pista × 16.3 canastas de compañeros esperadas (su equipo 40.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.2 | 25.3 | 25.6 | 27.0 | 25.8 |
| Asistencias | 1.2 | 0.9 | 0.8 | 1.0 | 1.8 |
| % de las canastas de compañeros que asiste | 7.2% | 5.3% | 4.3% | 5.2% | 9.2% |
| Pérdidas por jugada | 12.3% | 14.6% | 12.3% | 11.8% | 12.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -10%, vs defensa débil +10%; rebotes: vs defensa fuerte -3%, vs defensa media -5%, vs defensa débil +12%; asistencias: vs defensa fuerte -11%, vs defensa media -1%, vs defensa débil +11%; triples: vs defensa fuerte -9%, vs defensa media +12%, vs defensa débil -5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 72% | 67% | 69% |
| pintura | 22% | 44% | 45% | 45% |
| triple de esquina | 19% | 41% | 38% | 36% |
| triple frontal | 18% | 41% | 35% | 36% |
| media distancia | 7% | 43% | 41% | 41% |

#### Ausar Thompson (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **31.5** (± 3.0); 109 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -5%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ausar Thompson: más de 0.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra bases/escoltas en tapones: -10% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.3 tapones?** (línea 0.5; 31.5 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 11 de 12, con 1.4 de media (últimos 60 partidos)
- El rival es #26 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; -10% frente a la media)
- Oportunidades de tapón (últimos 10): 33.5 tiros de 2 del rival por partido con él en pista; taponó el 6.3%
- El rival es #19 de 30 en tiros de 2 por partido (#1 = el que más; 50.1)
- El 40% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #29 de 30
- El rival no tiene a Collin Gillespie (0.1 tapones por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (4 factores a favor, 3 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.0).
- ✅ Forma: 2.2 en sus últimos 5, 1.3 esta temporada (24 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.1% de los tiros de 2 del rival en pista × 47.8 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -10% de tapones por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -10%.
- ✅ Altura: mide 6'7", 3.5 pulgadas más que los bases/escoltas del rival (+2.6% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -5%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): tapona el 4.1% de los tiros de 2 del rival en pista × 47.8 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 31.9 | 30.0 | 26.6 | 22.0 |
| Tapones | 2.2 | 2.1 | 1.3 | 1.1 | 0.0 |
| % de los tiros de 2 del rival que tapona | 6.6% | 6.3% | 4.2% | 4.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +8%, vs defensa media -5%, vs defensa débil -4%; rebotes: vs defensa fuerte -7%, vs defensa media +6%, vs defensa débil +1%; asistencias: vs defensa fuerte +5%, vs defensa media -10%, vs defensa débil +5%; triples: vs defensa fuerte -35%, vs defensa media +104%, vs defensa débil -49%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 56% | 68% | 67% | 69% |
| pintura | 33% | 39% | 45% | 45% |
| media distancia | 6% | 31% | 41% | 41% |
| triple de esquina | 3% | 28% | 38% | 36% |
| triple frontal | 1% | 33% | 35% | 36% |

#### Jordan Goodwin (bases/escoltas) vs Detroit Pistons

- Minutos esperados: **20.4** (± 3.7); 94 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (1 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jordan Goodwin: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.1 robos?** (línea 1.5; 20.4 minutos esperados)

En corto:

- La pasó en 12 de 21 esta temporada (falló con 2, 2, 2, 2)
- Con 16+ minutos (hoy se esperan 20): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 3 de 12, con 2.1 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 14%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- Minutos: 20 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 20.4 esperados (suplente, ±3.7).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (21 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 16.3% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 3 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Collin Gillespie: muestra insuficiente (1 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, falla en partidos normales (8 de 21 esta temporada).
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): roba el 16.3% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.2 | 20.5 | 20.6 | 22.5 | 27.5 |
| Robos | 1.0 | 0.9 | 1.1 | 1.5 | 2.5 |
| % de las pérdidas del rival que roba | 14.7% | 13.8% | 16.2% | 19.7% | 23.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media +2%, vs defensa débil -9%; rebotes: vs defensa fuerte +1%, vs defensa media -8%, vs defensa débil +10%; asistencias: vs defensa fuerte -36%, vs defensa media +7%, vs defensa débil +38%; triples: vs defensa fuerte -23%, vs defensa media +1%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 36% | 35% | 32% |
| triple de esquina | 23% | 38% | 38% | 39% |
| bajo el aro | 22% | 56% | 67% | 65% |
| pintura | 15% | 43% | 45% | 44% |
| media distancia | 5% | 35% | 41% | 39% |

## Golden State Warriors @ Indiana Pacers

Diferencia esperada: Indiana Pacers por 4.5.

Parte de lesiones: Kristaps Porzingis (Out); Stephen Curry (Out); Tyrese Haliburton (Day-To-Day); Moses Moody (Out); Ben Sheppard (Out); Quenton Jackson (Out); Johnny Furphy (Out); Jimmy Butler III (Out); Draymond Green (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| GS | Brandin Podziemski | 20.0 | 17.0 | +2% | 6.6 | -0.4" |
| GS | Yaxel Lendeborg | 20.3 | 17.6 | +1% | 8.1 | +1.2" |
| IND | Aaron Nesmith | 14.8 | 11.9 | +1% | 4.2 | +2.4" |
| IND | Andrew Nembhard | 14.6 | 10.1 | +1% | 2.6 | +1.4" |
| IND | Kelly Oubre Jr. | 14.9 | 14.8 | +1% | 4.5 | +5.4" |
| IND | Pascal Siakam | 21.2 | 21.4 | +1% | 5.2 | +0.6" |
| IND | Ivica Zubac | 14.2 | 13.9 | +2% | 11.6 | +2.8" |
| GS | De'Anthony Melton | 13.7 | 10.3 | +2% | 4.4 | -2.4" |
| GS | Draymond Green | 8.2 | 5.5 | +1% | 4.7 | -1.8" |
| GS | Gui Santos | 15.8 | 10.2 | +1% | 5.5 | -0.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Charles Bassey: menos de 1.5 tapones** | **72%** | 77% | 64% | 0.9 ± 1.0 | 8/10 | 19/23 | - | 1.38 (73%) |
| **Gui Santos: más de 16.5 pts+reb+ast** | **67%** | 77% | 51% | 24.7 ± 7.5 | 5/10 | 9/22 | 5, 10 | 1.83 (55%) |
| **Gui Santos: menos de 1.5 triples** | **65%** | 65% | 66% | 1.3 ± 1.2 | 6/10 | 18/22 | 1, 1 | 1.44 (70%) |
| **Charles Bassey: más de 9.5 puntos** | **65%** | 73% | 53% | 12.4 ± 3.9 | 8/10 | 13/23 | - | 1.80 (56%) |
| **Kelly Oubre Jr.: más de 0.5 robos** ⚠️ suplente | **65%** | 67% | 62% | 1.3 ± 1.2 | 6/10 | 11/23 | 1 | 1.54 (65%) |
| **Andrew Nembhard: más de 0.5 robos** | **64%** | 64% | 65% | 1.0 ± 1.0 | 9/10 | 14/21 | 2 | 1.47 (68%) |
| **Aaron Nesmith: menos de 2.5 triples** | **64%** | 67% | 59% | 2.0 ± 1.7 | 8/10 | 17/22 | 5 | 1.61 (62%) |
| **Brandin Podziemski: más de 21.5 pts+reb** | **63%** | 70% | 51% | 26.6 ± 6.4 | 5/10 | 12/23 | 20, 20 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Charles Bassey (pívots) vs Indiana Pacers

- Minutos esperados: **24.6** (± 3.6); 37 partidos en la base.
- Kristaps Porzingis ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Stephen Curry (12 partidos): 21.8 min vs 14.2 con él; pts -11%/min, ast +9%/min
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, asistencias -0%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Charles Bassey: menos de 1.5 tapones** (72%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra pívots en tapones: -9% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 0.9 tapones?** (línea 1.5; 24.6 minutos esperados)

En corto:

- La pasó en 19 de 23 esta temporada (falló con 2, 2, 3, 2)
- Con 21+ minutos (hoy se esperan 25): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 8 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 3 de 4, con 0.8 de media (últimos 60 partidos)
- El rival es #23 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de tapón (últimos 10): 20.8 tiros de 2 del rival por partido con él en pista; taponó el 3.4%
- El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.9)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
- Minutos: 25 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 24.6 esperados (titular, ±3.6).
- ✅ Forma: 0.4 en sus últimos 5, 0.8 esta temporada (23 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 4.5% de los tiros de 2 del rival en pista × 51.5 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -9% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -9%.
- ✅ Altura: mide 6'10", 2.2 pulgadas menos que los pívots del rival (-1.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Kristaps Porzingis ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Stephen Curry (12 partidos): 21.8 min vs 14.2 con él; pts -11%/min, ast +9%/min.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, asistencias -0%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): tapona el 4.5% de los tiros de 2 del rival en pista × 51.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.0 | 21.9 | 17.5 | 11.0 | - |
| Tapones | 0.4 | 0.7 | 0.8 | 0.8 | - |
| % de los tiros de 2 del rival que tapona | 2.3% | 3.4% | 4.6% | 7.2% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -9%, vs defensa débil +12%; rebotes: vs defensa fuerte +3%, vs defensa media -0%, vs defensa débil -2%; asistencias: vs defensa fuerte +30%, vs defensa media -18%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 54% | 72% | 67% | 67% |
| pintura | 39% | 57% | 45% | 48% |
| media distancia | 4% | 44% | 41% | 42% |
| triple frontal | 2% | 34% | 35% | 35% |
| triple de esquina | 2% | 35% | 38% | 39% |

#### Gui Santos (aleros/ala-pívots) vs Indiana Pacers

- Minutos esperados: **26.1** (± 4.1); 91 partidos en la base.
- Kristaps Porzingis ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Stephen Curry (46 partidos): 25.6 min vs 15.9 con él; pts +24%/min, reb +11%/min, ast +6%/min
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +14%, triples +3%, asistencias +12%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Gui Santos: más de 16.5 pts+reb+ast** (67%). Con 80% de probabilidad: más de 17.5 / menos de 31.5.
- Defensa de Indiana Pacers contra aleros/ala-pívots en pts+reb+ast: +2% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 24.7 pts+reb+ast?** (línea 16.5; 26.1 minutos esperados)

En corto:

- La pasó en 9 de 22 esta temporada (falló con 11, 11, 6, 7)
- Con 22+ minutos (hoy se esperan 26): 4 de 6 en sus últimos 15
- Hoy juega más que de costumbre (26 min frente a 21): con 22+ minutos, esta temporada y la pasada, la pasó 38 de 43 (88%)
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 9 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 10 de 11, con 21.6 de media (últimos 60 partidos)
- El rival es #12 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +2% frente a la media)
- Su zona principal es bajo el aro (33% de sus tiros, 68% de acierto); el rival es #19 de 30 en acierto que deja ahí (67%, liga 67%)
- Su segunda zona es triple frontal (32% de sus tiros, 33% de acierto); el rival es #17 de 30 en acierto que deja ahí (35%, liga 35%)
- El rival es #16 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +1% frente a la media)
- Puntería: en sus últimos 10 metió el 98% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 41% (34% de acierto), penetración 24% (36% de acierto), corte 18% (71% de acierto); en recibe y tira el rival es #12 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 11.6 tiros de campo y 4.9 libres esperados (1.14 puntos por tiro)
- Transición: el rival concede 11.4 puntos por partido al contraataque (#28 de 30, #1 = el que más); él anota 0.5 así por partido (ajuste aplicado -1.1%)
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 26 esperados (titular, ±4)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 26.1 esperados (titular, ±4.1).
- ➖ Forma: 16.8 en sus últimos 5, 13.8 esta temporada (22 partidos), 17.8 la temporada pasada (línea 16.5).
- ➖ Cómo produce puntos: 11.6 tiros de campo (su ritmo 10.9 por 36'; el rival concede +2% de tiros) × 1.14 puntos por tiro [bajo el aro 33% de sus tiros al 68% (rival concede 67%, liga 67%); triple frontal 32% de sus tiros al 33% (rival concede 35%, liga 35%); pintura 20% de sus tiros al 48% (rival concede 48%, liga 45%); triple de esquina 15% de sus tiros al 39% (rival concede 39%, liga 38%)] + 4.9 tiros libres × 75%.
- ➖ Cómo produce rebotes: defensivos 3.5 = captura el 13.0% de los fallos del rival en pista × 46.6 fallos esperados del rival (liga 46.9) × 54% del partido; ofensivos 1.7 = 6.2% de los fallos de su equipo × 47.1.
- ➖ Cómo produce asistencias: asiste el 14.3% de las canastas de sus compañeros en pista × 17.2 canastas de compañeros esperadas (su equipo 42.1 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +2% de puntos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +2%; en su zona principal (aro) el rival concede 67% (liga 67%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 5, 10 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Kristaps Porzingis ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Stephen Curry (46 partidos): 25.6 min vs 15.9 con él; pts +24%/min, reb +11%/min, ast +6%/min.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +14%, triples +3%, asistencias +12%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **15.8** (por componentes 16.9 · por tasa por minuto y defensa rival 15.6): 11.6 tiros de campo (su ritmo 10.9 por 36'; el rival concede +2% de tiros) × 1.14 puntos por tiro [bajo el aro 33% de sus tiros al 68% (rival concede 67%, liga 67%); triple frontal 32% de sus tiros al 33% (rival concede 35%, liga 35%); pintura 20% de sus tiros al 48% (rival concede 48%, liga 45%); triple de esquina 15% de sus tiros al 39% (rival concede 39%, liga 38%)] + 4.9 tiros libres × 75%.
- Rebotes **5.5** (por componentes 5.2 · por tasa por minuto y defensa rival 5.7): defensivos 3.5 = captura el 13.0% de los fallos del rival en pista × 46.6 fallos esperados del rival (liga 46.9) × 54% del partido; ofensivos 1.7 = 6.2% de los fallos de su equipo × 47.1.
- Asistencias **3.4** (por componentes 2.9 · por tasa por minuto y defensa rival 3.4): asiste el 14.3% de las canastas de sus compañeros en pista × 17.2 canastas de compañeros esperadas (su equipo 42.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.6 | 21.3 | 19.8 | 21.1 | 7.5 |
| Puntos | 10.0 | 10.2 | 8.0 | 9.5 | 4.0 |
| Tiros de campo intentados | 6.2 | 6.6 | 5.7 | 7.0 | 2.5 |
| % tiros de campo | 41.9% | 50.0% | 44.8% | 50.5% | 60.0% |
| Triples intentados | 3.8 | 3.2 | 2.5 | 3.3 | 2.0 |
| % triples | 36.8% | 40.6% | 34.5% | 34.9% | 50.0% |
| Tiros libres intentados | 4.2 | 2.9 | 2.8 | 1.8 | 0.0 |
| % tiros libres | 81.0% | 79.3% | 72.6% | 72.1% | - |
| Jugadas que usa por 36 min | 14.7 | 15.7 | 14.8 | 15.9 | 14.4 |
| Rebotes | 3.4 | 3.0 | 3.7 | 4.0 | 3.0 |
| % de los fallos del rival que captura | 12.0% | 8.4% | 12.7% | 14.3% | 20.0% |
| % de los fallos de su equipo que captura | 3.5% | 6.2% | 6.9% | 5.7% | 20.0% |
| Asistencias | 3.4 | 2.3 | 2.0 | 2.4 | 0.5 |
| % de las canastas de compañeros que asiste | 17.0% | 13.8% | 13.4% | 15.5% | 8.6% |
| Pérdidas por jugada | 16.6% | 15.1% | 15.1% | 16.8% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +1%, vs defensa débil +6%; rebotes: vs defensa fuerte -14%, vs defensa media +2%, vs defensa débil +19%; asistencias: vs defensa fuerte -13%, vs defensa media +13%, vs defensa débil +1%; triples: vs defensa fuerte -12%, vs defensa media -13%, vs defensa débil +32%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 68% | 67% | 67% |
| triple frontal | 32% | 33% | 35% | 35% |
| pintura | 20% | 48% | 45% | 48% |
| triple de esquina | 15% | 39% | 38% | 39% |
| media distancia | 1% | 40% | 41% | 42% |

#### Kelly Oubre Jr. (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **29.8** (± 4.7); 85 partidos en la base.
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kelly Oubre Jr.: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra bases/escoltas en robos: +12% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 robos?** (línea 0.5; 29.8 minutos esperados)

En corto:

- La pasó en 11 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 22 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 8 de 8, con 2.2 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.8 balones por partido con él en pista y robó el 15%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- El rival no tiene a Stephen Curry (0.5 robos por partido)
- Minutos: 30 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 29.8 esperados (suplente, ±4.7).
- ✅ Forma: 1.6 en sus últimos 5, 0.9 esta temporada (23 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.3% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +12% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +12%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 13.3% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.2 | 28.3 | 26.1 | 31.9 | 35.0 |
| Robos | 1.6 | 1.2 | 0.9 | 1.2 | 1.0 |
| % de las pérdidas del rival que roba | 16.3% | 15.4% | 12.9% | 12.8% | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +6%, vs defensa débil +5%; rebotes: vs defensa fuerte -10%, vs defensa media +7%, vs defensa débil +8%; asistencias: vs defensa fuerte -16%, vs defensa media +21%, vs defensa débil +10%; triples: vs defensa fuerte -9%, vs defensa media -8%, vs defensa débil +30%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 28% | 67% | 67% | 70% |
| triple frontal | 24% | 30% | 35% | 34% |
| pintura | 22% | 48% | 45% | 47% |
| triple de esquina | 20% | 40% | 38% | 39% |
| media distancia | 4% | 42% | 41% | 43% |

#### Andrew Nembhard (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **32.0** (± 5.0); 78 partidos en la base.
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Andrew Nembhard: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra bases/escoltas en robos: +12% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.0 robos?** (línea 0.5; 32.0 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 11 de 14, con 0.9 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 15%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- El rival no tiene a Stephen Curry (0.5 robos por partido)
- Minutos: 32 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.0 esperados (titular, ±5.0).
- ✅ Forma: 1.2 en sus últimos 5, 0.8 esta temporada (21 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +12% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +12%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 10.7% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.0 | 31.5 | 32.5 | 31.3 | 30.0 |
| Robos | 1.2 | 1.2 | 0.8 | 0.9 | 2.0 |
| % de las pérdidas del rival que roba | 12.8% | 15.2% | 9.4% | 11.9% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -5%, vs defensa débil +10%; rebotes: vs defensa fuerte -2%, vs defensa media +10%, vs defensa débil -4%; asistencias: vs defensa fuerte -10%, vs defensa media +3%, vs defensa débil +8%; triples: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 37% | 35% | 34% |
| pintura | 22% | 45% | 45% | 47% |
| media distancia | 21% | 38% | 41% | 43% |
| bajo el aro | 16% | 61% | 67% | 70% |
| triple de esquina | 4% | 34% | 38% | 39% |

#### Aaron Nesmith (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **32.1** (± 3.0); 67 partidos en la base.
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Aaron Nesmith: menos de 2.5 triples** (64%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Golden State Warriors contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.0 triples?** (línea 2.5; 32.1 minutos esperados)

En corto:

- La pasó en 17 de 22 esta temporada (falló con 6, 3, 4, 3)
- Con 28+ minutos (hoy se esperan 32): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 5 de 10, con 2.0 de media (últimos 60 partidos)
- El rival es #19 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 33% de acierto); el rival es #25 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 46% (33% de acierto), penetración 33% (56% de acierto), creado 18% (23% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.9 triples intentados esperados al 35%
- El rival no tiene a Stephen Curry (5.5 triples por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 32.1 esperados (titular, ±3.0).
- ➖ Forma: 2.6 en sus últimos 5, 1.6 esta temporada (22 partidos), 2.3 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.9 triples intentados (su ritmo 6.6 por 36'; el rival concede +0% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'5", 2.4 pulgadas más que los bases/escoltas del rival (+0.8% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 5 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Stephen Curry (titular); +1.7% en esta estadística.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **2.0** (por componentes 2.1 · por tasa por minuto y defensa rival 2.0): 5.9 triples intentados (su ritmo 6.6 por 36'; el rival concede +0% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 31.2 | 28.7 | 29.6 | 35.0 |
| Triples anotados | 2.6 | 1.6 | 1.6 | 2.3 | 5.0 |
| Triples intentados | 5.8 | 4.9 | 5.3 | 6.2 | 11.0 |
| % triples | 44.8% | 32.7% | 30.8% | 37.9% | 45.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -4%, vs defensa débil +16%; rebotes: vs defensa fuerte -1%, vs defensa media +3%, vs defensa débil -1%; asistencias: vs defensa fuerte -3%, vs defensa media -6%, vs defensa débil +9%; triples: vs defensa fuerte -5%, vs defensa media -5%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 33% | 35% | 34% |
| triple de esquina | 18% | 37% | 38% | 39% |
| bajo el aro | 18% | 59% | 67% | 70% |
| pintura | 18% | 43% | 45% | 47% |
| media distancia | 10% | 38% | 41% | 43% |

## Cleveland Cavaliers @ Orlando Magic

Diferencia esperada: Orlando Magic por 2.5.

Parte de lesiones: Jonathan Isaac (Out); Paolo Banchero (Out); Franz Wagner (Out); Nae'Qwan Tomlin (Out); Izaiyah Nelson (Out); Noah Penda (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| ORL | Desmond Bane | 20.1 | 19.2 | -0% | 4.1 | +1.5" |
| CLE | Donovan Mitchell | 25.2 | 26.6 | -0% | 4.4 | -3.3" |
| CLE | James Harden | 18.4 | 22.5 | -1% | 4.6 | -0.3" |
| ORL | Anthony Black | 16.2 | 11.4 | -1% | 4.2 | +2.5" |
| ORL | Tristan da Silva | 14.9 | 14.5 | +3% | 4.4 | +0.0" |
| CLE | Evan Mobley | 14.7 | 15.1 | -4% | 7.3 | +0.9" |
| ORL | Wendell Carter Jr. | 13.3 | 10.5 | -0% | 7.5 | +0.9" |
| ORL | Jalen Suggs | 14.2 | 11.1 | -0% | 3.9 | +0.5" |
| CLE | Jarrett Allen | 12.7 | 12.4 | -4% | 8.2 | -1.1" |
| CLE | Peyton Watson | 11.9 | 11.4 | -0% | 4.1 | +2.7" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jarrett Allen: más de 0.5 tapones** | **69%** | 73% | 62% | 1.3 ± 1.2 | 8/10 | 18/23 | 3, 0, 2 | 1.49 (67%) |
| **Meleek Thomas: más de 6.5 puntos** ⚠️ suplente | **69%** | 79% | 53% | 10.3 ± 4.0 | 7/10 | 18/21 | - | 1.79 (56%) |
| **Desmond Bane: más de 0.5 robos** | **66%** | 67% | 64% | 1.1 ± 1.1 | 7/10 | 16/23 | 1, 2, 1, 1, 2 | 1.44 (70%) |
| **Evan Mobley: menos de 1.5 tapones** | **64%** | 65% | 64% | 1.3 ± 1.1 | 8/10 | 11/15 | 1, 2, 2, 1 | 1.49 (67%) |
| **Evan Mobley: menos de 1.5 triples** | **64%** | 65% | 64% | 1.1 ± 1.2 | 6/10 | 8/15 | 0, 0, 1, 1 | 1.47 (68%) |
| **Sam Merrill: más de 1.5 asistencias** ⚠️ suplente | **61%** | 63% | 57% | 2.2 ± 1.5 | 7/10 | 14/20 | 5, 1, 2 | 1.65 (61%) |
| **Wendell Carter Jr.: menos de 8.5 rebotes** | **60%** | 63% | 56% | 7.5 ± 2.9 | 5/10 | 11/24 | 7, 5, 11, 7, 5 | 1.69 (59%) |
| **Jarrett Allen: más de 1.5 robos+tapones** | **60%** | 61% | 59% | 2.1 ± 1.5 | 6/10 | 15/23 | 4, 0, 5 | 1.62 (62%) |

### Fichas de los jugadores destacados

#### Jarrett Allen (pívots) vs Orlando Magic

- Minutos esperados: **28.5** (± 3.7); 94 partidos en la base.
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Jarrett Allen: más de 0.5 tapones** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra pívots en tapones: +9% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 tapones?** (línea 0.5; 28.5 minutos esperados)

En corto:

- La pasó en 18 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 16 de 20, con 1.5 de media (últimos 60 partidos)
- El rival es #7 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de tapón (últimos 10): 30.4 tiros de 2 del rival por partido con él en pista; taponó el 3.9%
- El rival es #17 de 30 en tiros de 2 por partido (#1 = el que más; 50.8)
- El 50% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #5 de 30
- El rival no tiene a Franz Wagner (0.7 tapones por partido)
- Minutos: 28 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 28.5 esperados (titular, ±3.7).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (23 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.0% de los tiros de 2 del rival en pista × 50.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +9% de tapones por minuto a pívots (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 0, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Tapones **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): tapona el 4.0% de los tiros de 2 del rival en pista × 50.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 30.1 | 28.0 | 27.4 | 30.0 |
| Tapones | 1.4 | 1.2 | 1.2 | 1.1 | 1.7 |
| % de los tiros de 2 del rival que tapona | 5.1% | 3.9% | 4.2% | 3.5% | 5.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media +17%, vs defensa débil +12%; rebotes: vs defensa fuerte -9%, vs defensa media +4%, vs defensa débil +9%; asistencias: vs defensa fuerte -17%, vs defensa media +4%, vs defensa débil +27%; triples: vs defensa fuerte +37%, vs defensa media -19%, vs defensa débil -24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 74% | 67% | 68% |
| pintura | 33% | 48% | 45% | 44% |
| media distancia | 6% | 45% | 41% | 43% |
| triple frontal | 2% | 38% | 35% | 35% |
| triple de esquina | 1% | 34% | 38% | 39% |

#### Meleek Thomas (bases/escoltas) vs Orlando Magic

- Minutos esperados: **20.1** (± 3.8); 21 partidos en la base.
- Su prop más probable hoy: **Meleek Thomas: más de 6.5 puntos** (69%). Con 80% de probabilidad: más de 6.5 / menos de 13.5.
- Defensa de Orlando Magic contra bases/escoltas en puntos: -0% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 10.3 puntos?** (línea 6.5; 20.1 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 6, 5, 4)
- Con 16+ minutos (hoy se esperan 20): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 8 de 8 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 5 de 6, con 11.8 de media (últimos 60 partidos)
- El rival es #19 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es triple frontal (31% de sus tiros, 40% de acierto); el rival es #19 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (24% de sus tiros, 63% de acierto); el rival es #13 de 30 en acierto que deja ahí (68%, liga 67%)
- El rival es #9 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; +5% frente a la media)
- Puntería: en sus últimos 10 metió el 100% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 38% (36% de acierto), penetración 37% (54% de acierto), creado 18% (62% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.12 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.4 tiros de campo y 0.7 libres esperados (1.15 puntos por tiro)
- Transición: el rival concede 12.7 puntos por partido al contraataque (#21 de 30, #1 = el que más); él anota 1.2 así por partido (ajuste aplicado -1.2%)
- El rival no tiene a Franz Wagner (25.4 puntos por partido)
- Minutos: 20 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 20.1 esperados (suplente, ±3.8).
- ✅ Forma: 10.6 en sus últimos 5, 12.0 esta temporada (21 partidos) (línea 6.5).
- ➖ Cómo produce puntos: 8.4 tiros de campo (su ritmo 15.8 por 36'; el rival concede -3% de tiros) × 1.15 puntos por tiro [triple frontal 31% de sus tiros al 40% (rival concede 35%, liga 35%); bajo el aro 24% de sus tiros al 63% (rival concede 68%, liga 67%); triple de esquina 20% de sus tiros al 42% (rival concede 39%, liga 38%); pintura 16% de sus tiros al 41% (rival concede 44%, liga 45%)] + 0.7 tiros libres × 76%.
- ➖ Defensa: el rival concede -1% de puntos por minuto a bases/escoltas (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'3", 2.3 pulgadas menos que los bases/escoltas del rival (-0.5% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Franz Wagner (titular); +1.7% en esta estadística.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **10.3** (por componentes 10.2 · por tasa por minuto y defensa rival 10.3): 8.4 tiros de campo (su ritmo 15.8 por 36'; el rival concede -3% de tiros) × 1.15 puntos por tiro [triple frontal 31% de sus tiros al 40% (rival concede 35%, liga 35%); bajo el aro 24% de sus tiros al 63% (rival concede 68%, liga 67%); triple de esquina 20% de sus tiros al 42% (rival concede 39%, liga 38%); pintura 16% de sus tiros al 41% (rival concede 44%, liga 45%)] + 0.7 tiros libres × 76%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.8 | 21.3 | 22.4 | - | - |
| Puntos | 10.6 | 10.2 | 12.0 | - | - |
| Tiros de campo intentados | 8.6 | 8.9 | 9.9 | - | - |
| % tiros de campo | 48.8% | 46.1% | 47.6% | - | - |
| Triples intentados | 3.6 | 4.3 | 5.1 | - | - |
| % triples | 50.0% | 39.5% | 43.0% | - | - |
| Tiros libres intentados | 0.4 | 0.5 | 0.5 | - | - |
| % tiros libres | 100.0% | 60.0% | 72.7% | - | - |
| Jugadas que usa por 36 min | 16.9 | 16.9 | 17.9 | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +15%, vs defensa media -16%, vs defensa débil +1%; rebotes: vs defensa fuerte +37%, vs defensa media +7%, vs defensa débil -15%; asistencias: vs defensa fuerte -64%, vs defensa media +60%, vs defensa débil +3%; triples: vs defensa fuerte +3%, vs defensa media -50%, vs defensa débil +41%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 40% | 35% | 35% |
| bajo el aro | 24% | 63% | 67% | 68% |
| triple de esquina | 20% | 42% | 38% | 39% |
| pintura | 16% | 41% | 45% | 44% |
| media distancia | 9% | 47% | 41% | 43% |

#### Desmond Bane (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **33.9** (± 3.1); 114 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias +1%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -15%, asistencias +16%)
- sin Franz Wagner (52 partidos): 34.6 min vs 33.5 con él
- Su prop más probable hoy: **Desmond Bane: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en robos: -3% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.9 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 19 de 21, con 1.6 de media (últimos 60 partidos)
- El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 13%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.1).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (23 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 1, 1, 2 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias +1%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -15%, asistencias +16%).
- ⚠️ sin Franz Wagner (52 partidos): 34.6 min vs 33.5 con él.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 11.6% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 33.0 | 34.3 | 33.9 | 36.6 |
| Robos | 1.2 | 1.3 | 1.1 | 1.1 | 1.4 |
| % de las pérdidas del rival que roba | 12.2% | 12.9% | 10.9% | 11.3% | 15.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -3%, vs defensa débil +11%; rebotes: vs defensa fuerte +14%, vs defensa media -12%, vs defensa débil -10%; asistencias: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +3%; triples: vs defensa fuerte -8%, vs defensa media +1%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 40% | 35% | 36% |
| bajo el aro | 22% | 62% | 67% | 65% |
| pintura | 20% | 43% | 45% | 44% |
| media distancia | 12% | 44% | 41% | 42% |
| triple de esquina | 9% | 45% | 38% | 40% |

#### Evan Mobley (pívots) vs Orlando Magic

- Minutos esperados: **30.8** (± 4.4); 95 partidos en la base.
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Evan Mobley: menos de 1.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra pívots en tapones: +9% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.3 tapones?** (línea 1.5; 30.8 minutos esperados)

En corto:

- La pasó en 11 de 15 esta temporada (falló con 3, 2, 2, 3)
- Con 27+ minutos (hoy se esperan 31): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 6 de 19, con 2.1 de media (últimos 60 partidos)
- El rival es #7 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de tapón (últimos 10): 32.6 tiros de 2 del rival por partido con él en pista; taponó el 3.1%
- El rival es #17 de 30 en tiros de 2 por partido (#1 = el que más; 50.8)
- El 50% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #5 de 30
- El rival no tiene a Franz Wagner (0.7 tapones por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 30.8 esperados (titular, ±4.4).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (15 partidos), 1.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.5% de los tiros de 2 del rival en pista × 50.7 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +9% de tapones por minuto a pívots (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 2, 2, 1 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Tapones **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): tapona el 3.5% de los tiros de 2 del rival en pista × 50.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 30.9 | 32.1 | 32.5 | 33.8 |
| Tapones | 0.8 | 1.0 | 1.1 | 1.7 | 1.5 |
| % de los tiros de 2 del rival que tapona | 2.7% | 3.1% | 3.0% | 4.9% | 4.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +11%; rebotes: vs defensa fuerte -6%, vs defensa media -2%, vs defensa débil +13%; asistencias: vs defensa fuerte -9%, vs defensa media +7%, vs defensa débil +10%; triples: vs defensa fuerte -13%, vs defensa media -13%, vs defensa débil +30%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 75% | 67% | 68% |
| pintura | 24% | 42% | 45% | 44% |
| triple frontal | 24% | 35% | 35% | 35% |
| media distancia | 4% | 45% | 41% | 43% |
| triple de esquina | 4% | 39% | 38% | 39% |

#### Sam Merrill (bases/escoltas) vs Orlando Magic

- Minutos esperados: **25.5** (± 4.1); 87 partidos en la base.
- Su prop más probable hoy: **Sam Merrill: más de 1.5 asistencias** (61%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Orlando Magic contra bases/escoltas en asistencias: -6% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 2.2 asistencias?** (línea 1.5; 25.5 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 1, 0, 1, 0)
- Con 22+ minutos (hoy se esperan 26): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 10 de 21 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 12 de 17, con 1.9 de media (últimos 60 partidos)
- El rival es #24 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Asistencias esperadas: 2.2 por partido si sus compañeros metieran lo normal (tiene 2.0; con él en pista metieron el 90% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.8%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- El rival no tiene a Franz Wagner (6.9 asistencias por partido)
- Minutos: 26 esperados (suplente, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 25.5 esperados (suplente, ±4.1).
- ✅ Forma: 2.4 en sus últimos 5, 2.0 esta temporada (20 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 11.6% de las canastas de sus compañeros en pista × 18.4 canastas de compañeros esperadas (su equipo 40.6 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -6% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 1, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Franz Wagner (titular); +1.5% en esta estadística.

- ⚠️ Alertas: suplente.
- Asistencias **2.2** (por componentes 2.1 · por tasa por minuto y defensa rival 2.0): asiste el 11.6% de las canastas de sus compañeros en pista × 18.4 canastas de compañeros esperadas (su equipo 40.6 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 24.8 | 23.9 | 24.9 | 29.7 |
| Asistencias | 2.4 | 2.0 | 2.0 | 2.1 | 2.7 |
| % de las canastas de compañeros que asiste | 13.1% | 10.7% | 10.7% | 10.6% | 10.9% |
| Pérdidas por jugada | 10.3% | 7.7% | 6.0% | 7.7% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -1%, vs defensa débil +4%; rebotes: vs defensa fuerte -17%, vs defensa media +7%, vs defensa débil +11%; asistencias: vs defensa fuerte -21%, vs defensa media +2%, vs defensa débil +27%; triples: vs defensa fuerte +9%, vs defensa media -14%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 59% | 37% | 35% | 35% |
| triple de esquina | 17% | 44% | 38% | 39% |
| bajo el aro | 12% | 72% | 67% | 68% |
| pintura | 7% | 42% | 45% | 44% |
| media distancia | 5% | 46% | 41% | 43% |

## Dallas Mavericks @ Brooklyn Nets

Diferencia esperada: Dallas Mavericks por 4.5.

Parte de lesiones: Moritz Wagner (Out); P.J. Washington (Out); Day'Ron Sharpe (Day-To-Day); Dereck Lively II (Out); Jett Howard (Out); Tarik Biberovic (Out); Sergio de Larrea (Out); Nolan Traore (Out); Kyrie Irving (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DAL | Cooper Flagg | 29.7 | 28.4 | +2% | 6.8 | -0.9" |
| BKN | Julius Randle | 23.1 | 25.1 | +2% | 6.8 | +0.7" |
| BKN | Trey Murphy III | 18.2 | 18.4 | +2% | 4.9 | -0.3" |
| DAL | Kyrie Irving | 20.1 | 17.7 | +1% | 3.9 | -3.6" |
| BKN | Mikel Brown Jr. | 16.7 | 16.7 | +0% | 2.7 | +1.6" |
| BKN | Noah Clowney | 12.0 | 11.9 | +2% | 4.7 | +1.7" |
| DAL | Daniel Gafford | 12.5 | 12.4 | +2% | 7.7 | +0.1" |
| BKN | Day'Ron Sharpe | 11.2 | 9.0 | +0% | 9.0 | -1.0" |
| DAL | Caleb Martin | 8.8 | 8.4 | +3% | 4.3 | -4.9" |
| DAL | Zaccharie Risacher | 9.9 | 8.7 | +3% | 4.3 | -1.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Day'Ron Sharpe: más de 0.5 tapones** | **69%** | 72% | 64% | 1.3 ± 1.2 | 8/10 | 18/25 | 2, 0, 1, 1 | 1.48 (68%) |
| **Zaccharie Risacher: menos de 1.5 triples** | **67%** | 71% | 61% | 1.1 ± 1.1 | 9/10 | 20/24 | 1, 0, 3, 1, 1 | 1.54 (65%) |
| **Zaccharie Risacher: menos de 1.5 asistencias** | **67%** | 67% | 66% | 1.2 ± 1.1 | 8/10 | 17/24 | 1, 0, 1, 0, 0 | 1.40 (72%) |
| **Caleb Martin: menos de 1.5 triples** | **66%** | 66% | 66% | 1.2 ± 1.1 | 6/10 | 11/17 | 0, 0, 0 | 1.43 (70%) |
| **Trey Murphy III: menos de 1.5 robos** | **63%** | 60% | 64% | 1.5 ± 1.4 | 5/10 | 11/17 | 2, 4, 3, 2 | 1.46 (69%) |
| **Danny Wolf: más de 1.5 asistencias** | **62%** | 63% | 60% | 2.3 ± 1.6 | 6/10 | 12/20 | 2, 2, 1, 1 | 1.56 (64%) |
| **Caleb Martin: más de 2.5 asistencias** | **62%** | 66% | 56% | 3.6 ± 2.1 | 9/10 | 10/17 | 2, 2, 0 | 1.67 (60%) |
| **Noah Clowney: más de 14.5 pts+reb+ast** ⚠️ suplente | **61%** | 68% | 52% | 18.5 ± 6.0 | 5/10 | 9/25 | 2, 27, 17, 19 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Day'Ron Sharpe (pívots) vs Dallas Mavericks

- Minutos esperados: **28.2** (± 3.0); 87 partidos en la base.
- en el parte de lesiones: day-to-day
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Day'Ron Sharpe: más de 0.5 tapones** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Dallas Mavericks contra pívots en tapones: +3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 tapones?** (línea 0.5; 28.2 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 19 (últimos 40 partidos)
- El rival es #14 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de tapón (últimos 10): 26.3 tiros de 2 del rival por partido con él en pista; taponó el 5.3%
- El rival es #5 de 30 en tiros de 2 por partido (#1 = el que más; 55.1)
- El 49% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #7 de 30
- El rival no tiene a P.J. Washington (0.8 tapones por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 28.2 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (25 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.6% de los tiros de 2 del rival en pista × 53.6 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +3% de tapones por minuto a pívots (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 1, 1 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Tapones **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): tapona el 4.6% de los tiros de 2 del rival en pista × 53.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 27.8 | 25.4 | 18.7 | 18.0 |
| Tapones | 1.4 | 1.4 | 1.3 | 0.4 | 1.0 |
| % de los tiros de 2 del rival que tapona | 5.3% | 5.3% | 5.1% | 2.2% | 5.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +14%, vs defensa débil +6%; rebotes: vs defensa fuerte -6%, vs defensa media +7%, vs defensa débil +3%; asistencias: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +9%; triples: vs defensa fuerte +35%, vs defensa media -36%, vs defensa débil -6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 67% | 67% | 67% | 68% |
| pintura | 19% | 47% | 45% | 45% |
| triple frontal | 8% | 34% | 35% | 35% |
| triple de esquina | 5% | 33% | 38% | 36% |
| media distancia | 1% | 37% | 41% | 43% |

#### Zaccharie Risacher (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **23.5** (± 5.0); 94 partidos en la base.
- sin P.J. Washington: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Zaccharie Risacher: menos de 1.5 triples** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.1 triples?** (línea 1.5; 23.5 minutos esperados)

En corto:

- La pasó en 20 de 24 esta temporada (falló con 2, 4, 3, 2)
- Con 20+ minutos (hoy se esperan 24): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 9 de 14, con 1.8 de media (últimos 60 partidos)
- El rival es #22 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Su zona principal es triple frontal (34% de sus tiros, 33% de acierto); el rival es #6 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 40% (34% de acierto), penetración 27% (69% de acierto), corte 15% (78% de acierto); en recibe y tira el rival es #6 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 35%
- Minutos: 24 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 23.5 esperados (titular, ±5.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (24 partidos), 1.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 5.3 por 36'; el rival concede -2% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -4% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado +0%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'8", 1.9 pulgadas menos que los aleros/ala-pívots del rival (-0.7% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 3, 1, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin P.J. Washington: muestra insuficiente (2 partidos sin él).

- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.3 triples intentados (su ritmo 5.3 por 36'; el rival concede -2% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 24.0 | 23.9 | 21.8 | 21.6 |
| Triples anotados | 0.8 | 0.8 | 1.0 | 1.4 | 1.2 |
| Triples intentados | 3.4 | 3.3 | 3.4 | 3.8 | 3.0 |
| % triples | 23.5% | 24.2% | 28.0% | 36.5% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -2%, vs defensa débil +5%; rebotes: vs defensa fuerte -10%, vs defensa media +8%, vs defensa débil +5%; asistencias: vs defensa fuerte -3%, vs defensa media +5%, vs defensa débil -0%; triples: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 66% | 67% | 69% |
| triple frontal | 34% | 33% | 35% | 36% |
| pintura | 13% | 42% | 45% | 46% |
| triple de esquina | 13% | 35% | 38% | 41% |
| media distancia | 6% | 38% | 41% | 39% |

#### Caleb Martin (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **27.1** (± 6.7); 75 partidos en la base.
- sin P.J. Washington (20 partidos): 19.7 min vs 15.3 con él; ast +12%/min
- Su prop más probable hoy: **Caleb Martin: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.2 triples?** (línea 1.5; 27.1 minutos esperados)

En corto:

- La pasó en 11 de 17 esta temporada (falló con 3, 3, 2, 4)
- Con 23+ minutos (hoy se esperan 27): 2 de 5 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 15 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 3 de 4, con 1.0 de media (últimos 60 partidos)
- El rival es #22 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Su zona principal es triple frontal (22% de sus tiros, 40% de acierto); el rival es #6 de 30 en acierto que deja ahí (36%, liga 35%)
- Su segunda zona es triple de esquina (20% de sus tiros, 38% de acierto); el rival es #1 de 30 en acierto que deja ahí (41%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 59% (45% de acierto), penetración 16% (67% de acierto), creado 13% (30% de acierto); en recibe y tira el rival es #6 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.9 triples intentados esperados al 41%
- Minutos: 27 esperados (titular, ±7)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 27.1 esperados (titular, ±6.7).
- ❌ Forma: 1.6 en sus últimos 5, 1.2 esta temporada (17 partidos), 0.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.9 triples intentados (su ritmo 4.5 por 36'; el rival concede -2% de triples en su reparto) × 41% esperado.
- ➖ Defensa: el rival concede -4% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado +1%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'5", 4.9 pulgadas menos que los aleros/ala-pívots del rival (-1.7% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin P.J. Washington (20 partidos): 19.7 min vs 15.3 con él; ast +12%/min.

- ⚠️ Alertas: minutos inestables.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 2.9 triples intentados (su ritmo 4.5 por 36'; el rival concede -2% de triples en su reparto) × 41% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.4 | 24.5 | 22.0 | 14.8 | 17.3 |
| Triples anotados | 1.6 | 1.6 | 1.2 | 0.3 | 0.0 |
| Triples intentados | 4.6 | 3.8 | 2.8 | 1.0 | 0.3 |
| % triples | 34.8% | 42.1% | 43.8% | 35.1% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +14%; rebotes: vs defensa fuerte -1%, vs defensa media +9%, vs defensa débil -18%; asistencias: vs defensa fuerte -20%, vs defensa media +4%, vs defensa débil +16%; triples: vs defensa fuerte -52%, vs defensa media +27%, vs defensa débil +44%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 26% | 69% | 67% | 69% |
| triple frontal | 22% | 40% | 35% | 36% |
| triple de esquina | 20% | 38% | 38% | 41% |
| pintura | 16% | 37% | 45% | 46% |
| media distancia | 15% | 39% | 41% | 39% |

#### Trey Murphy III (aleros/ala-pívots) vs Dallas Mavericks

- Minutos esperados: **33.3** (± 3.0); 83 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- solo 1 partidos con su equipo actual: su rol puede haber cambiado, se da más peso a la línea de la casa
- Su prop más probable hoy: **Trey Murphy III: menos de 1.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Dallas Mavericks contra aleros/ala-pívots en robos: -4% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.5 robos?** (línea 1.5; 33.3 minutos esperados)

En corto:

- La pasó en 11 de 17 esta temporada (falló con 4, 6, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 13 de 21, con 1.5 de media (últimos 60 partidos)
- El rival es #21 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.2 balones por partido con él en pista y robó el 20%
- El rival es #15 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- El rival no tiene a P.J. Washington (0.9 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.3 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.5 esta temporada (17 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.3% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -4% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 4, 3, 2 (0 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ solo 1 partidos con su equipo actual: su rol puede haber cambiado, se da más peso a la línea de la casa.

- ⚠️ Alertas: traspaso reciente, falla en partidos normales (6 de 17 esta temporada).
- Robos **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): roba el 14.3% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 33.0 | 33.0 | 35.5 | 36.0 |
| Robos | 1.4 | 2.0 | 1.5 | 1.5 | 2.8 |
| % de las pérdidas del rival que roba | 12.3% | 19.6% | 14.7% | 14.2% | 22.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -0%, vs defensa débil +1%; rebotes: vs defensa fuerte -5%, vs defensa media +2%, vs defensa débil +7%; asistencias: vs defensa fuerte -4%, vs defensa media +0%, vs defensa débil +5%; triples: vs defensa fuerte -7%, vs defensa media -8%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 49% | 37% | 35% | 35% |
| bajo el aro | 25% | 73% | 67% | 68% |
| pintura | 16% | 40% | 45% | 45% |
| triple de esquina | 5% | 42% | 38% | 36% |
| media distancia | 5% | 38% | 41% | 43% |

#### Danny Wolf (aleros/ala-pívots) vs Dallas Mavericks

- Minutos esperados: **25.0** (± 6.5); 77 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Danny Wolf: más de 1.5 asistencias** (62%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Dallas Mavericks contra aleros/ala-pívots en asistencias: +3% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 2.3 asistencias?** (línea 1.5; 25.0 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 0, 1, 1, 1)
- Con 21+ minutos (hoy se esperan 25): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 13 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 6 de 10, con 1.6 de media (últimos 60 partidos)
- El rival es #12 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Asistencias esperadas: 2.4 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.9%
- Oportunidades: asiste el 13% de las canastas de sus compañeros con él en pista
- El rival no tiene a P.J. Washington (1.3 asistencias por partido)
- Minutos: 25 esperados (titular, ±7)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 25.0 esperados (titular, ±6.5).
- ✅ Forma: 2.8 en sus últimos 5, 2.2 esta temporada (20 partidos), 2.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 13.1% de las canastas de sus compañeros en pista × 17.0 canastas de compañeros esperadas (su equipo 39.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +3% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 2, 1, 1 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin P.J. Washington (titular); +1.5% en esta estadística.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Asistencias **2.3** (por componentes 2.2 · por tasa por minuto y defensa rival 2.4): asiste el 13.1% de las canastas de sus compañeros en pista × 17.0 canastas de compañeros esperadas (su equipo 39.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 24.8 | 23.9 | 20.9 | 24.0 |
| Asistencias | 2.8 | 2.5 | 2.2 | 2.2 | 1.5 |
| % de las canastas de compañeros que asiste | 15.1% | 13.9% | 12.6% | 15.3% | 9.0% |
| Pérdidas por jugada | 19.2% | 19.7% | 18.1% | 13.0% | 15.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +6%, vs defensa débil +7%; rebotes: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +6%; asistencias: vs defensa fuerte +2%, vs defensa media -34%, vs defensa débil +23%; triples: vs defensa fuerte +10%, vs defensa media +8%, vs defensa débil -17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 37% | 35% | 35% |
| bajo el aro | 30% | 55% | 67% | 68% |
| triple de esquina | 17% | 44% | 38% | 36% |
| pintura | 14% | 38% | 45% | 45% |
| media distancia | 2% | 35% | 41% | 43% |

## San Antonio Spurs @ Toronto Raptors

Diferencia esperada: Toronto Raptors por 4.5.

Parte de lesiones: Luke Kornet (Out); De'Aaron Fox (Out); Keldon Johnson (Out); Trayce Jackson-Davis (Out); Jamison Battle (Day-To-Day); Dylan Harper (Day-To-Day); Collin Murray-Boyles (Day-To-Day); Jayden Quaintance (Out); Victor Wembanyama (Day-To-Day); Tobias Harris (Out); Kawhi Leonard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SA | Stephon Castle | 20.7 | 20.7 | +1% | 5.8 | +3.5" |
| SA | Victor Wembanyama | 33.4 | 38.3 | -3% | 14.1 | +8.4" |
| SA | Devin Vassell | 14.0 | 12.9 | +1% | 4.1 | +2.5" |
| TOR | Scottie Barnes | 26.0 | 32.8 | -5% | 6.8 | -1.5" |
| TOR | Immanuel Quickley | 16.5 | 16.5 | -3% | 4.2 | -2.4" |
| TOR | RJ Barrett | 18.7 | 20.6 | -5% | 5.6 | -3.5" |
| SA | Julian Champagnie | 9.2 | 8.4 | -3% | 5.0 | -0.6" |
| TOR | Ja'Kobe Walter | 11.7 | 9.4 | -3% | 4.0 | -0.4" |
| TOR | Jakob Poeltl | 12.3 | 12.7 | -4% | 8.4 | +0.1" |
| SA | Dylan Harper | 15.9 | 19.1 | +1% | 4.8 | +2.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| RJ Barrett | **más de 22.5 pts+reb+ast** | **75%** | 1.33 | 28.4 | 10/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Scottie Barnes: menos de 1.5 tapones** | **69%** | 72% | 65% | 1.0 ± 1.1 | 6/10 | 12/19 | 1, 1 | 1.44 (70%) |
| **Stephon Castle: más de 0.5 robos** | **68%** | 70% | 65% | 1.5 ± 1.3 | 6/10 | 15/27 | 1, 2 | 1.44 (70%) |
| **Ja'Kobe Walter: menos de 1.5 robos** | **68%** | 72% | 62% | 1.0 ± 1.0 | 8/10 | 17/25 | 1, 1, 0 | 1.50 (67%) |
| **Devin Vassell: menos de 3.5 asistencias** | **67%** | 73% | 58% | 2.4 ± 1.9 | 8/10 | 19/26 | 3, 2, 5 | 1.62 (62%) |
| **Julian Champagnie: menos de 2.5 triples** ⚠️ suplente | **64%** | 67% | 60% | 2.0 ± 1.8 | 9/10 | 17/28 | 0, 3 | 1.58 (63%) |
| **Jakob Poeltl: más de 0.5 robos** | **63%** | 65% | 61% | 1.0 ± 1.0 | 7/10 | 16/23 | 0, 1, 0 | 1.56 (64%) |
| **Devin Vassell: más de 1.5 triples** | **63%** | 69% | 55% | 2.5 ± 1.6 | 8/10 | 15/26 | 2, 5, 2 | 1.71 (58%) |
| **Stephon Castle: más de 1.5 triples** | **63%** | 68% | 55% | 2.3 ± 1.5 | 9/10 | 20/27 | 2, 1 | 1.71 (59%) |

### Fichas de los jugadores destacados

#### Scottie Barnes (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **36.9** (± 3.0); 109 partidos en la base.
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Scottie Barnes: menos de 1.5 tapones** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en tapones: -21% respecto a la media; ajuste por su historial contra defensas similares: -10%.

**¿Por qué 1.0 tapones?** (línea 1.5; 36.9 minutos esperados)

En corto:

- La pasó en 12 de 19 esta temporada (falló con 3, 3, 4, 2)
- Con 33+ minutos (hoy se esperan 37): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 15 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 33+ minutos: 11 de 15, con 1.2 de media (últimos 60 partidos)
- El rival es #30 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -21% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 36.3 tiros de 2 del rival por partido con él en pista; taponó el 4.1%
- El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
- El rival no tiene a De'Aaron Fox (0.3 tapones por partido), Tobias Harris (0.4 tapones por partido)
- Minutos: 37 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 36.9 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.3% de los tiros de 2 del rival en pista × 49.1 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -21% de tapones por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -21%.
- ✅ Altura: mide 6'8", 1.5 pulgadas menos que los aleros/ala-pívots del rival (-1.1% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.0** (por componentes 1.3 · por tasa por minuto y defensa rival 0.9): tapona el 3.3% de los tiros de 2 del rival en pista × 49.1 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.2 | 36.9 | 35.4 | 33.1 | 30.5 |
| Tapones | 1.0 | 1.5 | 1.2 | 1.4 | 1.0 |
| % de los tiros de 2 del rival que tapona | 2.9% | 4.1% | 3.4% | 4.1% | 3.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +7%, vs defensa débil +3%; rebotes: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +5%; asistencias: vs defensa fuerte -10%, vs defensa media +3%, vs defensa débil +7%; triples: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 71% | 67% | 62% |
| pintura | 29% | 48% | 45% | 42% |
| media distancia | 24% | 45% | 41% | 41% |
| triple frontal | 13% | 31% | 35% | 35% |
| triple de esquina | 4% | 33% | 38% | 35% |

#### Stephon Castle (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **38.2** (± 3.0); 119 partidos en la base.
- sin De'Aaron Fox (17 partidos): 34.9 min vs 30.3 con él; reb -6%/min
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Stephon Castle: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.5 robos?** (línea 0.5; 38.2 minutos esperados)

En corto:

- La pasó en 15 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 34+ minutos (hoy se esperan 38): 5 de 7 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 16 de 23 (70%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 34+ minutos: 6 de 9, con 0.7 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 10%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.8 por partido)
- Minutos: 38 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 38.2 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (27 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 11.6 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -7% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin De'Aaron Fox (17 partidos): 34.9 min vs 30.3 con él; reb -6%/min.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): roba el 11.7% de las pérdidas del rival en pista × 11.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.6 | 35.2 | 31.6 | 30.8 | 29.5 |
| Robos | 1.4 | 1.0 | 1.1 | 1.1 | 1.5 |
| % de las pérdidas del rival que roba | 14.9% | 9.9% | 11.6% | 12.8% | 17.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +12%, vs defensa débil +1%; rebotes: vs defensa fuerte -11%, vs defensa media +2%, vs defensa débil +15%; asistencias: vs defensa fuerte -12%, vs defensa media +17%, vs defensa débil +7%; triples: vs defensa fuerte -17%, vs defensa media +13%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 64% | 67% | 68% |
| triple frontal | 28% | 36% | 35% | 35% |
| pintura | 26% | 40% | 45% | 43% |
| media distancia | 9% | 39% | 41% | 40% |
| triple de esquina | 9% | 36% | 38% | 38% |

#### Ja'Kobe Walter (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **31.3** (± 4.7); 104 partidos en la base.
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ja'Kobe Walter: menos de 1.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra bases/escoltas en robos: -11% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.0 robos?** (línea 1.5; 31.3 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 2, 2, 3, 2)
- Con 27+ minutos (hoy se esperan 31): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 5 de 9, con 1.1 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- El rival no tiene a De'Aaron Fox (0.3 robos por partido), Tobias Harris (1.5 robos por partido)
- Minutos: 31 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±4.7).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (25 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.9% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -11% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 11.9% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 31.2 | 31.3 | 21.5 | 16.3 |
| Robos | 1.0 | 0.9 | 1.2 | 1.1 | 0.7 |
| % de las pérdidas del rival que roba | 10.6% | 9.2% | 11.6% | 14.7% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +21%, vs defensa débil -9%; rebotes: vs defensa fuerte -13%, vs defensa media -0%, vs defensa débil +16%; asistencias: vs defensa fuerte -17%, vs defensa media -18%, vs defensa débil +37%; triples: vs defensa fuerte -6%, vs defensa media +19%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 34% | 35% | 35% |
| triple de esquina | 27% | 40% | 38% | 35% |
| bajo el aro | 18% | 65% | 67% | 62% |
| pintura | 11% | 35% | 45% | 42% |
| media distancia | 3% | 42% | 41% | 41% |

#### Devin Vassell (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **36.9** (± 3.4); 117 partidos en la base.
- sin De'Aaron Fox (17 partidos): 35.5 min vs 31.0 con él; reb -7%/min, ast -22%/min
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Devin Vassell: menos de 3.5 asistencias** (67%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Toronto Raptors contra bases/escoltas en asistencias: -7% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 2.4 asistencias?** (línea 3.5; 36.9 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 5, 9, 4, 4)
- Con 33+ minutos (hoy se esperan 37): 5 de 8 en sus últimos 15
- Hoy juega más que de costumbre (37 min frente a 34): con 33+ minutos, esta temporada y la pasada, la pasó 30 de 39 (77%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 18 de 23 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 33+ minutos: 19 de 23, con 2.6 de media (últimos 60 partidos)
- El rival es #26 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 3.0; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.5%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- Minutos: 37 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 36.9 esperados (titular, ±3.4).
- ✅ Forma: 2.2 en sus últimos 5, 2.9 esta temporada (26 partidos), 2.6 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 12.4% de las canastas de sus compañeros en pista × 26.1 canastas de compañeros esperadas (su equipo 40.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -7% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2, 5 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin De'Aaron Fox (17 partidos): 35.5 min vs 31.0 con él; reb -7%/min, ast -22%/min.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Asistencias **2.4** (por componentes 2.5 · por tasa por minuto y defensa rival 2.4): asiste el 12.4% de las canastas de sus compañeros en pista × 26.1 canastas de compañeros esperadas (su equipo 40.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.6 | 33.7 | 31.7 | 31.6 | 31.3 |
| Asistencias | 2.2 | 3.0 | 2.9 | 2.5 | 3.3 |
| % de las canastas de compañeros que asiste | 9.1% | 12.2% | 12.2% | 10.4% | 15.3% |
| Pérdidas por jugada | 9.9% | 7.5% | 7.2% | 7.0% | 12.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -7%, vs defensa débil +7%; rebotes: vs defensa fuerte +3%, vs defensa media -7%, vs defensa débil +7%; asistencias: vs defensa fuerte -10%, vs defensa media -2%, vs defensa débil +18%; triples: vs defensa fuerte -1%, vs defensa media -14%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 38% | 35% | 35% |
| media distancia | 19% | 43% | 41% | 40% |
| triple de esquina | 18% | 36% | 38% | 38% |
| pintura | 12% | 45% | 45% | 43% |
| bajo el aro | 12% | 65% | 67% | 68% |

#### Julian Champagnie (aleros/ala-pívots) vs Toronto Raptors

- Minutos esperados: **31.8** (± 3.5); 120 partidos en la base.
- sin De'Aaron Fox (9 partidos): 31.7 min vs 28.1 con él; pts -15%/min, reb -5%/min, ast -15%/min
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Julian Champagnie: menos de 2.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Toronto Raptors contra aleros/ala-pívots en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.0 triples?** (línea 2.5; 31.8 minutos esperados)

En corto:

- La pasó en 17 de 28 esta temporada (falló con 7, 6, 3, 4)
- Con 28+ minutos (hoy se esperan 32): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 5 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 10 de 14, con 2.0 de media (últimos 60 partidos)
- El rival es #29 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -12% frente a la media)
- Su zona principal es triple frontal (51% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (27% de sus tiros, 43% de acierto); el rival es #14 de 30 en acierto que deja ahí (38%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 68% (36% de acierto), penetración 14% (53% de acierto), creado 11% (21% de acierto); en recibe y tira el rival es #7 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.4 triples intentados esperados al 38%
- Minutos: 32 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 31.8 esperados (suplente, ±3.5).
- ✅ Forma: 1.2 en sus últimos 5, 2.5 esta temporada (28 partidos), 2.3 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.4 triples intentados (su ritmo 8.1 por 36'; el rival concede -1% de triples en su reparto) × 38% esperado.
- ✅ Defensa: el rival concede -12% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin De'Aaron Fox (9 partidos): 31.7 min vs 28.1 con él; pts -15%/min, reb -5%/min, ast -15%/min.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: suplente.
- Triples **2.0** (por componentes 2.0 · por tasa por minuto y defensa rival 1.9): 5.4 triples intentados (su ritmo 8.1 por 36'; el rival concede -1% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 30.6 | 27.9 | 28.5 | 28.0 |
| Triples anotados | 1.2 | 1.7 | 2.5 | 2.5 | 1.5 |
| Triples intentados | 5.8 | 6.1 | 6.7 | 6.4 | 6.0 |
| % triples | 20.7% | 27.9% | 37.2% | 38.4% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -8%, vs defensa débil +25%; rebotes: vs defensa fuerte -8%, vs defensa media +4%, vs defensa débil +1%; asistencias: vs defensa fuerte -9%, vs defensa media +19%, vs defensa débil +4%; triples: vs defensa fuerte +4%, vs defensa media -6%, vs defensa débil +0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 51% | 35% | 35% | 35% |
| triple de esquina | 27% | 43% | 38% | 38% |
| bajo el aro | 14% | 74% | 67% | 68% |
| pintura | 7% | 38% | 45% | 43% |
| media distancia | 2% | 40% | 41% | 40% |

## Utah Jazz @ Chicago Bulls

Diferencia esperada: Utah Jazz por 1.5.

Parte de lesiones: Josh Green (Out); Darryn Peterson (Out); Leonard Miller (Out); Caleb Wilson (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| UTAH | Keyonte George | 21.8 | 20.8 | +0% | 4.1 | -0.4" |
| UTAH | Ace Bailey | 15.7 | 16.1 | +0% | 5.5 | +4.6" |
| UTAH | Lauri Markkanen | 20.7 | 17.8 | +4% | 6.5 | +5.8" |
| CHI | Norman Powell | 23.9 | 21.1 | +7% | 3.2 | -1.6" |
| CHI | Josh Giddey | 13.7 | 11.8 | +7% | 6.9 | +1.4" |
| CHI | Matas Buzelis | 18.0 | 17.2 | +2% | 5.3 | -0.7" |
| CHI | Isaac Okoro | 9.8 | 8.4 | +2% | 3.4 | -4.7" |
| UTAH | Brice Sensabaugh | 16.7 | 14.3 | +4% | 4.6 | -1.2" |
| CHI | Jalen Smith | 13.6 | 12.3 | +3% | 7.4 | -0.7" |
| UTAH | Svi Mykhailiuk | 10.4 | 11.6 | +1% | 3.0 | +2.6" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Ace Bailey: más de 0.5 robos** | **68%** | 71% | 65% | 1.3 ± 1.3 | 9/10 | 15/27 | 0, 0 | 1.47 (68%) |
| **Jusuf Nurkic: más de 0.5 robos** | **66%** | 69% | 63% | 1.1 ± 1.0 | 8/10 | 7/8 | 3 | 1.50 (67%) |
| **Keyonte George: más de 0.5 robos** | **65%** | 65% | 64% | 1.2 ± 1.2 | 6/10 | 14/26 | 1, 4 | 1.44 (69%) |
| **Brice Sensabaugh: más de 15.5 pts+reb+ast** ⚠️ suplente | **65%** | 73% | 52% | 23.7 ± 9.9 | 6/10 | 12/27 | 50, 23 | 1.80 (56%) |
| **Jalen Smith: más de 1.5 asistencias** | **64%** | 69% | 57% | 2.5 ± 1.6 | 7/10 | 13/22 | 1, 3 | 1.65 (61%) |
| **Brice Sensabaugh: más de 12.5 pts+ast** ⚠️ suplente | **64%** | 73% | 51% | 19.1 ± 8.5 | 7/10 | 13/27 | 45, 17 | 1.85 (54%) |
| **Tre Jones: más de 0.5 robos** ⚠️ suplente | **63%** | 65% | 61% | 1.1 ± 1.2 | 7/10 | 16/25 | 4 | 1.56 (64%) |
| **Isaac Okoro: menos de 1.5 triples** | **63%** | 65% | 60% | 1.2 ± 1.2 | 7/10 | 19/25 | 1, 1 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Ace Bailey (bases/escoltas) vs Chicago Bulls

- Minutos esperados: **30.8** (± 6.6); 99 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (0 partidos sin él)
- Su prop más probable hoy: **Ace Bailey: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra bases/escoltas en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +10%.

**¿Por qué 1.3 robos?** (línea 0.5; 30.8 minutos esperados)

En corto:

- La pasó en 15 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 11 de 17, con 1.4 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 17%
- El rival es #6 de 30 en balones que pierde (#1 = el que más; 14.9 por partido)
- Minutos: 31 esperados (titular, ±7)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 30.8 esperados (titular, ±6.6).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (27 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.8% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +14%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (0 partidos sin él).

- ⚠️ Alertas: minutos inestables.
- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 12.8% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 31.5 | 30.6 | 27.6 | 20.5 |
| Robos | 1.4 | 1.6 | 1.1 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 13.2% | 17.2% | 12.4% | 10.7% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +3%, vs defensa débil +3%; rebotes: vs defensa fuerte +2%, vs defensa media -8%, vs defensa débil +7%; asistencias: vs defensa fuerte +7%, vs defensa media -5%, vs defensa débil -5%; triples: vs defensa fuerte +7%, vs defensa media -10%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 34% | 35% | 36% |
| bajo el aro | 19% | 68% | 67% | 66% |
| media distancia | 18% | 40% | 41% | 41% |
| pintura | 17% | 57% | 45% | 43% |
| triple de esquina | 15% | 32% | 38% | 38% |

#### Jusuf Nurkic (pívots) vs Chicago Bulls

- Minutos esperados: **21.6** (± 3.0); 49 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (0 partidos sin él)
- cambio de rol esta temporada (por minuto): ast +98%; se da más peso a la línea de la casa
- Su prop más probable hoy: **Jusuf Nurkic: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra pívots en robos: -4% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.1 robos?** (línea 0.5; 21.6 minutos esperados)

En corto:

- La pasó en 7 de 8 esta temporada; los fallos, en partidos raros (5 faltas)
- Contra las ~10 mejores defensas en robos a pívots: 9 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 18+ minutos: 7 de 7, con 1.6 de media (últimos 60 partidos)
- El rival es #19 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.4 balones por partido con él en pista y robó el 17%
- El rival es #6 de 30 en balones que pierde (#1 = el que más; 14.9 por partido)
- Minutos: 22 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 21.6 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 1.2 esta temporada (8 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 17.3% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -4% de robos por minuto a pívots (defensa media); ajuste aplicado -4%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (0 partidos sin él).
- ⚠️ cambio de rol esta temporada (por minuto): ast +98%; se da más peso a la línea de la casa.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 17.3% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.8 | 21.9 | 21.0 | 26.4 | 38.0 |
| Robos | 1.6 | 1.1 | 1.2 | 1.3 | 3.0 |
| % de las pérdidas del rival que roba | 22.2% | 17.2% | 19.6% | 20.0% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +14%, vs defensa débil -7%; rebotes: vs defensa fuerte -3%, vs defensa media -9%, vs defensa débil +18%; asistencias: vs defensa fuerte -24%, vs defensa media +24%, vs defensa débil +11%; triples: vs defensa fuerte -44%, vs defensa media +14%, vs defensa débil +39%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 40% | 52% | 45% | 43% |
| bajo el aro | 35% | 63% | 67% | 66% |
| triple frontal | 21% | 36% | 35% | 36% |
| media distancia | 3% | 38% | 41% | 41% |
| triple de esquina | 1% | 38% | 38% | 38% |

#### Keyonte George (bases/escoltas) vs Chicago Bulls

- Minutos esperados: **36.2** (± 3.2); 80 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (0 partidos sin él)
- Su prop más probable hoy: **Keyonte George: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra bases/escoltas en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.2 robos?** (línea 0.5; 36.2 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 11 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 12%
- El rival es #6 de 30 en balones que pierde (#1 = el que más; 14.9 por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 36.2 esperados (titular, ±3.2).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (26 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.9% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +14%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 4 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (0 partidos sin él).

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 10.9% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.4 | 35.8 | 34.4 | 33.1 | 39.0 |
| Robos | 0.6 | 1.2 | 0.9 | 1.1 | 2.5 |
| % de las pérdidas del rival que roba | 5.3% | 11.7% | 10.1% | 12.9% | 27.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -1%, vs defensa débil +1%; rebotes: vs defensa fuerte -12%, vs defensa media +7%, vs defensa débil +5%; asistencias: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +11%; triples: vs defensa fuerte -8%, vs defensa media +11%, vs defensa débil -11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 36% | 35% | 36% |
| pintura | 29% | 49% | 45% | 43% |
| media distancia | 15% | 42% | 41% | 41% |
| bajo el aro | 13% | 69% | 67% | 66% |
| triple de esquina | 6% | 37% | 38% | 38% |

#### Brice Sensabaugh (aleros/ala-pívots) vs Chicago Bulls

- Minutos esperados: **26.3** (± 5.1); 101 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (0 partidos sin él)
- Su prop más probable hoy: **Brice Sensabaugh: más de 15.5 pts+reb+ast** (65%). Con 80% de probabilidad: más de 14.5 / menos de 31.5.
- Defensa de Chicago Bulls contra aleros/ala-pívots en pts+reb+ast: +5% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 23.7 pts+reb+ast?** (línea 15.5; 26.3 minutos esperados)

En corto:

- La pasó en 12 de 27 esta temporada (falló con 12, 15, 11, 15)
- Con 22+ minutos (hoy se esperan 26): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 13 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 10 de 11, con 25.5 de media (últimos 60 partidos)
- El rival es #1 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 36% de acierto); el rival es #8 de 30 en acierto que deja ahí (36%, liga 35%)
- Su segunda zona es pintura (26% de sus tiros, 50% de acierto); el rival es #22 de 30 en acierto que deja ahí (43%, liga 45%)
- El rival es #6 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +5% frente a la media)
- Puntería: en sus últimos 10 metió el 114% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 46% (46% de acierto), penetración 25% (61% de acierto), creado 24% (43% de acierto); en recibe y tira el rival es #15 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 12.6 tiros de campo y 2.0 libres esperados (1.11 puntos por tiro)
- Transición: el rival concede 16.8 puntos por partido al contraataque (#2 de 30, #1 = el que más); él anota 2.3 así por partido (ajuste aplicado +3.5%)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 26.3 esperados (suplente, ±5.1).
- ✅ Forma: 22.6 en sus últimos 5, 17.6 esta temporada (27 partidos), 21.8 la temporada pasada (línea 15.5).
- ➖ Cómo produce puntos: 12.6 tiros de campo (su ritmo 16.9 por 36'; el rival concede +5% de tiros) × 1.11 puntos por tiro [triple frontal 40% de sus tiros al 36% (rival concede 36%, liga 35%); pintura 26% de sus tiros al 50% (rival concede 43%, liga 45%); bajo el aro 12% de sus tiros al 69% (rival concede 66%, liga 67%); triple de esquina 12% de sus tiros al 46% (rival concede 38%, liga 38%)] + 2.0 tiros libres × 78%.
- ➖ Cómo produce rebotes: defensivos 3.6 = captura el 13.9% de los fallos del rival en pista × 47.6 fallos esperados del rival (liga 46.9) × 55% del partido; ofensivos 0.9 = 3.3% de los fallos de su equipo × 48.5.
- ➖ Cómo produce asistencias: asiste el 11.5% de las canastas de sus compañeros en pista × 18.5 canastas de compañeros esperadas (su equipo 44.1 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +9% de puntos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 50, 23 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (0 partidos sin él).

- ⚠️ Alertas: suplente.
- Puntos **16.7** (por componentes 15.6 · por tasa por minuto y defensa rival 16.8): 12.6 tiros de campo (su ritmo 16.9 por 36'; el rival concede +5% de tiros) × 1.11 puntos por tiro [triple frontal 40% de sus tiros al 36% (rival concede 36%, liga 35%); pintura 26% de sus tiros al 50% (rival concede 43%, liga 45%); bajo el aro 12% de sus tiros al 69% (rival concede 66%, liga 67%); triple de esquina 12% de sus tiros al 46% (rival concede 38%, liga 38%)] + 2.0 tiros libres × 78%.
- Rebotes **4.6** (por componentes 4.5 · por tasa por minuto y defensa rival 4.6): defensivos 3.6 = captura el 13.9% de los fallos del rival en pista × 47.6 fallos esperados del rival (liga 46.9) × 55% del partido; ofensivos 0.9 = 3.3% de los fallos de su equipo × 48.5.
- Asistencias **2.4** (por componentes 2.1 · por tasa por minuto y defensa rival 2.4): asiste el 11.5% de las canastas de sus compañeros en pista × 18.5 canastas de compañeros esperadas (su equipo 44.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.6 | 25.2 | 20.9 | 23.8 | 31.0 |
| Puntos | 17.0 | 14.3 | 12.1 | 15.1 | 29.5 |
| Tiros de campo intentados | 12.6 | 11.1 | 9.5 | 11.6 | 15.5 |
| % tiros de campo | 49.2% | 48.6% | 47.5% | 46.0% | 64.5% |
| Triples intentados | 6.8 | 6.0 | 5.0 | 6.0 | 8.5 |
| % triples | 44.1% | 41.7% | 42.2% | 36.7% | 52.9% |
| Tiros libres intentados | 2.2 | 1.3 | 1.2 | 2.7 | 5.0 |
| % tiros libres | 72.7% | 76.9% | 78.8% | 82.6% | 100.0% |
| Jugadas que usa por 36 min | 19.8 | 18.7 | 20.0 | 21.8 | 21.7 |
| Rebotes | 4.4 | 3.8 | 3.7 | 3.1 | 5.5 |
| % de los fallos del rival que captura | 13.3% | 12.4% | 15.0% | 10.3% | 10.5% |
| % de los fallos de su equipo que captura | 3.2% | 2.9% | 3.3% | 3.2% | 9.6% |
| Asistencias | 1.2 | 2.1 | 1.7 | 1.9 | 1.5 |
| % de las canastas de compañeros que asiste | 5.6% | 11.1% | 11.5% | 10.7% | 6.8% |
| Pérdidas por jugada | 10.5% | 10.7% | 13.1% | 11.6% | 5.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +9%; rebotes: vs defensa fuerte +3%, vs defensa media -2%, vs defensa débil -2%; asistencias: vs defensa fuerte -13%, vs defensa media +15%, vs defensa débil +3%; triples: vs defensa fuerte -7%, vs defensa media +0%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 36% | 35% | 36% |
| pintura | 26% | 50% | 45% | 43% |
| bajo el aro | 12% | 69% | 67% | 66% |
| triple de esquina | 12% | 46% | 38% | 38% |
| media distancia | 10% | 47% | 41% | 41% |

#### Jalen Smith (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **25.8** (± 4.1); 75 partidos en la base.
- sin Caleb Wilson, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +3%, asistencias +4%)
- Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jalen Smith: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en asistencias: +6% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 25.8 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 1, 1, 1, 0)
- Con 22+ minutos (hoy se esperan 26): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 6 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 7 de 13, con 2.3 de media (últimos 60 partidos)
- El rival es #6 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +6% frente a la media)
- Asistencias esperadas: 2.7 por partido si sus compañeros metieran lo normal (tiene 2.8; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.5%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- El rival no tiene a Darryn Peterson (3.9 asistencias por partido)
- Su equipo no tiene a Caleb Wilson: más tiros y balón para él
- Minutos: 26 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 25.8 esperados (titular, ±4.1).
- ✅ Forma: 2.6 en sus últimos 5, 2.4 esta temporada (22 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 11.8% de las canastas de sus compañeros en pista × 18.1 canastas de compañeros esperadas (su equipo 43.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +6% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +6%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Darryn Peterson (titular); +1.5% en esta estadística.
- ⚠️ sin Caleb Wilson, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +3%, asistencias +4%).
- ⚠️ Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.5** (por componentes 2.2 · por tasa por minuto y defensa rival 2.6): asiste el 11.8% de las canastas de sus compañeros en pista × 18.1 canastas de compañeros esperadas (su equipo 43.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 26.2 | 25.5 | 20.6 | 17.0 |
| Asistencias | 2.6 | 2.8 | 2.4 | 1.2 | 2.0 |
| % de las canastas de compañeros que asiste | 14.2% | 13.9% | 12.7% | 7.3% | 13.7% |
| Pérdidas por jugada | 20.2% | 16.4% | 12.0% | 10.6% | 10.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -4%, vs defensa débil -1%; rebotes: vs defensa fuerte -0%, vs defensa media -3%, vs defensa débil +4%; asistencias: vs defensa fuerte -26%, vs defensa media +23%, vs defensa débil +15%; triples: vs defensa fuerte -9%, vs defensa media -6%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 36% | 35% | 36% |
| bajo el aro | 34% | 72% | 67% | 71% |
| triple de esquina | 14% | 40% | 38% | 36% |
| pintura | 8% | 42% | 45% | 48% |
| media distancia | 3% | 38% | 41% | 42% |

## Miami Heat @ Memphis Grizzlies

Diferencia esperada: Miami Heat por 1.5.

Parte de lesiones: Ty Jerome (Out); Lawson Lovering (Day-To-Day); Nikola Jovic (Day-To-Day); Cameron Boozer (Out); GG Jackson (Out); Karim Lopez (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIA | Davion Mitchell | 14.5 | 13.5 | +2% | 2.7 | -3.0" |
| MIA | Bam Adebayo | 18.5 | 19.7 | -0% | 9.2 | -2.6" |
| MIA | Giannis Antetokounmpo | 26.2 | 26.5 | -0% | 12.3 | +3.9" |
| MEM | Cedric Coward | 19.7 | 19.9 | +1% | 8.7 | -3.6" |
| MEM | Cam Spencer | 17.1 | 16.9 | +3% | 4.1 | +0.1" |
| MEM | Kris Murray | 7.4 | 7.4 | +0% | 4.9 | -0.6" |
| MIA | Pelle Larsson | 10.6 | 10.0 | +2% | 3.0 | +2.0" |
| MIA | Klay Thompson | 13.7 | 13.1 | +2% | 2.2 | +2.0" |
| MEM | Jaylen Wells | 9.8 | 9.5 | +1% | 3.4 | -1.6" |
| MEM | Zach Edey | 9.9 | 9.0 | -0% | 7.7 | +5.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Bobby Portis: menos de 2.5 asistencias** ⚠️ suplente | **80%** | 87% | 69% | 1.0 ± 1.2 | 10/10 | 23/25 | 3 | 1.59 (63%) |
| **Kris Murray: menos de 3.5 asistencias** | **80%** | 79% | 81% | 2.2 ± 1.5 | 8/10 | 21/23 | 1 | 1.15 (87%) |
| **Zach Edey: menos de 2.5 asistencias** | **77%** | 90% | 58% | 0.9 ± 1.0 | 10/10 | 20/21 | - | 1.71 (58%) |
| **Isaiah Stewart: menos de 1.5 triples** ⚠️ suplente | **76%** | 77% | 75% | 0.8 ± 0.9 | 7/10 | 14/21 | 1, 1, 0 | 1.03 (97%) |
| **Jaylen Wells: menos de 2.5 asistencias** | **73%** | 79% | 64% | 1.5 ± 1.2 | 9/10 | 21/27 | 2, 1 | 1.27 (78%) |
| **Bam Adebayo: menos de 1.5 triples** | **67%** | 67% | 65% | 1.1 ± 1.1 | 6/10 | 18/25 | 1, 4 | 1.44 (69%) |
| **Andrew Wiggins: menos de 1.5 triples** ⚠️ suplente | **66%** | 68% | 63% | 1.1 ± 1.1 | 8/10 | 17/25 | 4, 0 | 1.49 (67%) |
| **Jerami Grant: menos de 2.5 asistencias** ⚠️ suplente | **66%** | 76% | 50% | 1.6 ± 1.4 | 10/10 | 13/17 | 0, 4 | 1.95 (51%) |

### Fichas de los jugadores destacados

#### Bobby Portis (aleros/ala-pívots) vs Memphis Grizzlies

- Minutos esperados: **16.5** (± 3.0); 92 partidos en la base.
- Su prop más probable hoy: **Bobby Portis: menos de 2.5 asistencias** (80%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra aleros/ala-pívots en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.0 asistencias?** (línea 2.5; 16.5 minutos esperados)

En corto:

- La pasó en 23 de 25 esta temporada (falló con 5, 4)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 13+ minutos: 9 de 15, con 2.3 de media (últimos 60 partidos)
- El rival es #16 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 0.4 por partido si sus compañeros metieran lo normal (tiene 0.4; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.5%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- Minutos: 17 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 16.5 esperados (suplente, ±3.0).
- ✅ Forma: 0.2 en sus últimos 5, 1.1 esta temporada (25 partidos), 1.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 7.6% de las canastas de sus compañeros en pista × 11.9 canastas de compañeros esperadas (su equipo 43.8 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.

- ⚠️ Alertas: suplente.
- Asistencias **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): asiste el 7.6% de las canastas de sus compañeros en pista × 11.9 canastas de compañeros esperadas (su equipo 43.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 16.4 | 16.8 | 18.6 | 24.1 | 35.0 |
| Asistencias | 0.2 | 0.4 | 1.1 | 1.6 | 3.0 |
| % de las canastas de compañeros que asiste | 1.5% | 3.0% | 7.2% | 9.0% | 14.1% |
| Pérdidas por jugada | 11.1% | 9.8% | 9.9% | 7.8% | 17.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +4%, vs defensa débil -4%; rebotes: vs defensa fuerte +1%, vs defensa media -0%, vs defensa débil -1%; asistencias: vs defensa fuerte +5%, vs defensa media +30%, vs defensa débil -27%; triples: vs defensa fuerte -15%, vs defensa media -4%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 26% | 39% | 35% | 34% |
| media distancia | 25% | 43% | 41% | 42% |
| triple de esquina | 18% | 42% | 38% | 39% |
| pintura | 17% | 47% | 45% | 45% |
| bajo el aro | 14% | 64% | 67% | 68% |

#### Kris Murray (aleros/ala-pívots) vs Miami Heat

- Minutos esperados: **27.7** (± 3.0); 86 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +3%, asistencias -0%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kris Murray: menos de 3.5 asistencias** (80%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Miami Heat contra aleros/ala-pívots en asistencias: +5% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 2.2 asistencias?** (línea 3.5; 27.7 minutos esperados)

En corto:

- La pasó en 21 de 23 esta temporada (falló con 4, 4)
- Con 24+ minutos (hoy se esperan 28): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 9 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 9, con 2.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 2.3 por partido si sus compañeros metieran lo normal (tiene 2.4; con él en pista metieron el 104% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.0%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 27.7 esperados (titular, ±3.0).
- ✅ Forma: 2.4 en sus últimos 5, 1.4 esta temporada (23 partidos), 1.4 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 10.0% de las canastas de sus compañeros en pista × 21.6 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +5% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +3%, asistencias -0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cameron Boozer: más tiros para él.
- Asistencias **2.2** (por componentes 2.2 · por tasa por minuto y defensa rival 2.3): asiste el 10.0% de las canastas de sus compañeros en pista × 21.6 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 29.0 | 18.4 | 21.8 | 22.0 |
| Asistencias | 2.4 | 2.4 | 1.4 | 1.3 | 1.0 |
| % de las canastas de compañeros que asiste | 11.4% | 10.9% | 9.5% | 7.7% | 4.7% |
| Pérdidas por jugada | 22.4% | 14.7% | 11.2% | 14.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media +11%, vs defensa débil +9%; rebotes: vs defensa fuerte -24%, vs defensa media +7%, vs defensa débil +21%; asistencias: vs defensa fuerte -34%, vs defensa media +19%, vs defensa débil +16%; triples: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 72% | 67% | 66% |
| triple de esquina | 33% | 27% | 38% | 39% |
| triple frontal | 16% | 30% | 35% | 35% |
| pintura | 8% | 42% | 45% | 47% |
| media distancia | 0% | 41% | 41% | 42% |

#### Zach Edey (pívots) vs Miami Heat

- Minutos esperados: **21.2** (± 4.7); 32 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -14%, asistencias +3%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Zach Edey: menos de 2.5 asistencias** (77%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra pívots en asistencias: -13% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 0.9 asistencias?** (línea 2.5; 21.2 minutos esperados)

En corto:

- La pasó en 20 de 21 esta temporada (falló con 3)
- Con 17+ minutos (hoy se esperan 21): 13 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 17+ minutos: 6 de 6, con 0.7 de media (últimos 60 partidos)
- El rival es #27 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
- Asistencias esperadas: 0.9 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 111% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.8%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 21 esperados (titular, ±5)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 21.2 esperados (titular, ±4.7).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.1 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 6.7% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -13% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -13%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -14%, asistencias +3%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa, sin Cameron Boozer: más tiros para él.
- Asistencias **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): asiste el 6.7% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 20.0 | 20.4 | 25.8 | - |
| Asistencias | 1.2 | 1.0 | 1.0 | 1.1 | - |
| % de las canastas de compañeros que asiste | 7.0% | 6.5% | 5.9% | 5.6% | - |
| Pérdidas por jugada | 9.0% | 12.4% | 14.9% | 18.8% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -22%, vs defensa media -14%, vs defensa débil +21%; rebotes: vs defensa fuerte +6%, vs defensa media -13%, vs defensa débil +4%; asistencias: vs defensa fuerte -33%, vs defensa media -8%, vs defensa débil +23%; triples: vs defensa fuerte +112%, vs defensa media -100%, vs defensa débil +57%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 53% | 72% | 67% | 66% |
| pintura | 42% | 47% | 45% | 47% |
| triple frontal | 3% | 36% | 35% | 35% |
| media distancia | 2% | 37% | 41% | 42% |
| triple de esquina | 0% | 38% | 38% | 39% |

#### Isaiah Stewart (pívots) vs Miami Heat

- Minutos esperados: **19.7** (± 3.0); 91 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +4%, asistencias -2%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaiah Stewart: menos de 1.5 triples** (76%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra pívots en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 0.8 triples?** (línea 1.5; 19.7 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 2, 2, 2, 2)
- Con 16+ minutos (hoy se esperan 20): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 15 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 12 de 14, con 0.5 de media (últimos 60 partidos)
- El rival es #15 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +0% frente a la media)
- Su zona principal es triple frontal (21% de sus tiros, 35% de acierto); el rival es #10 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 34% (30% de acierto), penetración 23% (70% de acierto), corte 11% (69% de acierto); en recibe y tira el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.4 triples intentados esperados al 36%
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 20 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 19.7 esperados (suplente, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (21 partidos), 0.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.4 triples intentados (su ritmo 4.0 por 36'; el rival concede +1% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +0% de triples por minuto a pívots (defensa media); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +4%, asistencias -2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Cameron Boozer: más tiros para él.
- Triples **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): 2.4 triples intentados (su ritmo 4.0 por 36'; el rival concede +1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.6 | 19.6 | 18.8 | 20.8 | 27.0 |
| Triples anotados | 0.6 | 0.9 | 0.9 | 0.6 | 0.7 |
| Triples intentados | 1.6 | 2.6 | 2.4 | 1.8 | 2.0 |
| % triples | 37.5% | 34.6% | 36.0% | 33.6% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media -6%, vs defensa débil +15%; rebotes: vs defensa fuerte +6%, vs defensa media -2%, vs defensa débil -3%; asistencias: vs defensa fuerte -17%, vs defensa media -3%, vs defensa débil +19%; triples: vs defensa fuerte +20%, vs defensa media -21%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 69% | 67% | 66% |
| pintura | 25% | 51% | 45% | 47% |
| triple frontal | 21% | 35% | 35% | 35% |
| triple de esquina | 9% | 36% | 38% | 39% |
| media distancia | 2% | 45% | 41% | 42% |

#### Jaylen Wells (aleros/ala-pívots) vs Miami Heat

- Minutos esperados: **23.9** (± 3.0); 96 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias -1%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jaylen Wells: menos de 2.5 asistencias** (73%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra aleros/ala-pívots en asistencias: +5% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.5 asistencias?** (línea 2.5; 23.9 minutos esperados)

En corto:

- La pasó en 21 de 27 esta temporada (falló con 3, 3, 3, 3)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 13 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 18 de 27, con 1.7 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 1.4 por partido si sus compañeros metieran lo normal (tiene 1.3; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.2%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 24 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 23.9 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (27 partidos), 1.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 7.3% de las canastas de sus compañeros en pista × 17.8 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +5% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias -1%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cameron Boozer: más tiros para él.
- Asistencias **1.5** (por componentes 1.3 · por tasa por minuto y defensa rival 1.4): asiste el 7.3% de las canastas de sus compañeros en pista × 17.8 canastas de compañeros esperadas (su equipo 43.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.6 | 24.4 | 25.9 | 26.4 | 24.5 |
| Asistencias | 1.8 | 1.3 | 1.3 | 1.6 | 1.5 |
| % de las canastas de compañeros que asiste | 10.0% | 7.1% | 6.4% | 7.9% | 8.4% |
| Pérdidas por jugada | 12.3% | 7.4% | 7.5% | 8.7% | 11.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil -0%; rebotes: vs defensa fuerte -3%, vs defensa media +1%, vs defensa débil +2%; asistencias: vs defensa fuerte -15%, vs defensa media -3%, vs defensa débil +14%; triples: vs defensa fuerte +2%, vs defensa media +3%, vs defensa débil -7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 36% | 35% | 35% |
| triple de esquina | 22% | 40% | 38% | 39% |
| bajo el aro | 17% | 68% | 67% | 66% |
| pintura | 16% | 48% | 45% | 47% |
| media distancia | 12% | 43% | 41% | 42% |

## New York Knicks @ New Orleans Pelicans

Diferencia esperada: New York Knicks por 6.5.

Parte de lesiones: Jordan Clarkson (Out); Miles McBride (Out); Bennedict Mathurin (Out); Karlo Matkovic (Out); AJ Johnson (Day-To-Day); Mohamed Diawara (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NY | Jalen Brunson | 26.7 | 22.8 | +4% | 3.2 | -2.0" |
| NY | Mikal Bridges | 15.8 | 16.4 | +4% | 4.3 | +2.0" |
| NO | Michael Porter Jr. | 20.3 | 20.5 | -3% | 7.2 | +2.0" |
| NO | Zion Williamson | 22.3 | 25.5 | -3% | 6.2 | -2.0" |
| NY | OG Anunoby | 17.4 | 16.2 | -1% | 5.9 | -0.6" |
| NY | Karl-Anthony Towns | 21.0 | 21.8 | +4% | 13.2 | +2.0" |
| NY | Landry Shamet | 13.9 | 12.0 | +3% | 2.7 | +1.0" |
| NO | Jeremiah Fears | 14.4 | 14.3 | -4% | 3.9 | -0.8" |
| NO | Jalen Green | 13.9 | 14.4 | -4% | 3.7 | +0.2" |
| NO | Saddiq Bey | 11.9 | 9.9 | -3% | 4.1 | -0.0" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Zion Williamson | **más de 18.5 puntos** | **75%** | 1.33 | 22.3 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Zion Williamson: menos de 1.5 robos** | **67%** | 67% | 67% | 1.2 ± 1.3 | 8/10 | 12/24 | 1, 2 | 1.39 (72%) |
| **OG Anunoby: más de 0.5 tapones** | **66%** | 67% | 66% | 1.2 ± 1.1 | 8/10 | 12/20 | 1, 1 | 1.45 (69%) |
| **Josh Hart: menos de 1.5 robos** | **66%** | 66% | 66% | 1.3 ± 1.2 | 8/10 | 14/21 | 0 | 1.40 (72%) |
| **Mikal Bridges: más de 0.5 robos** | **66%** | 67% | 63% | 1.1 ± 1.1 | 6/10 | 16/26 | 0, 2 | 1.50 (67%) |
| **Jalen Green: menos de 3.5 asistencias** | **64%** | 67% | 59% | 2.7 ± 1.8 | 6/10 | 15/24 | - | 1.59 (63%) |
| **Jeremiah Fears: menos de 1.5 triples** | **64%** | 64% | 63% | 1.2 ± 1.1 | 6/10 | 18/27 | 3, 0 | 1.48 (68%) |
| **Mikal Bridges: más de 2.5 asistencias** | **64%** | 67% | 59% | 3.8 ± 2.1 | 5/10 | 13/26 | 7, 10 | 1.59 (63%) |
| **Josh Hart: menos de 7.5 rebotes** | **63%** | 69% | 54% | 6.3 ± 2.6 | 6/10 | 14/21 | 8 | 1.72 (58%) |

### Fichas de los jugadores destacados

#### Zion Williamson (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **35.2** (± 3.0); 86 partidos en la base.
- Su prop más probable hoy: **Zion Williamson: menos de 1.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en robos: -15% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 robos?** (línea 1.5; 35.2 minutos esperados)

En corto:

- La pasó en 12 de 24 esta temporada (falló con 4, 2, 2, 3)
- Con 31+ minutos (hoy se esperan 35): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 5 de 11, con 1.7 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.8 balones por partido con él en pista y robó el 10%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 35.2 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.6 esta temporada (24 partidos), 0.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.5% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -15% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -15%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): roba el 13.5% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 35.3 | 33.5 | 29.7 | 31.5 |
| Robos | 1.2 | 1.1 | 1.6 | 1.0 | 1.5 |
| % de las pérdidas del rival que roba | 10.3% | 10.2% | 15.7% | 11.4% | 23.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -5%, vs defensa débil +8%; rebotes: vs defensa fuerte -0%, vs defensa media +0%, vs defensa débil -1%; asistencias: vs defensa fuerte -6%, vs defensa media +10%, vs defensa débil -4%; triples: vs defensa fuerte -63%, vs defensa media +70%, vs defensa débil -7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 65% | 67% | 67% | 66% |
| pintura | 29% | 47% | 45% | 42% |
| triple frontal | 4% | 40% | 35% | 34% |
| media distancia | 2% | 45% | 41% | 39% |
| triple de esquina | 1% | 40% | 38% | 37% |

#### OG Anunoby (aleros/ala-pívots) vs New Orleans Pelicans

- Minutos esperados: **33.0** (± 4.4); 104 partidos en la base.
- Su prop más probable hoy: **OG Anunoby: más de 0.5 tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New Orleans Pelicans contra aleros/ala-pívots en tapones: +26% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 tapones?** (línea 0.5; 33.0 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 14 de 18, con 1.2 de media (últimos 60 partidos)
- El rival es #1 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +26% frente a la media)
- Oportunidades de tapón (últimos 10): 35.4 tiros de 2 del rival por partido con él en pista; taponó el 4.0%
- El rival es #1 de 30 en tiros de 2 por partido (#1 = el que más; 57.3)
- El 55% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #1 de 30
- Minutos: 33 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.0 esperados (titular, ±4.4).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 2.9% de los tiros de 2 del rival en pista × 52.5 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +26% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +26%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Tapones **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): tapona el 2.9% de los tiros de 2 del rival en pista × 52.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 34.4 | 33.5 | 33.6 | 38.5 |
| Tapones | 1.2 | 1.4 | 0.9 | 0.8 | 1.0 |
| % de los tiros de 2 del rival que tapona | 3.8% | 4.0% | 3.0% | 2.5% | 2.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +3%, vs defensa débil +2%; rebotes: vs defensa fuerte -3%, vs defensa media -5%, vs defensa débil +7%; asistencias: vs defensa fuerte -11%, vs defensa media -8%, vs defensa débil +16%; triples: vs defensa fuerte -10%, vs defensa media +2%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 66% | 67% | 69% |
| triple frontal | 27% | 35% | 35% | 35% |
| triple de esquina | 24% | 41% | 38% | 37% |
| pintura | 9% | 33% | 45% | 47% |
| media distancia | 6% | 39% | 41% | 40% |

#### Josh Hart (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **31.2** (± 3.7); 106 partidos en la base.
- Su prop más probable hoy: **Josh Hart: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en robos: -2% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 robos?** (línea 1.5; 31.2 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 3, 2, 2, 3)
- Con 27+ minutos (hoy se esperan 31): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 7 de 13, con 1.3 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 11%
- El rival es #19 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.2 esperados (titular, ±3.7).
- ✅ Forma: 0.8 en sus últimos 5, 1.3 esta temporada (21 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.4% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 14.4% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.0 | 32.5 | 31.1 | 30.6 | 38.0 |
| Robos | 0.8 | 1.0 | 1.3 | 1.2 | 0.0 |
| % de las pérdidas del rival que roba | 8.5% | 10.8% | 15.7% | 13.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +6%, vs defensa media -4%, vs defensa débil -3%; rebotes: vs defensa fuerte -13%, vs defensa media +5%, vs defensa débil +9%; asistencias: vs defensa fuerte -11%, vs defensa media +10%, vs defensa débil +0%; triples: vs defensa fuerte +2%, vs defensa media +3%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 32% | 34% | 35% | 35% |
| bajo el aro | 30% | 64% | 67% | 69% |
| pintura | 15% | 47% | 45% | 47% |
| triple de esquina | 15% | 39% | 38% | 37% |
| media distancia | 8% | 35% | 41% | 40% |

#### Mikal Bridges (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **35.8** (± 3.8); 120 partidos en la base.
- Su prop más probable hoy: **Mikal Bridges: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en robos: -2% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.1 robos?** (línea 0.5; 35.8 minutos esperados)

En corto:

- La pasó en 16 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 4 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 19 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 8 de 13, con 0.8 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 9%
- El rival es #19 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 35.8 esperados (titular, ±3.8).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): roba el 11.7% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.6 | 34.6 | 29.4 | 32.8 | 36.0 |
| Robos | 1.2 | 0.9 | 1.0 | 1.2 | 1.0 |
| % de las pérdidas del rival que roba | 11.5% | 9.2% | 11.9% | 13.1% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +5%; rebotes: vs defensa fuerte -4%, vs defensa media -9%, vs defensa débil +9%; asistencias: vs defensa fuerte -11%, vs defensa media -6%, vs defensa débil +23%; triples: vs defensa fuerte -7%, vs defensa media +11%, vs defensa débil +0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 23% | 35% | 35% | 35% |
| bajo el aro | 21% | 76% | 67% | 69% |
| triple de esquina | 20% | 38% | 38% | 37% |
| pintura | 20% | 46% | 45% | 47% |
| media distancia | 16% | 46% | 41% | 40% |

#### Jalen Green (bases/escoltas) vs New York Knicks

- Minutos esperados: **28.5** (± 3.8); 62 partidos en la base.
- Su prop más probable hoy: **Jalen Green: menos de 3.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de New York Knicks contra bases/escoltas en asistencias: -7% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 2.7 asistencias?** (línea 3.5; 28.5 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 4, 4, 5, 5)
- Con 24+ minutos (hoy se esperan 28): 5 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 8 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 9 de 19, con 3.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Asistencias esperadas: 2.4 por partido si sus compañeros metieran lo normal (tiene 2.6; con él en pista metieron el 108% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.0%
- Oportunidades: asiste el 15% de las canastas de sus compañeros con él en pista
- Minutos: 28 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 28.5 esperados (titular, ±3.8).
- ✅ Forma: 3.2 en sus últimos 5, 3.0 esta temporada (24 partidos), 2.9 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 15.0% de las canastas de sus compañeros en pista × 17.2 canastas de compañeros esperadas (su equipo 37.9 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -7% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Asistencias **2.7** (por componentes 2.6 · por tasa por minuto y defensa rival 2.9): asiste el 15.0% de las canastas de sus compañeros en pista × 17.2 canastas de compañeros esperadas (su equipo 37.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 28.5 | 27.6 | 27.9 | - |
| Asistencias | 3.2 | 2.6 | 3.0 | 2.9 | - |
| % de las canastas de compañeros que asiste | 16.0% | 13.1% | 14.5% | 15.9% | - |
| Pérdidas por jugada | 10.9% | 9.2% | 13.6% | 11.7% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -11%, vs defensa débil +22%; rebotes: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil -1%; asistencias: vs defensa fuerte +0%, vs defensa media +10%, vs defensa débil -10%; triples: vs defensa fuerte -9%, vs defensa media -12%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 29% | 35% | 34% |
| bajo el aro | 26% | 63% | 67% | 66% |
| pintura | 18% | 39% | 45% | 42% |
| media distancia | 16% | 44% | 41% | 39% |
| triple de esquina | 9% | 38% | 38% | 37% |

## Sacramento Kings @ Oklahoma City Thunder

Diferencia esperada: Oklahoma City Thunder por 14.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: Ben Simmons (Out); Isaiah Hartenstein (Day-To-Day); Chet Holmgren (Out); Jalen Williams (Out); Keegan Murray (Day-To-Day); Cason Wallace (Out); Thomas Sorber (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SAC | Darius Acuff Jr. | 23.2 | 24.6 | -4% | 3.9 | -3.0" |
| OKC | Shai Gilgeous-Alexander | 33.0 | 31.9 | +5% | 4.2 | +3.1" |
| SAC | De'Andre Hunter | 14.7 | 16.5 | -3% | 4.9 | -0.2" |
| SAC | Keegan Murray | 11.9 | 12.6 | -4% | 5.6 | +0.8" |
| OKC | Ajay Mitchell | 19.7 | 17.1 | +6% | 3.8 | +1.1" |
| SAC | Zach LaVine | 17.0 | 18.1 | -3% | 3.6 | +0.0" |
| OKC | Jared McCain | 16.1 | 15.9 | +5% | 3.0 | +0.1" |
| OKC | Isaiah Hartenstein | 10.0 | 6.7 | +7% | 12.0 | +0.7" |
| SAC | Domantas Sabonis | 12.0 | 14.1 | -5% | 10.9 | +2.8" |
| OKC | Aday Mara | 13.8 | 13.2 | +6% | 9.8 | +3.7" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Ajay Mitchell: menos de 1.5 robos** | **64%** | 64% | 63% | 1.4 ± 1.4 | 7/10 | 16/23 | 2, 2, 3, 2 | 1.46 (68%) |
| **Shai Gilgeous-Alexander: más de 1.5 triples** | **63%** | 66% | 60% | 2.4 ± 1.6 | 6/10 | 15/24 | 4, 1, 2, 1 | 1.57 (64%) |
| **Isaiah Hartenstein: más de 0.5 robos** | **63%** | 67% | 58% | 1.2 ± 1.1 | 6/10 | 15/24 | 0, 0, 1, 1 | 1.55 (65%) |
| **Ajay Mitchell: menos de 1.5 triples** | **62%** | 60% | 65% | 1.4 ± 1.2 | 6/10 | 17/23 | 1, 0, 2, 3 | 1.46 (69%) |
| **De'Andre Hunter: más de 1.5 asistencias** | **62%** | 64% | 58% | 2.2 ± 1.6 | 7/10 | 13/22 | 1 | 1.62 (62%) |
| **Jared McCain: menos de 3.5 rebotes** | **62%** | 64% | 58% | 3.0 ± 1.9 | 8/10 | 16/25 | 1, 1 | 1.61 (62%) |
| **Alex Caruso: menos de 4.5 rebotes** | **61%** | 64% | 58% | 4.1 ± 2.2 | 9/10 | 14/19 | 2, 4, 2, 2 | 1.61 (62%) |
| **Aday Mara: más de 1.5 asistencias** ⚠️ suplente | **61%** | 63% | 60% | 2.3 ± 1.7 | 8/10 | 12/20 | 3 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### Ajay Mitchell (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **32.2** (± 3.0); 90 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Ajay Mitchell: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.4 robos?** (línea 1.5; 32.2 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 2, 3, 2, 2)
- Con 28+ minutos (hoy se esperan 32): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 3 de 7, con 2.0 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 12%
- El rival es #12 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 32.2 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (23 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.6% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +5% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 2, 3, 2 (0 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): roba el 13.6% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 32.1 | 29.7 | 26.5 | 27.8 |
| Robos | 1.2 | 1.0 | 1.1 | 1.3 | 2.2 |
| % de las pérdidas del rival que roba | 15.4% | 12.5% | 14.2% | 13.7% | 20.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -17%, vs defensa media +11%, vs defensa débil +4%; rebotes: vs defensa fuerte +7%, vs defensa media -7%, vs defensa débil -2%; asistencias: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +6%; triples: vs defensa fuerte -21%, vs defensa media +10%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 35% | 50% | 45% | 51% |
| bajo el aro | 29% | 62% | 67% | 71% |
| triple frontal | 19% | 33% | 35% | 37% |
| media distancia | 10% | 38% | 41% | 43% |
| triple de esquina | 7% | 37% | 38% | 38% |

#### Shai Gilgeous-Alexander (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **34.8** (± 3.0); 106 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Shai Gilgeous-Alexander: más de 1.5 triples** (63%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Sacramento Kings contra bases/escoltas en triples: +6% respecto a la media; ajuste por su historial contra defensas similares: +9%.

**¿Por qué 2.4 triples?** (línea 1.5; 34.8 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 0, 1, 1, 1)
- Con 31+ minutos (hoy se esperan 35): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 7 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 5 de 6, con 3.3 de media (últimos 60 partidos)
- El rival es #5 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
- Su zona principal es triple frontal (22% de sus tiros, 38% de acierto); el rival es #2 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): creado 56% (42% de acierto), penetración 27% (57% de acierto), recibe y tira 8% (39% de acierto); en creado el rival es #5 de 30 en lo que deja (#1 = el que más; 0.99 puntos por tiro frente a 0.94 de media)
- Oportunidades: 5.7 triples intentados esperados al 39%
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 34.8 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 2.3 esta temporada (24 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 5.7 triples intentados (su ritmo 6.0 por 36'; el rival concede -1% de triples en su reparto) × 39% esperado.
- ✅ Defensa: el rival concede +8% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ✅ Altura: mide 6'6", 3.1 pulgadas más que los bases/escoltas del rival (+1.1% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 4, 1, 2, 1 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: riesgo de paliza.
- Triples **2.4** (por componentes 2.3 · por tasa por minuto y defensa rival 2.5): 5.7 triples intentados (su ritmo 6.0 por 36'; el rival concede -1% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.8 | 36.2 | 34.4 | 33.6 | 32.8 |
| Triples anotados | 1.6 | 2.2 | 2.3 | 1.6 | 2.0 |
| Triples intentados | 4.6 | 6.0 | 6.2 | 4.2 | 4.8 |
| % triples | 34.8% | 36.7% | 36.9% | 37.9% | 42.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +7%; rebotes: vs defensa fuerte -5%, vs defensa media +18%, vs defensa débil -7%; asistencias: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +5%; triples: vs defensa fuerte -18%, vs defensa media -5%, vs defensa débil +37%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| media distancia | 28% | 48% | 41% | 43% |
| pintura | 25% | 51% | 45% | 51% |
| bajo el aro | 23% | 68% | 67% | 71% |
| triple frontal | 22% | 38% | 35% | 37% |
| triple de esquina | 1% | 34% | 38% | 38% |

#### Isaiah Hartenstein (pívots) vs Sacramento Kings

- Minutos esperados: **28.4** (± 3.0); 85 partidos en la base.
- en el parte de lesiones: day-to-day
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Isaiah Hartenstein: más de 0.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra pívots en robos: +19% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 robos?** (línea 0.5; 28.4 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 10 de 14, con 1.2 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.0 balones por partido con él en pista y robó el 11%
- El rival es #12 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 28.4 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (24 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.5% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +19% de robos por minuto a pívots (defensa débil); ajuste aplicado +19%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 0, 1, 1 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 12.5% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 28.9 | 26.5 | 23.9 | 26.8 |
| Robos | 0.8 | 0.8 | 1.0 | 1.0 | 0.5 |
| % de las pérdidas del rival que roba | 10.8% | 11.4% | 13.7% | 11.6% | 6.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -19%, vs defensa media +1%, vs defensa débil +9%; rebotes: vs defensa fuerte -2%, vs defensa media -10%, vs defensa débil +8%; asistencias: vs defensa fuerte -13%, vs defensa media -3%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 53% | 71% | 67% | 71% |
| pintura | 38% | 47% | 45% | 51% |
| media distancia | 6% | 36% | 41% | 43% |
| triple frontal | 2% | 29% | 35% | 37% |
| triple de esquina | 1% | 34% | 38% | 38% |

#### De'Andre Hunter (aleros/ala-pívots) vs Oklahoma City Thunder

- Minutos esperados: **34.7** (± 3.0); 67 partidos en la base.
- partido desigual (no favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **De'Andre Hunter: más de 1.5 asistencias** (62%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Oklahoma City Thunder contra aleros/ala-pívots en asistencias: -2% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 2.2 asistencias?** (línea 1.5; 34.7 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 1, 1, 1, 1)
- Con 31+ minutos (hoy se esperan 35): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 9 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 6 de 7, con 1.9 de media (últimos 60 partidos)
- El rival es #20 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Asistencias esperadas: 3.0 por partido si sus compañeros metieran lo normal (tiene 2.7; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.1%
- Oportunidades: asiste el 9% de las canastas de sus compañeros con él en pista
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 34.7 esperados (titular, ±3.0).
- ✅ Forma: 2.2 en sus últimos 5, 2.1 esta temporada (22 partidos), 2.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 9.4% de las canastas de sus compañeros en pista × 22.3 canastas de compañeros esperadas (su equipo 37.9 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -2% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (no favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- Asistencias **2.2** (por componentes 2.1 · por tasa por minuto y defensa rival 2.2): asiste el 9.4% de las canastas de sus compañeros en pista × 22.3 canastas de compañeros esperadas (su equipo 37.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.8 | 36.4 | 34.4 | 26.2 | 26.0 |
| Asistencias | 2.2 | 2.7 | 2.1 | 2.0 | 1.0 |
| % de las canastas de compañeros que asiste | 9.0% | 11.0% | 8.7% | 9.6% | 6.0% |
| Pérdidas por jugada | 16.1% | 11.1% | 10.8% | 11.7% | 23.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -0%, vs defensa débil +9%; rebotes: vs defensa fuerte -1%, vs defensa media -9%, vs defensa débil +12%; asistencias: vs defensa fuerte -7%, vs defensa media +12%, vs defensa débil -5%; triples: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 33% | 35% | 35% |
| pintura | 24% | 48% | 45% | 41% |
| bajo el aro | 15% | 63% | 67% | 62% |
| media distancia | 13% | 42% | 41% | 40% |
| triple de esquina | 11% | 39% | 38% | 39% |

#### Jared McCain (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **29.6** (± 3.0); 106 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Jared McCain: menos de 3.5 rebotes** (62%). Con 80% de probabilidad: más de 0.5 / menos de 5.5.
- Defensa de Sacramento Kings contra bases/escoltas en rebotes: +1% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 3.0 rebotes?** (línea 3.5; 29.6 minutos esperados)

En corto:

- La pasó en 16 de 25 esta temporada (falló con 5, 5, 4, 6)
- Con 26+ minutos (hoy se esperan 30): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 11 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 4 de 5, con 2.0 de media (últimos 60 partidos)
- El rival es #14 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- El rival es #13 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #21 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 30.9 tiros fallados del rival y 30.6 de su equipo por partido; se queda el 7% y el 1%; el rival falla 48.5 tiros por partido (#11 de 30, #1 = el que más falla)
- Minutos: 30 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 29.6 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 3.0 esta temporada (25 partidos), 1.8 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 2.6 = captura el 8.4% de los fallos del rival en pista × 50.1 fallos esperados del rival (liga 46.9) × 62% del partido; ofensivos 0.5 = 2.0% de los fallos de su equipo × 44.6.
- ➖ Defensa: el rival concede +1% de rebotes por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 14.5): los titulares suelen jugar -3% de minutos si se rompe.

- Rebotes **3.0** (por componentes 3.1 · por tasa por minuto y defensa rival 3.0): defensivos 2.6 = captura el 8.4% de los fallos del rival en pista × 50.1 fallos esperados del rival (liga 46.9) × 62% del partido; ofensivos 0.5 = 2.0% de los fallos de su equipo × 44.6.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 30.3 | 28.4 | 17.5 | 22.5 |
| Rebotes | 1.8 | 2.5 | 3.0 | 2.0 | 1.0 |
| % de los fallos del rival que captura | 4.0% | 6.8% | 8.4% | 9.4% | 4.2% |
| % de los fallos de su equipo que captura | 2.3% | 1.3% | 1.8% | 2.2% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +10%, vs defensa débil -1%; rebotes: vs defensa fuerte +7%, vs defensa media -14%, vs defensa débil +3%; asistencias: vs defensa fuerte -8%, vs defensa media +4%, vs defensa débil +5%; triples: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 36% | 35% | 37% |
| pintura | 20% | 43% | 45% | 51% |
| bajo el aro | 19% | 61% | 67% | 71% |
| triple de esquina | 14% | 36% | 38% | 38% |
| media distancia | 7% | 43% | 41% | 43% |

## Milwaukee Bucks @ Houston Rockets

Diferencia esperada: Houston Rockets por 15.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: Myles Turner (Out); Kyle Kuzma (Day-To-Day); Jaime Jaquez Jr. (Out); Alperen Sengun (Day-To-Day); Nate Ament (Out); Kasparas Jakucionis (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| HOU | Amen Thompson | 18.2 | 20.0 | +2% | 7.4 | +2.7" |
| HOU | Kevin Durant | 22.5 | 22.3 | +2% | 5.2 | +2.7" |
| HOU | Alperen Sengun | 21.2 | 21.9 | +1% | 9.2 | -0.6" |
| HOU | Jabari Smith Jr. | 16.0 | 15.9 | +3% | 6.6 | +2.7" |
| MIL | Kel'el Ware | 17.0 | 13.9 | -3% | 10.5 | +1.1" |
| MIL | Tyler Herro | 19.9 | 23.8 | -2% | 3.8 | +1.5" |
| MIL | Ryan Rollins | 17.4 | 12.7 | -2% | 3.8 | -0.5" |
| HOU | Fred VanVleet | 12.6 | 10.9 | +3% | 2.8 | -4.3" |
| MIL | Kyle Kuzma | 12.5 | 14.9 | -3% | 4.1 | -2.1" |
| MIL | Brayden Burries | 13.8 | 13.2 | -2% | 5.3 | +0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jabari Smith Jr.: menos de 3.5 asistencias** | **73%** | 82% | 59% | 2.0 ± 1.4 | 9/10 | 22/26 | 2, 4, 1 | 1.35 (74%) |
| **Kel'el Ware: más de 1.5 robos+tapones** | **69%** | 76% | 60% | 2.6 ± 1.6 | 9/10 | 18/27 | 0, 0, 1 | 1.60 (63%) |
| **Fred VanVleet: menos de 1.5 robos** | **67%** | 68% | 67% | 1.3 ± 1.3 | 8/10 | 15/21 | 2 | 1.41 (71%) |
| **Ryan Rollins: menos de 1.5 robos** | **65%** | 65% | 65% | 1.4 ± 1.4 | 7/10 | 20/25 | 1, 1 | 1.44 (70%) |
| **Amen Thompson: más de 0.5 robos** | **64%** | 64% | 65% | 1.1 ± 1.0 | 5/10 | 17/25 | 1, 2, 3 | 1.43 (70%) |
| **Kel'el Ware: más de 0.5 robos** | **63%** | 67% | 59% | 1.1 ± 1.1 | 6/10 | 16/27 | 0, 0, 0 | 1.62 (62%) |
| **Jabari Smith Jr.: más de 1.5 triples** | **63%** | 65% | 61% | 2.5 ± 1.6 | 6/10 | 17/26 | 3, 2, 3 | 1.54 (65%) |
| **Marcus Smart: menos de 1.5 triples** ⚠️ suplente | **63%** | 65% | 60% | 1.4 ± 1.5 | 9/10 | 15/20 | 3 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Jabari Smith Jr. (aleros/ala-pívots) vs Milwaukee Bucks

- Minutos esperados: **32.0** (± 4.4); 108 partidos en la base.
- partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Jabari Smith Jr.: menos de 3.5 asistencias** (73%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Milwaukee Bucks contra aleros/ala-pívots en asistencias: +8% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.0 asistencias?** (línea 3.5; 32.0 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada (falló con 4, 5, 5, 5)
- Con 28+ minutos (hoy se esperan 32): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 13 de 15, con 2.1 de media (últimos 60 partidos)
- El rival es #3 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Asistencias esperadas: 1.6 por partido si sus compañeros metieran lo normal (tiene 1.7; con él en pista metieron el 105% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.3%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- El rival no tiene a Jaime Jaquez Jr. (3.1 asistencias por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 32.0 esperados (titular, ±4.4).
- ✅ Forma: 1.8 en sus últimos 5, 2.0 esta temporada (26 partidos), 1.8 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 8.0% de las canastas de sus compañeros en pista × 23.5 canastas de compañeros esperadas (su equipo 43.2 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +8% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 4, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ❌ Bajas del rival: sin Jaime Jaquez Jr. (titular); +1.5% en esta estadística.
- ⚠️ partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- Asistencias **2.0** (por componentes 1.9 · por tasa por minuto y defensa rival 2.1): asiste el 8.0% de las canastas de sus compañeros en pista × 23.5 canastas de compañeros esperadas (su equipo 43.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.4 | 31.7 | 32.7 | 35.6 | 31.3 |
| Asistencias | 1.8 | 1.7 | 2.0 | 1.9 | 2.3 |
| % de las canastas de compañeros que asiste | 7.2% | 6.8% | 7.8% | 7.0% | 8.9% |
| Pérdidas por jugada | 7.7% | 7.3% | 6.7% | 8.8% | 8.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -3%, vs defensa débil +1%; rebotes: vs defensa fuerte -3%, vs defensa media -2%, vs defensa débil +9%; asistencias: vs defensa fuerte -12%, vs defensa media +12%, vs defensa débil +1%; triples: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +18%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 38% | 35% | 36% |
| bajo el aro | 19% | 68% | 67% | 68% |
| pintura | 17% | 45% | 45% | 43% |
| triple de esquina | 17% | 35% | 38% | 39% |
| media distancia | 13% | 44% | 41% | 43% |

#### Kel'el Ware (pívots) vs Houston Rockets

- Minutos esperados: **31.9** (± 3.3); 105 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaime Jaquez Jr. (3 partidos): 30.7 min vs 20.9 con él; pts +14%/min, ast +29%/min
- sin Nate Ament: muestra insuficiente (2 partidos sin él)
- partido desigual (no favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Kel'el Ware: más de 1.5 robos+tapones** (69%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Houston Rockets contra pívots en robos+tapones: -6% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.6 robos+tapones?** (línea 1.5; 31.9 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
- Con 28+ minutos (hoy se esperan 32): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (32 min frente a 27): con 28+ minutos, esta temporada y la pasada, la pasó 16 de 26 (62%)
- Contra las ~10 mejores defensas en robos a pívots: 10 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 6 de 7, con 2.9 de media (últimos 60 partidos)
- El rival es #21 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 15%
- El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.9 esperados (titular, ±3.3).
- ✅ Forma: 2.4 en sus últimos 5, 2.0 esta temporada (27 partidos), 1.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.7% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 5.2% de los tiros de 2 del rival en pista × 53.1 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -9% de robos por minuto a pívots (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 1 (0 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaime Jaquez Jr. (3 partidos): 30.7 min vs 20.9 con él; pts +14%/min, ast +29%/min.
- ⚠️ sin Nate Ament: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (no favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 12.7% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.
- Tapones **1.5** (por componentes 1.6 · por tasa por minuto y defensa rival 1.5): tapona el 5.2% de los tiros de 2 del rival en pista × 53.1 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 27.4 | 22.0 | 22.4 | 17.0 |
| Robos | 1.4 | 1.0 | 0.8 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 20.6% | 15.4% | 12.7% | 11.7% | 0.0% |
| Tapones | 1.0 | 1.5 | 1.2 | 1.1 | 0.3 |
| % de los tiros de 2 del rival que tapona | 3.0% | 5.2% | 5.6% | 4.6% | 1.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +10%, vs defensa débil +9%; rebotes: vs defensa fuerte -5%, vs defensa media +1%, vs defensa débil +5%; asistencias: vs defensa fuerte -3%, vs defensa media -2%, vs defensa débil +6%; triples: vs defensa fuerte -15%, vs defensa media +2%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 48% | 67% | 67% | 68% |
| triple frontal | 27% | 34% | 35% | 34% |
| pintura | 15% | 35% | 45% | 46% |
| triple de esquina | 8% | 42% | 38% | 38% |
| media distancia | 2% | 37% | 41% | 40% |

#### Fred VanVleet (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **28.8** (± 4.0); 21 partidos en la base.
- partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Fred VanVleet: menos de 1.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 robos?** (línea 1.5; 28.8 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 5, 2, 3, 2)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 11 (últimos 40 partidos)
- El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.9 balones por partido con él en pista y robó el 20%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- El rival no tiene a Jaime Jaquez Jr. (0.5 robos por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 28.8 esperados (titular, ±4.0).
- ❌ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (21 partidos) (línea 1.5).
- ➖ Cómo produce robos: roba el 15.7% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 15.7% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.4 | 29.3 | 29.9 | - | 29.0 |
| Robos | 1.8 | 1.4 | 1.3 | - | 2.0 |
| % de las pérdidas del rival que roba | 27.3% | 20.3% | 15.7% | - | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +8%, vs defensa media -15%, vs defensa débil +5%; rebotes: vs defensa fuerte -7%, vs defensa media -33%, vs defensa débil +16%; asistencias: vs defensa fuerte -0%, vs defensa media -10%, vs defensa débil +12%; triples: vs defensa fuerte +7%, vs defensa media -4%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 60% | 37% | 35% | 36% |
| media distancia | 17% | 49% | 41% | 43% |
| pintura | 12% | 48% | 45% | 43% |
| triple de esquina | 6% | 36% | 38% | 39% |
| bajo el aro | 5% | 60% | 67% | 68% |

#### Ryan Rollins (bases/escoltas) vs Houston Rockets

- Minutos esperados: **30.1** (± 6.8); 99 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaime Jaquez Jr. (3 partidos): 34.7 min vs 24.0 con él; pts +20%/min, reb -6%/min
- sin Nate Ament: muestra insuficiente (2 partidos sin él)
- partido desigual (no favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Ryan Rollins: menos de 1.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra bases/escoltas en robos: -1% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.4 robos?** (línea 1.5; 30.1 minutos esperados)

En corto:

- La pasó en 20 de 25 esta temporada (falló con 2, 2, 6, 4)
- Con 26+ minutos (hoy se esperan 30): 5 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 6 de 12, con 1.8 de media (últimos 60 partidos)
- El rival es #16 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.5 balones por partido con él en pista y robó el 23%
- El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 30 esperados (titular, ±7)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 30.1 esperados (titular, ±6.8).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (25 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 18.1% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaime Jaquez Jr. (3 partidos): 34.7 min vs 24.0 con él; pts +20%/min, reb -6%/min.
- ⚠️ sin Nate Ament: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (no favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Robos **1.4** (por componentes 1.3 · por tasa por minuto y defensa rival 1.4): roba el 18.1% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.2 | 27.4 | 25.3 | 32.1 | 23.5 |
| Robos | 1.2 | 1.5 | 1.2 | 1.5 | 1.0 |
| % de las pérdidas del rival que roba | 18.8% | 23.1% | 18.4% | 17.8% | 13.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media -2%, vs defensa débil +2%; rebotes: vs defensa fuerte -14%, vs defensa media +5%, vs defensa débil +12%; asistencias: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil +1%; triples: vs defensa fuerte +1%, vs defensa media -9%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 39% | 35% | 34% |
| bajo el aro | 23% | 63% | 67% | 68% |
| pintura | 20% | 41% | 45% | 46% |
| media distancia | 12% | 42% | 41% | 40% |
| triple de esquina | 11% | 37% | 38% | 38% |

#### Amen Thompson (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **33.8** (± 5.8); 109 partidos en la base.
- partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Amen Thompson: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.8 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 4 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 7 de 7, con 1.6 de media (últimos 60 partidos)
- El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 9%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- El rival no tiene a Jaime Jaquez Jr. (0.5 robos por partido)
- Minutos: 34 esperados (titular, ±6)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±5.8).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (25 partidos), 1.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.2% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 3 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ partido desigual (favorito por 15.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 11.2% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 32.9 | 33.0 | 37.9 | 36.7 |
| Robos | 1.0 | 0.7 | 0.9 | 1.5 | 2.0 |
| % de las pérdidas del rival que roba | 9.8% | 8.9% | 10.1% | 14.9% | 18.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +6%, vs defensa débil +4%; rebotes: vs defensa fuerte -4%, vs defensa media +2%, vs defensa débil +2%; asistencias: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil +0%; triples: vs defensa fuerte -5%, vs defensa media +16%, vs defensa débil -19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 49% | 73% | 67% | 68% |
| pintura | 32% | 42% | 45% | 43% |
| media distancia | 9% | 31% | 41% | 43% |
| triple de esquina | 7% | 31% | 38% | 39% |
| triple frontal | 4% | 34% | 35% | 36% |

## Los Angeles Lakers @ Minnesota Timberwolves

Diferencia esperada: Minnesota Timberwolves por 3.5.

Parte de lesiones: Donte DiVincenzo (Out); Luka Doncic (Day-To-Day); Jaylen Clark (Out); Terrence Shannon Jr. (Out); Bones Hyland (Day-To-Day); Anthony Edwards (Out); Bronny James (Out); Joan Beringer (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Luka Doncic | 33.5 | 32.8 | -2% | 6.9 | +3.8" |
| LAL | Austin Reaves | 23.9 | 26.2 | -2% | 4.2 | +0.8" |
| MIN | Ayo Dosunmu | 18.7 | 18.8 | +0% | 3.1 | -1.2" |
| MIN | Jaden McDaniels | 16.6 | 17.7 | -0% | 5.7 | +0.8" |
| MIN | Rudy Gobert | 11.7 | 10.5 | +1% | 11.5 | -0.9" |
| LAL | Walker Kessler | 13.1 | 10.5 | -3% | 11.4 | +1.0" |
| MIN | Jonathan Kuminga | 15.3 | 15.3 | -0% | 6.7 | -1.2" |
| MIN | LaMelo Ball | 23.6 | 18.1 | -0% | 4.1 | +1.8" |
| LAL | Quentin Grimes | 14.5 | 13.5 | -2% | 3.4 | -0.2" |
| LAL | Jake LaRavia | 7.4 | 7.5 | -2% | 4.6 | -1.7" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Walker Kessler: más de 0.5 robos** | **68%** | 71% | 63% | 1.2 ± 1.1 | 7/10 | 18/24 | - | 1.51 (66%) |
| **Walker Kessler: menos de 2.5 tapones** | **63%** | 64% | 61% | 2.3 ± 1.8 | 8/10 | 17/24 | - | 1.51 (66%) |
| **Jake LaRavia: más de 0.5 robos** | **61%** | 60% | 63% | 1.3 ± 1.5 | 5/10 | 16/24 | 2, 1, 1 | 1.50 (67%) |
| **Austin Reaves: menos de 5.5 asistencias** | **61%** | 65% | 54% | 4.8 ± 2.3 | 6/10 | 12/19 | 8, 16, 11 | 1.72 (58%) |
| **Austin Reaves: menos de 2.5 triples** | **60%** | 62% | 58% | 2.2 ± 1.5 | 6/10 | 11/19 | 4, 3, 2 | 1.62 (62%) |
| **Matisse Thybulle: menos de 1.5 triples** | **60%** | 59% | 62% | 1.3 ± 1.2 | 7/10 | 13/25 | 1, 2, 0 | 1.51 (66%) |
| **Jaden McDaniels: menos de 1.5 robos** | **60%** | 58% | 63% | 1.3 ± 1.3 | 4/10 | 13/26 | 1, 1, 0 | 1.48 (67%) |
| **Rudy Gobert: más de 0.5 robos** | **60%** | 60% | 60% | 1.1 ± 1.1 | 6/10 | 12/25 | 0, 0, 0 | 1.59 (63%) |

### Fichas de los jugadores destacados

#### Walker Kessler (pívots) vs Minnesota Timberwolves

- Minutos esperados: **33.6** (± 3.0); 29 partidos en la base.
- Su prop más probable hoy: **Walker Kessler: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra pívots en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.2 robos?** (línea 0.5; 33.6 minutos esperados)

En corto:

- La pasó en 18 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 10 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 3 de 5, con 1.2 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 12.4 balones por partido con él en pista y robó el 8%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Terrence Shannon Jr. (0.7 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 33.6 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (24 partidos), 1.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.5% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a pívots (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.2** (por componentes 1.0 · por tasa por minuto y defensa rival 1.2): roba el 9.5% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 33.3 | 31.9 | 31.0 | - |
| Robos | 1.4 | 1.0 | 1.1 | 1.4 | - |
| % de las pérdidas del rival que roba | 10.6% | 8.1% | 9.3% | 15.9% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media -12%, vs defensa débil +11%; rebotes: vs defensa fuerte +2%, vs defensa media +1%, vs defensa débil -3%; asistencias: vs defensa fuerte +30%, vs defensa media +14%, vs defensa débil -16%; triples: vs defensa fuerte -46%, vs defensa media -27%, vs defensa débil +188%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 77% | 70% | 67% | 64% |
| pintura | 18% | 49% | 45% | 42% |
| triple frontal | 2% | 38% | 35% | 34% |
| triple de esquina | 2% | 41% | 38% | 38% |
| media distancia | 1% | 38% | 41% | 39% |

#### Jake LaRavia (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **25.7** (± 4.7); 113 partidos en la base.
- Su prop más probable hoy: **Jake LaRavia: más de 0.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en robos: +7% respecto a la media; ajuste por su historial contra defensas similares: +11%.

**¿Por qué 1.3 robos?** (línea 0.5; 25.7 minutos esperados)

En corto:

- La pasó en 16 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 10 de 10, con 2.2 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 14%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Terrence Shannon Jr. (0.7 robos por partido)
- Minutos: 26 esperados (titular, ±5)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 25.7 esperados (titular, ±4.7).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (24 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.1% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +7% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 1 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.

- Robos **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.4): roba el 13.1% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.6 | 26.9 | 25.8 | 24.3 | 30.0 |
| Robos | 1.4 | 1.4 | 1.2 | 1.2 | 1.3 |
| % de las pérdidas del rival que roba | 15.9% | 13.9% | 13.1% | 16.5% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +25%, vs defensa débil -9%; rebotes: vs defensa fuerte -8%, vs defensa media +8%, vs defensa débil -2%; asistencias: vs defensa fuerte +10%, vs defensa media -23%, vs defensa débil +10%; triples: vs defensa fuerte +7%, vs defensa media +6%, vs defensa débil -22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 66% | 67% | 64% |
| triple frontal | 23% | 35% | 35% | 34% |
| triple de esquina | 22% | 36% | 38% | 38% |
| pintura | 21% | 41% | 45% | 42% |
| media distancia | 2% | 34% | 41% | 39% |

#### Austin Reaves (bases/escoltas) vs Minnesota Timberwolves

- Minutos esperados: **36.5** (± 3.0); 75 partidos en la base.
- Su prop más probable hoy: **Austin Reaves: menos de 5.5 asistencias** (61%). Con 80% de probabilidad: más de 2.5 / menos de 7.5.
- Defensa de Minnesota Timberwolves contra bases/escoltas en asistencias: -3% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 4.8 asistencias?** (línea 5.5; 36.5 minutos esperados)

En corto:

- La pasó en 12 de 19 esta temporada (falló con 10, 7, 6, 6)
- Con 33+ minutos (hoy se esperan 37): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 11 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 33+ minutos: 12 de 24, con 5.4 de media (últimos 60 partidos)
- El rival es #20 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Asistencias esperadas: 4.7 por partido si sus compañeros metieran lo normal (tiene 4.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.8%
- Oportunidades: asiste el 20% de las canastas de sus compañeros con él en pista
- El rival no tiene a Terrence Shannon Jr. (3.1 asistencias por partido)
- Minutos: 37 esperados (titular, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.0).
- ❌ Forma: 6.2 en sus últimos 5, 4.9 esta temporada (19 partidos), 5.5 la temporada pasada (línea 5.5).
- ➖ Cómo produce asistencias: asiste el 20.2% de las canastas de sus compañeros en pista × 23.0 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 8, 16, 11 (0 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Terrence Shannon Jr. (titular); +1.5% en esta estadística.

- Asistencias **4.8** (por componentes 4.6 · por tasa por minuto y defensa rival 4.8): asiste el 20.2% de las canastas de sus compañeros en pista × 23.0 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.6 | 36.1 | 36.0 | 34.8 | 38.3 |
| Asistencias | 6.2 | 4.9 | 4.9 | 5.5 | 11.7 |
| % de las canastas de compañeros que asiste | 24.3% | 20.4% | 20.1% | 22.1% | 40.9% |
| Pérdidas por jugada | 9.1% | 10.4% | 14.2% | 14.6% | 6.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +7%, vs defensa débil +6%; rebotes: vs defensa fuerte -10%, vs defensa media +7%, vs defensa débil +3%; asistencias: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +6%; triples: vs defensa fuerte +11%, vs defensa media -6%, vs defensa débil -3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 34% | 35% | 34% |
| pintura | 33% | 53% | 45% | 42% |
| bajo el aro | 19% | 69% | 67% | 64% |
| media distancia | 7% | 39% | 41% | 39% |
| triple de esquina | 5% | 40% | 38% | 38% |

#### Matisse Thybulle (bases/escoltas) vs Minnesota Timberwolves

- Minutos esperados: **23.4** (± 4.9); 60 partidos en la base.
- Su prop más probable hoy: **Matisse Thybulle: menos de 1.5 triples** (60%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra bases/escoltas en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.3 triples?** (línea 1.5; 23.4 minutos esperados)

En corto:

- La pasó en 13 de 25 esta temporada (falló con 2, 2, 4, 2)
- Con 19+ minutos (hoy se esperan 23): 7 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 19+ minutos: 6 de 8, con 0.8 de media (últimos 60 partidos)
- El rival es #30 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 36% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Su segunda zona es triple de esquina (31% de sus tiros, 38% de acierto); el rival es #16 de 30 en acierto que deja ahí (38%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 65% (34% de acierto), penetración 24% (67% de acierto), palmeo 4% (100% de acierto); en recibe y tira el rival es #25 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.8 triples intentados esperados al 36%
- El rival no tiene a Terrence Shannon Jr. (1.7 triples por partido)
- Minutos: 23 esperados (titular, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 23.4 esperados (titular, ±4.9).
- ✅ Forma: 1.0 en sus últimos 5, 1.5 esta temporada (25 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.8 triples intentados (su ritmo 6.3 por 36'; el rival concede -9% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede -11% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ❌ Bajas del rival: sin Terrence Shannon Jr. (titular); +1.7% en esta estadística.

- ⚠️ Alertas: falla en partidos normales (11 de 25 esta temporada).
- Triples **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): 3.8 triples intentados (su ritmo 6.3 por 36'; el rival concede -9% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.2 | 23.0 | 24.1 | 15.6 | 13.3 |
| Triples anotados | 1.0 | 1.2 | 1.5 | 1.1 | 1.0 |
| Triples intentados | 3.6 | 3.7 | 4.2 | 3.0 | 3.0 |
| % triples | 27.8% | 32.4% | 36.5% | 37.1% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -19%, vs defensa media +4%, vs defensa débil +12%; rebotes: vs defensa fuerte -17%, vs defensa media -14%, vs defensa débil +27%; asistencias: vs defensa fuerte -5%, vs defensa media -10%, vs defensa débil +15%; triples: vs defensa fuerte -29%, vs defensa media +6%, vs defensa débil +18%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 36% | 35% | 34% |
| triple de esquina | 31% | 38% | 38% | 38% |
| bajo el aro | 16% | 73% | 67% | 64% |
| pintura | 12% | 44% | 45% | 42% |
| media distancia | 1% | 38% | 41% | 39% |

#### Jaden McDaniels (aleros/ala-pívots) vs Los Angeles Lakers

- Minutos esperados: **34.8** (± 4.2); 110 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (46 partidos): 32.4 min vs 32.3 con él; reb -6%/min, ast +8%/min
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +2%, asistencias -4%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jaden McDaniels: menos de 1.5 robos** (60%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra aleros/ala-pívots en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.3 robos?** (línea 1.5; 34.8 minutos esperados)

En corto:

- La pasó en 13 de 26 esta temporada (falló con 6, 2, 2, 2)
- Con 31+ minutos (hoy se esperan 35): 3 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 15 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 4 de 12, con 1.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.7 balones por partido con él en pista y robó el 17%
- El rival es #9 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- Minutos: 35 esperados (titular, ±4)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 34.8 esperados (titular, ±4.2).
- ❌ Forma: 2.0 en sus últimos 5, 1.4 esta temporada (26 partidos), 0.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.8% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +6% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (3 de 3 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (46 partidos): 32.4 min vs 32.3 con él; reb -6%/min, ast +8%/min.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +2%, asistencias -4%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: falla en partidos normales (8 de 26 esta temporada).
- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 12.8% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 34.0 | 33.9 | 31.9 | 31.3 |
| Robos | 2.0 | 1.8 | 1.4 | 1.0 | 0.7 |
| % de las pérdidas del rival que roba | 20.8% | 16.8% | 12.4% | 11.3% | 7.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +4%, vs defensa débil +0%; rebotes: vs defensa fuerte -9%, vs defensa media +10%, vs defensa débil +3%; asistencias: vs defensa fuerte -7%, vs defensa media -6%, vs defensa débil +9%; triples: vs defensa fuerte -5%, vs defensa media -9%, vs defensa débil +20%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 49% | 45% | 44% |
| bajo el aro | 26% | 69% | 67% | 70% |
| triple frontal | 18% | 36% | 35% | 35% |
| triple de esquina | 13% | 41% | 38% | 37% |
| media distancia | 12% | 50% | 41% | 42% |
