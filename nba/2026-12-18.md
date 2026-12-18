# Props NBA 2026-12-18

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 46 de 21
- ✅ Props de línea principal: muestra: 963 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.5% vs prometido 68.5%
- ✅ Picks seguros: muestra: 872 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.7% vs prometido 86.4%
- ⬜ Props con cuota: beneficio positivo: -28.89 u en 963
- ✅ Combinadas: muestra: 357 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.7% vs prometido 34.7%

## Seguimiento: combinadas de prueba del 2026-12-17

Ganadas 1 de 6 liquidadas.

**Combinada segura B (principales)** — ❌ perdida (prob. 32%, cuota 2.99)
  - ❌ Sidy Cissoko: más de 0.5 robos+tapones → 0
  - ✅ Cameron Johnson: más de 0.5 robos → 3
  - ❌ Joel Embiid: más de 0.5 tapones → 0

**Segura cuota 2+** — ❌ perdida (prob. 48%, cuota 2.11)
  - ❌ Sidy Cissoko: más de 0.5 robos+tapones → 0
  - ✅ Cameron Johnson: más de 0.5 robos → 3

**Segura cuota 3+** — ❌ perdida (prob. 30%, cuota 3.33)
  - ❌ Sidy Cissoko: más de 0.5 robos+tapones → 0
  - ✅ Cameron Johnson: más de 0.5 robos → 3
  - ✅ Joel Embiid: más de 1.5 robos+tapones → 3

**Bet builder (Dallas Mavericks @ Philadelphia 76ers)** — ✅ GANADA (prob. 48%)
  - ✅ Tyrese Maxey: más de 3.5 asistencias → 4
  - ✅ LeBron James: más de 0.5 triples → 3
  - ✅ VJ Edgecombe: más de 0.5 triples → 3

**Bet builder (Atlanta Hawks @ Denver Nuggets)** — ❌ perdida (prob. 45%)
  - ❌ Christian Braun: más de 0.5 triples → 0
  - ✅ Onyeka Okongwu: más de 0.5 triples → 3
  - ✅ Cameron Johnson: más de 0.5 triples → 2

**Doble de bet builders** — ❌ perdida (prob. 22%)
  - ✅ Tyrese Maxey: más de 3.5 asistencias → 4
  - ✅ LeBron James: más de 0.5 triples → 3
  - ✅ VJ Edgecombe: más de 0.5 triples → 3
  - ❌ Christian Braun: más de 0.5 triples → 0
  - ✅ Onyeka Okongwu: más de 0.5 triples → 3
  - ✅ Cameron Johnson: más de 0.5 triples → 2

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 21 | 13 | 62% | 63% | - |
| Bet builder | 145 | 60 | 41% | 40% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 36 | 21 | 58% | 48% | +8.21 u en 36 |
| Segura cuota 3+ | 29 | 13 | 45% | 34% | +10.77 u en 29 |
| Segura cuota 5+ | 23 | 3 | 13% | 22% | -8.36 u en 23 |
| Doble de bet builders | 33 | 6 | 18% | 20% | - |
| Combinada segura B (principales) | 36 | 14 | 39% | 28% | +8.45 u en 36 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Los Angeles Lakers @ Minnesota Timberwolves + Chicago Bulls @ San Antonio Spurs

Probabilidad de acertar los dos bet builders: **25%** (1 de cada 4); cuota justa **4.00**.

**Los Angeles Lakers @ Minnesota Timberwolves** — acertar las 4: **50%**, cuota justa 2.00

- Jaden McDaniels 1+ triples (76%; esperado 1.5; últ. 10: 8/10)
- Jonathan Kuminga 1+ triples (78%; esperado 1.6; últ. 10: 9/10)
- Ayo Dosunmu 1+ triples (84%; esperado 2.3; últ. 10: 8/10)

**Chicago Bulls @ San Antonio Spurs** — acertar las 4: **50%**, cuota justa 2.00

- Devin Vassell 2+ asistencias (74%; esperado 3.1; últ. 10: 8/10)
- Jalen Smith 1+ triples (81%; esperado 2.0; últ. 10: 8/10)
- Matas Buzelis 1+ triples (83%; esperado 2.1; últ. 10: 8/10)

**Houston Rockets @ Memphis Grizzlies** — acertar las 4: **47%**, cuota justa 2.15

- Kevin Durant 3+ asistencias (72%; esperado 3.9; últ. 10: 8/10)
- Jaylen Wells 1+ triples (78%; esperado 1.6; últ. 10: 10/10)
- Jabari Smith Jr. 1+ triples (82%; esperado 2.0; últ. 10: 8/10)

**Orlando Magic @ Brooklyn Nets** — acertar las 4: **42%**, cuota justa 2.36

- Julius Randle 3+ asistencias (75%; esperado 4.0; últ. 10: 9/10)
- Mikel Brown Jr. 2+ triples (74%; esperado 2.9; últ. 10: 7/10)
- Jalen Suggs 1+ triples (76%; esperado 1.7; últ. 10: 8/10)

**New York Knicks @ Washington Wizards** — acertar las 4: **34%**, cuota justa 2.97

- Kyshawn George 3+ asistencias (72%; esperado 3.9; últ. 10: 8/10)
- Karl-Anthony Towns 3+ asistencias (74%; esperado 4.1; últ. 10: 7/10)
- AJ Dybantsa 2+ asistencias (77%; esperado 2.9; últ. 10: 9/10)
- Mikal Bridges 1+ triples (81%; esperado 1.9; últ. 10: 9/10)

**Golden State Warriors @ Toronto Raptors** — acertar las 4: **33%**, cuota justa 3.00

- Brandin Podziemski 15+ puntos (73%; esperado 19.7; últ. 10: 7/10)
- Immanuel Quickley 2+ triples (73%; esperado 2.9; últ. 10: 6/10)
- RJ Barrett 1+ triples (74%; esperado 1.6; últ. 10: 7/10)
- Yaxel Lendeborg 1+ triples (82%; esperado 2.6; últ. 10: 7/10)

**Sacramento Kings @ New Orleans Pelicans** — acertar las 4: **32%**, cuota justa 3.08

