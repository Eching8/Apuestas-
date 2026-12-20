# Props NBA 2026-12-20

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 48 de 21
- ✅ Props de línea principal: muestra: 1038 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.5% vs prometido 68.5%
- ✅ Picks seguros: muestra: 882 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.4% vs prometido 86.3%
- ⬜ Props con cuota: beneficio positivo: -28.37 u en 1038
- ✅ Combinadas: muestra: 374 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 37.4% vs prometido 34.8%

## Seguimiento: combinadas de prueba del 2026-12-19

Ganadas 1 de 4 liquidadas.

**Combinada segura B (principales)** — ❌ perdida (prob. 20%, cuota 4.39)
  - ✅ Cameron Johnson: más de 0.5 robos → 1
  - ✅ Nickeil Alexander-Walker: menos de 1.5 robos → 1
  - ❌ Deni Avdija: más de 0.5 robos → 0
  - ✅ Cooper Flagg: más de 0.5 tapones → 2

**Segura cuota 2+** — ✅ GANADA (prob. 47%, cuota 2.07)
  - ✅ Cameron Johnson: más de 0.5 robos → 1
  - ✅ Nickeil Alexander-Walker: menos de 1.5 robos → 1

**Segura cuota 3+** — ❌ perdida (prob. 31%, cuota 3.06)
  - ✅ Cameron Johnson: más de 0.5 robos → 1
  - ✅ Nickeil Alexander-Walker: menos de 1.5 robos → 1
  - ❌ Deni Avdija: más de 0.5 robos → 0

**Bet builder (Portland Trail Blazers @ Charlotte Hornets)** — ❌ perdida (prob. 44%)
  - ❌ Toumani Camara: más de 3.5 rebotes → 3
  - ❌ Grayson Allen: más de 1.5 triples → 0
  - ✅ Ja Morant: más de 0.5 triples → 4

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 22 | 13 | 59% | 62% | - |
| Bet builder | 153 | 64 | 42% | 40% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 38 | 23 | 61% | 48% | +10.45 u en 38 |
| Segura cuota 3+ | 31 | 14 | 45% | 34% | +11.87 u en 31 |
| Segura cuota 5+ | 24 | 3 | 12% | 22% | -9.36 u en 24 |
| Doble de bet builders | 34 | 7 | 21% | 20% | - |
| Combinada segura B (principales) | 38 | 15 | 39% | 28% | +10.96 u en 38 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Sacramento Kings @ Miami Heat + Houston Rockets @ Toronto Raptors

Probabilidad de acertar los dos bet builders: **23%** (1 de cada 4); cuota justa **4.31**.

**Sacramento Kings @ Miami Heat** — acertar las 4: **51%**, cuota justa 1.97

- Zach LaVine 2+ triples (75%; esperado 2.8; últ. 10: 9/10)
- Darius Acuff Jr. 2+ triples (79%; esperado 3.6; últ. 10: 7/10)
- De'Andre Hunter 1+ triples (85%; esperado 2.2; últ. 10: 8/10)

**Houston Rockets @ Toronto Raptors** — acertar las 4: **46%**, cuota justa 2.18

- Immanuel Quickley 2+ triples (75%; esperado 2.9; últ. 10: 6/10)
- Kevin Durant 1+ triples (76%; esperado 1.7; últ. 10: 7/10)
- Jabari Smith Jr. 1+ triples (81%; esperado 1.9; últ. 10: 8/10)

**Phoenix Suns @ Memphis Grizzlies** — acertar las 4: **46%**, cuota justa 2.19

- Devin Booker 4+ asistencias (73%; esperado 5.2; últ. 10: 7/10)
- Jaylen Wells 1+ triples (77%; esperado 1.6; últ. 10: 9/10)
- Miles Bridges 1+ triples (81%; esperado 1.7; últ. 10: 10/10)

**Oklahoma City Thunder @ Atlanta Hawks** — acertar las 4: **45%**, cuota justa 2.22

- Onyeka Okongwu 2+ asistencias (72%; esperado 3.0; últ. 10: 9/10)
- Isaiah Hartenstein 3+ asistencias (78%; esperado 4.9; últ. 10: 7/10)
- Shai Gilgeous-Alexander 1+ triples (80%; esperado 1.7; últ. 10: 9/10)

**Golden State Warriors @ Milwaukee Bucks** — acertar las 4: **45%**, cuota justa 2.23

- Tyler Herro 2+ triples (74%; esperado 2.7; últ. 10: 10/10)
- Brandin Podziemski 2+ triples (76%; esperado 2.9; últ. 10: 9/10)
- Kyle Kuzma 1+ triples (79%; esperado 1.7; últ. 10: 9/10)

**San Antonio Spurs @ New Orleans Pelicans** — acertar las 4: **37%**, cuota justa 2.69

- Zion Williamson 19+ puntos (76%; esperado 22.5; últ. 10: 9/10)
- Devin Vassell 2+ asistencias (83%; esperado 4.2; últ. 10: 8/10)
- Julian Champagnie 2+ triples (73%; esperado 3.3; últ. 10: 6/10)
- Michael Porter Jr. 2+ triples (79%; esperado 3.1; últ. 10: 10/10)

**Washington Wizards @ Brooklyn Nets** — acertar las 4: **36%**, cuota justa 2.74

- AJ Dybantsa 2+ asistencias (81%; esperado 3.3; últ. 10: 9/10)
- Trey Murphy III 2+ triples (74%; esperado 2.8; últ. 10: 8/10)
- Mikel Brown Jr. 2+ triples (76%; esperado 3.0; últ. 10: 8/10)
- Julius Randle 1+ triples (81%; esperado 1.8; últ. 10: 8/10)

**Utah Jazz @ Cleveland Cavaliers** — acertar las 4: **36%**, cuota justa 2.82

