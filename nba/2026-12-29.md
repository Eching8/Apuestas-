# Props NBA 2026-12-29

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 56 de 21
- ✅ Props de línea principal: muestra: 1350 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 63.9% vs prometido 68.4%
- ✅ Picks seguros: muestra: 914 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 85.9% vs prometido 86.1%
- ⬜ Props con cuota: beneficio positivo: -39.27 u en 1350
- ✅ Combinadas: muestra: 456 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 37.5% vs prometido 35.3%

## Seguimiento: combinadas de prueba del 2026-12-28

Ganadas 1 de 6 liquidadas.

**Combinada segura B (principales)** — ❌ perdida (prob. 32%, cuota 2.98)
  - ✅ Rudy Gobert: menos de 1.5 tapones → 0
  - ❌ Derrick White: más de 0.5 robos → 0
  - ✅ Devin Booker: más de 0.5 robos → 1

**Segura cuota 2+** — ❌ perdida (prob. 48%, cuota 2.08)
  - ✅ Rudy Gobert: menos de 1.5 tapones → 0
  - ❌ Derrick White: más de 0.5 robos → 0

**Segura cuota 3+** — ❌ perdida (prob. 31%, cuota 3.13)
  - ✅ Rudy Gobert: menos de 1.5 tapones → 0
  - ❌ Derrick White: más de 0.5 robos → 0
  - ✅ Miles Bridges: más de 0.5 robos → 1

**Bet builder (Golden State Warriors @ Phoenix Suns)** — ✅ GANADA (prob. 47%)
  - ✅ Devin Booker: más de 3.5 asistencias → 4
  - ✅ Collin Gillespie: más de 1.5 triples → 2
  - ✅ Miles Bridges: más de 0.5 triples → 1

**Bet builder (New Orleans Pelicans @ Toronto Raptors)** — ❌ perdida (prob. 41%)
  - ✅ Jeremiah Fears: más de 3.5 asistencias → 6
  - ✅ Zion Williamson: más de 1.5 asistencias → 2
  - ❌ Yves Missi: más de 4.5 rebotes → 2

**Doble de bet builders** — ❌ perdida (prob. 19%)
  - ✅ Devin Booker: más de 3.5 asistencias → 4
  - ✅ Collin Gillespie: más de 1.5 triples → 2
  - ✅ Miles Bridges: más de 0.5 triples → 1
  - ✅ Jeremiah Fears: más de 3.5 asistencias → 6
  - ✅ Zion Williamson: más de 1.5 asistencias → 2
  - ❌ Yves Missi: más de 4.5 rebotes → 2

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 27 | 13 | 48% | 61% | - |
| Bet builder | 188 | 83 | 44% | 41% | - |
| Segura cuota 10+ | 12 | 1 | 8% | 13% | -1.31 u en 12 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 46 | 27 | 59% | 48% | +11.48 u en 46 |
| Segura cuota 3+ | 39 | 16 | 41% | 34% | +10.95 u en 39 |
| Segura cuota 5+ | 30 | 4 | 13% | 22% | -9.19 u en 30 |
| Doble de bet builders | 42 | 9 | 21% | 21% | - |
| Combinada segura B (principales) | 46 | 17 | 37% | 27% | +13.30 u en 46 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Chicago Bulls @ Atlanta Hawks + Philadelphia 76ers @ Sacramento Kings

Probabilidad de acertar los dos bet builders: **25%** (1 de cada 4); cuota justa **4.07**.

**Chicago Bulls @ Atlanta Hawks** — acertar las 4: **51%**, cuota justa 1.95

- Onyeka Okongwu 2+ asistencias (81%; esperado 3.4; últ. 10: 10/10)
- Nickeil Alexander-Walker 2+ triples (76%; esperado 3.4; últ. 10: 6/10)
- Matas Buzelis 1+ triples (82%; esperado 2.0; últ. 10: 9/10)

**Philadelphia 76ers @ Sacramento Kings** — acertar las 4: **48%**, cuota justa 2.09

- Darius Acuff Jr. 2+ triples (73%; esperado 2.9; últ. 10: 8/10)
- VJ Edgecombe 1+ triples (79%; esperado 1.8; últ. 10: 8/10)
- De'Andre Hunter 1+ triples (82%; esperado 2.0; últ. 10: 10/10)

**Orlando Magic @ Charlotte Hornets** — acertar las 4: **40%**, cuota justa 2.50

- Tristan da Silva 2+ triples (72%; esperado 2.6; últ. 10: 8/10)
- Brandon Miller 2+ triples (78%; esperado 3.2; últ. 10: 8/10)
- Jalen Suggs 1+ triples (83%; esperado 1.9; últ. 10: 10/10)
- Ryan Kalkbrenner 4+ rebotes (85%; esperado 7.7; últ. 10: 8/10)

**Brooklyn Nets @ Portland Trail Blazers** — acertar las 4: **33%**, cuota justa 2.99