- Jeremiah Fears 4+ asistencias (75%; esperado 5.4; últ. 10: 8/10)
- Zion Williamson 22+ puntos (77%; esperado 26.0; últ. 10: 9/10)
- Zach LaVine 2+ triples (74%; esperado 2.8; últ. 10: 8/10)
- Yves Missi 5+ rebotes (75%; esperado 6.9; últ. 10: 9/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Utah Jazz @ Boston Celtics | **Derrick White: más de 3.5 asistencias** | **80%** | 1.25 | 6.4 | 8/10 |
| Golden State Warriors @ Toronto Raptors | **Brandin Podziemski: más de 22.5 pts+reb+ast** | **78%** | 1.27 | 30.5 | 7/10 |
| Sacramento Kings @ New Orleans Pelicans | **Zion Williamson: más de 21.5 puntos** | **77%** | 1.30 | 26.0 | 9/10 |
| Oklahoma City Thunder @ Charlotte Hornets | **Shai Gilgeous-Alexander: más de 36.5 pts+reb+ast** | **76%** | 1.31 | 41.9 | 9/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **63%** |
| 3 | **48%** |
| 4 | **37%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Golden State Warriors @ Toronto Raptors | **Jakob Poeltl: más de 0.5 robos**<br>el rival concede +4% de robos por minuto a pívots (defensa débil); ajuste aplicado +4% | **72%** | 1.47 | 8/10 | 17/24 |
| Utah Jazz @ Boston Celtics | **Derrick White: más de 0.5 robos**<br>el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +16% | **71%** | 1.48 | 10/10 | 22/26 |
| Cleveland Cavaliers @ Detroit Pistons | **Daniss Jenkins: menos de 1.5 robos**<br>el rival concede -3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -3% | **70%** | 1.43 | 7/10 | 18/26 |
| Orlando Magic @ Brooklyn Nets | **Day'Ron Sharpe: más de 0.5 tapones**<br>el rival concede +8% de tapones por minuto a pívots (defensa débil); ajuste aplicado +8% | **70%** | 1.46 | 9/10 | 19/26 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **51%** | 2.17 |
| 3 | **36%** | 3.10 |
| 4 | **25%** | 4.51 |

**Jakob Poeltl: más de 0.5 robos** (72%):

- La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 3 de 5, con 1.8 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 15%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- El rival no tiene a Draymond Green (1.0 robos por partido)
- Minutos: 33 esperados (titular, ±3)

**Derrick White: más de 0.5 robos** (71%):

- La pasó en 22 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 15 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 13%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 31 esperados (titular, ±3)

**Daniss Jenkins: menos de 1.5 robos** (70%):

- La pasó en 18 de 26 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 10 de 12, con 0.8 de media (últimos 60 partidos)
- El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.4 balones por partido con él en pista y robó el 9%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 33 esperados (titular, ±3)

**Day'Ron Sharpe: más de 0.5 tapones** (70%):

- La pasó en 19 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #8 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de tapón (últimos 10): 26.7 tiros de 2 del rival por partido con él en pista; taponó el 5.6%
- El rival es #17 de 30 en tiros de 2 por partido (#1 = el que más; 50.6)
- El 50% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #5 de 30
- El rival no tiene a Franz Wagner (0.7 tapones por partido)
- Minutos: 30 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Golden State Warriors @ Toronto Raptors | **Jakob Poeltl: más de 0.5 robos** | **72%** | 77% | 65% | 1.5 ± 1.2 | 8/10 | 17/24 | - | 1.47 (68%) |
| Utah Jazz @ Boston Celtics | **Derrick White: más de 0.5 robos** | **71%** | 76% | 63% | 1.3 ± 1.2 | 10/10 | 22/26 | 0, 3 | 1.48 (68%) |
| Utah Jazz @ Boston Celtics | **Neemias Queta: más de 1.5 asistencias** | **70%** | 77% | 59% | 3.1 ± 1.8 | 8/10 | 17/26 | 0, 1 | 1.58 (63%) |
| Cleveland Cavaliers @ Detroit Pistons | **Daniss Jenkins: menos de 1.5 robos** | **70%** | 73% | 65% | 1.0 ± 1.0 | 7/10 | 18/26 | 0, 0, 0, 0, 4 | 1.43 (70%) |
| Orlando Magic @ Brooklyn Nets | **Day'Ron Sharpe: más de 0.5 tapones** | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 19/26 | 1, 0, 0, 0 | 1.46 (69%) |
| LA Clippers @ Miami Heat | **Davion Mitchell: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 7/10 | 17/26 | 4, 2, 3 | 1.44 (70%) |
| LA Clippers @ Miami Heat | **Giannis Antetokounmpo: menos de 1.5 tapones** | **67%** | 68% | 65% | 1.1 ± 1.0 | 7/10 | 16/24 | 3 | 1.41 (71%) |
| New York Knicks @ Washington Wizards | **Anthony Davis: más de 0.5 robos** | **67%** | 66% | 67% | 1.0 ± 1.0 | 7/10 | 20/24 | 1 | 1.42 (71%) |
| Phoenix Suns @ Milwaukee Bucks | **Dillon Brooks: más de 1.5 triples** | **67%** | 70% | 61% | 2.6 ± 1.6 | 7/10 | 17/26 | - | 1.54 (65%) |
| Sacramento Kings @ New Orleans Pelicans | **Michael Porter Jr.: más de 0.5 robos** | **67%** | 69% | 63% | 1.1 ± 1.1 | 7/10 | 18/25 | 1 | 1.51 (66%) |
| Sacramento Kings @ New Orleans Pelicans | **Jalen Green: más de 0.5 robos** | **66%** | 67% | 65% | 1.0 ± 1.0 | 8/10 | 16/25 | 2, 1, 4 | 1.47 (68%) |
| New York Knicks @ Washington Wizards | **Josh Hart: más de 0.5 robos** | **66%** | 67% | 66% | 1.3 ± 1.3 | 7/10 | 15/22 | 0, 2, 0, 0 | 1.42 (71%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.17, probabilidad de acertar todas **51%** (1 de cada 2)

- Jakob Poeltl: más de 0.5 robos (72%, cuota 1.47) — Golden State Warriors @ Toronto Raptors — 4 factores a favor, 0 en contra
  - La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
  - Con 29+ minutos (hoy se esperan 33): 6 de 8 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a pívots: 8 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 29+ minutos: 3 de 5, con 1.8 de media (últimos 60 partidos)
  - El rival es #11 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +4% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 15%
  - El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
  - El rival no tiene a Draymond Green (1.0 robos por partido)
  - Minutos: 33 esperados (titular, ±3)
- Derrick White: más de 0.5 robos (71%, cuota 1.48) — Utah Jazz @ Boston Celtics — 4 factores a favor, 0 en contra
  - La pasó en 22 de 26 esta temporada (falló con 0, 0, 0, 0)
  - Con 27+ minutos (hoy se esperan 31): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 27+ minutos: 15 de 16, con 1.2 de media (últimos 60 partidos)
  - El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 13%
  - El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
  - El rival no tiene a Darryn Peterson (1.3 robos por partido)
  - Minutos: 31 esperados (titular, ±3)

**Segura, cuota 3+ (3 patas):** cuota 3.10, probabilidad de acertar todas **36%** (1 de cada 3)

- Jakob Poeltl: más de 0.5 robos (72%, cuota 1.47) — Golden State Warriors @ Toronto Raptors — 4 factores a favor, 0 en contra
  - La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
  - Con 29+ minutos (hoy se esperan 33): 6 de 8 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a pívots: 8 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 29+ minutos: 3 de 5, con 1.8 de media (últimos 60 partidos)
  - El rival es #11 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +4% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 15%
  - El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
  - El rival no tiene a Draymond Green (1.0 robos por partido)
  - Minutos: 33 esperados (titular, ±3)
- Derrick White: más de 0.5 robos (71%, cuota 1.48) — Utah Jazz @ Boston Celtics — 4 factores a favor, 0 en contra
  - La pasó en 22 de 26 esta temporada (falló con 0, 0, 0, 0)
  - Con 27+ minutos (hoy se esperan 31): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 27+ minutos: 15 de 16, con 1.2 de media (últimos 60 partidos)
  - El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 13%
  - El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
  - El rival no tiene a Darryn Peterson (1.3 robos por partido)
  - Minutos: 31 esperados (titular, ±3)
- Daniss Jenkins: menos de 1.5 robos (70%, cuota 1.43) — Cleveland Cavaliers @ Detroit Pistons — 5 factores a favor, 0 en contra
  - La pasó en 18 de 26 esta temporada (falló con 2, 2, 2, 2)
  - Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 29+ minutos: 10 de 12, con 0.8 de media (últimos 60 partidos)
  - El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.4 balones por partido con él en pista y robó el 9%
  - El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
  - Minutos: 33 esperados (titular, ±3)

**Segura, cuota 5+ (4 patas):** cuota 5.10, probabilidad de acertar todas **24%** (1 de cada 4)

- Jakob Poeltl: más de 0.5 robos (72%, cuota 1.47) — Golden State Warriors @ Toronto Raptors — 4 factores a favor, 0 en contra
  - La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
  - Con 29+ minutos (hoy se esperan 33): 6 de 8 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a pívots: 8 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 29+ minutos: 3 de 5, con 1.8 de media (últimos 60 partidos)
  - El rival es #11 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +4% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 15%
  - El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
  - El rival no tiene a Draymond Green (1.0 robos por partido)
  - Minutos: 33 esperados (titular, ±3)
- Neemias Queta: más de 1.5 asistencias (70%, cuota 1.58) — Utah Jazz @ Boston Celtics — 5 factores a favor, 1 en contra
  - La pasó en 17 de 26 esta temporada (falló con 0, 0, 1, 1)
  - Con 21+ minutos (hoy se esperan 25): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a pívots: 8 de 13 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 21+ minutos: 11 de 16, con 2.7 de media (últimos 60 partidos)
  - El rival es #6 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
  - Asistencias esperadas: 2.5 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.0%
  - Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Darryn Peterson (3.9 asistencias por partido)
  - Minutos: 25 esperados (titular, ±3)
- Daniss Jenkins: menos de 1.5 robos (70%, cuota 1.43) — Cleveland Cavaliers @ Detroit Pistons — 5 factores a favor, 0 en contra
  - La pasó en 18 de 26 esta temporada (falló con 2, 2, 2, 2)
  - Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 29+ minutos: 10 de 12, con 0.8 de media (últimos 60 partidos)
  - El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.4 balones por partido con él en pista y robó el 9%
  - El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
  - Minutos: 33 esperados (titular, ±3)
- Dillon Brooks: más de 1.5 triples (67%, cuota 1.54) — Phoenix Suns @ Milwaukee Bucks — 5 factores a favor, 0 en contra
  - La pasó en 17 de 26 esta temporada (falló con 1, 0, 0, 0)
  - Con 28+ minutos (hoy se esperan 32): 8 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 7 de 15 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 28+ minutos: 8 de 12, con 2.8 de media (últimos 60 partidos)
  - El rival es #1 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
  - Su zona principal es triple frontal (31% de sus tiros, 37% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
  - Cómo tira (últimos 15): creado 34% (46% de acierto), recibe y tira 26% (54% de acierto), poste 19% (49% de acierto); en creado el rival es #1 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 0.94 de media)
  - Oportunidades: 5.9 triples intentados esperados al 39%
  - El rival no tiene a Kyle Kuzma (2.1 triples por partido), Jaime Jaquez Jr. (1.2 triples por partido)
  - Minutos: 32 esperados (titular, ±3)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Utah Jazz @ Boston Celtics | Derrick White | **más de 3.5 asistencias** | **80%** | 1.25 | 6.4 | 8/10 |
| Golden State Warriors @ Toronto Raptors | Brandin Podziemski | **más de 22.5 pts+reb+ast** | **78%** | 1.27 | 30.5 | 7/10 |
| Golden State Warriors @ Toronto Raptors | Jakob Poeltl | **más de 6.5 rebotes** | **78%** | 1.29 | 9.8 | 8/10 |
| Sacramento Kings @ New Orleans Pelicans | Zion Williamson | **más de 21.5 puntos** | **77%** | 1.30 | 26.0 | 9/10 |
| Golden State Warriors @ Toronto Raptors | Brandin Podziemski | **más de 13.5 puntos** | **77%** | 1.30 | 19.7 | 7/10 |
| Oklahoma City Thunder @ Charlotte Hornets | Shai Gilgeous-Alexander | **más de 36.5 pts+reb+ast** | **76%** | 1.31 | 41.9 | 9/10 |
| Utah Jazz @ Boston Celtics | Jayson Tatum | **más de 38.5 pts+reb+ast** | **76%** | 1.31 | 46.1 | 7/10 |
| Orlando Magic @ Brooklyn Nets | Julius Randle | **más de 28.5 pts+reb+ast** | **76%** | 1.31 | 33.2 | 10/10 |
| Sacramento Kings @ New Orleans Pelicans | Zion Williamson | **más de 29.5 pts+reb+ast** | **75%** | 1.33 | 35.4 | 7/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Oklahoma City Thunder @ Charlotte Hornets | **Aday Mara: menos de 0.5 triples** ⚠️ suplente | **78%** | 86% | 66% | 0.1 ± 0.3 | 10/10 | 20/21 | - | 1.04 (96%) |
| Houston Rockets @ Memphis Grizzlies | **Kris Murray: más de 0.5 robos** | **73%** | 77% | 66% | 1.6 ± 1.3 | 8/10 | 14/24 | 0 | 1.43 (70%) |
| Golden State Warriors @ Toronto Raptors | **Jakob Poeltl: más de 0.5 robos** | **72%** | 77% | 65% | 1.5 ± 1.2 | 8/10 | 17/24 | - | 1.47 (68%) |
| Oklahoma City Thunder @ Charlotte Hornets | **Kenrich Williams: más de 9.5 pts+ast** ⚠️ suplente | **71%** | 86% | 50% | 17.1 ± 4.9 | 5/10 | 14/26 | 10 | 1.87 (53%) |
| Houston Rockets @ Memphis Grizzlies | **Amen Thompson: menos de 1.5 robos** | **71%** | 75% | 65% | 1.0 ± 1.0 | 8/10 | 22/26 | 2, 1, 2 | 1.44 (70%) |
| Utah Jazz @ Boston Celtics | **Derrick White: más de 0.5 robos** | **71%** | 76% | 63% | 1.3 ± 1.2 | 10/10 | 22/26 | 0, 3 | 1.48 (68%) |
| LA Clippers @ Miami Heat | **Kobe Sanders: menos de 3.5 rebotes** ⚠️ suplente | **71%** | 79% | 59% | 2.1 ± 1.8 | 9/10 | 18/24 | 2, 4 | 1.59 (63%) |
| Utah Jazz @ Boston Celtics | **Neemias Queta: más de 1.5 asistencias** | **70%** | 77% | 59% | 3.1 ± 1.8 | 8/10 | 17/26 | 0, 1 | 1.58 (63%) |
| Cleveland Cavaliers @ Detroit Pistons | **Daniss Jenkins: menos de 1.5 robos** | **70%** | 73% | 65% | 1.0 ± 1.0 | 7/10 | 18/26 | 0, 0, 0, 0, 4 | 1.43 (70%) |
| Orlando Magic @ Brooklyn Nets | **Day'Ron Sharpe: más de 0.5 tapones** | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 19/26 | 1, 0, 0, 0 | 1.46 (69%) |
| Chicago Bulls @ San Antonio Spurs | **Carter Bryant: más de 0.5 triples** ⚠️ suplente | **70%** | 74% | 64% | 1.6 ± 1.3 | 8/10 | 17/28 | 2, 0, 0 | 1.46 (69%) |
| LA Clippers @ Miami Heat | **Kobe Sanders: menos de 9.5 puntos** ⚠️ suplente | **69%** | 80% | 53% | 6.2 ± 4.7 | 10/10 | 21/24 | 4, 10 | 1.77 (57%) |
| Utah Jazz @ Boston Celtics | **Sam Hauser: más de 0.5 asistencias** ⚠️ suplente | **69%** | 75% | 61% | 1.6 ± 1.4 | 7/10 | 20/28 | 0, 1 | 1.51 (66%) |
| LA Clippers @ Miami Heat | **Kobe Sanders: menos de 12.5 pts+reb** ⚠️ suplente | **69%** | 81% | 51% | 8.3 ± 5.5 | 10/10 | 20/24 | 6, 14 | 1.83 (55%) |
| Oklahoma City Thunder @ Charlotte Hornets | **Dennis Schroder: menos de 1.5 triples** ⚠️ suplente | **69%** | 76% | 59% | 0.9 ± 1.0 | 8/10 | 11/14 | 1, 2, 0, 0 | 1.58 (63%) |
| Utah Jazz @ Boston Celtics | **Jayson Tatum: más de 0.5 robos** | **69%** | 71% | 65% | 1.5 ± 1.3 | 6/10 | 14/25 | - | 1.44 (70%) |
| Chicago Bulls @ San Antonio Spurs | **Dylan Harper: menos de 1.5 triples** | **69%** | 70% | 66% | 1.0 ± 1.1 | 7/10 | 15/22 | 2, 1 | 1.42 (71%) |
| Oklahoma City Thunder @ Charlotte Hornets | **Kenrich Williams: más de 14.5 pts+reb+ast** ⚠️ suplente | **69%** | 81% | 50% | 22.3 ± 6.0 | 5/10 | 12/26 | 13 | 1.90 (53%) |
| LA Clippers @ Miami Heat | **Davion Mitchell: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 7/10 | 17/26 | 4, 2, 3 | 1.44 (70%) |
| Cleveland Cavaliers @ Detroit Pistons | **Thomas Bryant: más de 4.5 puntos** ⚠️ suplente | **68%** | 72% | 63% | 6.7 ± 3.4 | 7/10 | 14/18 | 0, 0, 4, 9, 13 | 1.50 (67%) |
| New York Knicks @ Washington Wizards | **Mikal Bridges: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 6/10 | 17/27 | 2, 0, 0 | 1.44 (69%) |
| Golden State Warriors @ Toronto Raptors | **Allen Graves: menos de 1.5 asistencias** | **68%** | 74% | 60% | 1.0 ± 1.2 | 9/10 | 22/26 | - | 1.51 (66%) |
| Oklahoma City Thunder @ Charlotte Hornets | **Isaiah Hartenstein: más de 0.5 robos** | **68%** | 73% | 61% | 1.4 ± 1.2 | 6/10 | 15/24 | 1 | 1.56 (64%) |
| Oklahoma City Thunder @ Charlotte Hornets | **Kenrich Williams: más de 8.5 puntos** ⚠️ suplente | **68%** | 80% | 49% | 14.1 ± 4.7 | 6/10 | 13/26 | 8 | 1.91 (52%) |
| Orlando Magic @ Brooklyn Nets | **Desmond Bane: más de 0.5 robos** | **67%** | 69% | 65% | 1.2 ± 1.2 | 6/10 | 16/24 | 5, 4, 2, 0 | 1.46 (69%) |
| Los Angeles Lakers @ Minnesota Timberwolves | **Rudy Gobert: menos de 1.5 tapones** | **67%** | 72% | 61% | 1.0 ± 1.1 | 7/10 | 19/26 | 0, 0, 2, 0 | 1.54 (65%) |
| Sacramento Kings @ New Orleans Pelicans | **Derik Queen: más de 0.5 tapones** ⚠️ suplente | **67%** | 71% | 62% | 1.2 ± 1.1 | 10/10 | 20/28 | 2, 1, 0, 1, 1 | 1.54 (65%) |
| LA Clippers @ Miami Heat | **Kobe Sanders: menos de 2.5 asistencias** ⚠️ suplente | **67%** | 73% | 58% | 1.7 ± 1.7 | 10/10 | 17/24 | 1, 2 | 1.61 (62%) |
| LA Clippers @ Miami Heat | **Pelle Larsson: más de 0.5 robos** | **67%** | 69% | 64% | 1.2 ± 1.1 | 6/10 | 17/22 | 1, 0, 3 | 1.49 (67%) |
| LA Clippers @ Miami Heat | **Kobe Sanders: menos de 14.5 pts+reb+ast** ⚠️ suplente | **67%** | 79% | 49% | 10.0 ± 6.2 | 10/10 | 20/24 | 7, 16 | 1.91 (52%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **57%**
- 3 selecciones: **41%**
- 4 selecciones: **29%**
- 5 selecciones: **21%**
- 6 selecciones: **14%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Aday Mara: menos de 0.5 triples (78%) — Oklahoma City Thunder @ Charlotte Hornets

**¿Por qué 0.1 triples?** (línea 0.5; 28.6 minutos esperados)

En corto:

- La pasó en 20 de 21 esta temporada; los fallos, en partidos raros (paliza de 39)
- Con 25+ minutos (hoy se esperan 29): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 4 de 5, con 0.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +22% frente a la media)
- Su zona principal es triple frontal (2% de sus tiros, 38% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): corte 27% (75% de acierto), palmeo 24% (62% de acierto), penetración 21% (57% de acierto); en corte el rival es #16 de 30 en lo que deja (#1 = el que más; 1.52 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.3 triples intentados esperados al 39%
- El rival no tiene a Coby White (3.5 triples por partido)
- Minutos: 29 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 4 en contra):

- ❌ Minutos: 28.6 esperados (suplente, ±3.9).
- ✅ Forma: 0.0 en sus últimos 5, 0.0 esta temporada (21 partidos) (línea 0.5).
- ➖ Cómo produce triples: 0.3 triples intentados (su ritmo 0.5 por 36'; el rival concede -2% de triples en su reparto) × 39% esperado.
- ❌ Defensa: el rival concede +22% de triples por minuto a pívots (defensa débil); ajuste aplicado +13%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ❌ Altura: mide 7'3", 4.8 pulgadas más que los pívots del rival (+1.7% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Coby White (titular); +1.7% en esta estadística.
- ⚠️ sin Alex Caruso (4 partidos): 24.5 min vs 23.4 con él; reb +5%/min, ast -10%/min.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **0.1** (por componentes 0.1 · por tasa por minuto y defensa rival 0.1): 0.3 triples intentados (su ritmo 0.5 por 36'; el rival concede -2% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 27.1 | 23.6 | - | - |
| Triples anotados | 0.0 | 0.0 | 0.0 | - | - |
| Triples intentados | 0.0 | 0.0 | 0.0 | - | - |
| % triples | - | - | 100.0% | - | - |

#### Kris Murray: más de 0.5 robos (73%) — Houston Rockets @ Memphis Grizzlies

**¿Por qué 1.6 robos?** (línea 0.5; 28.3 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 2 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 16%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.3 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (24 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 15.8% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias -0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.6** (por componentes 1.3 · por tasa por minuto y defensa rival 1.6): roba el 15.8% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 28.9 | 18.9 | 21.9 | 22.0 |
| Robos | 0.8 | 1.3 | 1.0 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 11.8% | 16.2% | 18.0% | 11.8% | 0.0% |

#### Jakob Poeltl: más de 0.5 robos (72%) — Golden State Warriors @ Toronto Raptors

**¿Por qué 1.5 robos?** (línea 0.5; 32.6 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 3 de 5, con 1.8 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 15%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- El rival no tiene a Draymond Green (1.0 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 32.6 esperados (titular, ±3.2).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (24 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.0% de las pérdidas del rival en pista × 17.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a pívots (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, asistencias +12%).
- ⚠️ sin Scottie Barnes (7 partidos): 29.1 min vs 24.5 con él.
- ⚠️ Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.5** (por componentes 1.5 · por tasa por minuto y defensa rival 1.4): roba el 13.0% de las pérdidas del rival en pista × 17.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 29.7 | 26.3 | 24.3 | - |
| Robos | 1.2 | 1.2 | 1.0 | 0.9 | - |
| % de las pérdidas del rival que roba | 17.6% | 14.8% | 13.3% | 11.6% | - |

#### Kenrich Williams: más de 9.5 pts+ast (71%) — Oklahoma City Thunder @ Charlotte Hornets

**¿Por qué 17.1 pts+ast?** (línea 9.5; 29.4 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 9, 8, 9, 9)
- Con 25+ minutos (hoy se esperan 29): 6 de 7 en sus últimos 15
- Hoy juega más que de costumbre (29 min frente a 25): con 25+ minutos, esta temporada y la pasada, la pasó 16 de 17 (94%)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 6 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 4 de 4, con 14.2 de media (últimos 60 partidos)
- El rival es #27 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple frontal (38% de sus tiros, 38% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Su segunda zona es bajo el aro (29% de sus tiros, 65% de acierto); el rival es #15 de 30 en acierto que deja ahí (68%, liga 67%)
- El rival es #24 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -9% frente a la media)
- Puntería: en sus últimos 10 metió el 94% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 47% (32% de acierto), penetración 22% (55% de acierto), creado 16% (33% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.15 puntos por tiro frente a 1.07 de media)
- Oportunidades: 11.6 tiros de campo y 1.7 libres esperados (1.12 puntos por tiro)
- Transición: el rival concede 13.2 puntos por partido al contraataque (#17 de 30, #1 = el que más); él anota 1.6 así por partido (ajuste aplicado -0.9%)
- El rival no tiene a Coby White (27.1 pts+ast por partido)
- Minutos: 29 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 29.4 esperados (suplente, ±3.0).
- ➖ Forma: 9.4 en sus últimos 5, 9.8 esta temporada (26 partidos), 7.1 la temporada pasada (línea 9.5).
- ➖ Cómo produce puntos: 11.6 tiros de campo (su ritmo 11.9 por 36'; el rival concede -3% de tiros) × 1.12 puntos por tiro [triple frontal 38% de sus tiros al 38% (rival concede 37%, liga 35%); bajo el aro 29% de sus tiros al 65% (rival concede 68%, liga 67%); triple de esquina 13% de sus tiros al 39% (rival concede 38%, liga 38%); pintura 12% de sus tiros al 36% (rival concede 44%, liga 45%)] + 1.7 tiros libres × 67%.
- ➖ Cómo produce asistencias: asiste el 9.6% de las canastas de sus compañeros en pista × 20.1 canastas de compañeros esperadas (su equipo 41.5 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -5% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ✅ Altura: mide 6'7", 3.9 pulgadas más que los bases/escoltas del rival (+0.8% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 10 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ✅ Bajas del rival: sin Coby White (titular); +1.6% en esta estadística.
- ⚠️ sin Alex Caruso (27 partidos): 22.2 min vs 13.8 con él; pts +20%/min, ast +32%/min.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **14.1** (por componentes 14.2 · por tasa por minuto y defensa rival 13.6): 11.6 tiros de campo (su ritmo 11.9 por 36'; el rival concede -3% de tiros) × 1.12 puntos por tiro [triple frontal 38% de sus tiros al 38% (rival concede 37%, liga 35%); bajo el aro 29% de sus tiros al 65% (rival concede 68%, liga 67%); triple de esquina 13% de sus tiros al 39% (rival concede 38%, liga 38%); pintura 12% de sus tiros al 36% (rival concede 44%, liga 45%)] + 1.7 tiros libres × 67%.
- Asistencias **3.0** (por componentes 2.5 · por tasa por minuto y defensa rival 2.9): asiste el 9.6% de las canastas de sus compañeros en pista × 20.1 canastas de compañeros esperadas (su equipo 41.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.6 | 24.8 | 22.4 | 13.8 | 17.0 |
| Puntos | 7.8 | 10.1 | 8.3 | 5.9 | 8.0 |
| Tiros de campo intentados | 8.6 | 9.1 | 7.1 | 4.9 | 6.0 |
| % tiros de campo | 30.2% | 40.7% | 43.2% | 46.5% | 50.0% |
| Triples intentados | 5.6 | 5.4 | 4.0 | 2.2 | 3.0 |
| % triples | 32.1% | 38.9% | 39.4% | 37.8% | 66.7% |
| Tiros libres intentados | 2.0 | 1.3 | 1.0 | 0.8 | 2.0 |
| % tiros libres | 40.0% | 46.2% | 59.3% | 66.1% | 0.0% |
| Jugadas que usa por 36 min | 14.2 | 15.2 | 12.9 | 15.4 | 14.6 |
| Asistencias | 1.6 | 1.4 | 1.5 | 1.3 | 2.0 |
| % de las canastas de compañeros que asiste | 7.7% | 7.0% | 8.2% | 11.4% | 18.2% |
| Pérdidas por jugada | 6.0% | 7.6% | 5.7% | 11.3% | 0.0% |

#### Amen Thompson: menos de 1.5 robos (71%) — Houston Rockets @ Memphis Grizzlies

**¿Por qué 1.0 robos?** (línea 1.5; 32.0 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 6 de 9, con 1.3 de media (últimos 60 partidos)
- El rival es #14 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 9%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.6 por partido)
- Minutos: 32 esperados (titular, ±8)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 32.0 esperados (titular, ±7.7).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (26 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.3% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 1, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: minutos inestables.
- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 11.3% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 32.4 | 32.6 | 37.9 | 40.3 |
| Robos | 0.8 | 0.7 | 0.9 | 1.5 | 1.7 |
| % de las pérdidas del rival que roba | 8.5% | 8.6% | 10.3% | 14.9% | 14.3% |

#### Derrick White: más de 0.5 robos (71%) — Utah Jazz @ Boston Celtics

**¿Por qué 1.3 robos?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 15 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 13%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +16%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ sin Payton Pritchard (4 partidos): 33.0 min vs 33.3 con él; pts +14%/min, ast +20%/min.
- ⚠️ partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 12.0% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 31.3 | 30.5 | 34.2 | 34.5 |
| Robos | 1.2 | 1.2 | 1.2 | 1.1 | 1.5 |
| % de las pérdidas del rival que roba | 13.6% | 12.9% | 11.9% | 13.2% | 14.3% |

#### Kobe Sanders: menos de 3.5 rebotes (71%) — LA Clippers @ Miami Heat

**¿Por qué 2.1 rebotes?** (línea 3.5; 15.8 minutos esperados)

En corto:

- La pasó en 18 de 24 esta temporada (falló con 5, 6, 4, 4)
- Con 12+ minutos (hoy se esperan 16): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 12+ minutos: 14 de 20, con 2.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #3 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #11 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 13.3 tiros fallados del rival y 15.9 de su equipo por partido; se queda el 11% y el 2%; el rival falla 46.7 tiros por partido (#22 de 30, #1 = el que más falla)
- Minutos: 16 esperados (suplente, ±8)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 15.8 esperados (suplente, ±8.1).
- ✅ Forma: 2.6 en sus últimos 5, 2.3 esta temporada (24 partidos), 2.3 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 1.6 = captura el 10.3% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 33% del partido; ofensivos 0.4 = 2.5% de los fallos de su equipo × 45.9.
- ❌ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ❌ Altura: mide 6'8", 5.1 pulgadas más que los bases/escoltas del rival (+1.8% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 4 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente, minutos inestables.
- Rebotes **2.1** (por componentes 2.0 · por tasa por minuto y defensa rival 2.1): defensivos 1.6 = captura el 10.3% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 33% del partido; ofensivos 0.4 = 2.5% de los fallos de su equipo × 45.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.8 | 13.4 | 18.5 | 20.0 | 22.0 |
| Rebotes | 2.6 | 1.8 | 2.3 | 2.2 | 3.0 |
| % de los fallos del rival que captura | 12.6% | 11.3% | 10.4% | 9.2% | 5.8% |
| % de los fallos de su equipo que captura | 1.9% | 1.9% | 2.7% | 2.3% | 5.9% |

#### Neemias Queta: más de 1.5 asistencias (70%) — Utah Jazz @ Boston Celtics

**¿Por qué 3.1 asistencias?** (línea 1.5; 25.1 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 0, 0, 1, 1)
- Con 21+ minutos (hoy se esperan 25): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 11 de 16, con 2.7 de media (últimos 60 partidos)
- El rival es #6 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Asistencias esperadas: 2.5 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.0%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- El rival no tiene a Darryn Peterson (3.9 asistencias por partido)
- Minutos: 25 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 25.1 esperados (titular, ±3.5).
- ✅ Forma: 3.6 en sus últimos 5, 2.2 esta temporada (26 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.3% de las canastas de sus compañeros en pista × 16.7 canastas de compañeros esperadas (su equipo 42.7 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +7% de asistencias por minuto a pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 1 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Darryn Peterson (titular); +1.5% en esta estadística.
- ⚠️ sin Payton Pritchard (4 partidos): 24.5 min vs 24.8 con él; pts +12%/min, ast +27%/min.

- Asistencias **3.1** (por componentes 2.6 · por tasa por minuto y defensa rival 3.2): asiste el 12.3% de las canastas de sus compañeros en pista × 16.7 canastas de compañeros esperadas (su equipo 42.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.6 | 24.7 | 23.8 | 25.0 | 27.5 |
| Asistencias | 3.6 | 2.5 | 2.2 | 1.6 | 0.5 |
| % de las canastas de compañeros que asiste | 19.7% | 14.0% | 12.8% | 8.1% | 2.3% |
| Pérdidas por jugada | 14.1% | 20.7% | 17.8% | 11.5% | 19.6% |

#### Daniss Jenkins: menos de 1.5 robos (70%) — Cleveland Cavaliers @ Detroit Pistons

**¿Por qué 1.0 robos?** (línea 1.5; 32.8 minutos esperados)

En corto:

- La pasó en 18 de 26 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 10 de 12, con 0.8 de media (últimos 60 partidos)
- El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.4 balones por partido con él en pista y robó el 9%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.8 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (26 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -3%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0, 4 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -4%, asistencias +20%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 9.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 32.9 | 31.4 | 20.3 | 26.6 |
| Robos | 0.8 | 0.9 | 1.0 | 0.8 | 0.8 |
| % de las pérdidas del rival que roba | 8.7% | 8.7% | 9.2% | 11.4% | 9.3% |

#### Day'Ron Sharpe: más de 0.5 tapones (70%) — Orlando Magic @ Brooklyn Nets

**¿Por qué 1.4 tapones?** (línea 0.5; 29.5 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #8 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de tapón (últimos 10): 26.7 tiros de 2 del rival por partido con él en pista; taponó el 5.6%
- El rival es #17 de 30 en tiros de 2 por partido (#1 = el que más; 50.6)
- El 50% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #5 de 30
- El rival no tiene a Franz Wagner (0.7 tapones por partido)
- Minutos: 30 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 29.5 esperados (titular, ±3.6).
- ✅ Forma: 1.6 en sus últimos 5, 1.3 esta temporada (26 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.5% de los tiros de 2 del rival en pista × 49.2 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +8% de tapones por minuto a pívots (defensa débil); ajuste aplicado +8%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 0, 0, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): tapona el 4.5% de los tiros de 2 del rival en pista × 49.2 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 28.6 | 25.7 | 18.8 | 20.8 |
| Tapones | 1.6 | 1.5 | 1.3 | 0.4 | 0.2 |
| % de los tiros de 2 del rival que tapona | 6.1% | 5.6% | 5.0% | 2.1% | 1.2% |


## Oklahoma City Thunder @ Charlotte Hornets

Diferencia esperada: Oklahoma City Thunder por 3.5.

Parte de lesiones: Alex Caruso (Out); Coby White (Out); Chet Holmgren (Out); Jalen Williams (Out); Cason Wallace (Out); Kon Knueppel (Out); Thomas Sorber (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| OKC | Shai Gilgeous-Alexander | 31.1 | 31.2 | -3% | 5.3 | +2.9" |
| CHA | Naz Reid | 17.3 | 15.9 | -5% | 8.8 | -4.1" |
| CHA | Brandon Miller | 20.7 | 19.5 | -3% | 5.9 | -0.4" |
| OKC | Jared McCain | 15.6 | 15.7 | -2% | 4.1 | -0.1" |
| OKC | Ajay Mitchell | 17.2 | 17.9 | -2% | 4.1 | +0.9" |
| OKC | Isaiah Hartenstein | 10.4 | 6.7 | -3% | 10.0 | +1.8" |
| CHA | Moussa Diabate | 9.3 | 12.7 | -5% | 10.3 | +2.6" |
| OKC | Kenrich Williams | 14.1 | 10.1 | -2% | 5.2 | +3.9" |
| CHA | Grayson Allen | 14.9 | 12.4 | -3% | 3.4 | -2.0" |
| CHA | Dennis Schroder | 8.4 | 6.4 | -4% | 2.6 | -4.0" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Shai Gilgeous-Alexander | **más de 36.5 pts+reb+ast** | **76%** | 1.31 | 41.9 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Aday Mara: menos de 0.5 triples** ⚠️ suplente | **78%** | 86% | 66% | 0.1 ± 0.3 | 10/10 | 20/21 | - | 1.04 (96%) |
| **Kenrich Williams: más de 9.5 pts+ast** ⚠️ suplente | **71%** | 86% | 50% | 17.1 ± 4.9 | 5/10 | 14/26 | 10 | 1.87 (53%) |
| **Dennis Schroder: menos de 1.5 triples** ⚠️ suplente | **69%** | 76% | 59% | 0.9 ± 1.0 | 8/10 | 11/14 | 1, 2, 0, 0 | 1.58 (63%) |
| **Kenrich Williams: más de 14.5 pts+reb+ast** ⚠️ suplente | **69%** | 81% | 50% | 22.3 ± 6.0 | 5/10 | 12/26 | 13 | 1.90 (53%) |
| **Isaiah Hartenstein: más de 0.5 robos** | **68%** | 73% | 61% | 1.4 ± 1.2 | 6/10 | 15/24 | 1 | 1.56 (64%) |
| **Ajay Mitchell: menos de 1.5 robos** | **66%** | 67% | 64% | 1.3 ± 1.3 | 7/10 | 17/24 | 3, 1 | 1.46 (69%) |
| **Moussa Diabate: más de 1.5 asistencias** | **66%** | 69% | 61% | 2.4 ± 1.6 | 8/10 | 18/22 | 5, 4 | 1.54 (65%) |
| **Bennett Stirtz: más de 11.5 pts+reb+ast** ⚠️ suplente | **65%** | 74% | 51% | 17.8 ± 7.0 | 7/10 | 13/26 | - | 1.83 (55%) |

### Fichas de los jugadores destacados

#### Aday Mara (pívots) vs Charlotte Hornets

- Minutos esperados: **28.6** (± 3.9); 21 partidos en la base.
- sin Alex Caruso (4 partidos): 24.5 min vs 23.4 con él; reb +5%/min, ast -10%/min
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Aday Mara: menos de 0.5 triples** (78%). Con 80% de probabilidad: más de - / menos de 0.5.
- Defensa de Charlotte Hornets contra pívots en triples: +13% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 0.1 triples?** (línea 0.5; 28.6 minutos esperados)

En corto:

- La pasó en 20 de 21 esta temporada; los fallos, en partidos raros (paliza de 39)
- Con 25+ minutos (hoy se esperan 29): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 6 de 6 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 4 de 5, con 0.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +22% frente a la media)
- Su zona principal es triple frontal (2% de sus tiros, 38% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): corte 27% (75% de acierto), palmeo 24% (62% de acierto), penetración 21% (57% de acierto); en corte el rival es #16 de 30 en lo que deja (#1 = el que más; 1.52 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.3 triples intentados esperados al 39%
- El rival no tiene a Coby White (3.5 triples por partido)
- Minutos: 29 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 4 en contra):

- ❌ Minutos: 28.6 esperados (suplente, ±3.9).
- ✅ Forma: 0.0 en sus últimos 5, 0.0 esta temporada (21 partidos) (línea 0.5).
- ➖ Cómo produce triples: 0.3 triples intentados (su ritmo 0.5 por 36'; el rival concede -2% de triples en su reparto) × 39% esperado.
- ❌ Defensa: el rival concede +22% de triples por minuto a pívots (defensa débil); ajuste aplicado +13%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ❌ Altura: mide 7'3", 4.8 pulgadas más que los pívots del rival (+1.7% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Coby White (titular); +1.7% en esta estadística.
- ⚠️ sin Alex Caruso (4 partidos): 24.5 min vs 23.4 con él; reb +5%/min, ast -10%/min.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **0.1** (por componentes 0.1 · por tasa por minuto y defensa rival 0.1): 0.3 triples intentados (su ritmo 0.5 por 36'; el rival concede -2% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 27.1 | 23.6 | - | - |
| Triples anotados | 0.0 | 0.0 | 0.0 | - | - |
| Triples intentados | 0.0 | 0.0 | 0.0 | - | - |
| % triples | - | - | 100.0% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -26%, vs defensa media -10%, vs defensa débil +13%; rebotes: vs defensa fuerte -23%, vs defensa media -6%, vs defensa débil +12%; asistencias: vs defensa fuerte -5%, vs defensa media -28%, vs defensa débil +18%; triples: vs defensa fuerte -100%, vs defensa media -100%, vs defensa débil +165%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 66% | 70% | 67% | 68% |
| pintura | 28% | 49% | 45% | 44% |
| media distancia | 4% | 36% | 41% | 38% |
| triple frontal | 2% | 38% | 35% | 37% |
| triple de esquina | 0% | 38% | 38% | 38% |

#### Kenrich Williams (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **29.4** (± 3.0); 93 partidos en la base.
- sin Alex Caruso (27 partidos): 22.2 min vs 13.8 con él; pts +20%/min, ast +32%/min
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kenrich Williams: más de 9.5 pts+ast** (71%). Con 80% de probabilidad: más de 12.5 / menos de 21.5.
- Defensa de Charlotte Hornets contra bases/escoltas en pts+ast: -2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 17.1 pts+ast?** (línea 9.5; 29.4 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 9, 8, 9, 9)
- Con 25+ minutos (hoy se esperan 29): 6 de 7 en sus últimos 15
- Hoy juega más que de costumbre (29 min frente a 25): con 25+ minutos, esta temporada y la pasada, la pasó 16 de 17 (94%)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 6 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 4 de 4, con 14.2 de media (últimos 60 partidos)
- El rival es #27 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple frontal (38% de sus tiros, 38% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Su segunda zona es bajo el aro (29% de sus tiros, 65% de acierto); el rival es #15 de 30 en acierto que deja ahí (68%, liga 67%)
- El rival es #24 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -9% frente a la media)
- Puntería: en sus últimos 10 metió el 94% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 47% (32% de acierto), penetración 22% (55% de acierto), creado 16% (33% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.15 puntos por tiro frente a 1.07 de media)
- Oportunidades: 11.6 tiros de campo y 1.7 libres esperados (1.12 puntos por tiro)
- Transición: el rival concede 13.2 puntos por partido al contraataque (#17 de 30, #1 = el que más); él anota 1.6 así por partido (ajuste aplicado -0.9%)
- El rival no tiene a Coby White (27.1 pts+ast por partido)
- Minutos: 29 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 29.4 esperados (suplente, ±3.0).
- ➖ Forma: 9.4 en sus últimos 5, 9.8 esta temporada (26 partidos), 7.1 la temporada pasada (línea 9.5).
- ➖ Cómo produce puntos: 11.6 tiros de campo (su ritmo 11.9 por 36'; el rival concede -3% de tiros) × 1.12 puntos por tiro [triple frontal 38% de sus tiros al 38% (rival concede 37%, liga 35%); bajo el aro 29% de sus tiros al 65% (rival concede 68%, liga 67%); triple de esquina 13% de sus tiros al 39% (rival concede 38%, liga 38%); pintura 12% de sus tiros al 36% (rival concede 44%, liga 45%)] + 1.7 tiros libres × 67%.
- ➖ Cómo produce asistencias: asiste el 9.6% de las canastas de sus compañeros en pista × 20.1 canastas de compañeros esperadas (su equipo 41.5 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -5% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ✅ Altura: mide 6'7", 3.9 pulgadas más que los bases/escoltas del rival (+0.8% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 10 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ✅ Bajas del rival: sin Coby White (titular); +1.6% en esta estadística.
- ⚠️ sin Alex Caruso (27 partidos): 22.2 min vs 13.8 con él; pts +20%/min, ast +32%/min.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **14.1** (por componentes 14.2 · por tasa por minuto y defensa rival 13.6): 11.6 tiros de campo (su ritmo 11.9 por 36'; el rival concede -3% de tiros) × 1.12 puntos por tiro [triple frontal 38% de sus tiros al 38% (rival concede 37%, liga 35%); bajo el aro 29% de sus tiros al 65% (rival concede 68%, liga 67%); triple de esquina 13% de sus tiros al 39% (rival concede 38%, liga 38%); pintura 12% de sus tiros al 36% (rival concede 44%, liga 45%)] + 1.7 tiros libres × 67%.
- Asistencias **3.0** (por componentes 2.5 · por tasa por minuto y defensa rival 2.9): asiste el 9.6% de las canastas de sus compañeros en pista × 20.1 canastas de compañeros esperadas (su equipo 41.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.6 | 24.8 | 22.4 | 13.8 | 17.0 |
| Puntos | 7.8 | 10.1 | 8.3 | 5.9 | 8.0 |
| Tiros de campo intentados | 8.6 | 9.1 | 7.1 | 4.9 | 6.0 |
| % tiros de campo | 30.2% | 40.7% | 43.2% | 46.5% | 50.0% |
| Triples intentados | 5.6 | 5.4 | 4.0 | 2.2 | 3.0 |
| % triples | 32.1% | 38.9% | 39.4% | 37.8% | 66.7% |
| Tiros libres intentados | 2.0 | 1.3 | 1.0 | 0.8 | 2.0 |
| % tiros libres | 40.0% | 46.2% | 59.3% | 66.1% | 0.0% |
| Jugadas que usa por 36 min | 14.2 | 15.2 | 12.9 | 15.4 | 14.6 |
| Asistencias | 1.6 | 1.4 | 1.5 | 1.3 | 2.0 |
| % de las canastas de compañeros que asiste | 7.7% | 7.0% | 8.2% | 11.4% | 18.2% |
| Pérdidas por jugada | 6.0% | 7.6% | 5.7% | 11.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +14%, vs defensa media -10%, vs defensa débil -2%; rebotes: vs defensa fuerte -18%, vs defensa media +2%, vs defensa débil +13%; asistencias: vs defensa fuerte -14%, vs defensa media +13%, vs defensa débil +6%; triples: vs defensa fuerte +16%, vs defensa media -14%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 38% | 35% | 37% |
| bajo el aro | 29% | 65% | 67% | 68% |
| triple de esquina | 13% | 39% | 38% | 38% |
| pintura | 12% | 36% | 45% | 44% |
| media distancia | 8% | 37% | 41% | 38% |

#### Dennis Schroder (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **23.0** (± 6.0); 97 partidos en la base.
- sin Coby White, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -2%, asistencias +3%)
- sin Coby White (7 partidos): 32.4 min vs 17.9 con él
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dennis Schroder: menos de 1.5 triples** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 0.9 triples?** (línea 1.5; 23.0 minutos esperados)

En corto:

- La pasó en 11 de 14 esta temporada (falló con 2, 2, 3)
- Con 19+ minutos (hoy se esperan 23): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 19+ minutos: 6 de 8, con 1.1 de media (últimos 60 partidos)
- El rival es #5 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- Su zona principal es triple frontal (30% de sus tiros, 31% de acierto); el rival es #12 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 46% (42% de acierto), recibe y tira 32% (19% de acierto), creado 18% (48% de acierto); en penetración el rival es #26 de 30 en lo que deja (#1 = el que más; 1.02 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.1 triples intentados esperados al 32%
- Su equipo no tiene a Coby White: más tiros y balón para él
- Minutos: 23 esperados (suplente, ±6)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 23.0 esperados (suplente, ±6.0).
- ✅ Forma: 0.6 en sus últimos 5, 0.7 esta temporada (14 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.1 triples intentados (su ritmo 4.7 por 36'; el rival concede +7% de triples en su reparto) × 32% esperado.
- ❌ Defensa: el rival concede +7% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'1", 4.0 pulgadas menos que los bases/escoltas del rival (-1.4% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 0, 0 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Coby White, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -2%, asistencias +3%).
- ⚠️ sin Coby White (7 partidos): 32.4 min vs 17.9 con él.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Coby White: más tiros para él.
- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.8): 3.1 triples intentados (su ritmo 4.7 por 36'; el rival concede +7% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 16.4 | 22.3 | 25.1 | 22.7 | 27.8 |
| Triples anotados | 0.6 | 0.7 | 0.7 | 1.0 | 0.8 |
| Triples intentados | 1.6 | 2.6 | 3.1 | 3.0 | 4.8 |
| % triples | 37.5% | 26.9% | 23.3% | 32.8% | 15.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +5%, vs defensa débil +7%; rebotes: vs defensa fuerte -8%, vs defensa media +11%, vs defensa débil +0%; asistencias: vs defensa fuerte -9%, vs defensa media +15%, vs defensa débil +0%; triples: vs defensa fuerte +6%, vs defensa media -0%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 31% | 35% | 35% |
| pintura | 24% | 39% | 45% | 41% |
| bajo el aro | 23% | 57% | 67% | 62% |
| media distancia | 15% | 41% | 41% | 40% |
| triple de esquina | 7% | 34% | 38% | 39% |

#### Isaiah Hartenstein (pívots) vs Charlotte Hornets

- Minutos esperados: **30.7** (± 3.0); 84 partidos en la base.
- sin Alex Caruso (14 partidos): 25.9 min vs 24.2 con él; pts +6%/min, reb -11%/min, ast -18%/min
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaiah Hartenstein: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra pívots en robos: -4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.4 robos?** (línea 0.5; 30.7 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 18 (últimos 40 partidos)
- El rival es #19 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.0 balones por partido con él en pista y robó el 11%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- El rival no tiene a Coby White (1.0 robos por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 30.7 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (24 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.6% de las pérdidas del rival en pista × 16.3 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -4% de robos por minuto a pívots (defensa media); ajuste aplicado -4%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Alex Caruso (14 partidos): 25.9 min vs 24.2 con él; pts +6%/min, reb -11%/min, ast -18%/min.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.4** (por componentes 1.7 · por tasa por minuto y defensa rival 1.3): roba el 12.6% de las pérdidas del rival en pista × 16.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 28.9 | 26.5 | 23.6 | 30.0 |
| Robos | 0.8 | 0.8 | 1.0 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 10.8% | 11.4% | 13.7% | 11.8% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -20%, vs defensa media +5%, vs defensa débil +6%; rebotes: vs defensa fuerte -2%, vs defensa media -9%, vs defensa débil +9%; asistencias: vs defensa fuerte -14%, vs defensa media -5%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 53% | 71% | 67% | 68% |
| pintura | 39% | 47% | 45% | 44% |
| media distancia | 6% | 36% | 41% | 38% |
| triple frontal | 2% | 29% | 35% | 37% |
| triple de esquina | 1% | 34% | 38% | 38% |

#### Ajay Mitchell (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **32.1** (± 3.9); 90 partidos en la base.
- sin Alex Caruso (20 partidos): 27.6 min vs 27.0 con él; ast -19%/min
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ajay Mitchell: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 robos?** (línea 1.5; 32.1 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 2, 3, 2, 2)
- Con 28+ minutos (hoy se esperan 32): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 3 de 7, con 2.0 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 12%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- El rival no tiene a Coby White (1.0 robos por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.1 esperados (titular, ±3.9).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (24 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.0% de las pérdidas del rival en pista × 16.3 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Alex Caruso (20 partidos): 27.6 min vs 27.0 con él; ast -19%/min.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): roba el 13.0% de las pérdidas del rival en pista × 16.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 31.6 | 29.5 | 26.3 | 27.5 |
| Robos | 1.0 | 1.0 | 1.1 | 1.3 | 2.0 |
| % de las pérdidas del rival que roba | 14.3% | 12.3% | 13.6% | 13.7% | 21.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -21%, vs defensa media +11%, vs defensa débil +3%; rebotes: vs defensa fuerte +6%, vs defensa media -7%, vs defensa débil -2%; asistencias: vs defensa fuerte -5%, vs defensa media -9%, vs defensa débil +10%; triples: vs defensa fuerte -25%, vs defensa media +15%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 35% | 50% | 45% | 44% |
| bajo el aro | 29% | 62% | 67% | 68% |
| triple frontal | 19% | 34% | 35% | 37% |
| media distancia | 9% | 39% | 41% | 38% |
| triple de esquina | 7% | 37% | 38% | 38% |

## New York Knicks @ Washington Wizards

Diferencia esperada: New York Knicks por 7.5.

Parte de lesiones: Jordan Clarkson (Out); Miles McBride (Out); Justin Champagnie (Out); Jamir Watkins (Out); Tristan Vukcevic (Out); Alex Sarr (Day-To-Day); Mohamed Diawara (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NY | Jalen Brunson | 26.8 | 23.1 | +0% | 3.4 | -3.1" |
| WSH | Anthony Davis | 23.1 | 25.0 | -3% | 11.1 | +2.2" |
| NY | Mikal Bridges | 14.3 | 16.1 | +1% | 4.4 | +0.9" |
| WSH | AJ Dybantsa | 16.6 | 17.8 | -3% | 7.3 | +1.2" |
| NY | OG Anunoby | 17.9 | 16.8 | +5% | 6.2 | -1.7" |
| WSH | Trae Young | 16.1 | 17.6 | -4% | 2.5 | -1.9" |
| NY | Karl-Anthony Towns | 21.5 | 21.2 | +8% | 13.6 | +0.0" |
| WSH | Kyshawn George | 14.8 | 16.4 | -3% | 4.8 | +0.2" |
| NY | Josh Hart | 10.1 | 9.8 | +1% | 6.9 | -0.1" |
| WSH | Alex Sarr | 10.0 | 8.2 | -7% | 5.6 | +0.3" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Mikal Bridges: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 6/10 | 17/27 | 2, 0, 0 | 1.44 (69%) |
| **Anthony Davis: más de 0.5 robos** | **67%** | 66% | 67% | 1.0 ± 1.0 | 7/10 | 20/24 | 1 | 1.42 (71%) |
| **Josh Hart: más de 0.5 robos** | **66%** | 67% | 66% | 1.3 ± 1.3 | 7/10 | 15/22 | 0, 2, 0, 0 | 1.42 (71%) |
| **Kyshawn George: más de 0.5 robos** | **65%** | 66% | 65% | 1.0 ± 1.1 | 8/10 | 18/27 | 1, 1, 3 | 1.47 (68%) |
| **Alex Sarr: más de 0.5 triples** | **65%** | 65% | 65% | 1.0 ± 1.0 | 7/10 | 18/26 | 0, 1, 0 | 1.44 (69%) |
| **Alex Sarr: menos de 1.5 tapones** | **64%** | 64% | 64% | 1.2 ± 1.2 | 7/10 | 17/26 | 0, 0, 2 | 1.44 (69%) |
| **Jalen Brunson: más de 1.5 triples** | **63%** | 65% | 61% | 2.5 ± 1.6 | 4/10 | 16/27 | 3, 2, 1, 1 | 1.53 (65%) |
| **Jalen Brunson: más de 0.5 robos** | **62%** | 60% | 65% | 1.0 ± 1.0 | 5/10 | 13/27 | 1, 1, 2, 1 | 1.48 (68%) |

### Fichas de los jugadores destacados

#### Mikal Bridges (bases/escoltas) vs Washington Wizards

- Minutos esperados: **35.1** (± 3.7); 120 partidos en la base.
- Su prop más probable hoy: **Mikal Bridges: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra bases/escoltas en robos: +7% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.2 robos?** (línea 0.5; 35.1 minutos esperados)

En corto:

- La pasó en 17 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 5 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 1 de 4, con 0.2 de media (últimos 60 partidos)
- El rival es #7 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 9%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 35 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 35.1 esperados (titular, ±3.7).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (27 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +7% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.7% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 34.7 | 29.5 | 32.8 | 29.0 |
| Robos | 1.0 | 0.9 | 1.0 | 1.2 | 0.7 |
| % de las pérdidas del rival que roba | 10.4% | 9.5% | 12.0% | 13.0% | 6.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +2%, vs defensa débil +3%; rebotes: vs defensa fuerte -5%, vs defensa media -6%, vs defensa débil +9%; asistencias: vs defensa fuerte -10%, vs defensa media -2%, vs defensa débil +13%; triples: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 24% | 35% | 35% | 35% |
| bajo el aro | 21% | 76% | 67% | 69% |
| triple de esquina | 20% | 37% | 38% | 40% |
| pintura | 20% | 45% | 45% | 42% |
| media distancia | 16% | 46% | 41% | 43% |

#### Anthony Davis (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **35.4** (± 3.0); 43 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Anthony Davis: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en robos: -15% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.0 robos?** (línea 0.5; 35.4 minutos esperados)

En corto:

- La pasó en 20 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 12 de 15, con 1.1 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 35.4 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (24 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.7% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -15% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -15%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 12.7% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.2 | 35.5 | 34.7 | 31.2 | 40.0 |
| Robos | 1.2 | 1.1 | 1.2 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 13.3% | 12.6% | 13.0% | 13.2% | 10.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -7%, vs defensa débil +6%; rebotes: vs defensa fuerte -9%, vs defensa media +6%, vs defensa débil +5%; asistencias: vs defensa fuerte -14%, vs defensa media +2%, vs defensa débil +23%; triples: vs defensa fuerte +10%, vs defensa media -25%, vs defensa débil +16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 74% | 67% | 66% |
| pintura | 30% | 41% | 45% | 42% |
| media distancia | 23% | 40% | 41% | 39% |
| triple frontal | 9% | 30% | 35% | 34% |
| triple de esquina | 2% | 39% | 38% | 37% |

#### Josh Hart (bases/escoltas) vs Washington Wizards

- Minutos esperados: **32.1** (± 3.6); 107 partidos en la base.
- Su prop más probable hoy: **Josh Hart: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra bases/escoltas en robos: +7% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 robos?** (línea 0.5; 32.1 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 6 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 14 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 2 de 6, con 1.2 de media (últimos 60 partidos)
- El rival es #7 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.6 balones por partido con él en pista y robó el 10%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 32.1 esperados (titular, ±3.6).
- ✅ Forma: 0.6 en sus últimos 5, 1.3 esta temporada (22 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.6% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +7% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 2, 0, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 13.6% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.0 | 33.2 | 31.3 | 30.6 | 27.5 |
| Robos | 0.6 | 1.0 | 1.3 | 1.2 | 0.5 |
| % de las pérdidas del rival que roba | 6.2% | 10.4% | 14.8% | 13.8% | 5.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +6%, vs defensa media -8%, vs defensa débil -1%; rebotes: vs defensa fuerte -14%, vs defensa media +6%, vs defensa débil +10%; asistencias: vs defensa fuerte -10%, vs defensa media +7%, vs defensa débil +4%; triples: vs defensa fuerte +7%, vs defensa media -14%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 32% | 34% | 35% | 35% |
| bajo el aro | 30% | 64% | 67% | 69% |
| pintura | 15% | 47% | 45% | 42% |
| triple de esquina | 15% | 42% | 38% | 40% |
| media distancia | 7% | 35% | 41% | 43% |

#### Kyshawn George (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **32.5** (± 3.1); 74 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kyshawn George: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en robos: -15% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.0 robos?** (línea 0.5; 32.5 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 15 de 18, con 1.3 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.7 balones por partido con él en pista y robó el 21%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.1).
- ✅ Forma: 2.4 en sus últimos 5, 1.1 esta temporada (27 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.1% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -15% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -15%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 3 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 14.1% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 33.4 | 33.6 | 28.9 | 31.3 |
| Robos | 2.4 | 1.6 | 1.1 | 1.0 | 1.7 |
| % de las pérdidas del rival que roba | 26.1% | 20.8% | 13.2% | 12.8% | 27.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +9%; rebotes: vs defensa fuerte -10%, vs defensa media +0%, vs defensa débil +13%; asistencias: vs defensa fuerte -7%, vs defensa media +8%, vs defensa débil +5%; triples: vs defensa fuerte +3%, vs defensa media +10%, vs defensa débil -12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 34% | 35% | 34% |
| pintura | 21% | 40% | 45% | 42% |
| bajo el aro | 21% | 69% | 67% | 66% |
| media distancia | 12% | 40% | 41% | 39% |
| triple de esquina | 11% | 48% | 38% | 37% |

#### Alex Sarr (pívots) vs New York Knicks

- Minutos esperados: **24.9** (± 5.1); 73 partidos en la base.
- en el parte de lesiones: day-to-day
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Alex Sarr: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra pívots en triples: -0% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 triples?** (línea 0.5; 24.9 minutos esperados)

En corto:

- La pasó en 18 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 13 de 18, con 0.9 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +2% frente a la media)
- Su zona principal es triple frontal (24% de sus tiros, 35% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 47% (43% de acierto), penetración 19% (52% de acierto), corte 15% (78% de acierto); en recibe y tira el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.1 triples intentados esperados al 33%
- Minutos: 25 esperados (titular, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 24.9 esperados (titular, ±5.1).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (26 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.1 triples intentados (su ritmo 4.4 por 36'; el rival concede +7% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede +2% de triples por minuto a pívots (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 1, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Triples **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): 3.1 triples intentados (su ritmo 4.4 por 36'; el rival concede +7% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 25.3 | 26.2 | 27.2 | 24.3 |
| Triples anotados | 0.8 | 1.0 | 1.1 | 1.1 | 0.3 |
| Triples intentados | 3.2 | 3.0 | 3.3 | 3.2 | 2.0 |
| % triples | 25.0% | 33.3% | 33.3% | 33.3% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +12%, vs defensa débil -4%; rebotes: vs defensa fuerte -4%, vs defensa media -1%, vs defensa débil +7%; asistencias: vs defensa fuerte +6%, vs defensa media -22%, vs defensa débil +9%; triples: vs defensa fuerte -4%, vs defensa media -8%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 76% | 67% | 66% |
| pintura | 30% | 39% | 45% | 42% |
| triple frontal | 24% | 35% | 35% | 34% |
| media distancia | 7% | 37% | 41% | 39% |
| triple de esquina | 7% | 33% | 38% | 37% |

## Golden State Warriors @ Toronto Raptors

Diferencia esperada: Golden State Warriors por 2.5.

Parte de lesiones: Stephen Curry (Day-To-Day); De'Anthony Melton (Day-To-Day); Kevin McCullar Jr. (Day-To-Day); Jamison Battle (Day-To-Day); Moses Moody (Out); Scottie Barnes (Out); Collin Murray-Boyles (Out); Jimmy Butler III (Out); Kawhi Leonard (Out); Draymond Green (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| TOR | Ja'Kobe Walter | 15.2 | 9.8 | +1% | 5.0 | +1.4" |
| GS | Brandin Podziemski | 19.7 | 18.1 | +1% | 6.4 | +1.5" |
| GS | Yaxel Lendeborg | 22.7 | 18.0 | -3% | 7.5 | +1.5" |
| TOR | RJ Barrett | 21.9 | 19.7 | +1% | 6.1 | -1.3" |
| TOR | Jakob Poeltl | 15.3 | 14.1 | +2% | 9.8 | +2.8" |
| TOR | Immanuel Quickley | 20.7 | 15.0 | +1% | 3.8 | -0.6" |
| GS | Stephen Curry | 23.4 | 29.7 | +1% | 3.1 | -0.5" |
| TOR | Jamison Battle | 12.7 | 10.9 | +1% | 5.0 | -0.3" |
| GS | De'Anthony Melton | 12.9 | 10.3 | +1% | 3.7 | -0.5" |
| GS | Gui Santos | 11.4 | 11.0 | -3% | 4.1 | -0.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Brandin Podziemski | **más de 22.5 pts+reb+ast** | **78%** | 1.27 | 30.5 | 7/10 |
| Jakob Poeltl | **más de 6.5 rebotes** | **78%** | 1.29 | 9.8 | 8/10 |
| Brandin Podziemski | **más de 13.5 puntos** | **77%** | 1.30 | 19.7 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jakob Poeltl: más de 0.5 robos** | **72%** | 77% | 65% | 1.5 ± 1.2 | 8/10 | 17/24 | - | 1.47 (68%) |
| **Allen Graves: menos de 1.5 asistencias** | **68%** | 74% | 60% | 1.0 ± 1.2 | 9/10 | 22/26 | - | 1.51 (66%) |
| **Jakob Poeltl: más de 1.5 robos+tapones** | **66%** | 69% | 61% | 2.5 ± 1.6 | 7/10 | 13/24 | - | 1.57 (64%) |
| **Ja'Kobe Walter: más de 1.5 triples** | **65%** | 67% | 61% | 2.8 ± 1.9 | 4/10 | 14/26 | 4 | 1.55 (64%) |
| **Brandin Podziemski: más de 14.5 puntos** | **64%** | 73% | 51% | 19.7 ± 6.5 | 7/10 | 17/24 | 11, 13 | 1.83 (55%) |
| **Brandin Podziemski: más de 20.5 pts+reb** | **63%** | 73% | 48% | 26.1 ± 6.6 | 7/10 | 15/24 | 14, 16 | 1.93 (52%) |
| **Allen Graves: menos de 1.5 triples** | **63%** | 64% | 62% | 1.3 ± 1.2 | 6/10 | 20/26 | - | 1.50 (67%) |
| **Stephen Curry: menos de 4.5 asistencias** | **63%** | 67% | 56% | 3.6 ± 2.2 | 6/10 | 9/14 | 3, 4 | 1.66 (60%) |

### Fichas de los jugadores destacados

#### Jakob Poeltl (pívots) vs Golden State Warriors

- Minutos esperados: **32.6** (± 3.2); 76 partidos en la base.
- sin Scottie Barnes, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, asistencias +12%)
- sin Scottie Barnes (7 partidos): 29.1 min vs 24.5 con él
- Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jakob Poeltl: más de 0.5 robos** (72%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra pívots en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.5 robos?** (línea 0.5; 32.6 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 3 de 5, con 1.8 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 15%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- El rival no tiene a Draymond Green (1.0 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 32.6 esperados (titular, ±3.2).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (24 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.0% de las pérdidas del rival en pista × 17.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a pívots (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, asistencias +12%).
- ⚠️ sin Scottie Barnes (7 partidos): 29.1 min vs 24.5 con él.
- ⚠️ Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.5** (por componentes 1.5 · por tasa por minuto y defensa rival 1.4): roba el 13.0% de las pérdidas del rival en pista × 17.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 29.7 | 26.3 | 24.3 | - |
| Robos | 1.2 | 1.2 | 1.0 | 0.9 | - |
| % de las pérdidas del rival que roba | 17.6% | 14.8% | 13.3% | 11.6% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +0%; rebotes: vs defensa fuerte -6%, vs defensa media -5%, vs defensa débil +8%; asistencias: vs defensa fuerte -11%, vs defensa media -10%, vs defensa débil +28%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 56% | 73% | 67% | 71% |
| pintura | 36% | 50% | 45% | 47% |
| media distancia | 7% | 47% | 41% | 43% |
| triple frontal | 0% | 35% | 35% | 35% |
| triple de esquina | 0% | 38% | 38% | 39% |

#### Allen Graves (aleros/ala-pívots) vs Golden State Warriors

- Minutos esperados: **24.6** (± 8.5); 26 partidos en la base.
- sin Scottie Barnes, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +10%, asistencias -1%)
- sin Scottie Barnes (6 partidos): 21.3 min vs 18.9 con él
- Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Allen Graves: menos de 1.5 asistencias** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra aleros/ala-pívots en asistencias: +7% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.0 asistencias?** (línea 1.5; 24.6 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada; los fallos, en partidos raros (5 faltas, jugó 16 min, jugó 7 min, paliza de 23)
- Con 21+ minutos (hoy se esperan 25): 7 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 9 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 4 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #5 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.4%
- Oportunidades: asiste el 5% de las canastas de sus compañeros con él en pista
- El rival no tiene a Draymond Green (4.7 asistencias por partido)
- Su equipo no tiene a Scottie Barnes: más tiros y balón para él
- Minutos: 25 esperados (titular, ±9)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 24.6 esperados (titular, ±8.5).
- ✅ Forma: 0.2 en sus últimos 5, 0.7 esta temporada (26 partidos) (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.5% de las canastas de sus compañeros en pista × 18.2 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +7% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ❌ Bajas del rival: sin Draymond Green (titular); +1.5% en esta estadística.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +10%, asistencias -1%).
- ⚠️ sin Scottie Barnes (6 partidos): 21.3 min vs 18.9 con él.
- ⚠️ Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, sin Scottie Barnes: más tiros para él.
- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): asiste el 5.5% de las canastas de sus compañeros en pista × 18.2 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.2 | 24.9 | 19.4 | - | - |
| Asistencias | 0.2 | 0.6 | 0.7 | - | - |
| % de las canastas de compañeros que asiste | 1.3% | 3.1% | 4.8% | - | - |
| Pérdidas por jugada | 4.4% | 6.8% | 5.2% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +18%, vs defensa media +14%, vs defensa débil -24%; rebotes: vs defensa fuerte +1%, vs defensa media +29%, vs defensa débil -19%; asistencias: vs defensa fuerte +19%, vs defensa media +39%, vs defensa débil -44%; triples: vs defensa fuerte +24%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 62% | 67% | 71% |
| triple frontal | 28% | 32% | 35% | 35% |
| triple de esquina | 23% | 38% | 38% | 39% |
| pintura | 16% | 46% | 45% | 47% |
| media distancia | 5% | 40% | 41% | 43% |

#### Ja'Kobe Walter (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **35.4** (± 4.2); 105 partidos en la base.
- sin Scottie Barnes, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +8%, triples +14%, asistencias -3%)
- sin Scottie Barnes (8 partidos): 31.1 min vs 23.3 con él
- Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ja'Kobe Walter: más de 1.5 triples** (65%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Golden State Warriors contra bases/escoltas en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.8 triples?** (línea 1.5; 35.4 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 0, 1, 1, 1)
- Con 31+ minutos (hoy se esperan 35): 7 de 11 en sus últimos 15
- Hoy juega más que de costumbre (35 min frente a 31): con 31+ minutos, esta temporada y la pasada, la pasó 18 de 23 (78%)
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 3 de 5, con 3.0 de media (últimos 60 partidos)
- El rival es #14 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 34% de acierto); el rival es #22 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (27% de sus tiros, 40% de acierto); el rival es #7 de 30 en acierto que deja ahí (39%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 60% (33% de acierto), penetración 18% (44% de acierto), creado 12% (18% de acierto); en recibe y tira el rival es #8 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 7.8 triples intentados esperados al 37%
- El rival no tiene a Draymond Green (1.0 triples por partido)
- Su equipo no tiene a Scottie Barnes: más tiros y balón para él
- Minutos: 35 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 35.4 esperados (titular, ±4.2).
- ✅ Forma: 1.6 en sus últimos 5, 2.1 esta temporada (26 partidos), 1.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 7.8 triples intentados (su ritmo 7.0 por 36'; el rival concede +0% de triples en su reparto) × 37% esperado.
- ➖ Defensa: el rival concede -1% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4 (1 de 1 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ✅ Bajas del rival: sin Draymond Green (titular); +1.7% en esta estadística.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +8%, triples +14%, asistencias -3%).
- ⚠️ sin Scottie Barnes (8 partidos): 31.1 min vs 23.3 con él.
- ⚠️ Collin Murray-Boyles ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **2.8** (por componentes 2.9 · por tasa por minuto y defensa rival 2.7): 7.8 triples intentados (su ritmo 7.0 por 36'; el rival concede +0% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 31.1 | 31.3 | 21.5 | 33.0 |
| Triples anotados | 1.6 | 1.5 | 2.1 | 1.6 | 4.0 |
| Triples intentados | 5.0 | 5.0 | 6.3 | 4.1 | 7.0 |
| % triples | 32.0% | 30.0% | 33.5% | 39.6% | 57.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +22%, vs defensa débil -12%; rebotes: vs defensa fuerte -12%, vs defensa media +9%, vs defensa débil +7%; asistencias: vs defensa fuerte -13%, vs defensa media -10%, vs defensa débil +18%; triples: vs defensa fuerte +0%, vs defensa media +10%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 34% | 35% | 35% |
| triple de esquina | 27% | 40% | 38% | 39% |
| bajo el aro | 18% | 64% | 67% | 71% |
| pintura | 11% | 35% | 45% | 47% |
| media distancia | 4% | 41% | 41% | 43% |

#### Brandin Podziemski (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **33.9** (± 3.0); 106 partidos en la base.
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples -5%, asistencias -4%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Draymond Green (18 partidos): 30.1 min vs 29.5 con él; pts +9%/min, reb +23%/min, ast +24%/min
- Su prop más probable hoy: **Brandin Podziemski: más de 14.5 puntos** (64%). Con 80% de probabilidad: más de 13.5 / menos de 25.5.
- Defensa de Toronto Raptors contra bases/escoltas en puntos: +1% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 19.7 puntos?** (línea 14.5; 33.9 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 4, 12, 13, 10)
- Con 30+ minutos (hoy se esperan 34): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 15 de 20, con 17.4 de media (últimos 60 partidos)
- El rival es #8 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Su zona principal es triple frontal (42% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es pintura (21% de sus tiros, 51% de acierto); el rival es #21 de 30 en acierto que deja ahí (44%, liga 45%)
- El rival es #5 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; +13% frente a la media)
- Puntería: en sus últimos 10 metió el 126% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): recibe y tira 40% (46% de acierto), penetración 29% (61% de acierto), creado 28% (38% de acierto); en recibe y tira el rival es #12 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 13.9 tiros de campo y 5.1 libres esperados (1.10 puntos por tiro)
- Transición: el rival concede 11.2 puntos por partido al contraataque (#29 de 30, #1 = el que más); él anota 2.0 así por partido (ajuste aplicado -2.8%)
- El rival no tiene a Scottie Barnes (32.3 puntos por partido)
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 34 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.0).
- ✅ Forma: 17.8 en sus últimos 5, 16.8 esta temporada (24 partidos), 14.7 la temporada pasada (línea 14.5).
- ➖ Cómo produce puntos: 13.9 tiros de campo (su ritmo 12.9 por 36'; el rival concede -5% de tiros) × 1.10 puntos por tiro [triple frontal 42% de sus tiros al 35% (rival concede 35%, liga 35%); pintura 21% de sus tiros al 51% (rival concede 44%, liga 45%); bajo el aro 15% de sus tiros al 68% (rival concede 68%, liga 67%); media distancia 13% de sus tiros al 43% (rival concede 40%, liga 41%)] + 5.1 tiros libres × 73%.
- ➖ Defensa: el rival concede +2% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'4", 1.5 pulgadas más que los bases/escoltas del rival (+0.3% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 11, 13 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Scottie Barnes (titular); +1.7% en esta estadística.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples -5%, asistencias -4%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Draymond Green (18 partidos): 30.1 min vs 29.5 con él; pts +9%/min, reb +23%/min, ast +24%/min.

- Puntos **19.7** (por componentes 19.1 · por tasa por minuto y defensa rival 20.9): 13.9 tiros de campo (su ritmo 12.9 por 36'; el rival concede -5% de tiros) × 1.10 puntos por tiro [triple frontal 42% de sus tiros al 35% (rival concede 35%, liga 35%); pintura 21% de sus tiros al 51% (rival concede 44%, liga 45%); bajo el aro 15% de sus tiros al 68% (rival concede 68%, liga 67%); media distancia 13% de sus tiros al 43% (rival concede 40%, liga 41%)] + 5.1 tiros libres × 73%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 34.3 | 33.0 | 28.6 | 25.0 |
| Puntos | 17.8 | 18.1 | 16.8 | 14.1 | 12.0 |
| Tiros de campo intentados | 9.6 | 11.1 | 11.8 | 10.7 | 9.5 |
| % tiros de campo | 60.4% | 54.1% | 48.4% | 45.7% | 47.4% |
| Triples intentados | 5.0 | 6.6 | 6.7 | 5.0 | 5.5 |
| % triples | 52.0% | 47.0% | 40.4% | 37.4% | 27.3% |
| Tiros libres intentados | 5.0 | 4.4 | 3.8 | 3.0 | 3.0 |
| % tiros libres | 72.0% | 68.2% | 70.0% | 79.2% | 50.0% |
| Jugadas que usa por 36 min | 15.0 | 16.1 | 16.6 | 17.3 | 17.7 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -2%, vs defensa débil +0%; rebotes: vs defensa fuerte -6%, vs defensa media -1%, vs defensa débil +8%; asistencias: vs defensa fuerte -13%, vs defensa media +1%, vs defensa débil +14%; triples: vs defensa fuerte -8%, vs defensa media -3%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 42% | 35% | 35% | 35% |
| pintura | 21% | 51% | 45% | 44% |
| bajo el aro | 15% | 68% | 67% | 68% |
| media distancia | 13% | 43% | 41% | 40% |
| triple de esquina | 9% | 52% | 38% | 38% |

#### Stephen Curry (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **27.9** (± 7.8); 57 partidos en la base.
- en el parte de lesiones: day-to-day
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -9%, triples -9%, asistencias -6%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Draymond Green (6 partidos): 29.2 min vs 30.3 con él; reb +6%/min, ast +6%/min
- Su prop más probable hoy: **Stephen Curry: menos de 4.5 asistencias** (63%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Toronto Raptors contra bases/escoltas en asistencias: -6% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 3.6 asistencias?** (línea 4.5; 27.9 minutos esperados)

En corto:

- La pasó en 9 de 14 esta temporada (falló con 6, 6, 7, 6)
- Con 24+ minutos (hoy se esperan 28): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 6 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 10 de 23, con 5.1 de media (últimos 60 partidos)
- El rival es #24 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.8%
- Oportunidades: asiste el 20% de las canastas de sus compañeros con él en pista
- El rival no tiene a Scottie Barnes (6.4 asistencias por partido)
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 28 esperados (titular, ±8)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 27.9 esperados (titular, ±7.8).
- ✅ Forma: 2.8 en sus últimos 5, 3.8 esta temporada (14 partidos), 4.7 la temporada pasada (línea 4.5).
- ➖ Cómo produce asistencias: asiste el 20.3% de las canastas de sus compañeros en pista × 15.8 canastas de compañeros esperadas (su equipo 38.4 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -6% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 4 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Scottie Barnes (titular); +1.5% en esta estadística.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -9%, triples -9%, asistencias -6%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Draymond Green (6 partidos): 29.2 min vs 30.3 con él; reb +6%/min, ast +6%/min.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones, sin Jimmy Butler III: más tiros para él.
- Asistencias **3.6** (por componentes 3.2 · por tasa por minuto y defensa rival 3.8): asiste el 20.3% de las canastas de sus compañeros en pista × 15.8 canastas de compañeros esperadas (su equipo 38.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 27.6 | 27.6 | 31.0 | 33.0 |
| Asistencias | 2.8 | 3.9 | 3.8 | 4.7 | 3.5 |
| % de las canastas de compañeros que asiste | 15.8% | 21.2% | 20.8% | 22.0% | 15.4% |
| Pérdidas por jugada | 10.2% | 8.8% | 8.5% | 12.2% | 8.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media +6%, vs defensa débil -4%; rebotes: vs defensa fuerte -6%, vs defensa media -16%, vs defensa débil +16%; asistencias: vs defensa fuerte +5%, vs defensa media -11%, vs defensa débil +2%; triples: vs defensa fuerte +15%, vs defensa media -13%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 55% | 42% | 35% | 35% |
| pintura | 14% | 51% | 45% | 44% |
| bajo el aro | 14% | 71% | 67% | 68% |
| media distancia | 12% | 45% | 41% | 40% |
| triple de esquina | 5% | 45% | 38% | 38% |

## Utah Jazz @ Boston Celtics

Diferencia esperada: Boston Celtics por 12.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: Payton Pritchard (Out); Josh Green (Out); Baylor Scheierman (Day-To-Day); Darryn Peterson (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 31.4 | 26.9 | +3% | 7.8 | -0.9" |
| UTAH | Keyonte George | 19.3 | 21.0 | -5% | 3.6 | -0.5" |
| BOS | Derrick White | 17.9 | 15.5 | +7% | 3.4 | -1.6" |
| BOS | Paul George | 18.1 | 15.5 | +3% | 5.1 | -0.9" |
| UTAH | Ace Bailey | 13.5 | 15.9 | -5% | 4.9 | +4.5" |
| UTAH | Lauri Markkanen | 17.3 | 17.3 | -4% | 5.8 | +4.9" |
| UTAH | Brice Sensabaugh | 14.7 | 14.6 | -4% | 4.7 | -2.1" |
| BOS | Neemias Queta | 13.4 | 12.8 | +3% | 7.8 | +0.4" |
| BOS | Baylor Scheierman | 11.0 | 10.5 | +6% | 5.7 | +0.4" |
| UTAH | Svi Mykhailiuk | 9.3 | 11.9 | -6% | 2.7 | +2.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Derrick White | **más de 3.5 asistencias** | **80%** | 1.25 | 6.4 | 8/10 |
| Jayson Tatum | **más de 38.5 pts+reb+ast** | **76%** | 1.31 | 46.1 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Derrick White: más de 0.5 robos** | **71%** | 76% | 63% | 1.3 ± 1.2 | 10/10 | 22/26 | 0, 3 | 1.48 (68%) |
| **Neemias Queta: más de 1.5 asistencias** | **70%** | 77% | 59% | 3.1 ± 1.8 | 8/10 | 17/26 | 0, 1 | 1.58 (63%) |
| **Sam Hauser: más de 0.5 asistencias** ⚠️ suplente | **69%** | 75% | 61% | 1.6 ± 1.4 | 7/10 | 20/28 | 0, 1 | 1.51 (66%) |
| **Jayson Tatum: más de 0.5 robos** | **69%** | 71% | 65% | 1.5 ± 1.3 | 6/10 | 14/25 | - | 1.44 (70%) |
| **Sam Hauser: más de 5.5 puntos** ⚠️ suplente | **66%** | 74% | 53% | 9.7 ± 5.1 | 7/10 | 21/28 | 5, 4 | 1.74 (57%) |
| **Mitchell Robinson: más de 0.5 tapones** ⚠️ suplente | **66%** | 69% | 61% | 1.4 ± 1.3 | 6/10 | 13/21 | 0, 1 | 1.57 (64%) |
| **Jusuf Nurkic: más de 0.5 robos** | **64%** | 68% | 61% | 1.0 ± 1.0 | 9/10 | 8/9 | 0, 0 | 1.57 (64%) |
| **Jordan Walsh: más de 8.5 pts+reb+ast** | **64%** | 60% | 70% | 11.5 ± 6.0 | 5/10 | 11/26 | 9 | 1.36 (74%) |

### Fichas de los jugadores destacados

#### Derrick White (bases/escoltas) vs Utah Jazz

- Minutos esperados: **31.4** (± 3.0); 109 partidos en la base.
- sin Payton Pritchard (4 partidos): 33.0 min vs 33.3 con él; pts +14%/min, ast +20%/min
- partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Derrick White: más de 0.5 robos** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra bases/escoltas en robos: +16% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.3 robos?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 15 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 13%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +16%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ sin Payton Pritchard (4 partidos): 33.0 min vs 33.3 con él; pts +14%/min, ast +20%/min.
- ⚠️ partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 12.0% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 31.3 | 30.5 | 34.2 | 34.5 |
| Robos | 1.2 | 1.2 | 1.2 | 1.1 | 1.5 |
| % de las pérdidas del rival que roba | 13.6% | 12.9% | 11.9% | 13.2% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -10%, vs defensa débil +8%; rebotes: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +6%; asistencias: vs defensa fuerte -13%, vs defensa media -8%, vs defensa débil +23%; triples: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 32% | 35% | 37% |
| pintura | 24% | 44% | 45% | 48% |
| media distancia | 11% | 41% | 41% | 42% |
| bajo el aro | 10% | 69% | 67% | 71% |
| triple de esquina | 8% | 40% | 38% | 36% |

#### Neemias Queta (pívots) vs Utah Jazz

- Minutos esperados: **25.1** (± 3.5); 108 partidos en la base.
- sin Payton Pritchard (4 partidos): 24.5 min vs 24.8 con él; pts +12%/min, ast +27%/min
- Su prop más probable hoy: **Neemias Queta: más de 1.5 asistencias** (70%). Con 80% de probabilidad: más de 1.5 / menos de 4.5.
- Defensa de Utah Jazz contra pívots en asistencias: +7% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 3.1 asistencias?** (línea 1.5; 25.1 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 0, 0, 1, 1)
- Con 21+ minutos (hoy se esperan 25): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 11 de 16, con 2.7 de media (últimos 60 partidos)
- El rival es #6 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Asistencias esperadas: 2.5 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.0%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- El rival no tiene a Darryn Peterson (3.9 asistencias por partido)
- Minutos: 25 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 25.1 esperados (titular, ±3.5).
- ✅ Forma: 3.6 en sus últimos 5, 2.2 esta temporada (26 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.3% de las canastas de sus compañeros en pista × 16.7 canastas de compañeros esperadas (su equipo 42.7 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +7% de asistencias por minuto a pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 1 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Darryn Peterson (titular); +1.5% en esta estadística.
- ⚠️ sin Payton Pritchard (4 partidos): 24.5 min vs 24.8 con él; pts +12%/min, ast +27%/min.

- Asistencias **3.1** (por componentes 2.6 · por tasa por minuto y defensa rival 3.2): asiste el 12.3% de las canastas de sus compañeros en pista × 16.7 canastas de compañeros esperadas (su equipo 42.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.6 | 24.7 | 23.8 | 25.0 | 27.5 |
| Asistencias | 3.6 | 2.5 | 2.2 | 1.6 | 0.5 |
| % de las canastas de compañeros que asiste | 19.7% | 14.0% | 12.8% | 8.1% | 2.3% |
| Pérdidas por jugada | 14.1% | 20.7% | 17.8% | 11.5% | 19.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +11%; rebotes: vs defensa fuerte -11%, vs defensa media +4%, vs defensa débil +7%; asistencias: vs defensa fuerte -9%, vs defensa media -3%, vs defensa débil +11%; triples: vs defensa fuerte +9%, vs defensa media +32%, vs defensa débil -39%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 60% | 72% | 67% | 71% |
| pintura | 33% | 50% | 45% | 48% |
| media distancia | 3% | 37% | 41% | 42% |
| triple de esquina | 2% | 46% | 38% | 36% |
| triple frontal | 2% | 35% | 35% | 37% |

#### Sam Hauser (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **24.1** (± 8.1); 112 partidos en la base.
- Payton Pritchard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 12.5): los suplentes suelen jugar +4% de minutos si se rompe
- Su prop más probable hoy: **Sam Hauser: más de 0.5 asistencias** (69%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en asistencias: +6% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.6 asistencias?** (línea 0.5; 24.1 minutos esperados)

En corto:

- La pasó en 20 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 13 de 18, con 1.4 de media (últimos 60 partidos)
- El rival es #6 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +6% frente a la media)
- Asistencias esperadas: 1.2 por partido si sus compañeros metieran lo normal (tiene 1.3; con él en pista metieron el 105% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.3%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- El rival no tiene a Darryn Peterson (3.9 asistencias por partido)
- Minutos: 24 esperados (suplente, ±8)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 24.1 esperados (suplente, ±8.1).
- ✅ Forma: 1.8 en sus últimos 5, 1.2 esta temporada (28 partidos), 1.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 8.3% de las canastas de sus compañeros en pista × 18.1 canastas de compañeros esperadas (su equipo 42.7 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +6% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Darryn Peterson (titular); +1.5% en esta estadística.
- ⚠️ Payton Pritchard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 12.5): los suplentes suelen jugar +4% de minutos si se rompe.

- ⚠️ Alertas: suplente, minutos inestables.
- Asistencias **1.6** (por componentes 1.5 · por tasa por minuto y defensa rival 1.6): asiste el 8.3% de las canastas de sus compañeros en pista × 18.1 canastas de compañeros esperadas (su equipo 42.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 21.2 | 21.1 | 24.7 | 22.5 |
| Asistencias | 1.8 | 1.3 | 1.2 | 1.4 | 0.5 |
| % de las canastas de compañeros que asiste | 10.9% | 8.2% | 7.9% | 7.1% | 2.7% |
| Pérdidas por jugada | 7.2% | 5.4% | 3.1% | 5.0% | 5.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +4%, vs defensa débil +1%; rebotes: vs defensa fuerte -6%, vs defensa media +12%, vs defensa débil -4%; asistencias: vs defensa fuerte -10%, vs defensa media -12%, vs defensa débil +16%; triples: vs defensa fuerte -18%, vs defensa media +9%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 65% | 39% | 35% | 37% |
| triple de esquina | 17% | 42% | 38% | 36% |
| media distancia | 6% | 45% | 41% | 42% |
| bajo el aro | 6% | 69% | 67% | 71% |
| pintura | 5% | 43% | 45% | 48% |

#### Jayson Tatum (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **37.1** (± 3.0); 47 partidos en la base.
- sin Payton Pritchard (3 partidos): 35.0 min vs 34.5 con él; pts +9%/min, reb -9%/min
- partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Jayson Tatum: más de 0.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en robos: +11% respecto a la media; ajuste por su historial contra defensas similares: +9%.

**¿Por qué 1.5 robos?** (línea 0.5; 37.1 minutos esperados)

En corto:

- La pasó en 14 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 33+ minutos (hoy se esperan 37): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 33+ minutos: 6 de 8, con 1.5 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.3 balones por partido con él en pista y robó el 12%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 37 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 37.1 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (25 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.1% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +11% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +11%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Payton Pritchard (3 partidos): 35.0 min vs 34.5 con él; pts +9%/min, reb -9%/min.
- ⚠️ partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.5** (por componentes 1.3 · por tasa por minuto y defensa rival 1.5): roba el 10.1% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 38.6 | 37.0 | 35.4 | 33.6 | - |
| Robos | 1.0 | 1.3 | 1.0 | 1.3 | - |
| % de las pérdidas del rival que roba | 8.1% | 11.5% | 8.4% | 19.3% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media -2%, vs defensa débil +6%; rebotes: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +11%; asistencias: vs defensa fuerte -1%, vs defensa media -15%, vs defensa débil +13%; triples: vs defensa fuerte -30%, vs defensa media +18%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 34% | 35% | 37% |
| bajo el aro | 22% | 65% | 67% | 71% |
| pintura | 17% | 43% | 45% | 48% |
| media distancia | 17% | 38% | 41% | 42% |
| triple de esquina | 4% | 34% | 38% | 36% |

#### Mitchell Robinson (pívots) vs Utah Jazz

- Minutos esperados: **22.9** (± 3.9); 99 partidos en la base.
- sin Payton Pritchard: muestra insuficiente (2 partidos sin él)
- partido desigual (favorito por 12.5): los suplentes suelen jugar +4% de minutos si se rompe
- Su prop más probable hoy: **Mitchell Robinson: más de 0.5 tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra pívots en tapones: +11% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.4 tapones?** (línea 0.5; 22.9 minutos esperados)

En corto:

- La pasó en 13 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 19+ minutos (hoy se esperan 23): 5 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 13 de 22 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 19+ minutos: 7 de 9, con 1.6 de media (últimos 60 partidos)
- El rival es #6 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +11% frente a la media)
- Oportunidades de tapón (últimos 10): 21.4 tiros de 2 del rival por partido con él en pista; taponó el 6.1%
- El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.9)
- El 48% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #11 de 30
- El rival no tiene a Darryn Peterson (1.1 tapones por partido)
- Minutos: 23 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 1 en contra):

- ❌ Minutos: 22.9 esperados (suplente, ±3.9).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 5.6% de los tiros de 2 del rival en pista × 47.3 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +11% de tapones por minuto a pívots (defensa débil); ajuste aplicado +11%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Payton Pritchard: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (favorito por 12.5): los suplentes suelen jugar +4% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Tapones **1.4** (por componentes 1.3 · por tasa por minuto y defensa rival 1.4): tapona el 5.6% de los tiros de 2 del rival en pista × 47.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.4 | 20.4 | 19.0 | 18.4 | 19.0 |
| Tapones | 1.4 | 1.3 | 1.0 | 1.1 | 0.5 |
| % de los tiros de 2 del rival que tapona | 5.8% | 6.1% | 5.7% | 6.1% | 2.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media -14%, vs defensa débil +20%; rebotes: vs defensa fuerte -17%, vs defensa media +3%, vs defensa débil +17%; asistencias: vs defensa fuerte -17%, vs defensa media +10%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 95% | 70% | 67% | 71% |
| pintura | 4% | 45% | 45% | 48% |
| triple frontal | 1% | 35% | 35% | 37% |
| media distancia | 0% | 40% | 41% | 42% |
| triple de esquina | 0% | 38% | 38% | 36% |

## Orlando Magic @ Brooklyn Nets

Diferencia esperada: Orlando Magic por 4.5.

Parte de lesiones: Jonathan Isaac (Out); Wendell Carter Jr. (Day-To-Day); Paolo Banchero (Out); Franz Wagner (Out); Egor Demin (Day-To-Day); Noah Penda (Out); Nolan Traore (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BKN | Julius Randle | 22.8 | 25.0 | +0% | 6.4 | +0.1" |
| ORL | Desmond Bane | 19.7 | 19.3 | +1% | 3.8 | +0.5" |
| BKN | Trey Murphy III | 17.5 | 19.3 | +0% | 4.7 | -0.9" |
| ORL | Anthony Black | 15.8 | 10.6 | +1% | 4.3 | +1.5" |
| ORL | Tristan da Silva | 13.5 | 14.6 | +3% | 4.2 | -1.9" |
| BKN | Mikel Brown Jr. | 16.8 | 17.1 | -0% | 2.7 | -0.2" |
| BKN | Day'Ron Sharpe | 11.0 | 9.3 | -3% | 8.7 | -0.2" |
| ORL | Jalen Suggs | 13.9 | 11.4 | +1% | 4.0 | -0.5" |
| ORL | Wendell Carter Jr. | 12.8 | 10.8 | +4% | 6.4 | -0.0" |
| BKN | Noah Clowney | 10.7 | 10.9 | +0% | 4.2 | +1.1" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Julius Randle | **más de 28.5 pts+reb+ast** | **76%** | 1.31 | 33.2 | 10/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Day'Ron Sharpe: más de 0.5 tapones** | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 19/26 | 1, 0, 0, 0 | 1.46 (69%) |
| **Desmond Bane: más de 0.5 robos** | **67%** | 69% | 65% | 1.2 ± 1.2 | 6/10 | 16/24 | 5, 4, 2, 0 | 1.46 (69%) |
| **Trey Murphy III: menos de 1.5 robos** | **64%** | 59% | 65% | 1.5 ± 1.5 | 6/10 | 12/18 | 0 | 1.43 (70%) |
| **Danny Wolf: más de 1.5 asistencias** | **62%** | 64% | 59% | 2.4 ± 1.6 | 6/10 | 13/21 | 2, 2, 2 | 1.57 (64%) |
| **Noah Clowney: más de 12.5 pts+reb+ast** ⚠️ suplente | **62%** | 69% | 50% | 16.3 ± 6.1 | 8/10 | 15/26 | 4, 4, 17, 19 | 1.88 (53%) |
| **Egor Demin: menos de 2.5 rebotes** ⚠️ suplente | **62%** | 62% | 61% | 2.1 ± 1.5 | 7/10 | 11/20 | 3, 4, 5, 3 | 1.53 (65%) |
| **Jalen Suggs: menos de 10.5 reb+ast** | **61%** | 67% | 52% | 8.9 ± 3.6 | 7/10 | 11/17 | 8, 22, 13 | 1.80 (56%) |
| **Noah Clowney: más de 7.5 puntos** ⚠️ suplente | **61%** | 68% | 51% | 10.7 ± 5.4 | 8/10 | 15/26 | 0, 0, 10, 12 | 1.84 (54%) |

### Fichas de los jugadores destacados

#### Day'Ron Sharpe (pívots) vs Orlando Magic

- Minutos esperados: **29.5** (± 3.6); 87 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Day'Ron Sharpe: más de 0.5 tapones** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra pívots en tapones: +8% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.4 tapones?** (línea 0.5; 29.5 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #8 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de tapón (últimos 10): 26.7 tiros de 2 del rival por partido con él en pista; taponó el 5.6%
- El rival es #17 de 30 en tiros de 2 por partido (#1 = el que más; 50.6)
- El 50% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #5 de 30
- El rival no tiene a Franz Wagner (0.7 tapones por partido)
- Minutos: 30 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 29.5 esperados (titular, ±3.6).
- ✅ Forma: 1.6 en sus últimos 5, 1.3 esta temporada (26 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.5% de los tiros de 2 del rival en pista × 49.2 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +8% de tapones por minuto a pívots (defensa débil); ajuste aplicado +8%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 0, 0, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): tapona el 4.5% de los tiros de 2 del rival en pista × 49.2 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 28.6 | 25.7 | 18.8 | 20.8 |
| Tapones | 1.6 | 1.5 | 1.3 | 0.4 | 0.2 |
| % de los tiros de 2 del rival que tapona | 6.1% | 5.6% | 5.0% | 2.1% | 1.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +10%, vs defensa débil +9%; rebotes: vs defensa fuerte -6%, vs defensa media +4%, vs defensa débil +4%; asistencias: vs defensa fuerte -8%, vs defensa media -6%, vs defensa débil +11%; triples: vs defensa fuerte +41%, vs defensa media -41%, vs defensa débil -5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 68% | 66% | 67% | 68% |
| pintura | 19% | 46% | 45% | 44% |
| triple frontal | 7% | 34% | 35% | 35% |
| triple de esquina | 6% | 32% | 38% | 39% |
| media distancia | 1% | 37% | 41% | 42% |

#### Desmond Bane (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **33.5** (± 3.0); 114 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -0%, asistencias +0%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -15%, asistencias +16%)
- sin Franz Wagner (53 partidos): 34.5 min vs 33.5 con él
- Su prop más probable hoy: **Desmond Bane: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.2 robos?** (línea 0.5; 33.5 minutos esperados)

En corto:

- La pasó en 16 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 11 de 16, con 1.6 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.7 balones por partido con él en pista y robó el 8%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.5 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (24 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.3% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 4, 2, 0 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -0%, asistencias +0%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -15%, asistencias +16%).
- ⚠️ sin Franz Wagner (53 partidos): 34.5 min vs 33.5 con él.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.3% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 33.0 | 34.1 | 33.9 | 34.5 |
| Robos | 0.8 | 0.8 | 1.0 | 1.1 | 2.8 |
| % de las pérdidas del rival que roba | 8.3% | 8.2% | 10.5% | 11.4% | 22.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +10%; rebotes: vs defensa fuerte +14%, vs defensa media -9%, vs defensa débil -11%; asistencias: vs defensa fuerte -7%, vs defensa media +8%, vs defensa débil +1%; triples: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 40% | 35% | 36% |
| bajo el aro | 22% | 61% | 67% | 69% |
| pintura | 20% | 43% | 45% | 47% |
| media distancia | 11% | 44% | 41% | 39% |
| triple de esquina | 10% | 46% | 38% | 41% |

#### Trey Murphy III (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **33.2** (± 3.0); 83 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- solo 2 partidos con su equipo actual: su rol puede haber cambiado, se da más peso a la línea de la casa
- Su prop más probable hoy: **Trey Murphy III: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.5 robos?** (línea 1.5; 33.2 minutos esperados)

En corto:

- La pasó en 12 de 18 esta temporada (falló con 4, 6, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 8 de 14, con 1.4 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 18%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
- El rival no tiene a Franz Wagner (0.9 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.4 esta temporada (18 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.9% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +5% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +5%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ solo 2 partidos con su equipo actual: su rol puede haber cambiado, se da más peso a la línea de la casa.

- ⚠️ Alertas: traspaso reciente, falla en partidos normales (6 de 18 esta temporada).
- Robos **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.6): roba el 13.9% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 32.9 | 33.0 | 35.5 | 37.0 |
| Robos | 1.2 | 1.8 | 1.4 | 1.5 | 0.0 |
| % de las pérdidas del rival que roba | 11.8% | 18.4% | 14.2% | 14.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media -0%, vs defensa débil +1%; rebotes: vs defensa fuerte -5%, vs defensa media +8%, vs defensa débil -1%; asistencias: vs defensa fuerte +3%, vs defensa media -10%, vs defensa débil +7%; triples: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 50% | 37% | 35% | 35% |
| bajo el aro | 24% | 74% | 67% | 68% |
| pintura | 16% | 40% | 45% | 44% |
| triple de esquina | 5% | 43% | 38% | 39% |
| media distancia | 5% | 37% | 41% | 42% |

#### Danny Wolf (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **26.6** (± 6.5); 78 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Danny Wolf: más de 1.5 asistencias** (62%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en asistencias: -3% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.4 asistencias?** (línea 1.5; 26.6 minutos esperados)

En corto:

- La pasó en 13 de 21 esta temporada (falló con 0, 1, 1, 1)
- Con 23+ minutos (hoy se esperan 27): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 8 de 11, con 2.5 de media (últimos 60 partidos)
- El rival es #20 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Asistencias esperadas: 2.2 por partido si sus compañeros metieran lo normal (tiene 2.3; con él en pista metieron el 105% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.1%
- Oportunidades: asiste el 13% de las canastas de sus compañeros con él en pista
- El rival no tiene a Franz Wagner (6.9 asistencias por partido)
- Minutos: 27 esperados (titular, ±7)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 26.6 esperados (titular, ±6.5).
- ✅ Forma: 3.0 en sus últimos 5, 2.2 esta temporada (21 partidos), 2.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.8% de las canastas de sus compañeros en pista × 16.7 canastas de compañeros esperadas (su equipo 36.4 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -3% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 2, 2 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Franz Wagner (titular); +1.5% en esta estadística.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Asistencias **2.4** (por componentes 2.1 · por tasa por minuto y defensa rival 2.4): asiste el 12.8% de las canastas de sus compañeros en pista × 16.7 canastas de compañeros esperadas (su equipo 36.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.6 | 25.5 | 24.3 | 20.9 | 22.0 |
| Asistencias | 3.0 | 2.3 | 2.2 | 2.2 | 2.0 |
| % de las canastas de compañeros que asiste | 15.7% | 12.4% | 12.3% | 15.3% | 14.2% |
| Pérdidas por jugada | 21.7% | 22.7% | 18.8% | 13.0% | 11.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +0%, vs defensa débil +7%; rebotes: vs defensa fuerte -1%, vs defensa media -7%, vs defensa débil +7%; asistencias: vs defensa fuerte +7%, vs defensa media -17%, vs defensa débil +5%; triples: vs defensa fuerte +5%, vs defensa media -4%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 38% | 35% | 35% |
| bajo el aro | 30% | 55% | 67% | 68% |
| triple de esquina | 17% | 43% | 38% | 39% |
| pintura | 14% | 38% | 45% | 44% |
| media distancia | 2% | 35% | 41% | 42% |

#### Noah Clowney (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **27.1** (± 6.5); 91 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Noah Clowney: más de 12.5 pts+reb+ast** (62%). Con 80% de probabilidad: más de 10.5 / menos de 21.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en pts+reb+ast: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 16.3 pts+reb+ast?** (línea 12.5; 27.1 minutos esperados)

En corto:

- La pasó en 15 de 26 esta temporada (falló con 6, 12, 4, 11)
- Con 23+ minutos (hoy se esperan 27): 10 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 7 de 11 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 23+ minutos: 9 de 11, con 19.8 de media (últimos 60 partidos)
- El rival es #15 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -0% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 31% de acierto); el rival es #16 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (21% de sus tiros, 39% de acierto); el rival es #8 de 30 en acierto que deja ahí (39%, liga 38%)
- El rival es #8 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +3% frente a la media)
- Puntería: en sus últimos 10 metió el 99% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 64% (36% de acierto), penetración 23% (59% de acierto), corte 6% (71% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.13 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.0 tiros de campo y 2.6 libres esperados (1.05 puntos por tiro)
- Transición: el rival concede 12.7 puntos por partido al contraataque (#21 de 30, #1 = el que más); él anota 0.7 así por partido (ajuste aplicado -0.7%)
- El rival no tiene a Franz Wagner (38.9 pts+reb+ast por partido)
- Minutos: 27 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 27.1 esperados (suplente, ±6.5).
- ✅ Forma: 14.6 en sus últimos 5, 13.5 esta temporada (26 partidos), 18.9 la temporada pasada (línea 12.5).
- ➖ Cómo produce puntos: 8.0 tiros de campo (su ritmo 10.7 por 36'; el rival concede -3% de tiros) × 1.05 puntos por tiro [triple frontal 40% de sus tiros al 31% (rival concede 35%, liga 35%); triple de esquina 21% de sus tiros al 39% (rival concede 39%, liga 38%); pintura 20% de sus tiros al 46% (rival concede 44%, liga 45%); bajo el aro 16% de sus tiros al 67% (rival concede 68%, liga 67%)] + 2.6 tiros libres × 79%.
- ➖ Cómo produce rebotes: defensivos 3.4 = captura el 14.1% de los fallos del rival en pista × 42.7 fallos esperados del rival (liga 46.9) × 56% del partido; ofensivos 0.9 = 3.4% de los fallos de su equipo × 44.8.
- ➖ Cómo produce asistencias: asiste el 8.0% de las canastas de sus compañeros en pista × 17.2 canastas de compañeros esperadas (su equipo 36.4 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -0% de puntos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 4, 4, 17, 19 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Franz Wagner (titular); +1.1% en esta estadística.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables.
- Puntos **10.7** (por componentes 10.4 · por tasa por minuto y defensa rival 10.6): 8.0 tiros de campo (su ritmo 10.7 por 36'; el rival concede -3% de tiros) × 1.05 puntos por tiro [triple frontal 40% de sus tiros al 31% (rival concede 35%, liga 35%); triple de esquina 21% de sus tiros al 39% (rival concede 39%, liga 38%); pintura 20% de sus tiros al 46% (rival concede 44%, liga 45%); bajo el aro 16% de sus tiros al 67% (rival concede 68%, liga 67%)] + 2.6 tiros libres × 79%.
- Rebotes **4.2** (por componentes 4.2 · por tasa por minuto y defensa rival 4.1): defensivos 3.4 = captura el 14.1% de los fallos del rival en pista × 42.7 fallos esperados del rival (liga 46.9) × 56% del partido; ofensivos 0.9 = 3.4% de los fallos de su equipo × 44.8.
- Asistencias **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): asiste el 8.0% de las canastas de sus compañeros en pista × 17.2 canastas de compañeros esperadas (su equipo 36.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.6 | 26.3 | 23.3 | 27.1 | 26.0 |
| Puntos | 10.2 | 10.9 | 8.4 | 12.4 | 5.5 |
| Tiros de campo intentados | 7.2 | 8.0 | 6.5 | 9.6 | 7.2 |
| % tiros de campo | 38.9% | 45.0% | 43.5% | 39.8% | 20.7% |
| Triples intentados | 4.2 | 4.8 | 3.9 | 6.0 | 4.8 |
| % triples | 33.3% | 39.6% | 34.3% | 32.9% | 10.5% |
| Tiros libres intentados | 3.6 | 2.2 | 1.9 | 3.4 | 2.2 |
| % tiros libres | 88.9% | 81.8% | 77.6% | 80.2% | 88.9% |
| Jugadas que usa por 36 min | 11.3 | 13.4 | 12.5 | 16.8 | 12.8 |
| Rebotes | 3.4 | 3.7 | 3.9 | 4.1 | 3.2 |
| % de los fallos del rival que captura | 13.4% | 12.1% | 14.1% | 13.5% | 11.9% |
| % de los fallos de su equipo que captura | 0.0% | 2.5% | 3.6% | 2.9% | 2.8% |
| Asistencias | 1.0 | 1.5 | 1.2 | 1.6 | 2.2 |
| % de las canastas de compañeros que asiste | 5.0% | 8.0% | 7.3% | 8.6% | 12.3% |
| Pérdidas por jugada | 2.2% | 8.2% | 10.0% | 12.3% | 10.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -2%, vs defensa débil +6%; rebotes: vs defensa fuerte -18%, vs defensa media -10%, vs defensa débil +22%; asistencias: vs defensa fuerte -5%, vs defensa media +8%, vs defensa débil +1%; triples: vs defensa fuerte -11%, vs defensa media -17%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 31% | 35% | 35% |
| triple de esquina | 21% | 39% | 38% | 39% |
| pintura | 20% | 46% | 45% | 44% |
| bajo el aro | 16% | 67% | 67% | 68% |
| media distancia | 3% | 37% | 41% | 42% |

## Cleveland Cavaliers @ Detroit Pistons

Diferencia esperada: Detroit Pistons por 1.5.

Parte de lesiones: Javonte Green (Out); Taurean Prince (Out); Paul Reed (Out); Isaiah Joe (Day-To-Day); Cade Cunningham (Out); Nae'Qwan Tomlin (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| CLE | Donovan Mitchell | 23.7 | 26.4 | -4% | 4.2 | -2.8" |
| CLE | James Harden | 18.4 | 23.7 | -5% | 4.1 | +0.2" |
| DET | Daniss Jenkins | 16.2 | 16.5 | -0% | 3.6 | -0.5" |
| CLE | Evan Mobley | 15.2 | 14.8 | -7% | 8.0 | +1.5" |
| DET | Isaiah Joe | 18.5 | 17.1 | +0% | 3.4 | -0.5" |
| DET | Ausar Thompson | 11.2 | 11.3 | -2% | 7.1 | +2.5" |
| DET | Duncan Robinson | 16.0 | 13.3 | +3% | 2.7 | -1.0" |
| CLE | Jarrett Allen | 12.4 | 13.2 | -6% | 8.3 | -0.5" |
| CLE | Sam Merrill | 9.3 | 9.3 | -5% | 2.6 | -0.8" |
| DET | John Collins | 14.5 | 14.4 | +2% | 4.9 | +1.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Daniss Jenkins: menos de 1.5 robos** | **70%** | 73% | 65% | 1.0 ± 1.0 | 7/10 | 18/26 | 0, 0, 0, 0, 4 | 1.43 (70%) |
| **Thomas Bryant: más de 4.5 puntos** ⚠️ suplente | **68%** | 72% | 63% | 6.7 ± 3.4 | 7/10 | 14/18 | 0, 0, 4, 9, 13 | 1.50 (67%) |
| **Peyton Watson: más de 0.5 triples** ⚠️ suplente | **66%** | 67% | 65% | 1.2 ± 1.1 | 7/10 | 16/23 | 0, 1 | 1.44 (70%) |
| **Ausar Thompson: más de 0.5 tapones** | **65%** | 65% | 64% | 1.2 ± 1.2 | 9/10 | 17/25 | 2, 1, 0, 2, 1 | 1.44 (69%) |
| **John Collins: menos de 1.5 asistencias** | **65%** | 67% | 61% | 1.2 ± 1.1 | 7/10 | 21/26 | 0, 0 | 1.55 (65%) |
| **Evan Mobley: menos de 1.5 tapones** | **64%** | 64% | 64% | 1.3 ± 1.1 | 8/10 | 12/16 | 2, 2, 5, 2, 2 | 1.44 (69%) |
| **Isaiah Joe: más de 2.5 triples** | **63%** | 68% | 57% | 3.7 ± 2.0 | 8/10 | 9/15 | 6, 4 | 1.65 (61%) |
| **Isaiah Joe: más de 16.5 pts+ast** | **63%** | 72% | 49% | 22.1 ± 6.6 | 8/10 | 8/15 | 25, 18 | 1.91 (52%) |

### Fichas de los jugadores destacados

#### Daniss Jenkins (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **32.8** (± 3.0); 110 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -4%, asistencias +20%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Daniss Jenkins: menos de 1.5 robos** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en robos: -3% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.0 robos?** (línea 1.5; 32.8 minutos esperados)

En corto:

- La pasó en 18 de 26 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 10 de 12, con 0.8 de media (últimos 60 partidos)
- El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.4 balones por partido con él en pista y robó el 9%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.8 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (26 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -3%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0, 4 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -4%, asistencias +20%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 9.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 32.9 | 31.4 | 20.3 | 26.6 |
| Robos | 0.8 | 0.9 | 1.0 | 0.8 | 0.8 |
| % de las pérdidas del rival que roba | 8.7% | 8.7% | 9.2% | 11.4% | 9.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media +12%, vs defensa débil +8%; rebotes: vs defensa fuerte -4%, vs defensa media -9%, vs defensa débil +12%; asistencias: vs defensa fuerte -16%, vs defensa media +8%, vs defensa débil +6%; triples: vs defensa fuerte -6%, vs defensa media -0%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 36% | 35% | 36% |
| pintura | 24% | 37% | 45% | 44% |
| bajo el aro | 18% | 57% | 67% | 65% |
| media distancia | 16% | 45% | 41% | 42% |
| triple de esquina | 14% | 41% | 38% | 39% |

#### Thomas Bryant (pívots) vs Detroit Pistons

- Minutos esperados: **14.8** (± 3.0); 86 partidos en la base.
- Su prop más probable hoy: **Thomas Bryant: más de 4.5 puntos** (68%). Con 80% de probabilidad: más de 3.5 / menos de 9.5.
- Defensa de Detroit Pistons contra pívots en puntos: -7% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 6.7 puntos?** (línea 4.5; 14.8 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 4, 2, 0, 4)
- Con 11+ minutos (hoy se esperan 15): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a pívots: 11 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 11+ minutos: 14 de 16, con 7.6 de media (últimos 60 partidos)
- El rival es #30 de 30 en puntos que concede a pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 34% de acierto); el rival es #30 de 30 en acierto que deja ahí (32%, liga 35%)
- Su segunda zona es bajo el aro (32% de sus tiros, 69% de acierto); el rival es #25 de 30 en acierto que deja ahí (65%, liga 67%)
- El rival es #14 de 30 en tiros libres que concede a pívots (#1 = el que más; -0% frente a la media)
- Puntería: en sus últimos 10 metió el 92% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 56% (32% de acierto), penetración 14% (50% de acierto), corte 11% (75% de acierto); en recibe y tira el rival es #26 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.7 tiros de campo y 2.3 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 12.3 puntos por partido al contraataque (#24 de 30, #1 = el que más); él anota 0.2 así por partido (ajuste aplicado -0.6%)
- Minutos: 15 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 14.8 esperados (suplente, ±3.0).
- ✅ Forma: 4.8 en sus últimos 5, 7.3 esta temporada (18 partidos), 6.1 la temporada pasada (línea 4.5).
- ➖ Cómo produce puntos: 4.7 tiros de campo (su ritmo 12.0 por 36'; el rival concede -4% de tiros) × 1.09 puntos por tiro [triple frontal 41% de sus tiros al 34% (rival concede 32%, liga 35%); bajo el aro 32% de sus tiros al 69% (rival concede 65%, liga 67%); triple de esquina 12% de sus tiros al 37% (rival concede 39%, liga 38%); pintura 11% de sus tiros al 53% (rival concede 44%, liga 45%)] + 2.3 tiros libres × 77%.
- ❌ Defensa: el rival concede -10% de puntos por minuto a pívots (defensa fuerte); ajuste aplicado -7%; en su zona principal (triple) el rival concede 32% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 0, 4, 9, 13 (2 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- ⚠️ Alertas: suplente.
- Puntos **6.7** (por componentes 6.9 · por tasa por minuto y defensa rival 6.6): 4.7 tiros de campo (su ritmo 12.0 por 36'; el rival concede -4% de tiros) × 1.09 puntos por tiro [triple frontal 41% de sus tiros al 34% (rival concede 32%, liga 35%); bajo el aro 32% de sus tiros al 69% (rival concede 65%, liga 67%); triple de esquina 12% de sus tiros al 37% (rival concede 39%, liga 38%); pintura 11% de sus tiros al 53% (rival concede 44%, liga 45%)] + 2.3 tiros libres × 77%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 15.0 | 14.5 | 14.6 | 11.4 | 9.6 |
| Puntos | 4.8 | 5.2 | 7.3 | 5.7 | 5.2 |
| Tiros de campo intentados | 4.6 | 3.8 | 4.9 | 4.2 | 5.4 |
| % tiros de campo | 30.4% | 42.1% | 46.6% | 49.0% | 29.6% |
| Triples intentados | 3.6 | 2.6 | 2.8 | 2.1 | 2.4 |
| % triples | 16.7% | 26.9% | 33.3% | 34.3% | 25.0% |
| Tiros libres intentados | 2.0 | 1.7 | 2.4 | 1.0 | 1.6 |
| % tiros libres | 70.0% | 76.5% | 76.7% | 81.2% | 87.5% |
| Jugadas que usa por 36 min | 15.1 | 12.5 | 15.6 | 16.2 | 24.4 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -6%, vs defensa débil +4%; rebotes: vs defensa fuerte -4%, vs defensa media -2%, vs defensa débil +6%; asistencias: vs defensa fuerte -14%, vs defensa media -13%, vs defensa débil +27%; triples: vs defensa fuerte +7%, vs defensa media -16%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 34% | 35% | 32% |
| bajo el aro | 32% | 69% | 67% | 65% |
| triple de esquina | 12% | 37% | 38% | 39% |
| pintura | 11% | 53% | 45% | 44% |
| media distancia | 4% | 36% | 41% | 39% |

#### Peyton Watson (bases/escoltas) vs Detroit Pistons

- Minutos esperados: **24.5** (± 5.0); 76 partidos en la base.
- Su prop más probable hoy: **Peyton Watson: más de 0.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra bases/escoltas en triples: -5% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 triples?** (línea 0.5; 24.5 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 11 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 18 de 24, con 1.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- Su zona principal es triple frontal (21% de sus tiros, 30% de acierto); el rival es #30 de 30 en acierto que deja ahí (32%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 44% (35% de acierto), penetración 30% (51% de acierto), creado 10% (27% de acierto); en recibe y tira el rival es #26 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.7 triples intentados esperados al 34%
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 24.5 esperados (suplente, ±5.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (23 partidos), 1.5 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.7 triples intentados (su ritmo 5.7 por 36'; el rival concede +0% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede -8% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 32% (liga 35%).
- ✅ Altura: mide 6'8", 3.2 pulgadas más que los bases/escoltas del rival (+1.1% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- ⚠️ Alertas: suplente.
- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 3.7 triples intentados (su ritmo 5.7 por 36'; el rival concede +0% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.6 | 26.2 | 27.0 | 29.8 | 37.5 |
| Triples anotados | 1.0 | 1.2 | 1.2 | 1.5 | 0.5 |
| Triples intentados | 4.4 | 4.0 | 4.3 | 3.7 | 3.5 |
| % triples | 22.7% | 30.0% | 27.6% | 41.1% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +0%, vs defensa débil +2%; rebotes: vs defensa fuerte +11%, vs defensa media -8%, vs defensa débil -3%; asistencias: vs defensa fuerte -27%, vs defensa media +7%, vs defensa débil +17%; triples: vs defensa fuerte -9%, vs defensa media -7%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 30% | 63% | 67% | 65% |
| pintura | 23% | 43% | 45% | 44% |
| triple frontal | 21% | 30% | 35% | 32% |
| triple de esquina | 17% | 40% | 38% | 39% |
| media distancia | 9% | 41% | 41% | 39% |

#### Ausar Thompson (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **30.6** (± 3.0); 109 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -5%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ausar Thompson: más de 0.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en tapones: -9% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.2 tapones?** (línea 0.5; 30.6 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 11 de 14, con 1.2 de media (últimos 60 partidos)
- El rival es #25 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de tapón (últimos 10): 32.4 tiros de 2 del rival por partido con él en pista; taponó el 5.9%
- El rival es #24 de 30 en tiros de 2 por partido (#1 = el que más; 49.1)
- El 48% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #10 de 30
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 30.6 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.2 esta temporada (25 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.0% de los tiros de 2 del rival en pista × 47.0 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -9% de tapones por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -9%.
- ✅ Altura: mide 6'7", 2.5 pulgadas más que los bases/escoltas del rival (+1.9% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0, 2, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -5%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): tapona el 4.0% de los tiros de 2 del rival en pista × 47.0 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.8 | 30.9 | 29.9 | 26.5 | 26.8 |
| Tapones | 1.8 | 1.9 | 1.2 | 1.1 | 1.2 |
| % de los tiros de 2 del rival que tapona | 5.3% | 5.9% | 4.0% | 4.1% | 5.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +0%; rebotes: vs defensa fuerte -8%, vs defensa media +4%, vs defensa débil +5%; asistencias: vs defensa fuerte +6%, vs defensa media -10%, vs defensa débil +2%; triples: vs defensa fuerte -9%, vs defensa media +70%, vs defensa débil -49%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 56% | 68% | 67% | 65% |
| pintura | 33% | 39% | 45% | 44% |
| media distancia | 6% | 30% | 41% | 42% |
| triple de esquina | 3% | 28% | 38% | 39% |
| triple frontal | 1% | 33% | 35% | 36% |

#### John Collins (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **26.3** (± 5.0); 95 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +9%, asistencias +7%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **John Collins: menos de 1.5 asistencias** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en asistencias: +4% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.2 asistencias?** (línea 1.5; 26.3 minutos esperados)

En corto:

- La pasó en 21 de 26 esta temporada (falló con 2, 2, 2, 2)
- Con 22+ minutos (hoy se esperan 26): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 13 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 7 de 13, con 1.3 de media (últimos 60 partidos)
- El rival es #12 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Asistencias esperadas: 1.1 por partido si sus compañeros metieran lo normal (tiene 1.1; con él en pista metieron el 101% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.3%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cade Cunningham: más tiros y balón para él
- Minutos: 26 esperados (titular, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 26.3 esperados (titular, ±5.0).
- ✅ Forma: 1.4 en sus últimos 5, 0.8 esta temporada (26 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.9% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 41.5 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +4% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +9%, asistencias +7%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cade Cunningham: más tiros para él.
- Asistencias **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): asiste el 5.9% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 41.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 26.1 | 25.8 | 27.0 | 28.5 |
| Asistencias | 1.4 | 1.1 | 0.8 | 1.0 | 0.0 |
| % de las canastas de compañeros que asiste | 7.8% | 6.2% | 4.5% | 5.2% | 0.0% |
| Pérdidas por jugada | 15.9% | 15.8% | 12.8% | 11.7% | 4.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -11%, vs defensa débil +11%; rebotes: vs defensa fuerte -1%, vs defensa media -5%, vs defensa débil +6%; asistencias: vs defensa fuerte -27%, vs defensa media +25%, vs defensa débil +9%; triples: vs defensa fuerte -17%, vs defensa media +6%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 72% | 67% | 65% |
| pintura | 21% | 44% | 45% | 44% |
| triple de esquina | 19% | 41% | 38% | 39% |
| triple frontal | 18% | 42% | 35% | 36% |
| media distancia | 7% | 43% | 41% | 42% |

## LA Clippers @ Miami Heat

Diferencia esperada: Miami Heat por 11.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Aaron Gordon (Out); Jordan Miller (Out); Zeke Nnaji (Out); Bradley Beal (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIA | Davion Mitchell | 15.1 | 13.7 | +2% | 2.6 | -3.9" |
| MIA | Bam Adebayo | 19.6 | 20.3 | +1% | 8.6 | -3.7" |
| LAC | Brandon Ingram | 18.3 | 16.3 | +1% | 5.7 | -0.8" |
| MIA | Giannis Antetokounmpo | 26.2 | 25.7 | -1% | 11.8 | +3.3" |
| LAC | Darius Garland | 18.2 | 17.9 | +3% | 2.3 | -1.9" |
| LAC | Rui Hachimura | 12.9 | 14.5 | +1% | 5.8 | -0.8" |
| MIA | Pelle Larsson | 11.2 | 10.4 | +2% | 3.0 | +1.1" |
| LAC | Derrick Jones Jr. | 10.2 | 11.6 | +1% | 4.4 | -2.8" |
| MIA | Klay Thompson | 15.1 | 13.3 | +2% | 2.0 | +1.1" |
| LAC | Max Strus | 8.5 | 5.6 | +3% | 4.5 | +2.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Kobe Sanders: menos de 3.5 rebotes** ⚠️ suplente | **71%** | 79% | 59% | 2.1 ± 1.8 | 9/10 | 18/24 | 2, 4 | 1.59 (63%) |
| **Kobe Sanders: menos de 9.5 puntos** ⚠️ suplente | **69%** | 80% | 53% | 6.2 ± 4.7 | 10/10 | 21/24 | 4, 10 | 1.77 (57%) |
| **Davion Mitchell: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 7/10 | 17/26 | 4, 2, 3 | 1.44 (70%) |
| **Pelle Larsson: más de 0.5 robos** | **67%** | 69% | 64% | 1.2 ± 1.1 | 6/10 | 17/22 | 1, 0, 3 | 1.49 (67%) |
| **Giannis Antetokounmpo: menos de 1.5 tapones** | **67%** | 68% | 65% | 1.1 ± 1.0 | 7/10 | 16/24 | 3 | 1.41 (71%) |
| **Ryan Conwell: más de 0.5 robos** ⚠️ suplente | **66%** | 69% | 62% | 1.1 ± 1.1 | 8/10 | 16/24 | 0 | 1.54 (65%) |
| **Andrew Wiggins: más de 0.5 triples** ⚠️ suplente | **65%** | 67% | 63% | 1.1 ± 1.1 | 8/10 | 20/26 | 1, 2, 3 | 1.50 (67%) |
| **Bam Adebayo: menos de 1.5 triples** | **65%** | 65% | 65% | 1.1 ± 1.1 | 5/10 | 18/26 | 1, 5, 2 | 1.44 (70%) |

### Fichas de los jugadores destacados

#### Kobe Sanders (bases/escoltas) vs Miami Heat

- Minutos esperados: **15.8** (± 8.1); 92 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Kobe Sanders: menos de 3.5 rebotes** (71%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Miami Heat contra bases/escoltas en rebotes: +7% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.1 rebotes?** (línea 3.5; 15.8 minutos esperados)

En corto:

- La pasó en 18 de 24 esta temporada (falló con 5, 6, 4, 4)
- Con 12+ minutos (hoy se esperan 16): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 12+ minutos: 14 de 20, con 2.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #3 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #11 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 13.3 tiros fallados del rival y 15.9 de su equipo por partido; se queda el 11% y el 2%; el rival falla 46.7 tiros por partido (#22 de 30, #1 = el que más falla)
- Minutos: 16 esperados (suplente, ±8)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 15.8 esperados (suplente, ±8.1).
- ✅ Forma: 2.6 en sus últimos 5, 2.3 esta temporada (24 partidos), 2.3 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 1.6 = captura el 10.3% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 33% del partido; ofensivos 0.4 = 2.5% de los fallos de su equipo × 45.9.
- ❌ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ❌ Altura: mide 6'8", 5.1 pulgadas más que los bases/escoltas del rival (+1.8% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 4 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente, minutos inestables.
- Rebotes **2.1** (por componentes 2.0 · por tasa por minuto y defensa rival 2.1): defensivos 1.6 = captura el 10.3% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 33% del partido; ofensivos 0.4 = 2.5% de los fallos de su equipo × 45.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.8 | 13.4 | 18.5 | 20.0 | 22.0 |
| Rebotes | 2.6 | 1.8 | 2.3 | 2.2 | 3.0 |
| % de los fallos del rival que captura | 12.6% | 11.3% | 10.4% | 9.2% | 5.8% |
| % de los fallos de su equipo que captura | 1.9% | 1.9% | 2.7% | 2.3% | 5.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +4%, vs defensa débil +7%; rebotes: vs defensa fuerte -11%, vs defensa media +11%, vs defensa débil -1%; asistencias: vs defensa fuerte -6%, vs defensa media -11%, vs defensa débil +16%; triples: vs defensa fuerte -16%, vs defensa media +15%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 36% | 35% | 35% |
| pintura | 18% | 41% | 45% | 47% |
| triple de esquina | 17% | 43% | 38% | 39% |
| bajo el aro | 16% | 69% | 67% | 65% |
| media distancia | 11% | 37% | 41% | 42% |

#### Davion Mitchell (bases/escoltas) vs LA Clippers

- Minutos esperados: **34.2** (± 4.2); 96 partidos en la base.
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Davion Mitchell: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.2 robos?** (línea 0.5; 34.2 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 9 de 11, con 1.5 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.6 balones por partido con él en pista y robó el 9%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Aaron Gordon (0.7 robos por partido)
- Minutos: 34 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 34.2 esperados (titular, ±4.2).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (26 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.0% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 2, 3 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 11.0% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 35.5 | 35.5 | 28.8 | 36.0 |
| Robos | 0.8 | 1.0 | 1.2 | 1.0 | 3.0 |
| % de las pérdidas del rival que roba | 8.2% | 9.4% | 10.7% | 11.9% | 21.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media +1%, vs defensa débil -7%; rebotes: vs defensa fuerte -13%, vs defensa media +2%, vs defensa débil +22%; asistencias: vs defensa fuerte -1%, vs defensa media +0%, vs defensa débil +0%; triples: vs defensa fuerte -7%, vs defensa media -1%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 39% | 35% | 36% |
| bajo el aro | 29% | 64% | 67% | 70% |
| pintura | 23% | 49% | 45% | 45% |
| triple de esquina | 6% | 43% | 38% | 39% |
| media distancia | 5% | 42% | 41% | 40% |

#### Pelle Larsson (bases/escoltas) vs LA Clippers

- Minutos esperados: **27.2** (± 4.0); 92 partidos en la base.
- Su prop más probable hoy: **Pelle Larsson: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.2 robos?** (línea 0.5; 27.2 minutos esperados)

En corto:

- La pasó en 17 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 21, con 1.2 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 13%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Aaron Gordon (0.7 robos por partido)
- Minutos: 27 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 27.2 esperados (titular, ±4.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (22 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.9% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 3 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.2** (por componentes 1.0 · por tasa por minuto y defensa rival 1.2): roba el 11.9% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 27.4 | 27.9 | 26.7 | 22.3 |
| Robos | 1.4 | 1.1 | 1.2 | 0.7 | 1.3 |
| % de las pérdidas del rival que roba | 17.9% | 12.9% | 12.1% | 8.9% | 13.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -2%, vs defensa débil +3%; rebotes: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +7%; asistencias: vs defensa fuerte -15%, vs defensa media -2%, vs defensa débil +18%; triples: vs defensa fuerte -28%, vs defensa media +16%, vs defensa débil +29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 70% | 67% | 70% |
| triple frontal | 28% | 33% | 35% | 36% |
| pintura | 24% | 44% | 45% | 45% |
| triple de esquina | 10% | 39% | 38% | 39% |
| media distancia | 2% | 33% | 41% | 40% |

#### Giannis Antetokounmpo (aleros/ala-pívots) vs LA Clippers

- Minutos esperados: **31.7** (± 3.0); 59 partidos en la base.
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Giannis Antetokounmpo: menos de 1.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra aleros/ala-pívots en tapones: -12% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.1 tapones?** (línea 1.5; 31.7 minutos esperados)

En corto:

- La pasó en 16 de 24 esta temporada (falló con 2, 2, 2, 3)
- Con 28+ minutos (hoy se esperan 32): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 11 de 17, con 1.2 de media (últimos 60 partidos)
- El rival es #26 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -12% frente a la media)
- Oportunidades de tapón (últimos 10): 35.0 tiros de 2 del rival por partido con él en pista; taponó el 3.1%
- El rival es #23 de 30 en tiros de 2 por partido (#1 = el que más; 49.1)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #13 de 30
- El rival no tiene a Aaron Gordon (0.6 tapones por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 3 en contra):

- ✅ Minutos: 31.7 esperados (titular, ±3.0).
- ❌ Forma: 1.6 en sus últimos 5, 1.2 esta temporada (24 partidos), 0.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.3% de los tiros de 2 del rival en pista × 50.5 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -12% de tapones por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -12%.
- ❌ Altura: mide 6'11", 3.3 pulgadas más que los aleros/ala-pívots del rival (+2.5% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Tapones **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): tapona el 3.3% de los tiros de 2 del rival en pista × 50.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 32.5 | 32.3 | 28.9 | 41.0 |
| Tapones | 1.6 | 1.1 | 1.2 | 0.7 | 3.0 |
| % de los tiros de 2 del rival que tapona | 4.5% | 3.1% | 3.7% | 2.2% | 9.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -2%, vs defensa débil +7%; rebotes: vs defensa fuerte -10%, vs defensa media -2%, vs defensa débil +16%; asistencias: vs defensa fuerte +1%, vs defensa media -2%, vs defensa débil -0%; triples: vs defensa fuerte +2%, vs defensa media +14%, vs defensa débil -14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 75% | 67% | 70% |
| pintura | 17% | 50% | 45% | 45% |
| media distancia | 14% | 37% | 41% | 40% |
| triple frontal | 9% | 30% | 35% | 36% |
| triple de esquina | 0% | 38% | 38% | 39% |

#### Ryan Conwell (bases/escoltas) vs LA Clippers

- Minutos esperados: **24.1** (± 3.8); 24 partidos en la base.
- partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Ryan Conwell: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos?** (línea 0.5; 24.1 minutos esperados)

En corto:

- La pasó en 16 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 5 de 7 (últimos 40 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.5 balones por partido con él en pista y robó el 15%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Aaron Gordon (0.7 robos por partido)
- Minutos: 24 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 24.1 esperados (suplente, ±3.8).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (24 partidos) (línea 0.5).
- ➖ Cómo produce robos: roba el 13.5% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 13.5% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.8 | 22.5 | 20.0 | - | 17.0 |
| Robos | 1.0 | 1.1 | 0.9 | - | 0.0 |
| % de las pérdidas del rival que roba | 12.2% | 14.7% | 13.6% | - | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +8%, vs defensa media +2%, vs defensa débil -16%; rebotes: vs defensa fuerte +28%, vs defensa media -66%, vs defensa débil +14%; asistencias: vs defensa fuerte -21%, vs defensa media -13%, vs defensa débil +26%; triples: vs defensa fuerte -20%, vs defensa media -4%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 39% | 35% | 36% |
| triple de esquina | 25% | 38% | 38% | 39% |
| bajo el aro | 12% | 67% | 67% | 70% |
| pintura | 11% | 41% | 45% | 45% |
| media distancia | 3% | 34% | 41% | 40% |

## Houston Rockets @ Memphis Grizzlies

Diferencia esperada: Houston Rockets por 4.5.

Parte de lesiones: Steven Adams (Day-To-Day); Ty Jerome (Out); Quinten Post (Day-To-Day); Lawson Lovering (Day-To-Day); Cameron Boozer (Out); Karim Lopez (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| HOU | Kevin Durant | 20.7 | 22.8 | -1% | 5.1 | +3.9" |
| HOU | Alperen Sengun | 20.1 | 22.7 | +0% | 9.1 | -0.6" |
| HOU | Amen Thompson | 15.7 | 18.8 | +2% | 6.7 | +4.0" |
| MEM | Cedric Coward | 18.5 | 21.0 | -3% | 7.6 | -5.0" |
| MEM | Cam Spencer | 16.5 | 16.5 | -2% | 3.5 | -0.5" |
| HOU | Jabari Smith Jr. | 13.8 | 15.2 | -1% | 6.7 | +3.9" |
| HOU | Fred VanVleet | 11.8 | 11.2 | +1% | 2.6 | -3.0" |
| MEM | Kris Murray | 7.5 | 7.2 | -3% | 4.1 | -2.0" |
| MEM | Jaylen Wells | 10.1 | 9.8 | -3% | 3.0 | -3.0" |
| MEM | Zach Edey | 9.9 | 8.5 | -3% | 7.4 | +4.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Kris Murray: más de 0.5 robos** | **73%** | 77% | 66% | 1.6 ± 1.3 | 8/10 | 14/24 | 0 | 1.43 (70%) |
| **Amen Thompson: menos de 1.5 robos** | **71%** | 75% | 65% | 1.0 ± 1.0 | 8/10 | 22/26 | 2, 1, 2 | 1.44 (70%) |
| **Cam Spencer: más de 0.5 robos** | **66%** | 67% | 65% | 1.2 ± 1.1 | 6/10 | 15/28 | 3, 1, 0 | 1.47 (68%) |
| **Marcus Smart: menos de 1.5 triples** ⚠️ suplente | **66%** | 66% | 65% | 1.3 ± 1.4 | 8/10 | 15/21 | 0, 3, 1 | 1.44 (69%) |
| **Cedric Coward: menos de 1.5 robos** | **65%** | 64% | 67% | 1.3 ± 1.2 | 8/10 | 17/27 | 1, 1, 2 | 1.39 (72%) |
| **Fred VanVleet: menos de 1.5 robos** | **65%** | 65% | 66% | 1.3 ± 1.3 | 7/10 | 15/22 | - | 1.42 (71%) |
| **Tari Eason: menos de 1.5 triples** ⚠️ suplente | **64%** | 64% | 65% | 1.2 ± 1.1 | 6/10 | 18/27 | 1, 1, 4, 4 | 1.44 (69%) |
| **Cam Spencer: menos de 7.5 asistencias** | **63%** | 67% | 56% | 6.4 ± 2.7 | 8/10 | 20/28 | 10, 13, 2 | 1.67 (60%) |

### Fichas de los jugadores destacados

#### Kris Murray (aleros/ala-pívots) vs Houston Rockets

- Minutos esperados: **28.3** (± 3.0); 86 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias -0%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kris Murray: más de 0.5 robos** (73%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Houston Rockets contra aleros/ala-pívots en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.6 robos?** (línea 0.5; 28.3 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 2 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 16%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.3 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (24 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 15.8% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias -0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.6** (por componentes 1.3 · por tasa por minuto y defensa rival 1.6): roba el 15.8% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 28.9 | 18.9 | 21.9 | 22.0 |
| Robos | 0.8 | 1.3 | 1.0 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 11.8% | 16.2% | 18.0% | 11.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -6%, vs defensa débil +10%; rebotes: vs defensa fuerte -22%, vs defensa media +7%, vs defensa débil +19%; asistencias: vs defensa fuerte -35%, vs defensa media +12%, vs defensa débil +13%; triples: vs defensa fuerte +17%, vs defensa media -11%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 73% | 67% | 68% |
| triple de esquina | 33% | 27% | 38% | 38% |
| triple frontal | 15% | 30% | 35% | 34% |
| pintura | 8% | 42% | 45% | 46% |
| media distancia | 0% | 41% | 41% | 40% |

#### Amen Thompson (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **32.0** (± 7.7); 110 partidos en la base.
- Su prop más probable hoy: **Amen Thompson: menos de 1.5 robos** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.0 robos?** (línea 1.5; 32.0 minutos esperados)

En corto:

- La pasó en 22 de 26 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 6 de 9, con 1.3 de media (últimos 60 partidos)
- El rival es #14 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 9%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.6 por partido)
- Minutos: 32 esperados (titular, ±8)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 32.0 esperados (titular, ±7.7).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (26 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.3% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 1, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: minutos inestables.
- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 11.3% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 32.4 | 32.6 | 37.9 | 40.3 |
| Robos | 0.8 | 0.7 | 0.9 | 1.5 | 1.7 |
| % de las pérdidas del rival que roba | 8.5% | 8.6% | 10.3% | 14.9% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media +11%, vs defensa débil +0%; rebotes: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +6%; asistencias: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil -1%; triples: vs defensa fuerte -4%, vs defensa media +12%, vs defensa débil -13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 49% | 74% | 67% | 68% |
| pintura | 32% | 42% | 45% | 45% |
| media distancia | 9% | 31% | 41% | 42% |
| triple de esquina | 7% | 31% | 38% | 40% |
| triple frontal | 4% | 34% | 35% | 34% |

#### Cam Spencer (bases/escoltas) vs Houston Rockets

- Minutos esperados: **31.4** (± 3.5); 99 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +0%, asistencias +1%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cam Spencer: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra bases/escoltas en robos: +0% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.2 robos?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 15 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 4 de 6, con 1.2 de media (últimos 60 partidos)
- El rival es #16 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +0% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.3 balones por partido con él en pista y robó el 17%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.5).
- ✅ Forma: 2.0 en sus últimos 5, 1.0 esta temporada (28 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.2% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +0% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +0%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 1, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +0%, asistencias +1%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 13.2% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 29.8 | 25.3 | 24.0 | 25.0 |
| Robos | 2.0 | 1.4 | 1.0 | 0.7 | 1.3 |
| % de las pérdidas del rival que roba | 22.7% | 16.9% | 12.9% | 9.9% | 21.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +16%; rebotes: vs defensa fuerte -9%, vs defensa media -13%, vs defensa débil +19%; asistencias: vs defensa fuerte -5%, vs defensa media -16%, vs defensa débil +18%; triples: vs defensa fuerte -21%, vs defensa media +1%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 45% | 35% | 34% |
| pintura | 24% | 50% | 45% | 46% |
| media distancia | 15% | 47% | 41% | 40% |
| bajo el aro | 7% | 64% | 67% | 68% |
| triple de esquina | 6% | 45% | 38% | 38% |

#### Marcus Smart (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **23.9** (± 5.1); 92 partidos en la base.
- Su prop más probable hoy: **Marcus Smart: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.3 triples?** (línea 1.5; 23.9 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 2, 2, 2, 2)
- Con 20+ minutos (hoy se esperan 24): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 7 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 9 de 14, con 1.7 de media (últimos 60 partidos)
- El rival es #8 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (43% de sus tiros, 29% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 54% (24% de acierto), creado 22% (15% de acierto), penetración 18% (56% de acierto); en recibe y tira el rival es #24 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.3 triples intentados esperados al 32%
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 23.9 esperados (suplente, ±5.1).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (21 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.3 triples intentados (su ritmo 6.3 por 36'; el rival concede +2% de triples en su reparto) × 32% esperado.
- ❌ Defensa: el rival concede +5% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 3, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: suplente.
- Triples **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): 4.3 triples intentados (su ritmo 6.3 por 36'; el rival concede +2% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 23.6 | 22.3 | 29.5 | 33.3 |
| Triples anotados | 0.8 | 0.6 | 1.1 | 1.6 | 1.3 |
| Triples intentados | 4.2 | 3.9 | 4.1 | 4.8 | 4.3 |
| % triples | 19.0% | 15.4% | 27.9% | 33.5% | 30.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -4%, vs defensa débil -3%; rebotes: vs defensa fuerte -4%, vs defensa media -5%, vs defensa débil +10%; asistencias: vs defensa fuerte -2%, vs defensa media -1%, vs defensa débil +6%; triples: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 43% | 29% | 35% | 34% |
| pintura | 20% | 41% | 45% | 45% |
| triple de esquina | 18% | 38% | 38% | 40% |
| bajo el aro | 12% | 65% | 67% | 68% |
| media distancia | 6% | 40% | 41% | 42% |

#### Cedric Coward (aleros/ala-pívots) vs Houston Rockets

- Minutos esperados: **32.0** (± 3.0); 88 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +0%, asistencias +1%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cedric Coward: menos de 1.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra aleros/ala-pívots en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.3 robos?** (línea 1.5; 32.0 minutos esperados)

En corto:

- La pasó en 17 de 27 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 8 de 11, con 1.0 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.1 balones por partido con él en pista y robó el 8%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.0 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.3 esta temporada (27 partidos), 0.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.6% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +0%, asistencias +1%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 12.6% de las pérdidas del rival en pista × 14.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 30.7 | 29.6 | 25.9 | 28.0 |
| Robos | 0.8 | 0.7 | 1.3 | 0.6 | 1.3 |
| % de las pérdidas del rival que roba | 8.7% | 7.7% | 14.5% | 8.5% | 15.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media +11%, vs defensa débil +11%; rebotes: vs defensa fuerte -4%, vs defensa media -0%, vs defensa débil +6%; asistencias: vs defensa fuerte -12%, vs defensa media -7%, vs defensa débil +16%; triples: vs defensa fuerte -15%, vs defensa media +9%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 38% | 35% | 34% |
| pintura | 26% | 48% | 45% | 46% |
| bajo el aro | 22% | 69% | 67% | 68% |
| triple de esquina | 9% | 33% | 38% | 38% |
| media distancia | 6% | 38% | 41% | 40% |

## Phoenix Suns @ Milwaukee Bucks

Diferencia esperada: Phoenix Suns por 6.5.

Parte de lesiones: Myles Turner (Out); Kyle Kuzma (Out); Luke Kennard (Out); Collin Gillespie (Out); Tyler Herro (Day-To-Day); Jaime Jaquez Jr. (Out); Mark Williams (Out); Koa Peat (Out); Nate Ament (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHX | Devin Booker | 26.6 | 26.8 | +2% | 3.2 | +0.7" |
| MIL | Kel'el Ware | 17.6 | 13.7 | +2% | 11.7 | -1.9" |
| PHX | Dillon Brooks | 20.2 | 21.9 | +3% | 4.0 | -1.4" |
| MIL | Tyler Herro | 19.1 | 20.3 | +1% | 3.8 | +1.5" |
| MIL | Ryan Rollins | 18.6 | 13.7 | +1% | 4.3 | -0.5" |
| PHX | Miles Bridges | 14.9 | 14.1 | +2% | 6.4 | -1.4" |
| MIL | Pete Nance | 8.2 | 6.8 | -3% | 4.4 | +1.1" |
| MIL | Nate Ament | 10.6 | 6.1 | -3% | 5.4 | +2.1" |
| PHX | Dejounte Murray | 12.6 | 9.8 | +2% | 3.9 | -0.3" |
| PHX | Jordan Goodwin | 9.1 | 6.7 | +3% | 4.9 | -1.3" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Dillon Brooks: más de 1.5 triples** | **67%** | 70% | 61% | 2.6 ± 1.6 | 7/10 | 17/26 | - | 1.54 (65%) |
| **Ryan Rollins: menos de 1.5 robos** | **66%** | 69% | 62% | 1.2 ± 1.3 | 7/10 | 21/26 | 3, 1 | 1.50 (67%) |
| **Kel'el Ware: más de 0.5 robos** | **65%** | 67% | 62% | 1.1 ± 1.1 | 7/10 | 17/28 | 1 | 1.53 (66%) |
| **Devin Booker: más de 0.5 robos** | **65%** | 68% | 61% | 1.1 ± 1.1 | 6/10 | 16/26 | 2, 1 | 1.56 (64%) |
| **Dejounte Murray: más de 0.5 triples** ⚠️ suplente | **63%** | 62% | 64% | 1.0 ± 1.1 | 7/10 | 9/13 | - | 1.48 (68%) |
| **Ryan Rollins: más de 1.5 triples** | **62%** | 65% | 58% | 2.8 ± 1.9 | 5/10 | 12/26 | 3, 2 | 1.61 (62%) |
| **Jordan Goodwin: menos de 1.5 robos** ⚠️ suplente | **62%** | 65% | 57% | 1.3 ± 1.2 | 7/10 | 13/22 | 1, 0 | 1.64 (61%) |
| **Tyler Herro: menos de 26.5 pts+reb** | **62%** | 68% | 52% | 22.9 ± 8.2 | 7/10 | 16/26 | 25 | 1.82 (55%) |

### Fichas de los jugadores destacados

#### Dillon Brooks (aleros/ala-pívots) vs Milwaukee Bucks

- Minutos esperados: **31.9** (± 3.0); 87 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (2 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dillon Brooks: más de 1.5 triples** (67%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Milwaukee Bucks contra aleros/ala-pívots en triples: +9% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 2.6 triples?** (línea 1.5; 31.9 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 1, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 7 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 8 de 12, con 2.8 de media (últimos 60 partidos)
- El rival es #1 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Su zona principal es triple frontal (31% de sus tiros, 37% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): creado 34% (46% de acierto), recibe y tira 26% (54% de acierto), poste 19% (49% de acierto); en creado el rival es #1 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 0.94 de media)
- Oportunidades: 5.9 triples intentados esperados al 39%
- El rival no tiene a Kyle Kuzma (2.1 triples por partido), Jaime Jaquez Jr. (1.2 triples por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.9 esperados (titular, ±3.0).
- ✅ Forma: 2.8 en sus últimos 5, 2.1 esta temporada (26 partidos), 2.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 5.9 triples intentados (su ritmo 6.2 por 36'; el rival concede +8% de triples en su reparto) × 39% esperado.
- ✅ Defensa: el rival concede +14% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Kyle Kuzma, Jaime Jaquez Jr. (titulares); +3.4% en esta estadística.
- ⚠️ sin Collin Gillespie: muestra insuficiente (2 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **2.6** (por componentes 2.3 · por tasa por minuto y defensa rival 2.6): 5.9 triples intentados (su ritmo 6.2 por 36'; el rival concede +8% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 31.2 | 30.0 | 30.9 | - |
| Triples anotados | 2.8 | 2.1 | 2.1 | 2.4 | - |
| Triples intentados | 6.2 | 5.0 | 4.9 | 6.6 | - |
| % triples | 45.2% | 42.0% | 43.0% | 35.8% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +6%, vs defensa débil +7%; rebotes: vs defensa fuerte -12%, vs defensa media +6%, vs defensa débil +8%; asistencias: vs defensa fuerte -17%, vs defensa media -2%, vs defensa débil +19%; triples: vs defensa fuerte -1%, vs defensa media -9%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 37% | 35% | 36% |
| pintura | 29% | 47% | 45% | 43% |
| media distancia | 21% | 45% | 41% | 43% |
| bajo el aro | 12% | 65% | 67% | 68% |
| triple de esquina | 7% | 43% | 38% | 39% |

#### Ryan Rollins (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **30.1** (± 6.3); 99 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kyle Kuzma ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaime Jaquez Jr. (4 partidos): 31.8 min vs 24.0 con él; pts +24%/min, reb -7%/min
- Su prop más probable hoy: **Ryan Rollins: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra bases/escoltas en robos: -6% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.2 robos?** (línea 1.5; 30.1 minutos esperados)

En corto:

- La pasó en 21 de 26 esta temporada (falló con 2, 2, 6, 4)
- Con 26+ minutos (hoy se esperan 30): 5 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 26+ minutos: 12 de 17, con 1.2 de media (últimos 60 partidos)
- El rival es #23 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.6 balones por partido con él en pista y robó el 24%
- El rival es #23 de 30 en balones que pierde (#1 = el que más; 13.4 por partido)
- El rival no tiene a Collin Gillespie (1.1 robos por partido)
- Minutos: 30 esperados (titular, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 30.1 esperados (titular, ±6.3).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (26 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 18.2% de las pérdidas del rival en pista × 11.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -6% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kyle Kuzma ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaime Jaquez Jr. (4 partidos): 31.8 min vs 24.0 con él; pts +24%/min, reb -7%/min.

- ⚠️ Alertas: minutos inestables.
- Robos **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): roba el 18.2% de las pérdidas del rival en pista × 11.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 27.5 | 25.2 | 32.1 | 37.0 |
| Robos | 1.4 | 1.6 | 1.2 | 1.5 | 2.0 |
| % de las pérdidas del rival que roba | 22.6% | 24.2% | 18.4% | 17.6% | 22.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +3%; rebotes: vs defensa fuerte -14%, vs defensa media +9%, vs defensa débil +10%; asistencias: vs defensa fuerte -2%, vs defensa media -0%, vs defensa débil +3%; triples: vs defensa fuerte -2%, vs defensa media -4%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 39% | 35% | 36% |
| bajo el aro | 23% | 64% | 67% | 68% |
| pintura | 20% | 41% | 45% | 45% |
| media distancia | 12% | 42% | 41% | 41% |
| triple de esquina | 11% | 38% | 38% | 37% |

#### Kel'el Ware (pívots) vs Phoenix Suns

- Minutos esperados: **32.8** (± 3.0); 105 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kyle Kuzma ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaime Jaquez Jr. (4 partidos): 30.0 min vs 20.9 con él; pts +9%/min, ast +35%/min
- Su prop más probable hoy: **Kel'el Ware: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra pívots en robos: -8% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos?** (línea 0.5; 32.8 minutos esperados)

En corto:

- La pasó en 17 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 5 de 5 en sus últimos 15
- Hoy juega más que de costumbre (33 min frente a 28): con 29+ minutos, esta temporada y la pasada, la pasó 13 de 19 (68%)
- Contra las ~10 mejores defensas en robos a pívots: 9 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 4 de 5, con 1.4 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.8 balones por partido con él en pista y robó el 16%
- El rival es #23 de 30 en balones que pierde (#1 = el que más; 13.4 por partido)
- El rival no tiene a Collin Gillespie (1.1 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.8 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 0.8 esta temporada (28 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.5% de las pérdidas del rival en pista × 11.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -8% de robos por minuto a pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kyle Kuzma ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaime Jaquez Jr. (4 partidos): 30.0 min vs 20.9 con él; pts +9%/min, ast +35%/min.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 12.5% de las pérdidas del rival en pista × 11.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.4 | 27.9 | 22.2 | 22.5 | 16.0 |
| Robos | 1.0 | 1.1 | 0.8 | 0.8 | 1.0 |
| % de las pérdidas del rival que roba | 13.2% | 16.2% | 12.6% | 11.5% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +9%, vs defensa débil +10%; rebotes: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +7%; asistencias: vs defensa fuerte -1%, vs defensa media -10%, vs defensa débil +7%; triples: vs defensa fuerte -31%, vs defensa media +10%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 48% | 67% | 67% | 68% |
| triple frontal | 27% | 33% | 35% | 36% |
| pintura | 15% | 35% | 45% | 45% |
| triple de esquina | 8% | 43% | 38% | 37% |
| media distancia | 2% | 36% | 41% | 41% |

#### Devin Booker (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **35.7** (± 3.0); 98 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (1 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Devin Booker: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.1 robos?** (línea 0.5; 35.7 minutos esperados)

En corto:

- La pasó en 16 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 11 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 9 de 12, con 1.5 de media (últimos 60 partidos)
- El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.6 balones por partido con él en pista y robó el 9%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- El rival no tiene a Kyle Kuzma (0.2 robos por partido), Jaime Jaquez Jr. (0.5 robos por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 35.7 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (26 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.9% de las pérdidas del rival en pista × 16.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Collin Gillespie: muestra insuficiente (1 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): roba el 9.9% de las pérdidas del rival en pista × 16.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.8 | 35.9 | 35.0 | 33.0 | 34.5 |
| Robos | 0.8 | 0.8 | 1.0 | 0.7 | 1.5 |
| % de las pérdidas del rival que roba | 9.1% | 9.3% | 10.3% | 6.9% | 12.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +4%, vs defensa débil +1%; rebotes: vs defensa fuerte -9%, vs defensa media -2%, vs defensa débil +15%; asistencias: vs defensa fuerte -11%, vs defensa media +8%, vs defensa débil +4%; triples: vs defensa fuerte +3%, vs defensa media -11%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 33% | 35% | 36% |
| media distancia | 28% | 48% | 41% | 43% |
| pintura | 26% | 46% | 45% | 43% |
| bajo el aro | 14% | 69% | 67% | 68% |
| triple de esquina | 3% | 35% | 38% | 39% |

#### Dejounte Murray (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **23.5** (± 6.4); 27 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (1 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dejounte Murray: más de 0.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en triples: +8% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.0 triples?** (línea 0.5; 23.5 minutos esperados)

En corto:

- La pasó en 9 de 13 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 4 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 5 de 7, con 1.1 de media (últimos 60 partidos)
- El rival es #1 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +12% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 34% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): penetración 44% (53% de acierto), creado 29% (32% de acierto), recibe y tira 18% (34% de acierto); en penetración el rival es #15 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.2 triples intentados esperados al 35%
- El rival no tiene a Kyle Kuzma (2.1 triples por partido), Jaime Jaquez Jr. (1.2 triples por partido)
- Minutos: 24 esperados (suplente, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 23.5 esperados (suplente, ±6.4).
- ✅ Forma: 0.8 en sus últimos 5, 0.8 esta temporada (13 partidos), 1.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 4.4 por 36'; el rival concede +8% de triples en su reparto) × 35% esperado.
- ✅ Defensa: el rival concede +12% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Kyle Kuzma, Jaime Jaquez Jr. (titulares); +3.4% en esta estadística.
- ⚠️ sin Collin Gillespie: muestra insuficiente (1 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): 3.2 triples intentados (su ritmo 4.4 por 36'; el rival concede +8% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.8 | 26.5 | 28.0 | 27.9 | - |
| Triples anotados | 0.8 | 0.8 | 0.8 | 1.4 | - |
| Triples intentados | 2.2 | 2.2 | 2.7 | 4.4 | - |
| % triples | 36.4% | 36.4% | 31.4% | 30.6% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -16%, vs defensa débil +12%; rebotes: vs defensa fuerte +6%, vs defensa media -13%, vs defensa débil -0%; asistencias: vs defensa fuerte -4%, vs defensa media -4%, vs defensa débil +10%; triples: vs defensa fuerte -41%, vs defensa media +29%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 64% | 67% | 68% |
| pintura | 26% | 41% | 45% | 43% |
| triple frontal | 20% | 34% | 35% | 36% |
| media distancia | 16% | 44% | 41% | 43% |
| triple de esquina | 9% | 32% | 38% | 39% |

## Los Angeles Lakers @ Minnesota Timberwolves

Diferencia esperada: Minnesota Timberwolves por 3.5.

Parte de lesiones: Donte DiVincenzo (Out); Luka Doncic (Day-To-Day); Terrence Shannon Jr. (Out); Anthony Edwards (Out); Bronny James (Out); Joan Beringer (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Austin Reaves | 24.8 | 27.2 | -2% | 4.5 | +0.8" |
| MIN | Ayo Dosunmu | 20.1 | 19.3 | +1% | 3.9 | -1.2" |
| LAL | Luka Doncic | 35.0 | 32.7 | -2% | 6.5 | +3.8" |
| MIN | Jaden McDaniels | 17.3 | 16.7 | -0% | 6.2 | +0.9" |
| MIN | LaMelo Ball | 25.5 | 17.9 | -0% | 4.4 | +1.8" |
| LAL | Walker Kessler | 12.6 | 10.2 | -3% | 11.5 | +1.0" |
| MIN | Jonathan Kuminga | 15.3 | 15.6 | -0% | 5.9 | -1.1" |
| LAL | Quentin Grimes | 14.0 | 12.9 | -2% | 3.5 | -0.2" |
| MIN | Rudy Gobert | 9.8 | 10.3 | +1% | 9.9 | -0.9" |
| LAL | Jake LaRavia | 7.6 | 7.7 | -3% | 4.5 | -1.6" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Rudy Gobert: menos de 1.5 tapones** | **67%** | 72% | 61% | 1.0 ± 1.1 | 7/10 | 19/26 | 0, 0, 2, 0 | 1.54 (65%) |
| **Walker Kessler: más de 0.5 robos** | **66%** | 67% | 64% | 1.1 ± 1.0 | 7/10 | 18/25 | 0 | 1.49 (67%) |
| **Jake LaRavia: menos de 1.5 robos** | **66%** | 66% | 64% | 1.3 ± 1.5 | 7/10 | 18/25 | 1, 2, 1, 1 | 1.44 (70%) |
| **Jonathan Kuminga: más de 1.5 asistencias** | **65%** | 70% | 58% | 2.6 ± 1.6 | 7/10 | 19/27 | 2 | 1.60 (62%) |
| **Matisse Thybulle: más de 0.5 asistencias** | **64%** | 65% | 63% | 1.2 ± 1.1 | 5/10 | 15/26 | 2, 0, 1 | 1.51 (66%) |
| **Jaden McDaniels: más de 1.5 robos+tapones** | **64%** | 66% | 61% | 2.3 ± 1.7 | 8/10 | 20/27 | 3, 1, 1, 1 | 1.55 (65%) |
| **Bones Hyland: más de 2.5 rebotes** ⚠️ suplente | **63%** | 69% | 54% | 4.2 ± 2.2 | 7/10 | 9/27 | 0, 1, 0 | 1.71 (58%) |
| **Matisse Thybulle: menos de 1.5 triples** | **62%** | 60% | 65% | 1.3 ± 1.2 | 7/10 | 14/26 | 0, 1, 2 | 1.46 (69%) |

### Fichas de los jugadores destacados

#### Rudy Gobert (pívots) vs Los Angeles Lakers

- Minutos esperados: **29.9** (± 7.0); 112 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Terrence Shannon Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, asistencias -4%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Rudy Gobert: menos de 1.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra pívots en tapones: -14% respecto a la media; ajuste por su historial contra defensas similares: -10%.

**¿Por qué 1.0 tapones?** (línea 1.5; 29.9 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 3, 3, 2, 3)
- Con 26+ minutos (hoy se esperan 30): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 15 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 26+ minutos: 15 de 19, con 0.9 de media (últimos 60 partidos)
- El rival es #26 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Oportunidades de tapón (últimos 10): 35.4 tiros de 2 del rival por partido con él en pista; taponó el 3.1%
- El rival es #22 de 30 en tiros de 2 por partido (#1 = el que más; 49.1)
- El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #19 de 30
- Minutos: 30 esperados (titular, ±7)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 29.9 esperados (titular, ±7.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (26 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.6% de los tiros de 2 del rival en pista × 52.6 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -14% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -14%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 2, 0 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Terrence Shannon Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, asistencias -4%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Tapones **1.0** (por componentes 1.2 · por tasa por minuto y defensa rival 0.9): tapona el 3.6% de los tiros de 2 del rival en pista × 52.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 30.6 | 29.9 | 31.1 | 27.8 |
| Tapones | 1.4 | 1.1 | 1.1 | 1.6 | 0.5 |
| % de los tiros de 2 del rival que tapona | 4.0% | 3.1% | 3.3% | 4.4% | 1.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -4%, vs defensa débil +15%; rebotes: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +7%; asistencias: vs defensa fuerte -6%, vs defensa media -4%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 81% | 67% | 67% | 71% |
| pintura | 16% | 39% | 45% | 44% |
| triple frontal | 2% | 28% | 35% | 35% |
| media distancia | 1% | 38% | 41% | 42% |
| triple de esquina | 0% | 36% | 38% | 37% |

#### Walker Kessler (pívots) vs Minnesota Timberwolves

- Minutos esperados: **33.8** (± 3.0); 29 partidos en la base.
- Su prop más probable hoy: **Walker Kessler: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra pívots en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.8 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 10 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 3 de 6, con 1.0 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.6 balones por partido con él en pista y robó el 9%
- El rival es #12 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Terrence Shannon Jr. (0.7 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (25 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.2% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a pívots (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 9.2% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 33.6 | 32.0 | 31.5 | 34.0 |
| Robos | 1.4 | 1.0 | 1.1 | 1.2 | 0.0 |
| % de las pérdidas del rival que roba | 10.9% | 8.6% | 9.1% | 13.9% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -19%, vs defensa media -0%, vs defensa débil +8%; rebotes: vs defensa fuerte +3%, vs defensa media +1%, vs defensa débil -2%; asistencias: vs defensa fuerte +31%, vs defensa media -4%, vs defensa débil -8%; triples: vs defensa fuerte -46%, vs defensa media -100%, vs defensa débil +218%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 79% | 69% | 67% | 64% |
| pintura | 17% | 48% | 45% | 42% |
| triple frontal | 2% | 37% | 35% | 34% |
| triple de esquina | 1% | 40% | 38% | 38% |
| media distancia | 1% | 38% | 41% | 39% |

#### Jake LaRavia (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **26.1** (± 4.3); 114 partidos en la base.
- Su prop más probable hoy: **Jake LaRavia: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en robos: +8% respecto a la media; ajuste por su historial contra defensas similares: +10%.

**¿Por qué 1.3 robos?** (línea 1.5; 26.1 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 6, 2, 2, 3)
- Con 22+ minutos (hoy se esperan 26): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 5 de 11, con 2.1 de media (últimos 60 partidos)
- El rival es #7 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.4 balones por partido con él en pista y robó el 13%
- El rival es #12 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Terrence Shannon Jr. (0.7 robos por partido)
- Minutos: 26 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 26.1 esperados (titular, ±4.3).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (25 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.0% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +8% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 1, 1 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.4): roba el 13.0% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 26.7 | 25.8 | 24.3 | 29.5 |
| Robos | 1.4 | 1.2 | 1.2 | 1.2 | 1.2 |
| % de las pérdidas del rival que roba | 15.2% | 12.8% | 13.0% | 16.5% | 15.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +16%, vs defensa débil -9%; rebotes: vs defensa fuerte -9%, vs defensa media +0%, vs defensa débil +10%; asistencias: vs defensa fuerte +18%, vs defensa media -27%, vs defensa débil +6%; triples: vs defensa fuerte +7%, vs defensa media +5%, vs defensa débil -22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 67% | 67% | 64% |
| triple frontal | 23% | 35% | 35% | 34% |
| triple de esquina | 22% | 35% | 38% | 38% |
| pintura | 21% | 41% | 45% | 42% |
| media distancia | 2% | 34% | 41% | 39% |

#### Jonathan Kuminga (aleros/ala-pívots) vs Los Angeles Lakers

- Minutos esperados: **33.1** (± 3.3); 67 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Terrence Shannon Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -3%, asistencias +4%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jonathan Kuminga: más de 1.5 asistencias** (65%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Los Angeles Lakers contra aleros/ala-pívots en asistencias: -7% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.6 asistencias?** (línea 1.5; 33.1 minutos esperados)

En corto:

- La pasó en 19 de 27 esta temporada (falló con 1, 1, 1, 1)
- Con 29+ minutos (hoy se esperan 33): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 4 de 5, con 3.0 de media (últimos 60 partidos)
- El rival es #26 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Asistencias esperadas: 2.2 por partido si sus compañeros metieran lo normal (tiene 2.3; con él en pista metieron el 104% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.0%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Anthony Edwards: más tiros y balón para él
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.1 esperados (titular, ±3.3).
- ✅ Forma: 2.0 en sus últimos 5, 2.6 esta temporada (27 partidos), 2.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 10.7% de las canastas de sus compañeros en pista × 23.4 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -7% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Terrence Shannon Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -3%, asistencias +4%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.6** (por componentes 2.6 · por tasa por minuto y defensa rival 2.6): asiste el 10.7% de las canastas de sus compañeros en pista × 23.4 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 33.7 | 31.9 | 22.9 | 34.0 |
| Asistencias | 2.0 | 2.3 | 2.6 | 2.0 | 2.0 |
| % de las canastas de compañeros que asiste | 8.0% | 9.0% | 10.7% | 11.7% | 7.0% |
| Pérdidas por jugada | 10.8% | 13.4% | 12.4% | 13.7% | 18.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -7%, vs defensa débil +5%; rebotes: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +2%; asistencias: vs defensa fuerte -10%, vs defensa media -14%, vs defensa débil +24%; triples: vs defensa fuerte +24%, vs defensa media +10%, vs defensa débil -35%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 63% | 67% | 71% |
| pintura | 22% | 38% | 45% | 44% |
| triple de esquina | 19% | 36% | 38% | 37% |
| triple frontal | 17% | 36% | 35% | 35% |
| media distancia | 7% | 36% | 41% | 42% |

#### Matisse Thybulle (bases/escoltas) vs Minnesota Timberwolves

- Minutos esperados: **23.8** (± 4.4); 60 partidos en la base.
- Su prop más probable hoy: **Matisse Thybulle: más de 0.5 asistencias** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra bases/escoltas en asistencias: -4% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 asistencias?** (línea 0.5; 23.8 minutos esperados)

En corto:

- La pasó en 15 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 8 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 6 de 11, con 1.0 de media (últimos 60 partidos)
- El rival es #20 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 95% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +2.8%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- El rival no tiene a Terrence Shannon Jr. (3.1 asistencias por partido)
- Minutos: 24 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 23.8 esperados (titular, ±4.4).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (26 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 7.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -4% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 1 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ✅ Bajas del rival: sin Terrence Shannon Jr. (titular); +1.5% en esta estadística.

- Asistencias **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): asiste el 7.1% de las canastas de sus compañeros en pista × 17.5 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.8 | 23.4 | 24.2 | 15.6 | 17.0 |
| Asistencias | 1.4 | 1.0 | 1.0 | 0.9 | 1.0 |
| % de las canastas de compañeros que asiste | 7.4% | 5.7% | 5.5% | 6.9% | 7.2% |
| Pérdidas por jugada | 17.1% | 9.5% | 14.5% | 15.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -24%, vs defensa media +6%, vs defensa débil +12%; rebotes: vs defensa fuerte -17%, vs defensa media -15%, vs defensa débil +25%; asistencias: vs defensa fuerte -7%, vs defensa media -8%, vs defensa débil +16%; triples: vs defensa fuerte -31%, vs defensa media +7%, vs defensa débil +19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 36% | 35% | 34% |
| triple de esquina | 31% | 37% | 38% | 38% |
| bajo el aro | 16% | 73% | 67% | 64% |
| pintura | 12% | 44% | 45% | 42% |
| media distancia | 1% | 38% | 41% | 39% |

## Sacramento Kings @ New Orleans Pelicans

Diferencia esperada: New Orleans Pelicans por 8.5.

Parte de lesiones: Ben Simmons (Out); Bryce McGowens (Day-To-Day); Keegan Murray (Out); Bennedict Mathurin (Out); Karlo Matkovic (Out); AJ Johnson (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SAC | Darius Acuff Jr. | 28.5 | 23.8 | +4% | 4.0 | -2.0" |
| NO | Zion Williamson | 26.0 | 25.9 | +5% | 5.9 | -1.9" |
| SAC | De'Andre Hunter | 15.6 | 14.9 | -1% | 4.7 | -0.5" |
| NO | Michael Porter Jr. | 22.4 | 20.9 | +5% | 6.8 | +2.1" |
| SAC | Zach LaVine | 21.4 | 17.4 | +4% | 3.6 | +1.0" |
| NO | Jeremiah Fears | 17.2 | 12.6 | +5% | 4.3 | +0.1" |
| NO | Jalen Green | 16.9 | 14.8 | +5% | 3.8 | +1.1" |
| SAC | Domantas Sabonis | 12.8 | 13.4 | -0% | 9.9 | +2.5" |
| NO | Saddiq Bey | 14.3 | 11.2 | +5% | 3.9 | +0.1" |
| SAC | Precious Achiuwa | 11.3 | 9.7 | -0% | 6.8 | +0.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Zion Williamson | **más de 21.5 puntos** | **77%** | 1.30 | 26.0 | 9/10 |
| Zion Williamson | **más de 29.5 pts+reb+ast** | **75%** | 1.33 | 35.4 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Derik Queen: más de 0.5 tapones** ⚠️ suplente | **67%** | 71% | 62% | 1.2 ± 1.1 | 10/10 | 20/28 | 2, 1, 0, 1, 1 | 1.54 (65%) |
| **Michael Porter Jr.: más de 0.5 robos** | **67%** | 69% | 63% | 1.1 ± 1.1 | 7/10 | 18/25 | 1 | 1.51 (66%) |
| **Jalen Green: más de 0.5 robos** | **66%** | 67% | 65% | 1.0 ± 1.0 | 8/10 | 16/25 | 2, 1, 4 | 1.47 (68%) |
| **Jeremiah Fears: menos de 1.5 robos** | **66%** | 66% | 65% | 1.2 ± 1.4 | 6/10 | 18/28 | 0, 0, 2, 0, 0 | 1.44 (69%) |
| **Derik Queen: más de 0.5 robos** ⚠️ suplente | **65%** | 66% | 64% | 1.1 ± 1.1 | 8/10 | 19/28 | 1, 1, 1, 5, 0 | 1.50 (67%) |
| **Yves Missi: menos de 1.5 tapones** | **65%** | 66% | 63% | 1.3 ± 1.2 | 8/10 | 12/16 | 2, 0, 4, 1 | 1.48 (67%) |
| **Yves Missi: menos de 1.5 asistencias** | **64%** | 67% | 59% | 1.2 ± 1.3 | 8/10 | 12/16 | 2, 2, 1, 1 | 1.57 (63%) |
| **Herbert Jones: más de 0.5 triples** ⚠️ suplente | **64%** | 64% | 63% | 1.1 ± 1.1 | 7/10 | 15/26 | 1, 0, 1, 2, 2 | 1.48 (68%) |

### Fichas de los jugadores destacados

#### Derik Queen (pívots) vs Sacramento Kings

- Minutos esperados: **21.8** (± 4.5); 108 partidos en la base.
- Su prop más probable hoy: **Derik Queen: más de 0.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra pívots en tapones: +14% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 tapones?** (línea 0.5; 21.8 minutos esperados)

En corto:

- La pasó en 20 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 18+ minutos (hoy se esperan 22): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 18+ minutos: 18 de 21, con 1.1 de media (últimos 60 partidos)
- El rival es #4 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de tapón (últimos 10): 21.1 tiros de 2 del rival por partido con él en pista; taponó el 7.6%
- El rival es #2 de 30 en tiros de 2 por partido (#1 = el que más; 56.0)
- El 49% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #8 de 30
- El rival no tiene a Keegan Murray (0.5 tapones por partido)
- Minutos: 22 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 21.8 esperados (suplente, ±4.5).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (28 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.9% de los tiros de 2 del rival en pista × 54.4 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +14% de tapones por minuto a pívots (defensa débil); ajuste aplicado +14%.
- ❌ Altura: mide 6'9", 2.5 pulgadas menos que los pívots del rival (-1.9% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0, 1, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.

- ⚠️ Alertas: suplente.
- Tapones **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): tapona el 4.9% de los tiros de 2 del rival en pista × 54.4 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.8 | 21.6 | 22.0 | 25.2 | 24.6 |
| Tapones | 1.4 | 1.6 | 1.1 | 0.9 | 1.0 |
| % de los tiros de 2 del rival que tapona | 6.7% | 7.6% | 4.9% | 3.3% | 3.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -4%; rebotes: vs defensa fuerte -6%, vs defensa media +4%, vs defensa débil +3%; asistencias: vs defensa fuerte -6%, vs defensa media -12%, vs defensa débil +14%; triples: vs defensa fuerte -43%, vs defensa media +38%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 46% | 62% | 67% | 71% |
| pintura | 31% | 41% | 45% | 51% |
| media distancia | 10% | 37% | 41% | 43% |
| triple frontal | 10% | 34% | 35% | 37% |
| triple de esquina | 4% | 33% | 38% | 38% |

#### Michael Porter Jr. (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **34.7** (± 3.8); 76 partidos en la base.
- Su prop más probable hoy: **Michael Porter Jr.: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en robos: -1% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.1 robos?** (línea 0.5; 34.7 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 15 de 18, con 1.8 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.4 balones por partido con él en pista y robó el 10%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 35 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 34.7 esperados (titular, ±3.8).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (25 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.1% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): roba el 11.1% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 35.3 | 33.7 | 32.6 | 34.0 |
| Robos | 1.0 | 0.9 | 1.1 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 9.8% | 9.6% | 11.2% | 12.3% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +8%; rebotes: vs defensa fuerte -5%, vs defensa media -3%, vs defensa débil +9%; asistencias: vs defensa fuerte -13%, vs defensa media +5%, vs defensa débil +15%; triples: vs defensa fuerte -16%, vs defensa media +7%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 39% | 35% | 37% |
| bajo el aro | 20% | 75% | 67% | 71% |
| media distancia | 13% | 40% | 41% | 43% |
| pintura | 13% | 43% | 45% | 51% |
| triple de esquina | 9% | 35% | 38% | 38% |

#### Jalen Green (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **28.7** (± 3.4); 63 partidos en la base.
- Su prop más probable hoy: **Jalen Green: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.0 robos?** (línea 0.5; 28.7 minutos esperados)

En corto:

- La pasó en 16 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 13 de 18, con 1.1 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 11%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 28.7 esperados (titular, ±3.4).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (25 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.9% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 4 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 11.9% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 28.9 | 27.6 | 27.9 | 29.0 |
| Robos | 1.0 | 1.0 | 0.9 | 1.2 | 2.3 |
| % de las pérdidas del rival que roba | 10.6% | 11.2% | 11.3% | 13.6% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media -7%, vs defensa débil +17%; rebotes: vs defensa fuerte -6%, vs defensa media +5%, vs defensa débil -1%; asistencias: vs defensa fuerte +2%, vs defensa media +8%, vs defensa débil -12%; triples: vs defensa fuerte -15%, vs defensa media -6%, vs defensa débil +19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 29% | 35% | 37% |
| bajo el aro | 26% | 63% | 67% | 71% |
| pintura | 18% | 39% | 45% | 51% |
| media distancia | 16% | 43% | 41% | 43% |
| triple de esquina | 9% | 38% | 38% | 38% |

#### Jeremiah Fears (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **28.9** (± 4.7); 109 partidos en la base.
- Su prop más probable hoy: **Jeremiah Fears: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.2 robos?** (línea 1.5; 28.9 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 2, 6, 3, 4)
- Con 25+ minutos (hoy se esperan 29): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 11 de 20, con 1.2 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 18%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 29 esperados (titular, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 28.9 esperados (titular, ±4.7).
- ✅ Forma: 0.2 en sus últimos 5, 1.2 esta temporada (28 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.1% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 2, 0, 0 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 14.1% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.2 | 30.7 | 30.4 | 25.8 | 30.8 |
| Robos | 0.2 | 1.6 | 1.2 | 1.2 | 0.4 |
| % de las pérdidas del rival que roba | 2.8% | 18.0% | 13.9% | 15.7% | 5.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -3%, vs defensa débil +5%; rebotes: vs defensa fuerte -11%, vs defensa media -4%, vs defensa débil +14%; asistencias: vs defensa fuerte -13%, vs defensa media +2%, vs defensa débil +13%; triples: vs defensa fuerte -28%, vs defensa media -5%, vs defensa débil +36%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 58% | 67% | 71% |
| triple frontal | 27% | 30% | 35% | 37% |
| pintura | 23% | 39% | 45% | 51% |
| media distancia | 11% | 33% | 41% | 43% |
| triple de esquina | 3% | 40% | 38% | 38% |

#### Yves Missi (pívots) vs Sacramento Kings

- Minutos esperados: **19.0** (± 4.7); 81 partidos en la base.
- Su prop más probable hoy: **Yves Missi: menos de 1.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra pívots en tapones: +14% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.3 tapones?** (línea 1.5; 19.0 minutos esperados)

En corto:

- La pasó en 12 de 16 esta temporada (falló con 2, 2, 4, 3)
- Con 15+ minutos (hoy se esperan 19): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 9 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 15+ minutos: 6 de 12, con 2.0 de media (últimos 60 partidos)
- El rival es #4 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de tapón (últimos 10): 19.1 tiros de 2 del rival por partido con él en pista; taponó el 4.7%
- El rival es #2 de 30 en tiros de 2 por partido (#1 = el que más; 56.0)
- El 49% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #8 de 30
- El rival no tiene a Keegan Murray (0.5 tapones por partido)
- Minutos: 19 esperados (titular, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 19.0 esperados (titular, ±4.7).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (16 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 5.8% de los tiros de 2 del rival en pista × 54.4 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +14% de tapones por minuto a pívots (defensa débil); ajuste aplicado +14%.
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 0, 4, 1 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Tapones **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): tapona el 5.8% de los tiros de 2 del rival en pista × 54.4 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.8 | 20.6 | 20.6 | 19.6 | 19.2 |
| Tapones | 0.8 | 0.9 | 1.1 | 1.5 | 1.8 |
| % de los tiros de 2 del rival que tapona | 4.5% | 4.7% | 5.7% | 7.7% | 6.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil +1%; rebotes: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +8%; asistencias: vs defensa fuerte +13%, vs defensa media +2%, vs defensa débil -19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 72% | 61% | 67% | 71% |
| pintura | 24% | 33% | 45% | 51% |
| media distancia | 2% | 37% | 41% | 43% |
| triple frontal | 1% | 34% | 35% | 37% |
| triple de esquina | 0% | 38% | 38% | 38% |

## Chicago Bulls @ San Antonio Spurs

Diferencia esperada: San Antonio Spurs por 13.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: De'Aaron Fox (Out); Keldon Johnson (Out); Caleb Wilson (Out); Jayden Quaintance (Out); Noa Essengue (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SA | Stephon Castle | 19.4 | 20.0 | +0% | 5.5 | +1.6" |
| SA | Victor Wembanyama | 32.5 | 35.9 | +4% | 12.9 | +8.7" |
| SA | Devin Vassell | 13.1 | 12.4 | +0% | 3.9 | +0.6" |
| SA | Dylan Harper | 18.7 | 19.0 | -0% | 5.2 | +0.6" |
| SA | Julian Champagnie | 12.1 | 7.9 | +5% | 5.3 | -0.3" |
| CHI | Norman Powell | 19.6 | 20.9 | -3% | 2.9 | -0.4" |
| CHI | Josh Giddey | 11.3 | 10.9 | -4% | 6.8 | +2.6" |
| CHI | Matas Buzelis | 14.8 | 17.0 | -5% | 4.7 | -1.5" |
| CHI | Isaac Okoro | 8.5 | 8.8 | -5% | 3.2 | -5.5" |
| CHI | Jalen Smith | 12.5 | 12.1 | -5% | 7.1 | -1.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Carter Bryant: más de 0.5 triples** ⚠️ suplente | **70%** | 74% | 64% | 1.6 ± 1.3 | 8/10 | 17/28 | 2, 0, 0 | 1.46 (69%) |
| **Dylan Harper: menos de 1.5 triples** | **69%** | 70% | 66% | 1.0 ± 1.1 | 7/10 | 15/22 | 2, 1 | 1.42 (71%) |
| **Matas Buzelis: menos de 1.5 tapones** | **67%** | 72% | 60% | 0.9 ± 1.0 | 4/10 | 17/26 | 0, 3, 1 | 1.56 (64%) |
| **Isaac Okoro: menos de 1.5 triples** | **66%** | 66% | 66% | 1.1 ± 1.1 | 7/10 | 19/26 | 0, 1, 0 | 1.41 (71%) |
| **Stephon Castle: más de 0.5 robos** | **66%** | 67% | 64% | 1.3 ± 1.2 | 7/10 | 16/28 | 2, 1, 3 | 1.47 (68%) |
| **Carter Bryant: más de 2.5 rebotes** ⚠️ suplente | **65%** | 72% | 56% | 4.3 ± 2.4 | 7/10 | 12/28 | 1, 0, 1 | 1.68 (60%) |
| **Jalen Smith: más de 1.5 asistencias** | **65%** | 69% | 58% | 2.4 ± 1.6 | 7/10 | 14/23 | 3, 2 | 1.61 (62%) |
| **Victor Wembanyama: más de 1.5 triples** | **64%** | 66% | 61% | 2.2 ± 1.5 | 9/10 | 20/27 | 2, 3, 6 | 1.55 (65%) |

### Fichas de los jugadores destacados

#### Carter Bryant (aleros/ala-pívots) vs Chicago Bulls

- Minutos esperados: **24.5** (± 5.2); 120 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Carter Bryant: más de 0.5 triples** (70%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Chicago Bulls contra aleros/ala-pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.6 triples?** (línea 0.5; 24.5 minutos esperados)

En corto:

- La pasó en 17 de 28 esta temporada; los fallos, en partidos raros (jugó 17 min, jugó 14 min, jugó 14 min, jugó 12 min, jugó 2 min, jugó 5 min, jugó 3 min, jugó 17 min, jugó 10 min, jugó 4 min, jugó 6 min)
- Con 20+ minutos (hoy se esperan 24): 7 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 7 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 5 de 5, con 1.8 de media (últimos 60 partidos)
- El rival es #8 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Su zona principal es triple de esquina (34% de sus tiros, 33% de acierto); el rival es #14 de 30 en acierto que deja ahí (38%, liga 38%)
- Su segunda zona es triple frontal (32% de sus tiros, 37% de acierto); el rival es #8 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 76% (33% de acierto), corte 8% (100% de acierto), penetración 8% (60% de acierto); en recibe y tira el rival es #15 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.4 triples intentados esperados al 35%
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 24.5 esperados (suplente, ±5.2).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (28 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 4.4 triples intentados (su ritmo 6.4 por 36'; el rival concede -5% de triples en su reparto) × 35% esperado.
- ✅ Defensa: el rival concede +4% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +2%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, riesgo de paliza.
- Triples **1.6** (por componentes 1.5 · por tasa por minuto y defensa rival 1.6): 4.4 triples intentados (su ritmo 6.4 por 36'; el rival concede -5% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 22.6 | 15.2 | 10.8 | 8.3 |
| Triples anotados | 1.0 | 1.3 | 1.0 | 0.7 | 0.7 |
| Triples intentados | 2.6 | 3.4 | 3.0 | 2.0 | 2.3 |
| % triples | 38.5% | 38.2% | 33.7% | 35.0% | 28.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media +0%, vs defensa débil -4%; rebotes: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +7%; asistencias: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +6%; triples: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple de esquina | 34% | 33% | 38% | 38% |
| triple frontal | 32% | 37% | 35% | 36% |
| bajo el aro | 24% | 66% | 67% | 66% |
| pintura | 8% | 36% | 45% | 43% |
| media distancia | 2% | 37% | 41% | 41% |

#### Dylan Harper (bases/escoltas) vs Chicago Bulls

- Minutos esperados: **29.4** (± 8.7); 114 partidos en la base.
- sin De'Aaron Fox (11 partidos): 27.8 min vs 24.7 con él; reb +10%/min, ast +20%/min
- sin Keldon Johnson: muestra insuficiente (2 partidos sin él)
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Dylan Harper: menos de 1.5 triples** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra bases/escoltas en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.0 triples?** (línea 1.5; 29.4 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 2, 3, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 11 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 10 de 15, con 1.2 de media (últimos 60 partidos)
- El rival es #13 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -0% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 34% de acierto); el rival es #8 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): penetración 43% (73% de acierto), creado 25% (31% de acierto), recibe y tira 17% (36% de acierto); en penetración el rival es #11 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.3 triples intentados esperados al 34%
- Minutos: 29 esperados (titular, ±9)

Razonamiento (2 factores a favor, 1 en contra):

- ❌ Minutos: 29.4 esperados (titular, ±8.7).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (22 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.5 por 36'; el rival concede -5% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede -0% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +1%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin De'Aaron Fox (11 partidos): 27.8 min vs 24.7 con él; reb +10%/min, ast +20%/min.
- ⚠️ sin Keldon Johnson: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Triples **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): 3.3 triples intentados (su ritmo 4.5 por 36'; el rival concede -5% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.6 | 28.3 | 30.3 | 23.7 | 30.0 |
| Triples anotados | 0.6 | 0.9 | 1.0 | 1.0 | 1.5 |
| Triples intentados | 3.6 | 3.7 | 3.5 | 2.7 | 3.0 |
| % triples | 16.7% | 24.3% | 29.9% | 34.9% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -2%, vs defensa débil +11%; rebotes: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +0%; asistencias: vs defensa fuerte -15%, vs defensa media +1%, vs defensa débil +33%; triples: vs defensa fuerte +7%, vs defensa media -9%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 69% | 67% | 66% |
| pintura | 20% | 45% | 45% | 43% |
| triple frontal | 20% | 34% | 35% | 36% |
| media distancia | 11% | 38% | 41% | 41% |
| triple de esquina | 7% | 32% | 38% | 38% |

#### Matas Buzelis (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **27.4** (± 5.3); 102 partidos en la base.
- sin Caleb Wilson, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +3%, asistencias -1%)
- Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Matas Buzelis: menos de 1.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en tapones: -21% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 0.9 tapones?** (línea 1.5; 27.4 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 2, 3, 2, 2)
- Con 23+ minutos (hoy se esperan 27): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 8 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 8 de 16, con 1.3 de media (últimos 60 partidos)
- El rival es #30 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -21% frente a la media)
- Oportunidades de tapón (últimos 10): 33.4 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
- El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
- El rival no tiene a De'Aaron Fox (0.3 tapones por partido)
- Minutos: 27 esperados (titular, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 27.4 esperados (titular, ±5.3).
- ❌ Forma: 2.0 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.4% de los tiros de 2 del rival en pista × 55.9 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -21% de tapones por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -21%.
- ✅ Altura: mide 6'8", 1.5 pulgadas menos que los aleros/ala-pívots del rival (-1.2% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 3, 1 (2 de 3 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ⚠️ sin Caleb Wilson, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +3%, asistencias -1%).
- ⚠️ Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- Tapones **0.9** (por componentes 1.1 · por tasa por minuto y defensa rival 0.8): tapona el 3.4% de los tiros de 2 del rival en pista × 55.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 29.2 | 28.4 | 29.1 | 28.0 |
| Tapones | 2.0 | 1.4 | 1.0 | 1.5 | 1.3 |
| % de los tiros de 2 del rival que tapona | 7.0% | 4.2% | 3.1% | 4.3% | 3.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +5%, vs defensa débil -2%; rebotes: vs defensa fuerte -12%, vs defensa media +5%, vs defensa débil +13%; asistencias: vs defensa fuerte +5%, vs defensa media -28%, vs defensa débil +16%; triples: vs defensa fuerte -1%, vs defensa media -10%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 35% | 35% | 35% |
| bajo el aro | 34% | 65% | 67% | 62% |
| triple de esquina | 15% | 38% | 38% | 35% |
| pintura | 11% | 39% | 45% | 42% |
| media distancia | 3% | 43% | 41% | 41% |

#### Isaac Okoro (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **26.3** (± 4.3); 88 partidos en la base.
- sin Caleb Wilson, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +5%, asistencias +3%)
- Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaac Okoro: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en triples: -5% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.1 triples?** (línea 1.5; 26.3 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 2, 3, 3, 2)
- Con 22+ minutos (hoy se esperan 26): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 10 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 12 de 18, con 1.1 de media (últimos 60 partidos)
- El rival es #24 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple de esquina (30% de sus tiros, 34% de acierto); el rival es #30 de 30 en acierto que deja ahí (35%, liga 38%)
- Su segunda zona es triple frontal (21% de sus tiros, 32% de acierto); el rival es #11 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 52% (38% de acierto), penetración 26% (50% de acierto), corte 11% (83% de acierto); en recibe y tira el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 32%
- El rival no tiene a De'Aaron Fox (0.7 triples por partido)
- Su equipo no tiene a Caleb Wilson: más tiros y balón para él
- Minutos: 26 esperados (titular, ±4)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 26.3 esperados (titular, ±4.3).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 4.7 por 36'; el rival concede -5% de triples en su reparto) × 32% esperado.
- ✅ Defensa: el rival concede -5% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%; en su zona principal (esquina3) el rival concede 35% (liga 38%).
- ✅ Altura: mide 6'4", 5.5 pulgadas menos que los aleros/ala-pívots del rival (-1.9% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ❌ Bajas del rival: sin De'Aaron Fox (titular); +1.7% en esta estadística.
- ⚠️ sin Caleb Wilson, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +5%, asistencias +3%).
- ⚠️ Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Caleb Wilson: más tiros para él.
- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.5 triples intentados (su ritmo 4.7 por 36'; el rival concede -5% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 26.1 | 25.1 | 27.0 | 23.0 |
| Triples anotados | 1.2 | 1.1 | 1.0 | 1.2 | 0.3 |
| Triples intentados | 2.8 | 2.9 | 3.2 | 3.6 | 2.3 |
| % triples | 42.9% | 37.9% | 31.7% | 33.0% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +0%, vs defensa débil +3%; rebotes: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil +1%; asistencias: vs defensa fuerte -18%, vs defensa media +13%, vs defensa débil +11%; triples: vs defensa fuerte -24%, vs defensa media +10%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 64% | 67% | 62% |
| triple de esquina | 30% | 34% | 38% | 35% |
| triple frontal | 21% | 32% | 35% | 35% |
| pintura | 7% | 36% | 45% | 42% |
| media distancia | 0% | 40% | 41% | 41% |

#### Stephon Castle (bases/escoltas) vs Chicago Bulls

- Minutos esperados: **33.0** (± 3.9); 119 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Stephon Castle: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra bases/escoltas en robos: +13% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.3 robos?** (línea 0.5; 33.0 minutos esperados)

En corto:

- La pasó en 16 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 11 de 17, con 1.4 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +13% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 11%
- El rival es #6 de 30 en balones que pierde (#1 = el que más; 14.9 por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.0 esperados (titular, ±3.9).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (28 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 13.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +13% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +13%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 3 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 11.7% de las pérdidas del rival en pista × 13.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 34.3 | 31.5 | 30.8 | 32.0 |
| Robos | 1.2 | 1.1 | 1.1 | 1.1 | 2.0 |
| % de las pérdidas del rival que roba | 12.2% | 10.7% | 11.6% | 12.8% | 23.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +4%, vs defensa débil +5%; rebotes: vs defensa fuerte -11%, vs defensa media +0%, vs defensa débil +16%; asistencias: vs defensa fuerte -12%, vs defensa media +11%, vs defensa débil +11%; triples: vs defensa fuerte -2%, vs defensa media -2%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 64% | 67% | 66% |
| triple frontal | 28% | 36% | 35% | 36% |
| pintura | 26% | 40% | 45% | 43% |
| media distancia | 9% | 39% | 41% | 41% |
| triple de esquina | 9% | 36% | 38% | 38% |