- Donovan Mitchell 4+ asistencias (74%; esperado 5.5; últ. 10: 7/10)
- Jarrett Allen 7+ rebotes (72%; esperado 8.7; últ. 10: 7/10)
- James Harden 2+ triples (80%; esperado 3.1; últ. 10: 9/10)
- Ace Bailey 1+ triples (82%; esperado 2.0; últ. 10: 9/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Utah Jazz @ Cleveland Cavaliers | **Donovan Mitchell: más de 31.5 pts+reb+ast** | **78%** | 1.29 | 38.2 | 7/10 |
| San Antonio Spurs @ New Orleans Pelicans | **Stephon Castle: más de 16.5 puntos** | **77%** | 1.30 | 23.2 | 7/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **60%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Detroit Pistons @ Boston Celtics | **Daniss Jenkins: menos de 1.5 robos**<br>el rival concede -18% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -18% | **73%** | 1.42 | 8/10 | 19/27 |
| San Antonio Spurs @ New Orleans Pelicans | **Stephon Castle: más de 1.5 triples**<br>el rival concede +10% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 35% (liga 35%) | **71%** | 1.66 | 8/10 | 21/29 |
| Washington Wizards @ Brooklyn Nets | **Kyshawn George: más de 0.5 robos**<br>el rival concede +9% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9% | **68%** | 1.44 | 8/10 | 18/28 |
| Utah Jazz @ Cleveland Cavaliers | **Jarrett Allen: más de 0.5 tapones**<br>el rival concede +10% de tapones por minuto a pívots (defensa débil); ajuste aplicado +10% | **68%** | 1.54 | 8/10 | 20/25 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **52%** | 2.35 |
| 3 | **35%** | 3.39 |
| 4 | **24%** | 5.23 |

**Daniss Jenkins: menos de 1.5 robos** (73%):

- La pasó en 19 de 27 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 8%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 33 esperados (titular, ±3)

**Stephon Castle: más de 1.5 triples** (71%):

- La pasó en 21 de 29 esta temporada (falló con 0, 1, 0, 1)
- Con 30+ minutos (hoy se esperan 34): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 16, con 1.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 33% (41% de acierto), creado 29% (38% de acierto), penetración 27% (53% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.8 triples intentados esperados al 36%
- Minutos: 34 esperados (titular, ±4)

**Kyshawn George: más de 0.5 robos** (68%):

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.2 balones por partido con él en pista y robó el 20%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 33 esperados (titular, ±3)

**Jarrett Allen: más de 0.5 tapones** (68%):

- La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 12 de 15, con 1.6 de media (últimos 60 partidos)
- El rival es #6 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de tapón (últimos 10): 29.0 tiros de 2 del rival por partido con él en pista; taponó el 3.8%
- El rival es #14 de 30 en tiros de 2 por partido (#1 = el que más; 51.7)
- El 48% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #11 de 30
- El rival no tiene a Darryn Peterson (1.1 tapones por partido)
- Minutos: 29 esperados (titular, ±3)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Detroit Pistons @ Boston Celtics | **Daniss Jenkins: menos de 1.5 robos** | **73%** | 78% | 66% | 0.9 ± 0.9 | 8/10 | 19/27 | 2, 0, 0, 0, 1 | 1.42 (71%) |
| San Antonio Spurs @ New Orleans Pelicans | **Stephon Castle: más de 1.5 triples** | **71%** | 80% | 57% | 3.3 ± 1.9 | 8/10 | 21/29 | 5, 0, 1, 0 | 1.66 (60%) |
| Detroit Pistons @ Boston Celtics | **Isaiah Joe: más de 0.5 robos** | **68%** | 74% | 61% | 1.3 ± 1.2 | 9/10 | 12/16 | 3, 1, 0, 0 | 1.57 (64%) |
| Washington Wizards @ Brooklyn Nets | **Kyshawn George: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.2 | 8/10 | 18/28 | 0 | 1.44 (69%) |
| Utah Jazz @ Cleveland Cavaliers | **Jarrett Allen: más de 0.5 tapones** | **68%** | 73% | 61% | 1.3 ± 1.2 | 8/10 | 20/25 | 0 | 1.54 (65%) |
| Utah Jazz @ Cleveland Cavaliers | **Evan Mobley: menos de 2.5 robos+tapones** | **68%** | 72% | 62% | 1.9 ± 1.5 | 8/10 | 13/17 | 4, 5 | 1.50 (67%) |
| Golden State Warriors @ Milwaukee Bucks | **Brandin Podziemski: más de 0.5 robos** | **67%** | 68% | 65% | 1.2 ± 1.1 | 8/10 | 18/25 | 1, 3 | 1.44 (70%) |
| San Antonio Spurs @ New Orleans Pelicans | **Victor Wembanyama: más de 1.5 triples** | **67%** | 70% | 61% | 2.4 ± 1.6 | 9/10 | 21/28 | 5, 2, 2 | 1.54 (65%) |
| Utah Jazz @ Cleveland Cavaliers | **Evan Mobley: menos de 1.5 tapones** | **66%** | 67% | 65% | 1.2 ± 1.1 | 9/10 | 13/17 | 3, 3 | 1.41 (71%) |
| Utah Jazz @ Cleveland Cavaliers | **Jusuf Nurkic: más de 0.5 robos** | **66%** | 74% | 58% | 1.3 ± 1.1 | 9/10 | 9/10 | 3 | 1.64 (61%) |
| Sacramento Kings @ Miami Heat | **Giannis Antetokounmpo: menos de 1.5 tapones** | **66%** | 68% | 63% | 1.1 ± 1.1 | 7/10 | 17/25 | 2, 0, 1 | 1.48 (68%) |
| Oklahoma City Thunder @ Atlanta Hawks | **Isaiah Hartenstein: más de 0.5 robos** | **65%** | 66% | 63% | 1.1 ± 1.1 | 7/10 | 16/25 | 0 | 1.50 (67%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.35, probabilidad de acertar todas **52%** (1 de cada 2)

- Daniss Jenkins: menos de 1.5 robos (73%, cuota 1.42) — Detroit Pistons @ Boston Celtics — 6 factores a favor, 0 en contra
  - La pasó en 19 de 27 esta temporada (falló con 2, 2, 2, 2)
  - Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 29+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
  - El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 8%
  - El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
  - Minutos: 33 esperados (titular, ±3)
- Stephon Castle: más de 1.5 triples (71%, cuota 1.66) — San Antonio Spurs @ New Orleans Pelicans — 6 factores a favor, 1 en contra
  - La pasó en 21 de 29 esta temporada (falló con 0, 1, 0, 1)
  - Con 30+ minutos (hoy se esperan 34): 12 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 16, con 1.8 de media (últimos 60 partidos)
  - El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
  - Su zona principal es triple frontal (28% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
  - Cómo tira (últimos 15): recibe y tira 33% (41% de acierto), creado 29% (38% de acierto), penetración 27% (53% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
  - Oportunidades: 8.8 triples intentados esperados al 36%
  - Minutos: 34 esperados (titular, ±4)

**Segura, cuota 3+ (3 patas):** cuota 3.39, probabilidad de acertar todas **35%** (1 de cada 3)

- Daniss Jenkins: menos de 1.5 robos (73%, cuota 1.42) — Detroit Pistons @ Boston Celtics — 6 factores a favor, 0 en contra
  - La pasó en 19 de 27 esta temporada (falló con 2, 2, 2, 2)
  - Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 29+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
  - El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 8%
  - El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
  - Minutos: 33 esperados (titular, ±3)
- Stephon Castle: más de 1.5 triples (71%, cuota 1.66) — San Antonio Spurs @ New Orleans Pelicans — 6 factores a favor, 1 en contra
  - La pasó en 21 de 29 esta temporada (falló con 0, 1, 0, 1)
  - Con 30+ minutos (hoy se esperan 34): 12 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 16, con 1.8 de media (últimos 60 partidos)
  - El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
  - Su zona principal es triple frontal (28% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
  - Cómo tira (últimos 15): recibe y tira 33% (41% de acierto), creado 29% (38% de acierto), penetración 27% (53% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
  - Oportunidades: 8.8 triples intentados esperados al 36%
  - Minutos: 34 esperados (titular, ±4)
- Kyshawn George: más de 0.5 robos (68%, cuota 1.44) — Washington Wizards @ Brooklyn Nets — 4 factores a favor, 1 en contra
  - La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 18 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 29+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
  - El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.2 balones por partido con él en pista y robó el 20%
  - El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
  - Minutos: 33 esperados (titular, ±3)

**Segura, cuota 5+ (4 patas):** cuota 5.23, probabilidad de acertar todas **24%** (1 de cada 4)

- Daniss Jenkins: menos de 1.5 robos (73%, cuota 1.42) — Detroit Pistons @ Boston Celtics — 6 factores a favor, 0 en contra
  - La pasó en 19 de 27 esta temporada (falló con 2, 2, 2, 2)
  - Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 29+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
  - El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 8%
  - El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
  - Minutos: 33 esperados (titular, ±3)
- Stephon Castle: más de 1.5 triples (71%, cuota 1.66) — San Antonio Spurs @ New Orleans Pelicans — 6 factores a favor, 1 en contra
  - La pasó en 21 de 29 esta temporada (falló con 0, 1, 0, 1)
  - Con 30+ minutos (hoy se esperan 34): 12 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 16, con 1.8 de media (últimos 60 partidos)
  - El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
  - Su zona principal es triple frontal (28% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
  - Cómo tira (últimos 15): recibe y tira 33% (41% de acierto), creado 29% (38% de acierto), penetración 27% (53% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
  - Oportunidades: 8.8 triples intentados esperados al 36%
  - Minutos: 34 esperados (titular, ±4)
- Kyshawn George: más de 0.5 robos (68%, cuota 1.44) — Washington Wizards @ Brooklyn Nets — 4 factores a favor, 1 en contra
  - La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 18 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 29+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
  - El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.2 balones por partido con él en pista y robó el 20%
  - El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
  - Minutos: 33 esperados (titular, ±3)
- Jarrett Allen: más de 0.5 tapones (68%, cuota 1.54) — Utah Jazz @ Cleveland Cavaliers — 4 factores a favor, 2 en contra
  - La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
  - Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 10 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 25+ minutos: 12 de 15, con 1.6 de media (últimos 60 partidos)
  - El rival es #6 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +10% frente a la media)
  - Oportunidades de tapón (últimos 10): 29.0 tiros de 2 del rival por partido con él en pista; taponó el 3.8%
  - El rival es #14 de 30 en tiros de 2 por partido (#1 = el que más; 51.7)
  - El 48% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #11 de 30
  - El rival no tiene a Darryn Peterson (1.1 tapones por partido)
  - Minutos: 29 esperados (titular, ±3)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Utah Jazz @ Cleveland Cavaliers | Donovan Mitchell | **más de 31.5 pts+reb+ast** | **78%** | 1.29 | 38.2 | 7/10 |
| San Antonio Spurs @ New Orleans Pelicans | Stephon Castle | **más de 16.5 puntos** | **77%** | 1.30 | 23.2 | 7/10 |
| San Antonio Spurs @ New Orleans Pelicans | Zion Williamson | **más de 18.5 puntos** | **76%** | 1.31 | 22.5 | 9/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Phoenix Suns @ Memphis Grizzlies | **Khaman Maluach: menos de 0.5 triples** | **81%** | 80% | 83% | 0.2 ± 0.5 | 10/10 | 25/27 | 0, 0 | 1.12 (89%) |
| Detroit Pistons @ Boston Celtics | **Jalen Duren: menos de 0.5 triples** | **78%** | 78% | 79% | 0.3 ± 0.7 | 9/10 | 2/3 | 0, 0, 0, 0, 0 | 1.19 (84%) |
| Houston Rockets @ Toronto Raptors | **Amen Thompson: menos de 1.5 robos** | **74%** | 80% | 64% | 0.9 ± 1.0 | 8/10 | 23/27 | 2, 0, 2 | 1.44 (69%) |
| Detroit Pistons @ Boston Celtics | **Daniss Jenkins: menos de 1.5 robos** | **73%** | 78% | 66% | 0.9 ± 0.9 | 8/10 | 19/27 | 2, 0, 0, 0, 1 | 1.42 (71%) |
| Indiana Pacers @ LA Clippers | **Kobe Sanders: menos de 14.5 pts+ast** ⚠️ suplente | **72%** | 86% | 52% | 8.2 ± 5.4 | 10/10 | 22/25 | 8 | 1.80 (56%) |
| Indiana Pacers @ LA Clippers | **Kobe Sanders: menos de 11.5 puntos** ⚠️ suplente | **72%** | 85% | 52% | 6.6 ± 4.7 | 10/10 | 22/25 | 6 | 1.80 (56%) |
| Oklahoma City Thunder @ Atlanta Hawks | **Kenrich Williams: más de 1.5 asistencias** ⚠️ suplente | **71%** | 77% | 63% | 3.6 ± 1.9 | 4/10 | 13/27 | 1, 0 | 1.52 (66%) |
| San Antonio Spurs @ New Orleans Pelicans | **Stephon Castle: más de 1.5 triples** | **71%** | 80% | 57% | 3.3 ± 1.9 | 8/10 | 21/29 | 5, 0, 1, 0 | 1.66 (60%) |
| Indiana Pacers @ LA Clippers | **Kobe Sanders: menos de 17.5 pts+reb+ast** ⚠️ suplente | **71%** | 85% | 49% | 10.5 ± 6.3 | 10/10 | 21/25 | 8 | 1.91 (52%) |
| Houston Rockets @ Toronto Raptors | **Allen Graves: menos de 1.5 asistencias** | **71%** | 74% | 66% | 1.0 ± 1.2 | 9/10 | 23/27 | 0 | 1.42 (70%) |
| Phoenix Suns @ Memphis Grizzlies | **Dejounte Murray: menos de 1.5 triples** ⚠️ suplente | **71%** | 75% | 65% | 0.9 ± 1.0 | 9/10 | 12/14 | - | 1.45 (69%) |
| Washington Wizards @ Brooklyn Nets | **Day'Ron Sharpe: menos de 0.5 triples** | **71%** | 69% | 73% | 0.4 ± 0.6 | 8/10 | 20/27 | 0, 0, 0 | 1.30 (77%) |
| Washington Wizards @ Brooklyn Nets | **Anthony Davis: más de 0.5 robos** | **70%** | 73% | 66% | 1.3 ± 1.1 | 7/10 | 20/24 | 3 | 1.44 (70%) |
| Indiana Pacers @ LA Clippers | **Kobe Sanders: menos de 14.5 pts+reb** ⚠️ suplente | **70%** | 84% | 48% | 8.8 ± 5.6 | 10/10 | 22/25 | 6 | 1.94 (52%) |
| Detroit Pistons @ Boston Celtics | **Neemias Queta: menos de 0.5 triples** | **70%** | 71% | 69% | 0.3 ± 0.5 | 6/10 | 18/27 | 1, 0, 0, 0, 0 | 1.37 (73%) |
| Indiana Pacers @ LA Clippers | **Kobe Sanders: menos de 6.5 reb+ast** ⚠️ suplente | **69%** | 81% | 52% | 3.9 ± 2.9 | 9/10 | 20/25 | 2 | 1.79 (56%) |
| San Antonio Spurs @ New Orleans Pelicans | **Devin Vassell: más de 1.5 triples** | **69%** | 75% | 61% | 3.0 ± 1.8 | 8/10 | 16/28 | 2, 2, 1, 4 | 1.56 (64%) |
| Detroit Pistons @ Boston Celtics | **Isaiah Joe: más de 0.5 robos** | **68%** | 74% | 61% | 1.3 ± 1.2 | 9/10 | 12/16 | 3, 1, 0, 0 | 1.57 (64%) |
| Washington Wizards @ Brooklyn Nets | **Kyshawn George: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.2 | 8/10 | 18/28 | 0 | 1.44 (69%) |
| Utah Jazz @ Cleveland Cavaliers | **Jarrett Allen: más de 0.5 tapones** | **68%** | 73% | 61% | 1.3 ± 1.2 | 8/10 | 20/25 | 0 | 1.54 (65%) |
| Utah Jazz @ Cleveland Cavaliers | **Evan Mobley: menos de 2.5 robos+tapones** | **68%** | 72% | 62% | 1.9 ± 1.5 | 8/10 | 13/17 | 4, 5 | 1.50 (67%) |
| San Antonio Spurs @ New Orleans Pelicans | **Zion Williamson: menos de 1.5 robos** | **68%** | 70% | 65% | 1.2 ± 1.3 | 9/10 | 14/26 | 0 | 1.41 (71%) |
| Indiana Pacers @ LA Clippers | **Kelly Oubre Jr.: menos de 1.5 asistencias** ⚠️ suplente | **68%** | 70% | 64% | 1.0 ± 1.0 | 6/10 | 16/25 | 2 | 1.46 (69%) |
| Sacramento Kings @ Miami Heat | **Davion Mitchell: más de 0.5 robos** | **67%** | 69% | 66% | 1.2 ± 1.1 | 7/10 | 17/26 | 0, 0 | 1.42 (71%) |
| Washington Wizards @ Brooklyn Nets | **Alex Sarr: menos de 1.5 triples** | **67%** | 68% | 66% | 1.1 ± 1.1 | 8/10 | 20/27 | 1, 1 | 1.42 (71%) |
| Indiana Pacers @ LA Clippers | **Kobe Sanders: menos de 3.5 rebotes** ⚠️ suplente | **67%** | 77% | 52% | 2.2 ± 1.8 | 9/10 | 19/25 | 0 | 1.82 (55%) |
| Golden State Warriors @ Milwaukee Bucks | **Brandin Podziemski: más de 0.5 robos** | **67%** | 68% | 65% | 1.2 ± 1.1 | 8/10 | 18/25 | 1, 3 | 1.44 (70%) |
| San Antonio Spurs @ New Orleans Pelicans | **Victor Wembanyama: menos de 1.5 robos** | **67%** | 71% | 61% | 1.0 ± 1.0 | 5/10 | 18/28 | 4, 0, 1 | 1.53 (65%) |
| Oklahoma City Thunder @ Atlanta Hawks | **Kenrich Williams: más de 12.5 pts+ast** ⚠️ suplente | **67%** | 79% | 49% | 20.4 ± 5.2 | 3/10 | 8/27 | 11, 0 | 1.89 (53%) |
| Sacramento Kings @ Miami Heat | **Pelle Larsson: más de 0.5 triples** | **67%** | 69% | 64% | 1.2 ± 1.1 | 6/10 | 17/23 | 3, 0 | 1.44 (69%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **64%**
- 3 selecciones: **47%**
- 4 selecciones: **34%**
- 5 selecciones: **24%**
- 6 selecciones: **17%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Khaman Maluach: menos de 0.5 triples (81%) — Phoenix Suns @ Memphis Grizzlies

**¿Por qué 0.2 triples?** (línea 0.5; 28.1 minutos esperados)

En corto:

- La pasó en 25 de 27 esta temporada (falló con 1, 1)
- Con 24+ minutos (hoy se esperan 28): 5 de 5 en sus últimos 15
- Hoy juega más que de costumbre (28 min frente a 22): con 24+ minutos, esta temporada y la pasada, la pasó 7 de 9 (78%)
- Contra las ~10 mejores defensas en triples a pívots: 18 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 2 de 4, con 0.8 de media (últimos 60 partidos)
- El rival es #19 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Su zona principal es triple frontal (7% de sus tiros, 29% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): palmeo 32% (50% de acierto), corte 23% (88% de acierto), aro 20% (80% de acierto); en palmeo el rival es #16 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.16 de media)
- Oportunidades: 0.9 triples intentados esperados al 32%
- Minutos: 28 esperados (titular, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 28.1 esperados (titular, ±5.1).
- ✅ Forma: 0.0 en sus últimos 5, 0.1 esta temporada (27 partidos), 0.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.9 triples intentados (su ritmo 0.9 por 36'; el rival concede +1% de triples en su reparto) × 32% esperado.
- ✅ Defensa: el rival concede -7% de triples por minuto a pívots (defensa media); ajuste aplicado -4%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 7'2", 2.4 pulgadas más que los pívots del rival (+0.8% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ sin Collin Gillespie (3 partidos): 27.0 min vs 12.4 con él; pts +19%/min, reb +8%/min, ast -16%/min.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.2** (por componentes 0.3 · por tasa por minuto y defensa rival 0.2): 0.9 triples intentados (su ritmo 0.9 por 36'; el rival concede +1% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.6 | 22.3 | 20.1 | 9.0 | 8.5 |
| Triples anotados | 0.0 | 0.0 | 0.1 | 0.1 | 0.0 |
| Triples intentados | 0.2 | 0.2 | 0.3 | 0.4 | 0.5 |
| % triples | 0.0% | 0.0% | 22.2% | 22.7% | 0.0% |

#### Jalen Duren: menos de 0.5 triples (78%) — Detroit Pistons @ Boston Celtics

**¿Por qué 0.3 triples?** (línea 0.5; 21.4 minutos esperados)

En corto:

- La pasó en 2 de 3 esta temporada (falló con 2)
- Con 17+ minutos (hoy se esperan 21): 13 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 14 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 17+ minutos: 20 de 20, con 0.0 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +20% frente a la media)
- Su zona principal es triple frontal (1% de sus tiros, 37% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 39% (45% de acierto), corte 20% (80% de acierto), palmeo 16% (60% de acierto); en penetración el rival es #29 de 30 en lo que deja (#1 = el que más; 1.01 puntos por tiro frente a 1.08 de media)
- Oportunidades: 0.7 triples intentados esperados al 37%
- Su equipo no tiene a Cade Cunningham: más tiros y balón para él
- Minutos: 21 esperados (titular, ±8)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 21.4 esperados (titular, ±7.5).
- ✅ Forma: 0.4 en sus últimos 5, 0.7 esta temporada (3 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.7 triples intentados (su ritmo 1.1 por 36'; el rival concede +9% de triples en su reparto) × 37% esperado.
- ❌ Defensa: el rival concede +20% de triples por minuto a pívots (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'10", 1.6 pulgadas menos que los pívots del rival (-0.6% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0, 0 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Javonte Green (3 partidos): 23.3 min vs 28.7 con él; pts -7%/min, ast +6%/min.
- ⚠️ sin Paul Reed (22 partidos): 29.4 min vs 28.2 con él; pts -9%/min, reb +5%/min, ast -21%/min.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +12%, asistencias +6%).
- ⚠️ sin Cade Cunningham (14 partidos): 30.1 min vs 28.2 con él.
- ⚠️ cambio de rol esta temporada (por minuto): ast +80%; se da más peso a la línea de la casa.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones, sin Cade Cunningham: más tiros para él.
- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.4): 0.7 triples intentados (su ritmo 1.1 por 36'; el rival concede +9% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.6 | 26.8 | 18.3 | 28.1 | 29.2 |
| Triples anotados | 0.4 | 0.2 | 0.7 | 0.0 | 0.0 |
| Triples intentados | 0.4 | 0.2 | 0.7 | 0.0 | 0.0 |
| % triples | 100.0% | 100.0% | 100.0% | - | - |

#### Amen Thompson: menos de 1.5 robos (74%) — Houston Rockets @ Toronto Raptors

**¿Por qué 0.9 robos?** (línea 1.5; 32.1 minutos esperados)

En corto:

- La pasó en 23 de 27 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 14 de 20, con 1.1 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 8%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- El rival no tiene a Scottie Barnes (1.2 robos por partido)
- Minutos: 32 esperados (titular, ±7)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 32.1 esperados (titular, ±6.9).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (27 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 12.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -7% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: minutos inestables.
- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): roba el 10.7% de las pérdidas del rival en pista × 12.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 32.8 | 32.6 | 38.0 | 38.3 |
| Robos | 0.6 | 0.7 | 0.9 | 1.6 | 1.3 |
| % de las pérdidas del rival que roba | 5.9% | 7.6% | 9.6% | 15.0% | 13.8% |

#### Daniss Jenkins: menos de 1.5 robos (73%) — Detroit Pistons @ Boston Celtics

**¿Por qué 0.9 robos?** (línea 1.5; 33.4 minutos esperados)

En corto:

- La pasó en 19 de 27 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 8%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 33.4 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (27 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.6% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -18% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -18%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 0, 0, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -6%, asistencias +18%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.8): roba el 9.6% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 33.0 | 31.6 | 20.5 | 14.6 |
| Robos | 0.6 | 0.8 | 1.0 | 0.8 | 0.6 |
| % de las pérdidas del rival que roba | 6.7% | 7.8% | 9.2% | 11.4% | 16.0% |

#### Kobe Sanders: menos de 14.5 pts+ast (72%) — Indiana Pacers @ LA Clippers

**¿Por qué 8.2 pts+ast?** (línea 14.5; 17.6 minutos esperados)

En corto:

- La pasó en 22 de 25 esta temporada (falló con 16, 29, 16)
- Con 14+ minutos (hoy se esperan 18): 10 de 10 en sus últimos 15
- Hoy juega más que de costumbre (18 min frente a 14): con 14+ minutos, esta temporada y la pasada, la pasó 54 de 64 (84%)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 13 de 16, con 10.7 de media (últimos 60 partidos)
- El rival es #7 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (39% de sus tiros, 36% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #16 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -1% frente a la media)
- Puntería: en sus últimos 10 metió el 87% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 51% (44% de acierto), creado 19% (25% de acierto), penetración 13% (25% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.09 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.5 tiros de campo y 0.9 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 11.3 puntos por partido al contraataque (#28 de 30, #1 = el que más); él anota 0.6 así por partido (ajuste aplicado -3.6%)
- El rival no tiene a Tyrese Haliburton (27.8 pts+ast por partido)
- Minutos: 18 esperados (suplente, ±9)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 17.6 esperados (suplente, ±8.5).
- ✅ Forma: 6.4 en sus últimos 5, 8.1 esta temporada (25 partidos), 8.9 la temporada pasada (línea 14.5).
- ➖ Cómo produce puntos: 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- ➖ Cómo produce asistencias: asiste el 12.0% de las canastas de sus compañeros en pista × 12.7 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +3% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'8", 3.5 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Tyrese Haliburton (titular); +1.6% en esta estadística.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables, muy lejos de la casa, viene fallando tiros que suele meter.
- Puntos **6.6** (por componentes 6.8 · por tasa por minuto y defensa rival 6.5): 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- Asistencias **1.7** (por componentes 1.5 · por tasa por minuto y defensa rival 1.5): asiste el 12.0% de las canastas de sus compañeros en pista × 12.7 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.0 | 14.1 | 18.8 | 20.2 | 21.0 |
| Puntos | 5.8 | 4.2 | 6.4 | 7.4 | 6.0 |
| Tiros de campo intentados | 4.8 | 4.0 | 5.6 | 5.7 | 5.0 |
| % tiros de campo | 45.8% | 37.5% | 39.0% | 46.7% | 40.0% |
| Triples intentados | 2.8 | 2.4 | 3.4 | 3.0 | 4.0 |
| % triples | 50.0% | 41.7% | 36.5% | 40.9% | 50.0% |
| Tiros libres intentados | 0.0 | 0.2 | 0.8 | 1.0 | 0.0 |
| % tiros libres | - | 100.0% | 100.0% | 82.6% | - |
| Jugadas que usa por 36 min | 11.9 | 11.5 | 13.3 | 13.1 | 12.0 |
| Asistencias | 0.6 | 0.5 | 1.7 | 1.7 | 2.0 |
| % de las canastas de compañeros que asiste | 5.1% | 4.8% | 12.2% | 10.6% | 9.7% |
| Pérdidas por jugada | 14.3% | 8.9% | 13.8% | 16.4% | 28.6% |

#### Kobe Sanders: menos de 11.5 puntos (72%) — Indiana Pacers @ LA Clippers

**¿Por qué 6.6 puntos?** (línea 11.5; 17.6 minutos esperados)

En corto:

- La pasó en 22 de 25 esta temporada (falló con 26, 16, 12)
- Con 14+ minutos (hoy se esperan 18): 10 de 10 en sus últimos 15
- Hoy juega más que de costumbre (18 min frente a 14): con 14+ minutos, esta temporada y la pasada, la pasó 53 de 64 (83%)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 9 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 13 de 16, con 8.6 de media (últimos 60 partidos)
- El rival es #7 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (39% de sus tiros, 36% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #16 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -1% frente a la media)
- Puntería: en sus últimos 10 metió el 87% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 51% (44% de acierto), creado 19% (25% de acierto), penetración 13% (25% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.09 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.5 tiros de campo y 0.9 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 11.3 puntos por partido al contraataque (#28 de 30, #1 = el que más); él anota 0.6 así por partido (ajuste aplicado -3.6%)
- El rival no tiene a Tyrese Haliburton (19.9 puntos por partido)
- Minutos: 18 esperados (suplente, ±9)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 17.6 esperados (suplente, ±8.5).
- ✅ Forma: 5.8 en sus últimos 5, 6.4 esta temporada (25 partidos), 7.2 la temporada pasada (línea 11.5).
- ➖ Cómo produce puntos: 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- ➖ Defensa: el rival concede +3% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'8", 3.5 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 6 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Tyrese Haliburton (titular); +1.7% en esta estadística.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables, muy lejos de la casa, viene fallando tiros que suele meter.
- Puntos **6.6** (por componentes 6.8 · por tasa por minuto y defensa rival 6.5): 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.0 | 14.1 | 18.8 | 20.2 | 21.0 |
| Puntos | 5.8 | 4.2 | 6.4 | 7.4 | 6.0 |
| Tiros de campo intentados | 4.8 | 4.0 | 5.6 | 5.7 | 5.0 |
| % tiros de campo | 45.8% | 37.5% | 39.0% | 46.7% | 40.0% |
| Triples intentados | 2.8 | 2.4 | 3.4 | 3.0 | 4.0 |
| % triples | 50.0% | 41.7% | 36.5% | 40.9% | 50.0% |
| Tiros libres intentados | 0.0 | 0.2 | 0.8 | 1.0 | 0.0 |
| % tiros libres | - | 100.0% | 100.0% | 82.6% | - |
| Jugadas que usa por 36 min | 11.9 | 11.5 | 13.3 | 13.1 | 12.0 |

#### Kenrich Williams: más de 1.5 asistencias (71%) — Oklahoma City Thunder @ Atlanta Hawks

**¿Por qué 3.6 asistencias?** (línea 1.5; 32.0 minutos esperados)

En corto:

- La pasó en 13 de 27 esta temporada (falló con 1, 1, 1, 0)
- Con 28+ minutos (hoy se esperan 32): 4 de 4 en sus últimos 15
- Hoy juega más que de costumbre (32 min frente a 25): con 28+ minutos, esta temporada y la pasada, la pasó 9 de 13 (69%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 6 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 3 de 5, con 2.2 de media (últimos 60 partidos)
- El rival es #18 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 1.7 por partido si sus compañeros metieran lo normal (tiene 1.5; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.5%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- El rival no tiene a Jalen Johnson (5.0 asistencias por partido)
- Minutos: 32 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 32.0 esperados (suplente, ±3.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.6 esta temporada (27 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 9.8% de las canastas de sus compañeros en pista × 22.2 canastas de compañeros esperadas (su equipo 42.9 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 0 (0 de 2 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ✅ Bajas del rival: sin Jalen Johnson (titular); +1.5% en esta estadística.
- ⚠️ sin Alex Caruso (28 partidos): 22.5 min vs 13.8 con él; pts +20%/min, ast +33%/min.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ajay Mitchell (30 partidos): 18.4 min vs 15.4 con él; pts +10%/min, reb +8%/min.
- ⚠️ minutos limitados a 32 (su máximo reciente + 2).

- ⚠️ Alertas: suplente.
- Asistencias **3.6** (por componentes 3.0 · por tasa por minuto y defensa rival 3.4): asiste el 9.8% de las canastas de sus compañeros en pista × 22.2 canastas de compañeros esperadas (su equipo 42.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 25.2 | 22.7 | 13.8 | 14.0 |
| Asistencias | 2.0 | 1.5 | 1.6 | 1.3 | 0.5 |
| % de las canastas de compañeros que asiste | 9.1% | 7.4% | 8.4% | 11.4% | 4.0% |
| Pérdidas por jugada | 7.9% | 6.0% | 6.0% | 11.3% | 11.1% |

#### Stephon Castle: más de 1.5 triples (71%) — San Antonio Spurs @ New Orleans Pelicans

**¿Por qué 3.3 triples?** (línea 1.5; 33.9 minutos esperados)

En corto:

- La pasó en 21 de 29 esta temporada (falló con 0, 1, 0, 1)
- Con 30+ minutos (hoy se esperan 34): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 16, con 1.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 33% (41% de acierto), creado 29% (38% de acierto), penetración 27% (53% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.8 triples intentados esperados al 36%
- Minutos: 34 esperados (titular, ±4)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.6).
- ✅ Forma: 1.8 en sus últimos 5, 2.4 esta temporada (29 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 8.8 triples intentados (su ritmo 6.5 por 36'; el rival concede +5% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +10% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'6", 2.0 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 5, 0, 1, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tobias Harris (26 partidos): 31.0 min vs 37.3 con él; pts +12%/min, reb +17%/min, ast -17%/min.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Triples **3.3** (por componentes 3.1 · por tasa por minuto y defensa rival 3.3): 8.8 triples intentados (su ritmo 6.5 por 36'; el rival concede +5% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.2 | 34.5 | 31.6 | 30.8 | 29.0 |
| Triples anotados | 1.8 | 2.6 | 2.4 | 1.3 | 1.5 |
| Triples intentados | 6.0 | 6.6 | 6.2 | 3.7 | 4.2 |
| % triples | 30.0% | 39.4% | 38.3% | 33.6% | 35.3% |

#### Kobe Sanders: menos de 17.5 pts+reb+ast (71%) — Indiana Pacers @ LA Clippers

**¿Por qué 10.5 pts+reb+ast?** (línea 17.5; 17.6 minutos esperados)

En corto:

- La pasó en 21 de 25 esta temporada (falló con 19, 33, 19, 18)
- Con 14+ minutos (hoy se esperan 18): 10 de 10 en sus últimos 15
- Hoy juega más que de costumbre (18 min frente a 14): con 14+ minutos, esta temporada y la pasada, la pasó 51 de 64 (80%)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 9 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 12 de 16, con 12.9 de media (últimos 60 partidos)
- El rival es #7 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (39% de sus tiros, 36% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #16 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -1% frente a la media)
- Puntería: en sus últimos 10 metió el 87% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 51% (44% de acierto), creado 19% (25% de acierto), penetración 13% (25% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.09 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.5 tiros de campo y 0.9 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 11.3 puntos por partido al contraataque (#28 de 30, #1 = el que más); él anota 0.6 así por partido (ajuste aplicado -3.6%)
- El rival no tiene a Tyrese Haliburton (31.1 pts+reb+ast por partido)
- Minutos: 18 esperados (suplente, ±9)

Razonamiento (3 factores a favor, 4 en contra):

- ❌ Minutos: 17.6 esperados (suplente, ±8.5).
- ✅ Forma: 8.4 en sus últimos 5, 10.4 esta temporada (25 partidos), 11.2 la temporada pasada (línea 17.5).
- ➖ Cómo produce puntos: 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- ➖ Cómo produce rebotes: defensivos 1.7 = captura el 10.0% de los fallos del rival en pista × 46.1 fallos esperados del rival (liga 46.9) × 37% del partido; ofensivos 0.4 = 2.6% de los fallos de su equipo × 44.0.
- ➖ Cómo produce asistencias: asiste el 12.0% de las canastas de sus compañeros en pista × 12.7 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +3% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'8", 3.5 pulgadas más que los bases/escoltas del rival (+1.9% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Tyrese Haliburton (titular); +1.1% en esta estadística.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables, muy lejos de la casa, viene fallando tiros que suele meter.
- Puntos **6.6** (por componentes 6.8 · por tasa por minuto y defensa rival 6.5): 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- Rebotes **2.2** (por componentes 2.1 · por tasa por minuto y defensa rival 2.2): defensivos 1.7 = captura el 10.0% de los fallos del rival en pista × 46.1 fallos esperados del rival (liga 46.9) × 37% del partido; ofensivos 0.4 = 2.6% de los fallos de su equipo × 44.0.
- Asistencias **1.7** (por componentes 1.5 · por tasa por minuto y defensa rival 1.5): asiste el 12.0% de las canastas de sus compañeros en pista × 12.7 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.0 | 14.1 | 18.8 | 20.2 | 21.0 |
| Puntos | 5.8 | 4.2 | 6.4 | 7.4 | 6.0 |
| Tiros de campo intentados | 4.8 | 4.0 | 5.6 | 5.7 | 5.0 |
| % tiros de campo | 45.8% | 37.5% | 39.0% | 46.7% | 40.0% |
| Triples intentados | 2.8 | 2.4 | 3.4 | 3.0 | 4.0 |
| % triples | 50.0% | 41.7% | 36.5% | 40.9% | 50.0% |
| Tiros libres intentados | 0.0 | 0.2 | 0.8 | 1.0 | 0.0 |
| % tiros libres | - | 100.0% | 100.0% | 82.6% | - |
| Jugadas que usa por 36 min | 11.9 | 11.5 | 13.3 | 13.1 | 12.0 |
| Rebotes | 2.0 | 1.7 | 2.3 | 2.3 | 0.0 |
| % de los fallos del rival que captura | 10.1% | 10.3% | 10.1% | 9.2% | 0.0% |
| % de los fallos de su equipo que captura | 2.0% | 1.9% | 2.7% | 2.3% | 0.0% |
| Asistencias | 0.6 | 0.5 | 1.7 | 1.7 | 2.0 |
| % de las canastas de compañeros que asiste | 5.1% | 4.8% | 12.2% | 10.6% | 9.7% |
| Pérdidas por jugada | 14.3% | 8.9% | 13.8% | 16.4% | 28.6% |

#### Allen Graves: menos de 1.5 asistencias (71%) — Houston Rockets @ Toronto Raptors

**¿Por qué 1.0 asistencias?** (línea 1.5; 25.9 minutos esperados)

En corto:

- La pasó en 23 de 27 esta temporada; los fallos, en partidos raros (5 faltas, jugó 16 min, jugó 7 min, paliza de 23)
- Con 22+ minutos (hoy se esperan 26): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 10 (últimos 40 partidos)
- El rival es #26 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 0.7 por partido si sus compañeros metieran lo normal (tiene 0.7; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.7%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Scottie Barnes: más tiros y balón para él
- Minutos: 26 esperados (titular, ±8)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 25.9 esperados (titular, ±7.7).
- ✅ Forma: 0.4 en sus últimos 5, 0.7 esta temporada (27 partidos) (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.5% de las canastas de sus compañeros en pista × 18.3 canastas de compañeros esperadas (su equipo 40.4 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -8% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +9%, asistencias -0%).
- ⚠️ sin Scottie Barnes (7 partidos): 22.1 min vs 18.9 con él.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, sin Scottie Barnes: más tiros para él.
- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): asiste el 5.5% de las canastas de sus compañeros en pista × 18.3 canastas de compañeros esperadas (su equipo 40.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.6 | 24.5 | 19.7 | - | 29.0 |
| Asistencias | 0.4 | 0.7 | 0.7 | - | 0.0 |
| % de las canastas de compañeros que asiste | 2.7% | 3.7% | 4.8% | - | 0.0% |
| Pérdidas por jugada | 0.0% | 6.3% | 4.8% | - | 10.1% |


## Washington Wizards @ Brooklyn Nets

Diferencia esperada: Brooklyn Nets por 2.5.

Parte de lesiones: Justin Champagnie (Out); Jamir Watkins (Out); Tristan Vukcevic (Out); Tre Johnson (Day-To-Day); Nolan Traore (Out); Anthony Davis (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BKN | Julius Randle | 23.9 | 24.6 | +4% | 7.2 | +0.3" |
| WSH | Anthony Davis | 24.3 | 25.0 | +2% | 10.8 | +0.2" |
| WSH | AJ Dybantsa | 17.6 | 18.0 | +2% | 7.1 | -0.8" |
| BKN | Trey Murphy III | 18.6 | 18.0 | +5% | 5.3 | -0.7" |
| WSH | Trae Young | 17.4 | 17.8 | +0% | 2.7 | -3.4" |
| WSH | Kyshawn George | 17.0 | 15.8 | +3% | 4.7 | -1.8" |
| BKN | Mikel Brown Jr. | 17.2 | 18.5 | +0% | 2.8 | -0.1" |
| BKN | Day'Ron Sharpe | 11.6 | 9.1 | +8% | 9.9 | -2.0" |
| BKN | Noah Clowney | 11.0 | 9.8 | +5% | 4.8 | +1.3" |
| WSH | Alex Sarr | 11.3 | 9.0 | +3% | 5.9 | +2.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Day'Ron Sharpe: menos de 0.5 triples** | **71%** | 69% | 73% | 0.4 ± 0.6 | 8/10 | 20/27 | 0, 0, 0 | 1.30 (77%) |
| **Anthony Davis: más de 0.5 robos** | **70%** | 73% | 66% | 1.3 ± 1.1 | 7/10 | 20/24 | 3 | 1.44 (70%) |
| **Kyshawn George: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.2 | 8/10 | 18/28 | 0 | 1.44 (69%) |
| **Alex Sarr: menos de 1.5 triples** | **67%** | 68% | 66% | 1.1 ± 1.1 | 8/10 | 20/27 | 1, 1 | 1.42 (71%) |
| **Trae Young: menos de 1.5 robos** | **65%** | 65% | 66% | 1.2 ± 1.1 | 7/10 | 18/28 | 0 | 1.41 (71%) |
| **Julius Randle: más de 0.5 robos+tapones** | **65%** | 70% | 57% | 1.4 ± 1.2 | 5/10 | 17/27 | 0, 0 | 1.66 (60%) |
| **Noah Clowney: más de 11.5 pts+reb** ⚠️ suplente | **64%** | 73% | 51% | 15.9 ± 5.9 | 8/10 | 16/27 | 21, 10, 16 | 1.87 (53%) |
| **Julius Randle: más de 0.5 robos** | **63%** | 65% | 61% | 1.2 ± 1.2 | 5/10 | 15/27 | 0, 0 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### Day'Ron Sharpe (pívots) vs Washington Wizards

- Minutos esperados: **28.9** (± 3.4); 87 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Day'Ron Sharpe: menos de 0.5 triples** (71%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Washington Wizards contra pívots en triples: +15% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 0.4 triples?** (línea 0.5; 28.9 minutos esperados)

En corto:

- La pasó en 20 de 27 esta temporada (falló con 1, 1, 1, 2)
- Con 25+ minutos (hoy se esperan 29): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 6 de 8, con 0.2 de media (últimos 60 partidos)
- El rival es #1 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +29% frente a la media)
- Su zona principal es triple frontal (7% de sus tiros, 33% de acierto); el rival es #13 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): palmeo 35% (52% de acierto), corte 16% (80% de acierto), penetración 16% (33% de acierto); en palmeo el rival es #28 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.16 de media)
- Oportunidades: 1.1 triples intentados esperados al 33%
- Minutos: 29 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 28.9 esperados (titular, ±3.4).
- ✅ Forma: 0.2 en sus últimos 5, 0.3 esta temporada (27 partidos), 0.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.1 triples intentados (su ritmo 1.3 por 36'; el rival concede -2% de triples en su reparto) × 33% esperado.
- ❌ Defensa: el rival concede +29% de triples por minuto a pívots (defensa débil); ajuste aplicado +15%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'10", 2.0 pulgadas menos que los pívots del rival (-0.7% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.4** (por componentes 0.4 · por tasa por minuto y defensa rival 0.4): 1.1 triples intentados (su ritmo 1.3 por 36'; el rival concede -2% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 28.2 | 25.8 | 18.9 | 22.0 |
| Triples anotados | 0.2 | 0.2 | 0.3 | 0.1 | 0.0 |
| Triples intentados | 0.8 | 0.6 | 0.9 | 0.6 | 0.3 |
| % triples | 25.0% | 33.3% | 32.0% | 21.6% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +10%, vs defensa débil +10%; rebotes: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +2%; asistencias: vs defensa fuerte -9%, vs defensa media -5%, vs defensa débil +12%; triples: vs defensa fuerte +39%, vs defensa media -36%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 68% | 66% | 67% | 69% |
| pintura | 18% | 46% | 45% | 42% |
| triple frontal | 7% | 33% | 35% | 35% |
| triple de esquina | 5% | 32% | 38% | 40% |
| media distancia | 1% | 37% | 41% | 43% |

#### Anthony Davis (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **35.4** (± 3.0); 42 partidos en la base.
- en el parte de lesiones: day-to-day
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Anthony Davis: más de 0.5 robos** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.3 robos?** (línea 0.5; 35.4 minutos esperados)

En corto:

- La pasó en 20 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 14 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 3 de 5, con 1.2 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 13%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 35.4 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (24 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.6% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): roba el 12.6% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.2 | 35.5 | 34.7 | 30.8 | 33.0 |
| Robos | 1.2 | 1.1 | 1.2 | 1.0 | 3.0 |
| % de las pérdidas del rival que roba | 13.3% | 12.6% | 13.0% | 13.0% | 30.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -5%, vs defensa débil +5%; rebotes: vs defensa fuerte -9%, vs defensa media -2%, vs defensa débil +11%; asistencias: vs defensa fuerte -13%, vs defensa media -1%, vs defensa débil +22%; triples: vs defensa fuerte -14%, vs defensa media -13%, vs defensa débil +32%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 75% | 67% | 68% |
| pintura | 30% | 41% | 45% | 47% |
| media distancia | 23% | 40% | 41% | 39% |
| triple frontal | 9% | 30% | 35% | 36% |
| triple de esquina | 2% | 40% | 38% | 41% |

#### Kyshawn George (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **32.7** (± 3.0); 74 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kyshawn George: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 robos?** (línea 0.5; 32.7 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.2 balones por partido con él en pista y robó el 20%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.7 esperados (titular, ±3.0).
- ✅ Forma: 2.2 en sus últimos 5, 1.0 esta temporada (28 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.3% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): roba el 13.3% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 33.2 | 33.6 | 28.7 | 32.0 |
| Robos | 2.2 | 1.6 | 1.0 | 1.0 | 0.0 |
| % de las pérdidas del rival que roba | 22.4% | 19.5% | 12.6% | 12.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +5%, vs defensa débil -0%; rebotes: vs defensa fuerte -15%, vs defensa media +17%, vs defensa débil +8%; asistencias: vs defensa fuerte -6%, vs defensa media -0%, vs defensa débil +13%; triples: vs defensa fuerte +5%, vs defensa media -5%, vs defensa débil +0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 34% | 35% | 36% |
| pintura | 22% | 41% | 45% | 47% |
| bajo el aro | 21% | 69% | 67% | 68% |
| media distancia | 12% | 39% | 41% | 39% |
| triple de esquina | 11% | 48% | 38% | 41% |

#### Alex Sarr (pívots) vs Brooklyn Nets

- Minutos esperados: **25.8** (± 4.9); 73 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Alex Sarr: menos de 1.5 triples** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra pívots en triples: -5% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 triples?** (línea 1.5; 25.8 minutos esperados)

En corto:

- La pasó en 20 de 27 esta temporada (falló con 3, 3, 2, 3)
- Con 22+ minutos (hoy se esperan 26): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 11 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 14 de 18, con 1.1 de media (últimos 60 partidos)
- El rival es #27 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -13% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 36% de acierto); el rival es #9 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 47% (42% de acierto), penetración 18% (48% de acierto), corte 16% (78% de acierto); en recibe y tira el rival es #6 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.0 triples intentados esperados al 36%
- Minutos: 26 esperados (titular, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 25.8 esperados (titular, ±4.9).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (27 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.0 triples intentados (su ritmo 4.4 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede -13% de triples por minuto a pívots (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ❌ Altura: mide 7'0", 2.0 pulgadas más que los pívots del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.0 triples intentados (su ritmo 4.4 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 25.6 | 26.3 | 27.3 | 26.0 |
| Triples anotados | 1.4 | 1.1 | 1.2 | 1.1 | 1.0 |
| Triples intentados | 4.2 | 3.2 | 3.4 | 3.2 | 2.5 |
| % triples | 33.3% | 34.4% | 34.8% | 33.6% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +8%, vs defensa débil -3%; rebotes: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +4%; asistencias: vs defensa fuerte +8%, vs defensa media -20%, vs defensa débil +5%; triples: vs defensa fuerte -16%, vs defensa media +4%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 76% | 67% | 68% |
| pintura | 30% | 38% | 45% | 47% |
| triple frontal | 25% | 36% | 35% | 36% |
| media distancia | 7% | 36% | 41% | 39% |
| triple de esquina | 7% | 33% | 38% | 41% |

#### Trae Young (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **33.2** (± 3.0); 40 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Trae Young: menos de 1.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.2 robos?** (línea 1.5; 33.2 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 2, 3, 2, 3)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 2 de 5, con 1.4 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 11%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.1 esta temporada (28 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.2% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +5% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: falla en partidos normales (9 de 28 esta temporada).
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 12.2% de las pérdidas del rival en pista × 14.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 32.9 | 34.0 | 23.7 | 7.0 |
| Robos | 0.6 | 0.9 | 1.1 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 5.7% | 10.6% | 12.3% | 11.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +39%, vs defensa débil +4%; rebotes: vs defensa fuerte -9%, vs defensa media +12%, vs defensa débil -4%; asistencias: vs defensa fuerte -1%, vs defensa media -11%, vs defensa débil +15%; triples: vs defensa fuerte -2%, vs defensa media +8%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 46% | 36% | 35% | 36% |
| pintura | 25% | 45% | 45% | 47% |
| media distancia | 15% | 40% | 41% | 39% |
| bajo el aro | 9% | 63% | 67% | 68% |
| triple de esquina | 5% | 37% | 38% | 41% |

## Houston Rockets @ Toronto Raptors

Diferencia esperada: Houston Rockets por 8.5.

Parte de lesiones: Steven Adams (Out); Jakob Poeltl (Day-To-Day); Jamison Battle (Day-To-Day); Jamal Shead (Day-To-Day); Scottie Barnes (Out); Kawhi Leonard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| TOR | Ja'Kobe Walter | 14.5 | 9.9 | -2% | 4.7 | +0.5" |
| TOR | RJ Barrett | 20.6 | 19.4 | -3% | 6.0 | -4.0" |
| TOR | Immanuel Quickley | 19.7 | 16.2 | -2% | 3.4 | -1.5" |
| HOU | Alperen Sengun | 19.7 | 22.4 | -2% | 8.5 | -1.0" |
| HOU | Kevin Durant | 19.6 | 21.2 | -4% | 4.9 | +3.5" |
| HOU | Amen Thompson | 15.8 | 18.4 | +1% | 6.4 | +4.5" |
| HOU | Jabari Smith Jr. | 13.5 | 15.2 | -4% | 6.1 | +3.5" |
| TOR | Jakob Poeltl | 11.9 | 13.4 | -3% | 7.7 | +1.2" |
| HOU | Fred VanVleet | 11.7 | 10.6 | +1% | 2.5 | -2.5" |
| TOR | Jamison Battle | 12.3 | 10.9 | -3% | 4.1 | -3.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Amen Thompson: menos de 1.5 robos** | **74%** | 80% | 64% | 0.9 ± 1.0 | 8/10 | 23/27 | 2, 0, 2 | 1.44 (69%) |
| **Allen Graves: menos de 1.5 asistencias** | **71%** | 74% | 66% | 1.0 ± 1.2 | 9/10 | 23/27 | 0 | 1.42 (70%) |
| **Fred VanVleet: menos de 1.5 robos** | **66%** | 66% | 66% | 1.3 ± 1.4 | 6/10 | 15/23 | - | 1.41 (71%) |
| **Tari Eason: más de 0.5 triples** ⚠️ suplente | **66%** | 68% | 63% | 1.2 ± 1.1 | 7/10 | 18/28 | 0, 0, 2 | 1.49 (67%) |
| **Marcus Smart: menos de 1.5 triples** ⚠️ suplente | **65%** | 66% | 64% | 1.3 ± 1.4 | 7/10 | 15/22 | 0, 2 | 1.46 (68%) |
| **Reed Sheppard: más de 0.5 robos** ⚠️ suplente | **64%** | 65% | 63% | 1.1 ± 1.0 | 7/10 | 18/25 | 2, 0, 0 | 1.50 (66%) |
| **Jakob Poeltl: más de 0.5 robos** | **64%** | 67% | 61% | 1.0 ± 1.0 | 8/10 | 18/25 | 0 | 1.56 (64%) |
| **Allen Graves: menos de 1.5 triples** | **64%** | 65% | 62% | 1.2 ± 1.2 | 7/10 | 21/27 | 2 | 1.51 (66%) |

### Fichas de los jugadores destacados

#### Amen Thompson (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **32.1** (± 6.9); 110 partidos en la base.
- Su prop más probable hoy: **Amen Thompson: menos de 1.5 robos** (74%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 0.9 robos?** (línea 1.5; 32.1 minutos esperados)

En corto:

- La pasó en 23 de 27 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 14 de 20, con 1.1 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 8%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- El rival no tiene a Scottie Barnes (1.2 robos por partido)
- Minutos: 32 esperados (titular, ±7)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 32.1 esperados (titular, ±6.9).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (27 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 12.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -7% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: minutos inestables.
- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): roba el 10.7% de las pérdidas del rival en pista × 12.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 32.8 | 32.6 | 38.0 | 38.3 |
| Robos | 0.6 | 0.7 | 0.9 | 1.6 | 1.3 |
| % de las pérdidas del rival que roba | 5.9% | 7.6% | 9.6% | 15.0% | 13.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media +11%, vs defensa débil -0%; rebotes: vs defensa fuerte -3%, vs defensa media -3%, vs defensa débil +6%; asistencias: vs defensa fuerte -1%, vs defensa media +1%, vs defensa débil +0%; triples: vs defensa fuerte -4%, vs defensa media +9%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 49% | 74% | 67% | 68% |
| pintura | 32% | 42% | 45% | 44% |
| media distancia | 8% | 31% | 41% | 40% |
| triple de esquina | 7% | 31% | 38% | 38% |
| triple frontal | 4% | 34% | 35% | 35% |

#### Allen Graves (aleros/ala-pívots) vs Houston Rockets

- Minutos esperados: **25.9** (± 7.7); 27 partidos en la base.
- sin Scottie Barnes, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +9%, asistencias -0%)
- sin Scottie Barnes (7 partidos): 22.1 min vs 18.9 con él
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Allen Graves: menos de 1.5 asistencias** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra aleros/ala-pívots en asistencias: -8% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.0 asistencias?** (línea 1.5; 25.9 minutos esperados)

En corto:

- La pasó en 23 de 27 esta temporada; los fallos, en partidos raros (5 faltas, jugó 16 min, jugó 7 min, paliza de 23)
- Con 22+ minutos (hoy se esperan 26): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 10 (últimos 40 partidos)
- El rival es #26 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 0.7 por partido si sus compañeros metieran lo normal (tiene 0.7; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.7%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Scottie Barnes: más tiros y balón para él
- Minutos: 26 esperados (titular, ±8)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 25.9 esperados (titular, ±7.7).
- ✅ Forma: 0.4 en sus últimos 5, 0.7 esta temporada (27 partidos) (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 5.5% de las canastas de sus compañeros en pista × 18.3 canastas de compañeros esperadas (su equipo 40.4 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -8% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +9%, asistencias -0%).
- ⚠️ sin Scottie Barnes (7 partidos): 22.1 min vs 18.9 con él.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, sin Scottie Barnes: más tiros para él.
- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): asiste el 5.5% de las canastas de sus compañeros en pista × 18.3 canastas de compañeros esperadas (su equipo 40.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.6 | 24.5 | 19.7 | - | 29.0 |
| Asistencias | 0.4 | 0.7 | 0.7 | - | 0.0 |
| % de las canastas de compañeros que asiste | 2.7% | 3.7% | 4.8% | - | 0.0% |
| Pérdidas por jugada | 0.0% | 6.3% | 4.8% | - | 10.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +16%, vs defensa media +10%, vs defensa débil -28%; rebotes: vs defensa fuerte +4%, vs defensa media +2%, vs defensa débil -7%; asistencias: vs defensa fuerte +42%, vs defensa media +3%, vs defensa débil -38%; triples: vs defensa fuerte +30%, vs defensa media -49%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 30% | 61% | 67% | 67% |
| triple frontal | 27% | 31% | 35% | 34% |
| triple de esquina | 23% | 39% | 38% | 38% |
| pintura | 16% | 46% | 45% | 46% |
| media distancia | 4% | 40% | 41% | 40% |

#### Fred VanVleet (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **28.2** (± 3.9); 23 partidos en la base.
- Su prop más probable hoy: **Fred VanVleet: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 1.3 robos?** (línea 1.5; 28.2 minutos esperados)

En corto:

- La pasó en 15 de 23 esta temporada (falló con 5, 2, 5, 2)
- Con 24+ minutos (hoy se esperan 28): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 8 de 9, con 0.9 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.4 balones por partido con él en pista y robó el 26%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- El rival no tiene a Scottie Barnes (1.2 robos por partido)
- Minutos: 28 esperados (titular, ±4)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 28.2 esperados (titular, ±3.9).
- ❌ Forma: 2.8 en sus últimos 5, 1.5 esta temporada (23 partidos) (línea 1.5).
- ➖ Cómo produce robos: roba el 18.2% de las pérdidas del rival en pista × 12.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -7% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 18.2% de las pérdidas del rival en pista × 12.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.6 | 29.1 | 29.5 | - | - |
| Robos | 2.8 | 1.9 | 1.5 | - | - |
| % de las pérdidas del rival que roba | 31.1% | 25.7% | 17.8% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -0%, vs defensa débil -1%; rebotes: vs defensa fuerte -9%, vs defensa media -39%, vs defensa débil +22%; asistencias: vs defensa fuerte -2%, vs defensa media -7%, vs defensa débil +9%; triples: vs defensa fuerte +5%, vs defensa media -2%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 60% | 37% | 35% | 35% |
| media distancia | 16% | 47% | 41% | 40% |
| pintura | 12% | 51% | 45% | 44% |
| triple de esquina | 6% | 35% | 38% | 38% |
| bajo el aro | 5% | 58% | 67% | 68% |

#### Tari Eason (aleros/ala-pívots) vs Toronto Raptors

- Minutos esperados: **24.4** (± 6.1); 92 partidos en la base.
- Su prop más probable hoy: **Tari Eason: más de 0.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra aleros/ala-pívots en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 triples?** (línea 0.5; 24.4 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 7 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 8 de 15, con 1.0 de media (últimos 60 partidos)
- El rival es #29 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -12% frente a la media)
- Su zona principal es triple de esquina (23% de sus tiros, 40% de acierto); el rival es #14 de 30 en acierto que deja ahí (38%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 36% (48% de acierto), penetración 28% (61% de acierto), corte 15% (94% de acierto); en recibe y tira el rival es #7 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.2 triples intentados esperados al 36%
- El rival no tiene a Scottie Barnes (0.9 triples por partido)
- Minutos: 24 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 24.4 esperados (suplente, ±6.1).
- ✅ Forma: 1.8 en sus últimos 5, 1.2 esta temporada (28 partidos), 1.5 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 5.1 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.
- ❌ Defensa: el rival concede -12% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Scottie Barnes (titular); +1.7% en esta estadística.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.2 triples intentados (su ritmo 5.1 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 22.6 | 24.0 | 26.5 | 26.7 |
| Triples anotados | 1.8 | 1.4 | 1.2 | 1.6 | 0.7 |
| Triples intentados | 3.4 | 2.7 | 3.2 | 4.5 | 2.3 |
| % triples | 52.9% | 51.9% | 36.3% | 35.8% | 28.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -5%, vs defensa débil +18%; rebotes: vs defensa fuerte -6%, vs defensa media +2%, vs defensa débil +5%; asistencias: vs defensa fuerte -0%, vs defensa media +2%, vs defensa débil -1%; triples: vs defensa fuerte +7%, vs defensa media -19%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 68% | 67% | 68% |
| triple de esquina | 23% | 40% | 38% | 38% |
| triple frontal | 19% | 31% | 35% | 35% |
| pintura | 18% | 34% | 45% | 44% |
| media distancia | 6% | 35% | 41% | 40% |

#### Marcus Smart (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **23.7** (± 4.6); 92 partidos en la base.
- Su prop más probable hoy: **Marcus Smart: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.3 triples?** (línea 1.5; 23.7 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 4, 2, 2, 2)
- Con 20+ minutos (hoy se esperan 24): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 7 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 20+ minutos: 15 de 26, con 1.6 de media (últimos 60 partidos)
- El rival es #17 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (44% de sus tiros, 30% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 53% (28% de acierto), creado 22% (24% de acierto), penetración 17% (56% de acierto); en recibe y tira el rival es #7 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.0 triples intentados esperados al 33%
- El rival no tiene a Scottie Barnes (0.9 triples por partido)
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (1 factores a favor, 3 en contra):

- ❌ Minutos: 23.7 esperados (suplente, ±4.6).
- ❌ Forma: 1.6 en sus últimos 5, 1.3 esta temporada (22 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.0 triples intentados (su ritmo 6.5 por 36'; el rival concede -1% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ❌ Bajas del rival: sin Scottie Barnes (titular); +1.7% en esta estadística.

- ⚠️ Alertas: suplente.
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): 4.0 triples intentados (su ritmo 6.5 por 36'; el rival concede -1% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.4 | 23.4 | 22.4 | 29.6 | 26.5 |
| Triples anotados | 1.6 | 1.0 | 1.3 | 1.6 | 1.0 |
| Triples intentados | 5.4 | 4.2 | 4.2 | 4.8 | 2.5 |
| % triples | 29.6% | 23.8% | 30.1% | 33.3% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -4%, vs defensa débil -0%; rebotes: vs defensa fuerte -4%, vs defensa media -7%, vs defensa débil +13%; asistencias: vs defensa fuerte -2%, vs defensa media -8%, vs defensa débil +13%; triples: vs defensa fuerte +2%, vs defensa media -6%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 30% | 35% | 35% |
| pintura | 20% | 42% | 45% | 44% |
| triple de esquina | 17% | 38% | 38% | 38% |
| bajo el aro | 12% | 66% | 67% | 68% |
| media distancia | 6% | 40% | 41% | 40% |

## Phoenix Suns @ Memphis Grizzlies

Diferencia esperada: Memphis Grizzlies por 5.5.

Parte de lesiones: Dillon Brooks (Day-To-Day); Luke Kennard (Out); Ty Jerome (Out); Collin Gillespie (Out); Quinten Post (Out); Lawson Lovering (Day-To-Day); Mark Williams (Out); Cameron Boozer (Out); Koa Peat (Out); Karim Lopez (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHX | Devin Booker | 25.5 | 27.7 | +2% | 3.3 | +2.1" |
| MEM | Cam Spencer | 16.8 | 17.4 | +1% | 4.0 | -0.5" |
| MEM | Cedric Coward | 17.6 | 20.7 | -3% | 7.4 | -2.9" |
| PHX | Miles Bridges | 14.7 | 16.5 | -0% | 6.6 | -0.1" |
| PHX | Khaman Maluach | 13.5 | 8.4 | +1% | 10.1 | +2.4" |
| MEM | Kris Murray | 6.7 | 6.4 | -3% | 4.0 | +0.1" |
| PHX | Dillon Brooks | 16.4 | 21.3 | -0% | 3.0 | -0.1" |
| PHX | Jordan Goodwin | 8.0 | 6.2 | +2% | 5.5 | +0.1" |
| MEM | Jaylen Wells | 9.6 | 7.9 | -3% | 3.2 | -0.9" |
| MEM | Zach Edey | 10.5 | 8.6 | +2% | 7.7 | +1.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Khaman Maluach: menos de 0.5 triples** | **81%** | 80% | 83% | 0.2 ± 0.5 | 10/10 | 25/27 | 0, 0 | 1.12 (89%) |
| **Dejounte Murray: menos de 1.5 triples** ⚠️ suplente | **71%** | 75% | 65% | 0.9 ± 1.0 | 9/10 | 12/14 | - | 1.45 (69%) |
| **Khaman Maluach: más de 17.5 pts+reb+ast** | **65%** | 74% | 52% | 24.6 ± 7.1 | 5/10 | 11/27 | 17, 2 | 1.83 (55%) |
| **Dejounte Murray: menos de 19.5 pts+ast** ⚠️ suplente | **64%** | 73% | 52% | 15.0 ± 7.2 | 9/10 | 10/14 | - | 1.81 (55%) |
| **Zach Edey: más de 0.5 tapones** | **64%** | 62% | 66% | 1.1 ± 1.1 | 5/10 | 14/23 | - | 1.44 (69%) |
| **Cam Spencer: menos de 7.5 asistencias** | **64%** | 70% | 53% | 6.2 ± 2.7 | 8/10 | 21/29 | 5, 5, 6 | 1.75 (57%) |
| **Zach Edey: más de 0.5 asistencias** | **63%** | 62% | 65% | 1.0 ± 1.0 | 6/10 | 14/23 | - | 1.42 (70%) |
| **Devin Booker: más de 0.5 robos** | **62%** | 62% | 61% | 1.0 ± 1.0 | 5/10 | 16/27 | 0, 2, 1 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### Khaman Maluach (pívots) vs Memphis Grizzlies

- Minutos esperados: **28.1** (± 5.1); 76 partidos en la base.
- sin Collin Gillespie (3 partidos): 27.0 min vs 12.4 con él; pts +19%/min, reb +8%/min, ast -16%/min
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Khaman Maluach: menos de 0.5 triples** (81%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Memphis Grizzlies contra pívots en triples: -4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 0.2 triples?** (línea 0.5; 28.1 minutos esperados)

En corto:

- La pasó en 25 de 27 esta temporada (falló con 1, 1)
- Con 24+ minutos (hoy se esperan 28): 5 de 5 en sus últimos 15
- Hoy juega más que de costumbre (28 min frente a 22): con 24+ minutos, esta temporada y la pasada, la pasó 7 de 9 (78%)
- Contra las ~10 mejores defensas en triples a pívots: 18 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 2 de 4, con 0.8 de media (últimos 60 partidos)
- El rival es #19 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Su zona principal es triple frontal (7% de sus tiros, 29% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): palmeo 32% (50% de acierto), corte 23% (88% de acierto), aro 20% (80% de acierto); en palmeo el rival es #16 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.16 de media)
- Oportunidades: 0.9 triples intentados esperados al 32%
- Minutos: 28 esperados (titular, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 28.1 esperados (titular, ±5.1).
- ✅ Forma: 0.0 en sus últimos 5, 0.1 esta temporada (27 partidos), 0.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.9 triples intentados (su ritmo 0.9 por 36'; el rival concede +1% de triples en su reparto) × 32% esperado.
- ✅ Defensa: el rival concede -7% de triples por minuto a pívots (defensa media); ajuste aplicado -4%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 7'2", 2.4 pulgadas más que los pívots del rival (+0.8% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ sin Collin Gillespie (3 partidos): 27.0 min vs 12.4 con él; pts +19%/min, reb +8%/min, ast -16%/min.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.2** (por componentes 0.3 · por tasa por minuto y defensa rival 0.2): 0.9 triples intentados (su ritmo 0.9 por 36'; el rival concede +1% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.6 | 22.3 | 20.1 | 9.0 | 8.5 |
| Triples anotados | 0.0 | 0.0 | 0.1 | 0.1 | 0.0 |
| Triples intentados | 0.2 | 0.2 | 0.3 | 0.4 | 0.5 |
| % triples | 0.0% | 0.0% | 22.2% | 22.7% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +7%, vs defensa débil -2%; rebotes: vs defensa fuerte -2%, vs defensa media +16%, vs defensa débil -8%; asistencias: vs defensa fuerte -33%, vs defensa media +27%, vs defensa débil +11%; triples: vs defensa fuerte -100%, vs defensa media +45%, vs defensa débil +135%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 61% | 73% | 67% | 68% |
| pintura | 26% | 45% | 45% | 45% |
| triple frontal | 7% | 29% | 35% | 34% |
| triple de esquina | 4% | 36% | 38% | 39% |
| media distancia | 2% | 42% | 41% | 42% |

#### Dejounte Murray (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **24.2** (± 5.9); 28 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (2 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dejounte Murray: menos de 1.5 triples** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 0.9 triples?** (línea 1.5; 24.2 minutos esperados)

En corto:

- La pasó en 12 de 14 esta temporada (falló con 2, 2)
- Con 20+ minutos (hoy se esperan 24): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 7 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 6 de 8, con 1.1 de media (últimos 60 partidos)
- El rival es #8 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 34% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 41% (52% de acierto), creado 32% (30% de acierto), recibe y tira 18% (36% de acierto); en penetración el rival es #22 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.0 triples intentados esperados al 33%
- Minutos: 24 esperados (suplente, ±6)

Razonamiento (2 factores a favor, 1 en contra):

- ❌ Minutos: 24.2 esperados (suplente, ±5.9).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (14 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.0 triples intentados (su ritmo 4.4 por 36'; el rival concede +1% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede +5% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Collin Gillespie: muestra insuficiente (2 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): 3.0 triples intentados (su ritmo 4.4 por 36'; el rival concede +1% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.6 | 26.2 | 27.9 | 27.9 | - |
| Triples anotados | 0.8 | 0.9 | 0.9 | 1.4 | - |
| Triples intentados | 2.0 | 2.2 | 2.6 | 4.4 | - |
| % triples | 40.0% | 40.9% | 32.4% | 30.6% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +5%, vs defensa media -15%, vs defensa débil +8%; rebotes: vs defensa fuerte +6%, vs defensa media -13%, vs defensa débil -1%; asistencias: vs defensa fuerte -2%, vs defensa media +5%, vs defensa débil -3%; triples: vs defensa fuerte -41%, vs defensa media +29%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 28% | 64% | 67% | 68% |
| pintura | 27% | 40% | 45% | 45% |
| triple frontal | 20% | 34% | 35% | 34% |
| media distancia | 16% | 44% | 41% | 42% |
| triple de esquina | 9% | 34% | 38% | 39% |

#### Zach Edey (pívots) vs Phoenix Suns

- Minutos esperados: **21.5** (± 4.4); 34 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -4%, asistencias +2%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Zach Edey: más de 0.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra pívots en tapones: +2% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.1 tapones?** (línea 0.5; 21.5 minutos esperados)

En corto:

- La pasó en 14 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 18+ minutos (hoy se esperan 22): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 6 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 18+ minutos: 7 de 7, con 2.1 de media (últimos 60 partidos)
- El rival es #14 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de tapón (últimos 10): 17.1 tiros de 2 del rival por partido con él en pista; taponó el 4.1%
- El rival es #18 de 30 en tiros de 2 por partido (#1 = el que más; 50.5)
- El 40% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #29 de 30
- El rival no tiene a Collin Gillespie (0.1 tapones por partido)
- Minutos: 22 esperados (titular, ±4)

Razonamiento (1 factores a favor, 1 en contra):

- ✅ Minutos: 21.5 esperados (titular, ±4.4).
- ❌ Forma: 0.4 en sus últimos 5, 0.9 esta temporada (23 partidos), 1.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.5% de los tiros de 2 del rival en pista × 50.5 tiros de 2 esperados del rival.
- ➖ Defensa: el rival concede +2% de tapones por minuto a pívots (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -4%, asistencias +2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): tapona el 4.5% de los tiros de 2 del rival en pista × 50.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 20.1 | 20.6 | 25.8 | - |
| Tapones | 0.4 | 0.7 | 0.9 | 1.9 | - |
| % de los tiros de 2 del rival que tapona | 2.1% | 4.1% | 4.4% | 7.5% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media -17%, vs defensa débil +23%; rebotes: vs defensa fuerte +6%, vs defensa media +1%, vs defensa débil -6%; asistencias: vs defensa fuerte -47%, vs defensa media +19%, vs defensa débil +8%; triples: vs defensa fuerte +121%, vs defensa media -100%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 54% | 71% | 67% | 68% |
| pintura | 41% | 47% | 45% | 45% |
| triple frontal | 3% | 38% | 35% | 35% |
| media distancia | 2% | 37% | 41% | 41% |
| triple de esquina | 0% | 38% | 38% | 37% |

#### Cam Spencer (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **30.6** (± 3.5); 98 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -0%, asistencias +0%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cam Spencer: menos de 7.5 asistencias** (64%). Con 80% de probabilidad: más de 3.5 / menos de 8.5.
- Defensa de Phoenix Suns contra bases/escoltas en asistencias: -7% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 6.2 asistencias?** (línea 7.5; 30.6 minutos esperados)

En corto:

- La pasó en 21 de 29 esta temporada (falló con 11, 8, 11, 9)
- Con 27+ minutos (hoy se esperan 31): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 12 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 9 de 11, con 6.5 de media (últimos 60 partidos)
- El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Asistencias esperadas: 6.3 por partido si sus compañeros metieran lo normal (tiene 6.3; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.2%
- Oportunidades: asiste el 29% de las canastas de sus compañeros con él en pista
- El rival no tiene a Collin Gillespie (4.0 asistencias por partido)
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 30.6 esperados (titular, ±3.5).
- ✅ Forma: 6.8 en sus últimos 5, 5.9 esta temporada (29 partidos), 6.1 la temporada pasada (línea 7.5).
- ➖ Cómo produce asistencias: asiste el 29.1% de las canastas de sus compañeros en pista × 20.4 canastas de compañeros esperadas (su equipo 40.5 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -7% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 5, 6 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Collin Gillespie (titular); +1.5% en esta estadística.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -0%, asistencias +0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Cameron Boozer: más tiros para él.
- Asistencias **6.2** (por componentes 5.9 · por tasa por minuto y defensa rival 6.1): asiste el 29.1% de las canastas de sus compañeros en pista × 20.4 canastas de compañeros esperadas (su equipo 40.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 30.1 | 25.4 | 24.3 | 21.3 |
| Asistencias | 6.8 | 6.3 | 5.9 | 5.7 | 5.3 |
| % de las canastas de compañeros que asiste | 29.4% | 30.3% | 30.4% | 30.0% | 33.5% |
| Pérdidas por jugada | 15.8% | 14.9% | 15.2% | 13.2% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -11%, vs defensa débil +16%; rebotes: vs defensa fuerte -6%, vs defensa media -12%, vs defensa débil +16%; asistencias: vs defensa fuerte -6%, vs defensa media -10%, vs defensa débil +15%; triples: vs defensa fuerte -23%, vs defensa media +1%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 45% | 35% | 35% |
| pintura | 24% | 51% | 45% | 45% |
| media distancia | 15% | 48% | 41% | 41% |
| bajo el aro | 7% | 65% | 67% | 68% |
| triple de esquina | 5% | 46% | 38% | 37% |

#### Devin Booker (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **35.7** (± 3.0); 97 partidos en la base.
- sin Collin Gillespie: muestra insuficiente (2 partidos sin él)
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Devin Booker: más de 0.5 robos** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: -8%.

**¿Por qué 1.0 robos?** (línea 0.5; 35.7 minutos esperados)

En corto:

- La pasó en 16 de 27 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 8 de 15, con 0.7 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 8%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 35.7 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (27 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.6% de las pérdidas del rival en pista × 16.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 1 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Collin Gillespie: muestra insuficiente (2 partidos sin él).
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 0.9): roba el 9.6% de las pérdidas del rival en pista × 16.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.0 | 35.9 | 35.0 | 33.0 | 31.0 |
| Robos | 0.8 | 0.7 | 1.0 | 0.8 | 1.0 |
| % de las pérdidas del rival que roba | 8.5% | 8.0% | 10.0% | 7.1% | 9.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +2%; rebotes: vs defensa fuerte -10%, vs defensa media -2%, vs defensa débil +16%; asistencias: vs defensa fuerte -10%, vs defensa media +4%, vs defensa débil +8%; triples: vs defensa fuerte -0%, vs defensa media -14%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 34% | 35% | 34% |
| media distancia | 28% | 48% | 41% | 42% |
| pintura | 26% | 46% | 45% | 45% |
| bajo el aro | 14% | 67% | 67% | 68% |
| triple de esquina | 2% | 34% | 38% | 39% |

## Utah Jazz @ Cleveland Cavaliers

Diferencia esperada: Cleveland Cavaliers por 7.5.

Parte de lesiones: Josh Green (Out); Darryn Peterson (Out); Nae'Qwan Tomlin (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| CLE | Donovan Mitchell | 28.0 | 26.2 | +7% | 4.7 | -3.5" |
| CLE | James Harden | 22.2 | 19.9 | +7% | 4.9 | -0.5" |
| UTAH | Keyonte George | 19.5 | 20.5 | -0% | 3.4 | -0.4" |
| CLE | Evan Mobley | 16.7 | 14.4 | +2% | 8.2 | -0.5" |
| UTAH | Ace Bailey | 14.5 | 15.9 | -0% | 4.9 | +4.6" |
| CLE | Jarrett Allen | 13.9 | 12.8 | +3% | 8.7 | -2.5" |
| UTAH | Lauri Markkanen | 18.3 | 15.8 | +2% | 5.7 | +5.0" |
| CLE | Sam Merrill | 10.9 | 8.7 | +7% | 3.1 | -1.5" |
| UTAH | Brice Sensabaugh | 15.4 | 16.0 | +3% | 4.2 | -2.0" |
| UTAH | Svi Mykhailiuk | 9.2 | 11.9 | +0% | 2.5 | +2.6" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Donovan Mitchell | **más de 31.5 pts+reb+ast** | **78%** | 1.29 | 38.2 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jarrett Allen: más de 0.5 tapones** | **68%** | 73% | 61% | 1.3 ± 1.2 | 8/10 | 20/25 | 0 | 1.54 (65%) |
| **Evan Mobley: menos de 2.5 robos+tapones** | **68%** | 72% | 62% | 1.9 ± 1.5 | 8/10 | 13/17 | 4, 5 | 1.50 (67%) |
| **Evan Mobley: menos de 1.5 tapones** | **66%** | 67% | 65% | 1.2 ± 1.1 | 9/10 | 13/17 | 3, 3 | 1.41 (71%) |
| **Jusuf Nurkic: más de 0.5 robos** | **66%** | 74% | 58% | 1.3 ± 1.1 | 9/10 | 9/10 | 3 | 1.64 (61%) |
| **Jaren Jackson Jr.: más de 0.5 triples** ⚠️ suplente | **65%** | 69% | 62% | 1.1 ± 1.2 | 9/10 | 6/7 | 2 | 1.51 (66%) |
| **Brice Sensabaugh: más de 1.5 triples** ⚠️ suplente | **65%** | 68% | 59% | 2.6 ± 1.8 | 8/10 | 16/29 | 3, 1 | 1.57 (64%) |
| **Meleek Thomas: más de 10.5 pts+reb** ⚠️ suplente | **64%** | 74% | 51% | 13.8 ± 4.3 | 6/10 | 18/23 | - | 1.85 (54%) |
| **Peyton Watson: más de 14.5 pts+reb+ast** ⚠️ suplente | **63%** | 69% | 52% | 19.0 ± 6.8 | 6/10 | 16/24 | 9, 16, 25 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Jarrett Allen (pívots) vs Utah Jazz

- Minutos esperados: **28.8** (± 3.0); 94 partidos en la base.
- Su prop más probable hoy: **Jarrett Allen: más de 0.5 tapones** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra pívots en tapones: +10% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 tapones?** (línea 0.5; 28.8 minutos esperados)

En corto:

- La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 12 de 15, con 1.6 de media (últimos 60 partidos)
- El rival es #6 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de tapón (últimos 10): 29.0 tiros de 2 del rival por partido con él en pista; taponó el 3.8%
- El rival es #14 de 30 en tiros de 2 por partido (#1 = el que más; 51.7)
- El 48% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #11 de 30
- El rival no tiene a Darryn Peterson (1.1 tapones por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 28.8 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (25 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.0% de los tiros de 2 del rival en pista × 51.6 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +10% de tapones por minuto a pívots (defensa débil); ajuste aplicado +10%.
- ❌ Altura: mide 6'9", 2.5 pulgadas menos que los pívots del rival (-1.9% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Tapones **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): tapona el 4.0% de los tiros de 2 del rival en pista × 51.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 29.7 | 28.0 | 27.4 | 32.0 |
| Tapones | 0.8 | 1.1 | 1.2 | 1.1 | 0.0 |
| % de los tiros de 2 del rival que tapona | 3.1% | 3.8% | 4.1% | 3.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +12%, vs defensa débil +14%; rebotes: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +8%; asistencias: vs defensa fuerte -19%, vs defensa media +9%, vs defensa débil +25%; triples: vs defensa fuerte +41%, vs defensa media -23%, vs defensa débil -21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 75% | 67% | 71% |
| pintura | 33% | 47% | 45% | 48% |
| media distancia | 6% | 44% | 41% | 42% |
| triple frontal | 2% | 39% | 35% | 37% |
| triple de esquina | 1% | 34% | 38% | 36% |

#### Evan Mobley (pívots) vs Utah Jazz

- Minutos esperados: **31.8** (± 3.9); 95 partidos en la base.
- Su prop más probable hoy: **Evan Mobley: menos de 2.5 robos+tapones** (68%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Utah Jazz contra pívots en robos+tapones: +7% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.9 robos+tapones?** (línea 2.5; 31.8 minutos esperados)

En corto:

- La pasó en 13 de 17 esta temporada (falló con 3, 3, 3, 5)
- Con 28+ minutos (hoy se esperan 32): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 15 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 7 de 10, con 2.2 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 6%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (2.4 robos+tapones por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.8 esperados (titular, ±3.9).
- ✅ Forma: 1.0 en sus últimos 5, 1.5 esta temporada (17 partidos), 2.5 la temporada pasada (línea 2.5).
- ➖ Cómo produce robos: roba el 7.1% de las pérdidas del rival en pista × 15.3 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 3.4% de los tiros de 2 del rival en pista × 51.6 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +1% de robos por minuto a pívots (defensa media); ajuste aplicado +7%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 4, 5 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **0.6** (por componentes 0.7 · por tasa por minuto y defensa rival 0.6): roba el 7.1% de las pérdidas del rival en pista × 15.3 pérdidas esperadas del rival.
- Tapones **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): tapona el 3.4% de los tiros de 2 del rival en pista × 51.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 31.5 | 32.1 | 32.5 | 32.0 |
| Robos | 0.4 | 0.5 | 0.5 | 0.7 | 1.5 |
| % de las pérdidas del rival que roba | 4.4% | 6.2% | 6.5% | 8.1% | 13.6% |
| Tapones | 0.6 | 0.9 | 1.0 | 1.7 | 3.0 |
| % de los tiros de 2 del rival que tapona | 2.0% | 2.9% | 2.9% | 4.9% | 9.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +19%; rebotes: vs defensa fuerte -5%, vs defensa media -5%, vs defensa débil +16%; asistencias: vs defensa fuerte -8%, vs defensa media +7%, vs defensa débil +8%; triples: vs defensa fuerte -16%, vs defensa media -0%, vs defensa débil +25%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 75% | 67% | 71% |
| pintura | 26% | 43% | 45% | 48% |
| triple frontal | 23% | 35% | 35% | 37% |
| triple de esquina | 5% | 40% | 38% | 36% |
| media distancia | 4% | 45% | 41% | 42% |

#### Jusuf Nurkic (pívots) vs Cleveland Cavaliers

- Minutos esperados: **22.6** (± 3.0); 49 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Jusuf Nurkic: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra pívots en robos: +13% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.3 robos?** (línea 0.5; 22.6 minutos esperados)

En corto:

- La pasó en 9 de 10 esta temporada; los fallos, en partidos raros (5 faltas)
- Con 19+ minutos (hoy se esperan 23): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 10 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 19+ minutos: 14 de 17, con 1.7 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +13% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.2 balones por partido con él en pista y robó el 21%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 23 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 22.6 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (10 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 18.3% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +13% de robos por minuto a pívots (defensa débil); ajuste aplicado +13%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (2 partidos sin él).

- Robos **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 18.3% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.2 | 21.6 | 21.6 | 26.9 | 30.0 |
| Robos | 1.8 | 1.3 | 1.3 | 1.3 | 3.0 |
| % de las pérdidas del rival que roba | 28.1% | 21.0% | 21.0% | 19.6% | 37.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +13%, vs defensa débil -7%; rebotes: vs defensa fuerte -0%, vs defensa media -5%, vs defensa débil +6%; asistencias: vs defensa fuerte -21%, vs defensa media +26%, vs defensa débil +5%; triples: vs defensa fuerte -38%, vs defensa media -18%, vs defensa débil +47%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 39% | 51% | 45% | 44% |
| bajo el aro | 36% | 64% | 67% | 65% |
| triple frontal | 21% | 37% | 35% | 36% |
| media distancia | 3% | 39% | 41% | 41% |
| triple de esquina | 1% | 38% | 38% | 40% |

#### Jaren Jackson Jr. (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **19.7** (± 7.4); 52 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Jaren Jackson Jr.: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en triples: +5% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.1 triples?** (línea 0.5; 19.7 minutos esperados)

En corto:

- La pasó en 6 de 7 esta temporada; los fallos, en partidos raros (jugó 10 min)
- Con 16+ minutos (hoy se esperan 20): 14 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 16+ minutos: 13 de 14, con 1.6 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (24% de sus tiros, 35% de acierto); el rival es #4 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): penetración 51% (55% de acierto), recibe y tira 29% (34% de acierto), poste 8% (39% de acierto); en penetración el rival es #19 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.0 triples intentados esperados al 38%
- Minutos: 20 esperados (suplente, ±7)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 19.7 esperados (suplente, ±7.4).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (7 partidos), 1.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.0 triples intentados (su ritmo 5.3 por 36'; el rival concede +1% de triples en su reparto) × 38% esperado.
- ✅ Defensa: el rival concede +5% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'10", 2.0 pulgadas más que los aleros/ala-pívots del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (2 partidos sin él).

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.0 triples intentados (su ritmo 5.3 por 36'; el rival concede +1% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 18.6 | 22.6 | 22.0 | 30.7 | 33.0 |
| Triples anotados | 0.8 | 1.3 | 1.1 | 1.8 | 2.0 |
| Triples intentados | 2.4 | 3.5 | 2.9 | 5.0 | 8.0 |
| % triples | 33.3% | 37.1% | 40.0% | 36.6% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +1%, vs defensa débil +2%; rebotes: vs defensa fuerte -13%, vs defensa media +2%, vs defensa débil +18%; asistencias: vs defensa fuerte -1%, vs defensa media -15%, vs defensa débil +16%; triples: vs defensa fuerte +2%, vs defensa media +0%, vs defensa débil -4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 44% | 50% | 45% | 44% |
| triple frontal | 24% | 35% | 35% | 36% |
| bajo el aro | 18% | 64% | 67% | 65% |
| triple de esquina | 8% | 40% | 38% | 40% |
| media distancia | 7% | 40% | 41% | 41% |

#### Brice Sensabaugh (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **25.3** (± 4.3); 101 partidos en la base.
- sin Darryn Peterson: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Brice Sensabaugh: más de 1.5 triples** (65%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en triples: +5% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 2.6 triples?** (línea 1.5; 25.3 minutos esperados)

En corto:

- La pasó en 16 de 29 esta temporada (falló con 1, 1, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 12 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 10 de 10, con 4.0 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 36% de acierto); el rival es #4 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 47% (48% de acierto), penetración 24% (63% de acierto), creado 22% (41% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.12 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.9 triples intentados esperados al 40%
- Minutos: 25 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.3 esperados (suplente, ±4.3).
- ✅ Forma: 2.8 en sus últimos 5, 2.1 esta temporada (29 partidos), 2.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 5.9 triples intentados (su ritmo 8.3 por 36'; el rival concede +1% de triples en su reparto) × 40% esperado.
- ✅ Defensa: el rival concede +5% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ❌ Altura: mide 6'6", 2.0 pulgadas menos que los aleros/ala-pívots del rival (-0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Darryn Peterson: muestra insuficiente (2 partidos sin él).

- ⚠️ Alertas: suplente.
- Triples **2.6** (por componentes 2.4 · por tasa por minuto y defensa rival 2.7): 5.9 triples intentados (su ritmo 8.3 por 36'; el rival concede +1% de triples en su reparto) × 40% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 26.4 | 21.0 | 23.9 | 25.0 |
| Triples anotados | 2.8 | 2.7 | 2.1 | 2.2 | 2.0 |
| Triples intentados | 6.4 | 6.5 | 5.0 | 5.9 | 4.5 |
| % triples | 43.8% | 41.5% | 42.1% | 36.4% | 44.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -1%, vs defensa débil +9%; rebotes: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +9%; asistencias: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +1%; triples: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 36% | 35% | 36% |
| pintura | 27% | 50% | 45% | 44% |
| bajo el aro | 12% | 70% | 67% | 65% |
| triple de esquina | 11% | 45% | 38% | 40% |
| media distancia | 10% | 46% | 41% | 41% |

## Sacramento Kings @ Miami Heat

Diferencia esperada: Miami Heat por 13.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: Andrew Wiggins (Day-To-Day); Ben Simmons (Out); Davion Mitchell (Day-To-Day); Keegan Murray (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SAC | Darius Acuff Jr. | 25.8 | 23.7 | +3% | 4.3 | -1.0" |
| SAC | De'Andre Hunter | 15.2 | 14.1 | +1% | 4.8 | -1.8" |
| MIA | Davion Mitchell | 15.7 | 13.7 | +5% | 2.9 | -2.9" |
| MIA | Bam Adebayo | 21.1 | 20.4 | +6% | 9.1 | -2.7" |
| MIA | Giannis Antetokounmpo | 28.6 | 26.0 | +5% | 11.6 | +3.1" |
| SAC | Zach LaVine | 18.6 | 18.4 | +3% | 3.6 | +2.0" |
| SAC | Domantas Sabonis | 13.7 | 14.1 | +0% | 10.9 | +1.2" |
| SAC | Precious Achiuwa | 12.4 | 11.3 | +1% | 7.8 | -0.8" |
| MIA | Pelle Larsson | 12.0 | 10.1 | +5% | 3.1 | +2.1" |
| MIA | Klay Thompson | 15.6 | 14.0 | +4% | 2.3 | +2.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Davion Mitchell: más de 0.5 robos** | **67%** | 69% | 66% | 1.2 ± 1.1 | 7/10 | 17/26 | 0, 0 | 1.42 (71%) |
| **Pelle Larsson: más de 0.5 triples** | **67%** | 69% | 64% | 1.2 ± 1.1 | 6/10 | 17/23 | 3, 0 | 1.44 (69%) |
| **Andrew Wiggins: más de 0.5 robos+tapones** ⚠️ suplente | **67%** | 68% | 65% | 1.2 ± 1.2 | 8/10 | 18/26 | 1, 2, 0 | 1.48 (68%) |
| **Andrew Wiggins: más de 0.5 triples** ⚠️ suplente | **66%** | 68% | 63% | 1.1 ± 1.1 | 8/10 | 20/26 | 2, 3, 1 | 1.47 (68%) |
| **Bam Adebayo: más de 1.5 robos+tapones** | **66%** | 70% | 59% | 2.5 ± 1.6 | 6/10 | 20/27 | 3, 2, 0 | 1.56 (64%) |
| **Giannis Antetokounmpo: menos de 1.5 tapones** | **66%** | 68% | 63% | 1.1 ± 1.1 | 7/10 | 17/25 | 2, 0, 1 | 1.48 (68%) |
| **Ryan Conwell: más de 1.5 triples** ⚠️ suplente | **65%** | 69% | 58% | 2.5 ± 1.6 | 9/10 | 15/25 | 2 | 1.62 (62%) |
| **Bam Adebayo: menos de 1.5 triples** | **64%** | 64% | 65% | 1.1 ± 1.1 | 4/10 | 18/27 | 1, 4, 0 | 1.46 (69%) |

### Fichas de los jugadores destacados

#### Davion Mitchell (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **34.0** (± 4.2); 95 partidos en la base.
- en el parte de lesiones: day-to-day
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Davion Mitchell: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.2 robos?** (línea 0.5; 34.0 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.6 balones por partido con él en pista y robó el 9%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 34 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 34.0 esperados (titular, ±4.2).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (26 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.0% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.0% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 35.5 | 35.5 | 28.9 | 29.5 |
| Robos | 0.8 | 1.0 | 1.2 | 1.0 | 0.0 |
| % de las pérdidas del rival que roba | 8.2% | 9.4% | 10.7% | 12.1% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media +1%, vs defensa débil -5%; rebotes: vs defensa fuerte -14%, vs defensa media +3%, vs defensa débil +21%; asistencias: vs defensa fuerte -0%, vs defensa media +1%, vs defensa débil -2%; triples: vs defensa fuerte -8%, vs defensa media -1%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 39% | 35% | 37% |
| bajo el aro | 29% | 64% | 67% | 71% |
| pintura | 23% | 49% | 45% | 51% |
| triple de esquina | 6% | 43% | 38% | 38% |
| media distancia | 5% | 42% | 41% | 43% |

#### Pelle Larsson (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **26.8** (± 3.5); 92 partidos en la base.
- Su prop más probable hoy: **Pelle Larsson: más de 0.5 triples** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en triples: +5% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.2 triples?** (línea 0.5; 26.8 minutos esperados)

En corto:

- La pasó en 17 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 8 de 14, con 1.1 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 33% de acierto); el rival es #2 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 41% (33% de acierto), penetración 32% (54% de acierto), aro 9% (80% de acierto); en recibe y tira el rival es #23 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.2 triples intentados esperados al 36%
- El rival no tiene a Keegan Murray (1.4 triples por partido)
- Minutos: 27 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 26.8 esperados (titular, ±3.5).
- ✅ Forma: 0.6 en sus últimos 5, 1.2 esta temporada (23 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 4.3 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +6% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ✅ Altura: mide 6'5", 2.1 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 0 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Keegan Murray (titular); +1.7% en esta estadística.

- ⚠️ Alertas: riesgo de paliza.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): 3.2 triples intentados (su ritmo 4.3 por 36'; el rival concede -1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 27.0 | 27.8 | 27.0 | 24.0 |
| Triples anotados | 0.6 | 0.8 | 1.2 | 0.9 | 1.5 |
| Triples intentados | 3.0 | 3.1 | 3.1 | 2.7 | 2.5 |
| % triples | 20.0% | 25.8% | 37.5% | 31.7% | 60.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media -3%, vs defensa débil +3%; rebotes: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +8%; asistencias: vs defensa fuerte -16%, vs defensa media -3%, vs defensa débil +22%; triples: vs defensa fuerte -26%, vs defensa media +18%, vs defensa débil +24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 70% | 67% | 71% |
| triple frontal | 28% | 33% | 35% | 37% |
| pintura | 24% | 44% | 45% | 51% |
| triple de esquina | 10% | 39% | 38% | 38% |
| media distancia | 2% | 33% | 41% | 43% |

#### Andrew Wiggins (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **20.1** (± 3.0); 93 partidos en la base.
- en el parte de lesiones: day-to-day
- partido desigual (favorito por 13.5): los suplentes suelen jugar +4% de minutos si se rompe
- Su prop más probable hoy: **Andrew Wiggins: más de 0.5 robos+tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en robos+tapones: -4% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.2 robos+tapones?** (línea 0.5; 20.1 minutos esperados)

En corto:

- La pasó en 18 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 16+ minutos (hoy se esperan 20): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 12 de 15, con 1.2 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.4 balones por partido con él en pista y robó el 15%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Keegan Murray (1.3 robos+tapones por partido)
- Minutos: 20 esperados (suplente, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 20.1 esperados (suplente, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.4 esta temporada (26 partidos), 2.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.3% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 2.6% de los tiros de 2 del rival en pista × 57.7 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -4%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 13.5): los suplentes suelen jugar +4% de minutos si se rompe.

- ⚠️ Alertas: suplente, en el parte de lesiones.
- Robos **0.6** (por componentes 0.6 · por tasa por minuto y defensa rival 0.6): roba el 10.3% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.
- Tapones **0.6** (por componentes 0.6 · por tasa por minuto y defensa rival 0.6): tapona el 2.6% de los tiros de 2 del rival en pista × 57.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.2 | 20.7 | 24.1 | 30.6 | 29.3 |
| Robos | 1.2 | 1.1 | 0.7 | 1.1 | 0.3 |
| % de las pérdidas del rival que roba | 17.1% | 14.9% | 8.9% | 12.0% | 3.3% |
| Tapones | 0.2 | 0.5 | 0.7 | 1.0 | 0.7 |
| % de los tiros de 2 del rival que tapona | 1.0% | 2.2% | 2.6% | 2.9% | 2.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +5%, vs defensa débil +4%; rebotes: vs defensa fuerte -6%, vs defensa media +3%, vs defensa débil +5%; asistencias: vs defensa fuerte -13%, vs defensa media -11%, vs defensa débil +24%; triples: vs defensa fuerte -18%, vs defensa media -8%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 32% | 37% | 35% | 37% |
| bajo el aro | 23% | 67% | 67% | 71% |
| pintura | 21% | 40% | 45% | 51% |
| triple de esquina | 13% | 41% | 38% | 38% |
| media distancia | 11% | 42% | 41% | 43% |

#### Bam Adebayo (pívots) vs Sacramento Kings

- Minutos esperados: **33.3** (± 4.1); 99 partidos en la base.
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Bam Adebayo: más de 1.5 robos+tapones** (66%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Sacramento Kings contra pívots en robos+tapones: +17% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.5 robos+tapones?** (línea 1.5; 33.3 minutos esperados)

En corto:

- La pasó en 20 de 27 esta temporada (falló con 1, 1, 1, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 6 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 16 de 23, con 2.3 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.7 balones por partido con él en pista y robó el 9%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Keegan Murray (1.3 robos+tapones por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 33.3 esperados (titular, ±4.1).
- ✅ Forma: 1.6 en sus últimos 5, 2.4 esta temporada (27 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.9% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 2.2% de los tiros de 2 del rival en pista × 57.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +19% de robos por minuto a pívots (defensa débil); ajuste aplicado +17%.
- ❌ Altura: mide 6'9", 2.7 pulgadas menos que los pívots del rival (-2.0% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.7** (por componentes 1.4 · por tasa por minuto y defensa rival 1.8): roba el 13.9% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.
- Tapones **0.8** (por componentes 0.9 · por tasa por minuto y defensa rival 0.8): tapona el 2.2% de los tiros de 2 del rival en pista × 57.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 34.3 | 33.3 | 32.1 | 29.7 |
| Robos | 0.8 | 1.0 | 1.7 | 1.2 | 1.3 |
| % de las pérdidas del rival que roba | 7.7% | 9.3% | 15.6% | 12.6% | 15.4% |
| Tapones | 0.8 | 0.7 | 0.7 | 0.7 | 0.3 |
| % de los tiros de 2 del rival que tapona | 2.2% | 1.9% | 2.0% | 1.9% | 1.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media -2%, vs defensa débil +17%; rebotes: vs defensa fuerte -1%, vs defensa media -2%, vs defensa débil +2%; asistencias: vs defensa fuerte -0%, vs defensa media -9%, vs defensa débil +7%; triples: vs defensa fuerte -24%, vs defensa media -13%, vs defensa débil +39%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 48% | 45% | 51% |
| bajo el aro | 25% | 71% | 67% | 71% |
| triple frontal | 20% | 31% | 35% | 37% |
| media distancia | 13% | 38% | 41% | 43% |
| triple de esquina | 12% | 34% | 38% | 38% |

#### Giannis Antetokounmpo (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **31.5** (± 3.0); 59 partidos en la base.
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Giannis Antetokounmpo: menos de 1.5 tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en tapones: -7% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.1 tapones?** (línea 1.5; 31.5 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 2, 2, 2, 3)
- Con 27+ minutos (hoy se esperan 31): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 11 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 20, con 1.1 de media (últimos 60 partidos)
- El rival es #22 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de tapón (últimos 10): 34.7 tiros de 2 del rival por partido con él en pista; taponó el 3.2%
- El rival es #2 de 30 en tiros de 2 por partido (#1 = el que más; 56.0)
- El 49% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #8 de 30
- El rival no tiene a Keegan Murray (0.5 tapones por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 2 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (25 partidos), 0.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.3% de los tiros de 2 del rival en pista × 57.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -7% de tapones por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -7%.
- ❌ Altura: mide 6'11", 3.1 pulgadas más que los aleros/ala-pívots del rival (+2.3% en esta estadística).
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- Tapones **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): tapona el 3.3% de los tiros de 2 del rival en pista × 57.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 32.5 | 32.3 | 28.6 | 32.7 |
| Tapones | 1.4 | 1.1 | 1.2 | 0.7 | 1.0 |
| % de los tiros de 2 del rival que tapona | 4.3% | 3.2% | 3.7% | 2.2% | 2.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -1%, vs defensa débil +5%; rebotes: vs defensa fuerte -9%, vs defensa media -1%, vs defensa débil +13%; asistencias: vs defensa fuerte -1%, vs defensa media +5%, vs defensa débil -1%; triples: vs defensa fuerte -25%, vs defensa media +27%, vs defensa débil -13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 75% | 67% | 71% |
| pintura | 17% | 49% | 45% | 51% |
| media distancia | 15% | 39% | 41% | 43% |
| triple frontal | 9% | 29% | 35% | 37% |
| triple de esquina | 0% | 38% | 38% | 38% |

## Oklahoma City Thunder @ Atlanta Hawks

Diferencia esperada: Oklahoma City Thunder por 1.5.

Parte de lesiones: CJ McCollum (Out); Alex Caruso (Out); Aaron Wiggins (Out); Jaylin Williams (Day-To-Day); Jalen Williams (Out); Jalen Johnson (Out); Mouhamed Gueye (Out); Asa Newell (Out); Ajay Mitchell (Out); Thomas Sorber (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| OKC | Shai Gilgeous-Alexander | 30.1 | 29.2 | -1% | 5.1 | +1.1" |
| OKC | Jared McCain | 16.8 | 16.0 | -2% | 4.4 | -1.9" |
| ATL | Dyson Daniels | 10.9 | 9.5 | -5% | 7.7 | +2.0" |
| OKC | Kenrich Williams | 16.8 | 10.1 | -1% | 5.9 | +2.1" |
| ATL | Nickeil Alexander-Walker | 22.1 | 20.1 | -3% | 4.1 | -0.0" |
| ATL | Kingston Flemings | 11.1 | 9.3 | -4% | 3.5 | -2.0" |
| OKC | Isaiah Hartenstein | 12.5 | 7.2 | -0% | 10.4 | +1.0" |
| OKC | Aday Mara | 12.7 | 13.8 | +0% | 10.0 | +4.0" |
| ATL | Onyeka Okongwu | 13.1 | 13.6 | -3% | 8.0 | +1.9" |
| ATL | Luguentz Dort | 10.4 | 9.7 | -3% | 3.4 | -1.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Kenrich Williams: más de 1.5 asistencias** ⚠️ suplente | **71%** | 77% | 63% | 3.6 ± 1.9 | 4/10 | 13/27 | 1, 0 | 1.52 (66%) |
| **Kenrich Williams: más de 12.5 pts+ast** ⚠️ suplente | **67%** | 79% | 49% | 20.4 ± 5.2 | 3/10 | 8/27 | 11, 0 | 1.89 (53%) |
| **Luguentz Dort: menos de 1.5 robos** | **65%** | 67% | 64% | 1.1 ± 1.1 | 5/10 | 17/25 | 2 | 1.46 (69%) |
| **Isaiah Hartenstein: más de 0.5 robos** | **65%** | 66% | 63% | 1.1 ± 1.1 | 7/10 | 16/25 | 0 | 1.50 (67%) |
| **Bennett Stirtz: más de 1.5 triples** ⚠️ suplente | **64%** | 66% | 60% | 2.5 ± 1.6 | 6/10 | 16/27 | 2 | 1.56 (64%) |
| **Shai Gilgeous-Alexander: más de 3.5 rebotes** | **63%** | 67% | 57% | 5.1 ± 2.5 | 6/10 | 15/26 | 5, 6 | 1.66 (60%) |
| **Kingston Flemings: menos de 23.5 pts+reb+ast** | **62%** | 69% | 52% | 20.6 ± 7.3 | 7/10 | 19/23 | - | 1.82 (55%) |
| **Kingston Flemings: menos de 19.5 pts+ast** | **62%** | 68% | 52% | 17.0 ± 6.8 | 7/10 | 19/23 | - | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Kenrich Williams (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **32.0** (± 3.0); 94 partidos en la base.
- sin Alex Caruso (28 partidos): 22.5 min vs 13.8 con él; pts +20%/min, ast +33%/min
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ajay Mitchell (30 partidos): 18.4 min vs 15.4 con él; pts +10%/min, reb +8%/min
- minutos limitados a 32 (su máximo reciente + 2)
- Su prop más probable hoy: **Kenrich Williams: más de 1.5 asistencias** (71%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Atlanta Hawks contra bases/escoltas en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 3.6 asistencias?** (línea 1.5; 32.0 minutos esperados)

En corto:

- La pasó en 13 de 27 esta temporada (falló con 1, 1, 1, 0)
- Con 28+ minutos (hoy se esperan 32): 4 de 4 en sus últimos 15
- Hoy juega más que de costumbre (32 min frente a 25): con 28+ minutos, esta temporada y la pasada, la pasó 9 de 13 (69%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 6 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 3 de 5, con 2.2 de media (últimos 60 partidos)
- El rival es #18 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 1.7 por partido si sus compañeros metieran lo normal (tiene 1.5; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.5%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- El rival no tiene a Jalen Johnson (5.0 asistencias por partido)
- Minutos: 32 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 32.0 esperados (suplente, ±3.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.6 esta temporada (27 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 9.8% de las canastas de sus compañeros en pista × 22.2 canastas de compañeros esperadas (su equipo 42.9 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 0 (0 de 2 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ✅ Bajas del rival: sin Jalen Johnson (titular); +1.5% en esta estadística.
- ⚠️ sin Alex Caruso (28 partidos): 22.5 min vs 13.8 con él; pts +20%/min, ast +33%/min.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ajay Mitchell (30 partidos): 18.4 min vs 15.4 con él; pts +10%/min, reb +8%/min.
- ⚠️ minutos limitados a 32 (su máximo reciente + 2).

- ⚠️ Alertas: suplente.
- Asistencias **3.6** (por componentes 3.0 · por tasa por minuto y defensa rival 3.4): asiste el 9.8% de las canastas de sus compañeros en pista × 22.2 canastas de compañeros esperadas (su equipo 42.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 25.2 | 22.7 | 13.8 | 14.0 |
| Asistencias | 2.0 | 1.5 | 1.6 | 1.3 | 0.5 |
| % de las canastas de compañeros que asiste | 9.1% | 7.4% | 8.4% | 11.4% | 4.0% |
| Pérdidas por jugada | 7.9% | 6.0% | 6.0% | 11.3% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +13%, vs defensa media -10%, vs defensa débil -2%; rebotes: vs defensa fuerte -18%, vs defensa media +2%, vs defensa débil +14%; asistencias: vs defensa fuerte -14%, vs defensa media +10%, vs defensa débil +7%; triples: vs defensa fuerte +14%, vs defensa media -13%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 38% | 35% | 35% |
| bajo el aro | 29% | 65% | 67% | 67% |
| triple de esquina | 13% | 39% | 38% | 37% |
| pintura | 12% | 37% | 45% | 44% |
| media distancia | 9% | 36% | 41% | 42% |

#### Luguentz Dort (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **26.7** (± 8.6); 106 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Aaron Wiggins: muestra insuficiente (1 partidos sin él)
- sin Jalen Johnson, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +11%, asistencias +11%)
- Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Luguentz Dort: menos de 1.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en robos: -11% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.1 robos?** (línea 1.5; 26.7 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 2, 2, 2, 3)
- Con 23+ minutos (hoy se esperan 27): 4 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 16 de 21 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 15 de 20, con 1.1 de media (últimos 60 partidos)
- El rival es #27 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.1 balones por partido con él en pista y robó el 16%
- El rival es #30 de 30 en balones que pierde (#1 = el que más; 11.7 por partido)
- El rival no tiene a Ajay Mitchell (0.9 robos por partido)
- Minutos: 27 esperados (titular, ±9)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 26.7 esperados (titular, ±8.6).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (25 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.7% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -11% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Aaron Wiggins: muestra insuficiente (1 partidos sin él).
- ⚠️ sin Jalen Johnson, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +11%, asistencias +11%).
- ⚠️ Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 14.7% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.0 | 26.3 | 25.2 | 25.6 | 31.0 |
| Robos | 1.4 | 1.5 | 1.3 | 0.8 | 2.0 |
| % de las pérdidas del rival que roba | 18.9% | 16.5% | 15.2% | 9.9% | 22.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -7%, vs defensa débil +8%; rebotes: vs defensa fuerte +2%, vs defensa media +7%, vs defensa débil -6%; asistencias: vs defensa fuerte -1%, vs defensa media -12%, vs defensa débil +10%; triples: vs defensa fuerte -6%, vs defensa media +2%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 53% | 34% | 35% | 35% |
| bajo el aro | 19% | 59% | 67% | 62% |
| triple de esquina | 12% | 35% | 38% | 39% |
| pintura | 11% | 36% | 45% | 41% |
| media distancia | 5% | 39% | 41% | 40% |

#### Isaiah Hartenstein (pívots) vs Atlanta Hawks

- Minutos esperados: **30.9** (± 3.0); 84 partidos en la base.
- sin Alex Caruso (14 partidos): 26.0 min vs 24.2 con él; reb -13%/min, ast -15%/min
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ajay Mitchell (21 partidos): 23.5 min vs 24.8 con él; pts +19%/min, reb -8%/min, ast +25%/min
- Su prop más probable hoy: **Isaiah Hartenstein: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra pívots en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos?** (línea 0.5; 30.9 minutos esperados)

En corto:

- La pasó en 16 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +6% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 7.8 balones por partido con él en pista y robó el 12%
- El rival es #19 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- El rival no tiene a Jalen Johnson (0.6 robos por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.9 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (25 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.3% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +6% de robos por minuto a pívots (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Alex Caruso (14 partidos): 26.0 min vs 24.2 con él; reb -13%/min, ast -15%/min.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ajay Mitchell (21 partidos): 23.5 min vs 24.8 con él; pts +19%/min, reb -8%/min, ast +25%/min.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): roba el 12.3% de las pérdidas del rival en pista × 14.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.6 | 29.2 | 26.7 | 23.6 | 27.0 |
| Robos | 0.8 | 0.9 | 1.0 | 0.9 | 0.0 |
| % de las pérdidas del rival que roba | 9.8% | 11.5% | 13.4% | 11.7% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media -1%, vs defensa débil +12%; rebotes: vs defensa fuerte -3%, vs defensa media -6%, vs defensa débil +8%; asistencias: vs defensa fuerte -14%, vs defensa media -5%, vs defensa débil +14%; triples: vs defensa fuerte -100%, vs defensa media -100%, vs defensa débil +148%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 52% | 72% | 67% | 67% |
| pintura | 39% | 48% | 45% | 44% |
| media distancia | 6% | 36% | 41% | 42% |
| triple frontal | 2% | 28% | 35% | 35% |
| triple de esquina | 1% | 37% | 38% | 37% |

#### Bennett Stirtz (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **25.9** (± 4.6); 27 partidos en la base.
- sin Alex Caruso (7 partidos): 24.0 min vs 18.6 con él; pts +6%/min, reb +25%/min, ast +19%/min
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ajay Mitchell: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Bennett Stirtz: más de 1.5 triples** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Atlanta Hawks contra bases/escoltas en triples: -4% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 2.5 triples?** (línea 1.5; 25.9 minutos esperados)

En corto:

- La pasó en 16 de 27 esta temporada (falló con 1, 0, 1, 1)
- Con 22+ minutos (hoy se esperan 26): 6 de 8 en sus últimos 15
- Hoy juega más que de costumbre (26 min frente a 21): con 22+ minutos, esta temporada y la pasada, la pasó 11 de 15 (73%)
- Contra las ~10 mejores defensas en triples a bases/escoltas: 4 de 8 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 2 de 4, con 1.5 de media (últimos 60 partidos)
- El rival es #26 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (53% de sus tiros, 39% de acierto); el rival es #21 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 41% (47% de acierto), creado 36% (38% de acierto), penetración 21% (57% de acierto); en recibe y tira el rival es #22 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.07 de media)
- Oportunidades: 6.2 triples intentados esperados al 40%
- El rival no tiene a Jalen Johnson (1.1 triples por partido)
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.9 esperados (suplente, ±4.6).
- ✅ Forma: 2.6 en sus últimos 5, 1.9 esta temporada (27 partidos) (línea 1.5).
- ➖ Cómo produce triples: 6.2 triples intentados (su ritmo 8.0 por 36'; el rival concede -1% de triples en su reparto) × 40% esperado.
- ❌ Defensa: el rival concede -5% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Jalen Johnson (titular); +1.7% en esta estadística.
- ⚠️ sin Alex Caruso (7 partidos): 24.0 min vs 18.6 con él; pts +6%/min, reb +25%/min, ast +19%/min.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ajay Mitchell: muestra insuficiente (2 partidos sin él).

- ⚠️ Alertas: suplente.
- Triples **2.5** (por componentes 2.5 · por tasa por minuto y defensa rival 2.5): 6.2 triples intentados (su ritmo 8.0 por 36'; el rival concede -1% de triples en su reparto) × 40% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.4 | 21.4 | 20.0 | - | 17.0 |
| Triples anotados | 2.6 | 2.0 | 1.9 | - | 2.0 |
| Triples intentados | 6.0 | 5.2 | 4.5 | - | 2.0 |
| % triples | 43.3% | 38.5% | 43.0% | - | 100.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +7%, vs defensa media +4%, vs defensa débil -7%; rebotes: vs defensa fuerte -18%, vs defensa media -13%, vs defensa débil +28%; asistencias: vs defensa fuerte -21%, vs defensa media -27%, vs defensa débil +32%; triples: vs defensa fuerte -28%, vs defensa media +1%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 53% | 39% | 35% | 35% |
| bajo el aro | 15% | 68% | 67% | 67% |
| triple de esquina | 14% | 45% | 38% | 37% |
| pintura | 14% | 41% | 45% | 44% |
| media distancia | 5% | 40% | 41% | 42% |

#### Shai Gilgeous-Alexander (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **35.9** (± 3.0); 106 partidos en la base.
- sin Alex Caruso (24 partidos): 34.4 min vs 33.5 con él; reb +23%/min
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ajay Mitchell (19 partidos): 34.2 min vs 33.6 con él
- Su prop más probable hoy: **Shai Gilgeous-Alexander: más de 3.5 rebotes** (63%). Con 80% de probabilidad: más de 2.5 / menos de 7.5.
- Defensa de Atlanta Hawks contra bases/escoltas en rebotes: -2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 5.1 rebotes?** (línea 3.5; 35.9 minutos esperados)

En corto:

- La pasó en 15 de 26 esta temporada (falló con 2, 1, 0, 3)
- Con 32+ minutos (hoy se esperan 36): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 9 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 8 de 16, con 3.4 de media (últimos 60 partidos)
- El rival es #22 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #23 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Rebotes disponibles con él en pista (últimos 10): 37.4 tiros fallados del rival y 39.1 de su equipo por partido; se queda el 10% y el 2%; el rival falla 52.0 tiros por partido (#1 de 30, #1 = el que más falla)
- El rival no tiene a Jalen Johnson (8.7 rebotes por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 35.9 esperados (titular, ±3.0).
- ✅ Forma: 4.4 en sus últimos 5, 4.2 esta temporada (26 partidos), 3.8 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 4.3 = captura el 9.2% de los fallos del rival en pista × 51.9 fallos esperados del rival (liga 46.9) × 75% del partido; ofensivos 0.9 = 2.2% de los fallos de su equipo × 46.5.
- ❌ Defensa: el rival concede -2% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 6 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Alex Caruso (24 partidos): 34.4 min vs 33.5 con él; reb +23%/min.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ajay Mitchell (19 partidos): 34.2 min vs 33.6 con él.

- Rebotes **5.1** (por componentes 5.3 · por tasa por minuto y defensa rival 5.0): defensivos 4.3 = captura el 9.2% de los fallos del rival en pista × 51.9 fallos esperados del rival (liga 46.9) × 75% del partido; ofensivos 0.9 = 2.2% de los fallos de su equipo × 46.5.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 35.4 | 34.2 | 33.5 | 36.0 |
| Rebotes | 4.4 | 4.3 | 4.2 | 4.0 | 5.5 |
| % de los fallos del rival que captura | 8.6% | 9.6% | 9.1% | 9.8% | 10.5% |
| % de los fallos de su equipo que captura | 3.1% | 1.8% | 2.2% | 1.7% | 3.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +0%, vs defensa débil +7%; rebotes: vs defensa fuerte -7%, vs defensa media +20%, vs defensa débil -5%; asistencias: vs defensa fuerte -7%, vs defensa media +6%, vs defensa débil +4%; triples: vs defensa fuerte -14%, vs defensa media -10%, vs defensa débil +36%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| media distancia | 28% | 47% | 41% | 42% |
| pintura | 25% | 51% | 45% | 44% |
| triple frontal | 23% | 37% | 35% | 35% |
| bajo el aro | 22% | 68% | 67% | 67% |
| triple de esquina | 1% | 35% | 38% | 37% |

## San Antonio Spurs @ New Orleans Pelicans

Diferencia esperada: San Antonio Spurs por 10.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: De'Aaron Fox (Out); Keldon Johnson (Out); Trendon Watford (Day-To-Day); Bryce McGowens (Day-To-Day); Bennedict Mathurin (Out); Karlo Matkovic (Out); Jayden Quaintance (Out); AJ Johnson (Day-To-Day); Tobias Harris (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NO | Zion Williamson | 22.5 | 25.7 | -5% | 5.8 | -3.6" |
| SA | Stephon Castle | 23.2 | 19.5 | +4% | 6.3 | +2.0" |
| NO | Michael Porter Jr. | 19.4 | 22.1 | -4% | 6.4 | +0.4" |
| SA | Victor Wembanyama | 29.5 | 34.3 | -1% | 13.8 | +8.4" |
| SA | Devin Vassell | 15.4 | 12.7 | +4% | 4.7 | +1.0" |
| SA | Dylan Harper | 22.2 | 20.6 | +4% | 5.0 | +1.0" |
| SA | Julian Champagnie | 15.2 | 8.6 | -1% | 6.3 | -0.6" |
| NO | Jeremiah Fears | 14.7 | 12.7 | -4% | 4.4 | -1.3" |
| NO | Jalen Green | 15.3 | 14.6 | -3% | 4.0 | -0.3" |
| NO | Saddiq Bey | 11.8 | 10.7 | -5% | 3.7 | -1.6" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Stephon Castle | **más de 16.5 puntos** | **77%** | 1.30 | 23.2 | 7/10 |
| Zion Williamson | **más de 18.5 puntos** | **76%** | 1.31 | 22.5 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Stephon Castle: más de 1.5 triples** | **71%** | 80% | 57% | 3.3 ± 1.9 | 8/10 | 21/29 | 5, 0, 1, 0 | 1.66 (60%) |
| **Devin Vassell: más de 1.5 triples** | **69%** | 75% | 61% | 3.0 ± 1.8 | 8/10 | 16/28 | 2, 2, 1, 4 | 1.56 (64%) |
| **Zion Williamson: menos de 1.5 robos** | **68%** | 70% | 65% | 1.2 ± 1.3 | 9/10 | 14/26 | 0 | 1.41 (71%) |
| **Victor Wembanyama: menos de 1.5 robos** | **67%** | 71% | 61% | 1.0 ± 1.0 | 5/10 | 18/28 | 4, 0, 1 | 1.53 (65%) |
| **Stephon Castle: menos de 8.5 asistencias** | **67%** | 75% | 55% | 6.0 ± 2.6 | 6/10 | 21/29 | 6, 5, 5, 13 | 1.71 (58%) |
| **Victor Wembanyama: más de 1.5 triples** | **67%** | 70% | 61% | 2.4 ± 1.6 | 9/10 | 21/28 | 5, 2, 2 | 1.54 (65%) |
| **Dylan Harper: menos de 1.5 triples** | **66%** | 68% | 63% | 1.1 ± 1.1 | 7/10 | 16/23 | 0, 1 | 1.48 (68%) |
| **Jeremiah Fears: más de 0.5 triples** | **65%** | 65% | 65% | 1.2 ± 1.1 | 5/10 | 19/29 | 2, 0, 1, 0 | 1.44 (70%) |

### Fichas de los jugadores destacados

#### Stephon Castle (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **33.9** (± 3.6); 119 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Tobias Harris (26 partidos): 31.0 min vs 37.3 con él; pts +12%/min, reb +17%/min, ast -17%/min
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Stephon Castle: más de 1.5 triples** (71%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 3.3 triples?** (línea 1.5; 33.9 minutos esperados)

En corto:

- La pasó en 21 de 29 esta temporada (falló con 0, 1, 0, 1)
- Con 30+ minutos (hoy se esperan 34): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 16, con 1.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 33% (41% de acierto), creado 29% (38% de acierto), penetración 27% (53% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.8 triples intentados esperados al 36%
- Minutos: 34 esperados (titular, ±4)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.6).
- ✅ Forma: 1.8 en sus últimos 5, 2.4 esta temporada (29 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 8.8 triples intentados (su ritmo 6.5 por 36'; el rival concede +5% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +10% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'6", 2.0 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 5, 0, 1, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tobias Harris (26 partidos): 31.0 min vs 37.3 con él; pts +12%/min, reb +17%/min, ast -17%/min.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Triples **3.3** (por componentes 3.1 · por tasa por minuto y defensa rival 3.3): 8.8 triples intentados (su ritmo 6.5 por 36'; el rival concede +5% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.2 | 34.5 | 31.6 | 30.8 | 29.0 |
| Triples anotados | 1.8 | 2.6 | 2.4 | 1.3 | 1.5 |
| Triples intentados | 6.0 | 6.6 | 6.2 | 3.7 | 4.2 |
| % triples | 30.0% | 39.4% | 38.3% | 33.6% | 35.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +6%; rebotes: vs defensa fuerte -11%, vs defensa media -0%, vs defensa débil +17%; asistencias: vs defensa fuerte -12%, vs defensa media +16%, vs defensa débil +8%; triples: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 63% | 67% | 68% |
| triple frontal | 28% | 36% | 35% | 35% |
| pintura | 26% | 40% | 45% | 47% |
| media distancia | 9% | 38% | 41% | 41% |
| triple de esquina | 8% | 36% | 38% | 37% |

#### Devin Vassell (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **32.6** (± 3.9); 117 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Tobias Harris (25 partidos): 31.1 min vs 36.3 con él; pts +13%/min, reb +24%/min, ast +35%/min
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Devin Vassell: más de 1.5 triples** (69%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 3.0 triples?** (línea 1.5; 32.6 minutos esperados)

En corto:

- La pasó en 16 de 28 esta temporada (falló con 0, 1, 1, 1)
- Con 29+ minutos (hoy se esperan 33): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 5 de 6 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 11 de 16, con 2.4 de media (últimos 60 partidos)
- El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple frontal (38% de sus tiros, 38% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 51% (38% de acierto), creado 26% (45% de acierto), penetración 15% (52% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.2 triples intentados esperados al 36%
- Minutos: 33 esperados (titular, ±4)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 32.6 esperados (titular, ±3.9).
- ✅ Forma: 1.8 en sus últimos 5, 1.8 esta temporada (28 partidos), 2.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 8.2 triples intentados (su ritmo 6.2 por 36'; el rival concede +5% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +10% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 2, 1, 4 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tobias Harris (25 partidos): 31.1 min vs 36.3 con él; pts +13%/min, reb +24%/min, ast +35%/min.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Triples **3.0** (por componentes 3.0 · por tasa por minuto y defensa rival 3.0): 8.2 triples intentados (su ritmo 6.2 por 36'; el rival concede +5% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 32.6 | 31.6 | 31.5 | 27.8 |
| Triples anotados | 1.8 | 2.2 | 1.8 | 2.4 | 2.2 |
| Triples intentados | 5.0 | 5.9 | 5.2 | 6.4 | 6.5 |
| % triples | 36.0% | 37.3% | 34.9% | 38.1% | 34.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -5%, vs defensa débil +2%; rebotes: vs defensa fuerte +3%, vs defensa media -5%, vs defensa débil +1%; asistencias: vs defensa fuerte -9%, vs defensa media -2%, vs defensa débil +18%; triples: vs defensa fuerte +2%, vs defensa media -12%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 38% | 35% | 35% |
| media distancia | 19% | 44% | 41% | 41% |
| triple de esquina | 18% | 35% | 38% | 37% |
| pintura | 12% | 45% | 45% | 47% |
| bajo el aro | 12% | 65% | 67% | 68% |

#### Zion Williamson (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **35.0** (± 3.0); 86 partidos en la base.
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Zion Williamson: menos de 1.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en robos: -9% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 robos?** (línea 1.5; 35.0 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 4, 2, 2, 3)
- Con 31+ minutos (hoy se esperan 35): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 5 de 11, con 1.6 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.8 balones por partido con él en pista y robó el 8%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- El rival no tiene a De'Aaron Fox (0.3 robos por partido), Tobias Harris (1.5 robos por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 35.0 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.5 esta temporada (26 partidos), 0.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.2% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -9% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -9%.
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): roba el 12.2% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.0 | 35.6 | 33.7 | 29.5 | 33.0 |
| Robos | 0.8 | 0.9 | 1.5 | 0.9 | 0.0 |
| % de las pérdidas del rival que roba | 6.9% | 8.3% | 14.4% | 10.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -1%, vs defensa débil +2%; rebotes: vs defensa fuerte +2%, vs defensa media -3%, vs defensa débil +1%; asistencias: vs defensa fuerte -1%, vs defensa media +4%, vs defensa débil -2%; triples: vs defensa fuerte -61%, vs defensa media +79%, vs defensa débil -22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 65% | 67% | 67% | 63% |
| pintura | 29% | 47% | 45% | 42% |
| triple frontal | 4% | 39% | 35% | 36% |
| media distancia | 2% | 44% | 41% | 41% |
| triple de esquina | 1% | 37% | 38% | 35% |

#### Victor Wembanyama (aleros/ala-pívots) vs New Orleans Pelicans

- Minutos esperados: **33.0** (± 4.0); 115 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Tobias Harris (25 partidos): 31.5 min vs 34.7 con él; pts -7%/min, ast -14%/min
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Victor Wembanyama: menos de 1.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New Orleans Pelicans contra aleros/ala-pívots en robos: -2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.0 robos?** (línea 1.5; 33.0 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 2, 3, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 13 de 22 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 2 de 5, con 2.0 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.4 balones por partido con él en pista y robó el 17%
- El rival es #18 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.0 esperados (titular, ±4.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.4 esta temporada (28 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.2% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -2% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -2%.
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 0, 1 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tobias Harris (25 partidos): 31.5 min vs 34.7 con él; pts -7%/min, ast -14%/min.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): roba el 14.2% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.0 | 34.2 | 31.9 | 29.9 | 31.7 |
| Robos | 1.4 | 1.6 | 1.4 | 1.0 | 1.7 |
| % de las pérdidas del rival que roba | 16.3% | 17.0% | 14.6% | 12.3% | 19.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -1%, vs defensa débil +14%; rebotes: vs defensa fuerte -3%, vs defensa media -2%, vs defensa débil +6%; asistencias: vs defensa fuerte -14%, vs defensa media -5%, vs defensa débil +27%; triples: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 37% | 73% | 67% | 68% |
| triple frontal | 29% | 34% | 35% | 35% |
| media distancia | 17% | 40% | 41% | 41% |
| pintura | 15% | 48% | 45% | 47% |
| triple de esquina | 2% | 42% | 38% | 37% |

#### Dylan Harper (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **31.2** (± 8.0); 114 partidos en la base.
- sin De'Aaron Fox (11 partidos): 28.4 min vs 24.7 con él; reb +6%/min, ast +20%/min
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Tobias Harris: muestra insuficiente (22 partidos sin él)
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Dylan Harper: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 triples?** (línea 1.5; 31.2 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 2, 3, 2, 2)
- Con 27+ minutos (hoy se esperan 31): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 4 de 6, con 1.0 de media (últimos 60 partidos)
- El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 34% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 42% (74% de acierto), creado 28% (32% de acierto), recibe y tira 17% (32% de acierto); en penetración el rival es #1 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.8 triples intentados esperados al 33%
- Minutos: 31 esperados (titular, ±8)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 31.2 esperados (titular, ±8.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (23 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.8 triples intentados (su ritmo 4.7 por 36'; el rival concede +5% de triples en su reparto) × 33% esperado.
- ❌ Defensa: el rival concede +10% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin De'Aaron Fox (11 partidos): 28.4 min vs 24.7 con él; reb +6%/min, ast +20%/min.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tobias Harris: muestra insuficiente (22 partidos sin él).
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Triples **1.1** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 3.8 triples intentados (su ritmo 4.7 por 36'; el rival concede +5% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.0 | 29.0 | 30.3 | 23.7 | 21.5 |
| Triples anotados | 0.8 | 0.9 | 1.0 | 1.0 | 0.5 |
| Triples intentados | 4.2 | 4.1 | 3.7 | 2.7 | 1.5 |
| % triples | 19.0% | 22.0% | 28.6% | 35.2% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -1%, vs defensa débil +11%; rebotes: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil +1%; asistencias: vs defensa fuerte -15%, vs defensa media +11%, vs defensa débil +22%; triples: vs defensa fuerte +7%, vs defensa media -9%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 70% | 67% | 68% |
| pintura | 20% | 45% | 45% | 47% |
| triple frontal | 20% | 34% | 35% | 35% |
| media distancia | 11% | 38% | 41% | 41% |
| triple de esquina | 7% | 31% | 38% | 37% |

## Detroit Pistons @ Boston Celtics

Diferencia esperada: Boston Celtics por 8.5.

Parte de lesiones: Javonte Green (Out); Taurean Prince (Out); Paul Reed (Out); Neemias Queta (Day-To-Day); Cade Cunningham (Out); Jalen Duren (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 25.1 | 26.3 | -3% | 8.2 | -0.6" |
| DET | Daniss Jenkins | 15.1 | 16.5 | -5% | 3.6 | -0.5" |
| DET | Isaiah Joe | 17.0 | 16.5 | -5% | 3.3 | -0.5" |
| BOS | Derrick White | 13.2 | 16.0 | -5% | 3.2 | -0.8" |
| DET | Ausar Thompson | 11.2 | 12.5 | -5% | 7.5 | +2.5" |
| BOS | Payton Pritchard | 13.5 | 13.7 | -5% | 2.7 | -2.8" |
| DET | Duncan Robinson | 14.6 | 12.2 | -4% | 2.7 | -1.1" |
| BOS | Paul George | 16.0 | 16.8 | -3% | 4.8 | -0.6" |
| DET | John Collins | 13.4 | 14.5 | -4% | 5.6 | +0.9" |
| BOS | Baylor Scheierman | 8.6 | 10.5 | -4% | 4.9 | +1.2" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jalen Duren: menos de 0.5 triples** | **78%** | 78% | 79% | 0.3 ± 0.7 | 9/10 | 2/3 | 0, 0, 0, 0, 0 | 1.19 (84%) |
| **Daniss Jenkins: menos de 1.5 robos** | **73%** | 78% | 66% | 0.9 ± 0.9 | 8/10 | 19/27 | 2, 0, 0, 0, 1 | 1.42 (71%) |
| **Neemias Queta: menos de 0.5 triples** | **70%** | 71% | 69% | 0.3 ± 0.5 | 6/10 | 18/27 | 1, 0, 0, 0, 0 | 1.37 (73%) |
| **Isaiah Joe: más de 0.5 robos** | **68%** | 74% | 61% | 1.3 ± 1.2 | 9/10 | 12/16 | 3, 1, 0, 0 | 1.57 (64%) |
| **Jayson Tatum: más de 0.5 robos** | **65%** | 64% | 67% | 1.1 ± 1.1 | 6/10 | 15/26 | 0, 0 | 1.43 (70%) |
| **Derrick White: menos de 2.5 triples** | **63%** | 64% | 61% | 2.1 ± 1.5 | 5/10 | 18/27 | 2, 3, 0, 5, 6 | 1.53 (66%) |
| **Isaiah Joe: más de 2.5 triples** | **62%** | 65% | 58% | 3.5 ± 1.9 | 8/10 | 10/16 | 5, 2, 1, 0 | 1.61 (62%) |
| **Duncan Robinson: menos de 2.5 asistencias** | **61%** | 62% | 60% | 2.2 ± 1.5 | 8/10 | 15/20 | 3, 2, 2, 2, 3 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Jalen Duren (pívots) vs Boston Celtics

- Minutos esperados: **21.4** (± 7.5); 86 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Javonte Green (3 partidos): 23.3 min vs 28.7 con él; pts -7%/min, ast +6%/min
- sin Paul Reed (22 partidos): 29.4 min vs 28.2 con él; pts -9%/min, reb +5%/min, ast -21%/min
- sin Cade Cunningham, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +12%, asistencias +6%)
- sin Cade Cunningham (14 partidos): 30.1 min vs 28.2 con él
- cambio de rol esta temporada (por minuto): ast +80%; se da más peso a la línea de la casa
- Su prop más probable hoy: **Jalen Duren: menos de 0.5 triples** (78%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Boston Celtics contra pívots en triples: +8% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 0.3 triples?** (línea 0.5; 21.4 minutos esperados)

En corto:

- La pasó en 2 de 3 esta temporada (falló con 2)
- Con 17+ minutos (hoy se esperan 21): 13 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 14 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 17+ minutos: 20 de 20, con 0.0 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +20% frente a la media)
- Su zona principal es triple frontal (1% de sus tiros, 37% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 39% (45% de acierto), corte 20% (80% de acierto), palmeo 16% (60% de acierto); en penetración el rival es #29 de 30 en lo que deja (#1 = el que más; 1.01 puntos por tiro frente a 1.08 de media)
- Oportunidades: 0.7 triples intentados esperados al 37%
- Su equipo no tiene a Cade Cunningham: más tiros y balón para él
- Minutos: 21 esperados (titular, ±8)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 21.4 esperados (titular, ±7.5).
- ✅ Forma: 0.4 en sus últimos 5, 0.7 esta temporada (3 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.7 triples intentados (su ritmo 1.1 por 36'; el rival concede +9% de triples en su reparto) × 37% esperado.
- ❌ Defensa: el rival concede +20% de triples por minuto a pívots (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'10", 1.6 pulgadas menos que los pívots del rival (-0.6% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0, 0 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Javonte Green (3 partidos): 23.3 min vs 28.7 con él; pts -7%/min, ast +6%/min.
- ⚠️ sin Paul Reed (22 partidos): 29.4 min vs 28.2 con él; pts -9%/min, reb +5%/min, ast -21%/min.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +12%, asistencias +6%).
- ⚠️ sin Cade Cunningham (14 partidos): 30.1 min vs 28.2 con él.
- ⚠️ cambio de rol esta temporada (por minuto): ast +80%; se da más peso a la línea de la casa.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones, sin Cade Cunningham: más tiros para él.
- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.4): 0.7 triples intentados (su ritmo 1.1 por 36'; el rival concede +9% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.6 | 26.8 | 18.3 | 28.1 | 29.2 |
| Triples anotados | 0.4 | 0.2 | 0.7 | 0.0 | 0.0 |
| Triples intentados | 0.4 | 0.2 | 0.7 | 0.0 | 0.0 |
| % triples | 100.0% | 100.0% | 100.0% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media -1%, vs defensa débil +18%; rebotes: vs defensa fuerte +0%, vs defensa media -3%, vs defensa débil +1%; asistencias: vs defensa fuerte -15%, vs defensa media +8%, vs defensa débil +7%; triples: vs defensa fuerte -100%, vs defensa media -100%, vs defensa débil +166%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 62% | 71% | 67% | 66% |
| pintura | 33% | 50% | 45% | 42% |
| media distancia | 4% | 38% | 41% | 43% |
| triple frontal | 1% | 37% | 35% | 34% |
| triple de esquina | 0% | 40% | 38% | 36% |

#### Daniss Jenkins (bases/escoltas) vs Boston Celtics

- Minutos esperados: **33.4** (± 3.0); 110 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -6%, asistencias +18%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Daniss Jenkins: menos de 1.5 robos** (73%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en robos: -18% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 0.9 robos?** (línea 1.5; 33.4 minutos esperados)

En corto:

- La pasó en 19 de 27 esta temporada (falló con 2, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 8%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 33.4 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (27 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.6% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -18% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -18%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 0, 0, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -6%, asistencias +18%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.8): roba el 9.6% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 33.0 | 31.6 | 20.5 | 14.6 |
| Robos | 0.6 | 0.8 | 1.0 | 0.8 | 0.6 |
| % de las pérdidas del rival que roba | 6.7% | 7.8% | 9.2% | 11.4% | 16.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media +12%, vs defensa débil +8%; rebotes: vs defensa fuerte -5%, vs defensa media -8%, vs defensa débil +13%; asistencias: vs defensa fuerte -15%, vs defensa media +3%, vs defensa débil +11%; triples: vs defensa fuerte -6%, vs defensa media -2%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 37% | 35% | 34% |
| pintura | 24% | 37% | 45% | 42% |
| bajo el aro | 18% | 57% | 67% | 66% |
| media distancia | 16% | 45% | 41% | 43% |
| triple de esquina | 13% | 40% | 38% | 36% |

#### Neemias Queta (pívots) vs Detroit Pistons

- Minutos esperados: **22.2** (± 6.3); 108 partidos en la base.
- en el parte de lesiones: day-to-day
- Su prop más probable hoy: **Neemias Queta: menos de 0.5 triples** (70%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Detroit Pistons contra pívots en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 0.3 triples?** (línea 0.5; 22.2 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
- Con 18+ minutos (hoy se esperan 22): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 9 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 10 de 14, con 0.3 de media (últimos 60 partidos)
- El rival es #24 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 46% de acierto); el rival es #10 de 30 en acierto que deja ahí (39%, liga 38%)
- Cómo tira (últimos 15): corte 30% (77% de acierto), penetración 19% (64% de acierto), palmeo 16% (58% de acierto); en corte el rival es #3 de 30 en lo que deja (#1 = el que más; 1.57 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.6 triples intentados esperados al 41%
- Minutos: 22 esperados (titular, ±6)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 22.2 esperados (titular, ±6.3).
- ❌ Forma: 0.6 en sus últimos 5, 0.3 esta temporada (27 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.6 triples intentados (su ritmo 0.9 por 36'; el rival concede +1% de triples en su reparto) × 41% esperado.
- ✅ Defensa: el rival concede -10% de triples por minuto a pívots (defensa fuerte); ajuste aplicado -6%; en su zona principal (esquina3) el rival concede 39% (liga 38%).
- ❌ Altura: mide 7'0", 2.5 pulgadas más que los pívots del rival (+0.9% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 0, 0, 0 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.3): 0.6 triples intentados (su ritmo 0.9 por 36'; el rival concede +1% de triples en su reparto) × 41% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.2 | 23.4 | 23.4 | 25.1 | 25.8 |
| Triples anotados | 0.6 | 0.4 | 0.3 | 0.0 | 0.2 |
| Triples intentados | 1.0 | 0.7 | 0.5 | 0.1 | 0.2 |
| % triples | 60.0% | 57.1% | 64.3% | 12.5% | 100.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +14%; rebotes: vs defensa fuerte -11%, vs defensa media +5%, vs defensa débil +6%; asistencias: vs defensa fuerte -10%, vs defensa media -5%, vs defensa débil +12%; triples: vs defensa fuerte +27%, vs defensa media +26%, vs defensa débil -45%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 60% | 72% | 67% | 65% |
| pintura | 33% | 50% | 45% | 44% |
| media distancia | 3% | 37% | 41% | 39% |
| triple de esquina | 2% | 46% | 38% | 39% |
| triple frontal | 2% | 35% | 35% | 32% |

#### Isaiah Joe (bases/escoltas) vs Boston Celtics

- Minutos esperados: **32.2** (± 3.0); 99 partidos en la base.
- Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cade Cunningham, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +2%, asistencias -6%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaiah Joe: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en robos: -18% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 robos?** (línea 0.5; 32.2 minutos esperados)

En corto:

- La pasó en 12 de 16 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 5 de 7, con 1.6 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.3 balones por partido con él en pista y robó el 16%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 32.2 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 1.4 esta temporada (16 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.7% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -18% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -18%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1, 0, 0 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Javonte Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Paul Reed ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +2%, asistencias -6%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): roba el 14.7% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 31.8 | 26.2 | 19.9 | 19.0 |
| Robos | 1.6 | 1.8 | 1.4 | 0.7 | 1.0 |
| % de las pérdidas del rival que roba | 16.0% | 15.9% | 15.6% | 9.9% | 14.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +11%, vs defensa débil +1%; rebotes: vs defensa fuerte -9%, vs defensa media -3%, vs defensa débil +12%; asistencias: vs defensa fuerte -30%, vs defensa media +23%, vs defensa débil +11%; triples: vs defensa fuerte -17%, vs defensa media +9%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 59% | 38% | 35% | 34% |
| triple de esquina | 17% | 46% | 38% | 36% |
| bajo el aro | 9% | 64% | 67% | 66% |
| pintura | 8% | 48% | 45% | 42% |
| media distancia | 7% | 50% | 41% | 43% |

#### Jayson Tatum (aleros/ala-pívots) vs Detroit Pistons

- Minutos esperados: **36.2** (± 4.0); 48 partidos en la base.
- Su prop más probable hoy: **Jayson Tatum: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra aleros/ala-pívots en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.1 robos?** (línea 0.5; 36.2 minutos esperados)

En corto:

- La pasó en 15 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 21 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 3 de 6, con 0.8 de media (últimos 60 partidos)
- El rival es #14 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.6 balones por partido con él en pista y robó el 12%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 36.2 esperados (titular, ±4.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 13.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +2% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +2%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 10.4% de las pérdidas del rival en pista × 13.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.2 | 36.3 | 35.2 | 33.6 | 37.5 |
| Robos | 1.4 | 1.4 | 1.0 | 1.3 | 0.0 |
| % de las pérdidas del rival que roba | 10.4% | 12.1% | 8.7% | 19.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +2%, vs defensa débil +4%; rebotes: vs defensa fuerte -9%, vs defensa media +9%, vs defensa débil +2%; asistencias: vs defensa fuerte -6%, vs defensa media -1%, vs defensa débil +8%; triples: vs defensa fuerte -31%, vs defensa media +6%, vs defensa débil +20%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 34% | 35% | 32% |
| bajo el aro | 22% | 65% | 67% | 65% |
| pintura | 17% | 42% | 45% | 44% |
| media distancia | 17% | 37% | 41% | 39% |
| triple de esquina | 4% | 36% | 38% | 39% |

## Golden State Warriors @ Milwaukee Bucks

Diferencia esperada: Golden State Warriors por 4.5.

Parte de lesiones: Caris LeVert (Day-To-Day); Myles Turner (Out); Stephen Curry (Day-To-Day); De'Anthony Melton (Day-To-Day); Moses Moody (Out); Jaime Jaquez Jr. (Out); Gui Santos (Day-To-Day); Nate Ament (Day-To-Day); Draymond Green (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| GS | Brandin Podziemski | 17.5 | 17.7 | +3% | 5.4 | -0.3" |
| MIL | Tyler Herro | 19.8 | 20.3 | +1% | 3.4 | +2.4" |
| GS | Yaxel Lendeborg | 19.0 | 17.4 | +2% | 7.3 | +0.5" |
| MIL | Kel'el Ware | 15.3 | 15.1 | +1% | 10.3 | +2.9" |
| GS | Stephen Curry | 26.8 | 28.5 | +3% | 3.8 | -2.3" |
| MIL | Kyle Kuzma | 14.0 | 15.2 | +1% | 4.8 | +0.7" |
| MIL | Ryan Rollins | 14.0 | 15.4 | +1% | 4.3 | +0.4" |
| MIL | Brayden Burries | 14.6 | 14.9 | +2% | 5.8 | +1.4" |
| GS | Draymond Green | 6.3 | 5.1 | +3% | 4.9 | -2.5" |
| GS | De'Anthony Melton | 12.3 | 10.3 | +3% | 4.1 | -2.3" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Brandin Podziemski: más de 0.5 robos** | **67%** | 68% | 65% | 1.2 ± 1.1 | 8/10 | 18/25 | 1, 3 | 1.44 (70%) |
| **Kel'el Ware: más de 0.5 robos** | **64%** | 65% | 63% | 1.0 ± 1.0 | 7/10 | 17/29 | 0, 0 | 1.50 (67%) |
| **Tyler Herro: más de 0.5 robos+tapones** | **64%** | 69% | 57% | 1.1 ± 1.1 | 6/10 | 19/26 | - | 1.66 (60%) |
| **Kel'el Ware: menos de 1.5 triples** | **64%** | 63% | 66% | 1.3 ± 1.1 | 6/10 | 21/29 | 1, 0 | 1.42 (71%) |
| **Yaxel Lendeborg: más de 0.5 robos** | **63%** | 62% | 65% | 1.0 ± 1.0 | 5/10 | 16/27 | - | 1.47 (68%) |
| **Ryan Rollins: menos de 1.5 robos** | **61%** | 61% | 63% | 1.5 ± 1.4 | 6/10 | 21/27 | 1, 0 | 1.48 (68%) |
| **Brayden Burries: menos de 1.5 triples** ⚠️ suplente | **59%** | 59% | 59% | 1.4 ± 1.2 | 7/10 | 21/29 | - | 1.58 (63%) |
| **Tyler Herro: más de 0.5 robos** | **59%** | 57% | 61% | 0.8 ± 0.9 | 4/10 | 16/26 | - | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Brandin Podziemski (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **34.1** (± 3.0); 106 partidos en la base.
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Brandin Podziemski: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 robos?** (línea 0.5; 34.1 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 7 de 8, con 1.4 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.6 balones por partido con él en pista y robó el 10%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- El rival no tiene a Jaime Jaquez Jr. (0.5 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 34.1 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (25 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.5% de las pérdidas del rival en pista × 16.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 3 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 10.5% de las pérdidas del rival en pista × 16.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 34.2 | 33.1 | 28.7 | 24.0 |
| Robos | 1.2 | 1.1 | 1.0 | 1.1 | 2.0 |
| % de las pérdidas del rival que roba | 11.5% | 10.4% | 10.0% | 12.1% | 21.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -2%, vs defensa débil -0%; rebotes: vs defensa fuerte -6%, vs defensa media -1%, vs defensa débil +8%; asistencias: vs defensa fuerte -12%, vs defensa media -6%, vs defensa débil +18%; triples: vs defensa fuerte -7%, vs defensa media -4%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 42% | 35% | 35% | 36% |
| pintura | 21% | 51% | 45% | 43% |
| bajo el aro | 16% | 68% | 67% | 68% |
| media distancia | 13% | 43% | 41% | 43% |
| triple de esquina | 9% | 51% | 38% | 39% |

#### Kel'el Ware (pívots) vs Golden State Warriors

- Minutos esperados: **30.6** (± 3.7); 105 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kel'el Ware: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra pívots en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.0 robos?** (línea 0.5; 30.6 minutos esperados)

En corto:

- La pasó en 17 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 3 de 6, con 1.8 de media (últimos 60 partidos)
- El rival es #8 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.5 balones por partido con él en pista y robó el 15%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.6 esperados (titular, ±3.7).
- ✅ Forma: 0.6 en sus últimos 5, 0.8 esta temporada (29 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.5% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +6% de robos por minuto a pívots (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 11.5% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.2 | 29.3 | 22.7 | 22.5 | 18.5 |
| Robos | 0.6 | 1.1 | 0.8 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 6.8% | 14.7% | 11.7% | 11.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +7%, vs defensa débil +13%; rebotes: vs defensa fuerte -4%, vs defensa media +5%, vs defensa débil +2%; asistencias: vs defensa fuerte -1%, vs defensa media -9%, vs defensa débil +6%; triples: vs defensa fuerte -19%, vs defensa media +0%, vs defensa débil +20%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 48% | 67% | 67% | 70% |
| triple frontal | 27% | 32% | 35% | 34% |
| pintura | 15% | 36% | 45% | 47% |
| triple de esquina | 8% | 43% | 38% | 39% |
| media distancia | 3% | 41% | 41% | 43% |

#### Tyler Herro (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **31.4** (± 3.9); 60 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaime Jaquez Jr. (3 partidos): 29.0 min vs 32.0 con él; pts -8%/min, reb -11%/min
- Su prop más probable hoy: **Tyler Herro: más de 0.5 robos+tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra bases/escoltas en robos+tapones: +4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos+tapones?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 19 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 11 de 13, con 1.2 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 9%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.9).
- ✅ Forma: 0.6 en sus últimos 5, 1.1 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.1% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 0.8% de los tiros de 2 del rival en pista × 42.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ✅ Altura: mide 6'5", 2.4 pulgadas más que los bases/escoltas del rival (+1.8% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaime Jaquez Jr. (3 partidos): 29.0 min vs 32.0 con él; pts -8%/min, reb -11%/min.

- Robos **0.8** (por componentes 0.9 · por tasa por minuto y defensa rival 0.8): roba el 10.1% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- Tapones **0.3** (por componentes 0.3 · por tasa por minuto y defensa rival 0.3): tapona el 0.8% de los tiros de 2 del rival en pista × 42.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.0 | 33.1 | 31.6 | 31.3 | - |
| Robos | 0.2 | 0.7 | 0.8 | 0.7 | - |
| % de las pérdidas del rival que roba | 2.7% | 8.9% | 10.6% | 8.3% | - |
| Tapones | 0.4 | 0.3 | 0.2 | 0.4 | - |
| % de los tiros de 2 del rival que tapona | 1.1% | 0.9% | 0.7% | 0.9% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +14%, vs defensa débil -1%; rebotes: vs defensa fuerte +5%, vs defensa media -24%, vs defensa débil +10%; asistencias: vs defensa fuerte -11%, vs defensa media +14%, vs defensa débil +4%; triples: vs defensa fuerte +6%, vs defensa media -10%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 38% | 35% | 34% |
| pintura | 30% | 49% | 45% | 47% |
| bajo el aro | 17% | 63% | 67% | 70% |
| media distancia | 10% | 36% | 41% | 43% |
| triple de esquina | 7% | 45% | 38% | 39% |

#### Yaxel Lendeborg (aleros/ala-pívots) vs Milwaukee Bucks

- Minutos esperados: **31.3** (± 3.2); 27 partidos en la base.
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Yaxel Lendeborg: más de 0.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra aleros/ala-pívots en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.0 robos?** (línea 0.5; 31.3 minutos esperados)

En corto:

- La pasó en 16 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 3 de 9 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 5 de 5, con 1.4 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.6 balones por partido con él en pista y robó el 9%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- El rival no tiene a Jaime Jaquez Jr. (0.5 robos por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±3.2).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (27 partidos) (línea 0.5).
- ➖ Cómo produce robos: roba el 10.1% de las pérdidas del rival en pista × 16.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +5% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 10.1% de las pérdidas del rival en pista × 16.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 31.9 | 31.8 | - | - |
| Robos | 0.6 | 0.9 | 1.0 | - | - |
| % de las pérdidas del rival que roba | 6.2% | 9.4% | 10.2% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +6%, vs defensa media -23%, vs defensa débil +17%; rebotes: vs defensa fuerte -16%, vs defensa media +8%, vs defensa débil +12%; asistencias: vs defensa fuerte -26%, vs defensa media +4%, vs defensa débil +26%; triples: vs defensa fuerte +22%, vs defensa media -48%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 29% | 48% | 45% | 43% |
| triple frontal | 28% | 33% | 35% | 36% |
| bajo el aro | 26% | 69% | 67% | 68% |
| media distancia | 10% | 29% | 41% | 43% |
| triple de esquina | 8% | 38% | 38% | 39% |

#### Ryan Rollins (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **28.0** (± 6.2); 99 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ryan Rollins: menos de 1.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Golden State Warriors contra bases/escoltas en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.5 robos?** (línea 1.5; 28.0 minutos esperados)

En corto:

- La pasó en 21 de 27 esta temporada (falló con 2, 2, 2, 6)
- Con 24+ minutos (hoy se esperan 28): 5 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 13, con 1.5 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.7 balones por partido con él en pista y robó el 22%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 28 esperados (titular, ±6)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 28.0 esperados (titular, ±6.2).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (27 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 17.9% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +9% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Robos **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): roba el 17.9% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 28.9 | 25.5 | 32.2 | 35.5 |
| Robos | 1.4 | 1.7 | 1.2 | 1.5 | 0.5 |
| % de las pérdidas del rival que roba | 18.9% | 22.1% | 18.2% | 17.4% | 4.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -1%, vs defensa débil +3%; rebotes: vs defensa fuerte -15%, vs defensa media +9%, vs defensa débil +10%; asistencias: vs defensa fuerte -1%, vs defensa media +0%, vs defensa débil +0%; triples: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 39% | 35% | 34% |
| bajo el aro | 23% | 63% | 67% | 70% |
| pintura | 20% | 42% | 45% | 47% |
| media distancia | 13% | 41% | 41% | 43% |
| triple de esquina | 11% | 38% | 38% | 39% |

## Indiana Pacers @ LA Clippers

Diferencia esperada: Indiana Pacers por 5.5.

Parte de lesiones: Aaron Gordon (Out); Brandon Ingram (Day-To-Day); Tyrese Haliburton (Out); Isaiah Jackson (Day-To-Day); Ben Sheppard (Out); Quenton Jackson (Out); Braden Smith (Day-To-Day); Yanic Konan Niederhauser (Out); Johnny Furphy (Out); Bradley Beal (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| IND | Andrew Nembhard | 19.1 | 9.1 | +1% | 3.3 | +0.0" |
| IND | Aaron Nesmith | 15.9 | 15.0 | +2% | 5.0 | +1.0" |
| IND | Pascal Siakam | 19.1 | 20.0 | -1% | 4.9 | +0.2" |
| LAC | Darius Garland | 18.0 | 16.9 | +2% | 2.2 | -3.5" |
| IND | Ivica Zubac | 16.0 | 13.1 | +2% | 10.5 | -0.7" |
| IND | Kelly Oubre Jr. | 14.9 | 15.8 | +2% | 4.5 | +4.0" |
| LAC | Brandon Ingram | 16.1 | 16.7 | +2% | 5.0 | +0.2" |
| LAC | Max Strus | 8.5 | 5.6 | +1% | 4.2 | +0.5" |
| LAC | Brook Lopez | 11.8 | 9.3 | +4% | 5.0 | +0.8" |
| LAC | Keaton Wagler | 12.2 | 11.9 | +2% | 3.4 | +0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Kobe Sanders: menos de 14.5 pts+ast** ⚠️ suplente | **72%** | 86% | 52% | 8.2 ± 5.4 | 10/10 | 22/25 | 8 | 1.80 (56%) |
| **Kobe Sanders: menos de 11.5 puntos** ⚠️ suplente | **72%** | 85% | 52% | 6.6 ± 4.7 | 10/10 | 22/25 | 6 | 1.80 (56%) |
| **Kelly Oubre Jr.: menos de 1.5 asistencias** ⚠️ suplente | **68%** | 70% | 64% | 1.0 ± 1.0 | 6/10 | 16/25 | 2 | 1.46 (69%) |
| **T.J. McConnell: más de 0.5 robos** ⚠️ suplente | **67%** | 71% | 60% | 1.2 ± 1.1 | 9/10 | 12/14 | 0, 0 | 1.52 (66%) |
| **Max Strus: menos de 5.5 rebotes** ⚠️ suplente | **66%** | 72% | 58% | 4.2 ± 2.1 | 7/10 | 16/20 | 7 | 1.61 (62%) |
| **Max Strus: menos de 19.5 pts+reb+ast** ⚠️ suplente | **66%** | 76% | 53% | 15.4 ± 6.2 | 10/10 | 17/20 | 16 | 1.79 (56%) |
| **Aaron Nesmith: menos de 2.5 triples** | **66%** | 69% | 62% | 1.9 ± 1.5 | 6/10 | 17/24 | 4, 0 | 1.50 (67%) |
| **Kelly Oubre Jr.: más de 1.5 robos+tapones** ⚠️ suplente | **65%** | 71% | 56% | 2.6 ± 1.8 | 8/10 | 15/25 | 1 | 1.70 (59%) |

### Fichas de los jugadores destacados

#### Kobe Sanders (bases/escoltas) vs Indiana Pacers

- Minutos esperados: **17.6** (± 8.5); 92 partidos en la base.
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kobe Sanders: menos de 14.5 pts+ast** (72%). Con 80% de probabilidad: más de 3.5 / menos de 12.5.
- Defensa de Indiana Pacers contra bases/escoltas en pts+ast: +1% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 8.2 pts+ast?** (línea 14.5; 17.6 minutos esperados)

En corto:

- La pasó en 22 de 25 esta temporada (falló con 16, 29, 16)
- Con 14+ minutos (hoy se esperan 18): 10 de 10 en sus últimos 15
- Hoy juega más que de costumbre (18 min frente a 14): con 14+ minutos, esta temporada y la pasada, la pasó 54 de 64 (84%)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 13 de 16, con 10.7 de media (últimos 60 partidos)
- El rival es #7 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (39% de sus tiros, 36% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #16 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -1% frente a la media)
- Puntería: en sus últimos 10 metió el 87% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 51% (44% de acierto), creado 19% (25% de acierto), penetración 13% (25% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.09 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.5 tiros de campo y 0.9 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 11.3 puntos por partido al contraataque (#28 de 30, #1 = el que más); él anota 0.6 así por partido (ajuste aplicado -3.6%)
- El rival no tiene a Tyrese Haliburton (27.8 pts+ast por partido)
- Minutos: 18 esperados (suplente, ±9)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 17.6 esperados (suplente, ±8.5).
- ✅ Forma: 6.4 en sus últimos 5, 8.1 esta temporada (25 partidos), 8.9 la temporada pasada (línea 14.5).
- ➖ Cómo produce puntos: 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- ➖ Cómo produce asistencias: asiste el 12.0% de las canastas de sus compañeros en pista × 12.7 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +3% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'8", 3.5 pulgadas más que los bases/escoltas del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Tyrese Haliburton (titular); +1.6% en esta estadística.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables, muy lejos de la casa, viene fallando tiros que suele meter.
- Puntos **6.6** (por componentes 6.8 · por tasa por minuto y defensa rival 6.5): 5.5 tiros de campo (su ritmo 10.7 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 39% de sus tiros al 36% (rival concede 34%, liga 35%); pintura 18% de sus tiros al 41% (rival concede 48%, liga 45%); triple de esquina 16% de sus tiros al 43% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 69% (rival concede 67%, liga 67%); media distancia 10% de sus tiros al 37% (rival concede 42%, liga 41%)] + 0.9 tiros libres × 86%.
- Asistencias **1.7** (por componentes 1.5 · por tasa por minuto y defensa rival 1.5): asiste el 12.0% de las canastas de sus compañeros en pista × 12.7 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.0 | 14.1 | 18.8 | 20.2 | 21.0 |
| Puntos | 5.8 | 4.2 | 6.4 | 7.4 | 6.0 |
| Tiros de campo intentados | 4.8 | 4.0 | 5.6 | 5.7 | 5.0 |
| % tiros de campo | 45.8% | 37.5% | 39.0% | 46.7% | 40.0% |
| Triples intentados | 2.8 | 2.4 | 3.4 | 3.0 | 4.0 |
| % triples | 50.0% | 41.7% | 36.5% | 40.9% | 50.0% |
| Tiros libres intentados | 0.0 | 0.2 | 0.8 | 1.0 | 0.0 |
| % tiros libres | - | 100.0% | 100.0% | 82.6% | - |
| Jugadas que usa por 36 min | 11.9 | 11.5 | 13.3 | 13.1 | 12.0 |
| Asistencias | 0.6 | 0.5 | 1.7 | 1.7 | 2.0 |
| % de las canastas de compañeros que asiste | 5.1% | 4.8% | 12.2% | 10.6% | 9.7% |
| Pérdidas por jugada | 14.3% | 8.9% | 13.8% | 16.4% | 28.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +5%, vs defensa débil +5%; rebotes: vs defensa fuerte -11%, vs defensa media +11%, vs defensa débil -1%; asistencias: vs defensa fuerte -4%, vs defensa media -11%, vs defensa débil +13%; triples: vs defensa fuerte -15%, vs defensa media +17%, vs defensa débil -5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 36% | 35% | 34% |
| pintura | 18% | 41% | 45% | 48% |
| triple de esquina | 16% | 43% | 38% | 39% |
| bajo el aro | 16% | 69% | 67% | 67% |
| media distancia | 10% | 37% | 41% | 42% |

#### Kelly Oubre Jr. (bases/escoltas) vs LA Clippers

- Minutos esperados: **28.7** (± 4.4); 85 partidos en la base.
- sin Tyrese Haliburton (17 partidos): 25.8 min vs 27.1 con él; reb +11%/min, ast -25%/min
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kelly Oubre Jr.: menos de 1.5 asistencias** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en asistencias: +1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 asistencias?** (línea 1.5; 28.7 minutos esperados)

En corto:

- La pasó en 16 de 25 esta temporada (falló con 2, 2, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 14 de 19 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 5 de 11, con 1.8 de media (últimos 60 partidos)
- El rival es #16 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 104% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.9%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- El rival no tiene a Aaron Gordon (3.0 asistencias por partido)
- Minutos: 29 esperados (suplente, ±4)

Razonamiento (1 factores a favor, 3 en contra):

- ❌ Minutos: 28.7 esperados (suplente, ±4.4).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (25 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 6.6% de las canastas de sus compañeros en pista × 19.6 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Aaron Gordon (titular); +1.5% en esta estadística.
- ⚠️ sin Tyrese Haliburton (17 partidos): 25.8 min vs 27.1 con él; reb +11%/min, ast -25%/min.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): asiste el 6.6% de las canastas de sus compañeros en pista × 19.6 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 28.7 | 26.2 | 31.8 | 35.0 |
| Asistencias | 0.8 | 1.0 | 1.0 | 1.5 | 2.0 |
| % de las canastas de compañeros que asiste | 3.4% | 4.5% | 5.1% | 6.5% | 7.0% |
| Pérdidas por jugada | 5.5% | 5.5% | 6.8% | 9.7% | 7.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +15%, vs defensa débil -0%; rebotes: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +10%; asistencias: vs defensa fuerte -17%, vs defensa media +22%, vs defensa débil +11%; triples: vs defensa fuerte -22%, vs defensa media +14%, vs defensa débil +25%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 28% | 67% | 67% | 70% |
| triple frontal | 24% | 31% | 35% | 36% |
| pintura | 22% | 47% | 45% | 45% |
| triple de esquina | 21% | 40% | 38% | 39% |
| media distancia | 4% | 44% | 41% | 40% |

#### T.J. McConnell (bases/escoltas) vs LA Clippers

- Minutos esperados: **16.1** (± 3.0); 70 partidos en la base.
- sin Tyrese Haliburton (10 partidos): 14.2 min vs 16.5 con él; reb +12%/min, ast -14%/min
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **T.J. McConnell: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos: +9% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 robos?** (línea 0.5; 16.1 minutos esperados)

En corto:

- La pasó en 12 de 14 esta temporada (falló con 0, 0)
- Con 12+ minutos (hoy se esperan 16): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 12+ minutos: 11 de 16, con 0.8 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.6 balones por partido con él en pista y robó el 20%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Aaron Gordon (0.7 robos por partido)
- Minutos: 16 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 16.1 esperados (suplente, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (14 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 18.8% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +9%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Tyrese Haliburton (10 partidos): 14.2 min vs 16.5 con él; reb +12%/min, ast -14%/min.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Robos **1.2** (por componentes 0.9 · por tasa por minuto y defensa rival 1.3): roba el 18.8% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 16.4 | 16.0 | 14.9 | 17.2 | 14.5 |
| Robos | 1.4 | 1.3 | 1.2 | 1.0 | 0.0 |
| % de las pérdidas del rival que roba | 17.5% | 19.7% | 20.5% | 20.1% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -4%, vs defensa débil +2%; rebotes: vs defensa fuerte +11%, vs defensa media -14%, vs defensa débil -9%; asistencias: vs defensa fuerte -8%, vs defensa media -1%, vs defensa débil +11%; triples: vs defensa fuerte +0%, vs defensa media -64%, vs defensa débil +79%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 38% | 51% | 45% | 45% |
| media distancia | 35% | 48% | 41% | 40% |
| bajo el aro | 17% | 68% | 67% | 70% |
| triple frontal | 8% | 31% | 35% | 36% |
| triple de esquina | 2% | 41% | 38% | 39% |

#### Max Strus (bases/escoltas) vs Indiana Pacers

- Minutos esperados: **24.0** (± 3.0); 47 partidos en la base.
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Max Strus: menos de 5.5 rebotes** (66%). Con 80% de probabilidad: más de 1.5 / menos de 6.5.
- Defensa de Indiana Pacers contra bases/escoltas en rebotes: +5% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 4.2 rebotes?** (línea 5.5; 24.0 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 9, 6, 6, 6)
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 19 de 24 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 8 de 14, con 5.4 de media (últimos 60 partidos)
- El rival es #6 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- El rival es #2 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #21 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 23.4 tiros fallados del rival y 27.1 de su equipo por partido; se queda el 16% y el 3%; el rival falla 46.4 tiros por partido (#26 de 30, #1 = el que más falla)
- El rival no tiene a Tyrese Haliburton (3.4 rebotes por partido)
- Minutos: 24 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 24.0 esperados (suplente, ±3.0).
- ✅ Forma: 4.4 en sus últimos 5, 4.0 esta temporada (20 partidos), 5.0 la temporada pasada (línea 5.5).
- ➖ Cómo produce rebotes: defensivos 3.1 = captura el 13.5% de los fallos del rival en pista × 46.1 fallos esperados del rival (liga 46.9) × 50% del partido; ofensivos 0.8 = 3.7% de los fallos de su equipo × 44.0.
- ❌ Defensa: el rival concede +5% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 7 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Rebotes **4.2** (por componentes 3.9 · por tasa por minuto y defensa rival 4.4): defensivos 3.1 = captura el 13.5% de los fallos del rival en pista × 46.1 fallos esperados del rival (liga 46.9) × 50% del partido; ofensivos 0.8 = 3.7% de los fallos de su equipo × 44.0.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.0 | 24.2 | 24.2 | 25.0 | 31.0 |
| Rebotes | 4.4 | 4.7 | 4.0 | 5.0 | 7.0 |
| % de los fallos del rival que captura | 18.7% | 16.2% | 13.4% | 15.5% | 21.9% |
| % de los fallos de su equipo que captura | 1.7% | 3.3% | 3.7% | 4.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media +7%, vs defensa débil +10%; rebotes: vs defensa fuerte -7%, vs defensa media -9%, vs defensa débil +15%; asistencias: vs defensa fuerte +3%, vs defensa media -8%, vs defensa débil -1%; triples: vs defensa fuerte -15%, vs defensa media +6%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 59% | 35% | 35% | 34% |
| bajo el aro | 16% | 59% | 67% | 67% |
| triple de esquina | 14% | 37% | 38% | 39% |
| pintura | 10% | 33% | 45% | 48% |
| media distancia | 1% | 41% | 41% | 42% |

#### Aaron Nesmith (bases/escoltas) vs LA Clippers

- Minutos esperados: **34.2** (± 4.2); 67 partidos en la base.
- sin Tyrese Haliburton (17 partidos): 29.9 min vs 25.7 con él; reb +16%/min
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Aaron Nesmith: menos de 2.5 triples** (66%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de LA Clippers contra bases/escoltas en triples: +5% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.9 triples?** (línea 2.5; 34.2 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 3, 3, 6, 3)
- Con 30+ minutos (hoy se esperan 34): 6 de 9 en sus últimos 15
- Hoy juega más que de costumbre (34 min frente a 31): con 30+ minutos, esta temporada y la pasada, la pasó 17 de 34 (50%)
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 3 de 7, con 2.7 de media (últimos 60 partidos)
- El rival es #6 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 34% de acierto); el rival es #6 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 44% (37% de acierto), penetración 36% (59% de acierto), creado 16% (32% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.9 triples intentados esperados al 36%
- El rival no tiene a Aaron Gordon (0.6 triples por partido)
- Minutos: 34 esperados (titular, ±4)

Razonamiento (1 factores a favor, 3 en contra):

- ✅ Minutos: 34.2 esperados (titular, ±4.2).
- ❌ Forma: 3.2 en sus últimos 5, 1.8 esta temporada (24 partidos), 2.3 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 4.9 triples intentados (su ritmo 6.6 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.
- ❌ Defensa: el rival concede +7% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 4, 0 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Aaron Gordon (titular); +1.7% en esta estadística.
- ⚠️ sin Tyrese Haliburton (17 partidos): 29.9 min vs 25.7 con él; reb +16%/min.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.9** (por componentes 1.8 · por tasa por minuto y defensa rival 1.9): 4.9 triples intentados (su ritmo 6.6 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 31.0 | 28.7 | 29.7 | 27.5 |
| Triples anotados | 3.2 | 2.2 | 1.8 | 2.3 | 2.0 |
| Triples intentados | 5.6 | 5.3 | 5.2 | 6.2 | 4.5 |
| % triples | 57.1% | 41.5% | 33.3% | 37.3% | 44.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +8%; rebotes: vs defensa fuerte -2%, vs defensa media -2%, vs defensa débil +4%; asistencias: vs defensa fuerte -4%, vs defensa media -4%, vs defensa débil +7%; triples: vs defensa fuerte -3%, vs defensa media -5%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 34% | 35% | 36% |
| triple de esquina | 18% | 38% | 38% | 39% |
| bajo el aro | 18% | 59% | 67% | 70% |
| pintura | 18% | 44% | 45% | 45% |
| media distancia | 11% | 40% | 41% | 40% |