- Mikel Brown Jr. 3+ asistencias (74%; esperado 4.0; últ. 10: 9/10)
- Toumani Camara 12+ puntos (76%; esperado 17.0; últ. 10: 9/10)
- Deni Avdija 5+ asistencias (77%; esperado 6.8; últ. 10: 8/10)
- Julius Randle 1+ triples (76%; esperado 1.6; últ. 10: 9/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Orlando Magic @ Charlotte Hornets | **Naz Reid: más de 26.5 pts+reb+ast** | **79%** | 1.27 | 34.8 | 7/10 |
| Brooklyn Nets @ Portland Trail Blazers | **Deni Avdija: más de 4.5 asistencias** | **77%** | 1.30 | 6.8 | 8/10 |
| San Antonio Spurs @ Memphis Grizzlies | **Victor Wembanyama: más de 39.5 pts+reb+ast** | **75%** | 1.33 | 47.2 | 10/10 |
| Miami Heat @ Dallas Mavericks | **Daniel Gafford: más de 6.5 rebotes** | **75%** | 1.33 | 9.3 | 9/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **61%** |
| 3 | **46%** |
| 4 | **34%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Brooklyn Nets @ Portland Trail Blazers | **Day'Ron Sharpe: más de 0.5 tapones**<br>el rival concede +19% de tapones por minuto a pívots (defensa débil); ajuste aplicado +19% | **69%** | 1.48 | 8/10 | 22/31 |
| Houston Rockets @ Los Angeles Lakers | **Jake LaRavia: más de 0.5 robos**<br>el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14% | **68%** | 1.44 | 7/10 | 22/31 |
| LA Clippers @ Indiana Pacers | **Andrew Nembhard: más de 0.5 robos**<br>el rival concede +8% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +8% | **67%** | 1.47 | 8/10 | 19/28 |
| Milwaukee Bucks @ Oklahoma City Thunder | **Brayden Burries: menos de 10.5 reb+ast**<br>el rival concede -1% de rebotes por minuto a bases/escoltas (defensa media); ajuste aplicado -2% | **66%** | 1.83 | 9/10 | 26/33 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **47%** | 2.12 |
| 3 | **31%** | 3.11 |
| 4 | **21%** | 5.68 |

**Day'Ron Sharpe: más de 0.5 tapones** (69%):

- La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
- Oportunidades de tapón (últimos 10): 28.5 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
- El rival es #27 de 30 en tiros de 2 por partido (#1 = el que más; 46.0)
- El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
- Minutos: 28 esperados (titular, ±3)

**Jake LaRavia: más de 0.5 robos** (68%):

- La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 13, con 2.1 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 17%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 27 esperados (titular, ±6)

**Andrew Nembhard: más de 0.5 robos** (67%):

- La pasó en 19 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 15 de 19, con 1.0 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 15%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- Minutos: 30 esperados (titular, ±4)

**Brayden Burries: menos de 10.5 reb+ast** (66%):

- La pasó en 26 de 33 esta temporada (falló con 12, 12, 14, 12)
- Con 28+ minutos (hoy se esperan 32): 4 de 6 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 14 (últimos 40 partidos)
- El rival es #17 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #5 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 26.9 tiros fallados del rival y 30.5 de su equipo por partido; se queda el 11% y el 7%; el rival falla 48.1 tiros por partido (#12 de 30, #1 = el que más falla)
- Minutos: 32 esperados (titular, ±5)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Brooklyn Nets @ Portland Trail Blazers | **Day'Ron Sharpe: más de 0.5 tapones** | **69%** | 73% | 65% | 1.3 ± 1.2 | 8/10 | 22/31 | - | 1.48 (68%) |
| Brooklyn Nets @ Portland Trail Blazers | **Deni Avdija: más de 0.5 robos** | **68%** | 71% | 64% | 1.3 ± 1.1 | 7/10 | 20/30 | 1, 1, 1 | 1.49 (67%) |
| Houston Rockets @ Los Angeles Lakers | **Jake LaRavia: más de 0.5 robos** | **68%** | 69% | 66% | 1.4 ± 1.4 | 7/10 | 22/31 | 1, 0, 0, 0, 1 | 1.44 (69%) |
| Houston Rockets @ Los Angeles Lakers | **Walker Kessler: más de 1.5 tapones** | **67%** | 71% | 60% | 2.5 ± 1.6 | 9/10 | 21/31 | 2 | 1.54 (65%) |
| LA Clippers @ Indiana Pacers | **Andrew Nembhard: más de 0.5 robos** | **67%** | 68% | 65% | 1.0 ± 1.0 | 8/10 | 19/28 | 0, 1, 1 | 1.47 (68%) |
| LA Clippers @ Indiana Pacers | **Andrew Nembhard: más de 0.5 robos+tapones** | **66%** | 71% | 58% | 1.1 ± 1.1 | 8/10 | 20/28 | 0, 2, 1 | 1.65 (60%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Brayden Burries: menos de 10.5 reb+ast** | **66%** | 75% | 52% | 8.4 ± 3.2 | 9/10 | 26/33 | 12 | 1.83 (55%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Brayden Burries: menos de 6.5 rebotes** | **65%** | 72% | 54% | 4.9 ± 2.4 | 7/10 | 21/33 | 7 | 1.71 (58%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Kel'el Ware: menos de 1.5 tapones** | **65%** | 69% | 58% | 1.0 ± 1.1 | 8/10 | 20/33 | 1, 1, 0 | 1.60 (62%) |
| LA Clippers @ Indiana Pacers | **Keaton Wagler: menos de 3.5 asistencias** | **64%** | 70% | 56% | 2.7 ± 1.8 | 8/10 | 20/30 | 2 | 1.67 (60%) |
| San Antonio Spurs @ Memphis Grizzlies | **Zach Edey: menos de 1.5 tapones** | **64%** | 66% | 61% | 1.2 ± 1.2 | 7/10 | 18/28 | 0, 1, 2 | 1.54 (65%) |
| San Antonio Spurs @ Memphis Grizzlies | **Stephon Castle: más de 1.5 triples** | **64%** | 67% | 59% | 2.3 ± 1.5 | 7/10 | 25/34 | 2, 0, 2 | 1.61 (62%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.12, probabilidad de acertar todas **47%** (1 de cada 2)

- Day'Ron Sharpe: más de 0.5 tapones (69%, cuota 1.48) — Brooklyn Nets @ Portland Trail Blazers — 4 factores a favor, 1 en contra
  - La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
  - Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
  - El rival es #2 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
  - Oportunidades de tapón (últimos 10): 28.5 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
  - El rival es #27 de 30 en tiros de 2 por partido (#1 = el que más; 46.0)
  - El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
  - Minutos: 28 esperados (titular, ±3)
- Jake LaRavia: más de 0.5 robos (68%, cuota 1.44) — Houston Rockets @ Los Angeles Lakers — 4 factores a favor, 0 en contra
  - La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
  - Con 23+ minutos (hoy se esperan 27): 10 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 13, con 2.1 de media (últimos 60 partidos)
  - El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 17%
  - El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
  - Minutos: 27 esperados (titular, ±6)

**Segura, cuota 3+ (2 patas):** cuota 3.02, probabilidad de acertar todas **43%** (1 de cada 2)

- Andrew Nembhard: más de 0.5 robos+tapones (66%, cuota 1.65) — LA Clippers @ Indiana Pacers — 5 factores a favor, 0 en contra
  - La pasó en 20 de 28 esta temporada (falló con 0, 0, 0, 0)
  - Con 26+ minutos (hoy se esperan 30): 12 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 26+ minutos: 16 de 19, con 1.2 de media (últimos 60 partidos)
  - El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 15%
  - El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
  - Minutos: 30 esperados (titular, ±4)
- Brayden Burries: menos de 10.5 reb+ast (66%, cuota 1.83) — Milwaukee Bucks @ Oklahoma City Thunder — 4 factores a favor, 1 en contra
  - La pasó en 26 de 33 esta temporada (falló con 12, 12, 14, 12)
  - Con 28+ minutos (hoy se esperan 32): 4 de 6 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 14 (últimos 40 partidos)
  - El rival es #17 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
  - El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #5 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 26.9 tiros fallados del rival y 30.5 de su equipo por partido; se queda el 11% y el 7%; el rival falla 48.1 tiros por partido (#12 de 30, #1 = el que más falla)
  - Minutos: 32 esperados (titular, ±5)

**Segura, cuota 5+ (4 patas):** cuota 5.68, probabilidad de acertar todas **21%** (1 de cada 5)

- Day'Ron Sharpe: más de 0.5 tapones (69%, cuota 1.48) — Brooklyn Nets @ Portland Trail Blazers — 4 factores a favor, 1 en contra
  - La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
  - Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
  - El rival es #2 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
  - Oportunidades de tapón (últimos 10): 28.5 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
  - El rival es #27 de 30 en tiros de 2 por partido (#1 = el que más; 46.0)
  - El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
  - Minutos: 28 esperados (titular, ±3)
- Jake LaRavia: más de 0.5 robos (68%, cuota 1.44) — Houston Rockets @ Los Angeles Lakers — 4 factores a favor, 0 en contra
  - La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
  - Con 23+ minutos (hoy se esperan 27): 10 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 13, con 2.1 de media (últimos 60 partidos)
  - El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 17%
  - El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
  - Minutos: 27 esperados (titular, ±6)
- Andrew Nembhard: más de 0.5 robos (67%, cuota 1.47) — LA Clippers @ Indiana Pacers — 5 factores a favor, 0 en contra
  - La pasó en 19 de 28 esta temporada (falló con 0, 0, 0, 0)
  - Con 26+ minutos (hoy se esperan 30): 12 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 26+ minutos: 15 de 19, con 1.0 de media (últimos 60 partidos)
  - El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 15%
  - El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
  - Minutos: 30 esperados (titular, ±4)
- Brayden Burries: menos de 10.5 reb+ast (66%, cuota 1.83) — Milwaukee Bucks @ Oklahoma City Thunder — 4 factores a favor, 1 en contra
  - La pasó en 26 de 33 esta temporada (falló con 12, 12, 14, 12)
  - Con 28+ minutos (hoy se esperan 32): 4 de 6 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 14 (últimos 40 partidos)
  - El rival es #17 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
  - El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #5 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 26.9 tiros fallados del rival y 30.5 de su equipo por partido; se queda el 11% y el 7%; el rival falla 48.1 tiros por partido (#12 de 30, #1 = el que más falla)
  - Minutos: 32 esperados (titular, ±5)

**Segura, cuota 10+ (5 patas):** cuota 10.30, probabilidad de acertar todas **13%** (1 de cada 8)

- Day'Ron Sharpe: más de 0.5 tapones (69%, cuota 1.48) — Brooklyn Nets @ Portland Trail Blazers — 4 factores a favor, 1 en contra
  - La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
  - Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
  - El rival es #2 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
  - Oportunidades de tapón (últimos 10): 28.5 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
  - El rival es #27 de 30 en tiros de 2 por partido (#1 = el que más; 46.0)
  - El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
  - Minutos: 28 esperados (titular, ±3)
- Jake LaRavia: más de 0.5 robos (68%, cuota 1.44) — Houston Rockets @ Los Angeles Lakers — 4 factores a favor, 0 en contra
  - La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
  - Con 23+ minutos (hoy se esperan 27): 10 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 13, con 2.1 de media (últimos 60 partidos)
  - El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 17%
  - El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
  - Minutos: 27 esperados (titular, ±6)
- Andrew Nembhard: más de 0.5 robos+tapones (66%, cuota 1.65) — LA Clippers @ Indiana Pacers — 5 factores a favor, 0 en contra
  - La pasó en 20 de 28 esta temporada (falló con 0, 0, 0, 0)
  - Con 26+ minutos (hoy se esperan 30): 12 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 26+ minutos: 16 de 19, con 1.2 de media (últimos 60 partidos)
  - El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 15%
  - El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
  - Minutos: 30 esperados (titular, ±4)
- Brayden Burries: menos de 10.5 reb+ast (66%, cuota 1.83) — Milwaukee Bucks @ Oklahoma City Thunder — 4 factores a favor, 1 en contra
  - La pasó en 26 de 33 esta temporada (falló con 12, 12, 14, 12)
  - Con 28+ minutos (hoy se esperan 32): 4 de 6 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 14 (últimos 40 partidos)
  - El rival es #17 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
  - El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #5 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 26.9 tiros fallados del rival y 30.5 de su equipo por partido; se queda el 11% y el 7%; el rival falla 48.1 tiros por partido (#12 de 30, #1 = el que más falla)
  - Minutos: 32 esperados (titular, ±5)
- Stephon Castle: más de 1.5 triples (64%, cuota 1.61) — San Antonio Spurs @ Memphis Grizzlies — 5 factores a favor, 0 en contra
  - La pasó en 25 de 34 esta temporada (falló con 1, 0, 1, 0)
  - Con 28+ minutos (hoy se esperan 32): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en triples a bases/escoltas: 6 de 8 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 28+ minutos: 9 de 18, con 2.0 de media (últimos 60 partidos)
  - El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
  - Su zona principal es triple frontal (29% de sus tiros, 36% de acierto); el rival es #28 de 30 en acierto que deja ahí (33%, liga 35%)
  - Cómo tira (últimos 15): recibe y tira 38% (40% de acierto), penetración 31% (55% de acierto), creado 24% (31% de acierto); en recibe y tira el rival es #26 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
  - Oportunidades: 6.2 triples intentados esperados al 35%
  - Minutos: 32 esperados (titular, ±3)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Orlando Magic @ Charlotte Hornets | Naz Reid | **más de 26.5 pts+reb+ast** | **79%** | 1.27 | 34.8 | 7/10 |
| Brooklyn Nets @ Portland Trail Blazers | Deni Avdija | **más de 4.5 asistencias** | **77%** | 1.30 | 6.8 | 8/10 |
| Brooklyn Nets @ Portland Trail Blazers | Toumani Camara | **más de 11.5 puntos** | **76%** | 1.31 | 17.0 | 9/10 |
| Brooklyn Nets @ Portland Trail Blazers | Toumani Camara | **más de 18.5 pts+reb+ast** | **76%** | 1.32 | 24.5 | 9/10 |
| Orlando Magic @ Charlotte Hornets | Naz Reid | **más de 6.5 rebotes** | **75%** | 1.33 | 9.2 | 9/10 |
| San Antonio Spurs @ Memphis Grizzlies | Victor Wembanyama | **más de 39.5 pts+reb+ast** | **75%** | 1.33 | 47.2 | 10/10 |
| Miami Heat @ Dallas Mavericks | Daniel Gafford | **más de 6.5 rebotes** | **75%** | 1.33 | 9.3 | 9/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Chicago Bulls @ Atlanta Hawks | **Patrick Williams: más de 0.5 robos+tapones** ⚠️ suplente | **79%** | 88% | 66% | 2.4 ± 1.6 | 7/10 | 18/22 | 2, 1, 0 | 1.44 (70%) |
| Chicago Bulls @ Atlanta Hawks | **Patrick Williams: más de 4.5 puntos** ⚠️ suplente | **73%** | 81% | 60% | 8.5 ± 3.9 | 8/10 | 16/22 | 13, 0, 4 | 1.58 (63%) |
| LA Clippers @ Indiana Pacers | **Aaron Gordon: menos de 1.5 triples** | **71%** | 77% | 63% | 0.9 ± 1.0 | 9/10 | 22/27 | 0 | 1.50 (67%) |
| Chicago Bulls @ Atlanta Hawks | **Patrick Williams: más de 0.5 triples** ⚠️ suplente | **71%** | 77% | 61% | 1.6 ± 1.3 | 9/10 | 15/22 | 4, 0, 0 | 1.55 (65%) |
| Brooklyn Nets @ Portland Trail Blazers | **Day'Ron Sharpe: más de 0.5 tapones** | **69%** | 73% | 65% | 1.3 ± 1.2 | 8/10 | 22/31 | - | 1.48 (68%) |
| San Antonio Spurs @ Memphis Grizzlies | **Cam Spencer: más de 0.5 robos** | **69%** | 73% | 64% | 1.3 ± 1.1 | 9/10 | 20/34 | 2, 0, 1, 0, 0 | 1.47 (68%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Ousmane Dieng: menos de 1.5 triples** ⚠️ suplente | **68%** | 71% | 64% | 1.0 ± 1.0 | 9/10 | 16/22 | 3, 3 | 1.47 (68%) |
| Brooklyn Nets @ Portland Trail Blazers | **Deni Avdija: más de 0.5 robos** | **68%** | 71% | 64% | 1.3 ± 1.1 | 7/10 | 20/30 | 1, 1, 1 | 1.49 (67%) |
| Philadelphia 76ers @ Sacramento Kings | **Jaylen Brown: más de 0.5 robos** | **68%** | 70% | 65% | 1.1 ± 1.1 | 8/10 | 18/21 | 0 | 1.45 (69%) |
| Houston Rockets @ Los Angeles Lakers | **Jake LaRavia: más de 0.5 robos** | **68%** | 69% | 66% | 1.4 ± 1.4 | 7/10 | 22/31 | 1, 0, 0, 0, 1 | 1.44 (69%) |
| Miami Heat @ Dallas Mavericks | **Bam Adebayo: menos de 1.5 triples** | **67%** | 68% | 65% | 1.0 ± 1.1 | 5/10 | 22/32 | 0, 1, 0 | 1.44 (69%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Ousmane Dieng: más de 3.5 asistencias** ⚠️ suplente | **67%** | 77% | 52% | 6.1 ± 2.9 | 8/10 | 11/22 | 9, 6 | 1.83 (55%) |
| Brooklyn Nets @ Portland Trail Blazers | **Ja Morant: menos de 1.5 robos** | **67%** | 69% | 64% | 1.2 ± 1.1 | 6/10 | 11/16 | 0 | 1.46 (69%) |
| Orlando Magic @ Charlotte Hornets | **Ryan Kalkbrenner: más de 4.5 puntos** | **67%** | 79% | 48% | 8.9 ± 3.8 | 6/10 | 17/30 | 7, 2, 13, 10 | 1.95 (51%) |
| Houston Rockets @ Los Angeles Lakers | **Walker Kessler: más de 1.5 tapones** | **67%** | 71% | 60% | 2.5 ± 1.6 | 9/10 | 21/31 | 2 | 1.54 (65%) |
| Orlando Magic @ Charlotte Hornets | **Naz Reid: más de 0.5 robos** | **67%** | 70% | 61% | 1.2 ± 1.1 | 7/10 | 19/30 | 1, 3, 0 | 1.56 (64%) |
| LA Clippers @ Indiana Pacers | **Andrew Nembhard: más de 0.5 robos** | **67%** | 68% | 65% | 1.0 ± 1.0 | 8/10 | 19/28 | 0, 1, 1 | 1.47 (68%) |
| Orlando Magic @ Charlotte Hornets | **Ryan Kalkbrenner: más de 9.5 pts+reb** | **67%** | 79% | 48% | 16.5 ± 6.0 | 6/10 | 16/30 | 16, 5, 18, 19 | 1.96 (51%) |
| LA Clippers @ Indiana Pacers | **Aaron Gordon: menos de 14.5 puntos** | **66%** | 76% | 53% | 10.8 ± 5.3 | 9/10 | 20/27 | 12 | 1.80 (56%) |
| Chicago Bulls @ Atlanta Hawks | **Tre Jones: más de 0.5 robos+tapones** ⚠️ suplente | **66%** | 66% | 67% | 1.1 ± 1.1 | 7/10 | 21/31 | 2, 0, 0 | 1.43 (70%) |
| Orlando Magic @ Charlotte Hornets | **Nikola Vucevic: menos de 1.5 triples** | **66%** | 67% | 64% | 1.2 ± 1.2 | 8/10 | 25/28 | 3, 0, 1, 3, 1 | 1.47 (68%) |
| Chicago Bulls @ Atlanta Hawks | **Patrick Williams: más de 9.5 pts+reb+ast** ⚠️ suplente | **66%** | 78% | 48% | 14.8 ± 5.2 | 6/10 | 14/22 | 19, 1, 9 | 2.00 (50%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Bennett Stirtz: más de 1.5 rebotes** | **66%** | 70% | 60% | 2.9 ± 2.0 | 8/10 | 15/32 | 1 | 1.56 (64%) |
| Philadelphia 76ers @ Sacramento Kings | **Joel Embiid: más de 0.5 tapones** | **66%** | 69% | 62% | 1.2 ± 1.1 | 7/10 | 13/22 | 1 | 1.52 (66%) |
| Orlando Magic @ Charlotte Hornets | **Ryan Kalkbrenner: más de 4.5 rebotes** | **66%** | 77% | 49% | 7.7 ± 3.1 | 7/10 | 18/30 | 9, 3, 5, 9 | 1.91 (52%) |
| Chicago Bulls @ Atlanta Hawks | **Patrick Williams: más de 7.5 pts+ast** ⚠️ suplente | **66%** | 69% | 61% | 10.3 ± 3.9 | 6/10 | 12/22 | 15, 1, 5 | 1.56 (64%) |
| LA Clippers @ Indiana Pacers | **Andrew Nembhard: más de 0.5 robos+tapones** | **66%** | 71% | 58% | 1.1 ± 1.1 | 8/10 | 20/28 | 0, 2, 1 | 1.65 (60%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Brayden Burries: menos de 10.5 reb+ast** | **66%** | 75% | 52% | 8.4 ± 3.2 | 9/10 | 26/33 | 12 | 1.83 (55%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Ousmane Dieng: más de 14.5 pts+reb+ast** ⚠️ suplente | **66%** | 74% | 53% | 22.4 ± 8.1 | 4/10 | 7/22 | 31, 36 | 1.80 (56%) |
| Milwaukee Bucks @ Oklahoma City Thunder | **Kasparas Jakucionis: menos de 1.5 triples** ⚠️ suplente | **66%** | 69% | 60% | 1.1 ± 1.2 | 7/10 | 18/22 | 1, 0 | 1.56 (64%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **56%**
- 3 selecciones: **39%**
- 4 selecciones: **27%**
- 5 selecciones: **18%**
- 6 selecciones: **13%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Patrick Williams: más de 0.5 robos+tapones (79%) — Chicago Bulls @ Atlanta Hawks

**¿Por qué 2.4 robos+tapones?** (línea 0.5; 25.0 minutos esperados)

En corto:

- La pasó en 18 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 4 de 6 en sus últimos 15
- Hoy juega más que de costumbre (25 min frente a 20): con 21+ minutos, esta temporada y la pasada, la pasó 26 de 35 (74%)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 7 de 8, con 2.4 de media (últimos 60 partidos)
- El rival es #7 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.2 balones por partido con él en pista y robó el 15%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 25 esperados (suplente, ±4)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 25.0 esperados (suplente, ±4.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.5 esta temporada (22 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.1% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 2.2% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9%.
- ❌ Altura: mide 6'6", 2.1 pulgadas menos que los aleros/ala-pívots del rival (-1.6% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Jalen Smith (30 partidos): 23.2 min vs 18.7 con él; reb +13%/min.

- ⚠️ Alertas: suplente.
- Robos **1.4** (por componentes 1.1 · por tasa por minuto y defensa rival 1.5): roba el 13.1% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- Tapones **1.0** (por componentes 0.8 · por tasa por minuto y defensa rival 1.0): tapona el 2.2% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 19.6 | 20.1 | 20.3 | 13.0 |
| Robos | 1.0 | 0.9 | 0.9 | 0.7 | 1.0 |
| % de las pérdidas del rival que roba | 13.9% | 14.5% | 13.8% | 11.0% | 23.3% |
| Tapones | 0.8 | 0.6 | 0.5 | 0.3 | 0.0 |
| % de los tiros de 2 del rival que tapona | 2.8% | 2.5% | 2.2% | 1.5% | 0.0% |

#### Patrick Williams: más de 4.5 puntos (73%) — Chicago Bulls @ Atlanta Hawks

**¿Por qué 8.5 puntos?** (línea 4.5; 25.0 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada; los fallos, en partidos raros (jugó 16 min, jugó 18 min, jugó 16 min, jugó 13 min, jugó 13 min, paliza de 30)
- Con 21+ minutos (hoy se esperan 25): 6 de 6 en sus últimos 15
- Hoy juega más que de costumbre (25 min frente a 20): con 21+ minutos, esta temporada y la pasada, la pasó 32 de 35 (91%)
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 5 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 8 de 8, con 12.8 de media (últimos 60 partidos)
- El rival es #8 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (43% de sus tiros, 36% de acierto); el rival es #21 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (23% de sus tiros, 51% de acierto); el rival es #20 de 30 en acierto que deja ahí (67%, liga 67%)
- El rival es #21 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; -3% frente a la media)
- Puntería: en sus últimos 10 metió el 96% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 45% (47% de acierto), penetración 29% (38% de acierto), creado 14% (50% de acierto); en recibe y tira el rival es #17 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 7.4 tiros de campo y 0.9 libres esperados (1.00 puntos por tiro)
- Transición: el rival concede 11.5 puntos por partido al contraataque (#28 de 30, #1 = el que más); él anota 0.6 así por partido (ajuste aplicado -2.0%)
- Minutos: 25 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.0 esperados (suplente, ±4.0).
- ✅ Forma: 8.6 en sus últimos 5, 6.6 esta temporada (22 partidos), 6.8 la temporada pasada (línea 4.5).
- ➖ Cómo produce puntos: 7.4 tiros de campo (su ritmo 10.3 por 36'; el rival concede -0% de tiros) × 1.00 puntos por tiro [triple frontal 43% de sus tiros al 36% (rival concede 35%, liga 35%); bajo el aro 23% de sus tiros al 51% (rival concede 67%, liga 67%); pintura 16% de sus tiros al 34% (rival concede 44%, liga 45%); triple de esquina 12% de sus tiros al 39% (rival concede 38%, liga 38%)] + 0.9 tiros libres × 81%.
- ➖ Defensa: el rival concede +3% de puntos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'6", 2.1 pulgadas menos que los aleros/ala-pívots del rival (-0.4% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 13, 0, 4 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jalen Smith (30 partidos): 23.2 min vs 18.7 con él; reb +13%/min.

- ⚠️ Alertas: suplente.
- Puntos **8.5** (por componentes 8.2 · por tasa por minuto y defensa rival 8.8): 7.4 tiros de campo (su ritmo 10.3 por 36'; el rival concede -0% de tiros) × 1.00 puntos por tiro [triple frontal 43% de sus tiros al 36% (rival concede 35%, liga 35%); bajo el aro 23% de sus tiros al 51% (rival concede 67%, liga 67%); pintura 16% de sus tiros al 34% (rival concede 44%, liga 45%); triple de esquina 12% de sus tiros al 39% (rival concede 38%, liga 38%)] + 0.9 tiros libres × 81%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 19.6 | 20.1 | 20.3 | 13.0 |
| Puntos | 8.6 | 6.5 | 6.6 | 6.8 | 5.7 |
| Tiros de campo intentados | 6.2 | 5.7 | 5.5 | 6.7 | 5.3 |
| % tiros de campo | 51.6% | 42.1% | 43.8% | 36.2% | 37.5% |
| Triples intentados | 3.0 | 3.1 | 2.9 | 3.8 | 2.3 |
| % triples | 66.7% | 51.6% | 44.4% | 33.7% | 57.1% |
| Tiros libres intentados | 0.2 | 0.1 | 0.5 | 1.0 | 0.7 |
| % tiros libres | 100.0% | 100.0% | 91.7% | 73.0% | 50.0% |
| Jugadas que usa por 36 min | 10.7 | 12.4 | 12.2 | 14.4 | 17.4 |

#### Aaron Gordon: menos de 1.5 triples (71%) — LA Clippers @ Indiana Pacers

**¿Por qué 0.9 triples?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 22 de 27 esta temporada (falló con 2, 2, 2, 2)
- Con 23+ minutos (hoy se esperan 27): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 18 de 23 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 17 de 24, con 1.3 de media (últimos 60 partidos)
- El rival es #20 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 27% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 26% (29% de acierto), penetración 20% (46% de acierto), creado 16% (29% de acierto); en recibe y tira el rival es #12 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 31%
- Minutos: 27 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 26.5 esperados (titular, ±4.4).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (27 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.6 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): 3.3 triples intentados (su ritmo 4.6 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 26.1 | 28.0 | 27.6 | 27.0 |
| Triples anotados | 0.6 | 0.7 | 0.9 | 1.5 | 0.0 |
| Triples intentados | 3.6 | 3.0 | 3.4 | 4.2 | 6.0 |
| % triples | 16.7% | 23.3% | 25.0% | 35.0% | 0.0% |

#### Patrick Williams: más de 0.5 triples (71%) — Chicago Bulls @ Atlanta Hawks

**¿Por qué 1.6 triples?** (línea 0.5; 25.0 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (25 min frente a 20): con 21+ minutos, esta temporada y la pasada, la pasó 26 de 35 (74%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 6 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 9 de 10, con 2.4 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (43% de sus tiros, 36% de acierto); el rival es #21 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 45% (47% de acierto), penetración 29% (38% de acierto), creado 14% (50% de acierto); en recibe y tira el rival es #17 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.9 triples intentados esperados al 36%
- Minutos: 25 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 25.0 esperados (suplente, ±4.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.3 esta temporada (22 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.9 triples intentados (su ritmo 5.5 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +5% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Altura: mide 6'6", 2.1 pulgadas menos que los aleros/ala-pívots del rival (-0.7% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 4, 0, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Jalen Smith (30 partidos): 23.2 min vs 18.7 con él; reb +13%/min.

- ⚠️ Alertas: suplente.
- Triples **1.6** (por componentes 1.4 · por tasa por minuto y defensa rival 1.7): 3.9 triples intentados (su ritmo 5.5 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 19.6 | 20.1 | 20.3 | 13.0 |
| Triples anotados | 2.0 | 1.6 | 1.3 | 1.3 | 1.3 |
| Triples intentados | 3.0 | 3.1 | 2.9 | 3.8 | 2.3 |
| % triples | 66.7% | 51.6% | 44.4% | 33.7% | 57.1% |

#### Day'Ron Sharpe: más de 0.5 tapones (69%) — Brooklyn Nets @ Portland Trail Blazers

**¿Por qué 1.3 tapones?** (línea 0.5; 28.0 minutos esperados)

En corto:

- La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
- Oportunidades de tapón (últimos 10): 28.5 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
- El rival es #27 de 30 en tiros de 2 por partido (#1 = el que más; 46.0)
- El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.0 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (31 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.0% de los tiros de 2 del rival en pista × 44.9 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +19% de tapones por minuto a pívots (defensa débil); ajuste aplicado +19%.
- ❌ Altura: mide 6'10", 1.9 pulgadas menos que los pívots del rival (-1.4% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.4): tapona el 4.0% de los tiros de 2 del rival en pista × 44.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 28.5 | 25.9 | 19.0 | - |
| Tapones | 0.8 | 1.2 | 1.2 | 0.4 | - |
| % de los tiros de 2 del rival que tapona | 2.6% | 4.2% | 4.5% | 2.0% | - |

#### Cam Spencer: más de 0.5 robos (69%) — San Antonio Spurs @ Memphis Grizzlies

**¿Por qué 1.3 robos?** (línea 0.5; 32.9 minutos esperados)

En corto:

- La pasó en 20 de 34 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 5 de 6, con 2.0 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.7 balones por partido con él en pista y robó el 22%
- El rival es #27 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.9 esperados (titular, ±3.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.1 esta temporada (34 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.2% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -10% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -10%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 0, 1, 0, 0 (2 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 14.2% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 32.8 | 26.6 | 24.7 | 28.6 |
| Robos | 2.0 | 2.1 | 1.1 | 0.7 | 0.6 |
| % de las pérdidas del rival que roba | 17.5% | 21.6% | 14.1% | 9.6% | 10.0% |

#### Ousmane Dieng: menos de 1.5 triples (68%) — Milwaukee Bucks @ Oklahoma City Thunder

**¿Por qué 1.0 triples?** (línea 1.5; 27.5 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 2, 3, 3, 2)
- Con 23+ minutos (hoy se esperan 27): 3 de 7 en sus últimos 15
- Hoy juega más que de costumbre (27 min frente a 21): con 23+ minutos, esta temporada y la pasada, la pasó 14 de 28 (50%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 15 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 2 de 10, con 2.6 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 32% de acierto); el rival es #10 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 34% (39% de acierto), penetración 33% (57% de acierto), creado 27% (36% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.7 triples intentados esperados al 34%
- Minutos: 27 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 27.5 esperados (suplente, ±4.4).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (22 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.7 triples intentados (su ritmo 5.2 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede +14% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 3 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma (15 partidos): 28.9 min vs 20.8 con él; ast +30%/min.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ryan Rollins (8 partidos): 32.5 min vs 21.4 con él; pts +14%/min, reb +5%/min, ast +10%/min.
- ⚠️ partido desigual (no favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Triples **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): 2.7 triples intentados (su ritmo 5.2 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 21.2 | 17.9 | 20.2 | 32.0 |
| Triples anotados | 0.6 | 0.6 | 0.9 | 1.2 | 3.0 |
| Triples intentados | 2.4 | 2.5 | 2.5 | 3.4 | 5.5 |
| % triples | 25.0% | 24.0% | 33.9% | 34.4% | 54.5% |

#### Deni Avdija: más de 0.5 robos (68%) — Brooklyn Nets @ Portland Trail Blazers

**¿Por qué 1.3 robos?** (línea 0.5; 36.3 minutos esperados)

En corto:

- La pasó en 20 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 21 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 5 de 7, con 1.3 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 12%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 36.3 esperados (titular, ±3.7).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (30 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +11% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +11%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Damian Lillard, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias +2%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 10.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.0 | 36.5 | 33.7 | 32.8 | 29.0 |
| Robos | 1.0 | 1.2 | 1.1 | 0.7 | 1.0 |
| % de las pérdidas del rival que roba | 8.6% | 11.7% | 11.4% | 8.2% | 8.8% |

#### Jaylen Brown: más de 0.5 robos (68%) — Philadelphia 76ers @ Sacramento Kings

**¿Por qué 1.1 robos?** (línea 0.5; 28.7 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 14 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 13 de 17, con 1.4 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 14%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.7 esperados (titular, ±4.3).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (21 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.8% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 12.8% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 29.2 | 32.2 | 33.8 | 35.0 |
| Robos | 1.2 | 1.2 | 1.2 | 1.0 | 0.0 |
| % de las pérdidas del rival que roba | 12.5% | 13.8% | 12.3% | 13.0% | 0.0% |

#### Jake LaRavia: más de 0.5 robos (68%) — Houston Rockets @ Los Angeles Lakers

**¿Por qué 1.4 robos?** (línea 0.5; 27.2 minutos esperados)

En corto:

- La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 13, con 2.1 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 17%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 27 esperados (titular, ±6)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 27.2 esperados (titular, ±5.7).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (31 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.7% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 0, 0, 0, 1 (2 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.5): roba el 13.7% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.0 | 27.6 | 26.5 | 23.7 | 16.2 |
| Robos | 1.4 | 1.5 | 1.3 | 1.2 | 0.4 |
| % de las pérdidas del rival que roba | 17.9% | 16.9% | 13.6% | 16.3% | 6.9% |


## Chicago Bulls @ Atlanta Hawks

Diferencia esperada: Atlanta Hawks por 5.5.

Parte de lesiones: CJ McCollum (Out); Zach Collins (Day-To-Day); Nic Claxton (Day-To-Day); Corey Kispert (Day-To-Day); Aaron Wiggins (Out); Jalen Smith (Out); Jalen Johnson (Out); Mouhamed Gueye (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| ATL | Kingston Flemings | 13.1 | 12.4 | +0% | 3.6 | -1.4" |
| ATL | Dyson Daniels | 11.9 | 10.0 | -0% | 7.7 | +2.6" |
| ATL | Nickeil Alexander-Walker | 22.9 | 19.6 | +0% | 3.8 | +0.6" |
| CHI | Norman Powell | 20.2 | 20.8 | -1% | 2.6 | -0.7" |
| CHI | Josh Giddey | 11.4 | 10.7 | -1% | 6.5 | +2.3" |
| ATL | Onyeka Okongwu | 16.0 | 18.5 | +5% | 8.3 | +2.8" |
| ATL | Luguentz Dort | 12.2 | 11.2 | +1% | 3.7 | -0.4" |
| CHI | Matas Buzelis | 13.9 | 13.9 | +1% | 5.1 | -0.1" |
| CHI | Caleb Wilson | 15.1 | 18.1 | +1% | 5.6 | +0.9" |
| CHI | Isaac Okoro | 8.3 | 8.9 | +1% | 3.0 | -4.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Patrick Williams: más de 0.5 robos+tapones** ⚠️ suplente | **79%** | 88% | 66% | 2.4 ± 1.6 | 7/10 | 18/22 | 2, 1, 0 | 1.44 (70%) |
| **Patrick Williams: más de 4.5 puntos** ⚠️ suplente | **73%** | 81% | 60% | 8.5 ± 3.9 | 8/10 | 16/22 | 13, 0, 4 | 1.58 (63%) |
| **Tre Jones: más de 0.5 robos+tapones** ⚠️ suplente | **66%** | 66% | 67% | 1.1 ± 1.1 | 7/10 | 21/31 | 2, 0, 0 | 1.43 (70%) |
| **Isaac Okoro: más de 0.5 triples** | **65%** | 66% | 63% | 1.2 ± 1.1 | 7/10 | 18/31 | 2, 1, 2 | 1.48 (68%) |
| **Nickeil Alexander-Walker: más de 0.5 robos** | **65%** | 65% | 64% | 1.2 ± 1.1 | 5/10 | 19/31 | 3, 2, 1 | 1.44 (69%) |
| **Matas Buzelis: menos de 1.5 tapones** | **64%** | 64% | 64% | 1.2 ± 1.1 | 5/10 | 21/31 | 3, 2, 2 | 1.46 (69%) |
| **Norman Powell: más de 0.5 robos** | **64%** | 63% | 65% | 1.0 ± 1.0 | 6/10 | 14/21 | 1, 1, 1, 1 | 1.46 (69%) |
| **Onyeka Okongwu: más de 0.5 tapones** | **63%** | 62% | 63% | 1.0 ± 1.0 | 6/10 | 20/31 | 2, 0, 1 | 1.50 (67%) |

### Fichas de los jugadores destacados

#### Patrick Williams (aleros/ala-pívots) vs Atlanta Hawks

- Minutos esperados: **25.0** (± 4.0); 88 partidos en la base.
- sin Jalen Smith (30 partidos): 23.2 min vs 18.7 con él; reb +13%/min
- Su prop más probable hoy: **Patrick Williams: más de 0.5 robos+tapones** (79%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Atlanta Hawks contra aleros/ala-pívots en robos+tapones: +9% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 2.4 robos+tapones?** (línea 0.5; 25.0 minutos esperados)

En corto:

- La pasó en 18 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 4 de 6 en sus últimos 15
- Hoy juega más que de costumbre (25 min frente a 20): con 21+ minutos, esta temporada y la pasada, la pasó 26 de 35 (74%)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 7 de 8, con 2.4 de media (últimos 60 partidos)
- El rival es #7 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +9% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.2 balones por partido con él en pista y robó el 15%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 25 esperados (suplente, ±4)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 25.0 esperados (suplente, ±4.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.5 esta temporada (22 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.1% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 2.2% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +9% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9%.
- ❌ Altura: mide 6'6", 2.1 pulgadas menos que los aleros/ala-pívots del rival (-1.6% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Jalen Smith (30 partidos): 23.2 min vs 18.7 con él; reb +13%/min.

- ⚠️ Alertas: suplente.
- Robos **1.4** (por componentes 1.1 · por tasa por minuto y defensa rival 1.5): roba el 13.1% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- Tapones **1.0** (por componentes 0.8 · por tasa por minuto y defensa rival 1.0): tapona el 2.2% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 19.6 | 20.1 | 20.3 | 13.0 |
| Robos | 1.0 | 0.9 | 0.9 | 0.7 | 1.0 |
| % de las pérdidas del rival que roba | 13.9% | 14.5% | 13.8% | 11.0% | 23.3% |
| Tapones | 0.8 | 0.6 | 0.5 | 0.3 | 0.0 |
| % de los tiros de 2 del rival que tapona | 2.8% | 2.5% | 2.2% | 1.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media -0%, vs defensa débil +16%; rebotes: vs defensa fuerte -20%, vs defensa media +5%, vs defensa débil +19%; asistencias: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +5%; triples: vs defensa fuerte -31%, vs defensa media +12%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 43% | 36% | 35% | 35% |
| bajo el aro | 23% | 51% | 67% | 67% |
| pintura | 16% | 34% | 45% | 44% |
| triple de esquina | 12% | 39% | 38% | 38% |
| media distancia | 5% | 46% | 41% | 42% |

#### Tre Jones (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **21.3** (± 3.0); 90 partidos en la base.
- Jalen Smith ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Tre Jones: más de 0.5 robos+tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra bases/escoltas en robos+tapones: +3% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.1 robos+tapones?** (línea 0.5; 21.3 minutos esperados)

En corto:

- La pasó en 21 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 17+ minutos (hoy se esperan 21): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 19 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 17+ minutos: 14 de 16, con 1.5 de media (últimos 60 partidos)
- El rival es #16 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.0 balones por partido con él en pista y robó el 11%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 21 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 4 en contra):

- ❌ Minutos: 21.3 esperados (suplente, ±3.0).
- ❌ Forma: 0.4 en sus últimos 5, 1.1 esta temporada (31 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.2% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 0.7% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ❌ Altura: mide 6'1", 3.7 pulgadas menos que los bases/escoltas del rival (-2.8% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jalen Smith ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Robos **0.9** (por componentes 0.7 · por tasa por minuto y defensa rival 0.9): roba el 13.2% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- Tapones **0.2** (por componentes 0.2 · por tasa por minuto y defensa rival 0.2): tapona el 0.7% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.2 | 21.0 | 20.5 | 26.7 | 20.3 |
| Robos | 0.4 | 0.8 | 0.9 | 1.1 | 0.3 |
| % de las pérdidas del rival que roba | 6.2% | 11.4% | 14.3% | 14.1% | 6.2% |
| Tapones | 0.0 | 0.1 | 0.2 | 0.2 | 0.3 |
| % de los tiros de 2 del rival que tapona | 0.0% | 0.4% | 0.8% | 0.5% | 1.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +10%, vs defensa débil -4%; rebotes: vs defensa fuerte -3%, vs defensa media +11%, vs defensa débil -5%; asistencias: vs defensa fuerte -7%, vs defensa media -7%, vs defensa débil +14%; triples: vs defensa fuerte -25%, vs defensa media +18%, vs defensa débil +19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 50% | 70% | 67% | 67% |
| pintura | 27% | 43% | 45% | 44% |
| triple frontal | 12% | 26% | 35% | 35% |
| triple de esquina | 6% | 34% | 38% | 38% |
| media distancia | 4% | 42% | 41% | 42% |

#### Isaac Okoro (aleros/ala-pívots) vs Atlanta Hawks

- Minutos esperados: **26.0** (± 4.1); 88 partidos en la base.
- Jalen Smith ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaac Okoro: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra aleros/ala-pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 triples?** (línea 0.5; 26.0 minutos esperados)

En corto:

- La pasó en 18 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 5 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 13 de 16, con 1.6 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple de esquina (30% de sus tiros, 34% de acierto); el rival es #21 de 30 en acierto que deja ahí (38%, liga 38%)
- Su segunda zona es triple frontal (22% de sus tiros, 35% de acierto); el rival es #21 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 48% (43% de acierto), penetración 29% (56% de acierto), corte 11% (90% de acierto); en recibe y tira el rival es #17 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 34%
- Minutos: 26 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 26.0 esperados (titular, ±4.1).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (31 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.6 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede +5% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +2%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ❌ Altura: mide 6'4", 4.1 pulgadas menos que los aleros/ala-pívots del rival (-1.4% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 2 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jalen Smith ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): 3.3 triples intentados (su ritmo 4.6 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.4 | 26.6 | 25.3 | 27.4 | 27.3 |
| Triples anotados | 1.4 | 1.3 | 1.1 | 1.2 | 1.7 |
| Triples intentados | 3.2 | 3.0 | 3.2 | 3.6 | 4.0 |
| % triples | 43.8% | 43.3% | 33.7% | 33.3% | 41.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -7%, vs defensa débil +10%; rebotes: vs defensa fuerte -6%, vs defensa media +6%, vs defensa débil +3%; asistencias: vs defensa fuerte -17%, vs defensa media +13%, vs defensa débil +7%; triples: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 41% | 65% | 67% | 67% |
| triple de esquina | 30% | 34% | 38% | 38% |
| triple frontal | 22% | 35% | 35% | 35% |
| pintura | 7% | 37% | 45% | 44% |
| media distancia | 0% | 39% | 41% | 42% |

#### Nickeil Alexander-Walker (bases/escoltas) vs Chicago Bulls

- Minutos esperados: **31.2** (± 3.2); 108 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Aaron Wiggins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jalen Johnson, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples +16%, asistencias +6%)
- Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Nickeil Alexander-Walker: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra bases/escoltas en robos: +12% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.2 robos?** (línea 0.5; 31.2 minutos esperados)

En corto:

- La pasó en 19 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 21 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 10 de 13, con 1.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 10%
- El rival es #6 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.2 esperados (titular, ±3.2).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (31 partidos), 1.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.5% de las pérdidas del rival en pista × 16.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +12% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +12%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2, 1 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Aaron Wiggins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jalen Johnson, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples +16%, asistencias +6%).
- ⚠️ Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 10.5% de las pérdidas del rival en pista × 16.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 32.2 | 31.6 | 33.8 | 34.7 |
| Robos | 1.0 | 0.9 | 1.1 | 1.2 | 2.0 |
| % de las pérdidas del rival que roba | 11.6% | 10.2% | 10.0% | 11.8% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -4%, vs defensa débil +1%; rebotes: vs defensa fuerte -3%, vs defensa media +11%, vs defensa débil -5%; asistencias: vs defensa fuerte -4%, vs defensa media +11%, vs defensa débil -5%; triples: vs defensa fuerte +5%, vs defensa media -2%, vs defensa débil -5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 35% | 35% | 36% |
| bajo el aro | 22% | 61% | 67% | 66% |
| triple de esquina | 16% | 41% | 38% | 38% |
| pintura | 14% | 40% | 45% | 44% |
| media distancia | 9% | 40% | 41% | 40% |

#### Matas Buzelis (aleros/ala-pívots) vs Atlanta Hawks

- Minutos esperados: **26.3** (± 3.8); 102 partidos en la base.
- Jalen Smith ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Matas Buzelis: menos de 1.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra aleros/ala-pívots en tapones: +8% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.2 tapones?** (línea 1.5; 26.3 minutos esperados)

En corto:

- La pasó en 21 de 31 esta temporada (falló con 3, 2, 3, 2)
- Con 22+ minutos (hoy se esperan 26): 6 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 9 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 7 de 15, con 1.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de tapón (últimos 10): 28.8 tiros de 2 del rival por partido con él en pista; taponó el 5.6%
- El rival es #16 de 30 en tiros de 2 por partido (#1 = el que más; 51.1)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #16 de 30
- Minutos: 26 esperados (titular, ±4)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 26.3 esperados (titular, ±3.8).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (31 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.5% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +8% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8%.
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 2, 2 (0 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Jalen Smith ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): tapona el 3.5% de los tiros de 2 del rival en pista × 55.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.0 | 26.4 | 28.0 | 29.2 | 25.3 |
| Tapones | 1.2 | 1.6 | 1.1 | 1.6 | 2.3 |
| % de los tiros de 2 del rival que tapona | 4.1% | 5.6% | 3.2% | 4.5% | 7.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil -3%; rebotes: vs defensa fuerte -11%, vs defensa media -2%, vs defensa débil +16%; asistencias: vs defensa fuerte +0%, vs defensa media -0%, vs defensa débil +0%; triples: vs defensa fuerte +3%, vs defensa media -12%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 35% | 35% | 35% |
| bajo el aro | 34% | 66% | 67% | 67% |
| triple de esquina | 15% | 39% | 38% | 38% |
| pintura | 12% | 37% | 45% | 44% |
| media distancia | 3% | 45% | 41% | 42% |

## Orlando Magic @ Charlotte Hornets

Diferencia esperada: Charlotte Hornets por 1.5.

Parte de lesiones: Jonathan Isaac (Out); Goga Bitadze (Out); Coby White (Out); Naz Reid (Day-To-Day); Paolo Banchero (Out); Moussa Diabate (Out); Franz Wagner (Out); Kon Knueppel (Out); Noah Penda (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| CHA | Naz Reid | 22.5 | 17.8 | -3% | 9.2 | -0.9" |
| CHA | Brandon Miller | 22.7 | 20.8 | +0% | 5.1 | -1.2" |
| ORL | Desmond Bane | 19.5 | 21.9 | -2% | 3.7 | +3.4" |
| ORL | Anthony Black | 13.9 | 12.9 | -2% | 4.0 | +4.4" |
| ORL | Tristan da Silva | 14.3 | 12.9 | +0% | 3.9 | -0.1" |
| ORL | Jalen Suggs | 13.9 | 18.2 | -2% | 5.0 | +2.4" |
| ORL | Wendell Carter Jr. | 12.3 | 10.7 | -3% | 6.1 | -0.6" |
| CHA | Grayson Allen | 17.0 | 14.3 | -2% | 3.3 | -2.3" |
| CHA | Dennis Schroder | 11.9 | 9.0 | -1% | 3.1 | -4.3" |
| CHA | Ryan Kalkbrenner | 8.9 | 6.2 | -3% | 7.7 | +3.1" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Naz Reid | **más de 26.5 pts+reb+ast** | **79%** | 1.27 | 34.8 | 7/10 |
| Naz Reid | **más de 6.5 rebotes** | **75%** | 1.33 | 9.2 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Ryan Kalkbrenner: más de 4.5 puntos** | **67%** | 79% | 48% | 8.9 ± 3.8 | 6/10 | 17/30 | 7, 2, 13, 10 | 1.95 (51%) |
| **Naz Reid: más de 0.5 robos** | **67%** | 70% | 61% | 1.2 ± 1.1 | 7/10 | 19/30 | 1, 3, 0 | 1.56 (64%) |
| **Ryan Kalkbrenner: más de 9.5 pts+reb** | **67%** | 79% | 48% | 16.5 ± 6.0 | 6/10 | 16/30 | 16, 5, 18, 19 | 1.96 (51%) |
| **Nikola Vucevic: menos de 1.5 triples** | **66%** | 67% | 64% | 1.2 ± 1.2 | 8/10 | 25/28 | 3, 0, 1, 3, 1 | 1.47 (68%) |
| **Naz Reid: más de 19.5 pts+ast** | **65%** | 74% | 51% | 25.6 ± 7.6 | 7/10 | 17/30 | 27, 17, 14 | 1.83 (55%) |
| **Dennis Schroder: menos de 1.5 triples** ⚠️ suplente | **64%** | 66% | 62% | 1.2 ± 1.2 | 6/10 | 14/20 | 3, 0, 0 | 1.53 (66%) |
| **Wendell Carter Jr.: más de 0.5 triples** | **63%** | 65% | 60% | 1.1 ± 1.1 | 7/10 | 19/30 | 1, 2, 0, 2 | 1.59 (63%) |
| **Desmond Bane: más de 0.5 robos** | **62%** | 60% | 64% | 1.0 ± 1.1 | 5/10 | 19/30 | 0, 3, 1, 0, 0 | 1.44 (69%) |

### Fichas de los jugadores destacados

#### Ryan Kalkbrenner (pívots) vs Orlando Magic

- Minutos esperados: **27.0** (± 5.1); 94 partidos en la base.
- sin Coby White, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +12%, asistencias +3%)
- sin Coby White (50 partidos): 21.3 min vs 18.8 con él
- Moussa Diabate ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ryan Kalkbrenner: más de 4.5 puntos** (67%). Con 80% de probabilidad: más de 5.5 / menos de 12.5.
- Defensa de Orlando Magic contra pívots en puntos: -3% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 8.9 puntos?** (línea 4.5; 27.0 minutos esperados)

En corto:

- La pasó en 17 de 30 esta temporada (falló con 3, 4, 2, 2)
- Con 23+ minutos (hoy se esperan 27): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (27 min frente a 22): con 23+ minutos, esta temporada y la pasada, la pasó 19 de 22 (86%)
- Contra las ~10 mejores defensas en puntos a pívots: 6 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 5 de 5, con 11.6 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Su zona principal es bajo el aro (80% de sus tiros, 79% de acierto); el rival es #11 de 30 en acierto que deja ahí (68%, liga 67%)
- El rival es #9 de 30 en tiros libres que concede a pívots (#1 = el que más; +6% frente a la media)
- Puntería: en sus últimos 10 metió el 114% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): corte 32% (75% de acierto), palmeo 26% (85% de acierto), aro 18% (78% de acierto); en corte el rival es #24 de 30 en lo que deja (#1 = el que más; 1.51 puntos por tiro frente a 1.54 de media)
- Oportunidades: 5.3 tiros de campo y 2.2 libres esperados (1.44 puntos por tiro)
- Transición: el rival concede 12.5 puntos por partido al contraataque (#20 de 30, #1 = el que más); él anota 0.3 así por partido (ajuste aplicado -0.6%)
- El rival no tiene a Goga Bitadze (7.3 puntos por partido)
- Su equipo no tiene a Coby White: más tiros y balón para él
- Minutos: 27 esperados (titular, ±5)

Razonamiento (5 factores a favor, 2 en contra):

- ✅ Minutos: 27.0 esperados (titular, ±5.1).
- ✅ Forma: 6.0 en sus últimos 5, 5.1 esta temporada (30 partidos), 7.0 la temporada pasada (línea 4.5).
- ➖ Cómo produce puntos: 5.3 tiros de campo (su ritmo 5.8 por 36'; el rival concede -3% de tiros) × 1.44 puntos por tiro [bajo el aro 80% de sus tiros al 79% (rival concede 68%, liga 67%); pintura 16% de sus tiros al 41% (rival concede 44%, liga 45%)] + 2.2 tiros libres × 79%.
- ❌ Defensa: el rival concede -7% de puntos por minuto a pívots (defensa fuerte); ajuste aplicado -3%; en su zona principal (aro) el rival concede 68% (liga 67%).
- ✅ Altura: mide 7'1", 3.1 pulgadas más que los pívots del rival (+0.6% en esta estadística).
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 7, 2, 13, 10 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Goga Bitadze (titular); +1.7% en esta estadística.
- ⚠️ sin Coby White, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +12%, asistencias +3%).
- ⚠️ sin Coby White (50 partidos): 21.3 min vs 18.8 con él.
- ⚠️ Moussa Diabate ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **8.9** (por componentes 9.4 · por tasa por minuto y defensa rival 8.6): 5.3 tiros de campo (su ritmo 5.8 por 36'; el rival concede -3% de tiros) × 1.44 puntos por tiro [bajo el aro 80% de sus tiros al 79% (rival concede 68%, liga 67%); pintura 16% de sus tiros al 41% (rival concede 44%, liga 45%)] + 2.2 tiros libres × 79%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.6 | 21.9 | 19.0 | 20.7 | 25.0 |
| Puntos | 6.0 | 6.2 | 5.1 | 7.3 | 8.0 |
| Tiros de campo intentados | 3.8 | 3.6 | 2.9 | 4.1 | 4.0 |
| % tiros de campo | 68.4% | 72.2% | 69.3% | 73.6% | 68.8% |
| Triples intentados | 0.2 | 0.2 | 0.1 | 0.1 | 0.0 |
| % triples | 100.0% | 50.0% | 50.0% | 0.0% | - |
| Tiros libres intentados | 0.8 | 1.3 | 1.2 | 1.8 | 3.2 |
| % tiros libres | 75.0% | 69.2% | 82.9% | 72.6% | 76.9% |
| Jugadas que usa por 36 min | 7.5 | 8.8 | 8.3 | 9.9 | 10.0 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +2%; rebotes: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +6%; asistencias: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil -1%; triples: vs defensa fuerte +164%, vs defensa media -100%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 80% | 79% | 67% | 68% |
| pintura | 16% | 41% | 45% | 44% |
| triple frontal | 2% | 31% | 35% | 34% |
| media distancia | 1% | 39% | 41% | 42% |
| triple de esquina | 1% | 40% | 38% | 39% |

#### Naz Reid (pívots) vs Orlando Magic

- Minutos esperados: **36.0** (± 3.1); 111 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Coby White, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +9%, asistencias +3%)
- sin Coby White (9 partidos): 30.4 min vs 34.5 con él
- sin Moussa Diabate (5 partidos): 33.2 min vs 33.3 con él; pts +18%/min, ast +8%/min
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Naz Reid: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra pívots en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 robos?** (línea 0.5; 36.0 minutos esperados)

En corto:

- La pasó en 19 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 3 de 4, con 1.0 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 11%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
- El rival no tiene a Goga Bitadze (0.2 robos por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 36.0 esperados (titular, ±3.1).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (30 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.8% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a pívots (defensa media); ajuste aplicado +1%.
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 3, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Coby White, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +9%, asistencias +3%).
- ⚠️ sin Coby White (9 partidos): 30.4 min vs 34.5 con él.
- ⚠️ sin Moussa Diabate (5 partidos): 33.2 min vs 33.3 con él; pts +18%/min, ast +8%/min.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): roba el 10.8% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.2 | 35.9 | 33.3 | 26.4 | 28.7 |
| Robos | 1.2 | 1.0 | 0.9 | 0.9 | 1.3 |
| % de las pérdidas del rival que roba | 13.6% | 10.8% | 10.9% | 11.3% | 13.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +4%, vs defensa débil +6%; rebotes: vs defensa fuerte -4%, vs defensa media +2%, vs defensa débil +3%; asistencias: vs defensa fuerte -10%, vs defensa media -9%, vs defensa débil +19%; triples: vs defensa fuerte +4%, vs defensa media -2%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 34% | 35% | 34% |
| pintura | 25% | 41% | 45% | 44% |
| bajo el aro | 21% | 65% | 67% | 68% |
| triple de esquina | 13% | 40% | 38% | 39% |
| media distancia | 7% | 37% | 41% | 42% |

#### Nikola Vucevic (pívots) vs Charlotte Hornets

- Minutos esperados: **24.7** (± 6.4); 92 partidos en la base.
- Goga Bitadze ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +3%, asistencias -0%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Franz Wagner, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +1%, asistencias +5%)
- Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Nikola Vucevic: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra pívots en triples: +8% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.2 triples?** (línea 1.5; 24.7 minutos esperados)

En corto:

- La pasó en 25 de 28 esta temporada (falló con 3, 2, 3)
- Con 21+ minutos (hoy se esperan 25): 5 de 7 en sus últimos 15
- Hoy juega más que de costumbre (25 min frente a 22): con 21+ minutos, esta temporada y la pasada, la pasó 29 de 52 (56%)
- Contra las ~10 mejores defensas en triples a pívots: 9 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 3 de 9, con 2.0 de media (últimos 60 partidos)
- El rival es #6 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Su zona principal es triple frontal (30% de sus tiros, 32% de acierto); el rival es #4 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 53% (29% de acierto), penetración 15% (40% de acierto), poste 14% (50% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 34%
- El rival no tiene a Coby White (3.3 triples por partido), Moussa Diabate (0.0 triples por partido)
- Su equipo no tiene a Paolo Banchero, Franz Wagner: más tiros y balón para él
- Minutos: 25 esperados (titular, ±6)

Razonamiento (5 factores a favor, 3 en contra):

- ❌ Minutos: 24.7 esperados (titular, ±6.4).
- ✅ Forma: 1.4 en sus últimos 5, 0.6 esta temporada (28 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 4.9 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede +14% de triples por minuto a pívots (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'9", 1.6 pulgadas menos que los pívots del rival (-0.6% en esta estadística).
- ✅ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 0, 1, 3, 1 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Coby White, Moussa Diabate (titulares); +3.4% en esta estadística.
- ⚠️ Goga Bitadze ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +3%, asistencias -0%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Franz Wagner, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +1%, asistencias +5%).
- ⚠️ Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, sin Paolo Banchero: más tiros para él.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): 3.4 triples intentados (su ritmo 4.9 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 21.5 | 15.8 | 27.2 | 24.2 |
| Triples anotados | 1.4 | 0.8 | 0.6 | 1.5 | 1.6 |
| Triples intentados | 3.6 | 2.7 | 2.3 | 4.2 | 4.0 |
| % triples | 38.9% | 29.6% | 28.1% | 34.6% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +1%, vs defensa débil +15%; rebotes: vs defensa fuerte +2%, vs defensa media +2%, vs defensa débil -3%; asistencias: vs defensa fuerte +2%, vs defensa media -6%, vs defensa débil +3%; triples: vs defensa fuerte -20%, vs defensa media -16%, vs defensa débil +28%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 32% | 50% | 45% | 45% |
| triple frontal | 30% | 32% | 35% | 36% |
| bajo el aro | 20% | 67% | 67% | 68% |
| media distancia | 9% | 38% | 41% | 37% |
| triple de esquina | 8% | 37% | 38% | 38% |

#### Dennis Schroder (bases/escoltas) vs Orlando Magic

- Minutos esperados: **29.3** (± 7.6); 97 partidos en la base.
- sin Coby White, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -3%, asistencias +2%)
- sin Coby White (10 partidos): 31.7 min vs 18.5 con él
- Moussa Diabate ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dennis Schroder: menos de 1.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra bases/escoltas en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.2 triples?** (línea 1.5; 29.3 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 3, 3, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 3 de 5 en sus últimos 15
- Hoy juega más que de costumbre (29 min frente a 22): con 25+ minutos, esta temporada y la pasada, la pasó 9 de 19 (47%)
- Contra las ~10 mejores defensas en triples a bases/escoltas: 20 de 26 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 3 de 7, con 1.6 de media (últimos 60 partidos)
- El rival es #24 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple frontal (31% de sus tiros, 32% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 39% (31% de acierto), recibe y tira 34% (32% de acierto), creado 25% (52% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 33%
- El rival no tiene a Goga Bitadze (0.0 triples por partido)
- Su equipo no tiene a Coby White: más tiros y balón para él
- Minutos: 29 esperados (suplente, ±8)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 29.3 esperados (suplente, ±7.6).
- ✅ Forma: 1.4 en sus últimos 5, 0.9 esta temporada (20 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 4.7 por 36'; el rival concede -2% de triples en su reparto) × 33% esperado.
- ✅ Defensa: el rival concede -5% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'1", 4.3 pulgadas menos que los bases/escoltas del rival (-1.5% en esta estadística).
- ✅ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 0, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Goga Bitadze (titular); +1.7% en esta estadística.
- ⚠️ sin Coby White, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -3%, asistencias +2%).
- ⚠️ sin Coby White (10 partidos): 31.7 min vs 18.5 con él.
- ⚠️ Moussa Diabate ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables, sin Coby White: más tiros para él.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.6 triples intentados (su ritmo 4.7 por 36'; el rival concede -2% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 21.6 | 25.1 | 21.9 | 20.0 |
| Triples anotados | 1.4 | 1.1 | 0.9 | 1.0 | 1.0 |
| Triples intentados | 3.4 | 2.6 | 3.1 | 2.9 | 2.3 |
| % triples | 41.2% | 42.3% | 30.2% | 33.6% | 42.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +6%, vs defensa débil +4%; rebotes: vs defensa fuerte -3%, vs defensa media +2%, vs defensa débil +2%; asistencias: vs defensa fuerte -5%, vs defensa media +2%, vs defensa débil +7%; triples: vs defensa fuerte +6%, vs defensa media -1%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 32% | 35% | 34% |
| pintura | 24% | 39% | 45% | 44% |
| bajo el aro | 24% | 54% | 67% | 68% |
| media distancia | 15% | 41% | 41% | 42% |
| triple de esquina | 7% | 36% | 38% | 39% |

#### Wendell Carter Jr. (pívots) vs Charlotte Hornets

- Minutos esperados: **30.4** (± 4.7); 110 partidos en la base.
- Goga Bitadze ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +2%, asistencias +9%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +5%, asistencias +5%)
- Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Wendell Carter Jr.: más de 0.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra pívots en triples: +8% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.1 triples?** (línea 0.5; 30.4 minutos esperados)

En corto:

- La pasó en 19 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 11 de 16, con 1.1 de media (últimos 60 partidos)
- El rival es #6 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Su zona principal es triple frontal (21% de sus tiros, 33% de acierto); el rival es #4 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 43% (35% de acierto), corte 19% (91% de acierto), penetración 13% (38% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.8 triples intentados esperados al 34%
- El rival no tiene a Coby White (3.3 triples por partido), Moussa Diabate (0.0 triples por partido)
- Su equipo no tiene a Paolo Banchero, Franz Wagner: más tiros y balón para él
- Minutos: 30 esperados (titular, ±5)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 30.4 esperados (titular, ±4.7).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (30 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 2.8 triples intentados (su ritmo 3.2 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede +14% de triples por minuto a pívots (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 0, 2 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ✅ Bajas del rival: sin Coby White, Moussa Diabate (titulares); +3.4% en esta estadística.
- ⚠️ Goga Bitadze ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +2%, asistencias +9%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +5%, asistencias +5%).
- ⚠️ Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.1** (por componentes 0.9 · por tasa por minuto y defensa rival 1.1): 2.8 triples intentados (su ritmo 3.2 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 29.6 | 31.6 | 29.9 | 27.5 |
| Triples anotados | 1.0 | 1.0 | 1.0 | 0.9 | 1.2 |
| Triples intentados | 3.8 | 3.3 | 2.8 | 2.9 | 3.5 |
| % triples | 26.3% | 30.3% | 34.5% | 30.2% | 35.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +7%, vs defensa débil +2%; rebotes: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +11%; asistencias: vs defensa fuerte +1%, vs defensa media +15%, vs defensa débil -11%; triples: vs defensa fuerte -30%, vs defensa media +10%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 38% | 79% | 67% | 68% |
| triple frontal | 21% | 33% | 35% | 36% |
| pintura | 19% | 38% | 45% | 45% |
| triple de esquina | 14% | 33% | 38% | 38% |
| media distancia | 7% | 43% | 41% | 37% |

## LA Clippers @ Indiana Pacers

Diferencia esperada: Indiana Pacers por 9.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Pascal Siakam (Day-To-Day); Jordan Miller (Out); Darius Garland (Day-To-Day); Tyrese Haliburton (Out); Isaiah Jackson (Out); Ben Sheppard (Out); Quenton Jackson (Out); Baba Miller (Day-To-Day); Jarace Walker (Day-To-Day); Bradley Beal (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| IND | Pascal Siakam | 20.8 | 20.3 | -1% | 5.2 | -0.3" |
| IND | Aaron Nesmith | 15.1 | 19.1 | +2% | 3.8 | +0.3" |
| IND | Andrew Nembhard | 13.3 | 8.7 | +2% | 2.6 | -0.7" |
| LAC | Brandon Ingram | 15.9 | 16.8 | +1% | 4.5 | +0.2" |
| IND | Kelly Oubre Jr. | 14.2 | 14.1 | +2% | 4.0 | +3.3" |
| IND | Ivica Zubac | 13.0 | 14.5 | +2% | 10.5 | -0.5" |
| LAC | Max Strus | 9.8 | 9.3 | +2% | 5.2 | +0.2" |
| LAC | Aaron Gordon | 10.8 | 9.5 | +0% | 5.2 | +0.2" |
| LAC | Darius Garland | 15.3 | 15.8 | +2% | 2.0 | -3.8" |
| LAC | Brook Lopez | 13.5 | 11.0 | +4% | 5.5 | +0.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Aaron Gordon: menos de 1.5 triples** | **71%** | 77% | 63% | 0.9 ± 1.0 | 9/10 | 22/27 | 0 | 1.50 (67%) |
| **Andrew Nembhard: más de 0.5 robos** | **67%** | 68% | 65% | 1.0 ± 1.0 | 8/10 | 19/28 | 0, 1, 1 | 1.47 (68%) |
| **Aaron Gordon: menos de 14.5 puntos** | **66%** | 76% | 53% | 10.8 ± 5.3 | 9/10 | 20/27 | 12 | 1.80 (56%) |
| **Andrew Nembhard: más de 0.5 robos+tapones** | **66%** | 71% | 58% | 1.1 ± 1.1 | 8/10 | 20/28 | 0, 2, 1 | 1.65 (60%) |
| **Darius Garland: menos de 2.5 triples** | **65%** | 70% | 57% | 1.8 ± 1.5 | 8/10 | 16/28 | 1, 6, 2, 1, 3 | 1.77 (56%) |
| **Keaton Wagler: menos de 3.5 asistencias** | **64%** | 70% | 56% | 2.7 ± 1.8 | 8/10 | 20/30 | 2 | 1.67 (60%) |
| **Darius Garland: menos de 19.5 puntos** | **64%** | 70% | 55% | 15.3 ± 8.0 | 7/10 | 15/28 | 18, 30, 12, 29, 20 | 1.69 (59%) |
| **Brook Lopez: más de 0.5 tapones** | **64%** | 67% | 59% | 1.0 ± 1.0 | 9/10 | 23/31 | 1, 2, 0 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### Aaron Gordon (aleros/ala-pívots) vs Indiana Pacers

- Minutos esperados: **26.5** (± 4.4); 60 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Aaron Gordon: menos de 1.5 triples** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra aleros/ala-pívots en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 0.9 triples?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 22 de 27 esta temporada (falló con 2, 2, 2, 2)
- Con 23+ minutos (hoy se esperan 27): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 18 de 23 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 17 de 24, con 1.3 de media (últimos 60 partidos)
- El rival es #20 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 27% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 26% (29% de acierto), penetración 20% (46% de acierto), creado 16% (29% de acierto); en recibe y tira el rival es #12 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 31%
- Minutos: 27 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 26.5 esperados (titular, ±4.4).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (27 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.6 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): 3.3 triples intentados (su ritmo 4.6 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 26.1 | 28.0 | 27.6 | 27.0 |
| Triples anotados | 0.6 | 0.7 | 0.9 | 1.5 | 0.0 |
| Triples intentados | 3.6 | 3.0 | 3.4 | 4.2 | 6.0 |
| % triples | 16.7% | 23.3% | 25.0% | 35.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media +1%, vs defensa débil -1%; rebotes: vs defensa fuerte -14%, vs defensa media -3%, vs defensa débil +17%; asistencias: vs defensa fuerte -13%, vs defensa media -6%, vs defensa débil +20%; triples: vs defensa fuerte -9%, vs defensa media +29%, vs defensa débil -14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 67% | 67% | 67% |
| triple frontal | 28% | 27% | 35% | 34% |
| pintura | 16% | 34% | 45% | 47% |
| triple de esquina | 11% | 39% | 38% | 39% |
| media distancia | 10% | 42% | 41% | 43% |

#### Andrew Nembhard (bases/escoltas) vs LA Clippers

- Minutos esperados: **30.4** (± 4.3); 84 partidos en la base.
- Tyrese Haliburton ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Andrew Nembhard: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos: +8% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.0 robos?** (línea 0.5; 30.4 minutos esperados)

En corto:

- La pasó en 19 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 15 de 19, con 1.0 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 15%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- Minutos: 30 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 30.4 esperados (titular, ±4.3).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (28 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.9% de las pérdidas del rival en pista × 13.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +8% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +8%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Tyrese Haliburton ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Quenton Jackson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 11.9% de las pérdidas del rival en pista × 13.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.8 | 31.3 | 32.2 | 31.6 | 29.7 |
| Robos | 1.2 | 1.2 | 0.9 | 0.9 | 0.7 |
| % de las pérdidas del rival que roba | 18.2% | 15.2% | 10.8% | 12.0% | 13.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +6%; rebotes: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +1%; asistencias: vs defensa fuerte -9%, vs defensa media -3%, vs defensa débil +10%; triples: vs defensa fuerte -3%, vs defensa media -3%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 36% | 35% | 36% |
| pintura | 22% | 45% | 45% | 45% |
| media distancia | 21% | 37% | 41% | 41% |
| bajo el aro | 16% | 60% | 67% | 70% |
| triple de esquina | 4% | 34% | 38% | 38% |

#### Darius Garland (bases/escoltas) vs Indiana Pacers

- Minutos esperados: **26.0** (± 11.0); 74 partidos en la base.
- en el parte de lesiones: day-to-day
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Darius Garland: menos de 2.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Indiana Pacers contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.8 triples?** (línea 2.5; 26.0 minutos esperados)

En corto:

- La pasó en 16 de 28 esta temporada (falló con 3, 5, 3, 4)
- Con 22+ minutos (hoy se esperan 26): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 13 de 21, con 2.3 de media (últimos 60 partidos)
- El rival es #22 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 37% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): creado 44% (43% de acierto), penetración 43% (54% de acierto), recibe y tira 11% (27% de acierto); en creado el rival es #28 de 30 en lo que deja (#1 = el que más; 0.90 puntos por tiro frente a 0.94 de media)
- Oportunidades: 5.0 triples intentados esperados al 37%
- Minutos: 26 esperados (titular, ±11)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 26.0 esperados (titular, ±11.0).
- ✅ Forma: 1.2 en sus últimos 5, 2.2 esta temporada (28 partidos), 2.7 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.0 triples intentados (su ritmo 7.1 por 36'; el rival concede -5% de triples en su reparto) × 37% esperado.
- ✅ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'1", 3.8 pulgadas menos que los bases/escoltas del rival (-1.3% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 6, 2, 1, 3 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones, falla en partidos normales (9 de 28 esta temporada).
- Triples **1.8** (por componentes 1.8 · por tasa por minuto y defensa rival 1.8): 5.0 triples intentados (su ritmo 7.1 por 36'; el rival concede -5% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 28.6 | 31.3 | 29.8 | 31.2 |
| Triples anotados | 1.2 | 1.7 | 2.2 | 2.7 | 2.6 |
| Triples intentados | 4.6 | 4.5 | 6.1 | 6.8 | 6.0 |
| % triples | 26.1% | 37.8% | 36.6% | 39.7% | 43.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -7%, vs defensa débil +7%; rebotes: vs defensa fuerte -8%, vs defensa media +30%, vs defensa débil -3%; asistencias: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +1%; triples: vs defensa fuerte -12%, vs defensa media +11%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 37% | 35% | 34% |
| pintura | 30% | 49% | 45% | 47% |
| bajo el aro | 15% | 67% | 67% | 67% |
| media distancia | 11% | 44% | 41% | 43% |
| triple de esquina | 3% | 44% | 38% | 39% |

#### Keaton Wagler (bases/escoltas) vs Indiana Pacers

- Minutos esperados: **23.6** (± 5.1); 30 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe
- Su prop más probable hoy: **Keaton Wagler: menos de 3.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Indiana Pacers contra bases/escoltas en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.7 asistencias?** (línea 3.5; 23.6 minutos esperados)

En corto:

- La pasó en 20 de 30 esta temporada (falló con 5, 4, 4, 5)
- Con 20+ minutos (hoy se esperan 24): 5 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 8 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 20+ minutos: 4 de 6, con 2.7 de media (últimos 60 partidos)
- El rival es #17 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 2.4 por partido si sus compañeros metieran lo normal (tiene 2.2; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.7%
- Oportunidades: asiste el 16% de las canastas de sus compañeros con él en pista
- Minutos: 24 esperados (titular, ±5)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 23.6 esperados (titular, ±5.1).
- ✅ Forma: 2.2 en sus últimos 5, 2.5 esta temporada (30 partidos) (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 15.5% de las canastas de sus compañeros en pista × 16.5 canastas de compañeros esperadas (su equipo 41.1 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe.

- Asistencias **2.7** (por componentes 2.6 · por tasa por minuto y defensa rival 2.6): asiste el 15.5% de las canastas de sus compañeros en pista × 16.5 canastas de compañeros esperadas (su equipo 41.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 22.9 | 21.6 | - | 28.0 |
| Asistencias | 2.2 | 2.2 | 2.5 | - | 2.0 |
| % de las canastas de compañeros que asiste | 12.5% | 14.0% | 15.8% | - | 7.9% |
| Pérdidas por jugada | 5.4% | 7.5% | 11.9% | - | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media +14%, vs defensa débil +2%; rebotes: vs defensa fuerte +4%, vs defensa media +1%, vs defensa débil -4%; asistencias: vs defensa fuerte +7%, vs defensa media +3%, vs defensa débil -13%; triples: vs defensa fuerte -16%, vs defensa media -11%, vs defensa débil +29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 30% | 35% | 34% |
| pintura | 21% | 33% | 45% | 47% |
| bajo el aro | 17% | 55% | 67% | 67% |
| media distancia | 14% | 34% | 41% | 43% |
| triple de esquina | 4% | 37% | 38% | 39% |

#### Brook Lopez (pívots) vs Indiana Pacers

- Minutos esperados: **25.3** (± 5.8); 101 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Brook Lopez: más de 0.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra pívots en tapones: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 tapones?** (línea 0.5; 25.3 minutos esperados)

En corto:

- La pasó en 23 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 9 de 9, con 1.7 de media (últimos 60 partidos)
- El rival es #18 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de tapón (últimos 10): 26.6 tiros de 2 del rival por partido con él en pista; taponó el 4.5%
- El rival es #12 de 30 en tiros de 2 por partido (#1 = el que más; 51.7)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
- Minutos: 25 esperados (titular, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 25.3 esperados (titular, ±5.8).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (31 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.7% de los tiros de 2 del rival en pista × 52.0 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -2% de tapones por minuto a pívots (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): tapona el 3.7% de los tiros de 2 del rival en pista × 52.0 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 24.3 | 24.2 | 22.5 | 27.3 |
| Tapones | 1.2 | 1.2 | 0.9 | 1.2 | 1.0 |
| % de los tiros de 2 del rival que tapona | 4.5% | 4.5% | 3.3% | 5.0% | 3.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +3%, vs defensa débil +8%; rebotes: vs defensa fuerte -13%, vs defensa media +9%, vs defensa débil +6%; asistencias: vs defensa fuerte +13%, vs defensa media -8%, vs defensa débil -6%; triples: vs defensa fuerte -10%, vs defensa media -6%, vs defensa débil +16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 38% | 35% | 34% |
| pintura | 23% | 49% | 45% | 47% |
| bajo el aro | 18% | 68% | 67% | 67% |
| triple de esquina | 8% | 47% | 38% | 39% |
| media distancia | 8% | 38% | 41% | 43% |

## Miami Heat @ Dallas Mavericks

Diferencia esperada: Miami Heat por 1.5.

Parte de lesiones: P.J. Washington (Out); Dereck Lively II (Out); Jett Howard (Out); Tobi Lawal (Out); Kyrie Irving (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DAL | Cooper Flagg | 30.0 | 33.7 | +1% | 8.0 | -0.1" |
| MIA | Davion Mitchell | 13.2 | 10.9 | +1% | 2.8 | -3.7" |
| MIA | Bam Adebayo | 18.2 | 20.3 | +0% | 8.6 | -2.0" |
| DAL | Daniel Gafford | 13.8 | 14.5 | +0% | 9.3 | +0.9" |
| MIA | Giannis Antetokounmpo | 25.3 | 24.7 | +2% | 11.2 | +2.5" |
| DAL | Caleb Martin | 10.1 | 10.4 | +1% | 4.5 | -4.1" |
| DAL | Morez Johnson Jr. | 10.9 | 9.2 | +1% | 7.6 | -0.1" |
| DAL | Zaccharie Risacher | 11.0 | 11.0 | +1% | 4.9 | -1.1" |
| MIA | Pelle Larsson | 10.5 | 11.3 | +1% | 3.3 | +1.3" |
| MIA | Klay Thompson | 13.1 | 12.7 | +1% | 2.1 | +1.3" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Daniel Gafford | **más de 6.5 rebotes** | **75%** | 1.33 | 9.3 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Bam Adebayo: menos de 1.5 triples** | **67%** | 68% | 65% | 1.0 ± 1.1 | 5/10 | 22/32 | 0, 1, 0 | 1.44 (69%) |
| **Cooper Flagg: menos de 1.5 tapones** | **65%** | 66% | 64% | 1.1 ± 1.1 | 6/10 | 22/29 | 3, 1, 0 | 1.46 (69%) |
| **Daniel Gafford: menos de 0.5 triples** | **65%** | 64% | 68% | 0.5 ± 0.7 | 5/10 | 23/30 | 0, 0, 0 | 1.39 (72%) |
| **Daniel Gafford: más de 0.5 robos** | **65%** | 68% | 61% | 1.2 ± 1.2 | 7/10 | 17/30 | 1, 1, 1 | 1.57 (64%) |
| **Pelle Larsson: más de 0.5 triples** | **64%** | 64% | 65% | 1.1 ± 1.1 | 6/10 | 21/28 | 1, 0, 1 | 1.44 (69%) |
| **Zaccharie Risacher: menos de 1.5 asistencias** | **64%** | 65% | 62% | 1.2 ± 1.2 | 7/10 | 21/30 | 1, 3, 0, 2, 0 | 1.52 (66%) |
| **Santi Aldama: menos de 1.5 triples** ⚠️ suplente | **64%** | 64% | 63% | 1.3 ± 1.2 | 7/10 | 16/21 | - | 1.48 (68%) |
| **Giannis Antetokounmpo: más de 0.5 robos** | **63%** | 64% | 62% | 1.0 ± 1.0 | 7/10 | 20/30 | 0, 1 | 1.49 (67%) |

### Fichas de los jugadores destacados

#### Bam Adebayo (pívots) vs Dallas Mavericks

- Minutos esperados: **31.7** (± 5.7); 99 partidos en la base.
- Su prop más probable hoy: **Bam Adebayo: menos de 1.5 triples** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Dallas Mavericks contra pívots en triples: -7% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.0 triples?** (línea 1.5; 31.7 minutos esperados)

En corto:

- La pasó en 22 de 32 esta temporada (falló con 2, 2, 2, 2)
- Con 28+ minutos (hoy se esperan 32): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 12 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 13 de 21, con 1.3 de media (últimos 60 partidos)
- El rival es #25 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -12% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 30% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 38% (41% de acierto), creado 21% (49% de acierto), penetración 17% (65% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 31%
- Minutos: 32 esperados (titular, ±6)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.7 esperados (titular, ±5.7).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (32 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 3.9 por 36'; el rival concede -1% de triples en su reparto) × 31% esperado.
- ✅ Defensa: el rival concede -12% de triples por minuto a pívots (defensa fuerte); ajuste aplicado -7%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'9", 2.0 pulgadas menos que los pívots del rival (-0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 0 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.

- Triples **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): 3.5 triples intentados (su ritmo 3.9 por 36'; el rival concede -1% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 31.9 | 33.0 | 32.0 | 29.0 |
| Triples anotados | 0.6 | 1.2 | 1.0 | 1.7 | 0.3 |
| Triples intentados | 3.0 | 3.8 | 3.3 | 5.3 | 4.7 |
| % triples | 20.0% | 31.6% | 29.2% | 31.3% | 7.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media -3%, vs defensa débil +16%; rebotes: vs defensa fuerte -1%, vs defensa media -6%, vs defensa débil +3%; asistencias: vs defensa fuerte +3%, vs defensa media -13%, vs defensa débil +4%; triples: vs defensa fuerte -16%, vs defensa media +0%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 48% | 45% | 46% |
| bajo el aro | 25% | 70% | 67% | 68% |
| triple frontal | 20% | 30% | 35% | 35% |
| media distancia | 13% | 41% | 41% | 44% |
| triple de esquina | 11% | 33% | 38% | 36% |

#### Cooper Flagg (aleros/ala-pívots) vs Miami Heat

- Minutos esperados: **38.2** (± 3.0); 92 partidos en la base.
- P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyrie Irving, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -0%, asistencias +5%)
- Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cooper Flagg: menos de 1.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra aleros/ala-pívots en tapones: -4% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.1 tapones?** (línea 1.5; 38.2 minutos esperados)

En corto:

- La pasó en 22 de 29 esta temporada (falló con 2, 2, 2, 2)
- Con 34+ minutos (hoy se esperan 38): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 14 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 34+ minutos: 8 de 11, con 1.0 de media (últimos 60 partidos)
- El rival es #20 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de tapón (últimos 10): 39.9 tiros de 2 del rival por partido con él en pista; taponó el 3.3%
- El rival es #13 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
- El 48% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #10 de 30
- Minutos: 38 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 38.2 esperados (titular, ±3.0).
- ❌ Forma: 1.6 en sus últimos 5, 1.0 esta temporada (29 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 2.8% de los tiros de 2 del rival en pista × 53.8 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -4% de tapones por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -4%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 1, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyrie Irving, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -0%, asistencias +5%).
- ⚠️ Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): tapona el 2.8% de los tiros de 2 del rival en pista × 53.8 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.4 | 38.4 | 35.3 | 33.6 | 35.0 |
| Tapones | 1.6 | 1.3 | 1.0 | 1.0 | 1.3 |
| % de los tiros de 2 del rival que tapona | 4.0% | 3.3% | 2.8% | 2.5% | 2.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +10%, vs defensa débil -0%; rebotes: vs defensa fuerte -2%, vs defensa media -2%, vs defensa débil +7%; asistencias: vs defensa fuerte -15%, vs defensa media -3%, vs defensa débil +15%; triples: vs defensa fuerte -16%, vs defensa media +19%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 47% | 45% | 47% |
| bajo el aro | 27% | 72% | 67% | 65% |
| triple frontal | 21% | 29% | 35% | 36% |
| media distancia | 19% | 40% | 41% | 42% |
| triple de esquina | 3% | 37% | 38% | 39% |

#### Daniel Gafford (aleros/ala-pívots) vs Miami Heat

- Minutos esperados: **30.8** (± 4.5); 83 partidos en la base.
- P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyrie Irving, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -4%, asistencias -2%)
- Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Daniel Gafford: menos de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Miami Heat contra aleros/ala-pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 0.5 triples?** (línea 0.5; 30.8 minutos esperados)

En corto:

- La pasó en 23 de 30 esta temporada (falló con 1, 1, 1, 2)
- Con 27+ minutos (hoy se esperan 31): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 16 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 5 de 6, con 0.2 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (4% de sus tiros, 48% de acierto); el rival es #6 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): corte 37% (79% de acierto), palmeo 19% (67% de acierto), penetración 14% (69% de acierto); en corte el rival es #17 de 30 en lo que deja (#1 = el que más; 1.53 puntos por tiro frente a 1.54 de media)
- Oportunidades: 1.0 triples intentados esperados al 48%
- Su equipo no tiene a Kyrie Irving: más tiros y balón para él
- Minutos: 31 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 30.8 esperados (titular, ±4.5).
- ✅ Forma: 0.4 en sus últimos 5, 0.3 esta temporada (30 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.0 triples intentados (su ritmo 1.2 por 36'; el rival concede +1% de triples en su reparto) × 48% esperado.
- ❌ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +3%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyrie Irving, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -4%, asistencias -2%).
- ⚠️ Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Kyrie Irving: más tiros para él.
- Triples **0.5** (por componentes 0.5 · por tasa por minuto y defensa rival 0.5): 1.0 triples intentados (su ritmo 1.2 por 36'; el rival concede +1% de triples en su reparto) × 48% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.6 | 30.4 | 24.9 | 21.7 | 22.7 |
| Triples anotados | 0.4 | 0.8 | 0.3 | 0.0 | 0.0 |
| Triples intentados | 0.8 | 1.2 | 0.5 | 0.0 | 0.0 |
| % triples | 50.0% | 66.7% | 71.4% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -8%, vs defensa débil +4%; rebotes: vs defensa fuerte -3%, vs defensa media -4%, vs defensa débil +9%; asistencias: vs defensa fuerte -2%, vs defensa media -9%, vs defensa débil +10%; triples: vs defensa fuerte +9%, vs defensa media -36%, vs defensa débil +33%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 68% | 73% | 67% | 65% |
| pintura | 24% | 48% | 45% | 47% |
| triple frontal | 4% | 48% | 35% | 36% |
| media distancia | 3% | 42% | 41% | 42% |
| triple de esquina | 1% | 39% | 38% | 39% |

#### Pelle Larsson (bases/escoltas) vs Dallas Mavericks

- Minutos esperados: **25.5** (± 4.6); 92 partidos en la base.
- Su prop más probable hoy: **Pelle Larsson: más de 0.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Dallas Mavericks contra bases/escoltas en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 triples?** (línea 0.5; 25.5 minutos esperados)

En corto:

- La pasó en 21 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 14 de 17, con 1.4 de media (últimos 60 partidos)
- El rival es #10 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 32% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 37% (28% de acierto), penetración 31% (61% de acierto), aro 11% (83% de acierto); en recibe y tira el rival es #16 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.1 triples intentados esperados al 34%
- Minutos: 26 esperados (titular, ±5)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 25.5 esperados (titular, ±4.6).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (28 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.1 triples intentados (su ritmo 4.3 por 36'; el rival concede -1% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede +2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.1 triples intentados (su ritmo 4.3 por 36'; el rival concede -1% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.0 | 26.6 | 27.5 | 27.3 | 28.3 |
| Triples anotados | 1.2 | 0.9 | 1.2 | 0.8 | 0.7 |
| Triples intentados | 3.2 | 3.1 | 3.1 | 2.7 | 3.3 |
| % triples | 37.5% | 29.0% | 37.5% | 31.2% | 20.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +2%; rebotes: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +7%; asistencias: vs defensa fuerte -15%, vs defensa media -0%, vs defensa débil +13%; triples: vs defensa fuerte -28%, vs defensa media +15%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 69% | 67% | 68% |
| triple frontal | 27% | 32% | 35% | 35% |
| pintura | 24% | 47% | 45% | 46% |
| triple de esquina | 10% | 40% | 38% | 36% |
| media distancia | 3% | 32% | 41% | 44% |

#### Zaccharie Risacher (aleros/ala-pívots) vs Miami Heat

- Minutos esperados: **26.5** (± 6.1); 95 partidos en la base.
- P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyrie Irving, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -2%, asistencias -2%)
- Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Zaccharie Risacher: menos de 1.5 asistencias** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra aleros/ala-pívots en asistencias: +6% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.2 asistencias?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 21 de 30 esta temporada (falló con 2, 2, 2, 2)
- Con 23+ minutos (hoy se esperan 27): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 9 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 8 de 13, con 1.2 de media (últimos 60 partidos)
- El rival es #8 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +6% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 101% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.3%
- Oportunidades: asiste el 6% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Kyrie Irving: más tiros y balón para él
- Minutos: 27 esperados (titular, ±6)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 26.5 esperados (titular, ±6.1).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (30 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 6.4% de las canastas de sus compañeros en pista × 19.5 canastas de compañeros esperadas (su equipo 43.7 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +6% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 3, 0, 2, 0 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyrie Irving, la estrella de su equipo (10 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -2%, asistencias -2%).
- ⚠️ Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, sin Kyrie Irving: más tiros para él.
- Asistencias **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): asiste el 6.4% de las canastas de sus compañeros en pista × 19.5 canastas de compañeros esperadas (su equipo 43.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.8 | 25.3 | 24.6 | 21.7 | 24.0 |
| Asistencias | 1.2 | 1.0 | 1.1 | 1.1 | 1.2 |
| % de las canastas de compañeros que asiste | 5.4% | 5.0% | 5.9% | 6.1% | 6.0% |
| Pérdidas por jugada | 5.3% | 7.3% | 9.5% | 9.0% | 12.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -6%, vs defensa débil +8%; rebotes: vs defensa fuerte -8%, vs defensa media +0%, vs defensa débil +11%; asistencias: vs defensa fuerte +1%, vs defensa media +11%, vs defensa débil -9%; triples: vs defensa fuerte -2%, vs defensa media +3%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 67% | 67% | 65% |
| triple frontal | 33% | 34% | 35% | 36% |
| pintura | 14% | 46% | 45% | 47% |
| triple de esquina | 12% | 33% | 38% | 39% |
| media distancia | 5% | 40% | 41% | 42% |

## San Antonio Spurs @ Memphis Grizzlies

Diferencia esperada: San Antonio Spurs por 3.5.

Parte de lesiones: Jordan McLaughlin (Day-To-Day); Ty Jerome (Out); De'Aaron Fox (Out); Quinten Post (Out); Kris Murray (Day-To-Day); Lawson Lovering (Day-To-Day); Jayden Quaintance (Out); Victor Wembanyama (Day-To-Day); Maliq Brown (Day-To-Day); Karim Lopez (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SA | Victor Wembanyama | 31.1 | 33.7 | -1% | 13.4 | +9.0" |
| MEM | Cam Spencer | 16.3 | 17.8 | -3% | 4.2 | -1.5" |
| SA | Stephon Castle | 17.8 | 17.4 | +2% | 4.9 | +3.7" |
| SA | Devin Vassell | 12.4 | 13.0 | +1% | 4.1 | +2.7" |
| SA | Dylan Harper | 18.6 | 18.3 | +2% | 5.0 | +2.7" |
| SA | Julian Champagnie | 10.5 | 9.4 | -1% | 5.8 | -0.0" |
| MEM | Cedric Coward | 16.3 | 22.8 | -5% | 7.0 | -4.4" |
| MEM | Kris Murray | 5.8 | 5.8 | -6% | 3.9 | -1.4" |
| MEM | Cameron Boozer | 12.2 | 14.8 | -5% | 6.3 | -1.4" |
| MEM | Jaylen Wells | 8.3 | 7.1 | -6% | 3.0 | -2.4" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Victor Wembanyama | **más de 39.5 pts+reb+ast** | **75%** | 1.33 | 47.2 | 10/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Cam Spencer: más de 0.5 robos** | **69%** | 73% | 64% | 1.3 ± 1.1 | 9/10 | 20/34 | 2, 0, 1, 0, 0 | 1.47 (68%) |
| **Tobias Harris: más de 0.5 triples** ⚠️ suplente | **65%** | 67% | 64% | 1.1 ± 1.1 | 6/10 | 5/7 | - | 1.48 (68%) |
| **Cameron Boozer: menos de 1.5 triples** ⚠️ suplente | **65%** | 68% | 60% | 1.2 ± 1.6 | 8/10 | 12/20 | - | 1.56 (64%) |
| **Zach Edey: menos de 1.5 tapones** | **64%** | 66% | 61% | 1.2 ± 1.2 | 7/10 | 18/28 | 0, 1, 2 | 1.54 (65%) |
| **Stephon Castle: más de 1.5 triples** | **64%** | 67% | 59% | 2.3 ± 1.5 | 7/10 | 25/34 | 2, 0, 2 | 1.61 (62%) |
| **Victor Wembanyama: más de 1.5 triples** | **63%** | 65% | 59% | 2.2 ± 1.5 | 8/10 | 22/31 | 4, 1, 3 | 1.61 (62%) |
| **Cedric Coward: más de 0.5 robos** | **62%** | 62% | 64% | 1.0 ± 1.0 | 7/10 | 24/33 | 1, 0, 0, 0 | 1.46 (69%) |
| **Dylan Harper: menos de 1.5 triples** | **62%** | 63% | 60% | 1.3 ± 1.2 | 7/10 | 19/28 | 0, 2, 0, 1 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Cam Spencer (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **32.9** (± 3.0); 98 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cam Spencer: más de 0.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra bases/escoltas en robos: -10% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.3 robos?** (línea 0.5; 32.9 minutos esperados)

En corto:

- La pasó en 20 de 34 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 5 de 6, con 2.0 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.7 balones por partido con él en pista y robó el 22%
- El rival es #27 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.9 esperados (titular, ±3.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.1 esta temporada (34 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.2% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -10% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -10%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 0, 1, 0, 0 (2 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 14.2% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 32.8 | 26.6 | 24.7 | 28.6 |
| Robos | 2.0 | 2.1 | 1.1 | 0.7 | 0.6 |
| % de las pérdidas del rival que roba | 17.5% | 21.6% | 14.1% | 9.6% | 10.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -10%, vs defensa débil +19%; rebotes: vs defensa fuerte -7%, vs defensa media -13%, vs defensa débil +18%; asistencias: vs defensa fuerte -5%, vs defensa media -4%, vs defensa débil +9%; triples: vs defensa fuerte -21%, vs defensa media -7%, vs defensa débil +28%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 44% | 35% | 35% |
| pintura | 25% | 51% | 45% | 42% |
| media distancia | 15% | 48% | 41% | 41% |
| bajo el aro | 7% | 68% | 67% | 63% |
| triple de esquina | 5% | 44% | 38% | 35% |

#### Tobias Harris (aleros/ala-pívots) vs Memphis Grizzlies

- Minutos esperados: **23.9** (± 3.4); 76 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- cambio de rol esta temporada (por minuto): reb +58%; se da más peso a la línea de la casa
- Su prop más probable hoy: **Tobias Harris: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra aleros/ala-pívots en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.1 triples?** (línea 0.5; 23.9 minutos esperados)

En corto:

- La pasó en 5 de 7 esta temporada (falló con 0, 0)
- Con 20+ minutos (hoy se esperan 24): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 8 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 11 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #22 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Su zona principal es triple frontal (18% de sus tiros, 36% de acierto); el rival es #28 de 30 en acierto que deja ahí (33%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 28% (44% de acierto), penetración 27% (50% de acierto), creado 22% (34% de acierto); en recibe y tira el rival es #26 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.2 triples intentados esperados al 36%
- Minutos: 24 esperados (suplente, ±3)

Razonamiento (1 factores a favor, 2 en contra):

- ❌ Minutos: 23.9 esperados (suplente, ±3.4).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (7 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 4.7 por 36'; el rival concede +1% de triples en su reparto) × 36% esperado.
- ❌ Defensa: el rival concede -4% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ cambio de rol esta temporada (por minuto): reb +58%; se da más peso a la línea de la casa.

- ⚠️ Alertas: suplente.
- Triples **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): 3.2 triples intentados (su ritmo 4.7 por 36'; el rival concede +1% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 24.3 | 22.7 | 28.5 | - |
| Triples anotados | 1.2 | 1.0 | 1.1 | 1.3 | - |
| Triples intentados | 3.2 | 2.9 | 2.9 | 3.6 | - |
| % triples | 37.5% | 34.5% | 40.0% | 36.0% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -16%, vs defensa media +6%, vs defensa débil +6%; rebotes: vs defensa fuerte -0%, vs defensa media -4%, vs defensa débil +4%; asistencias: vs defensa fuerte +3%, vs defensa media -22%, vs defensa débil +18%; triples: vs defensa fuerte -13%, vs defensa media +5%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 28% | 46% | 45% | 45% |
| bajo el aro | 20% | 65% | 67% | 67% |
| triple frontal | 18% | 36% | 35% | 33% |
| media distancia | 18% | 43% | 41% | 41% |
| triple de esquina | 15% | 37% | 38% | 40% |

#### Cameron Boozer (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **24.5** (± 3.9); 20 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cameron Boozer: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en triples: -5% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.2 triples?** (línea 1.5; 24.5 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 7, 2, 2, 2)
- Con 20+ minutos (hoy se esperan 24): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 6 de 9 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 4 de 7, con 1.3 de media (últimos 60 partidos)
- El rival es #25 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Su zona principal es triple frontal (36% de sus tiros, 30% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 36% (56% de acierto), recibe y tira 35% (28% de acierto), creado 10% (24% de acierto); en penetración el rival es #27 de 30 en lo que deja (#1 = el que más; 1.01 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.1 triples intentados esperados al 31%
- Minutos: 24 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 24.5 esperados (suplente, ±3.9).
- ✅ Forma: 0.4 en sus últimos 5, 1.6 esta temporada (20 partidos) (línea 1.5).
- ➖ Cómo produce triples: 4.1 triples intentados (su ritmo 6.1 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.
- ✅ Defensa: el rival concede -8% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 4.1 triples intentados (su ritmo 6.1 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.0 | 25.9 | 29.0 | - | - |
| Triples anotados | 0.4 | 1.3 | 1.6 | - | - |
| Triples intentados | 2.8 | 4.2 | 5.2 | - | - |
| % triples | 14.3% | 31.0% | 30.1% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +8%; rebotes: vs defensa fuerte -7%, vs defensa media +9%, vs defensa débil -1%; asistencias: vs defensa fuerte +41%, vs defensa media -34%, vs defensa débil -4%; triples: vs defensa fuerte -24%, vs defensa media +26%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 30% | 35% | 35% |
| bajo el aro | 27% | 62% | 67% | 63% |
| pintura | 25% | 43% | 45% | 42% |
| triple de esquina | 6% | 37% | 38% | 35% |
| media distancia | 6% | 39% | 41% | 41% |

#### Zach Edey (pívots) vs San Antonio Spurs

- Minutos esperados: **21.0** (± 3.6); 39 partidos en la base.
- Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Zach Edey: menos de 1.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra pívots en tapones: -10% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.2 tapones?** (línea 1.5; 21.0 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 3, 3, 4, 2)
- Con 17+ minutos (hoy se esperan 21): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 17+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #23 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Oportunidades de tapón (últimos 10): 19.3 tiros de 2 del rival por partido con él en pista; taponó el 7.3%
- El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.3)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
- Minutos: 21 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 21.0 esperados (titular, ±3.6).
- ❌ Forma: 2.4 en sus últimos 5, 1.2 esta temporada (28 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 5.9% de los tiros de 2 del rival en pista × 51.6 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -10% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -10%.
- ❌ Altura: mide 7'3", 3.5 pulgadas más que los pívots del rival (+2.6% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Ty Jerome ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): tapona el 5.9% de los tiros de 2 del rival en pista × 51.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.4 | 21.5 | 20.6 | 25.8 | 24.7 |
| Tapones | 2.4 | 1.4 | 1.2 | 1.9 | 1.0 |
| % de los tiros de 2 del rival que tapona | 12.2% | 7.3% | 5.7% | 7.5% | 4.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media -14%, vs defensa débil +19%; rebotes: vs defensa fuerte +4%, vs defensa media -5%, vs defensa débil +1%; asistencias: vs defensa fuerte -50%, vs defensa media +15%, vs defensa débil +32%; triples: vs defensa fuerte +149%, vs defensa media -100%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 57% | 71% | 67% | 63% |
| pintura | 39% | 48% | 45% | 42% |
| triple frontal | 3% | 38% | 35% | 35% |
| media distancia | 1% | 37% | 41% | 41% |
| triple de esquina | 0% | 38% | 38% | 35% |

#### Stephon Castle (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **32.3** (± 3.3); 120 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Stephon Castle: más de 1.5 triples** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 2.3 triples?** (línea 1.5; 32.3 minutos esperados)

En corto:

- La pasó en 25 de 34 esta temporada (falló con 1, 0, 1, 0)
- Con 28+ minutos (hoy se esperan 32): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 6 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 9 de 18, con 2.0 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (29% de sus tiros, 36% de acierto); el rival es #28 de 30 en acierto que deja ahí (33%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 38% (40% de acierto), penetración 31% (55% de acierto), creado 24% (31% de acierto); en recibe y tira el rival es #26 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 6.2 triples intentados esperados al 35%
- Minutos: 32 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.3 esperados (titular, ±3.3).
- ✅ Forma: 2.6 en sus últimos 5, 2.4 esta temporada (34 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 6.2 triples intentados (su ritmo 6.8 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +0%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ✅ Altura: mide 6'6", 3.7 pulgadas más que los bases/escoltas del rival (+1.3% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **2.3** (por componentes 2.2 · por tasa por minuto y defensa rival 2.3): 6.2 triples intentados (su ritmo 6.8 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 33.5 | 31.6 | 30.7 | 28.7 |
| Triples anotados | 2.6 | 2.2 | 2.4 | 1.3 | 1.3 |
| Triples intentados | 7.4 | 6.7 | 6.4 | 3.7 | 4.0 |
| % triples | 35.1% | 32.8% | 37.8% | 33.6% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +7%; rebotes: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +18%; asistencias: vs defensa fuerte -12%, vs defensa media +10%, vs defensa débil +11%; triples: vs defensa fuerte +0%, vs defensa media -2%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 36% | 35% | 33% |
| bajo el aro | 29% | 63% | 67% | 67% |
| pintura | 25% | 40% | 45% | 45% |
| media distancia | 9% | 37% | 41% | 41% |
| triple de esquina | 9% | 37% | 38% | 40% |

## Milwaukee Bucks @ Oklahoma City Thunder

Diferencia esperada: Oklahoma City Thunder por 12.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: Myles Turner (Out); Kyle Kuzma (Out); Jaylin Williams (Out); Jaime Jaquez Jr. (Out); Ryan Rollins (Out); Jalen Williams (Out); Cason Wallace (Out); Ajay Mitchell (Out); Thomas Sorber (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| OKC | Shai Gilgeous-Alexander | 32.6 | 28.3 | +3% | 4.3 | +1.8" |
| MIL | Kel'el Ware | 15.7 | 14.3 | -6% | 11.2 | -1.7" |
| MIL | Brayden Burries | 17.5 | 14.2 | -4% | 4.9 | -1.1" |
| OKC | Jared McCain | 18.2 | 21.9 | +3% | 3.5 | -1.2" |
| OKC | Isaiah Hartenstein | 10.7 | 8.9 | +1% | 12.3 | +0.5" |
| MIL | AJ Green | 14.8 | 8.2 | -2% | 3.8 | -1.1" |
| MIL | Tyler Herro | 17.7 | 18.4 | -3% | 3.8 | -0.1" |
| MIL | Pete Nance | 7.0 | 5.5 | -2% | 3.0 | +1.3" |
| OKC | Kenrich Williams | 11.3 | 9.1 | +3% | 5.2 | +2.8" |
| OKC | Aday Mara | 14.6 | 14.7 | +2% | 8.9 | +3.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Ousmane Dieng: menos de 1.5 triples** ⚠️ suplente | **68%** | 71% | 64% | 1.0 ± 1.0 | 9/10 | 16/22 | 3, 3 | 1.47 (68%) |
| **Ousmane Dieng: más de 3.5 asistencias** ⚠️ suplente | **67%** | 77% | 52% | 6.1 ± 2.9 | 8/10 | 11/22 | 9, 6 | 1.83 (55%) |
| **Bennett Stirtz: más de 1.5 rebotes** | **66%** | 70% | 60% | 2.9 ± 2.0 | 8/10 | 15/32 | 1 | 1.56 (64%) |
| **Brayden Burries: menos de 10.5 reb+ast** | **66%** | 75% | 52% | 8.4 ± 3.2 | 9/10 | 26/33 | 12 | 1.83 (55%) |
| **Kasparas Jakucionis: menos de 1.5 triples** ⚠️ suplente | **66%** | 69% | 60% | 1.1 ± 1.2 | 7/10 | 18/22 | 1, 0 | 1.56 (64%) |
| **Brayden Burries: menos de 6.5 rebotes** | **65%** | 72% | 54% | 4.9 ± 2.4 | 7/10 | 21/33 | 7 | 1.71 (58%) |
| **Shai Gilgeous-Alexander: más de 1.5 triples** | **65%** | 68% | 60% | 2.5 ± 1.6 | 6/10 | 19/30 | 4, 2 | 1.56 (64%) |
| **Alex Caruso: menos de 1.5 robos** | **65%** | 72% | 54% | 1.1 ± 1.1 | 8/10 | 16/21 | 1, 1 | 1.73 (58%) |

### Fichas de los jugadores destacados

#### Ousmane Dieng (aleros/ala-pívots) vs Oklahoma City Thunder

- Minutos esperados: **27.5** (± 4.4); 75 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma (15 partidos): 28.9 min vs 20.8 con él; ast +30%/min
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ryan Rollins (8 partidos): 32.5 min vs 21.4 con él; pts +14%/min, reb +5%/min, ast +10%/min
- partido desigual (no favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Ousmane Dieng: menos de 1.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra aleros/ala-pívots en triples: +8% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.0 triples?** (línea 1.5; 27.5 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 2, 3, 3, 2)
- Con 23+ minutos (hoy se esperan 27): 3 de 7 en sus últimos 15
- Hoy juega más que de costumbre (27 min frente a 21): con 23+ minutos, esta temporada y la pasada, la pasó 14 de 28 (50%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 15 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 2 de 10, con 2.6 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 32% de acierto); el rival es #10 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 34% (39% de acierto), penetración 33% (57% de acierto), creado 27% (36% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.7 triples intentados esperados al 34%
- Minutos: 27 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 27.5 esperados (suplente, ±4.4).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (22 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.7 triples intentados (su ritmo 5.2 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede +14% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 3 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma (15 partidos): 28.9 min vs 20.8 con él; ast +30%/min.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ryan Rollins (8 partidos): 32.5 min vs 21.4 con él; pts +14%/min, reb +5%/min, ast +10%/min.
- ⚠️ partido desigual (no favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Triples **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): 2.7 triples intentados (su ritmo 5.2 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 21.2 | 17.9 | 20.2 | 32.0 |
| Triples anotados | 0.6 | 0.6 | 0.9 | 1.2 | 3.0 |
| Triples intentados | 2.4 | 2.5 | 2.5 | 3.4 | 5.5 |
| % triples | 25.0% | 24.0% | 33.9% | 34.4% | 54.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +6%, vs defensa media -11%, vs defensa débil +3%; rebotes: vs defensa fuerte +1%, vs defensa media -9%, vs defensa débil +12%; asistencias: vs defensa fuerte +0%, vs defensa media -6%, vs defensa débil +5%; triples: vs defensa fuerte -35%, vs defensa media -5%, vs defensa débil +61%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 32% | 35% | 36% |
| pintura | 21% | 43% | 45% | 41% |
| bajo el aro | 18% | 68% | 67% | 62% |
| media distancia | 14% | 41% | 41% | 40% |
| triple de esquina | 7% | 43% | 38% | 38% |

#### Bennett Stirtz (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **25.9** (± 6.6); 32 partidos en la base.
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Ajay Mitchell ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Bennett Stirtz: más de 1.5 rebotes** (66%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en rebotes: +7% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.9 rebotes?** (línea 1.5; 25.9 minutos esperados)

En corto:

- La pasó en 15 de 32 esta temporada (falló con 1, 1, 1, 1)
- Con 22+ minutos (hoy se esperan 26): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 7 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 3 de 6, con 2.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #6 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #7 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 23.7 tiros fallados del rival y 23.9 de su equipo por partido; se queda el 11% y el 1%; el rival falla 50.4 tiros por partido (#2 de 30, #1 = el que más falla)
- El rival no tiene a Kyle Kuzma (4.5 rebotes por partido), Ryan Rollins (3.7 rebotes por partido)
- Minutos: 26 esperados (titular, ±7)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.9 esperados (titular, ±6.6).
- ✅ Forma: 3.0 en sus últimos 5, 2.0 esta temporada (32 partidos) (línea 1.5).
- ➖ Cómo produce rebotes: defensivos 2.5 = captura el 9.3% de los fallos del rival en pista × 49.4 fallos esperados del rival (liga 46.9) × 54% del partido; ofensivos 0.3 = 1.2% de los fallos de su equipo × 46.2.
- ✅ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Ajay Mitchell ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Rebotes **2.9** (por componentes 2.8 · por tasa por minuto y defensa rival 2.9): defensivos 2.5 = captura el 9.3% de los fallos del rival en pista × 49.4 fallos esperados del rival (liga 46.9) × 54% del partido; ofensivos 0.3 = 1.2% de los fallos de su equipo × 46.2.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.4 | 23.9 | 21.0 | - | 17.0 |
| Rebotes | 3.0 | 2.8 | 2.0 | - | 1.0 |
| % de los fallos del rival que captura | 10.9% | 10.5% | 8.4% | - | 5.6% |
| % de los fallos de su equipo que captura | 0.9% | 1.3% | 0.9% | - | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +18%, vs defensa débil -4%; rebotes: vs defensa fuerte -4%, vs defensa media -14%, vs defensa débil +17%; asistencias: vs defensa fuerte +2%, vs defensa media -7%, vs defensa débil +4%; triples: vs defensa fuerte -22%, vs defensa media +1%, vs defensa débil +25%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 55% | 38% | 35% | 36% |
| bajo el aro | 15% | 66% | 67% | 69% |
| pintura | 14% | 44% | 45% | 43% |
| triple de esquina | 12% | 45% | 38% | 39% |
| media distancia | 5% | 41% | 41% | 42% |

#### Brayden Burries (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **31.9** (± 5.3); 33 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma (7 partidos): 28.4 min vs 24.1 con él; pts +15%/min, reb -21%/min, ast +6%/min
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ryan Rollins: muestra insuficiente (2 partidos sin él)
- partido desigual (no favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Brayden Burries: menos de 10.5 reb+ast** (66%). Con 80% de probabilidad: más de 5.5 / menos de 11.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en reb+ast: -2% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 8.4 reb+ast?** (línea 10.5; 31.9 minutos esperados)

En corto:

- La pasó en 26 de 33 esta temporada (falló con 12, 12, 14, 12)
- Con 28+ minutos (hoy se esperan 32): 4 de 6 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 10 de 14 (últimos 40 partidos)
- El rival es #17 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #5 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 26.9 tiros fallados del rival y 30.5 de su equipo por partido; se queda el 11% y el 7%; el rival falla 48.1 tiros por partido (#12 de 30, #1 = el que más falla)
- Minutos: 32 esperados (titular, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.9 esperados (titular, ±5.3).
- ✅ Forma: 8.0 en sus últimos 5, 8.2 esta temporada (33 partidos) (línea 10.5).
- ➖ Cómo produce rebotes: defensivos 3.2 = captura el 13.2% de los fallos del rival en pista × 46.2 fallos esperados del rival (liga 46.9) × 66% del partido; ofensivos 1.7 = 6.7% de los fallos de su equipo × 49.4.
- ➖ Cómo produce asistencias: asiste el 15.8% de las canastas de sus compañeros en pista × 18.7 canastas de compañeros esperadas (su equipo 37.5 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -1% de rebotes por minuto a bases/escoltas (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 12 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma (7 partidos): 28.4 min vs 24.1 con él; pts +15%/min, reb -21%/min, ast +6%/min.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ryan Rollins: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (no favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- Rebotes **4.9** (por componentes 4.9 · por tasa por minuto y defensa rival 4.9): defensivos 3.2 = captura el 13.2% de los fallos del rival en pista × 46.2 fallos esperados del rival (liga 46.9) × 66% del partido; ofensivos 1.7 = 6.7% de los fallos de su equipo × 49.4.
- Asistencias **3.5** (por componentes 3.1 · por tasa por minuto y defensa rival 3.6): asiste el 15.8% de las canastas de sus compañeros en pista × 18.7 canastas de compañeros esperadas (su equipo 37.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 28.9 | 25.0 | - | 37.0 |
| Rebotes | 5.6 | 4.9 | 5.5 | - | 7.0 |
| % de los fallos del rival que captura | 9.2% | 10.8% | 14.0% | - | 7.1% |
| % de los fallos de su equipo que captura | 7.5% | 6.6% | 7.5% | - | 10.3% |
| Asistencias | 2.4 | 3.3 | 2.8 | - | 5.0 |
| % de las canastas de compañeros que asiste | 10.6% | 16.7% | 15.6% | - | 18.1% |
| Pérdidas por jugada | 11.3% | 9.7% | 11.3% | - | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +11%; rebotes: vs defensa fuerte +10%, vs defensa media -39%, vs defensa débil +8%; asistencias: vs defensa fuerte -5%, vs defensa media +19%, vs defensa débil -3%; triples: vs defensa fuerte -0%, vs defensa media -12%, vs defensa débil +27%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 31% | 35% | 36% |
| pintura | 27% | 42% | 45% | 41% |
| bajo el aro | 26% | 65% | 67% | 62% |
| triple de esquina | 9% | 38% | 38% | 38% |
| media distancia | 9% | 42% | 41% | 40% |

#### Kasparas Jakucionis (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **17.2** (± 7.7); 75 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma: muestra insuficiente (2 partidos sin él)
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ryan Rollins: muestra insuficiente (2 partidos sin él)
- partido desigual (no favorito por 12.5): los suplentes suelen jugar +4% de minutos si se rompe
- Su prop más probable hoy: **Kasparas Jakucionis: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.1 triples?** (línea 1.5; 17.2 minutos esperados)

En corto:

- La pasó en 18 de 22 esta temporada (falló con 3, 3, 4, 2)
- Con 13+ minutos (hoy se esperan 17): 3 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 15 de 22 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 13+ minutos: 5 de 11, con 2.1 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 34% de acierto); el rival es #10 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 37% (32% de acierto), penetración 32% (55% de acierto), creado 19% (29% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 36%
- Minutos: 17 esperados (suplente, ±8)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 17.2 esperados (suplente, ±7.7).
- ✅ Forma: 0.4 en sus últimos 5, 0.9 esta temporada (22 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 6.6 por 36'; el rival concede +7% de triples en su reparto) × 36% esperado.
- ❌ Defensa: el rival concede +6% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma: muestra insuficiente (2 partidos sin él).
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ryan Rollins: muestra insuficiente (2 partidos sin él).
- ⚠️ partido desigual (no favorito por 12.5): los suplentes suelen jugar +4% de minutos si se rompe.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): 3.4 triples intentados (su ritmo 6.6 por 36'; el rival concede +7% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 15.0 | 16.6 | 17.2 | 17.9 | 14.5 |
| Triples anotados | 0.4 | 1.2 | 0.9 | 1.2 | 0.5 |
| Triples intentados | 2.8 | 3.9 | 3.1 | 2.9 | 2.0 |
| % triples | 14.3% | 30.8% | 27.5% | 42.3% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +1%, vs defensa débil +4%; rebotes: vs defensa fuerte -12%, vs defensa media -11%, vs defensa débil +20%; asistencias: vs defensa fuerte -2%, vs defensa media +0%, vs defensa débil +2%; triples: vs defensa fuerte +8%, vs defensa media -41%, vs defensa débil +35%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 34% | 35% | 36% |
| bajo el aro | 28% | 64% | 67% | 62% |
| triple de esquina | 18% | 39% | 38% | 38% |
| pintura | 12% | 44% | 45% | 41% |
| media distancia | 2% | 38% | 41% | 40% |

#### Shai Gilgeous-Alexander (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **34.8** (± 3.0); 106 partidos en la base.
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Ajay Mitchell ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Shai Gilgeous-Alexander: más de 1.5 triples** (65%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en triples: +8% respecto a la media; ajuste por su historial contra defensas similares: +10%.

**¿Por qué 2.5 triples?** (línea 1.5; 34.8 minutos esperados)

En corto:

- La pasó en 19 de 30 esta temporada (falló con 1, 0, 0, 1)
- Con 31+ minutos (hoy se esperan 35): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 6 de 7, con 3.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +13% frente a la media)
- Su zona principal es triple frontal (22% de sus tiros, 38% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): creado 58% (42% de acierto), penetración 28% (47% de acierto), recibe y tira 8% (41% de acierto); en creado el rival es #1 de 30 en lo que deja (#1 = el que más; 1.03 puntos por tiro frente a 0.94 de media)
- Oportunidades: 6.1 triples intentados esperados al 39%
- El rival no tiene a Kyle Kuzma (1.7 triples por partido), Ryan Rollins (1.6 triples por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 34.8 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 2.2 esta temporada (30 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 6.1 triples intentados (su ritmo 5.7 por 36'; el rival concede +8% de triples en su reparto) × 39% esperado.
- ✅ Defensa: el rival concede +13% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +8%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'6", 1.8 pulgadas más que los bases/escoltas del rival (+0.6% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 2 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Kyle Kuzma, Ryan Rollins (titulares); +3.4% en esta estadística.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Ajay Mitchell ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 12.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: riesgo de paliza.
- Triples **2.5** (por componentes 2.3 · por tasa por minuto y defensa rival 2.4): 6.1 triples intentados (su ritmo 5.7 por 36'; el rival concede +8% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.4 | 35.5 | 34.6 | 33.6 | 34.0 |
| Triples anotados | 1.6 | 1.6 | 2.2 | 1.6 | 3.0 |
| Triples intentados | 4.8 | 4.7 | 6.0 | 4.2 | 4.5 |
| % triples | 33.3% | 34.0% | 36.3% | 38.6% | 66.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +7%; rebotes: vs defensa fuerte -5%, vs defensa media +15%, vs defensa débil -4%; asistencias: vs defensa fuerte -6%, vs defensa media +8%, vs defensa débil +3%; triples: vs defensa fuerte -21%, vs defensa media -6%, vs defensa débil +44%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| media distancia | 29% | 47% | 41% | 42% |
| pintura | 25% | 50% | 45% | 43% |
| bajo el aro | 23% | 67% | 67% | 69% |
| triple frontal | 22% | 38% | 35% | 36% |
| triple de esquina | 1% | 35% | 38% | 39% |

## Brooklyn Nets @ Portland Trail Blazers

Diferencia esperada: Portland Trail Blazers por 9.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Vit Krejci (Out); Shaedon Sharpe (Out); Donovan Clingan (Day-To-Day); Nolan Traore (Out); Damian Lillard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| POR | Deni Avdija | 24.1 | 19.9 | +2% | 7.9 | -1.5" |
| POR | Toumani Camara | 17.0 | 17.4 | +2% | 5.3 | -2.5" |
| BKN | Julius Randle | 20.8 | 23.5 | -3% | 7.0 | +1.5" |
| POR | Ja Morant | 20.8 | 20.3 | -1% | 3.6 | -3.5" |
| BKN | Trey Murphy III | 16.7 | 17.0 | -3% | 4.7 | +0.5" |
| BKN | Mikel Brown Jr. | 16.7 | 18.7 | -1% | 2.9 | +0.7" |
| POR | Jrue Holiday | 15.1 | 13.1 | -0% | 4.1 | -1.5" |
| BKN | Day'Ron Sharpe | 10.4 | 7.7 | +3% | 8.8 | -1.9" |
| POR | Scoot Henderson | 13.2 | 11.9 | -1% | 2.8 | -2.5" |
| BKN | Danny Wolf | 8.9 | 7.2 | -3% | 5.8 | +3.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Deni Avdija | **más de 4.5 asistencias** | **77%** | 1.30 | 6.8 | 8/10 |
| Toumani Camara | **más de 11.5 puntos** | **76%** | 1.31 | 17.0 | 9/10 |
| Toumani Camara | **más de 18.5 pts+reb+ast** | **76%** | 1.32 | 24.5 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Day'Ron Sharpe: más de 0.5 tapones** | **69%** | 73% | 65% | 1.3 ± 1.2 | 8/10 | 22/31 | - | 1.48 (68%) |
| **Deni Avdija: más de 0.5 robos** | **68%** | 71% | 64% | 1.3 ± 1.1 | 7/10 | 20/30 | 1, 1, 1 | 1.49 (67%) |
| **Ja Morant: menos de 1.5 robos** | **67%** | 69% | 64% | 1.2 ± 1.1 | 6/10 | 11/16 | 0 | 1.46 (69%) |
| **Toumani Camara: más de 12.5 puntos** | **64%** | 72% | 51% | 17.0 ± 6.6 | 9/10 | 20/32 | 13, 35, 18 | 1.85 (54%) |
| **Egor Demin: menos de 2.5 rebotes** ⚠️ suplente | **63%** | 65% | 61% | 2.1 ± 1.6 | 7/10 | 15/25 | 2 | 1.53 (66%) |
| **Toumani Camara: más de 14.5 pts+ast** | **63%** | 72% | 50% | 19.2 ± 6.7 | 8/10 | 18/32 | 14, 38, 20 | 1.85 (54%) |
| **Trey Murphy III: más de 3.5 rebotes** | **63%** | 67% | 56% | 4.7 ± 2.2 | 7/10 | 18/23 | 5, 8, 6, 5 | 1.66 (60%) |
| **Julius Randle: más de 0.5 robos** | **63%** | 62% | 64% | 1.2 ± 1.2 | 4/10 | 17/32 | 0, 1, 1, 1 | 1.49 (67%) |

### Fichas de los jugadores destacados

#### Day'Ron Sharpe (pívots) vs Portland Trail Blazers

- Minutos esperados: **28.0** (± 3.0); 86 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Day'Ron Sharpe: más de 0.5 tapones** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra pívots en tapones: +19% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.3 tapones?** (línea 0.5; 28.0 minutos esperados)

En corto:

- La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +19% frente a la media)
- Oportunidades de tapón (últimos 10): 28.5 tiros de 2 del rival por partido con él en pista; taponó el 4.2%
- El rival es #27 de 30 en tiros de 2 por partido (#1 = el que más; 46.0)
- El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.0 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (31 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.0% de los tiros de 2 del rival en pista × 44.9 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +19% de tapones por minuto a pívots (defensa débil); ajuste aplicado +19%.
- ❌ Altura: mide 6'10", 1.9 pulgadas menos que los pívots del rival (-1.4% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.3** (por componentes 1.1 · por tasa por minuto y defensa rival 1.4): tapona el 4.0% de los tiros de 2 del rival en pista × 44.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 28.5 | 25.9 | 19.0 | - |
| Tapones | 0.8 | 1.2 | 1.2 | 0.4 | - |
| % de los tiros de 2 del rival que tapona | 2.6% | 4.2% | 4.5% | 2.0% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +12%, vs defensa débil +7%; rebotes: vs defensa fuerte -6%, vs defensa media +7%, vs defensa débil +3%; asistencias: vs defensa fuerte -9%, vs defensa media +2%, vs defensa débil +7%; triples: vs defensa fuerte -1%, vs defensa media +8%, vs defensa débil -4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 68% | 66% | 67% | 64% |
| pintura | 18% | 46% | 45% | 44% |
| triple frontal | 7% | 35% | 35% | 35% |
| triple de esquina | 5% | 33% | 38% | 37% |
| media distancia | 1% | 35% | 41% | 41% |

#### Deni Avdija (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **36.3** (± 3.7); 97 partidos en la base.
- sin Damian Lillard, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias +2%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Deni Avdija: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en robos: +11% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.3 robos?** (línea 0.5; 36.3 minutos esperados)

En corto:

- La pasó en 20 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 21 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 5 de 7, con 1.3 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 12%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 36.3 esperados (titular, ±3.7).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (30 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +11% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +11%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Damian Lillard, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias +2%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 10.7% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.0 | 36.5 | 33.7 | 32.8 | 29.0 |
| Robos | 1.0 | 1.2 | 1.1 | 0.7 | 1.0 |
| % de las pérdidas del rival que roba | 8.6% | 11.7% | 11.4% | 8.2% | 8.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -7%, vs defensa débil +4%; rebotes: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +13%; asistencias: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +5%; triples: vs defensa fuerte -4%, vs defensa media +11%, vs defensa débil -6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 64% | 67% | 68% |
| triple frontal | 33% | 32% | 35% | 35% |
| pintura | 24% | 42% | 45% | 45% |
| media distancia | 4% | 46% | 41% | 39% |
| triple de esquina | 3% | 34% | 38% | 40% |

#### Ja Morant (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **33.6** (± 7.4); 29 partidos en la base.
- sin Damian Lillard, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +2%, asistencias +6%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Ja Morant: menos de 1.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 1.2 robos?** (línea 1.5; 33.6 minutos esperados)

En corto:

- La pasó en 11 de 16 esta temporada (falló con 2, 2, 2, 2)
- Con 30+ minutos (hoy se esperan 34): 5 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 3 de 7 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 3 de 6, con 1.3 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 12%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 34 esperados (titular, ±7)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 33.6 esperados (titular, ±7.4).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (16 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.1% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Damian Lillard, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +2%, asistencias +6%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Robos **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): roba el 12.1% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 33.1 | 30.8 | 27.8 | 17.0 |
| Robos | 1.0 | 1.1 | 1.0 | 1.0 | 0.0 |
| % de las pérdidas del rival que roba | 10.0% | 11.8% | 12.4% | 11.7% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +21%, vs defensa débil -2%; rebotes: vs defensa fuerte -30%, vs defensa media +16%, vs defensa débil +17%; asistencias: vs defensa fuerte +7%, vs defensa media -19%, vs defensa débil +13%; triples: vs defensa fuerte +21%, vs defensa media -46%, vs defensa débil +31%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 36% | 52% | 45% | 45% |
| triple frontal | 26% | 35% | 35% | 35% |
| bajo el aro | 26% | 58% | 67% | 68% |
| media distancia | 9% | 35% | 41% | 39% |
| triple de esquina | 4% | 35% | 38% | 40% |

#### Toumani Camara (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **36.2** (± 3.0); 113 partidos en la base.
- sin Damian Lillard, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +0%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Toumani Camara: más de 12.5 puntos** (64%). Con 80% de probabilidad: más de 10.5 / menos de 22.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en puntos: +2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 17.0 puntos?** (línea 12.5; 36.2 minutos esperados)

En corto:

- La pasó en 20 de 32 esta temporada (falló con 5, 6, 8, 5)
- Con 32+ minutos (hoy se esperan 36): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 5 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 3 de 9, con 12.9 de media (últimos 60 partidos)
- El rival es #10 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (45% de sus tiros, 38% de acierto); el rival es #11 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (23% de sus tiros, 37% de acierto); el rival es #2 de 30 en acierto que deja ahí (40%, liga 38%)
- El rival es #1 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +18% frente a la media)
- Puntería: en sus últimos 10 metió el 99% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 60% (42% de acierto), penetración 22% (42% de acierto), creado 10% (38% de acierto); en recibe y tira el rival es #15 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 13.1 tiros de campo y 2.0 libres esperados (1.16 puntos por tiro)
- Transición: el rival concede 14.9 puntos por partido al contraataque (#9 de 30, #1 = el que más); él anota 1.0 así por partido
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 36.2 esperados (titular, ±3.0).
- ✅ Forma: 20.2 en sus últimos 5, 14.1 esta temporada (32 partidos), 13.2 la temporada pasada (línea 12.5).
- ➖ Cómo produce puntos: 13.1 tiros de campo (su ritmo 12.9 por 36'; el rival concede -4% de tiros) × 1.16 puntos por tiro [triple frontal 45% de sus tiros al 38% (rival concede 35%, liga 35%); triple de esquina 23% de sus tiros al 37% (rival concede 40%, liga 38%); bajo el aro 20% de sus tiros al 66% (rival concede 68%, liga 67%)] + 2.0 tiros libres × 77%.
- ✅ Defensa: el rival concede +3% de puntos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'7", 2.5 pulgadas menos que los aleros/ala-pívots del rival (-0.5% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 13, 35, 18 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Damian Lillard, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +0%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Puntos **17.0** (por componentes 16.7 · por tasa por minuto y defensa rival 17.2): 13.1 tiros de campo (su ritmo 12.9 por 36'; el rival concede -4% de tiros) × 1.16 puntos por tiro [triple frontal 45% de sus tiros al 38% (rival concede 35%, liga 35%); triple de esquina 23% de sus tiros al 37% (rival concede 40%, liga 38%); bajo el aro 20% de sus tiros al 66% (rival concede 68%, liga 67%)] + 2.0 tiros libres × 77%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.6 | 36.1 | 32.4 | 33.4 | 30.3 |
| Puntos | 20.2 | 17.4 | 14.1 | 13.1 | 22.0 |
| Tiros de campo intentados | 16.0 | 14.9 | 11.5 | 10.6 | 10.3 |
| % tiros de campo | 45.0% | 41.6% | 43.6% | 43.6% | 67.7% |
| Triples intentados | 11.0 | 10.2 | 7.9 | 7.2 | 7.0 |
| % triples | 43.6% | 41.2% | 39.3% | 36.8% | 66.7% |
| Tiros libres intentados | 1.4 | 1.3 | 1.3 | 1.6 | 4.0 |
| % tiros libres | 71.4% | 61.5% | 76.7% | 72.1% | 83.3% |
| Jugadas que usa por 36 min | 18.1 | 17.1 | 15.0 | 14.1 | 15.9 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -6%, vs defensa débil +14%; rebotes: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +7%; asistencias: vs defensa fuerte -8%, vs defensa media +1%, vs defensa débil +8%; triples: vs defensa fuerte -5%, vs defensa media +2%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 38% | 35% | 35% |
| triple de esquina | 23% | 37% | 38% | 40% |
| bajo el aro | 20% | 66% | 67% | 68% |
| pintura | 10% | 40% | 45% | 45% |
| media distancia | 2% | 40% | 41% | 39% |

#### Egor Demin (bases/escoltas) vs Portland Trail Blazers

- Minutos esperados: **21.4** (± 4.2); 71 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe
- Su prop más probable hoy: **Egor Demin: menos de 2.5 rebotes** (63%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Portland Trail Blazers contra bases/escoltas en rebotes: -4% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 2.1 rebotes?** (línea 2.5; 21.4 minutos esperados)

En corto:

- La pasó en 15 de 25 esta temporada (falló con 6, 4, 3, 3)
- Con 17+ minutos (hoy se esperan 21): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 13 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 17+ minutos: 10 de 16, con 2.2 de media (últimos 60 partidos)
- El rival es #26 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- El rival es #20 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #9 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 17.1 tiros fallados del rival y 23.1 de su equipo por partido; se queda el 8% y el 2%; el rival falla 50.1 tiros por partido (#3 de 30, #1 = el que más falla)
- Minutos: 21 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 21.4 esperados (suplente, ±4.2).
- ➖ Forma: 2.4 en sus últimos 5, 2.1 esta temporada (25 partidos), 3.2 la temporada pasada (línea 2.5).
- ➖ Cómo produce rebotes: defensivos 1.9 = captura el 9.2% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 46.9) × 44% del partido; ofensivos 0.4 = 2.1% de los fallos de su equipo × 47.6.
- ✅ Defensa: el rival concede -4% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%.
- ❌ Altura: mide 6'8", 3.7 pulgadas más que los bases/escoltas del rival (+1.3% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Rebotes **2.1** (por componentes 2.3 · por tasa por minuto y defensa rival 2.0): defensivos 1.9 = captura el 9.2% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 46.9) × 44% del partido; ofensivos 0.4 = 2.1% de los fallos de su equipo × 47.6.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 21.4 | 22.2 | 25.8 | 30.0 |
| Rebotes | 2.4 | 1.9 | 2.1 | 3.2 | 2.0 |
| % de los fallos del rival que captura | 9.0% | 8.2% | 8.0% | 12.0% | 5.1% |
| % de los fallos de su equipo que captura | 2.3% | 2.2% | 2.3% | 1.4% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +8%, vs defensa débil +2%; rebotes: vs defensa fuerte -15%, vs defensa media -7%, vs defensa débil +23%; asistencias: vs defensa fuerte +6%, vs defensa media +0%, vs defensa débil -8%; triples: vs defensa fuerte -11%, vs defensa media +12%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 58% | 34% | 35% | 35% |
| bajo el aro | 15% | 58% | 67% | 64% |
| pintura | 10% | 36% | 45% | 44% |
| triple de esquina | 10% | 41% | 38% | 37% |
| media distancia | 6% | 37% | 41% | 41% |

## Philadelphia 76ers @ Sacramento Kings

Diferencia esperada: Philadelphia 76ers por 9.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: LeBron James (Day-To-Day); Joel Embiid (Day-To-Day); Ben Simmons (Out); Jaylen Brown (Day-To-Day); Leaky Black (Out); Keegan Murray (Out); Ariel Hukporti (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SAC | Darius Acuff Jr. | 24.1 | 24.7 | -1% | 3.6 | -2.1" |
| PHI | Tyrese Maxey | 26.6 | 23.8 | +5% | 3.6 | -1.2" |
| PHI | VJ Edgecombe | 15.5 | 13.1 | +5% | 5.4 | +1.8" |
| PHI | LeBron James | 19.5 | 20.2 | +5% | 6.4 | +1.0" |
| SAC | De'Andre Hunter | 14.0 | 15.0 | +1% | 4.7 | -1.5" |
| PHI | Joel Embiid | 22.5 | 20.4 | +6% | 8.9 | -0.4" |
| SAC | Zach LaVine | 17.8 | 17.8 | -1% | 3.7 | +0.9" |
| SAC | Precious Achiuwa | 13.0 | 10.2 | +0% | 7.1 | -0.5" |
| SAC | Domantas Sabonis | 14.5 | 14.2 | +1% | 11.4 | +1.5" |
| PHI | Jaylen Brown | 19.5 | 18.1 | +5% | 5.2 | +2.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jaylen Brown: más de 0.5 robos** | **68%** | 70% | 65% | 1.1 ± 1.1 | 8/10 | 18/21 | 0 | 1.45 (69%) |
| **Joel Embiid: más de 0.5 tapones** | **66%** | 69% | 62% | 1.2 ± 1.1 | 7/10 | 13/22 | 1 | 1.52 (66%) |
| **Tyrese Maxey: menos de 1.5 robos** | **64%** | 65% | 63% | 1.3 ± 1.3 | 6/10 | 20/31 | 1 | 1.48 (68%) |
| **LeBron James: más de 0.5 robos** | **64%** | 64% | 64% | 1.1 ± 1.1 | 7/10 | 17/24 | 2, 1, 2 | 1.47 (68%) |
| **Joel Embiid: más de 1.5 robos+tapones** | **63%** | 69% | 53% | 2.3 ± 1.5 | 8/10 | 14/22 | 2 | 1.73 (58%) |
| **Precious Achiuwa: más de 0.5 robos** | **61%** | 60% | 63% | 0.9 ± 1.0 | 6/10 | 17/27 | 0, 1 | 1.52 (66%) |
| **De'Andre Hunter: más de 1.5 asistencias** | **61%** | 64% | 56% | 2.3 ± 1.6 | 5/10 | 16/28 | 4, 4 | 1.68 (60%) |
| **VJ Edgecombe: menos de 2.5 robos+tapones** | **61%** | 63% | 57% | 2.2 ± 1.5 | 6/10 | 20/31 | 2, 3 | 1.64 (61%) |

### Fichas de los jugadores destacados

#### Jaylen Brown (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **28.7** (± 4.3); 94 partidos en la base.
- en el parte de lesiones: day-to-day
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Jaylen Brown: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos?** (línea 0.5; 28.7 minutos esperados)

En corto:

- La pasó en 18 de 21 esta temporada (falló con 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 14 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 13 de 17, con 1.4 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 14%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.7 esperados (titular, ±4.3).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (21 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.8% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 12.8% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 29.2 | 32.2 | 33.8 | 35.0 |
| Robos | 1.2 | 1.2 | 1.2 | 1.0 | 0.0 |
| % de las pérdidas del rival que roba | 12.5% | 13.8% | 12.3% | 13.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -4%, vs defensa débil +5%; rebotes: vs defensa fuerte -2%, vs defensa media +12%, vs defensa débil -8%; asistencias: vs defensa fuerte -1%, vs defensa media -3%, vs defensa débil +6%; triples: vs defensa fuerte -10%, vs defensa media +10%, vs defensa débil -0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 30% | 47% | 45% | 51% |
| bajo el aro | 23% | 65% | 67% | 71% |
| triple frontal | 21% | 33% | 35% | 36% |
| media distancia | 21% | 42% | 41% | 43% |
| triple de esquina | 5% | 38% | 38% | 38% |

#### Joel Embiid (pívots) vs Sacramento Kings

- Minutos esperados: **31.3** (± 3.0); 63 partidos en la base.
- en el parte de lesiones: day-to-day
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Joel Embiid: más de 0.5 tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra pívots en tapones: +16% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.2 tapones?** (línea 0.5; 31.3 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 12 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 12 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #4 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de tapón (últimos 10): 32.2 tiros de 2 del rival por partido con él en pista; taponó el 3.7%
- El rival es #2 de 30 en tiros de 2 por partido (#1 = el que más; 56.2)
- El 49% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #6 de 30
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (22 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.2% de los tiros de 2 del rival en pista × 55.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +16% de tapones por minuto a pívots (defensa débil); ajuste aplicado +16%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: en el parte de lesiones.
- Tapones **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): tapona el 3.2% de los tiros de 2 del rival en pista × 55.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 32.1 | 31.8 | 32.8 | 36.0 |
| Tapones | 0.6 | 1.2 | 1.0 | 1.2 | 1.0 |
| % de los tiros de 2 del rival que tapona | 2.0% | 3.7% | 3.0% | 3.3% | 2.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -5%, vs defensa débil +15%; rebotes: vs defensa fuerte +2%, vs defensa media -14%, vs defensa débil +5%; asistencias: vs defensa fuerte -3%, vs defensa media +7%, vs defensa débil -1%; triples: vs defensa fuerte -36%, vs defensa media +24%, vs defensa débil +25%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| media distancia | 28% | 44% | 41% | 43% |
| pintura | 26% | 43% | 45% | 51% |
| bajo el aro | 25% | 65% | 67% | 71% |
| triple frontal | 20% | 26% | 35% | 36% |
| triple de esquina | 1% | 37% | 38% | 38% |

#### Tyrese Maxey (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **35.1** (± 3.1); 110 partidos en la base.
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Tyrese Maxey: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.3 robos?** (línea 1.5; 35.1 minutos esperados)

En corto:

- La pasó en 20 de 31 esta temporada (falló con 3, 3, 3, 4)
- Con 31+ minutos (hoy se esperan 35): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 7 de 10, con 1.1 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 12.0 balones por partido con él en pista y robó el 12%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 35.1 esperados (titular, ±3.1).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (31 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: falla en partidos normales (11 de 31 esta temporada).
- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 11.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.2 | 34.7 | 35.2 | 36.9 | 41.0 |
| Robos | 1.0 | 1.5 | 1.2 | 1.7 | 1.0 |
| % de las pérdidas del rival que roba | 7.8% | 12.5% | 11.2% | 15.8% | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +3%, vs defensa débil +7%; rebotes: vs defensa fuerte -8%, vs defensa media +1%, vs defensa débil +14%; asistencias: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +17%; triples: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 35% | 35% | 36% |
| bajo el aro | 27% | 68% | 67% | 71% |
| pintura | 21% | 43% | 45% | 51% |
| media distancia | 13% | 43% | 41% | 43% |
| triple de esquina | 4% | 28% | 38% | 38% |

#### LeBron James (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **33.2** (± 3.0); 97 partidos en la base.
- en el parte de lesiones: day-to-day
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **LeBron James: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en robos: -1% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.2 minutos esperados)

En corto:

- La pasó en 17 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 11 de 19, con 1.1 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.2 balones por partido con él en pista y robó el 9%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (24 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.3% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 2 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): roba el 11.3% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 33.4 | 32.8 | 32.8 | 29.7 |
| Robos | 1.2 | 0.9 | 1.0 | 1.2 | 1.7 |
| % de las pérdidas del rival que roba | 10.2% | 8.8% | 11.4% | 12.4% | 13.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil +1%; rebotes: vs defensa fuerte -12%, vs defensa media +3%, vs defensa débil +11%; asistencias: vs defensa fuerte -9%, vs defensa media -1%, vs defensa débil +11%; triples: vs defensa fuerte -7%, vs defensa media +20%, vs defensa débil -14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 73% | 67% | 71% |
| triple frontal | 23% | 35% | 35% | 36% |
| pintura | 22% | 43% | 45% | 51% |
| media distancia | 15% | 40% | 41% | 43% |
| triple de esquina | 6% | 39% | 38% | 38% |

#### Precious Achiuwa (aleros/ala-pívots) vs Philadelphia 76ers

- Minutos esperados: **30.5** (± 8.6); 100 partidos en la base.
- Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Precious Achiuwa: más de 0.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Philadelphia 76ers contra aleros/ala-pívots en robos: -19% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 0.9 robos?** (línea 0.5; 30.5 minutos esperados)

En corto:

- La pasó en 17 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (31 min frente a 27): con 27+ minutos, esta temporada y la pasada, la pasó 24 de 37 (65%)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 5 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 6 de 10, con 0.8 de media (últimos 60 partidos)
- El rival es #29 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -19% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.1 balones por partido con él en pista y robó el 11%
- El rival es #29 de 30 en balones que pierde (#1 = el que más; 12.1 por partido)
- Minutos: 31 esperados (titular, ±9)

Razonamiento (1 factores a favor, 2 en contra):

- ❌ Minutos: 30.5 esperados (titular, ±8.6).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (27 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.5% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -19% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -19%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Robos **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 13.5% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.0 | 26.9 | 24.9 | 24.0 | 34.0 |
| Robos | 1.2 | 0.8 | 1.0 | 0.9 | 0.5 |
| % de las pérdidas del rival que roba | 14.6% | 11.3% | 14.4% | 13.8% | 8.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +8%, vs defensa media -5%, vs defensa débil -13%; rebotes: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +5%; asistencias: vs defensa fuerte -20%, vs defensa media +13%, vs defensa débil +11%; triples: vs defensa fuerte -14%, vs defensa media +23%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 67% | 67% | 67% |
| pintura | 39% | 46% | 45% | 42% |
| triple frontal | 8% | 33% | 35% | 35% |
| triple de esquina | 6% | 31% | 38% | 38% |
| media distancia | 4% | 36% | 41% | 40% |

## Houston Rockets @ Los Angeles Lakers

Diferencia esperada: Houston Rockets por 1.5.

Parte de lesiones: Luka Doncic (Day-To-Day); Tari Eason (Day-To-Day); Cameron Carr (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Austin Reaves | 23.5 | 28.7 | -1% | 3.7 | +1.5" |
| HOU | Alperen Sengun | 22.8 | 24.9 | +1% | 9.3 | -2.8" |
| LAL | Luka Doncic | 30.5 | 34.2 | -2% | 5.6 | +4.5" |
| HOU | Kevin Durant | 21.1 | 22.6 | -1% | 4.7 | +2.9" |
| LAL | Walker Kessler | 11.0 | 9.3 | -3% | 10.5 | +3.1" |
| HOU | Amen Thompson | 16.3 | 15.9 | +1% | 6.1 | +2.2" |
| LAL | Quentin Grimes | 13.9 | 15.3 | -1% | 3.0 | +0.5" |
| HOU | Fred VanVleet | 11.5 | 9.4 | +0% | 2.4 | -4.8" |
| LAL | Jake LaRavia | 7.9 | 8.4 | -3% | 4.0 | -2.8" |
| HOU | Jabari Smith Jr. | 12.9 | 14.1 | -1% | 5.2 | +2.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jake LaRavia: más de 0.5 robos** | **68%** | 69% | 66% | 1.4 ± 1.4 | 7/10 | 22/31 | 1, 0, 0, 0, 1 | 1.44 (69%) |
| **Walker Kessler: más de 1.5 tapones** | **67%** | 71% | 60% | 2.5 ± 1.6 | 9/10 | 21/31 | 2 | 1.54 (65%) |
| **Marcus Smart: menos de 1.5 triples** ⚠️ suplente | **64%** | 66% | 61% | 1.3 ± 1.5 | 7/10 | 17/25 | 0 | 1.54 (65%) |
| **Matisse Thybulle: menos de 1.5 triples** | **63%** | 63% | 63% | 1.3 ± 1.2 | 9/10 | 18/31 | 2, 1 | 1.49 (67%) |
| **Jake LaRavia: más de 0.5 triples** | **61%** | 63% | 59% | 1.0 ± 1.0 | 8/10 | 21/31 | 1, 1, 0, 0, 0 | 1.60 (63%) |
| **Alperen Sengun: más de 0.5 robos** | **61%** | 61% | 62% | 1.3 ± 1.4 | 6/10 | 15/28 | 1, 0, 2, 1, 3 | 1.50 (67%) |
| **Amen Thompson: más de 0.5 robos** | **61%** | 58% | 64% | 1.0 ± 1.0 | 5/10 | 19/30 | 0, 0, 4, 1, 3 | 1.46 (69%) |
| **Tari Eason: menos de 1.5 triples** ⚠️ suplente | **60%** | 59% | 63% | 1.3 ± 1.2 | 5/10 | 19/31 | 0, 2, 2, 2, 0 | 1.50 (67%) |

### Fichas de los jugadores destacados

#### Jake LaRavia (aleros/ala-pívots) vs Houston Rockets

- Minutos esperados: **27.2** (± 5.7); 113 partidos en la base.
- Su prop más probable hoy: **Jake LaRavia: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra aleros/ala-pívots en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.4 robos?** (línea 0.5; 27.2 minutos esperados)

En corto:

- La pasó en 22 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 13 de 13, con 2.1 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 17%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- Minutos: 27 esperados (titular, ±6)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 27.2 esperados (titular, ±5.7).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (31 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.7% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 0, 0, 0, 1 (2 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.5): roba el 13.7% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.0 | 27.6 | 26.5 | 23.7 | 16.2 |
| Robos | 1.4 | 1.5 | 1.3 | 1.2 | 0.4 |
| % de las pérdidas del rival que roba | 17.9% | 16.9% | 13.6% | 16.3% | 6.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +18%, vs defensa débil -9%; rebotes: vs defensa fuerte -8%, vs defensa media +7%, vs defensa débil +2%; asistencias: vs defensa fuerte +19%, vs defensa media -25%, vs defensa débil +4%; triples: vs defensa fuerte +6%, vs defensa media +9%, vs defensa débil -17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 31% | 66% | 67% | 68% |
| triple frontal | 23% | 33% | 35% | 33% |
| triple de esquina | 23% | 36% | 38% | 39% |
| pintura | 22% | 39% | 45% | 46% |
| media distancia | 2% | 32% | 41% | 40% |

#### Walker Kessler (pívots) vs Houston Rockets

- Minutos esperados: **31.4** (± 3.6); 31 partidos en la base.
- Su prop más probable hoy: **Walker Kessler: más de 1.5 tapones** (67%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Houston Rockets contra pívots en tapones: -1% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 2.5 tapones?** (línea 1.5; 31.4 minutos esperados)

En corto:

- La pasó en 21 de 31 esta temporada (falló con 1, 1, 1, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 5 de 9 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 5 de 5, con 3.4 de media (últimos 60 partidos)
- El rival es #16 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de tapón (últimos 10): 36.6 tiros de 2 del rival por partido con él en pista; taponó el 8.5%
- El rival es #4 de 30 en tiros de 2 por partido (#1 = el que más; 55.6)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
- Minutos: 31 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.6).
- ✅ Forma: 3.2 en sus últimos 5, 2.4 esta temporada (31 partidos) (línea 1.5).
- ➖ Cómo produce tapones: tapona el 7.0% de los tiros de 2 del rival en pista × 55.2 tiros de 2 esperados del rival.
- ➖ Defensa: el rival concede -1% de tapones por minuto a pívots (defensa media); ajuste aplicado -1%.
- ✅ Altura: mide 7'2", 3.1 pulgadas más que los pívots del rival (+2.3% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Tapones **2.5** (por componentes 2.5 · por tasa por minuto y defensa rival 2.4): tapona el 7.0% de los tiros de 2 del rival en pista × 55.2 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 32.2 | 31.8 | - | 32.0 |
| Tapones | 3.2 | 3.1 | 2.4 | - | 2.0 |
| % de los tiros de 2 del rival que tapona | 9.5% | 8.5% | 7.3% | - | 6.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -17%, vs defensa media -2%, vs defensa débil +16%; rebotes: vs defensa fuerte -1%, vs defensa media -2%, vs defensa débil +4%; asistencias: vs defensa fuerte +18%, vs defensa media -21%, vs defensa débil +5%; triples: vs defensa fuerte +300%, vs defensa media -100%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 82% | 70% | 67% | 68% |
| pintura | 15% | 49% | 45% | 46% |
| media distancia | 1% | 37% | 41% | 40% |
| triple de esquina | 1% | 39% | 38% | 39% |
| triple frontal | 1% | 35% | 35% | 33% |

#### Marcus Smart (bases/escoltas) vs Los Angeles Lakers

- Minutos esperados: **22.6** (± 5.3); 91 partidos en la base.
- Su prop más probable hoy: **Marcus Smart: menos de 1.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 triples?** (línea 1.5; 22.6 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 4, 4, 2, 2)
- Con 19+ minutos (hoy se esperan 23): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 6 de 7 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 19+ minutos: 13 de 26, con 1.8 de media (últimos 60 partidos)
- El rival es #17 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (44% de sus tiros, 31% de acierto); el rival es #19 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 54% (25% de acierto), creado 21% (27% de acierto), penetración 15% (53% de acierto); en recibe y tira el rival es #6 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.1 triples intentados esperados al 32%
- Minutos: 23 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 22.6 esperados (suplente, ±5.3).
- ❌ Forma: 2.0 en sus últimos 5, 1.3 esta temporada (25 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.1 triples intentados (su ritmo 6.6 por 36'; el rival concede -0% de triples en su reparto) × 32% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'3", 1.8 pulgadas menos que los bases/escoltas del rival (-0.6% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- ⚠️ Alertas: suplente.
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): 4.1 triples intentados (su ritmo 6.6 por 36'; el rival concede -0% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.6 | 23.6 | 22.3 | 29.5 | 25.0 |
| Triples anotados | 2.0 | 1.2 | 1.3 | 1.6 | 0.0 |
| Triples intentados | 4.8 | 4.3 | 4.2 | 4.8 | 6.0 |
| % triples | 41.7% | 27.9% | 30.2% | 33.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -2%, vs defensa débil -2%; rebotes: vs defensa fuerte +1%, vs defensa media -13%, vs defensa débil +13%; asistencias: vs defensa fuerte -2%, vs defensa media -5%, vs defensa débil +10%; triples: vs defensa fuerte -7%, vs defensa media -0%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 31% | 35% | 35% |
| pintura | 20% | 41% | 45% | 44% |
| triple de esquina | 18% | 38% | 38% | 37% |
| bajo el aro | 12% | 66% | 67% | 70% |
| media distancia | 6% | 40% | 41% | 43% |

#### Matisse Thybulle (bases/escoltas) vs Houston Rockets

- Minutos esperados: **22.7** (± 7.1); 62 partidos en la base.
- Su prop más probable hoy: **Matisse Thybulle: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.3 triples?** (línea 1.5; 22.7 minutos esperados)

En corto:

- La pasó en 18 de 31 esta temporada (falló con 3, 2, 2, 4)
- Con 19+ minutos (hoy se esperan 23): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 12 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 19+ minutos: 4 de 8, con 1.9 de media (últimos 60 partidos)
- El rival es #14 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 34% de acierto); el rival es #29 de 30 en acierto que deja ahí (33%, liga 35%)
- Su segunda zona es triple de esquina (32% de sus tiros, 37% de acierto); el rival es #11 de 30 en acierto que deja ahí (39%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 69% (33% de acierto), penetración 22% (69% de acierto), palmeo 4% (100% de acierto); en recibe y tira el rival es #30 de 30 en lo que deja (#1 = el que más; 0.99 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.7 triples intentados esperados al 35%
- Minutos: 23 esperados (titular, ±7)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 22.7 esperados (titular, ±7.1).
- ✅ Forma: 1.0 en sus últimos 5, 1.4 esta temporada (31 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.7 triples intentados (su ritmo 6.1 por 36'; el rival concede -3% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -1% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ❌ Altura: mide 6'5", 1.5 pulgadas más que los bases/escoltas del rival (+0.5% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- ⚠️ Alertas: minutos inestables, falla en partidos normales (11 de 31 esta temporada).
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): 3.7 triples intentados (su ritmo 6.1 por 36'; el rival concede -3% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.2 | 21.5 | 23.5 | 16.0 | 17.0 |
| Triples anotados | 1.0 | 0.8 | 1.4 | 1.1 | 1.5 |
| Triples intentados | 3.0 | 3.2 | 3.9 | 3.2 | 2.5 |
| % triples | 33.3% | 25.0% | 35.5% | 35.4% | 60.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -17%, vs defensa media +4%, vs defensa débil +11%; rebotes: vs defensa fuerte -2%, vs defensa media -24%, vs defensa débil +19%; asistencias: vs defensa fuerte -10%, vs defensa media +0%, vs defensa débil +10%; triples: vs defensa fuerte -27%, vs defensa media +6%, vs defensa débil +19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 34% | 35% | 33% |
| triple de esquina | 32% | 37% | 38% | 39% |
| bajo el aro | 15% | 74% | 67% | 68% |
| pintura | 12% | 44% | 45% | 46% |
| media distancia | 1% | 38% | 41% | 40% |

#### Alperen Sengun (pívots) vs Los Angeles Lakers

- Minutos esperados: **34.8** (± 4.0); 102 partidos en la base.
- Su prop más probable hoy: **Alperen Sengun: más de 0.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra pívots en robos: +21% respecto a la media; ajuste por su historial contra defensas similares: +14%.

**¿Por qué 1.3 robos?** (línea 0.5; 34.8 minutos esperados)

En corto:

- La pasó en 15 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 6 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 8 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 14 de 18, con 1.5 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +21% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.7 balones por partido con él en pista y robó el 9%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.5 por partido)
- Minutos: 35 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 34.8 esperados (titular, ±4.0).
- ✅ Forma: 1.4 en sus últimos 5, 0.9 esta temporada (28 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.8% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +21% de robos por minuto a pívots (defensa débil); ajuste aplicado +21%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 2, 1, 3 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Robos **1.3** (por componentes 1.0 · por tasa por minuto y defensa rival 1.4): roba el 9.8% de las pérdidas del rival en pista × 13.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 34.6 | 33.4 | 32.7 | 39.4 |
| Robos | 1.4 | 1.0 | 0.9 | 1.2 | 1.4 |
| % de las pérdidas del rival que roba | 12.1% | 8.5% | 9.7% | 12.6% | 9.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media -2%, vs defensa débil +13%; rebotes: vs defensa fuerte -3%, vs defensa media -5%, vs defensa débil +8%; asistencias: vs defensa fuerte -8%, vs defensa media -4%, vs defensa débil +9%; triples: vs defensa fuerte -21%, vs defensa media +18%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 41% | 71% | 67% | 70% |
| pintura | 39% | 45% | 45% | 44% |
| triple frontal | 12% | 34% | 35% | 35% |
| media distancia | 7% | 36% | 41% | 43% |
| triple de esquina | 1% | 37% | 38% | 37% |
