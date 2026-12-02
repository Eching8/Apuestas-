# Props NBA 2026-12-02

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  7 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 33 de 21
- ✅ Props de línea principal: muestra: 642 de 150
- ✅ Props de línea principal: aciertan lo prometido: acierto 65.7% vs prometido 67.7%
- ✅ Picks seguros: muestra: 843 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 88.7% vs prometido 86.6%
- ⬜ Props con cuota: beneficio positivo: -2.75 u en 642
- ✅ Combinadas: muestra: 279 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.2% vs prometido 33.7%

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 17 | 12 | 71% | 65% | - |
| Bet builder | 106 | 45 | 42% | 40% | - |
| Segura cuota 10+ | 7 | 0 | 0% | 13% | -7.00 u en 7 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 27 | 15 | 56% | 47% | +4.07 u en 27 |
| Segura cuota 3+ | 24 | 12 | 50% | 34% | +12.61 u en 24 |
| Segura cuota 5+ | 20 | 3 | 15% | 21% | -5.36 u en 20 |
| Doble de bet builders | 25 | 4 | 16% | 19% | - |
| Combinada segura B (principales) | 27 | 9 | 33% | 25% | +4.77 u en 27 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Charlotte Hornets @ Boston Celtics + New York Knicks @ Milwaukee Bucks

Probabilidad de acertar los dos bet builders: **19%** (1 de cada 5); cuota justa **5.30**.

**Charlotte Hornets @ Boston Celtics** — acertar las 4: **44%**, cuota justa 2.26

- Moussa Diabate 7+ puntos (74%; esperado 9.9; últ. 10: 9/10)
- Grayson Allen 2+ asistencias (80%; esperado 3.3; últ. 10: 9/10)
- Brandon Miller 2+ triples (74%; esperado 2.9; últ. 10: 6/10)

**New York Knicks @ Milwaukee Bucks** — acertar las 4: **43%**, cuota justa 2.34

- Tyler Herro 2+ triples (73%; esperado 2.8; últ. 10: 8/10)
- Kyle Kuzma 1+ triples (82%; esperado 1.9; últ. 10: 10/10)
- OG Anunoby 1+ triples (83%; esperado 1.9; últ. 10: 9/10)
- Karl-Anthony Towns 1+ triples (85%; esperado 2.0; últ. 10: 10/10)

**Brooklyn Nets @ Oklahoma City Thunder** — acertar las 4: **39%**, cuota justa 2.56

- Aday Mara 9+ puntos (75%; esperado 12.4; últ. 10: 10/10)
- Julius Randle 1+ triples (77%; esperado 1.8; últ. 10: 8/10)
- Michael Porter Jr. 2+ triples (81%; esperado 3.4; últ. 10: 8/10)
- Danny Wolf 1+ triples (82%; esperado 1.7; últ. 10: 10/10)

**Orlando Magic @ Dallas Mavericks** — acertar las 4: **34%**, cuota justa 2.94

- Cooper Flagg 1+ triples (73%; esperado 1.5; últ. 10: 9/10)
- P.J. Washington 1+ triples (75%; esperado 1.5; últ. 10: 9/10)
- Franz Wagner 5+ rebotes (77%; esperado 6.6; últ. 10: 9/10)
- Desmond Bane 2+ triples (80%; esperado 3.1; últ. 10: 9/10)

**Sacramento Kings @ Phoenix Suns** — acertar las 4: **34%**, cuota justa 2.95

- Miles Bridges 2+ asistencias (74%; esperado 2.9; últ. 10: 8/10)
- Maxime Raynaud 11+ puntos (77%; esperado 16.1; últ. 10: 8/10)
- Oso Ighodaro 2+ asistencias (79%; esperado 3.4; últ. 10: 8/10)
- Darius Acuff Jr. 2+ triples (74%; esperado 2.7; últ. 10: 9/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Sacramento Kings @ Phoenix Suns | **Maxime Raynaud: más de 4.5 rebotes** | **90%** | 1.12 | 9.5 | 10/10 |
| Orlando Magic @ Dallas Mavericks | **Franz Wagner: más de 4.5 rebotes** | **77%** | 1.30 | 6.6 | 9/10 |
| Toronto Raptors @ San Antonio Spurs | **Scottie Barnes: más de 3.5 asistencias** | **77%** | 1.31 | 5.5 | 9/10 |
| Los Angeles Lakers @ New Orleans Pelicans | **Walker Kessler: más de 23.5 pts+reb+ast** | **75%** | 1.33 | 29.2 | 7/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **69%** |
| 3 | **53%** |
| 4 | **40%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Brooklyn Nets @ Oklahoma City Thunder | **Shai Gilgeous-Alexander: menos de 1.5 robos**<br>el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6% | **71%** | 1.46 | 9/10 | 16/20 |
| Memphis Grizzlies @ Detroit Pistons | **Ausar Thompson: más de 0.5 tapones**<br>el rival concede +22% de tapones por minuto a bases/escoltas (defensa débil); ajuste aplicado +22% | **69%** | 1.42 | 7/10 | 12/19 |
| Minnesota Timberwolves @ LA Clippers | **Jaden McDaniels: más de 0.5 robos**<br>el rival concede -5% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5% | **69%** | 1.44 | 10/10 | 16/22 |
| Denver Nuggets @ Philadelphia 76ers | **Cameron Johnson: más de 0.5 robos**<br>el rival concede -18% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -18% | **67%** | 1.50 | 9/10 | 14/16 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **49%** | 2.06 |
| 3 | **33%** | 2.98 |
| 4 | **22%** | 4.47 |

**Shai Gilgeous-Alexander: menos de 1.5 robos** (71%):

- La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
- Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 35 esperados (titular, ±3)

**Ausar Thompson: más de 0.5 tapones** (69%):

- La pasó en 12 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 12 de 14, con 2.1 de media (últimos 60 partidos)
- El rival es #1 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +22% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 33.2 tiros de 2 del rival por partido con él en pista; taponó el 4.5%
- El rival es #18 de 30 en tiros de 2 por partido (#1 = el que más; 50.5)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
- Minutos: 31 esperados (titular, ±5)

**Jaden McDaniels: más de 0.5 robos** (69%):

- La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 22, con 0.8 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 12.0 balones por partido con él en pista y robó el 16%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
- Minutos: 31 esperados (titular, ±4)

**Cameron Johnson: más de 0.5 robos** (67%):

- La pasó en 14 de 16 esta temporada (falló con 0, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 7 de 14, con 0.8 de media (últimos 60 partidos)
- El rival es #29 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -18% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 16%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- El rival no tiene a Dean Wade (0.6 robos por partido), Jaylen Brown (1.2 robos por partido)
- Minutos: 31 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Brooklyn Nets @ Oklahoma City Thunder | **Shai Gilgeous-Alexander: menos de 1.5 robos** | **71%** | 76% | 62% | 1.0 ± 1.0 | 9/10 | 16/20 | 1, 3 | 1.46 (69%) |
| Brooklyn Nets @ Oklahoma City Thunder | **Isaiah Hartenstein: más de 0.5 robos** | **71%** | 73% | 67% | 1.3 ± 1.2 | 7/10 | 14/21 | 2, 1 | 1.43 (70%) |
| Memphis Grizzlies @ Detroit Pistons | **Ausar Thompson: más de 0.5 tapones** | **69%** | 70% | 67% | 1.4 ± 1.3 | 7/10 | 12/19 | 2 | 1.42 (71%) |
| Minnesota Timberwolves @ LA Clippers | **Jaden McDaniels: más de 0.5 robos** | **69%** | 70% | 66% | 1.1 ± 1.1 | 10/10 | 16/22 | 1, 0, 3, 1, 2 | 1.44 (69%) |
| Memphis Grizzlies @ Detroit Pistons | **Daniss Jenkins: más de 0.5 robos** | **67%** | 70% | 63% | 1.2 ± 1.1 | 8/10 | 12/20 | 2 | 1.47 (68%) |
| Denver Nuggets @ Philadelphia 76ers | **Cameron Johnson: más de 0.5 robos** | **67%** | 69% | 63% | 1.0 ± 1.0 | 9/10 | 14/16 | 0 | 1.50 (67%) |
| Charlotte Hornets @ Boston Celtics | **Moussa Diabate: más de 1.5 asistencias** | **67%** | 71% | 60% | 2.5 ± 1.6 | 10/10 | 14/16 | 5, 0, 6 | 1.56 (64%) |
| Minnesota Timberwolves @ LA Clippers | **Derrick Jones Jr.: menos de 1.5 asistencias** | **66%** | 67% | 63% | 1.2 ± 1.2 | 8/10 | 15/19 | 1, 1, 1, 4 | 1.48 (68%) |
| Charlotte Hornets @ Boston Celtics | **Derrick White: más de 0.5 robos** | **65%** | 69% | 59% | 1.1 ± 1.1 | 7/10 | 16/20 | 1, 1, 1 | 1.60 (62%) |
| Charlotte Hornets @ Boston Celtics | **Moussa Diabate: más de 6.5 puntos** | **65%** | 74% | 52% | 9.9 ± 4.5 | 9/10 | 13/16 | 2, 4, 9 | 1.80 (56%) |
| Orlando Magic @ Dallas Mavericks | **Zaccharie Risacher: más de 0.5 triples** | **65%** | 66% | 64% | 1.2 ± 1.1 | 8/10 | 14/20 | 0, 0, 3 | 1.47 (68%) |
| Denver Nuggets @ Philadelphia 76ers | **Jabari Walker: menos de 6.5 rebotes** | **65%** | 73% | 52% | 4.8 ± 2.6 | 7/10 | 14/18 | 4 | 1.82 (55%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.06, probabilidad de acertar todas **49%** (1 de cada 2)

- Shai Gilgeous-Alexander: menos de 1.5 robos (71%, cuota 1.46) — Brooklyn Nets @ Oklahoma City Thunder — 3 factores a favor, 1 en contra
  - La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
  - Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
  - El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
  - El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
  - Minutos: 35 esperados (titular, ±3)
- Ausar Thompson: más de 0.5 tapones (69%, cuota 1.42) — Memphis Grizzlies @ Detroit Pistons — 6 factores a favor, 0 en contra
  - La pasó en 12 de 19 esta temporada (falló con 0, 0, 0, 0)
  - Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 13 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 27+ minutos: 12 de 14, con 2.1 de media (últimos 60 partidos)
  - El rival es #1 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +22% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 33.2 tiros de 2 del rival por partido con él en pista; taponó el 4.5%
  - El rival es #18 de 30 en tiros de 2 por partido (#1 = el que más; 50.5)
  - El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
  - Minutos: 31 esperados (titular, ±5)

**Segura, cuota 3+ (3 patas):** cuota 3.09, probabilidad de acertar todas **32%** (1 de cada 3)

- Shai Gilgeous-Alexander: menos de 1.5 robos (71%, cuota 1.46) — Brooklyn Nets @ Oklahoma City Thunder — 3 factores a favor, 1 en contra
  - La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
  - Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
  - El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
  - El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
  - Minutos: 35 esperados (titular, ±3)
- Jaden McDaniels: más de 0.5 robos (69%, cuota 1.44) — Minnesota Timberwolves @ LA Clippers — 4 factores a favor, 1 en contra
  - La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
  - Con 27+ minutos (hoy se esperan 31): 13 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 22, con 0.8 de media (últimos 60 partidos)
  - El rival es #20 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 12.0 balones por partido con él en pista y robó el 16%
  - El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
  - Minutos: 31 esperados (titular, ±4)
- Daniss Jenkins: más de 0.5 robos (67%, cuota 1.47) — Memphis Grizzlies @ Detroit Pistons — 5 factores a favor, 0 en contra
  - La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
  - Con 30+ minutos (hoy se esperan 34): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 18 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 30+ minutos: 4 de 6, con 0.8 de media (últimos 60 partidos)
  - El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de robo (últimos 10): el rival perdió 11.6 balones por partido con él en pista y robó el 11%
  - El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.6 por partido)
  - Minutos: 34 esperados (titular, ±3)

**Segura, cuota 5+ (4 patas):** cuota 5.42, probabilidad de acertar todas **22%** (1 de cada 5)

- Shai Gilgeous-Alexander: menos de 1.5 robos (71%, cuota 1.46) — Brooklyn Nets @ Oklahoma City Thunder — 3 factores a favor, 1 en contra
  - La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
  - Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
  - El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
  - El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
  - Minutos: 35 esperados (titular, ±3)
- Ausar Thompson: más de 0.5 tapones (69%, cuota 1.42) — Memphis Grizzlies @ Detroit Pistons — 6 factores a favor, 0 en contra
  - La pasó en 12 de 19 esta temporada (falló con 0, 0, 0, 0)
  - Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 13 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 27+ minutos: 12 de 14, con 2.1 de media (últimos 60 partidos)
  - El rival es #1 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +22% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 33.2 tiros de 2 del rival por partido con él en pista; taponó el 4.5%
  - El rival es #18 de 30 en tiros de 2 por partido (#1 = el que más; 50.5)
  - El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
  - Minutos: 31 esperados (titular, ±5)
- Jaden McDaniels: más de 0.5 robos (69%, cuota 1.44) — Minnesota Timberwolves @ LA Clippers — 4 factores a favor, 1 en contra
  - La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
  - Con 27+ minutos (hoy se esperan 31): 13 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 22, con 0.8 de media (últimos 60 partidos)
  - El rival es #20 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 12.0 balones por partido con él en pista y robó el 16%
  - El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
  - Minutos: 31 esperados (titular, ±4)
- Jabari Walker: menos de 6.5 rebotes (65%, cuota 1.82) — Denver Nuggets @ Philadelphia 76ers — 5 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 7, 7, 8, 11)
  - Con 14+ minutos (hoy se esperan 18): 8 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 12 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 14+ minutos: 7 de 9, con 4.9 de media (últimos 60 partidos)
  - El rival es #22 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
  - El rival es #22 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #19 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 16.7 tiros fallados del rival y 17.0 de su equipo por partido; se queda el 23% y el 8%; el rival falla 45.6 tiros por partido (#28 de 30, #1 = el que más falla)
  - Minutos: 18 esperados (titular, ±5)

**Segura, cuota 10+ (5 patas):** cuota 10.15, probabilidad de acertar todas **13%** (1 de cada 8)

- Shai Gilgeous-Alexander: menos de 1.5 robos (71%, cuota 1.46) — Brooklyn Nets @ Oklahoma City Thunder — 3 factores a favor, 1 en contra
  - La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
  - Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
  - El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
  - El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
  - Minutos: 35 esperados (titular, ±3)
- Daniss Jenkins: más de 0.5 robos (67%, cuota 1.47) — Memphis Grizzlies @ Detroit Pistons — 5 factores a favor, 0 en contra
  - La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
  - Con 30+ minutos (hoy se esperan 34): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 18 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 30+ minutos: 4 de 6, con 0.8 de media (últimos 60 partidos)
  - El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de robo (últimos 10): el rival perdió 11.6 balones por partido con él en pista y robó el 11%
  - El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.6 por partido)
  - Minutos: 34 esperados (titular, ±3)
- Derrick White: más de 0.5 robos (65%, cuota 1.60) — Charlotte Hornets @ Boston Celtics — 5 factores a favor, 1 en contra
  - La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
  - Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 18 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 25+ minutos: 15 de 17, con 1.2 de media (últimos 60 partidos)
  - El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 11.1 balones por partido con él en pista y robó el 8%
  - El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
  - Minutos: 29 esperados (titular, ±3)
- Jabari Walker: menos de 6.5 rebotes (65%, cuota 1.82) — Denver Nuggets @ Philadelphia 76ers — 5 factores a favor, 0 en contra
  - La pasó en 14 de 18 esta temporada (falló con 7, 7, 8, 11)
  - Con 14+ minutos (hoy se esperan 18): 8 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 12 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 14+ minutos: 7 de 9, con 4.9 de media (últimos 60 partidos)
  - El rival es #22 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
  - El rival es #22 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #19 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 16.7 tiros fallados del rival y 17.0 de su equipo por partido; se queda el 23% y el 8%; el rival falla 45.6 tiros por partido (#28 de 30, #1 = el que más falla)
  - Minutos: 18 esperados (titular, ±5)
- De'Andre Hunter: más de 1.5 asistencias (64%, cuota 1.63) — Sacramento Kings @ Phoenix Suns — 3 factores a favor, 0 en contra
  - La pasó en 11 de 18 esta temporada (falló con 1, 1, 0, 1)
  - Con 32+ minutos (hoy se esperan 36): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 10 de 16 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 32+ minutos: 4 de 6, con 3.0 de media (últimos 60 partidos)
  - El rival es #14 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +0% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 2.8; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.8%
  - Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
  - Minutos: 36 esperados (titular, ±4)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Sacramento Kings @ Phoenix Suns | Maxime Raynaud | **más de 4.5 rebotes** | **90%** | 1.12 | 9.5 | 10/10 |
| Sacramento Kings @ Phoenix Suns | Maxime Raynaud | **más de 7.5 puntos** | **88%** | 1.13 | 16.1 | 9/10 |
| Orlando Magic @ Dallas Mavericks | Franz Wagner | **más de 4.5 rebotes** | **77%** | 1.30 | 6.6 | 9/10 |
| Toronto Raptors @ San Antonio Spurs | Scottie Barnes | **más de 3.5 asistencias** | **77%** | 1.31 | 5.5 | 9/10 |
| Orlando Magic @ Dallas Mavericks | Anthony Black | **más de 2.5 asistencias** | **76%** | 1.32 | 4.4 | 8/10 |
| Los Angeles Lakers @ New Orleans Pelicans | Walker Kessler | **más de 23.5 pts+reb+ast** | **75%** | 1.33 | 29.2 | 7/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Brooklyn Nets @ Oklahoma City Thunder | **Shai Gilgeous-Alexander: menos de 1.5 robos** | **71%** | 76% | 62% | 1.0 ± 1.0 | 9/10 | 16/20 | 1, 3 | 1.46 (69%) |
| Brooklyn Nets @ Oklahoma City Thunder | **Isaiah Hartenstein: más de 0.5 robos** | **71%** | 73% | 67% | 1.3 ± 1.2 | 7/10 | 14/21 | 2, 1 | 1.43 (70%) |
| Brooklyn Nets @ Oklahoma City Thunder | **Day'Ron Sharpe: menos de 0.5 triples** | **69%** | 68% | 70% | 0.4 ± 0.6 | 7/10 | 14/20 | 0, 0 | 1.32 (76%) |
| Memphis Grizzlies @ Detroit Pistons | **Ausar Thompson: más de 0.5 tapones** | **69%** | 70% | 67% | 1.4 ± 1.3 | 7/10 | 12/19 | 2 | 1.42 (71%) |
| Minnesota Timberwolves @ LA Clippers | **Jaden McDaniels: más de 0.5 robos** | **69%** | 70% | 66% | 1.1 ± 1.1 | 10/10 | 16/22 | 1, 0, 3, 1, 2 | 1.44 (69%) |
| Los Angeles Lakers @ New Orleans Pelicans | **Quentin Grimes: más de 1.5 asistencias** ⚠️ suplente | **68%** | 73% | 60% | 3.3 ± 2.2 | 6/10 | 12/19 | 3, 2 | 1.54 (65%) |
| Denver Nuggets @ Philadelphia 76ers | **Tyrese Maxey: menos de 37.5 pts+reb+ast** | **68%** | 79% | 51% | 30.6 ± 7.0 | 9/10 | 15/21 | 40 | 1.83 (55%) |
| Memphis Grizzlies @ Detroit Pistons | **Daniss Jenkins: más de 0.5 robos** | **67%** | 70% | 63% | 1.2 ± 1.1 | 8/10 | 12/20 | 2 | 1.47 (68%) |
| Denver Nuggets @ Philadelphia 76ers | **Tyrese Maxey: menos de 27.5 puntos** | **67%** | 78% | 50% | 22.6 ± 5.7 | 8/10 | 15/21 | 28 | 1.86 (54%) |
| Denver Nuggets @ Philadelphia 76ers | **Cameron Johnson: más de 0.5 robos** | **67%** | 69% | 63% | 1.0 ± 1.0 | 9/10 | 14/16 | 0 | 1.50 (67%) |
| Charlotte Hornets @ Boston Celtics | **Moussa Diabate: más de 1.5 asistencias** | **67%** | 71% | 60% | 2.5 ± 1.6 | 10/10 | 14/16 | 5, 0, 6 | 1.56 (64%) |
| Brooklyn Nets @ Oklahoma City Thunder | **Keon Ellis: más de 0.5 asistencias** ⚠️ suplente | **66%** | 69% | 62% | 1.4 ± 1.3 | 7/10 | 14/19 | 1, 3, 0, 0, 0 | 1.50 (67%) |
| Brooklyn Nets @ Oklahoma City Thunder | **Bennett Stirtz: más de 0.5 robos** | **66%** | 66% | 66% | 1.1 ± 1.1 | 7/10 | 11/21 | 2 | 1.44 (69%) |
| Memphis Grizzlies @ Detroit Pistons | **Duncan Robinson: más de 1.5 rebotes** | **66%** | 71% | 59% | 3.0 ± 1.9 | 6/10 | 8/13 | 6, 4 | 1.57 (64%) |
| Denver Nuggets @ Philadelphia 76ers | **Aaron Gordon: menos de 1.5 triples** | **66%** | 68% | 62% | 1.2 ± 1.1 | 9/10 | 14/18 | 2 | 1.50 (67%) |
| Orlando Magic @ Dallas Mavericks | **Anthony Black: más de 6.5 reb+ast** | **66%** | 74% | 53% | 9.2 ± 3.8 | 9/10 | 13/15 | 6 | 1.76 (57%) |
| Minnesota Timberwolves @ LA Clippers | **Derrick Jones Jr.: menos de 1.5 asistencias** | **66%** | 67% | 63% | 1.2 ± 1.2 | 8/10 | 15/19 | 1, 1, 1, 4 | 1.48 (68%) |
| Indiana Pacers @ Atlanta Hawks | **Pascal Siakam: más de 0.5 robos** | **65%** | 65% | 66% | 1.0 ± 1.0 | 6/10 | 13/20 | 2, 0, 0 | 1.44 (70%) |
| Denver Nuggets @ Philadelphia 76ers | **VJ Edgecombe: menos de 23.5 pts+reb** | **65%** | 74% | 51% | 19.8 ± 5.4 | 8/10 | 17/21 | 12, 25 | 1.83 (55%) |
| Charlotte Hornets @ Boston Celtics | **Derrick White: más de 0.5 robos** | **65%** | 69% | 59% | 1.1 ± 1.1 | 7/10 | 16/20 | 1, 1, 1 | 1.60 (62%) |
| Charlotte Hornets @ Boston Celtics | **Moussa Diabate: más de 6.5 puntos** | **65%** | 74% | 52% | 9.9 ± 4.5 | 9/10 | 13/16 | 2, 4, 9 | 1.80 (56%) |
| Orlando Magic @ Dallas Mavericks | **Zaccharie Risacher: más de 0.5 triples** | **65%** | 66% | 64% | 1.2 ± 1.1 | 8/10 | 14/20 | 0, 0, 3 | 1.47 (68%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **49%**
- 3 selecciones: **33%**
- 4 selecciones: **23%**
- 5 selecciones: **15%**
- 6 selecciones: **10%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Shai Gilgeous-Alexander: menos de 1.5 robos (71%) — Brooklyn Nets @ Oklahoma City Thunder

**¿Por qué 1.0 robos?** (línea 1.5; 35.0 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
- Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 35.0 esperados (titular, ±3.0).
- ✅ Forma: 0.2 en sus últimos 5, 0.8 esta temporada (20 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.0% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 0.9): roba el 9.0% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.6 | 35.3 | 34.1 | 33.8 | 31.0 |
| Robos | 0.2 | 0.5 | 0.8 | 1.4 | 2.0 |
| % de las pérdidas del rival que roba | 2.1% | 5.0% | 7.9% | 12.0% | 13.8% |

#### Isaiah Hartenstein: más de 0.5 robos (71%) — Brooklyn Nets @ Oklahoma City Thunder

**¿Por qué 1.3 robos?** (línea 0.5; 29.0 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 10 de 12, con 1.4 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.7 balones por partido con él en pista y robó el 13%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 29.0 esperados (titular, ±3.9).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.4% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +15% de robos por minuto a pívots (defensa débil); ajuste aplicado +15%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): roba el 13.4% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 28.6 | 26.3 | 24.1 | 28.5 |
| Robos | 1.2 | 1.0 | 1.0 | 1.0 | 1.5 |
| % de las pérdidas del rival que roba | 14.6% | 13.0% | 14.7% | 11.7% | 13.6% |

#### Day'Ron Sharpe: menos de 0.5 triples (69%) — Brooklyn Nets @ Oklahoma City Thunder

**¿Por qué 0.4 triples?** (línea 0.5; 26.3 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 1, 1, 2, 1)
- Con 22+ minutos (hoy se esperan 26): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 6 de 6, con 0.0 de media (últimos 60 partidos)
- El rival es #16 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (8% de sus tiros, 33% de acierto); el rival es #12 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): palmeo 28% (62% de acierto), corte 22% (70% de acierto), penetración 15% (50% de acierto); en palmeo el rival es #26 de 30 en lo que deja (#1 = el que más; 1.14 puntos por tiro frente a 1.17 de media)
- Oportunidades: 1.2 triples intentados esperados al 34%
- Minutos: 26 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 26.3 esperados (titular, ±3.6).
- ✅ Forma: 0.4 en sus últimos 5, 0.3 esta temporada (20 partidos), 0.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.2 triples intentados (su ritmo 1.5 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a pívots (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'10", 3.0 pulgadas menos que los pívots del rival (-1.0% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.4** (por componentes 0.4 · por tasa por minuto y defensa rival 0.4): 1.2 triples intentados (su ritmo 1.5 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 25.4 | 24.6 | 18.7 | 27.5 |
| Triples anotados | 0.4 | 0.4 | 0.3 | 0.1 | 0.0 |
| Triples intentados | 0.6 | 0.9 | 1.0 | 0.6 | 0.0 |
| % triples | 66.7% | 44.4% | 35.0% | 23.1% | - |

#### Ausar Thompson: más de 0.5 tapones (69%) — Memphis Grizzlies @ Detroit Pistons

**¿Por qué 1.4 tapones?** (línea 0.5; 31.5 minutos esperados)

En corto:

- La pasó en 12 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 12 de 14, con 2.1 de media (últimos 60 partidos)
- El rival es #1 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +22% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 33.2 tiros de 2 del rival por partido con él en pista; taponó el 4.5%
- El rival es #18 de 30 en tiros de 2 por partido (#1 = el que más; 50.5)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
- Minutos: 31 esperados (titular, ±5)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±5.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.1 esta temporada (19 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.5% de los tiros de 2 del rival en pista × 47.9 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +22% de tapones por minuto a bases/escoltas (defensa débil); ajuste aplicado +22%.
- ✅ Altura: mide 6'7", 4.1 pulgadas más que los bases/escoltas del rival (+3.1% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -9%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.4** (por componentes 1.1 · por tasa por minuto y defensa rival 1.5): tapona el 3.5% de los tiros de 2 del rival en pista × 47.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 31.7 | 29.5 | 26.6 | 27.0 |
| Tapones | 2.0 | 1.5 | 1.1 | 1.1 | 2.0 |
| % de los tiros de 2 del rival que tapona | 6.0% | 4.5% | 3.5% | 4.0% | 7.4% |

#### Jaden McDaniels: más de 0.5 robos (69%) — Minnesota Timberwolves @ LA Clippers

**¿Por qué 1.1 robos?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 22, con 0.8 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 12.0 balones por partido con él en pista y robó el 16%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.6).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (22 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -5% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 3, 1, 2 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias +0%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -6%, asistencias +1%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 11.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 33.9 | 33.5 | 31.9 | 32.2 |
| Robos | 1.8 | 1.9 | 1.3 | 1.0 | 1.4 |
| % de las pérdidas del rival que roba | 16.7% | 15.8% | 11.2% | 11.3% | 14.9% |

#### Quentin Grimes: más de 1.5 asistencias (68%) — Los Angeles Lakers @ New Orleans Pelicans

**¿Por qué 3.3 asistencias?** (línea 1.5; 28.2 minutos esperados)

En corto:

- La pasó en 12 de 19 esta temporada (falló con 0, 1, 1, 0)
- Con 24+ minutos (hoy se esperan 28): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 11 de 23 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 12 de 13, con 4.3 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 3.2 por partido si sus compañeros metieran lo normal (tiene 3.2; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.7%
- Oportunidades: asiste el 15% de las canastas de sus compañeros con él en pista
- Minutos: 28 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 28.2 esperados (suplente, ±6.2).
- ✅ Forma: 4.0 en sus últimos 5, 2.9 esta temporada (19 partidos), 2.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 14.7% de las canastas de sus compañeros en pista × 20.9 canastas de compañeros esperadas (su equipo 42.5 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +5% de asistencias por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: suplente, minutos inestables.
- Asistencias **3.3** (por componentes 3.1 · por tasa por minuto y defensa rival 3.4): asiste el 14.7% de las canastas de sus compañeros en pista × 20.9 canastas de compañeros esperadas (su equipo 42.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 30.3 | 28.3 | 28.5 | 21.0 |
| Asistencias | 4.0 | 3.2 | 2.9 | 3.1 | 2.5 |
| % de las canastas de compañeros que asiste | 20.2% | 15.4% | 14.2% | 14.4% | 15.5% |
| Pérdidas por jugada | 15.3% | 13.1% | 14.1% | 13.0% | 6.8% |

#### Tyrese Maxey: menos de 37.5 pts+reb+ast (68%) — Denver Nuggets @ Philadelphia 76ers

**¿Por qué 30.6 pts+reb+ast?** (línea 37.5; 32.5 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 40, 38, 41, 46)
- Con 29+ minutos (hoy se esperan 33): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 16 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 16 de 26, con 35.5 de media (últimos 60 partidos)
- El rival es #23 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (36% de sus tiros, 37% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (27% de sus tiros, 68% de acierto); el rival es #6 de 30 en acierto que deja ahí (70%, liga 67%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -11% frente a la media)
- Puntería: en sus últimos 10 metió el 107% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): creado 37% (42% de acierto), penetración 37% (68% de acierto), recibe y tira 20% (34% de acierto); en creado el rival es #28 de 30 en lo que deja (#1 = el que más; 0.86 puntos por tiro frente a 0.93 de media)
- Oportunidades: 16.3 tiros de campo y 5.3 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 14.8 puntos por partido al contraataque (#11 de 30, #1 = el que más); él anota 4.4 así por partido (ajuste aplicado +1.3%)
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 33 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±4.5).
- ✅ Forma: 30.2 en sus últimos 5, 33.8 esta temporada (21 partidos), 34.7 la temporada pasada (línea 37.5).
- ➖ Cómo produce puntos: 16.3 tiros de campo (su ritmo 17.9 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 36% de sus tiros al 37% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 68% (rival concede 70%, liga 67%); pintura 21% de sus tiros al 42% (rival concede 46%, liga 45%); media distancia 13% de sus tiros al 42% (rival concede 40%, liga 41%)] + 5.3 tiros libres × 88%.
- ➖ Cómo produce rebotes: defensivos 2.5 = captura el 8.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 68% del partido; ofensivos 0.4 = 1.3% de los fallos de su equipo × 47.9.
- ➖ Cómo produce asistencias: asiste el 23.3% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 41.7 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'2", 2.5 pulgadas menos que los bases/escoltas del rival (-1.3% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 40 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -5%, asistencias +2%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: muy lejos de la casa, sin Jaylen Brown: más tiros para él.
- Puntos **22.6** (por componentes 22.5 · por tasa por minuto y defensa rival 22.6): 16.3 tiros de campo (su ritmo 17.9 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 36% de sus tiros al 37% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 68% (rival concede 70%, liga 67%); pintura 21% de sus tiros al 42% (rival concede 46%, liga 45%); media distancia 13% de sus tiros al 42% (rival concede 40%, liga 41%)] + 5.3 tiros libres × 88%.
- Rebotes **2.8** (por componentes 2.9 · por tasa por minuto y defensa rival 2.8): defensivos 2.5 = captura el 8.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 68% del partido; ofensivos 0.4 = 1.3% de los fallos de su equipo × 47.9.
- Asistencias **5.2** (por componentes 4.9 · por tasa por minuto y defensa rival 5.3): asiste el 23.3% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 41.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 34.1 | 35.4 | 37.3 | 46.0 |
| Puntos | 22.4 | 23.1 | 25.1 | 26.9 | 28.0 |
| Tiros de campo intentados | 17.4 | 15.4 | 17.3 | 20.6 | 22.0 |
| % tiros de campo | 43.7% | 48.1% | 48.1% | 46.1% | 45.5% |
| Triples intentados | 6.2 | 6.0 | 6.8 | 8.1 | 9.0 |
| % triples | 29.0% | 36.7% | 35.2% | 36.2% | 44.4% |
| Tiros libres intentados | 5.6 | 6.6 | 6.8 | 5.6 | 6.0 |
| % tiros libres | 96.4% | 92.4% | 88.8% | 89.0% | 66.7% |
| Jugadas que usa por 36 min | 24.9 | 21.9 | 22.9 | 24.5 | 20.1 |
| Rebotes | 2.2 | 2.3 | 3.0 | 4.0 | 6.0 |
| % de los fallos del rival que captura | 4.4% | 5.7% | 7.8% | 10.0% | 17.6% |
| % de los fallos de su equipo que captura | 2.4% | 1.2% | 1.0% | 0.9% | 0.0% |
| Asistencias | 5.6 | 5.9 | 5.7 | 6.3 | 6.0 |
| % de las canastas de compañeros que asiste | 25.0% | 24.1% | 23.8% | 26.2% | 19.3% |
| Pérdidas por jugada | 13.1% | 11.6% | 9.7% | 9.2% | 3.9% |

#### Daniss Jenkins: más de 0.5 robos (67%) — Memphis Grizzlies @ Detroit Pistons

**¿Por qué 1.2 robos?** (línea 0.5; 34.3 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 4 de 6, con 0.8 de media (últimos 60 partidos)
- El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 11.6 balones por partido con él en pista y robó el 11%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.6 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 34.3 esperados (titular, ±3.4).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.5% de las pérdidas del rival en pista × 16.6 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples -8%, asistencias +30%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 10.5% de las pérdidas del rival en pista × 16.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 35.8 | 30.9 | 20.3 | 21.0 |
| Robos | 1.2 | 1.3 | 1.1 | 0.8 | 2.0 |
| % de las pérdidas del rival que roba | 11.1% | 11.2% | 10.0% | 11.4% | 50.0% |

#### Tyrese Maxey: menos de 27.5 puntos (67%) — Denver Nuggets @ Philadelphia 76ers

**¿Por qué 22.6 puntos?** (línea 27.5; 32.5 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 29, 30, 38, 29)
- Con 29+ minutos (hoy se esperan 33): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 15 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 14 de 26, con 26.3 de media (últimos 60 partidos)
- El rival es #23 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (36% de sus tiros, 37% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (27% de sus tiros, 68% de acierto); el rival es #6 de 30 en acierto que deja ahí (70%, liga 67%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -11% frente a la media)
- Puntería: en sus últimos 10 metió el 107% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): creado 37% (42% de acierto), penetración 37% (68% de acierto), recibe y tira 20% (34% de acierto); en creado el rival es #28 de 30 en lo que deja (#1 = el que más; 0.86 puntos por tiro frente a 0.93 de media)
- Oportunidades: 16.3 tiros de campo y 5.3 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 14.8 puntos por partido al contraataque (#11 de 30, #1 = el que más); él anota 4.4 así por partido (ajuste aplicado +1.3%)
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 33 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±4.5).
- ✅ Forma: 22.4 en sus últimos 5, 25.1 esta temporada (21 partidos), 24.9 la temporada pasada (línea 27.5).
- ➖ Cómo produce puntos: 16.3 tiros de campo (su ritmo 17.9 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 36% de sus tiros al 37% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 68% (rival concede 70%, liga 67%); pintura 21% de sus tiros al 42% (rival concede 46%, liga 45%); media distancia 13% de sus tiros al 42% (rival concede 40%, liga 41%)] + 5.3 tiros libres × 88%.
- ➖ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'2", 2.5 pulgadas menos que los bases/escoltas del rival (-0.5% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 28 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -5%, asistencias +2%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: muy lejos de la casa, sin Jaylen Brown: más tiros para él.
- Puntos **22.6** (por componentes 22.5 · por tasa por minuto y defensa rival 22.6): 16.3 tiros de campo (su ritmo 17.9 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 36% de sus tiros al 37% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 68% (rival concede 70%, liga 67%); pintura 21% de sus tiros al 42% (rival concede 46%, liga 45%); media distancia 13% de sus tiros al 42% (rival concede 40%, liga 41%)] + 5.3 tiros libres × 88%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 34.1 | 35.4 | 37.3 | 46.0 |
| Puntos | 22.4 | 23.1 | 25.1 | 26.9 | 28.0 |
| Tiros de campo intentados | 17.4 | 15.4 | 17.3 | 20.6 | 22.0 |
| % tiros de campo | 43.7% | 48.1% | 48.1% | 46.1% | 45.5% |
| Triples intentados | 6.2 | 6.0 | 6.8 | 8.1 | 9.0 |
| % triples | 29.0% | 36.7% | 35.2% | 36.2% | 44.4% |
| Tiros libres intentados | 5.6 | 6.6 | 6.8 | 5.6 | 6.0 |
| % tiros libres | 96.4% | 92.4% | 88.8% | 89.0% | 66.7% |
| Jugadas que usa por 36 min | 24.9 | 21.9 | 22.9 | 24.5 | 20.1 |

#### Cameron Johnson: más de 0.5 robos (67%) — Denver Nuggets @ Philadelphia 76ers

**¿Por qué 1.0 robos?** (línea 0.5; 31.1 minutos esperados)

En corto:

- La pasó en 14 de 16 esta temporada (falló con 0, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 7 de 14, con 0.8 de media (últimos 60 partidos)
- El rival es #29 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -18% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 16%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- El rival no tiene a Dean Wade (0.6 robos por partido), Jaylen Brown (1.2 robos por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.1 esperados (titular, ±4.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.4 esta temporada (16 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.4% de las pérdidas del rival en pista × 10.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -18% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -18%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 14.4% de las pérdidas del rival en pista × 10.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 30.4 | 29.6 | 30.4 | 23.0 |
| Robos | 1.8 | 1.5 | 1.4 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 18.8% | 15.8% | 15.4% | 10.5% | 0.0% |


## Memphis Grizzlies @ Detroit Pistons

Diferencia esperada: Detroit Pistons por 7.5.

Parte de lesiones: Jerami Grant (Out); Kevin Huerter (Day-To-Day); Paul Reed (Day-To-Day); Scotty Pippen Jr. (Out); Cade Cunningham (Out); Jalen Duren (Out); Zach Edey (Out); Cameron Boozer (Out); GG Jackson (Out); Ebuka Okorie (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DET | Daniss Jenkins | 16.3 | 13.9 | +2% | 4.1 | +1.1" |
| DET | Ausar Thompson | 11.5 | 12.1 | +3% | 7.2 | +4.1" |
| DET | Kevin Huerter | 13.3 | 11.6 | +2% | 3.6 | +3.1" |
| MEM | Cedric Coward | 16.1 | 19.5 | -3% | 7.2 | -3.7" |
| DET | Duncan Robinson | 14.6 | 15.6 | -0% | 3.0 | -0.2" |
| MEM | Ty Jerome | 19.9 | 19.2 | -5% | 3.1 | -0.1" |
| MEM | Cam Spencer | 13.6 | 15.6 | -5% | 2.8 | -2.1" |
| DET | Isaiah Joe | 16.0 | 14.5 | +2% | 3.1 | +1.1" |
| MEM | Jaylen Wells | 10.9 | 10.3 | -2% | 3.4 | -1.7" |
| MEM | Kris Murray | 6.7 | 6.0 | -2% | 3.7 | -0.7" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Ausar Thompson: más de 0.5 tapones** | **69%** | 70% | 67% | 1.4 ± 1.3 | 7/10 | 12/19 | 2 | 1.42 (71%) |
| **Daniss Jenkins: más de 0.5 robos** | **67%** | 70% | 63% | 1.2 ± 1.1 | 8/10 | 12/20 | 2 | 1.47 (68%) |
| **Duncan Robinson: más de 1.5 rebotes** | **66%** | 71% | 59% | 3.0 ± 1.9 | 6/10 | 8/13 | 6, 4 | 1.57 (64%) |
| **Kris Murray: menos de 4.5 rebotes** | **64%** | 69% | 57% | 3.7 ± 2.4 | 8/10 | 16/18 | 3, 6 | 1.65 (61%) |
| **Duncan Robinson: más de 3.5 reb+ast** | **63%** | 69% | 55% | 5.5 ± 2.8 | 6/10 | 8/13 | 10, 5 | 1.71 (59%) |
| **Ausar Thompson: menos de 8.5 rebotes** | **61%** | 66% | 54% | 7.2 ± 3.1 | 6/10 | 11/19 | 4 | 1.71 (58%) |
| **John Collins: más de 0.5 asistencias** | **61%** | 59% | 64% | 1.0 ± 1.0 | 5/10 | 11/20 | 1, 2, 0 | 1.46 (69%) |
| **Cam Spencer: más de 18.5 pts+reb+ast** ⚠️ suplente | **61%** | 68% | 51% | 21.6 ± 6.2 | 9/10 | 15/22 | 26, 18 | 1.83 (55%) |

### Fichas de los jugadores destacados

#### Ausar Thompson (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **31.5** (± 5.0); 104 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -9%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ausar Thompson: más de 0.5 tapones** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en tapones: +22% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.4 tapones?** (línea 0.5; 31.5 minutos esperados)

En corto:

- La pasó en 12 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 12 de 14, con 2.1 de media (últimos 60 partidos)
- El rival es #1 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +22% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 33.2 tiros de 2 del rival por partido con él en pista; taponó el 4.5%
- El rival es #18 de 30 en tiros de 2 por partido (#1 = el que más; 50.5)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
- Minutos: 31 esperados (titular, ±5)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±5.0).
- ✅ Forma: 2.0 en sus últimos 5, 1.1 esta temporada (19 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.5% de los tiros de 2 del rival en pista × 47.9 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +22% de tapones por minuto a bases/escoltas (defensa débil); ajuste aplicado +22%.
- ✅ Altura: mide 6'7", 4.1 pulgadas más que los bases/escoltas del rival (+3.1% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -15%, asistencias -9%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.4** (por componentes 1.1 · por tasa por minuto y defensa rival 1.5): tapona el 3.5% de los tiros de 2 del rival en pista × 47.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 31.7 | 29.5 | 26.6 | 27.0 |
| Tapones | 2.0 | 1.5 | 1.1 | 1.1 | 2.0 |
| % de los tiros de 2 del rival que tapona | 6.0% | 4.5% | 3.5% | 4.0% | 7.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +10%, vs defensa media -11%, vs defensa débil +6%; rebotes: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil -0%; asistencias: vs defensa fuerte +4%, vs defensa media -11%, vs defensa débil +7%; triples: vs defensa fuerte -35%, vs defensa media +106%, vs defensa débil -50%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 54% | 68% | 67% | 69% |
| pintura | 35% | 40% | 45% | 45% |
| media distancia | 6% | 31% | 41% | 42% |
| triple de esquina | 3% | 28% | 38% | 39% |
| triple frontal | 2% | 32% | 35% | 34% |

#### Daniss Jenkins (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **34.3** (± 3.4); 104 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples -8%, asistencias +30%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Daniss Jenkins: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.2 robos?** (línea 0.5; 34.3 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 4 de 6, con 0.8 de media (últimos 60 partidos)
- El rival es #12 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 11.6 balones por partido con él en pista y robó el 11%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.6 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 34.3 esperados (titular, ±3.4).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.5% de las pérdidas del rival en pista × 16.6 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples -8%, asistencias +30%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 10.5% de las pérdidas del rival en pista × 16.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 35.8 | 30.9 | 20.3 | 21.0 |
| Robos | 1.2 | 1.3 | 1.1 | 0.8 | 2.0 |
| % de las pérdidas del rival que roba | 11.1% | 11.2% | 10.0% | 11.4% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +9%, vs defensa débil -2%; rebotes: vs defensa fuerte -12%, vs defensa media +5%, vs defensa débil +7%; asistencias: vs defensa fuerte -16%, vs defensa media +4%, vs defensa débil +11%; triples: vs defensa fuerte -7%, vs defensa media -8%, vs defensa débil +20%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 27% | 35% | 35% | 34% |
| pintura | 25% | 37% | 45% | 45% |
| bajo el aro | 18% | 57% | 67% | 69% |
| media distancia | 16% | 44% | 41% | 42% |
| triple de esquina | 13% | 39% | 38% | 39% |

#### Duncan Robinson (aleros/ala-pívots) vs Memphis Grizzlies

- Minutos esperados: **28.0** (± 8.3); 102 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +10%, asistencias +14%)
- sin Cade Cunningham (16 partidos): 27.4 min vs 28.0 con él
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Duncan Robinson: más de 1.5 rebotes** (66%). Con 80% de probabilidad: más de 0.5 / menos de 5.5.
- Defensa de Memphis Grizzlies contra aleros/ala-pívots en rebotes: +3% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 3.0 rebotes?** (línea 1.5; 28.0 minutos esperados)

En corto:

- La pasó en 8 de 13 esta temporada (falló con 1, 0, 1, 0)
- Con 24+ minutos (hoy se esperan 28): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 11 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 8 de 11, con 2.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- El rival es #10 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #2 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Rebotes disponibles con él en pista (últimos 10): 27.7 tiros fallados del rival y 30.8 de su equipo por partido; se queda el 6% y el 0%; el rival falla 47.2 tiros por partido (#18 de 30, #1 = el que más falla)
- Minutos: 28 esperados (titular, ±8)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 28.0 esperados (titular, ±8.3).
- ✅ Forma: 1.8 en sus últimos 5, 1.8 esta temporada (13 partidos), 2.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce rebotes: defensivos 2.8 = captura el 8.0% de los fallos del rival en pista × 48.6 fallos esperados del rival (liga 47.0) × 58% del partido; ofensivos 0.4 = 1.3% de los fallos de su equipo × 45.9.
- ✅ Defensa: el rival concede +3% de rebotes por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 6, 4 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (16 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +10%, asistencias +14%).
- ⚠️ sin Cade Cunningham (16 partidos): 27.4 min vs 28.0 con él.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Rebotes **3.0** (por componentes 3.2 · por tasa por minuto y defensa rival 2.9): defensivos 2.8 = captura el 8.0% de los fallos del rival en pista × 48.6 fallos esperados del rival (liga 47.0) × 58% del partido; ofensivos 0.4 = 1.3% de los fallos de su equipo × 45.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.0 | 30.0 | 29.8 | 27.6 | 32.0 |
| Rebotes | 1.8 | 1.8 | 1.8 | 2.6 | 5.0 |
| % de los fallos del rival que captura | 7.1% | 6.1% | 6.0% | 8.3% | 12.9% |
| % de los fallos de su equipo que captura | 0.0% | 0.3% | 0.3% | 1.4% | 3.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +2%, vs defensa débil +2%; rebotes: vs defensa fuerte -8%, vs defensa media +1%, vs defensa débil +9%; asistencias: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +2%; triples: vs defensa fuerte -15%, vs defensa media +9%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 57% | 42% | 35% | 34% |
| triple de esquina | 20% | 40% | 38% | 39% |
| pintura | 10% | 49% | 45% | 45% |
| bajo el aro | 10% | 65% | 67% | 69% |
| media distancia | 3% | 43% | 41% | 42% |

#### Kris Murray (aleros/ala-pívots) vs Detroit Pistons

- Minutos esperados: **25.6** (± 10.0); 81 partidos en la base.
- Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +3%, asistencias +2%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kris Murray: menos de 4.5 rebotes** (64%). Con 80% de probabilidad: más de 1.5 / menos de 6.5.
- Defensa de Detroit Pistons contra aleros/ala-pívots en rebotes: +2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 3.7 rebotes?** (línea 4.5; 25.6 minutos esperados)

En corto:

- La pasó en 16 de 18 esta temporada (falló con 7, 6)
- Con 22+ minutos (hoy se esperan 26): 3 de 5 en sus últimos 15
- Hoy juega más que de costumbre (26 min frente a 20): con 22+ minutos, esta temporada y la pasada, la pasó 22 de 42 (52%)
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 16 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 5 de 9, con 3.8 de media (últimos 60 partidos)
- El rival es #11 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +2% frente a la media)
- El rival es #25 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #10 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 19.9 tiros fallados del rival y 19.8 de su equipo por partido; se queda el 8% y el 5%; el rival falla 46.8 tiros por partido (#23 de 30, #1 = el que más falla)
- El rival no tiene a Cade Cunningham (4.8 rebotes por partido)
- Minutos: 26 esperados (titular, ±10)

Razonamiento (2 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (titular, ±10.0).
- ✅ Forma: 4.2 en sus últimos 5, 2.1 esta temporada (18 partidos), 3.5 la temporada pasada (línea 4.5).
- ➖ Cómo produce rebotes: defensivos 2.3 = captura el 9.3% de los fallos del rival en pista × 45.9 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 1.4 = 5.4% de los fallos de su equipo × 48.6.
- ➖ Defensa: el rival concede +2% de rebotes por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 6 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +3%, asistencias +2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Rebotes **3.7** (por componentes 3.7 · por tasa por minuto y defensa rival 3.7): defensivos 2.3 = captura el 9.3% de los fallos del rival en pista × 45.9 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 1.4 = 5.4% de los fallos de su equipo × 48.6.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 20.3 | 16.1 | 21.8 | 28.0 |
| Rebotes | 4.2 | 2.5 | 2.1 | 3.4 | 4.5 |
| % de los fallos del rival que captura | 8.8% | 8.0% | 8.2% | 8.9% | 10.9% |
| % de los fallos de su equipo que captura | 4.6% | 4.5% | 5.1% | 6.5% | 6.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -9%, vs defensa débil +7%; rebotes: vs defensa fuerte -4%, vs defensa media -16%, vs defensa débil +21%; asistencias: vs defensa fuerte -30%, vs defensa media +14%, vs defensa débil +12%; triples: vs defensa fuerte +20%, vs defensa media -9%, vs defensa débil -18%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 71% | 67% | 65% |
| triple de esquina | 32% | 28% | 38% | 38% |
| triple frontal | 17% | 29% | 35% | 32% |
| pintura | 9% | 43% | 45% | 44% |
| media distancia | 0% | 41% | 41% | 39% |

#### John Collins (aleros/ala-pívots) vs Memphis Grizzlies

- Minutos esperados: **25.7** (± 3.1); 90 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +13%, asistencias +8%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **John Collins: más de 0.5 asistencias** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra aleros/ala-pívots en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.0 asistencias?** (línea 0.5; 25.7 minutos esperados)

En corto:

- La pasó en 11 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 6 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 9 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 4 de 10, con 1.1 de media (últimos 60 partidos)
- El rival es #18 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 0.6 por partido si sus compañeros metieran lo normal (tiene 0.6; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.8%
- Oportunidades: asiste el 5% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Cade Cunningham: más tiros y balón para él
- Minutos: 26 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 25.7 esperados (titular, ±3.1).
- ✅ Forma: 0.6 en sus últimos 5, 0.7 esta temporada (20 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 5.2% de las canastas de sus compañeros en pista × 17.7 canastas de compañeros esperadas (su equipo 42.9 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +13%, asistencias +8%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): asiste el 5.2% de las canastas de sus compañeros en pista × 17.7 canastas de compañeros esperadas (su equipo 42.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.1 | 25.8 | 27.0 | 28.0 |
| Asistencias | 0.6 | 0.6 | 0.7 | 1.0 | 1.0 |
| % de las canastas de compañeros que asiste | 3.4% | 3.3% | 3.7% | 5.2% | 5.4% |
| Pérdidas por jugada | 16.8% | 16.1% | 12.3% | 11.8% | 13.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -4%, vs defensa débil +11%; rebotes: vs defensa fuerte +1%, vs defensa media -6%, vs defensa débil +5%; asistencias: vs defensa fuerte -17%, vs defensa media +9%, vs defensa débil +8%; triples: vs defensa fuerte -14%, vs defensa media +9%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 72% | 67% | 69% |
| pintura | 22% | 44% | 45% | 45% |
| triple de esquina | 19% | 41% | 38% | 39% |
| triple frontal | 16% | 41% | 35% | 34% |
| media distancia | 8% | 43% | 41% | 42% |

## Denver Nuggets @ Philadelphia 76ers

Diferencia esperada: Denver Nuggets por 6.5.

Parte de lesiones: Dean Wade (Out); Jaylen Brown (Out); Christian Braun (Day-To-Day); Spencer Jones (Out); Ariel Hukporti (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DEN | Nikola Jokic | 24.8 | 25.5 | -2% | 11.7 | -1.2" |
| DEN | Jamal Murray | 24.9 | 27.3 | -2% | 4.8 | -0.2" |
| PHI | VJ Edgecombe | 14.3 | 14.4 | -1% | 5.4 | +0.5" |
| PHI | Tyrese Maxey | 22.6 | 23.1 | -1% | 2.8 | -2.5" |
| PHI | LeBron James | 20.6 | 18.8 | +4% | 6.4 | +0.7" |
| DEN | Christian Braun | 14.5 | 14.4 | -1% | 4.9 | +1.8" |
| DEN | Cameron Johnson | 15.9 | 14.6 | +1% | 4.0 | -0.4" |
| PHI | Joel Embiid | 20.7 | 20.3 | -2% | 8.8 | +1.0" |
| DEN | Aaron Gordon | 13.1 | 10.5 | +1% | 5.4 | -0.4" |
| PHI | Kentavious Caldwell-Pope | 7.8 | 7.6 | -1% | 2.8 | +0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Tyrese Maxey: menos de 37.5 pts+reb+ast** | **68%** | 79% | 51% | 30.6 ± 7.0 | 9/10 | 15/21 | 40 | 1.83 (55%) |
| **Tyrese Maxey: menos de 27.5 puntos** | **67%** | 78% | 50% | 22.6 ± 5.7 | 8/10 | 15/21 | 28 | 1.86 (54%) |
| **Cameron Johnson: más de 0.5 robos** | **67%** | 69% | 63% | 1.0 ± 1.0 | 9/10 | 14/16 | 0 | 1.50 (67%) |
| **Aaron Gordon: menos de 1.5 triples** | **66%** | 68% | 62% | 1.2 ± 1.1 | 9/10 | 14/18 | 2 | 1.50 (67%) |
| **VJ Edgecombe: menos de 23.5 pts+reb** | **65%** | 74% | 51% | 19.8 ± 5.4 | 8/10 | 17/21 | 12, 25 | 1.83 (55%) |
| **Jabari Walker: menos de 6.5 rebotes** | **65%** | 73% | 52% | 4.8 ± 2.6 | 7/10 | 14/18 | 4 | 1.82 (55%) |
| **VJ Edgecombe: menos de 28.5 pts+reb+ast** | **64%** | 73% | 51% | 24.4 ± 5.8 | 7/10 | 16/21 | 16, 34 | 1.84 (54%) |
| **Nikola Jokic: menos de 1.5 robos** | **63%** | 66% | 58% | 1.1 ± 1.1 | 6/10 | 11/19 | 0 | 1.59 (63%) |

### Fichas de los jugadores destacados

#### Tyrese Maxey (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **32.5** (± 4.5); 106 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -5%, asistencias +2%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Tyrese Maxey: menos de 37.5 pts+reb+ast** (68%). Con 80% de probabilidad: más de 24.5 / menos de 36.5.
- Defensa de Denver Nuggets contra bases/escoltas en pts+reb+ast: -0% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 30.6 pts+reb+ast?** (línea 37.5; 32.5 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 40, 38, 41, 46)
- Con 29+ minutos (hoy se esperan 33): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 16 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 16 de 26, con 35.5 de media (últimos 60 partidos)
- El rival es #23 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (36% de sus tiros, 37% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (27% de sus tiros, 68% de acierto); el rival es #6 de 30 en acierto que deja ahí (70%, liga 67%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -11% frente a la media)
- Puntería: en sus últimos 10 metió el 107% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): creado 37% (42% de acierto), penetración 37% (68% de acierto), recibe y tira 20% (34% de acierto); en creado el rival es #28 de 30 en lo que deja (#1 = el que más; 0.86 puntos por tiro frente a 0.93 de media)
- Oportunidades: 16.3 tiros de campo y 5.3 libres esperados (1.09 puntos por tiro)
- Transición: el rival concede 14.8 puntos por partido al contraataque (#11 de 30, #1 = el que más); él anota 4.4 así por partido (ajuste aplicado +1.3%)
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 33 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±4.5).
- ✅ Forma: 30.2 en sus últimos 5, 33.8 esta temporada (21 partidos), 34.7 la temporada pasada (línea 37.5).
- ➖ Cómo produce puntos: 16.3 tiros de campo (su ritmo 17.9 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 36% de sus tiros al 37% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 68% (rival concede 70%, liga 67%); pintura 21% de sus tiros al 42% (rival concede 46%, liga 45%); media distancia 13% de sus tiros al 42% (rival concede 40%, liga 41%)] + 5.3 tiros libres × 88%.
- ➖ Cómo produce rebotes: defensivos 2.5 = captura el 8.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 68% del partido; ofensivos 0.4 = 1.3% de los fallos de su equipo × 47.9.
- ➖ Cómo produce asistencias: asiste el 23.3% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 41.7 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'2", 2.5 pulgadas menos que los bases/escoltas del rival (-1.3% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 40 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -5%, asistencias +2%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: muy lejos de la casa, sin Jaylen Brown: más tiros para él.
- Puntos **22.6** (por componentes 22.5 · por tasa por minuto y defensa rival 22.6): 16.3 tiros de campo (su ritmo 17.9 por 36'; el rival concede +2% de tiros) × 1.09 puntos por tiro [triple frontal 36% de sus tiros al 37% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 68% (rival concede 70%, liga 67%); pintura 21% de sus tiros al 42% (rival concede 46%, liga 45%); media distancia 13% de sus tiros al 42% (rival concede 40%, liga 41%)] + 5.3 tiros libres × 88%.
- Rebotes **2.8** (por componentes 2.9 · por tasa por minuto y defensa rival 2.8): defensivos 2.5 = captura el 8.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 68% del partido; ofensivos 0.4 = 1.3% de los fallos de su equipo × 47.9.
- Asistencias **5.2** (por componentes 4.9 · por tasa por minuto y defensa rival 5.3): asiste el 23.3% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 41.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 34.1 | 35.4 | 37.3 | 46.0 |
| Puntos | 22.4 | 23.1 | 25.1 | 26.9 | 28.0 |
| Tiros de campo intentados | 17.4 | 15.4 | 17.3 | 20.6 | 22.0 |
| % tiros de campo | 43.7% | 48.1% | 48.1% | 46.1% | 45.5% |
| Triples intentados | 6.2 | 6.0 | 6.8 | 8.1 | 9.0 |
| % triples | 29.0% | 36.7% | 35.2% | 36.2% | 44.4% |
| Tiros libres intentados | 5.6 | 6.6 | 6.8 | 5.6 | 6.0 |
| % tiros libres | 96.4% | 92.4% | 88.8% | 89.0% | 66.7% |
| Jugadas que usa por 36 min | 24.9 | 21.9 | 22.9 | 24.5 | 20.1 |
| Rebotes | 2.2 | 2.3 | 3.0 | 4.0 | 6.0 |
| % de los fallos del rival que captura | 4.4% | 5.7% | 7.8% | 10.0% | 17.6% |
| % de los fallos de su equipo que captura | 2.4% | 1.2% | 1.0% | 0.9% | 0.0% |
| Asistencias | 5.6 | 5.9 | 5.7 | 6.3 | 6.0 |
| % de las canastas de compañeros que asiste | 25.0% | 24.1% | 23.8% | 26.2% | 19.3% |
| Pérdidas por jugada | 13.1% | 11.6% | 9.7% | 9.2% | 3.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +5%; rebotes: vs defensa fuerte -7%, vs defensa media -4%, vs defensa débil +14%; asistencias: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +14%; triples: vs defensa fuerte -9%, vs defensa media +7%, vs defensa débil +0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 37% | 35% | 35% |
| bajo el aro | 27% | 68% | 67% | 70% |
| pintura | 21% | 42% | 45% | 46% |
| media distancia | 13% | 42% | 41% | 40% |
| triple de esquina | 3% | 29% | 38% | 36% |

#### Cameron Johnson (aleros/ala-pívots) vs Philadelphia 76ers

- Minutos esperados: **31.1** (± 4.0); 75 partidos en la base.
- Su prop más probable hoy: **Cameron Johnson: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Philadelphia 76ers contra aleros/ala-pívots en robos: -18% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 1.0 robos?** (línea 0.5; 31.1 minutos esperados)

En corto:

- La pasó en 14 de 16 esta temporada (falló con 0, 0)
- Con 27+ minutos (hoy se esperan 31): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 7 de 14, con 0.8 de media (últimos 60 partidos)
- El rival es #29 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -18% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 16%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- El rival no tiene a Dean Wade (0.6 robos por partido), Jaylen Brown (1.2 robos por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.1 esperados (titular, ±4.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.4 esta temporada (16 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.4% de las pérdidas del rival en pista × 10.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -18% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -18%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 14.4% de las pérdidas del rival en pista × 10.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 30.4 | 29.6 | 30.4 | 23.0 |
| Robos | 1.8 | 1.5 | 1.4 | 0.8 | 0.0 |
| % de las pérdidas del rival que roba | 18.8% | 15.8% | 15.4% | 10.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +5%, vs defensa débil +4%; rebotes: vs defensa fuerte +9%, vs defensa media -11%, vs defensa débil +3%; asistencias: vs defensa fuerte +12%, vs defensa media -32%, vs defensa débil +13%; triples: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 37% | 35% | 35% |
| bajo el aro | 23% | 71% | 67% | 68% |
| triple de esquina | 19% | 40% | 38% | 37% |
| pintura | 14% | 41% | 45% | 42% |
| media distancia | 9% | 40% | 41% | 39% |

#### Aaron Gordon (aleros/ala-pívots) vs Philadelphia 76ers

- Minutos esperados: **29.2** (± 3.1); 57 partidos en la base.
- Su prop más probable hoy: **Aaron Gordon: menos de 1.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Philadelphia 76ers contra aleros/ala-pívots en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.2 triples?** (línea 1.5; 29.2 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 2, 2, 2, 3)
- Con 25+ minutos (hoy se esperan 29): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 14 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 8 de 15, con 2.1 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (28% de sus tiros, 31% de acierto); el rival es #19 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 33% (33% de acierto), penetración 16% (57% de acierto), creado 14% (16% de acierto); en recibe y tira el rival es #25 de 30 en lo que deja (#1 = el que más; 1.03 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.0 triples intentados esperados al 32%
- El rival no tiene a Dean Wade (1.1 triples por partido), Jaylen Brown (1.9 triples por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 29.2 esperados (titular, ±3.1).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (18 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.0 triples intentados (su ritmo 4.8 por 36'; el rival concede +1% de triples en su reparto) × 32% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ❌ Bajas del rival: sin Dean Wade, Jaylen Brown (titulares); +3.4% en esta estadística.

- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 4.0 triples intentados (su ritmo 4.8 por 36'; el rival concede +1% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.4 | 29.2 | 29.2 | 28.0 | 19.0 |
| Triples anotados | 0.6 | 0.7 | 0.9 | 1.6 | 2.0 |
| Triples intentados | 3.6 | 3.3 | 3.7 | 4.4 | 3.0 |
| % triples | 16.7% | 21.2% | 25.4% | 37.4% | 66.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +15%; rebotes: vs defensa fuerte -21%, vs defensa media -5%, vs defensa débil +22%; asistencias: vs defensa fuerte -17%, vs defensa media +12%, vs defensa débil +10%; triples: vs defensa fuerte -20%, vs defensa media +27%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 71% | 67% | 68% |
| triple frontal | 28% | 31% | 35% | 35% |
| pintura | 15% | 34% | 45% | 42% |
| triple de esquina | 12% | 38% | 38% | 37% |
| media distancia | 10% | 43% | 41% | 39% |

#### VJ Edgecombe (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **33.2** (± 3.0); 108 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +1%, asistencias +6%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **VJ Edgecombe: menos de 23.5 pts+reb** (65%). Con 80% de probabilidad: más de 14.5 / menos de 24.5.
- Defensa de Denver Nuggets contra bases/escoltas en pts+reb: -1% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 19.8 pts+reb?** (línea 23.5; 33.2 minutos esperados)

En corto:

- La pasó en 17 de 21 esta temporada (falló con 24, 32, 24, 30)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 17 de 21 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 18 de 26, con 21.3 de media (últimos 60 partidos)
- El rival es #23 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (33% de sus tiros, 33% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (27% de sus tiros, 64% de acierto); el rival es #6 de 30 en acierto que deja ahí (70%, liga 67%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -11% frente a la media)
- Puntería: en sus últimos 10 metió el 100% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): penetración 33% (61% de acierto), recibe y tira 29% (34% de acierto), creado 20% (37% de acierto); en penetración el rival es #6 de 30 en lo que deja (#1 = el que más; 1.13 puntos por tiro frente a 1.08 de media)
- Oportunidades: 12.3 tiros de campo y 2.0 libres esperados (1.04 puntos por tiro)
- Transición: el rival concede 14.8 puntos por partido al contraataque (#11 de 30, #1 = el que más); él anota 3.6 así por partido (ajuste aplicado +1.9%)
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 33 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±3.0).
- ✅ Forma: 18.4 en sus últimos 5, 19.7 esta temporada (21 partidos), 21.6 la temporada pasada (línea 23.5).
- ➖ Cómo produce puntos: 12.3 tiros de campo (su ritmo 12.5 por 36'; el rival concede +2% de tiros) × 1.04 puntos por tiro [triple frontal 33% de sus tiros al 33% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 64% (rival concede 70%, liga 67%); pintura 20% de sus tiros al 41% (rival concede 46%, liga 45%); media distancia 12% de sus tiros al 41% (rival concede 40%, liga 41%)] + 2.0 tiros libres × 81%.
- ➖ Cómo produce rebotes: defensivos 4.0 = captura el 13.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 69% del partido; ofensivos 1.3 = 3.9% de los fallos de su equipo × 47.9.
- ➖ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 12, 25 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +1%, asistencias +6%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: sin Jaylen Brown: más tiros para él.
- Puntos **14.3** (por componentes 14.5 · por tasa por minuto y defensa rival 13.9): 12.3 tiros de campo (su ritmo 12.5 por 36'; el rival concede +2% de tiros) × 1.04 puntos por tiro [triple frontal 33% de sus tiros al 33% (rival concede 35%, liga 35%); bajo el aro 27% de sus tiros al 64% (rival concede 70%, liga 67%); pintura 20% de sus tiros al 41% (rival concede 46%, liga 45%); media distancia 12% de sus tiros al 41% (rival concede 40%, liga 41%)] + 2.0 tiros libres × 81%.
- Rebotes **5.4** (por componentes 5.3 · por tasa por minuto y defensa rival 5.5): defensivos 4.0 = captura el 13.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 69% del partido; ofensivos 1.3 = 3.9% de los fallos de su equipo × 47.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 34.9 | 34.1 | 35.3 | 32.5 |
| Puntos | 12.8 | 14.4 | 13.5 | 15.8 | 13.0 |
| Tiros de campo intentados | 11.2 | 11.6 | 11.4 | 13.7 | 14.5 |
| % tiros de campo | 44.6% | 46.6% | 45.8% | 43.5% | 31.0% |
| Triples intentados | 3.8 | 4.4 | 4.6 | 5.7 | 7.0 |
| % triples | 31.6% | 29.5% | 33.0% | 34.3% | 35.7% |
| Tiros libres intentados | 1.8 | 2.6 | 1.9 | 2.3 | 1.5 |
| % tiros libres | 88.9% | 88.5% | 82.1% | 80.9% | 100.0% |
| Jugadas que usa por 36 min | 14.3 | 14.7 | 14.3 | 16.9 | 18.5 |
| Rebotes | 5.6 | 6.0 | 6.1 | 5.8 | 5.5 |
| % de los fallos del rival que captura | 13.3% | 14.0% | 14.4% | 11.8% | 20.5% |
| % de los fallos de su equipo que captura | 3.2% | 3.9% | 3.8% | 4.7% | 2.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +5%; rebotes: vs defensa fuerte -9%, vs defensa media +0%, vs defensa débil +15%; asistencias: vs defensa fuerte -15%, vs defensa media +11%, vs defensa débil +17%; triples: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 33% | 35% | 35% |
| bajo el aro | 27% | 64% | 67% | 70% |
| pintura | 20% | 41% | 45% | 46% |
| media distancia | 12% | 41% | 41% | 40% |
| triple de esquina | 9% | 36% | 38% | 36% |

#### Jabari Walker (aleros/ala-pívots) vs Denver Nuggets

- Minutos esperados: **17.9** (± 5.2); 88 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias +9%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jabari Walker: menos de 6.5 rebotes** (65%). Con 80% de probabilidad: más de 2.5 / menos de 7.5.
- Defensa de Denver Nuggets contra aleros/ala-pívots en rebotes: -3% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 4.8 rebotes?** (línea 6.5; 17.9 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 7, 7, 8, 11)
- Con 14+ minutos (hoy se esperan 18): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 12 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 14+ minutos: 7 de 9, con 4.9 de media (últimos 60 partidos)
- El rival es #22 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #22 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #19 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 16.7 tiros fallados del rival y 17.0 de su equipo por partido; se queda el 23% y el 8%; el rival falla 45.6 tiros por partido (#28 de 30, #1 = el que más falla)
- Minutos: 18 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 17.9 esperados (titular, ±5.2).
- ✅ Forma: 3.8 en sus últimos 5, 4.5 esta temporada (18 partidos), 2.8 la temporada pasada (línea 6.5).
- ➖ Cómo produce rebotes: defensivos 3.4 = captura el 20.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 37% del partido; ofensivos 1.4 = 7.9% de los fallos de su equipo × 47.9.
- ✅ Defensa: el rival concede -3% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias +9%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Rebotes **4.8** (por componentes 4.8 · por tasa por minuto y defensa rival 4.8): defensivos 3.4 = captura el 20.3% de los fallos del rival en pista × 44.1 fallos esperados del rival (liga 47.0) × 37% del partido; ofensivos 1.4 = 7.9% de los fallos de su equipo × 47.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 18.6 | 18.3 | 15.2 | 11.2 | 12.0 |
| Rebotes | 3.8 | 5.1 | 4.5 | 2.8 | 4.0 |
| % de los fallos del rival que captura | 18.3% | 22.8% | 22.1% | 16.6% | 18.2% |
| % de los fallos de su equipo que captura | 4.7% | 7.6% | 8.7% | 9.1% | 20.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +9%, vs defensa débil +1%; rebotes: vs defensa fuerte +3%, vs defensa media -6%, vs defensa débil +2%; asistencias: vs defensa fuerte -20%, vs defensa media +24%, vs defensa débil +17%; triples: vs defensa fuerte -14%, vs defensa media +37%, vs defensa débil -15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 47% | 69% | 67% | 70% |
| triple frontal | 21% | 29% | 35% | 35% |
| triple de esquina | 20% | 38% | 38% | 36% |
| pintura | 10% | 33% | 45% | 46% |
| media distancia | 1% | 39% | 41% | 40% |

## Charlotte Hornets @ Boston Celtics

Diferencia esperada: Boston Celtics por 11.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Dennis Schroder (Out); Kon Knueppel (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 24.1 | 25.8 | +0% | 7.1 | -0.1" |
| CHA | Naz Reid | 18.0 | 19.2 | -4% | 8.0 | -2.4" |
| CHA | Moussa Diabate | 9.9 | 10.0 | -4% | 10.2 | +1.7" |
| CHA | Brandon Miller | 18.6 | 17.0 | -4% | 4.3 | -1.3" |
| BOS | Derrick White | 12.2 | 12.0 | -1% | 3.3 | +0.4" |
| BOS | Paul George | 17.0 | 17.7 | +0% | 4.6 | -0.1" |
| BOS | Payton Pritchard | 13.1 | 12.4 | -1% | 3.2 | -1.6" |
| CHA | Grayson Allen | 13.3 | 14.5 | -5% | 3.0 | -1.2" |
| CHA | Coby White | 17.8 | 19.0 | -5% | 3.2 | -0.2" |
| BOS | Neemias Queta | 10.9 | 11.7 | -3% | 7.4 | +1.6" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Moussa Diabate: más de 1.5 asistencias** | **67%** | 71% | 60% | 2.5 ± 1.6 | 10/10 | 14/16 | 5, 0, 6 | 1.56 (64%) |
| **Derrick White: más de 0.5 robos** | **65%** | 69% | 59% | 1.1 ± 1.1 | 7/10 | 16/20 | 1, 1, 1 | 1.60 (62%) |
| **Moussa Diabate: más de 6.5 puntos** | **65%** | 74% | 52% | 9.9 ± 4.5 | 9/10 | 13/16 | 2, 4, 9 | 1.80 (56%) |
| **Neemias Queta: menos de 2.5 asistencias** | **63%** | 64% | 61% | 2.0 ± 1.5 | 5/10 | 13/20 | 1, 3, 1, 0 | 1.53 (66%) |
| **Jayson Tatum: más de 0.5 robos** | **62%** | 61% | 65% | 1.0 ± 1.1 | 6/10 | 11/19 | 1, 1, 0 | 1.47 (68%) |
| **Baylor Scheierman: más de 2.5 rebotes** ⚠️ suplente | **62%** | 64% | 58% | 3.4 ± 2.0 | 7/10 | 15/21 | 4, 2, 1, 4 | 1.60 (63%) |
| **Coby White: menos de 4.5 asistencias** | **61%** | 65% | 57% | 4.0 ± 2.7 | 7/10 | 9/12 | 1, 1, 6, 7, 3 | 1.65 (61%) |
| **Baylor Scheierman: menos de 1.5 triples** ⚠️ suplente | **61%** | 60% | 63% | 1.3 ± 1.2 | 5/10 | 12/21 | 1, 1, 3, 1 | 1.48 (68%) |

### Fichas de los jugadores destacados

#### Moussa Diabate (aleros/ala-pívots) vs Boston Celtics

- Minutos esperados: **31.6** (± 4.3); 91 partidos en la base.
- Dennis Schroder ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Moussa Diabate: más de 1.5 asistencias** (67%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Boston Celtics contra aleros/ala-pívots en asistencias: -9% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 31.6 minutos esperados)

En corto:

- La pasó en 14 de 16 esta temporada (falló con 1, 1)
- Con 28+ minutos (hoy se esperan 32): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 13 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 10 de 12, con 3.2 de media (últimos 60 partidos)
- El rival es #28 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Asistencias esperadas: 3.0 por partido si sus compañeros metieran lo normal (tiene 2.6; con él en pista metieron el 86% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +8.0%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 31.6 esperados (titular, ±4.3).
- ✅ Forma: 3.0 en sus últimos 5, 2.4 esta temporada (16 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 11.6% de las canastas de sus compañeros en pista × 19.2 canastas de compañeros esperadas (su equipo 35.6 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -9% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -9%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 0, 6 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Dennis Schroder ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Asistencias **2.5** (por componentes 2.2 · por tasa por minuto y defensa rival 2.3): asiste el 11.6% de las canastas de sus compañeros en pista × 19.2 canastas de compañeros esperadas (su equipo 35.6 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.2 | 31.0 | 30.5 | 26.1 | 29.0 |
| Asistencias | 3.0 | 2.6 | 2.4 | 1.9 | 3.7 |
| % de las canastas de compañeros que asiste | 12.7% | 12.7% | 11.8% | 9.4% | 16.5% |
| Pérdidas por jugada | 20.8% | 20.6% | 21.6% | 14.3% | 13.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -16%, vs defensa media +3%, vs defensa débil +12%; rebotes: vs defensa fuerte -3%, vs defensa media -12%, vs defensa débil +10%; asistencias: vs defensa fuerte +13%, vs defensa media +6%, vs defensa débil -16%; triples: vs defensa fuerte +165%, vs defensa media -100%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 75% | 72% | 67% | 66% |
| pintura | 22% | 38% | 45% | 43% |
| media distancia | 2% | 38% | 41% | 42% |
| triple frontal | 1% | 34% | 35% | 35% |
| triple de esquina | 0% | 39% | 38% | 36% |

#### Derrick White (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **28.8** (± 3.4); 104 partidos en la base.
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Derrick White: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra bases/escoltas en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.1 robos?** (línea 0.5; 28.8 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 15 de 17, con 1.2 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.1 balones por partido con él en pista y robó el 8%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 28.8 esperados (titular, ±3.4).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (20 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.4% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.2): roba el 11.4% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.6 | 29.8 | 29.8 | 34.2 | 30.3 |
| Robos | 1.2 | 0.9 | 1.1 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 9.8% | 8.1% | 11.3% | 13.2% | 13.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -3%, vs defensa débil +4%; rebotes: vs defensa fuerte -5%, vs defensa media -9%, vs defensa débil +9%; asistencias: vs defensa fuerte -13%, vs defensa media -12%, vs defensa débil +26%; triples: vs defensa fuerte -7%, vs defensa media +7%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 31% | 35% | 37% |
| pintura | 23% | 44% | 45% | 44% |
| media distancia | 11% | 42% | 41% | 38% |
| bajo el aro | 10% | 69% | 67% | 68% |
| triple de esquina | 8% | 38% | 38% | 38% |

#### Neemias Queta (pívots) vs Charlotte Hornets

- Minutos esperados: **25.1** (± 5.1); 103 partidos en la base.
- Su prop más probable hoy: **Neemias Queta: menos de 2.5 asistencias** (63%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Charlotte Hornets contra pívots en asistencias: -3% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 2.0 asistencias?** (línea 2.5; 25.1 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 3, 4, 3, 3)
- Con 21+ minutos (hoy se esperan 25): 4 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 7 de 10 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 8 de 14, con 2.1 de media (últimos 60 partidos)
- El rival es #17 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Asistencias esperadas: 2.4 por partido si sus compañeros metieran lo normal (tiene 2.3; con él en pista metieron el 96% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +2.1%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Minutos: 25 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 25.1 esperados (titular, ±5.1).
- ✅ Forma: 2.2 en sus últimos 5, 1.9 esta temporada (20 partidos), 1.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 11.0% de las canastas de sus compañeros en pista × 16.6 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de asistencias por minuto a pívots (defensa media); ajuste aplicado -3%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 3, 1, 0 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.

- Asistencias **2.0** (por componentes 1.8 · por tasa por minuto y defensa rival 2.0): asiste el 11.0% de las canastas de sus compañeros en pista × 16.6 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.0 | 25.5 | 23.6 | 25.0 | 21.2 |
| Asistencias | 2.2 | 2.3 | 1.9 | 1.6 | 1.2 |
| % de las canastas de compañeros que asiste | 12.4% | 12.9% | 11.5% | 8.0% | 8.2% |
| Pérdidas por jugada | 29.4% | 24.4% | 18.7% | 11.6% | 9.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -0%, vs defensa débil +10%; rebotes: vs defensa fuerte -10%, vs defensa media +3%, vs defensa débil +6%; asistencias: vs defensa fuerte -6%, vs defensa media -13%, vs defensa débil +23%; triples: vs defensa fuerte +35%, vs defensa media +66%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 62% | 73% | 67% | 68% |
| pintura | 32% | 50% | 45% | 44% |
| media distancia | 3% | 36% | 41% | 38% |
| triple de esquina | 2% | 45% | 38% | 38% |
| triple frontal | 1% | 31% | 35% | 37% |

#### Jayson Tatum (aleros/ala-pívots) vs Charlotte Hornets

- Minutos esperados: **33.9** (± 3.0); 41 partidos en la base.
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Jayson Tatum: más de 0.5 robos** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra aleros/ala-pívots en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.0 robos?** (línea 0.5; 33.9 minutos esperados)

En corto:

- La pasó en 11 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 13 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 11 de 17, con 1.3 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.2 balones por partido con él en pista y robó el 11%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.0).
- ✅ Forma: 1.8 en sus últimos 5, 1.0 esta temporada (19 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.9% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -7% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -7%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 10.9% de las pérdidas del rival en pista × 14.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.4 | 35.0 | 34.4 | 33.6 | 33.0 |
| Robos | 1.8 | 1.2 | 1.0 | 1.3 | 0.7 |
| % de las pérdidas del rival que roba | 15.8% | 10.7% | 8.8% | 19.3% | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +7%; rebotes: vs defensa fuerte -13%, vs defensa media -6%, vs defensa débil +13%; asistencias: vs defensa fuerte +9%, vs defensa media -18%, vs defensa débil +12%; triples: vs defensa fuerte -35%, vs defensa media +10%, vs defensa débil +20%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 33% | 35% | 37% |
| bajo el aro | 24% | 65% | 67% | 68% |
| media distancia | 16% | 41% | 41% | 38% |
| pintura | 15% | 39% | 45% | 44% |
| triple de esquina | 4% | 34% | 38% | 38% |

#### Baylor Scheierman (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **17.9** (± 3.9); 105 partidos en la base.
- partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Baylor Scheierman: más de 2.5 rebotes** (62%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Charlotte Hornets contra bases/escoltas en rebotes: -1% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 3.4 rebotes?** (línea 2.5; 17.9 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 2, 1, 1, 1)
- Con 14+ minutos (hoy se esperan 18): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 5 de 8 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 14+ minutos: 14 de 17, con 4.3 de media (últimos 60 partidos)
- El rival es #19 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- El rival es #29 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #30 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 18.4 tiros fallados del rival y 19.7 de su equipo por partido; se queda el 12% y el 7%; el rival falla 51.7 tiros por partido (#2 de 30, #1 = el que más falla)
- Minutos: 18 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 17.9 esperados (suplente, ±3.9).
- ✅ Forma: 3.8 en sus últimos 5, 3.7 esta temporada (21 partidos), 4.1 la temporada pasada (línea 2.5).
- ➖ Cómo produce rebotes: defensivos 2.4 = captura el 13.1% de los fallos del rival en pista × 50.1 fallos esperados del rival (liga 47.0) × 37% del partido; ofensivos 0.9 = 5.4% de los fallos de su equipo × 46.8.
- ➖ Defensa: el rival concede -1% de rebotes por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ✅ Altura: mide 6'6", 2.4 pulgadas más que los bases/escoltas del rival (+0.8% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 4, 2, 1, 4 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Rebotes **3.4** (por componentes 3.4 · por tasa por minuto y defensa rival 3.4): defensivos 2.4 = captura el 13.1% de los fallos del rival en pista × 50.1 fallos esperados del rival (liga 47.0) × 37% del partido; ofensivos 0.9 = 5.4% de los fallos de su equipo × 46.8.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.0 | 17.4 | 18.7 | 18.2 | 21.0 |
| Rebotes | 3.8 | 3.6 | 3.7 | 3.4 | 2.8 |
| % de los fallos del rival que captura | 14.0% | 12.0% | 13.2% | 14.6% | 8.8% |
| % de los fallos de su equipo que captura | 7.3% | 7.1% | 6.0% | 4.1% | 4.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +9%, vs defensa media -3%, vs defensa débil -10%; rebotes: vs defensa fuerte +3%, vs defensa media -11%, vs defensa débil +7%; asistencias: vs defensa fuerte -1%, vs defensa media -6%, vs defensa débil +6%; triples: vs defensa fuerte -0%, vs defensa media -1%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 46% | 37% | 35% | 37% |
| triple de esquina | 24% | 42% | 38% | 38% |
| pintura | 15% | 46% | 45% | 44% |
| bajo el aro | 9% | 70% | 67% | 68% |
| media distancia | 7% | 40% | 41% | 38% |

## Orlando Magic @ Dallas Mavericks

Diferencia esperada: Dallas Mavericks por 1.5.

Parte de lesiones: Caleb Martin (Day-To-Day); Jonathan Isaac (Out); Marcus Sasser (Out); Paolo Banchero (Out); Dereck Lively II (Out); Tobi Lawal (Out); Izaiyah Nelson (Out); Tarik Biberovic (Out); Noah Penda (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| ORL | Franz Wagner | 24.4 | 27.9 | +2% | 6.6 | +1.9" |
| DAL | Cooper Flagg | 23.8 | 24.8 | +1% | 6.2 | -0.0" |
| ORL | Desmond Bane | 19.3 | 19.3 | +1% | 4.2 | +2.7" |
| ORL | Wendell Carter Jr. | 13.1 | 10.8 | +1% | 9.0 | -1.0" |
| DAL | Kyrie Irving | 19.9 | 19.8 | +0% | 3.8 | -3.0" |
| ORL | Anthony Black | 15.6 | 14.5 | +1% | 4.7 | +3.7" |
| ORL | Jalen Suggs | 13.8 | 9.4 | +1% | 5.0 | +1.7" |
| DAL | Zaccharie Risacher | 9.5 | 10.3 | +1% | 4.9 | -1.0" |
| DAL | P.J. Washington | 11.3 | 12.6 | +1% | 5.1 | -2.0" |
| DAL | Naji Marshall | 11.0 | 10.3 | +1% | 2.8 | -3.0" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Franz Wagner | **más de 4.5 rebotes** | **77%** | 1.30 | 6.6 | 9/10 |
| Anthony Black | **más de 2.5 asistencias** | **76%** | 1.32 | 4.4 | 8/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Anthony Black: más de 6.5 reb+ast** | **66%** | 74% | 53% | 9.2 ± 3.8 | 9/10 | 13/15 | 6 | 1.76 (57%) |
| **Zaccharie Risacher: más de 0.5 triples** | **65%** | 66% | 64% | 1.2 ± 1.1 | 8/10 | 14/20 | 0, 0, 3 | 1.47 (68%) |
| **Max Christie: menos de 12.5 pts+reb+ast** ⚠️ suplente | **64%** | 71% | 53% | 9.3 ± 6.3 | 7/10 | 11/17 | 22, 12 | 1.77 (57%) |
| **P.J. Washington: menos de 1.5 asistencias** | **64%** | 65% | 61% | 1.2 ± 1.1 | 7/10 | 11/18 | 1 | 1.53 (65%) |
| **Franz Wagner: menos de 1.5 triples** | **62%** | 62% | 61% | 1.3 ± 1.1 | 7/10 | 13/19 | 0 | 1.53 (66%) |
| **Max Christie: menos de 10.5 pts+reb** ⚠️ suplente | **61%** | 68% | 51% | 8.3 ± 5.7 | 7/10 | 11/17 | 19, 9 | 1.83 (55%) |
| **Franz Wagner: más de 5.5 rebotes** | **61%** | 65% | 56% | 6.6 ± 2.6 | 8/10 | 14/19 | 4 | 1.69 (59%) |
| **Anthony Black: más de 11.5 puntos** | **61%** | 67% | 52% | 15.6 ± 7.2 | 7/10 | 10/15 | 8 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Anthony Black (bases/escoltas) vs Dallas Mavericks

- Minutos esperados: **30.7** (± 7.1); 88 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +5%, asistencias -3%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Anthony Black: más de 6.5 reb+ast** (66%). Con 80% de probabilidad: más de 5.5 / menos de 12.5.
- Defensa de Dallas Mavericks contra bases/escoltas en reb+ast: +7% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 9.2 reb+ast?** (línea 6.5; 30.7 minutos esperados)

En corto:

- La pasó en 13 de 15 esta temporada (falló con 6, 3)
- Con 27+ minutos (hoy se esperan 31): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 7 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 13 de 14, con 8.9 de media (últimos 60 partidos)
- El rival es #1 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
- El rival es #3 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #5 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 30.0 tiros fallados del rival y 33.4 de su equipo por partido; se queda el 11% y el 4%; el rival falla 47.9 tiros por partido (#14 de 30, #1 = el que más falla)
- Su equipo no tiene a Paolo Banchero: más tiros y balón para él
- Minutos: 31 esperados (titular, ±7)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 30.7 esperados (titular, ±7.1).
- ✅ Forma: 8.2 en sus últimos 5, 9.9 esta temporada (15 partidos), 7.7 la temporada pasada (línea 6.5).
- ➖ Cómo produce rebotes: defensivos 3.4 = captura el 11.2% de los fallos del rival en pista × 45.9 fallos esperados del rival (liga 47.0) × 64% del partido; ofensivos 1.2 = 3.8% de los fallos de su equipo × 47.8.
- ➖ Cómo produce asistencias: asiste el 20.4% de las canastas de sus compañeros en pista × 21.1 canastas de compañeros esperadas (su equipo 41.7 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +8% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ✅ Altura: mide 6'7", 3.7 pulgadas más que los bases/escoltas del rival (+1.3% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 6 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +5%, asistencias -3%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Rebotes **4.7** (por componentes 4.5 · por tasa por minuto y defensa rival 4.7): defensivos 3.4 = captura el 11.2% de los fallos del rival en pista × 45.9 fallos esperados del rival (liga 47.0) × 64% del partido; ofensivos 1.2 = 3.8% de los fallos de su equipo × 47.8.
- Asistencias **4.4** (por componentes 4.2 · por tasa por minuto y defensa rival 4.5): asiste el 20.4% de las canastas de sus compañeros en pista × 21.1 canastas de compañeros esperadas (su equipo 41.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 33.6 | 31.9 | 29.6 | 24.0 |
| Rebotes | 4.0 | 4.6 | 4.8 | 3.8 | 3.0 |
| % de los fallos del rival que captura | 9.1% | 10.7% | 11.8% | 10.8% | 4.2% |
| % de los fallos de su equipo que captura | 5.6% | 4.2% | 4.3% | 2.5% | 7.7% |
| Asistencias | 4.2 | 5.2 | 5.1 | 3.5 | 3.0 |
| % de las canastas de compañeros que asiste | 18.9% | 21.8% | 23.1% | 16.2% | 14.7% |
| Pérdidas por jugada | 20.3% | 19.0% | 19.1% | 12.6% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -10%, vs defensa débil +11%; rebotes: vs defensa fuerte -3%, vs defensa media +4%, vs defensa débil +1%; asistencias: vs defensa fuerte -9%, vs defensa media -1%, vs defensa débil +12%; triples: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 27% | 33% | 35% | 35% |
| bajo el aro | 27% | 69% | 67% | 69% |
| pintura | 27% | 36% | 45% | 46% |
| triple de esquina | 12% | 38% | 38% | 36% |
| media distancia | 7% | 36% | 41% | 43% |

#### Zaccharie Risacher (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **25.0** (± 4.9); 90 partidos en la base.
- Su prop más probable hoy: **Zaccharie Risacher: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 triples?** (línea 0.5; 25.0 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 9 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 10 de 13, con 1.4 de media (últimos 60 partidos)
- El rival es #20 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (34% de sus tiros, 33% de acierto); el rival es #13 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 39% (33% de acierto), penetración 27% (65% de acierto), corte 12% (64% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 35%
- Minutos: 25 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 25.0 esperados (titular, ±4.9).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (20 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 5.2 por 36'; el rival concede -4% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 3 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.4 triples intentados (su ritmo 5.2 por 36'; el rival concede -4% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 23.3 | 24.2 | 21.8 | 16.3 |
| Triples anotados | 0.8 | 1.1 | 1.0 | 1.4 | 1.0 |
| Triples intentados | 2.8 | 3.3 | 3.4 | 3.8 | 2.7 |
| % triples | 28.6% | 33.3% | 29.4% | 36.5% | 37.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil +2%; rebotes: vs defensa fuerte -4%, vs defensa media -3%, vs defensa débil +8%; asistencias: vs defensa fuerte -5%, vs defensa media +17%, vs defensa débil -7%; triples: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 33% | 35% | 35% |
| bajo el aro | 34% | 65% | 67% | 68% |
| pintura | 13% | 42% | 45% | 45% |
| triple de esquina | 12% | 37% | 38% | 39% |
| media distancia | 7% | 38% | 41% | 43% |

#### Max Christie (bases/escoltas) vs Orlando Magic

- Minutos esperados: **15.3** (± 7.3); 94 partidos en la base.
- Su prop más probable hoy: **Max Christie: menos de 12.5 pts+reb+ast** (64%). Con 80% de probabilidad: más de 3.5 / menos de 14.5.
- Defensa de Orlando Magic contra bases/escoltas en pts+reb+ast: +0% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 9.3 pts+reb+ast?** (línea 12.5; 15.3 minutos esperados)

En corto:

- La pasó en 11 de 17 esta temporada (falló con 22, 21, 17, 18)
- Con 11+ minutos (hoy se esperan 15): 4 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 8 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 11+ minutos: 6 de 17, con 16.9 de media (últimos 60 partidos)
- El rival es #18 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 36% de acierto); el rival es #13 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (23% de sus tiros, 44% de acierto); el rival es #8 de 30 en acierto que deja ahí (39%, liga 38%)
- El rival es #7 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; +6% frente a la media)
- Puntería: en sus últimos 10 metió el 137% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): recibe y tira 61% (37% de acierto), creado 23% (38% de acierto), penetración 13% (67% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.16 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.8 tiros de campo y 0.9 libres esperados (1.13 puntos por tiro)
- Transición: el rival concede 13.2 puntos por partido al contraataque (#20 de 30, #1 = el que más); él anota 1.1 así por partido (ajuste aplicado -1.2%)
- Minutos: 15 esperados (suplente, ±7)

Razonamiento (1 factores a favor, 2 en contra):

- ❌ Minutos: 15.3 esperados (suplente, ±7.3).
- ❌ Forma: 13.6 en sus últimos 5, 10.5 esta temporada (17 partidos), 17.1 la temporada pasada (línea 12.5).
- ➖ Cómo produce puntos: 4.8 tiros de campo (su ritmo 11.3 por 36'; el rival concede -3% de tiros) × 1.13 puntos por tiro [triple frontal 41% de sus tiros al 36% (rival concede 35%, liga 35%); triple de esquina 23% de sus tiros al 44% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 66% (rival concede 68%, liga 67%); pintura 14% de sus tiros al 42% (rival concede 45%, liga 45%)] + 0.9 tiros libres × 87%.
- ➖ Cómo produce rebotes: defensivos 1.9 = captura el 12.7% de los fallos del rival en pista × 47.8 fallos esperados del rival (liga 47.0) × 32% del partido; ofensivos 0.2 = 1.3% de los fallos de su equipo × 45.9.
- ➖ Cómo produce asistencias: asiste el 8.9% de las canastas de sus compañeros en pista × 10.7 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de puntos por minuto a bases/escoltas (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 22, 12 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- ⚠️ Alertas: suplente, minutos inestables.
- Puntos **6.1** (por componentes 6.2 · por tasa por minuto y defensa rival 6.4): 4.8 tiros de campo (su ritmo 11.3 por 36'; el rival concede -3% de tiros) × 1.13 puntos por tiro [triple frontal 41% de sus tiros al 36% (rival concede 35%, liga 35%); triple de esquina 23% de sus tiros al 44% (rival concede 39%, liga 38%); bajo el aro 16% de sus tiros al 66% (rival concede 68%, liga 67%); pintura 14% de sus tiros al 42% (rival concede 45%, liga 45%)] + 0.9 tiros libres × 87%.
- Rebotes **2.2** (por componentes 2.1 · por tasa por minuto y defensa rival 2.2): defensivos 1.9 = captura el 12.7% de los fallos del rival en pista × 47.8 fallos esperados del rival (liga 47.0) × 32% del partido; ofensivos 0.2 = 1.3% de los fallos de su equipo × 45.9.
- Asistencias **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): asiste el 8.9% de las canastas de sus compañeros en pista × 10.7 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.2 | 13.2 | 17.6 | 29.1 | 28.5 |
| Puntos | 10.2 | 6.4 | 6.7 | 12.3 | 10.0 |
| Tiros de campo intentados | 5.2 | 3.8 | 5.4 | 9.4 | 6.5 |
| % tiros de campo | 61.5% | 55.3% | 42.4% | 44.1% | 46.2% |
| Triples intentados | 4.0 | 2.9 | 3.9 | 5.8 | 6.0 |
| % triples | 55.0% | 48.3% | 36.4% | 40.4% | 41.7% |
| Tiros libres intentados | 1.6 | 0.8 | 0.7 | 1.8 | 1.5 |
| % tiros libres | 100.0% | 100.0% | 100.0% | 89.9% | 100.0% |
| Jugadas que usa por 36 min | 14.5 | 13.5 | 13.9 | 14.2 | 10.3 |
| Rebotes | 2.8 | 2.2 | 2.8 | 3.2 | 4.0 |
| % de los fallos del rival que captura | 13.8% | 15.4% | 14.5% | 10.2% | 15.4% |
| % de los fallos de su equipo que captura | 2.5% | 1.7% | 1.1% | 0.7% | 0.0% |
| Asistencias | 0.6 | 0.6 | 1.1 | 2.0 | 3.0 |
| % de las canastas de compañeros que asiste | 4.7% | 5.8% | 7.5% | 8.8% | 13.1% |
| Pérdidas por jugada | 14.5% | 16.2% | 15.6% | 10.9% | 12.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +5%, vs defensa débil -2%; rebotes: vs defensa fuerte -5%, vs defensa media +10%, vs defensa débil -4%; asistencias: vs defensa fuerte +8%, vs defensa media -14%, vs defensa débil +3%; triples: vs defensa fuerte -1%, vs defensa media -2%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 36% | 35% | 35% |
| triple de esquina | 23% | 44% | 38% | 39% |
| bajo el aro | 16% | 66% | 67% | 68% |
| pintura | 14% | 42% | 45% | 45% |
| media distancia | 6% | 40% | 41% | 43% |

#### P.J. Washington (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **24.4** (± 3.8); 74 partidos en la base.
- Su prop más probable hoy: **P.J. Washington: menos de 1.5 asistencias** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en asistencias: -4% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 asistencias?** (línea 1.5; 24.4 minutos esperados)

En corto:

- La pasó en 11 de 18 esta temporada (falló con 2, 2, 4, 3)
- Con 20+ minutos (hoy se esperan 24): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 11 de 24, con 1.8 de media (últimos 60 partidos)
- El rival es #23 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- Asistencias esperadas: 1.2 por partido si sus compañeros metieran lo normal (tiene 1.2; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.8%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- Minutos: 24 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 24.4 esperados (titular, ±3.8).
- ❌ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (18 partidos), 1.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 6.9% de las canastas de sus compañeros en pista × 16.5 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -4% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -4%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Asistencias **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): asiste el 6.9% de las canastas de sus compañeros en pista × 16.5 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 25.6 | 29.7 | 30.9 | 33.0 |
| Asistencias | 1.8 | 1.2 | 1.3 | 1.8 | 1.0 |
| % de las canastas de compañeros que asiste | 10.0% | 6.2% | 5.7% | 7.6% | 4.2% |
| Pérdidas por jugada | 9.8% | 10.7% | 11.0% | 11.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +7%, vs defensa débil +3%; rebotes: vs defensa fuerte -7%, vs defensa media -9%, vs defensa débil +17%; asistencias: vs defensa fuerte +17%, vs defensa media -9%, vs defensa débil -16%; triples: vs defensa fuerte -6%, vs defensa media +18%, vs defensa débil -21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 27% | 45% | 45% | 45% |
| triple frontal | 26% | 31% | 35% | 35% |
| bajo el aro | 25% | 64% | 67% | 68% |
| triple de esquina | 17% | 37% | 38% | 39% |
| media distancia | 5% | 36% | 41% | 43% |

#### Franz Wagner (aleros/ala-pívots) vs Dallas Mavericks

- Minutos esperados: **35.3** (± 3.0); 59 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +0%, triples -2%, asistencias -7%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Franz Wagner: menos de 1.5 triples** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Dallas Mavericks contra aleros/ala-pívots en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.3 triples?** (línea 1.5; 35.3 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 2, 3, 3, 3)
- Con 31+ minutos (hoy se esperan 35): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 13 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 5 de 10, con 1.7 de media (últimos 60 partidos)
- El rival es #17 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 30% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 60% (55% de acierto), creado 15% (28% de acierto), recibe y tira 14% (37% de acierto); en penetración el rival es #5 de 30 en lo que deja (#1 = el que más; 1.13 puntos por tiro frente a 1.08 de media)
- Oportunidades: 4.5 triples intentados esperados al 30%
- Su equipo no tiene a Paolo Banchero: más tiros y balón para él
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 35.3 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.5 triples intentados (su ritmo 4.7 por 36'; el rival concede -3% de triples en su reparto) × 30% esperado.
- ➖ Defensa: el rival concede -1% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Altura: mide 6'10", 1.9 pulgadas más que los aleros/ala-pívots del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +0%, triples -2%, asistencias -7%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Paolo Banchero: más tiros para él.
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): 4.5 triples intentados (su ritmo 4.7 por 36'; el rival concede -3% de triples en su reparto) × 30% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.6 | 36.0 | 36.2 | 29.9 | 17.0 |
| Triples anotados | 0.8 | 1.2 | 1.2 | 1.3 | 0.0 |
| Triples intentados | 3.6 | 4.7 | 4.7 | 3.8 | 3.0 |
| % triples | 22.2% | 25.5% | 24.4% | 33.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -2%, vs defensa débil +10%; rebotes: vs defensa fuerte +5%, vs defensa media +4%, vs defensa débil -8%; asistencias: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +2%; triples: vs defensa fuerte -12%, vs defensa media +2%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 38% | 45% | 45% | 46% |
| bajo el aro | 28% | 71% | 67% | 69% |
| triple frontal | 20% | 30% | 35% | 35% |
| media distancia | 9% | 37% | 41% | 43% |
| triple de esquina | 5% | 32% | 38% | 36% |

## New York Knicks @ Milwaukee Bucks

Diferencia esperada: New York Knicks por 8.5.

Parte de lesiones: Jordan Clarkson (Out); Josh Hart (Out); Myles Turner (Out); Jaime Jaquez Jr. (Day-To-Day); Kasparas Jakucionis (Out); Andre Drummond (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NY | OG Anunoby | 17.6 | 15.6 | +2% | 6.0 | -1.1" |
| MIL | Tyler Herro | 21.6 | 22.6 | -4% | 3.9 | +1.3" |
| NY | Jalen Brunson | 26.7 | 25.8 | +2% | 4.0 | -2.4" |
| NY | Landry Shamet | 11.3 | 12.7 | +3% | 3.3 | +0.6" |
| NY | Mikal Bridges | 10.8 | 13.1 | +2% | 5.4 | +1.6" |
| NY | Karl-Anthony Towns | 21.7 | 22.1 | +1% | 12.4 | +0.6" |
| MIL | Jaime Jaquez Jr. | 14.4 | 13.7 | -3% | 4.9 | -1.7" |
| MIL | Ryan Rollins | 15.8 | 12.2 | -4% | 4.5 | -0.7" |
| MIL | Kyle Kuzma | 12.5 | 14.0 | -3% | 4.3 | +0.3" |
| MIL | Kel'el Ware | 13.2 | 12.5 | -7% | 8.4 | +0.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Mikal Bridges: más de 3.5 rebotes** | **64%** | 71% | 53% | 5.4 ± 2.4 | 5/10 | 10/21 | 5, 0, 4, 11 | 1.75 (57%) |
| **Mikal Bridges: más de 6.5 reb+ast** | **64%** | 71% | 53% | 9.2 ± 3.2 | 5/10 | 9/21 | 6, 6, 6, 17 | 1.75 (57%) |
| **Ryan Rollins: más de 1.5 triples** | **62%** | 63% | 61% | 2.7 ± 2.0 | 5/10 | 10/20 | 4, 2, 3, 4 | 1.53 (65%) |
| **Kel'el Ware: menos de 1.5 triples** ⚠️ suplente | **61%** | 62% | 61% | 1.4 ± 1.2 | 6/10 | 16/22 | 0, 5, 1, 1, 1 | 1.56 (64%) |
| **Kyle Kuzma: menos de 7.5 reb+ast** | **61%** | 65% | 56% | 6.5 ± 2.8 | 6/10 | 11/20 | 8, 6, 7, 6 | 1.69 (59%) |
| **Ryan Rollins: menos de 5.5 asistencias** | **61%** | 65% | 54% | 4.6 ± 2.4 | 6/10 | 13/20 | 2, 4, 6, 4 | 1.73 (58%) |
| **Jalen Brunson: menos de 10.5 reb+ast** | **61%** | 65% | 54% | 9.4 ± 3.2 | 7/10 | 16/21 | 6, 10, 6, 7 | 1.73 (58%) |
| **Karl-Anthony Towns: menos de 4.5 asistencias** | **61%** | 63% | 57% | 3.8 ± 2.1 | 4/10 | 12/20 | 3, 1, 4, 1 | 1.65 (61%) |

### Fichas de los jugadores destacados

#### Mikal Bridges (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **32.5** (± 3.4); 120 partidos en la base.
- sin Josh Hart (19 partidos): 32.8 min vs 32.0 con él; pts -14%/min, reb +25%/min, ast +15%/min
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Mikal Bridges: más de 3.5 rebotes** (64%). Con 80% de probabilidad: más de 2.5 / menos de 7.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en rebotes: +7% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 5.4 rebotes?** (línea 3.5; 32.5 minutos esperados)

En corto:

- La pasó en 10 de 21 esta temporada (falló con 2, 3, 2, 3)
- Con 28+ minutos (hoy se esperan 32): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 5 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 9 de 15, con 3.9 de media (últimos 60 partidos)
- El rival es #3 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #6 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #7 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 31.1 tiros fallados del rival y 29.5 de su equipo por partido; se queda el 11% y el 3%; el rival falla 50.1 tiros por partido (#3 de 30, #1 = el que más falla)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.4).
- ✅ Forma: 4.6 en sus últimos 5, 3.7 esta temporada (21 partidos), 3.1 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 3.8 = captura el 9.8% de los fallos del rival en pista × 46.2 fallos esperados del rival (liga 47.0) × 68% del partido; ofensivos 1.3 = 3.2% de los fallos de su equipo × 46.9.
- ✅ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ✅ Altura: mide 6'6", 1.6 pulgadas más que los bases/escoltas del rival (+0.6% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 0, 4, 11 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Josh Hart (19 partidos): 32.8 min vs 32.0 con él; pts -14%/min, reb +25%/min, ast +15%/min.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Rebotes **5.4** (por componentes 5.1 · por tasa por minuto y defensa rival 5.6): defensivos 3.8 = captura el 9.8% de los fallos del rival en pista × 46.2 fallos esperados del rival (liga 47.0) × 68% del partido; ofensivos 1.3 = 3.2% de los fallos de su equipo × 46.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 31.8 | 27.9 | 33.0 | 29.2 |
| Rebotes | 4.6 | 4.3 | 3.7 | 3.7 | 5.0 |
| % de los fallos del rival que captura | 10.4% | 11.3% | 9.7% | 8.8% | 14.6% |
| % de los fallos de su equipo que captura | 3.1% | 2.7% | 3.6% | 2.7% | 5.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -1%, vs defensa débil +7%; rebotes: vs defensa fuerte +0%, vs defensa media -15%, vs defensa débil +10%; asistencias: vs defensa fuerte -13%, vs defensa media -7%, vs defensa débil +26%; triples: vs defensa fuerte -6%, vs defensa media +10%, vs defensa débil -3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 22% | 34% | 35% | 36% |
| bajo el aro | 22% | 75% | 67% | 68% |
| pintura | 20% | 46% | 45% | 42% |
| triple de esquina | 20% | 38% | 38% | 39% |
| media distancia | 16% | 46% | 41% | 43% |

#### Ryan Rollins (bases/escoltas) vs New York Knicks

- Minutos esperados: **29.2** (± 6.5); 94 partidos en la base.
- sin Myles Turner (9 partidos): 30.2 min vs 30.6 con él; pts +11%/min
- Su prop más probable hoy: **Ryan Rollins: más de 1.5 triples** (62%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de New York Knicks contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.7 triples?** (línea 1.5; 29.2 minutos esperados)

En corto:

- La pasó en 10 de 20 esta temporada (falló con 0, 0, 0, 1)
- Con 25+ minutos (hoy se esperan 29): 3 de 6 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 11 de 17, con 2.4 de media (últimos 60 partidos)
- El rival es #21 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (34% de sus tiros, 39% de acierto); el rival es #25 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): creado 34% (37% de acierto), penetración 34% (44% de acierto), recibe y tira 26% (44% de acierto); en creado el rival es #29 de 30 en lo que deja (#1 = el que más; 0.85 puntos por tiro frente a 0.93 de media)
- Oportunidades: 7.2 triples intentados esperados al 38%
- El rival no tiene a Josh Hart (0.8 triples por partido)
- Minutos: 29 esperados (titular, ±6)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 29.2 esperados (titular, ±6.5).
- ✅ Forma: 2.8 en sus últimos 5, 1.8 esta temporada (20 partidos), 2.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 7.2 triples intentados (su ritmo 7.1 por 36'; el rival concede +7% de triples en su reparto) × 38% esperado.
- ❌ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 2, 3, 4 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ✅ Bajas del rival: sin Josh Hart (titular); +1.7% en esta estadística.
- ⚠️ sin Myles Turner (9 partidos): 30.2 min vs 30.6 con él; pts +11%/min.

- ⚠️ Alertas: minutos inestables.
- Triples **2.7** (por componentes 2.7 · por tasa por minuto y defensa rival 2.6): 7.2 triples intentados (su ritmo 7.1 por 36'; el rival concede +7% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.6 | 26.9 | 25.1 | 32.1 | 30.8 |
| Triples anotados | 2.8 | 2.1 | 1.8 | 2.5 | 3.2 |
| Triples intentados | 6.6 | 5.5 | 5.0 | 6.1 | 5.0 |
| % triples | 42.4% | 38.2% | 36.0% | 40.6% | 65.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -5%, vs defensa débil +4%; rebotes: vs defensa fuerte -10%, vs defensa media -1%, vs defensa débil +11%; asistencias: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil +1%; triples: vs defensa fuerte -0%, vs defensa media -6%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 39% | 35% | 34% |
| bajo el aro | 23% | 63% | 67% | 65% |
| pintura | 20% | 40% | 45% | 42% |
| media distancia | 13% | 43% | 41% | 39% |
| triple de esquina | 11% | 38% | 38% | 38% |

#### Kel'el Ware (pívots) vs New York Knicks

- Minutos esperados: **27.8** (± 4.5); 100 partidos en la base.
- sin Myles Turner (3 partidos): 26.0 min vs 19.3 con él; reb -8%/min, ast +11%/min
- Su prop más probable hoy: **Kel'el Ware: menos de 1.5 triples** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra pívots en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.4 triples?** (línea 1.5; 27.8 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 2, 2, 2, 2)
- Con 24+ minutos (hoy se esperan 28): 1 de 4 en sus últimos 15
- Hoy juega más que de costumbre (28 min frente a 23): con 24+ minutos, esta temporada y la pasada, la pasó 18 de 32 (56%)
- Contra las ~10 mejores defensas en triples a pívots: 10 de 12 (últimos 40 partidos)
- El rival es #12 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +2% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (27% de sus tiros, 33% de acierto); el rival es #25 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 31% (39% de acierto), palmeo 23% (52% de acierto), corte 20% (74% de acierto); en recibe y tira el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.8 triples intentados esperados al 35%
- El rival no tiene a Josh Hart (0.8 triples por partido)
- Minutos: 28 esperados (suplente, ±5)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 27.8 esperados (suplente, ±4.5).
- ✅ Forma: 1.4 en sus últimos 5, 0.9 esta temporada (22 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.8 triples intentados (su ritmo 4.5 por 36'; el rival concede +7% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede +2% de triples por minuto a pívots (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 5, 1, 1, 1 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Josh Hart (titular); +1.7% en esta estadística.
- ⚠️ sin Myles Turner (3 partidos): 26.0 min vs 19.3 con él; reb -8%/min, ast +11%/min.

- ⚠️ Alertas: suplente.
- Triples **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): 3.8 triples intentados (su ritmo 4.5 por 36'; el rival concede +7% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 23.2 | 20.2 | 22.4 | 28.0 |
| Triples anotados | 1.4 | 1.3 | 0.9 | 1.2 | 1.6 |
| Triples intentados | 2.8 | 2.7 | 2.7 | 3.1 | 2.4 |
| % triples | 50.0% | 48.1% | 32.2% | 39.0% | 66.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media +8%, vs defensa débil +13%; rebotes: vs defensa fuerte -7%, vs defensa media +7%, vs defensa débil +6%; asistencias: vs defensa fuerte -7%, vs defensa media +3%, vs defensa débil +7%; triples: vs defensa fuerte -11%, vs defensa media -6%, vs defensa débil +16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 49% | 68% | 67% | 65% |
| triple frontal | 27% | 33% | 35% | 34% |
| pintura | 14% | 36% | 45% | 42% |
| triple de esquina | 8% | 44% | 38% | 38% |
| media distancia | 2% | 35% | 41% | 39% |

#### Kyle Kuzma (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **29.0** (± 3.1); 89 partidos en la base.
- sin Myles Turner (7 partidos): 24.3 min vs 26.8 con él; pts -8%/min, reb -15%/min, ast -11%/min
- Su prop más probable hoy: **Kyle Kuzma: menos de 7.5 reb+ast** (61%). Con 80% de probabilidad: más de 3.5 / menos de 9.5.
- Defensa de New York Knicks contra aleros/ala-pívots en reb+ast: -3% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 6.5 reb+ast?** (línea 7.5; 29.0 minutos esperados)

En corto:

- La pasó en 11 de 20 esta temporada (falló con 11, 8, 8, 8)
- Con 25+ minutos (hoy se esperan 29): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 7 de 13, con 8.2 de media (últimos 60 partidos)
- El rival es #24 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #28 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #29 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Rebotes disponibles con él en pista (últimos 10): 29.0 tiros fallados del rival y 28.8 de su equipo por partido; se queda el 13% y el 3%; el rival falla 48.6 tiros por partido (#9 de 30, #1 = el que más falla)
- El rival no tiene a Josh Hart (12.0 reb+ast por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 29.0 esperados (titular, ±3.1).
- ➖ Forma: 7.2 en sus últimos 5, 7.5 esta temporada (20 partidos), 7.5 la temporada pasada (línea 7.5).
- ➖ Cómo produce rebotes: defensivos 3.4 = captura el 13.9% de los fallos del rival en pista × 46.9 fallos esperados del rival (liga 47.0) × 60% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 46.2.
- ➖ Cómo produce asistencias: asiste el 12.1% de las canastas de sus compañeros en pista × 17.9 canastas de compañeros esperadas (su equipo 37.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8, 6, 7, 6 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Josh Hart (titular); +0.8% en esta estadística.
- ⚠️ sin Myles Turner (7 partidos): 24.3 min vs 26.8 con él; pts -8%/min, reb -15%/min, ast -11%/min.

- ⚠️ Alertas: falla en partidos normales (6 de 20 esta temporada).
- Rebotes **4.3** (por componentes 4.2 · por tasa por minuto y defensa rival 4.3): defensivos 3.4 = captura el 13.9% de los fallos del rival en pista × 46.9 fallos esperados del rival (liga 47.0) × 60% del partido; ofensivos 0.9 = 3.6% de los fallos de su equipo × 46.2.
- Asistencias **2.2** (por componentes 1.9 · por tasa por minuto y defensa rival 2.2): asiste el 12.1% de las canastas de sus compañeros en pista × 17.9 canastas de compañeros esperadas (su equipo 37.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.4 | 28.5 | 27.9 | 26.2 | 25.2 |
| Rebotes | 5.0 | 4.6 | 5.2 | 4.5 | 4.5 |
| % de los fallos del rival que captura | 13.1% | 13.1% | 14.0% | 14.1% | 16.7% |
| % de los fallos de su equipo que captura | 2.6% | 2.8% | 3.6% | 3.3% | 2.3% |
| Asistencias | 2.2 | 2.0 | 2.4 | 2.7 | 2.2 |
| % de las canastas de compañeros que asiste | 9.4% | 9.8% | 11.7% | 13.5% | 13.7% |
| Pérdidas por jugada | 5.1% | 10.4% | 12.1% | 13.4% | 13.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -5%, vs defensa débil +3%; rebotes: vs defensa fuerte -3%, vs defensa media -12%, vs defensa débil +12%; asistencias: vs defensa fuerte -22%, vs defensa media -5%, vs defensa débil +32%; triples: vs defensa fuerte +2%, vs defensa media -12%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 69% | 67% | 65% |
| triple frontal | 27% | 33% | 35% | 34% |
| pintura | 20% | 41% | 45% | 42% |
| triple de esquina | 13% | 37% | 38% | 38% |
| media distancia | 6% | 39% | 41% | 39% |

#### Jalen Brunson (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **34.1** (± 3.0); 117 partidos en la base.
- sin Josh Hart (19 partidos): 34.9 min vs 35.3 con él; reb +21%/min, ast -6%/min
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Jalen Brunson: menos de 10.5 reb+ast** (61%). Con 80% de probabilidad: más de 6.5 / menos de 12.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en reb+ast: +5% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 9.4 reb+ast?** (línea 10.5; 34.1 minutos esperados)

En corto:

- La pasó en 16 de 21 esta temporada (falló con 11, 12, 12, 15)
- Con 30+ minutos (hoy se esperan 34): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 8 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 10 de 19, con 9.8 de media (últimos 60 partidos)
- El rival es #3 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #6 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #7 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 35.8 tiros fallados del rival y 33.4 de su equipo por partido; se queda el 7% y el 2%; el rival falla 50.1 tiros por partido (#3 de 30, #1 = el que más falla)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 34.1 esperados (titular, ±3.0).
- ✅ Forma: 8.8 en sus últimos 5, 9.0 esta temporada (21 partidos), 9.8 la temporada pasada (línea 10.5).
- ➖ Cómo produce rebotes: defensivos 3.0 = captura el 7.6% de los fallos del rival en pista × 46.2 fallos esperados del rival (liga 47.0) × 71% del partido; ofensivos 0.8 = 2.0% de los fallos de su equipo × 46.9.
- ➖ Cómo produce asistencias: asiste el 25.9% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 42.1 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ✅ Altura: mide 6'2", 2.4 pulgadas menos que los bases/escoltas del rival (-0.8% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 6, 10, 6, 7 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Josh Hart (19 partidos): 34.9 min vs 35.3 con él; reb +21%/min, ast -6%/min.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Rebotes **4.0** (por componentes 3.8 · por tasa por minuto y defensa rival 4.2): defensivos 3.0 = captura el 7.6% de los fallos del rival en pista × 46.2 fallos esperados del rival (liga 47.0) × 71% del partido; ofensivos 0.8 = 2.0% de los fallos de su equipo × 46.9.
- Asistencias **5.4** (por componentes 5.0 · por tasa por minuto y defensa rival 5.7): asiste el 25.9% de las canastas de sus compañeros en pista × 20.5 canastas de compañeros esperadas (su equipo 42.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 35.6 | 34.5 | 34.6 | 33.2 |
| Rebotes | 3.0 | 3.1 | 3.1 | 3.2 | 4.0 |
| % de los fallos del rival que captura | 7.1% | 6.7% | 6.9% | 8.4% | 14.4% |
| % de los fallos de su equipo que captura | 1.2% | 2.1% | 1.9% | 1.4% | 0.8% |
| Asistencias | 5.8 | 6.6 | 5.9 | 6.5 | 3.2 |
| % de las canastas de compañeros que asiste | 23.6% | 28.7% | 26.8% | 27.7% | 16.0% |
| Pérdidas por jugada | 10.6% | 9.8% | 8.1% | 9.5% | 6.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -6%, vs defensa débil +15%; rebotes: vs defensa fuerte +3%, vs defensa media -13%, vs defensa débil +6%; asistencias: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -2%; triples: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 36% | 35% | 36% |
| pintura | 28% | 46% | 45% | 42% |
| media distancia | 21% | 46% | 41% | 43% |
| bajo el aro | 16% | 61% | 67% | 68% |
| triple de esquina | 5% | 40% | 38% | 39% |

## Los Angeles Lakers @ New Orleans Pelicans

Diferencia esperada: Los Angeles Lakers por 8.5.

Parte de lesiones: Matisse Thybulle (Day-To-Day); Herbert Jones (Day-To-Day); Trey Murphy III (Day-To-Day); Bennedict Mathurin (Day-To-Day); Julian Reese (Day-To-Day); Yves Missi (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Luka Doncic | 35.5 | 32.0 | +4% | 6.1 | +4.0" |
| LAL | Austin Reaves | 24.4 | 24.0 | +4% | 3.9 | +1.0" |
| NO | Jeremiah Fears | 17.9 | 16.7 | +1% | 4.5 | -2.4" |
| NO | Zion Williamson | 22.5 | 24.6 | +1% | 6.0 | -2.2" |
| NO | Trey Murphy III | 17.9 | 17.5 | -0% | 5.1 | -0.2" |
| LAL | Walker Kessler | 15.0 | 12.3 | +5% | 12.1 | +4.0" |
| NO | Saddiq Bey | 16.3 | 14.9 | -1% | 5.0 | -0.2" |
| NO | Dejounte Murray | 14.1 | 13.0 | +1% | 4.3 | -1.4" |
| LAL | Jake LaRavia | 8.5 | 6.5 | -0% | 5.2 | -0.5" |
| LAL | Quentin Grimes | 12.9 | 14.7 | +3% | 2.9 | +0.0" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Walker Kessler | **más de 23.5 pts+reb+ast** | **75%** | 1.33 | 29.2 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Quentin Grimes: más de 1.5 asistencias** ⚠️ suplente | **68%** | 73% | 60% | 3.3 ± 2.2 | 6/10 | 12/19 | 3, 2 | 1.54 (65%) |
| **Austin Reaves: más de 1.5 triples** | **65%** | 67% | 61% | 2.5 ± 1.6 | 6/10 | 9/15 | 2, 4, 2 | 1.54 (65%) |
| **Herbert Jones: menos de 1.5 triples** | **63%** | 63% | 65% | 1.3 ± 1.2 | 6/10 | 15/21 | 0, 1, 1 | 1.44 (69%) |
| **Austin Reaves: menos de 4.5 rebotes** | **62%** | 65% | 58% | 3.9 ± 2.3 | 7/10 | 11/15 | 8, 5, 4 | 1.60 (62%) |
| **Derik Queen: menos de 0.5 triples** ⚠️ suplente | **62%** | 64% | 59% | 0.5 ± 0.9 | 6/10 | 14/22 | 0, 0, 0, 0 | 1.56 (64%) |
| **Jake LaRavia: más de 5.5 puntos** | **62%** | 68% | 53% | 8.5 ± 4.2 | 4/10 | 10/20 | 5, 5, 10, 6 | 1.77 (57%) |
| **Saddiq Bey: más de 6.5 reb+ast** ⚠️ suplente | **60%** | 65% | 54% | 7.8 ± 3.1 | 9/10 | 15/22 | 8, 14, 14 | 1.74 (58%) |
| **Saddiq Bey: más de 1.5 triples** ⚠️ suplente | **60%** | 62% | 58% | 2.2 ± 1.6 | 7/10 | 14/22 | 2, 3, 3 | 1.62 (62%) |

### Fichas de los jugadores destacados

#### Quentin Grimes (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **28.2** (± 6.2); 106 partidos en la base.
- Su prop más probable hoy: **Quentin Grimes: más de 1.5 asistencias** (68%). Con 80% de probabilidad: más de 0.5 / menos de 5.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en asistencias: +5% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 3.3 asistencias?** (línea 1.5; 28.2 minutos esperados)

En corto:

- La pasó en 12 de 19 esta temporada (falló con 0, 1, 1, 0)
- Con 24+ minutos (hoy se esperan 28): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 11 de 23 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 12 de 13, con 4.3 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 3.2 por partido si sus compañeros metieran lo normal (tiene 3.2; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.7%
- Oportunidades: asiste el 15% de las canastas de sus compañeros con él en pista
- Minutos: 28 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 28.2 esperados (suplente, ±6.2).
- ✅ Forma: 4.0 en sus últimos 5, 2.9 esta temporada (19 partidos), 2.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 14.7% de las canastas de sus compañeros en pista × 20.9 canastas de compañeros esperadas (su equipo 42.5 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +5% de asistencias por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: suplente, minutos inestables.
- Asistencias **3.3** (por componentes 3.1 · por tasa por minuto y defensa rival 3.4): asiste el 14.7% de las canastas de sus compañeros en pista × 20.9 canastas de compañeros esperadas (su equipo 42.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 30.3 | 28.3 | 28.5 | 21.0 |
| Asistencias | 4.0 | 3.2 | 2.9 | 3.1 | 2.5 |
| % de las canastas de compañeros que asiste | 20.2% | 15.4% | 14.2% | 14.4% | 15.5% |
| Pérdidas por jugada | 15.3% | 13.1% | 14.1% | 13.0% | 6.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +2%, vs defensa débil +1%; rebotes: vs defensa fuerte -4%, vs defensa media -0%, vs defensa débil +7%; asistencias: vs defensa fuerte -8%, vs defensa media -13%, vs defensa débil +23%; triples: vs defensa fuerte +6%, vs defensa media -13%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 34% | 35% | 34% |
| bajo el aro | 29% | 68% | 67% | 69% |
| triple de esquina | 13% | 40% | 38% | 37% |
| pintura | 12% | 40% | 45% | 48% |
| media distancia | 8% | 32% | 41% | 40% |

#### Austin Reaves (bases/escoltas) vs New Orleans Pelicans

- Minutos esperados: **36.2** (± 4.3); 72 partidos en la base.
- Su prop más probable hoy: **Austin Reaves: más de 1.5 triples** (65%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de New Orleans Pelicans contra bases/escoltas en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 2.5 triples?** (línea 1.5; 36.2 minutos esperados)

En corto:

- La pasó en 9 de 15 esta temporada (falló con 1, 1, 1, 1)
- Con 32+ minutos (hoy se esperan 36): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 12 de 16, con 2.4 de media (últimos 60 partidos)
- El rival es #3 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Su zona principal es triple frontal (36% de sus tiros, 36% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): creado 42% (47% de acierto), penetración 33% (49% de acierto), recibe y tira 20% (46% de acierto); en creado el rival es #13 de 30 en lo que deja (#1 = el que más; 0.94 puntos por tiro frente a 0.93 de media)
- Oportunidades: 6.8 triples intentados esperados al 36%
- Minutos: 36 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 36.2 esperados (titular, ±4.3).
- ✅ Forma: 3.2 en sus últimos 5, 2.5 esta temporada (15 partidos), 2.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 6.8 triples intentados (su ritmo 6.3 por 36'; el rival concede +6% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +9% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 4, 2 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Triples **2.5** (por componentes 2.4 · por tasa por minuto y defensa rival 2.5): 6.8 triples intentados (su ritmo 6.3 por 36'; el rival concede +6% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 36.0 | 35.7 | 34.8 | 38.7 |
| Triples anotados | 3.2 | 2.5 | 2.5 | 2.2 | 2.7 |
| Triples intentados | 6.8 | 6.4 | 6.1 | 6.4 | 6.7 |
| % triples | 47.1% | 39.1% | 41.8% | 35.0% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +1%, vs defensa débil +8%; rebotes: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +4%; asistencias: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +3%; triples: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 36% | 35% | 34% |
| pintura | 33% | 53% | 45% | 48% |
| bajo el aro | 18% | 69% | 67% | 69% |
| media distancia | 8% | 38% | 41% | 40% |
| triple de esquina | 5% | 41% | 38% | 37% |

#### Herbert Jones (aleros/ala-pívots) vs Los Angeles Lakers

- Minutos esperados: **29.2** (± 4.7); 77 partidos en la base.
- en el parte de lesiones: day-to-day
- Su prop más probable hoy: **Herbert Jones: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra aleros/ala-pívots en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.3 triples?** (línea 1.5; 29.2 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 4, 3, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 4 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 13 de 21 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 8 de 12, con 1.2 de media (últimos 60 partidos)
- El rival es #15 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +0% frente a la media)
- Su zona principal es triple frontal (33% de sus tiros, 32% de acierto); el rival es #22 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 46% (33% de acierto), penetración 29% (28% de acierto), creado 16% (39% de acierto); en recibe y tira el rival es #12 de 30 en lo que deja (#1 = el que más; 1.09 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.1 triples intentados esperados al 31%
- Minutos: 29 esperados (titular, ±5)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 29.2 esperados (titular, ±4.7).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.1 triples intentados (su ritmo 5.0 por 36'; el rival concede +2% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede +0% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.

- ⚠️ Alertas: en el parte de lesiones.
- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): 4.1 triples intentados (su ritmo 5.0 por 36'; el rival concede +2% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 28.5 | 25.5 | 28.4 | 34.0 |
| Triples anotados | 1.2 | 1.3 | 1.0 | 1.4 | 0.7 |
| Triples intentados | 3.4 | 4.0 | 3.2 | 4.6 | 6.0 |
| % triples | 35.3% | 32.5% | 30.9% | 30.9% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +1%, vs defensa débil +5%; rebotes: vs defensa fuerte +2%, vs defensa media +8%, vs defensa débil -14%; asistencias: vs defensa fuerte -10%, vs defensa media +14%, vs defensa débil -6%; triples: vs defensa fuerte -4%, vs defensa media -15%, vs defensa débil +29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 32% | 35% | 34% |
| bajo el aro | 27% | 55% | 67% | 71% |
| triple de esquina | 18% | 32% | 38% | 37% |
| pintura | 17% | 36% | 45% | 44% |
| media distancia | 5% | 37% | 41% | 42% |

#### Derik Queen (pívots) vs Los Angeles Lakers

- Minutos esperados: **22.8** (± 6.2); 103 partidos en la base.
- Su prop más probable hoy: **Derik Queen: menos de 0.5 triples** (62%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Los Angeles Lakers contra pívots en triples: -8% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 0.5 triples?** (línea 0.5; 22.8 minutos esperados)

En corto:

- La pasó en 14 de 22 esta temporada (falló con 1, 2, 4, 2)
- Con 19+ minutos (hoy se esperan 23): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 19+ minutos: 11 de 18, con 0.6 de media (últimos 60 partidos)
- El rival es #29 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Su zona principal es triple frontal (10% de sus tiros, 35% de acierto); el rival es #22 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 41% (51% de acierto), recibe y tira 19% (44% de acierto), palmeo 12% (69% de acierto); en penetración el rival es #19 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.08 de media)
- Oportunidades: 1.5 triples intentados esperados al 34%
- Minutos: 23 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 22.8 esperados (suplente, ±6.2).
- ❌ Forma: 0.6 en sus últimos 5, 0.6 esta temporada (22 partidos), 0.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.5 triples intentados (su ritmo 2.4 por 36'; el rival concede +2% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede -14% de triples por minuto a pívots (defensa fuerte); ajuste aplicado -8%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'9", 4.8 pulgadas menos que los pívots del rival (-1.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **0.5** (por componentes 0.5 · por tasa por minuto y defensa rival 0.6): 1.5 triples intentados (su ritmo 2.4 por 36'; el rival concede +2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 22.8 | 22.1 | 25.0 | 27.0 |
| Triples anotados | 0.6 | 0.9 | 0.6 | 0.3 | 0.0 |
| Triples intentados | 1.6 | 2.1 | 1.5 | 1.1 | 0.5 |
| % triples | 37.5% | 42.9% | 40.6% | 26.1% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +7%, vs defensa débil -2%; rebotes: vs defensa fuerte -4%, vs defensa media +1%, vs defensa débil +4%; asistencias: vs defensa fuerte -6%, vs defensa media -8%, vs defensa débil +10%; triples: vs defensa fuerte -15%, vs defensa media +12%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 45% | 62% | 67% | 71% |
| pintura | 31% | 40% | 45% | 44% |
| media distancia | 10% | 37% | 41% | 42% |
| triple frontal | 10% | 35% | 35% | 34% |
| triple de esquina | 4% | 32% | 38% | 37% |

#### Jake LaRavia (aleros/ala-pívots) vs New Orleans Pelicans

- Minutos esperados: **28.4** (± 4.8); 110 partidos en la base.
- Su prop más probable hoy: **Jake LaRavia: más de 5.5 puntos** (62%). Con 80% de probabilidad: más de 4.5 / menos de 12.5.
- Defensa de New Orleans Pelicans contra aleros/ala-pívots en puntos: -0% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 8.5 puntos?** (línea 5.5; 28.4 minutos esperados)

En corto:

- La pasó en 10 de 20 esta temporada (falló con 5, 5, 4, 4)
- Con 24+ minutos (hoy se esperan 28): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 7 de 12, con 7.8 de media (últimos 60 partidos)
- El rival es #18 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Su zona principal es bajo el aro (32% de sus tiros, 66% de acierto); el rival es #7 de 30 en acierto que deja ahí (69%, liga 67%)
- Su segunda zona es triple frontal (23% de sus tiros, 35% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #5 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +7% frente a la media)
- Puntería: en sus últimos 10 metió el 80% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 36% (47% de acierto), penetración 29% (46% de acierto), creado 10% (25% de acierto); en recibe y tira el rival es #20 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 6.6 tiros de campo y 1.7 libres esperados (1.10 puntos por tiro)
- Transición: el rival concede 16.1 puntos por partido al contraataque (#5 de 30, #1 = el que más); él anota 1.7 así por partido (ajuste aplicado +5.6%)
- Minutos: 28 esperados (titular, ±5)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 28.4 esperados (titular, ±4.8).
- ✅ Forma: 8.2 en sus últimos 5, 6.4 esta temporada (20 partidos), 7.3 la temporada pasada (línea 5.5).
- ➖ Cómo produce puntos: 6.6 tiros de campo (su ritmo 7.4 por 36'; el rival concede +1% de tiros) × 1.10 puntos por tiro [bajo el aro 32% de sus tiros al 66% (rival concede 69%, liga 67%); triple frontal 23% de sus tiros al 35% (rival concede 34%, liga 35%); triple de esquina 22% de sus tiros al 36% (rival concede 37%, liga 38%); pintura 21% de sus tiros al 41% (rival concede 48%, liga 45%)] + 1.7 tiros libres × 72%.
- ➖ Defensa: el rival concede -1% de puntos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -0%; en su zona principal (aro) el rival concede 69% (liga 67%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 5, 5, 10, 6 (2 de 4 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.

- Puntos **8.5** (por componentes 8.4 · por tasa por minuto y defensa rival 7.7): 6.6 tiros de campo (su ritmo 7.4 por 36'; el rival concede +1% de tiros) × 1.10 puntos por tiro [bajo el aro 32% de sus tiros al 66% (rival concede 69%, liga 67%); triple frontal 23% de sus tiros al 35% (rival concede 34%, liga 35%); triple de esquina 22% de sus tiros al 36% (rival concede 37%, liga 38%); pintura 21% de sus tiros al 41% (rival concede 48%, liga 45%)] + 1.7 tiros libres × 72%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.2 | 28.4 | 26.2 | 24.2 | 24.2 |
| Puntos | 8.2 | 6.5 | 6.4 | 7.8 | 6.5 |
| Tiros de campo intentados | 7.0 | 6.3 | 5.2 | 6.1 | 6.5 |
| % tiros de campo | 42.9% | 39.7% | 45.6% | 45.3% | 42.3% |
| Triples intentados | 3.4 | 2.6 | 2.4 | 2.8 | 2.8 |
| % triples | 35.3% | 30.8% | 42.6% | 32.0% | 27.3% |
| Tiros libres intentados | 1.4 | 0.9 | 1.1 | 1.8 | 0.5 |
| % tiros libres | 71.4% | 77.8% | 60.9% | 77.2% | 50.0% |
| Jugadas que usa por 36 min | 9.9 | 9.5 | 9.3 | 11.9 | 11.1 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +16%, vs defensa débil -8%; rebotes: vs defensa fuerte -2%, vs defensa media -2%, vs defensa débil +5%; asistencias: vs defensa fuerte +13%, vs defensa media -17%, vs defensa débil +4%; triples: vs defensa fuerte +9%, vs defensa media +10%, vs defensa débil -33%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 66% | 67% | 69% |
| triple frontal | 23% | 35% | 35% | 34% |
| triple de esquina | 22% | 36% | 38% | 37% |
| pintura | 21% | 41% | 45% | 48% |
| media distancia | 2% | 34% | 41% | 40% |

## Brooklyn Nets @ Oklahoma City Thunder

Diferencia esperada: Oklahoma City Thunder por 11.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Moritz Wagner (Out); Jaylin Williams (Out); Chet Holmgren (Out); Jalen Williams (Out); Cason Wallace (Out); Thomas Sorber (Out); Nolan Traore (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| OKC | Shai Gilgeous-Alexander | 31.0 | 34.0 | +0% | 4.0 | +0.5" |
| BKN | Julius Randle | 19.6 | 24.2 | -4% | 6.4 | +1.8" |
| BKN | Michael Porter Jr. | 18.8 | 17.4 | -3% | 7.2 | +2.8" |
| OKC | Ajay Mitchell | 18.0 | 15.5 | +1% | 3.9 | -1.5" |
| OKC | Isaiah Hartenstein | 10.1 | 9.1 | +4% | 11.1 | +1.7" |
| OKC | Jared McCain | 15.1 | 15.2 | +1% | 3.3 | -2.5" |
| OKC | Aday Mara | 12.4 | 12.5 | +4% | 8.0 | +4.7" |
| BKN | Day'Ron Sharpe | 10.1 | 11.8 | -6% | 8.1 | -3.0" |
| BKN | Mikel Brown Jr. | 12.6 | 12.2 | -3% | 2.1 | -0.0" |
| BKN | Noah Clowney | 9.0 | 10.6 | -3% | 4.4 | +2.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Shai Gilgeous-Alexander: menos de 1.5 robos** | **71%** | 76% | 62% | 1.0 ± 1.0 | 9/10 | 16/20 | 1, 3 | 1.46 (69%) |
| **Isaiah Hartenstein: más de 0.5 robos** | **71%** | 73% | 67% | 1.3 ± 1.2 | 7/10 | 14/21 | 2, 1 | 1.43 (70%) |
| **Day'Ron Sharpe: menos de 0.5 triples** | **69%** | 68% | 70% | 0.4 ± 0.6 | 7/10 | 14/20 | 0, 0 | 1.32 (76%) |
| **Keon Ellis: más de 0.5 asistencias** ⚠️ suplente | **66%** | 69% | 62% | 1.4 ± 1.3 | 7/10 | 14/19 | 1, 3, 0, 0, 0 | 1.50 (67%) |
| **Bennett Stirtz: más de 0.5 robos** | **66%** | 66% | 66% | 1.1 ± 1.1 | 7/10 | 11/21 | 2 | 1.44 (69%) |
| **Aday Mara: más de 8.5 puntos** | **65%** | 75% | 49% | 12.4 ± 4.6 | 10/10 | 11/16 | - | 1.92 (52%) |
| **Day'Ron Sharpe: más de 0.5 tapones** | **64%** | 65% | 62% | 1.0 ± 1.0 | 7/10 | 14/20 | 2, 1 | 1.53 (66%) |
| **Michael Porter Jr.: más de 0.5 robos** | **64%** | 64% | 64% | 1.0 ± 1.0 | 8/10 | 14/19 | 1, 2 | 1.48 (67%) |

### Fichas de los jugadores destacados

#### Shai Gilgeous-Alexander (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **35.0** (± 3.0); 103 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Shai Gilgeous-Alexander: menos de 1.5 robos** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 robos?** (línea 1.5; 35.0 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 2, 2, 2, 3)
- Con 31+ minutos (hoy se esperan 35): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 8 de 10, con 1.4 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 5%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 35.0 esperados (titular, ±3.0).
- ✅ Forma: 0.2 en sus últimos 5, 0.8 esta temporada (20 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 9.0% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 0.9): roba el 9.0% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.6 | 35.3 | 34.1 | 33.8 | 31.0 |
| Robos | 0.2 | 0.5 | 0.8 | 1.4 | 2.0 |
| % de las pérdidas del rival que roba | 2.1% | 5.0% | 7.9% | 12.0% | 13.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +8%; rebotes: vs defensa fuerte -4%, vs defensa media +21%, vs defensa débil -9%; asistencias: vs defensa fuerte -5%, vs defensa media +5%, vs defensa débil +2%; triples: vs defensa fuerte -11%, vs defensa media -13%, vs defensa débil +37%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| media distancia | 29% | 49% | 41% | 40% |
| pintura | 25% | 52% | 45% | 47% |
| triple frontal | 23% | 38% | 35% | 36% |
| bajo el aro | 23% | 69% | 67% | 69% |
| triple de esquina | 1% | 34% | 38% | 41% |

#### Isaiah Hartenstein (pívots) vs Brooklyn Nets

- Minutos esperados: **29.0** (± 3.9); 83 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Isaiah Hartenstein: más de 0.5 robos** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra pívots en robos: +15% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.3 robos?** (línea 0.5; 29.0 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 10 de 12, con 1.4 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.7 balones por partido con él en pista y robó el 13%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 29.0 esperados (titular, ±3.9).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.4% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +15% de robos por minuto a pívots (defensa débil); ajuste aplicado +15%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): roba el 13.4% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 28.6 | 26.3 | 24.1 | 28.5 |
| Robos | 1.2 | 1.0 | 1.0 | 1.0 | 1.5 |
| % de las pérdidas del rival que roba | 14.6% | 13.0% | 14.7% | 11.7% | 13.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media +2%, vs defensa débil +13%; rebotes: vs defensa fuerte -6%, vs defensa media -7%, vs defensa débil +11%; asistencias: vs defensa fuerte -14%, vs defensa media -1%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 51% | 72% | 67% | 69% |
| pintura | 40% | 46% | 45% | 47% |
| media distancia | 7% | 36% | 41% | 40% |
| triple frontal | 2% | 30% | 35% | 36% |
| triple de esquina | 1% | 35% | 38% | 41% |

#### Day'Ron Sharpe (pívots) vs Oklahoma City Thunder

- Minutos esperados: **26.3** (± 3.6); 82 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Day'Ron Sharpe: menos de 0.5 triples** (69%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Oklahoma City Thunder contra pívots en triples: -0% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 0.4 triples?** (línea 0.5; 26.3 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 1, 1, 2, 1)
- Con 22+ minutos (hoy se esperan 26): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 6 de 6, con 0.0 de media (últimos 60 partidos)
- El rival es #16 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (8% de sus tiros, 33% de acierto); el rival es #12 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): palmeo 28% (62% de acierto), corte 22% (70% de acierto), penetración 15% (50% de acierto); en palmeo el rival es #26 de 30 en lo que deja (#1 = el que más; 1.14 puntos por tiro frente a 1.17 de media)
- Oportunidades: 1.2 triples intentados esperados al 34%
- Minutos: 26 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 26.3 esperados (titular, ±3.6).
- ✅ Forma: 0.4 en sus últimos 5, 0.3 esta temporada (20 partidos), 0.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.2 triples intentados (su ritmo 1.5 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a pívots (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'10", 3.0 pulgadas menos que los pívots del rival (-1.0% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **0.4** (por componentes 0.4 · por tasa por minuto y defensa rival 0.4): 1.2 triples intentados (su ritmo 1.5 por 36'; el rival concede +7% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 25.4 | 24.6 | 18.7 | 27.5 |
| Triples anotados | 0.4 | 0.4 | 0.3 | 0.1 | 0.0 |
| Triples intentados | 0.6 | 0.9 | 1.0 | 0.6 | 0.0 |
| % triples | 66.7% | 44.4% | 35.0% | 23.1% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -10%, vs defensa débil +18%; rebotes: vs defensa fuerte -4%, vs defensa media +7%, vs defensa débil -0%; asistencias: vs defensa fuerte -17%, vs defensa media +7%, vs defensa débil +11%; triples: vs defensa fuerte +17%, vs defensa media -4%, vs defensa débil -12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 67% | 68% | 67% | 61% |
| pintura | 20% | 47% | 45% | 41% |
| triple frontal | 8% | 33% | 35% | 35% |
| triple de esquina | 5% | 34% | 38% | 39% |
| media distancia | 1% | 38% | 41% | 40% |

#### Keon Ellis (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **19.1** (± 5.8); 101 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Keon Ellis: más de 0.5 asistencias** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en asistencias: -5% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.4 asistencias?** (línea 0.5; 19.1 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 15+ minutos (hoy se esperan 19): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 8 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 15+ minutos: 10 de 14, con 1.2 de media (últimos 60 partidos)
- El rival es #23 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Asistencias esperadas: 1.3 por partido si sus compañeros metieran lo normal (tiene 1.4; con él en pista metieron el 110% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -2.6%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Minutos: 19 esperados (suplente, ±6)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 19.1 esperados (suplente, ±5.8).
- ✅ Forma: 1.8 en sus últimos 5, 1.7 esta temporada (19 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 11.4% de las canastas de sus compañeros en pista × 12.1 canastas de compañeros esperadas (su equipo 35.0 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -5% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 3, 0, 0, 0 (2 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Asistencias **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): asiste el 11.4% de las canastas de sus compañeros en pista × 12.1 canastas de compañeros esperadas (su equipo 35.0 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.2 | 16.8 | 19.5 | 19.0 | 18.8 |
| Asistencias | 1.8 | 1.4 | 1.7 | 0.9 | 0.8 |
| % de las canastas de compañeros que asiste | 11.6% | 10.4% | 11.8% | 6.0% | 5.7% |
| Pérdidas por jugada | 4.3% | 8.0% | 10.0% | 9.8% | 8.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -19%, vs defensa débil +14%; rebotes: vs defensa fuerte +1%, vs defensa media +7%, vs defensa débil -7%; asistencias: vs defensa fuerte -29%, vs defensa media +25%, vs defensa débil +9%; triples: vs defensa fuerte +4%, vs defensa media -7%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 36% | 35% | 35% |
| triple de esquina | 23% | 34% | 38% | 39% |
| bajo el aro | 15% | 74% | 67% | 61% |
| pintura | 13% | 47% | 45% | 41% |
| media distancia | 6% | 32% | 41% | 40% |

#### Bennett Stirtz (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **23.2** (± 5.3); 21 partidos en la base.
- Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Bennett Stirtz: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.1 robos?** (línea 0.5; 23.2 minutos esperados)

En corto:

- La pasó en 11 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 19+ minutos (hoy se esperan 23): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 2 de 7 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 19+ minutos: 2 de 4, con 1.2 de media (últimos 60 partidos)
- El rival es #9 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.1 balones por partido con él en pista y robó el 15%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.4 por partido)
- Minutos: 23 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 23.2 esperados (titular, ±5.3).
- ✅ Forma: 1.0 en sus últimos 5, 0.8 esta temporada (21 partidos) (línea 0.5).
- ➖ Cómo produce robos: roba el 14.0% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Chet Holmgren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 14.0% de las pérdidas del rival en pista × 16.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 21.5 | 19.7 | - | 27.0 |
| Robos | 1.0 | 1.1 | 0.8 | - | 2.0 |
| % de las pérdidas del rival que roba | 15.2% | 15.5% | 13.9% | - | 18.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -21%, vs defensa media +9%, vs defensa débil +1%; rebotes: vs defensa fuerte -21%, vs defensa media -44%, vs defensa débil +53%; asistencias: vs defensa fuerte -18%, vs defensa media -18%, vs defensa débil +25%; triples: vs defensa fuerte -16%, vs defensa media -25%, vs defensa débil +29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 54% | 41% | 35% | 36% |
| bajo el aro | 16% | 66% | 67% | 69% |
| triple de esquina | 13% | 46% | 38% | 41% |
| pintura | 13% | 42% | 45% | 47% |
| media distancia | 4% | 41% | 41% | 40% |

## Indiana Pacers @ Atlanta Hawks

Diferencia esperada: Atlanta Hawks por 6.5.

Parte de lesiones: CJ McCollum (Out); Jock Landale (Out); Tyrese Haliburton (Out); Ben Sheppard (Out); Mouhamed Gueye (Out); Asa Newell (Out); Henri Veesaar (Out); Johnny Furphy (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| IND | Aaron Nesmith | 14.3 | 9.4 | -2% | 4.4 | +0.2" |
| ATL | Jalen Johnson | 19.1 | 21.9 | +1% | 9.4 | +0.3" |
| ATL | Dyson Daniels | 10.2 | 8.2 | +3% | 8.4 | +2.5" |
| IND | Andrew Nembhard | 15.6 | 12.1 | -1% | 2.7 | -0.8" |
| ATL | Onyeka Okongwu | 13.8 | 14.5 | +1% | 8.5 | +2.3" |
| IND | Pascal Siakam | 21.2 | 23.1 | +1% | 5.8 | -0.4" |
| ATL | Nickeil Alexander-Walker | 19.3 | 19.5 | +3% | 3.4 | +0.5" |
| IND | Ivica Zubac | 13.3 | 11.3 | +1% | 11.6 | +1.0" |
| IND | Kelly Oubre Jr. | 13.6 | 15.9 | -2% | 4.2 | +3.2" |
| ATL | Luguentz Dort | 10.9 | 10.1 | +2% | 3.7 | -0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Pascal Siakam: más de 0.5 robos** | **65%** | 65% | 66% | 1.0 ± 1.0 | 6/10 | 13/20 | 2, 0, 0 | 1.44 (70%) |
| **Aaron Nesmith: más de 1.5 asistencias** | **64%** | 67% | 60% | 2.6 ± 1.7 | 6/10 | 10/18 | 1, 4, 1 | 1.59 (63%) |
| **Aaron Nesmith: más de 0.5 robos** | **63%** | 63% | 63% | 1.0 ± 1.0 | 6/10 | 10/18 | 0, 0, 1 | 1.50 (67%) |
| **Onyeka Okongwu: más de 0.5 tapones** | **63%** | 63% | 63% | 1.0 ± 1.0 | 7/10 | 13/20 | 0, 1, 2 | 1.51 (66%) |
| **Nickeil Alexander-Walker: más de 0.5 robos** | **63%** | 63% | 63% | 1.1 ± 1.1 | 5/10 | 13/20 | 4, 1, 3, 2 | 1.50 (67%) |
| **Kelly Oubre Jr.: más de 0.5 tapones** | **63%** | 64% | 60% | 1.0 ± 1.0 | 9/10 | 14/19 | 0, 1 | 1.59 (63%) |
| **Kingston Flemings: menos de 13.5 pts+reb** | **61%** | 68% | 52% | 11.4 ± 6.1 | 7/10 | 12/16 | - | 1.83 (55%) |
| **Ivica Zubac: menos de 2.5 asistencias** | **61%** | 62% | 60% | 2.4 ± 1.6 | 8/10 | 13/16 | 5, 1 | 1.55 (65%) |

### Fichas de los jugadores destacados

#### Pascal Siakam (aleros/ala-pívots) vs Atlanta Hawks

- Minutos esperados: **30.4** (± 3.0); 84 partidos en la base.
- sin Tyrese Haliburton, la estrella de su equipo (15 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -0%, asistencias +3%)
- sin Tyrese Haliburton (15 partidos): 32.0 min vs 32.0 con él
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Pascal Siakam: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra aleros/ala-pívots en robos: +10% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.0 robos?** (línea 0.5; 30.4 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 15 de 17, con 1.3 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 11%
- El rival es #19 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 30 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.4 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (20 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +10% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +10%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Tyrese Haliburton, la estrella de su equipo (15 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -0%, asistencias +3%).
- ⚠️ sin Tyrese Haliburton (15 partidos): 32.0 min vs 32.0 con él.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: segunda noche y no favorito.
- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 11.7% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 31.7 | 32.0 | 32.4 | 32.7 |
| Robos | 0.8 | 0.9 | 0.9 | 1.1 | 0.7 |
| % de las pérdidas del rival que roba | 11.4% | 11.2% | 11.3% | 13.2% | 8.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +5%, vs defensa débil -0%; rebotes: vs defensa fuerte -16%, vs defensa media +11%, vs defensa débil +9%; asistencias: vs defensa fuerte -15%, vs defensa media -8%, vs defensa débil +19%; triples: vs defensa fuerte -7%, vs defensa media +2%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 30% | 49% | 45% | 43% |
| bajo el aro | 28% | 69% | 67% | 67% |
| triple frontal | 22% | 35% | 35% | 34% |
| media distancia | 16% | 37% | 41% | 42% |
| triple de esquina | 5% | 38% | 38% | 37% |

#### Aaron Nesmith (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **34.2** (± 4.2); 63 partidos en la base.
- sin Tyrese Haliburton, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +0%)
- sin Tyrese Haliburton (14 partidos): 29.2 min vs 23.5 con él
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Aaron Nesmith: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Atlanta Hawks contra bases/escoltas en asistencias: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.6 asistencias?** (línea 1.5; 34.2 minutos esperados)

En corto:

- La pasó en 10 de 18 esta temporada (falló con 1, 0, 1, 1)
- Con 30+ minutos (hoy se esperan 34): 4 de 6 en sus últimos 15
- Hoy juega más que de costumbre (34 min frente a 31): con 30+ minutos, esta temporada y la pasada, la pasó 19 de 31 (61%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 4 de 8, con 2.0 de media (últimos 60 partidos)
- El rival es #19 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Asistencias esperadas: 2.4 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 105% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.2%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Tyrese Haliburton: más tiros y balón para él
- Minutos: 34 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 34.2 esperados (titular, ±4.2).
- ✅ Forma: 2.8 en sus últimos 5, 2.2 esta temporada (18 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 10.8% de las canastas de sus compañeros en pista × 24.4 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -2% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado -2%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 4, 1 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Tyrese Haliburton, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +0%).
- ⚠️ sin Tyrese Haliburton (14 partidos): 29.2 min vs 23.5 con él.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: segunda noche y no favorito.
- Asistencias **2.6** (por componentes 2.6 · por tasa por minuto y defensa rival 2.7): asiste el 10.8% de las canastas de sus compañeros en pista × 24.4 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.8 | 30.8 | 27.9 | 29.6 | 29.3 |
| Asistencias | 2.8 | 2.5 | 2.2 | 1.9 | 2.0 |
| % de las canastas de compañeros que asiste | 11.7% | 10.2% | 10.1% | 8.6% | 8.9% |
| Pérdidas por jugada | 8.9% | 8.8% | 10.4% | 10.1% | 11.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -7%, vs defensa débil +17%; rebotes: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil +0%; asistencias: vs defensa fuerte -1%, vs defensa media -5%, vs defensa débil +6%; triples: vs defensa fuerte -4%, vs defensa media -10%, vs defensa débil +16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 32% | 35% | 34% |
| bajo el aro | 18% | 59% | 67% | 67% |
| pintura | 17% | 43% | 45% | 43% |
| triple de esquina | 17% | 36% | 38% | 37% |
| media distancia | 11% | 37% | 41% | 42% |

#### Onyeka Okongwu (aleros/ala-pívots) vs Indiana Pacers

- Minutos esperados: **31.1** (± 3.1); 100 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Onyeka Okongwu: más de 0.5 tapones** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra aleros/ala-pívots en tapones: -2% respecto a la media; ajuste por su historial contra defensas similares: +9%.

**¿Por qué 1.0 tapones?** (línea 0.5; 31.1 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 5 de 10 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 14 de 18, con 1.6 de media (últimos 60 partidos)
- El rival es #19 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Oportunidades de tapón (últimos 10): 31.4 tiros de 2 del rival por partido con él en pista; taponó el 3.8%
- El rival es #14 de 30 en tiros de 2 por partido (#1 = el que más; 51.8)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
- El rival no tiene a Tyrese Haliburton (0.6 tapones por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 31.1 esperados (titular, ±3.1).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (20 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 2.8% de los tiros de 2 del rival en pista × 52.9 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -2% de tapones por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -2%.
- ✅ Altura: mide 6'10", 2.3 pulgadas más que los aleros/ala-pívots del rival (+1.7% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Tapones **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): tapona el 2.8% de los tiros de 2 del rival en pista × 52.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 32.4 | 30.9 | 31.2 | 30.0 |
| Tapones | 0.8 | 1.2 | 0.9 | 1.1 | 1.0 |
| % de los tiros de 2 del rival que tapona | 2.6% | 3.8% | 2.9% | 3.1% | 3.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +3%; rebotes: vs defensa fuerte -12%, vs defensa media -0%, vs defensa débil +16%; asistencias: vs defensa fuerte -10%, vs defensa media +15%, vs defensa débil +6%; triples: vs defensa fuerte -4%, vs defensa media -4%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 36% | 35% | 35% |
| bajo el aro | 27% | 71% | 67% | 67% |
| pintura | 26% | 48% | 45% | 47% |
| triple de esquina | 11% | 35% | 38% | 39% |
| media distancia | 1% | 40% | 41% | 42% |

#### Nickeil Alexander-Walker (bases/escoltas) vs Indiana Pacers

- Minutos esperados: **30.0** (± 3.1); 104 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Nickeil Alexander-Walker: más de 0.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra bases/escoltas en robos: -3% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.1 robos?** (línea 0.5; 30.0 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 13 de 16, con 1.6 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 12.2 balones por partido con él en pista y robó el 7%
- El rival es #21 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- El rival no tiene a Tyrese Haliburton (1.0 robos por partido)
- Minutos: 30 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 30.0 esperados (titular, ±3.1).
- ❌ Forma: 0.4 en sus últimos 5, 1.2 esta temporada (20 partidos), 1.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.3% de las pérdidas del rival en pista × 15.3 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -3%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 1, 3, 2 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 10.3% de las pérdidas del rival en pista × 15.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 32.1 | 31.4 | 33.5 | 33.0 |
| Robos | 0.4 | 0.9 | 1.2 | 1.2 | 2.5 |
| % de las pérdidas del rival que roba | 3.8% | 7.4% | 9.8% | 11.9% | 20.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +5%, vs defensa débil -1%; rebotes: vs defensa fuerte -0%, vs defensa media +10%, vs defensa débil -7%; asistencias: vs defensa fuerte -4%, vs defensa media +5%, vs defensa débil +1%; triples: vs defensa fuerte +6%, vs defensa media -1%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 35% | 35% | 35% |
| bajo el aro | 23% | 60% | 67% | 67% |
| triple de esquina | 16% | 43% | 38% | 39% |
| pintura | 14% | 42% | 45% | 47% |
| media distancia | 8% | 41% | 41% | 42% |

#### Kelly Oubre Jr. (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **28.3** (± 6.2); 81 partidos en la base.
- sin Tyrese Haliburton, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +0%, asistencias +2%)
- sin Tyrese Haliburton (14 partidos): 25.6 min vs 24.4 con él
- Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Kelly Oubre Jr.: más de 0.5 tapones** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra bases/escoltas en tapones: +15% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.0 tapones?** (línea 0.5; 28.3 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 7 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 9 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 3 de 5, con 0.6 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +15% frente a la media)
- Oportunidades de tapón (últimos 10): 29.5 tiros de 2 del rival por partido con él en pista; taponó el 3.7%
- El rival es #16 de 30 en tiros de 2 por partido (#1 = el que más; 51.7)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #13 de 30
- Minutos: 28 esperados (titular, ±6)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 28.3 esperados (titular, ±6.2).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (19 partidos), 0.5 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 2.8% de los tiros de 2 del rival en pista × 55.0 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +15% de tapones por minuto a bases/escoltas (defensa débil); ajuste aplicado +15%.
- ✅ Altura: mide 6'8", 3.2 pulgadas más que los bases/escoltas del rival (+2.4% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Tyrese Haliburton, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +0%, asistencias +2%).
- ⚠️ sin Tyrese Haliburton (14 partidos): 25.6 min vs 24.4 con él.
- ⚠️ Johnny Furphy ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: minutos inestables, segunda noche y no favorito.
- Tapones **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): tapona el 2.8% de los tiros de 2 del rival en pista × 55.0 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.0 | 27.9 | 25.3 | 31.9 | 34.0 |
| Tapones | 1.0 | 1.1 | 0.9 | 0.5 | 0.5 |
| % de los tiros de 2 del rival que tapona | 3.3% | 3.7% | 3.6% | 1.4% | 1.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +5%, vs defensa débil +6%; rebotes: vs defensa fuerte -0%, vs defensa media -7%, vs defensa débil +7%; asistencias: vs defensa fuerte -18%, vs defensa media +18%, vs defensa débil +18%; triples: vs defensa fuerte -5%, vs defensa media -10%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 67% | 67% | 67% |
| triple frontal | 25% | 31% | 35% | 34% |
| pintura | 22% | 50% | 45% | 43% |
| triple de esquina | 20% | 38% | 38% | 37% |
| media distancia | 4% | 40% | 41% | 42% |

## Toronto Raptors @ San Antonio Spurs

Diferencia esperada: San Antonio Spurs por 13.5 — puede romperse: titulares -3% de minutos, suplentes +4%.

Parte de lesiones: RJ Barrett (Out); Julian Champagnie (Day-To-Day); Stephon Castle (Out); Jayden Quaintance (Out); Tobias Harris (Out); Kawhi Leonard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| TOR | Scottie Barnes | 20.4 | 29.2 | -5% | 6.6 | -1.0" |
| SA | Julian Champagnie | 12.0 | 13.5 | -3% | 6.0 | -0.4" |
| TOR | Immanuel Quickley | 15.9 | 18.0 | -3% | 4.0 | -2.4" |
| SA | Victor Wembanyama | 29.8 | 32.6 | -3% | 11.5 | +8.6" |
| TOR | Ja'Kobe Walter | 12.2 | 12.6 | -3% | 4.0 | -0.4" |
| SA | Devin Vassell | 15.8 | 11.4 | +0% | 3.8 | +2.5" |
| SA | De'Aaron Fox | 17.7 | 9.9 | +0% | 3.3 | +0.5" |
| SA | Dylan Harper | 15.0 | 18.3 | +1% | 4.3 | +2.5" |
| TOR | Jakob Poeltl | 10.2 | 9.6 | -3% | 8.0 | -0.3" |
| TOR | Allen Graves | 9.3 | 8.2 | -5% | 5.1 | -1.0" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Scottie Barnes | **más de 3.5 asistencias** | **77%** | 1.31 | 5.5 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Victor Wembanyama: menos de 1.5 robos** | **64%** | 66% | 62% | 1.2 ± 1.1 | 6/10 | 13/20 | 1, 1 | 1.48 (68%) |
| **Dylan Harper: más de 0.5 triples** | **64%** | 64% | 64% | 1.0 ± 1.0 | 7/10 | 12/17 | 1, 1 | 1.44 (69%) |
| **De'Aaron Fox: menos de 1.5 triples** | **64%** | 64% | 64% | 1.4 ± 1.2 | 8/10 | 14/19 | 2 | 1.46 (69%) |
| **Immanuel Quickley: menos de 26.5 pts+ast** | **63%** | 72% | 51% | 22.0 ± 6.1 | 5/10 | 11/18 | 20, 22 | 1.85 (54%) |
| **Immanuel Quickley: menos de 7.5 asistencias** | **63%** | 68% | 55% | 6.1 ± 3.1 | 6/10 | 13/18 | 0, 7 | 1.70 (59%) |
| **Keldon Johnson: más de 14.5 pts+reb** ⚠️ suplente | **63%** | 72% | 49% | 19.9 ± 6.4 | 6/10 | 11/22 | 3 | 1.94 (51%) |
| **Devin Vassell: menos de 4.5 rebotes** | **62%** | 64% | 58% | 3.8 ± 2.1 | 6/10 | 13/20 | 5, 3 | 1.60 (63%) |
| **Scottie Barnes: más de 0.5 tapones** | **61%** | 59% | 64% | 1.0 ± 1.1 | 6/10 | 9/15 | 1, 1 | 1.44 (70%) |

### Fichas de los jugadores destacados

#### Victor Wembanyama (aleros/ala-pívots) vs Toronto Raptors

- Minutos esperados: **31.5** (± 3.3); 109 partidos en la base.
- sin Stephon Castle, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -8%, asistencias +11%)
- sin Stephon Castle (4 partidos): 28.8 min vs 30.5 con él
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Victor Wembanyama: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra aleros/ala-pívots en robos: -6% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 robos?** (línea 1.5; 31.5 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 2, 4, 4, 2)
- Con 27+ minutos (hoy se esperan 31): 5 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 21, con 1.3 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -6% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 17%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.9 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.3).
- ❌ Forma: 2.4 en sus últimos 5, 1.4 esta temporada (20 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.4% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -6% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Stephon Castle, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -8%, asistencias +11%).
- ⚠️ sin Stephon Castle (4 partidos): 28.8 min vs 30.5 con él.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 14.4% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 31.3 | 30.8 | 29.9 | 30.5 |
| Robos | 2.4 | 1.7 | 1.4 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 21.8% | 17.3% | 14.7% | 12.3% | 10.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +18%; rebotes: vs defensa fuerte -5%, vs defensa media +1%, vs defensa débil +3%; asistencias: vs defensa fuerte -13%, vs defensa media -12%, vs defensa débil +24%; triples: vs defensa fuerte -11%, vs defensa media +9%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 37% | 74% | 67% | 68% |
| triple frontal | 29% | 33% | 35% | 35% |
| media distancia | 16% | 38% | 41% | 39% |
| pintura | 15% | 49% | 45% | 44% |
| triple de esquina | 2% | 41% | 38% | 38% |

#### Dylan Harper (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **28.3** (± 4.5); 110 partidos en la base.
- sin Stephon Castle, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos -0%, triples -14%, asistencias +14%)
- sin Stephon Castle (11 partidos): 23.5 min vs 25.0 con él
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Dylan Harper: más de 0.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.0 triples?** (línea 0.5; 28.3 minutos esperados)

En corto:

- La pasó en 12 de 17 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 9 de 11, con 1.5 de media (últimos 60 partidos)
- El rival es #18 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (20% de sus tiros, 36% de acierto); el rival es #16 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 36% (65% de acierto), creado 26% (32% de acierto), recibe y tira 20% (39% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.08 de media)
- Oportunidades: 2.8 triples intentados esperados al 35%
- Su equipo no tiene a Stephon Castle: más tiros y balón para él
- Minutos: 28 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 28.3 esperados (titular, ±4.5).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (17 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 2.8 triples intentados (su ritmo 4.4 por 36'; el rival concede -0% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'5", 2.5 pulgadas más que los bases/escoltas del rival (+0.9% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Stephon Castle, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos -0%, triples -14%, asistencias +14%).
- ⚠️ sin Stephon Castle (11 partidos): 23.5 min vs 25.0 con él.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: riesgo de paliza.
- Triples **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): 2.8 triples intentados (su ritmo 4.4 por 36'; el rival concede -0% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 29.9 | 31.1 | 23.7 | 28.0 |
| Triples anotados | 1.2 | 1.1 | 1.2 | 1.0 | 1.0 |
| Triples intentados | 3.8 | 3.4 | 3.5 | 2.7 | 3.0 |
| % triples | 31.6% | 32.4% | 33.9% | 35.0% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -8%, vs defensa débil +8%; rebotes: vs defensa fuerte -3%, vs defensa media +6%, vs defensa débil -4%; asistencias: vs defensa fuerte -18%, vs defensa media +14%, vs defensa débil +23%; triples: vs defensa fuerte +8%, vs defensa media -12%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 68% | 67% | 68% |
| pintura | 20% | 44% | 45% | 44% |
| triple frontal | 20% | 36% | 35% | 35% |
| media distancia | 11% | 38% | 41% | 39% |
| triple de esquina | 7% | 32% | 38% | 38% |

#### De'Aaron Fox (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **28.6** (± 4.6); 116 partidos en la base.
- sin Stephon Castle, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +40%, triples +40%, asistencias +13%)
- sin Stephon Castle (14 partidos): 31.5 min vs 31.2 con él
- partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **De'Aaron Fox: menos de 1.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.4 triples?** (línea 1.5; 28.6 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 6 de 15, con 1.6 de media (últimos 60 partidos)
- El rival es #18 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (27% de sus tiros, 30% de acierto); el rival es #16 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 36% (65% de acierto), creado 28% (32% de acierto), recibe y tira 27% (19% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.08 de media)
- Oportunidades: 5.0 triples intentados esperados al 31%
- Su equipo no tiene a Stephon Castle: más tiros y balón para él
- Minutos: 29 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 28.6 esperados (titular, ±4.6).
- ✅ Forma: 0.2 en sus últimos 5, 0.7 esta temporada (19 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 5.0 triples intentados (su ritmo 4.8 por 36'; el rival concede -0% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Stephon Castle, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +40%, triples +40%, asistencias +13%).
- ⚠️ sin Stephon Castle (14 partidos): 31.5 min vs 31.2 con él.
- ⚠️ partido desigual (favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: sin Stephon Castle: más tiros para él.
- Triples **1.4** (por componentes 1.6 · por tasa por minuto y defensa rival 1.3): 5.0 triples intentados (su ritmo 4.8 por 36'; el rival concede -0% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.6 | 28.1 | 29.3 | 30.8 | 31.0 |
| Triples anotados | 0.2 | 0.6 | 0.7 | 1.7 | 2.0 |
| Triples intentados | 3.4 | 3.8 | 3.3 | 5.2 | 5.0 |
| % triples | 5.9% | 15.8% | 22.6% | 32.4% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +12%, vs defensa débil +4%; rebotes: vs defensa fuerte -9%, vs defensa media +5%, vs defensa débil +9%; asistencias: vs defensa fuerte -4%, vs defensa media +5%, vs defensa débil +4%; triples: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 30% | 50% | 45% | 44% |
| triple frontal | 27% | 30% | 35% | 35% |
| bajo el aro | 22% | 68% | 67% | 68% |
| media distancia | 11% | 47% | 41% | 39% |
| triple de esquina | 10% | 34% | 38% | 38% |

#### Immanuel Quickley (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **31.6** (± 3.0); 88 partidos en la base.
- sin RJ Barrett, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +0%, triples -10%, asistencias -0%)
- RJ Barrett ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- partido desigual (no favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Immanuel Quickley: menos de 26.5 pts+ast** (63%). Con 80% de probabilidad: más de 16.5 / menos de 27.5.
- Defensa de San Antonio Spurs contra bases/escoltas en pts+ast: -4% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 22.0 pts+ast?** (línea 26.5; 31.6 minutos esperados)

En corto:

- La pasó en 11 de 18 esta temporada (falló con 32, 38, 28, 29)
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 14 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 21 de 27, con 22.7 de media (últimos 60 partidos)
- El rival es #26 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Su zona principal es triple frontal (45% de sus tiros, 36% de acierto); el rival es #8 de 30 en acierto que deja ahí (36%, liga 35%)
- Su segunda zona es pintura (27% de sus tiros, 49% de acierto); el rival es #26 de 30 en acierto que deja ahí (42%, liga 45%)
- El rival es #30 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -13% frente a la media)
- Puntería: en sus últimos 10 metió el 104% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): creado 39% (40% de acierto), recibe y tira 32% (42% de acierto), penetración 20% (41% de acierto); en creado el rival es #21 de 30 en lo que deja (#1 = el que más; 0.91 puntos por tiro frente a 0.93 de media)
- Oportunidades: 13.8 tiros de campo y 2.7 libres esperados (1.04 puntos por tiro)
- Transición: el rival concede 12.3 puntos por partido al contraataque (#26 de 30, #1 = el que más); él anota 3.7 así por partido (ajuste aplicado -3.1%)
- El rival no tiene a Stephon Castle (30.6 pts+ast por partido)
- Su equipo no tiene a RJ Barrett: más tiros y balón para él
- Minutos: 32 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.6 esperados (titular, ±3.0).
- ❌ Forma: 28.2 en sus últimos 5, 24.8 esta temporada (18 partidos), 22.6 la temporada pasada (línea 26.5).
- ➖ Cómo produce puntos: 13.8 tiros de campo (su ritmo 15.6 por 36'; el rival concede +2% de tiros) × 1.04 puntos por tiro [triple frontal 45% de sus tiros al 36% (rival concede 36%, liga 35%); pintura 27% de sus tiros al 49% (rival concede 42%, liga 45%); bajo el aro 10% de sus tiros al 64% (rival concede 63%, liga 67%)] + 2.7 tiros libres × 80%.
- ➖ Cómo produce asistencias: asiste el 27.5% de las canastas de sus compañeros en pista × 21.0 canastas de compañeros esperadas (su equipo 40.7 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -4% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Altura: mide 6'2", 2.4 pulgadas menos que los bases/escoltas del rival (-0.5% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 20, 22 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ❌ Bajas del rival: sin Stephon Castle (titular); +1.6% en esta estadística.
- ⚠️ sin RJ Barrett, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +0%, triples -10%, asistencias -0%).
- ⚠️ RJ Barrett ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.
- ⚠️ partido desigual (no favorito por 13.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: sin RJ Barrett: más tiros para él.
- Puntos **15.9** (por componentes 16.5 · por tasa por minuto y defensa rival 16.2): 13.8 tiros de campo (su ritmo 15.6 por 36'; el rival concede +2% de tiros) × 1.04 puntos por tiro [triple frontal 45% de sus tiros al 36% (rival concede 36%, liga 35%); pintura 27% de sus tiros al 49% (rival concede 42%, liga 45%); bajo el aro 10% de sus tiros al 64% (rival concede 63%, liga 67%)] + 2.7 tiros libres × 80%.
- Asistencias **6.1** (por componentes 5.8 · por tasa por minuto y defensa rival 6.1): asiste el 27.5% de las canastas de sus compañeros en pista × 21.0 canastas de compañeros esperadas (su equipo 40.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 33.1 | 32.5 | 32.0 | 34.5 |
| Puntos | 17.6 | 18.0 | 17.7 | 16.4 | 17.5 |
| Tiros de campo intentados | 13.8 | 14.9 | 14.4 | 12.9 | 9.5 |
| % tiros de campo | 46.4% | 43.6% | 42.5% | 44.3% | 52.6% |
| Triples intentados | 7.6 | 7.4 | 7.6 | 6.8 | 4.5 |
| % triples | 39.5% | 37.8% | 35.8% | 37.4% | 55.6% |
| Tiros libres intentados | 2.2 | 2.9 | 3.4 | 3.0 | 6.5 |
| % tiros libres | 81.8% | 75.9% | 80.6% | 82.1% | 76.9% |
| Jugadas que usa por 36 min | 18.1 | 19.4 | 19.2 | 17.7 | 12.9 |
| Asistencias | 10.6 | 8.1 | 7.1 | 5.9 | 3.5 |
| % de las canastas de compañeros que asiste | 41.5% | 34.6% | 29.5% | 24.6% | 15.0% |
| Pérdidas por jugada | 13.0% | 9.5% | 8.0% | 9.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -1%; rebotes: vs defensa fuerte -21%, vs defensa media +25%, vs defensa débil -1%; asistencias: vs defensa fuerte -3%, vs defensa media -7%, vs defensa débil +9%; triples: vs defensa fuerte +12%, vs defensa media -11%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 36% | 35% | 36% |
| pintura | 27% | 49% | 45% | 42% |
| bajo el aro | 10% | 64% | 67% | 63% |
| media distancia | 10% | 43% | 41% | 41% |
| triple de esquina | 8% | 39% | 38% | 35% |

#### Keldon Johnson (aleros/ala-pívots) vs Toronto Raptors

- Minutos esperados: **26.2** (± 4.6); 120 partidos en la base.
- sin Stephon Castle, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +40%, triples +33%, asistencias -11%)
- sin Stephon Castle (14 partidos): 25.6 min vs 21.8 con él
- Su prop más probable hoy: **Keldon Johnson: más de 14.5 pts+reb** (63%). Con 80% de probabilidad: más de 13.5 / menos de 25.5.
- Defensa de Toronto Raptors contra aleros/ala-pívots en pts+reb: -3% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 19.9 pts+reb?** (línea 14.5; 26.2 minutos esperados)

En corto:

- La pasó en 11 de 22 esta temporada (falló con 11, 7, 14, 6)
- Con 22+ minutos (hoy se esperan 26): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 7 de 27 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 6 de 9, con 15.4 de media (últimos 60 partidos)
- El rival es #29 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -6% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es bajo el aro (42% de sus tiros, 62% de acierto); el rival es #13 de 30 en acierto que deja ahí (68%, liga 67%)
- Su segunda zona es pintura (24% de sus tiros, 48% de acierto); el rival es #16 de 30 en acierto que deja ahí (44%, liga 45%)
- El rival es #20 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; -3% frente a la media)
- Puntería: en sus últimos 10 metió el 92% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): penetración 41% (45% de acierto), recibe y tira 36% (27% de acierto), palmeo 11% (73% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.08 de media)
- Oportunidades: 11.2 tiros de campo y 4.2 libres esperados (1.10 puntos por tiro)
- Transición: el rival concede 11.0 puntos por partido al contraataque (#29 de 30, #1 = el que más); él anota 1.9 así por partido (ajuste aplicado -5.0%)
- Su equipo no tiene a Stephon Castle: más tiros y balón para él
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (0 factores a favor, 3 en contra):

- ❌ Minutos: 26.2 esperados (suplente, ±4.6).
- ➖ Forma: 13.8 en sus últimos 5, 14.1 esta temporada (22 partidos), 15.0 la temporada pasada (línea 14.5).
- ➖ Cómo produce puntos: 11.2 tiros de campo (su ritmo 11.4 por 36'; el rival concede -5% de tiros) × 1.10 puntos por tiro [bajo el aro 42% de sus tiros al 62% (rival concede 68%, liga 67%); pintura 24% de sus tiros al 48% (rival concede 44%, liga 45%); triple de esquina 17% de sus tiros al 34% (rival concede 38%, liga 38%); triple frontal 16% de sus tiros al 35% (rival concede 35%, liga 35%)] + 4.2 tiros libres × 76%.
- ➖ Cómo produce rebotes: defensivos 4.1 = captura el 13.2% de los fallos del rival en pista × 49.4 fallos esperados del rival (liga 47.0) × 55% del partido; ofensivos 2.0 = 7.4% de los fallos de su equipo × 44.3.
- ❌ Defensa: el rival concede -6% de puntos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%; en su zona principal (aro) el rival concede 68% (liga 67%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Stephon Castle, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +40%, triples +33%, asistencias -11%).
- ⚠️ sin Stephon Castle (14 partidos): 25.6 min vs 21.8 con él.

- ⚠️ Alertas: suplente.
- Puntos **13.7** (por componentes 15.5 · por tasa por minuto y defensa rival 13.6): 11.2 tiros de campo (su ritmo 11.4 por 36'; el rival concede -5% de tiros) × 1.10 puntos por tiro [bajo el aro 42% de sus tiros al 62% (rival concede 68%, liga 67%); pintura 24% de sus tiros al 48% (rival concede 44%, liga 45%); triple de esquina 17% de sus tiros al 34% (rival concede 38%, liga 38%); triple frontal 16% de sus tiros al 35% (rival concede 35%, liga 35%)] + 4.2 tiros libres × 76%.
- Rebotes **6.2** (por componentes 6.1 · por tasa por minuto y defensa rival 6.2): defensivos 4.1 = captura el 13.2% de los fallos del rival en pista × 49.4 fallos esperados del rival (liga 47.0) × 55% del partido; ofensivos 2.0 = 7.4% de los fallos de su equipo × 44.3.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.0 | 23.9 | 24.0 | 21.9 | 14.0 |
| Puntos | 8.6 | 9.6 | 8.7 | 11.9 | 2.0 |
| Tiros de campo intentados | 7.2 | 7.2 | 7.0 | 9.2 | 6.0 |
| % tiros de campo | 36.1% | 44.4% | 44.5% | 49.3% | 16.7% |
| Triples intentados | 3.2 | 3.1 | 2.0 | 3.2 | 1.0 |
| % triples | 25.0% | 29.0% | 24.4% | 36.1% | 0.0% |
| Tiros libres intentados | 2.8 | 2.8 | 2.6 | 2.2 | 0.0 |
| % tiros libres | 92.9% | 82.1% | 75.4% | 75.3% | - |
| Jugadas que usa por 36 min | 15.3 | 14.8 | 14.1 | 18.2 | 15.4 |
| Rebotes | 5.2 | 5.1 | 5.4 | 4.9 | 1.0 |
| % de los fallos del rival que captura | 12.5% | 13.6% | 13.1% | 14.5% | 7.1% |
| % de los fallos de su equipo que captura | 7.6% | 6.5% | 8.2% | 6.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +7%, vs defensa débil +9%; rebotes: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil -0%; asistencias: vs defensa fuerte -19%, vs defensa media -25%, vs defensa débil +40%; triples: vs defensa fuerte -26%, vs defensa media +5%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 62% | 67% | 68% |
| pintura | 24% | 48% | 45% | 44% |
| triple de esquina | 17% | 34% | 38% | 38% |
| triple frontal | 16% | 35% | 35% | 35% |
| media distancia | 1% | 39% | 41% | 39% |

## Sacramento Kings @ Phoenix Suns

Diferencia esperada: Phoenix Suns por 10.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Zach LaVine (Out); Ben Simmons (Out); Mark Williams (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SAC | Darius Acuff Jr. | 24.5 | 24.4 | +1% | 3.7 | -1.6" |
| SAC | De'Andre Hunter | 15.3 | 15.1 | -2% | 4.8 | -1.1" |
| PHX | Devin Booker | 25.3 | 23.3 | +5% | 3.1 | +1.8" |
| SAC | Keegan Murray | 12.2 | 12.1 | -2% | 4.8 | -0.1" |
| SAC | Maxime Raynaud | 16.1 | 16.3 | +1% | 9.5 | -1.0" |
| PHX | Miles Bridges | 15.0 | 13.3 | +6% | 6.3 | -0.9" |
| PHX | Dillon Brooks | 16.6 | 15.6 | +6% | 3.6 | -0.9" |
| SAC | Domantas Sabonis | 13.5 | 14.1 | -2% | 10.4 | +1.9" |
| PHX | Jalen Green | 16.3 | 14.3 | +5% | 3.7 | +0.8" |
| PHX | Oso Ighodaro | 8.7 | 6.5 | +7% | 5.8 | +3.1" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Maxime Raynaud | **más de 4.5 rebotes** | **90%** | 1.12 | 9.5 | 10/10 |
| Maxime Raynaud | **más de 7.5 puntos** | **88%** | 1.13 | 16.1 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jalen Green: más de 0.5 robos** | **64%** | 64% | 65% | 1.0 ± 1.0 | 8/10 | 12/20 | 1, 4 | 1.48 (68%) |
| **De'Andre Hunter: más de 1.5 asistencias** | **64%** | 69% | 57% | 2.6 ± 1.8 | 8/10 | 11/18 | 4, 1 | 1.63 (61%) |
| **Devin Booker: más de 0.5 robos** | **64%** | 64% | 63% | 1.1 ± 1.1 | 7/10 | 12/20 | 1, 0, 0, 1, 1 | 1.51 (66%) |
| **Maxime Raynaud: más de 6.5 puntos** | **64%** | 90% | 52% | 16.1 ± 6.6 | 9/10 | 0/0 | 22, 6, 0, 0 | 1.80 (56%) |
| **Maxime Raynaud: más de 11.5 pts+reb** | **63%** | 94% | 49% | 25.6 ± 7.5 | 10/10 | 0/0 | 32, 11, 2, 4 | 1.89 (53%) |
| **Devin Booker: menos de 2.5 triples** | **62%** | 64% | 60% | 2.2 ± 1.5 | 8/10 | 15/20 | 2, 4, 1, 2, 1 | 1.56 (64%) |
| **Precious Achiuwa: menos de 6.5 rebotes** ⚠️ suplente | **62%** | 67% | 55% | 5.1 ± 3.2 | 7/10 | 11/17 | 0, 9, 6, 5 | 1.69 (59%) |
| **Jalen Green: menos de 3.5 asistencias** | **62%** | 64% | 60% | 3.0 ± 2.0 | 7/10 | 13/20 | 7, 1 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### Jalen Green (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **27.4** (± 5.7); 58 partidos en la base.
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jalen Green: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.0 robos?** (línea 0.5; 27.4 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 12 de 16, con 1.1 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.2 balones por partido con él en pista y robó el 15%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Zach LaVine (0.9 robos por partido)
- Minutos: 27 esperados (titular, ±6)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 27.4 esperados (titular, ±5.7).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (20 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.2% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +5% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 4 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 12.2% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 26.9 | 27.4 | 27.9 | 30.5 |
| Robos | 1.0 | 1.2 | 0.9 | 1.2 | 2.5 |
| % de las pérdidas del rival que roba | 11.9% | 14.6% | 11.5% | 13.6% | 26.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +14%; rebotes: vs defensa fuerte -2%, vs defensa media +3%, vs defensa débil -1%; asistencias: vs defensa fuerte -0%, vs defensa media +13%, vs defensa débil -14%; triples: vs defensa fuerte -7%, vs defensa media -19%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 29% | 35% | 37% |
| bajo el aro | 26% | 63% | 67% | 72% |
| pintura | 18% | 39% | 45% | 52% |
| media distancia | 16% | 43% | 41% | 42% |
| triple de esquina | 9% | 39% | 38% | 39% |

#### De'Andre Hunter (aleros/ala-pívots) vs Phoenix Suns

- Minutos esperados: **35.6** (± 3.6); 63 partidos en la base.
- Zach LaVine ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **De'Andre Hunter: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Phoenix Suns contra aleros/ala-pívots en asistencias: +0% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 2.6 asistencias?** (línea 1.5; 35.6 minutos esperados)

En corto:

- La pasó en 11 de 18 esta temporada (falló con 1, 1, 0, 1)
- Con 32+ minutos (hoy se esperan 36): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 32+ minutos: 4 de 6, con 3.0 de media (últimos 60 partidos)
- El rival es #14 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +0% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 2.8; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.8%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- Minutos: 36 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.6 esperados (titular, ±3.6).
- ✅ Forma: 3.4 en sus últimos 5, 2.1 esta temporada (18 partidos), 2.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 9.6% de las canastas de sus compañeros en pista × 24.3 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +0% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +0%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 4, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Zach LaVine ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Asistencias **2.6** (por componentes 2.3 · por tasa por minuto y defensa rival 2.6): asiste el 9.6% de las canastas de sus compañeros en pista × 24.3 canastas de compañeros esperadas (su equipo 39.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.8 | 36.3 | 34.1 | 26.2 | 29.0 |
| Asistencias | 3.4 | 2.8 | 2.1 | 2.0 | 2.5 |
| % de las canastas de compañeros que asiste | 13.1% | 11.2% | 8.7% | 9.6% | 10.9% |
| Pérdidas por jugada | 12.1% | 10.0% | 10.2% | 11.7% | 15.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -3%, vs defensa débil +5%; rebotes: vs defensa fuerte -5%, vs defensa media +0%, vs defensa débil +4%; asistencias: vs defensa fuerte -1%, vs defensa media +10%, vs defensa débil -8%; triples: vs defensa fuerte -3%, vs defensa media -6%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 32% | 35% | 35% |
| pintura | 25% | 47% | 45% | 45% |
| bajo el aro | 14% | 63% | 67% | 69% |
| media distancia | 13% | 43% | 41% | 41% |
| triple de esquina | 11% | 38% | 38% | 37% |

#### Devin Booker (bases/escoltas) vs Sacramento Kings

- Minutos esperados: **34.7** (± 3.0); 93 partidos en la base.
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Devin Booker: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra bases/escoltas en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.1 robos?** (línea 0.5; 34.7 minutos esperados)

En corto:

- La pasó en 12 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 5 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 9 de 19, con 0.7 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.2 balones por partido con él en pista y robó el 12%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Zach LaVine (0.9 robos por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 34.7 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (20 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.2% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +5% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 0, 1, 1 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): roba el 10.2% de las pérdidas del rival en pista × 15.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.4 | 35.8 | 34.8 | 33.0 | 33.4 |
| Robos | 1.2 | 1.2 | 1.1 | 0.7 | 0.6 |
| % de las pérdidas del rival que roba | 13.0% | 11.8% | 10.7% | 6.9% | 5.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +10%, vs defensa débil +1%; rebotes: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +16%; asistencias: vs defensa fuerte -11%, vs defensa media +6%, vs defensa débil +5%; triples: vs defensa fuerte -10%, vs defensa media +0%, vs defensa débil +8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 33% | 35% | 37% |
| media distancia | 28% | 46% | 41% | 42% |
| pintura | 27% | 47% | 45% | 52% |
| bajo el aro | 14% | 69% | 67% | 72% |
| triple de esquina | 3% | 35% | 38% | 39% |

#### Maxime Raynaud (pívots) vs Phoenix Suns

- Minutos esperados: **32.3** (± 5.3); 74 partidos en la base.
- Zach LaVine ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Maxime Raynaud: más de 6.5 puntos** (64%). Con 80% de probabilidad: más de 9.5 / menos de 21.5.
- Defensa de Phoenix Suns contra pívots en puntos: +1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 16.1 puntos?** (línea 6.5; 32.3 minutos esperados)

En corto:

- Con 28+ minutos (hoy se esperan 32): 13 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a pívots: 7 de 11 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 28+ minutos: 4 de 4, con 26.8 de media (últimos 60 partidos)
- El rival es #12 de 30 en puntos que concede a pívots por minuto (#1 = el que más concede; +1% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es pintura (58% de sus tiros, 54% de acierto); el rival es #13 de 30 en acierto que deja ahí (45%, liga 45%)
- Su segunda zona es bajo el aro (25% de sus tiros, 73% de acierto); el rival es #11 de 30 en acierto que deja ahí (69%, liga 67%)
- El rival es #13 de 30 en tiros libres que concede a pívots (#1 = el que más; +2% frente a la media)
- Puntería: en sus últimos 10 metió el 105% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): penetración 51% (57% de acierto), recibe y tira 19% (50% de acierto), corte 10% (74% de acierto); en penetración el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 10.8 tiros de campo y 3.3 libres esperados (1.17 puntos por tiro)
- Transición: el rival concede 13.5 puntos por partido al contraataque (#17 de 30, #1 = el que más); él anota 1.5 así por partido (ajuste aplicado -0.4%)
- Minutos: 32 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.3 esperados (titular, ±5.3).
- ✅ Forma: 20.0 en sus últimos 5, 13.6 la temporada pasada (línea 6.5).
- ➖ Cómo produce puntos: 10.8 tiros de campo (su ritmo 12.5 por 36'; el rival concede -3% de tiros) × 1.17 puntos por tiro [pintura 58% de sus tiros al 54% (rival concede 45%, liga 45%); bajo el aro 25% de sus tiros al 73% (rival concede 69%, liga 67%)] + 3.3 tiros libres × 79%.
- ➖ Defensa: el rival concede +1% de puntos por minuto a pívots (defensa media); ajuste aplicado +1%; en su zona principal (pintura) el rival concede 45% (liga 45%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 22, 6, 0, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Zach LaVine ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **16.1** (por componentes 15.2 · por tasa por minuto y defensa rival 16.3): 10.8 tiros de campo (su ritmo 12.5 por 36'; el rival concede -3% de tiros) × 1.17 puntos por tiro [pintura 58% de sus tiros al 54% (rival concede 45%, liga 45%); bajo el aro 25% de sus tiros al 73% (rival concede 69%, liga 67%)] + 3.3 tiros libres × 79%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 31.8 | - | 26.6 | 20.2 |
| Puntos | 20.0 | 16.3 | - | 12.5 | 7.0 |
| Tiros de campo intentados | 12.4 | 10.7 | - | 9.1 | 5.5 |
| % tiros de campo | 62.9% | 56.1% | - | 57.1% | 59.1% |
| Triples intentados | 2.2 | 1.8 | - | 1.0 | 0.0 |
| % triples | 45.5% | 44.4% | - | 32.4% | - |
| Tiros libres intentados | 4.2 | 4.5 | - | 2.3 | 1.8 |
| % tiros libres | 81.0% | 77.8% | - | 78.6% | 28.6% |
| Jugadas que usa por 36 min | 18.1 | 16.3 | - | 15.3 | 12.9 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media +3%, vs defensa débil +14%; rebotes: vs defensa fuerte -3%, vs defensa media +4%, vs defensa débil -0%; asistencias: vs defensa fuerte -29%, vs defensa media +20%, vs defensa débil +9%; triples: vs defensa fuerte -17%, vs defensa media -62%, vs defensa débil +98%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 58% | 54% | 45% | 45% |
| bajo el aro | 25% | 73% | 67% | 69% |
| triple frontal | 8% | 35% | 35% | 35% |
| media distancia | 6% | 42% | 41% | 41% |
| triple de esquina | 4% | 35% | 38% | 37% |

#### Precious Achiuwa (aleros/ala-pívots) vs Phoenix Suns

- Minutos esperados: **21.9** (± 9.3); 90 partidos en la base.
- Zach LaVine ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los suplentes suelen jugar +2% de minutos si se rompe
- Su prop más probable hoy: **Precious Achiuwa: menos de 6.5 rebotes** (62%). Con 80% de probabilidad: más de 1.5 / menos de 8.5.
- Defensa de Phoenix Suns contra aleros/ala-pívots en rebotes: -5% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 5.1 rebotes?** (línea 6.5; 21.9 minutos esperados)

En corto:

- La pasó en 11 de 17 esta temporada (falló con 8, 7, 14, 10)
- Con 18+ minutos (hoy se esperan 22): 3 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 5 de 17, con 8.5 de media (últimos 60 partidos)
- El rival es #27 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- El rival es #13 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #3 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Rebotes disponibles con él en pista (últimos 10): 18.9 tiros fallados del rival y 20.1 de su equipo por partido; se queda el 17% y el 8%; el rival falla 47.4 tiros por partido (#17 de 30, #1 = el que más falla)
- Minutos: 22 esperados (suplente, ±9)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 21.9 esperados (suplente, ±9.3).
- ✅ Forma: 5.2 en sus últimos 5, 5.6 esta temporada (17 partidos), 7.1 la temporada pasada (línea 6.5).
- ➖ Cómo produce rebotes: defensivos 3.6 = captura el 17.5% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 47.0) × 46% del partido; ofensivos 1.7 = 8.3% de los fallos de su equipo × 45.9.
- ✅ Defensa: el rival concede -5% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 9, 6, 5 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Zach LaVine ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los suplentes suelen jugar +2% de minutos si se rompe.

- ⚠️ Alertas: suplente, minutos inestables.
- Rebotes **5.1** (por componentes 5.4 · por tasa por minuto y defensa rival 5.1): defensivos 3.6 = captura el 17.5% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 47.0) × 46% del partido; ofensivos 1.7 = 8.3% de los fallos de su equipo × 45.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 20.8 | 20.1 | 23.6 | 24.0 | 22.8 |
| Rebotes | 5.2 | 5.0 | 5.6 | 6.7 | 5.0 |
| % de los fallos del rival que captura | 15.4% | 17.5% | 17.4% | 19.0% | 13.8% |
| % de los fallos de su equipo que captura | 8.8% | 8.5% | 8.0% | 10.3% | 9.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -3%, vs defensa débil +1%; rebotes: vs defensa fuerte -5%, vs defensa media +3%, vs defensa débil +2%; asistencias: vs defensa fuerte -19%, vs defensa media +1%, vs defensa débil +21%; triples: vs defensa fuerte +7%, vs defensa media -30%, vs defensa débil +40%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 40% | 68% | 67% | 69% |
| pintura | 39% | 48% | 45% | 45% |
| triple frontal | 9% | 34% | 35% | 35% |
| triple de esquina | 7% | 30% | 38% | 37% |
| media distancia | 5% | 38% | 41% | 41% |

## Minnesota Timberwolves @ LA Clippers

Diferencia esperada: Minnesota Timberwolves por 5.5.

Parte de lesiones: Donte DiVincenzo (Out); Jordan Miller (Out); Jaylen Clark (Out); LaMelo Ball (Out); Anthony Edwards (Out); Yanic Konan Niederhauser (Out); Bradley Beal (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIN | Ayo Dosunmu | 22.1 | 19.3 | +2% | 4.3 | +0.0" |
| MIN | Jonathan Kuminga | 16.6 | 15.2 | -1% | 5.7 | -0.5" |
| LAC | Darius Garland | 18.9 | 20.5 | -3% | 2.4 | -3.7" |
| LAC | Rui Hachimura | 14.4 | 15.0 | -3% | 5.8 | -0.7" |
| MIN | Jaden McDaniels | 16.8 | 19.7 | -2% | 5.5 | +1.5" |
| LAC | Brandon Ingram | 16.1 | 13.5 | -3% | 5.3 | -0.7" |
| MIN | Rudy Gobert | 10.9 | 9.2 | +3% | 9.7 | +0.4" |
| MIN | Terrence Shannon Jr. | 16.7 | 15.3 | +2% | 3.3 | +2.0" |
| LAC | Derrick Jones Jr. | 9.7 | 9.4 | -3% | 4.1 | -2.7" |
| LAC | Max Strus | 9.4 | 7.5 | -2% | 4.2 | +0.3" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jaden McDaniels: más de 0.5 robos** | **69%** | 70% | 66% | 1.1 ± 1.1 | 10/10 | 16/22 | 1, 0, 3, 1, 2 | 1.44 (69%) |
| **Derrick Jones Jr.: menos de 1.5 asistencias** | **66%** | 67% | 63% | 1.2 ± 1.2 | 8/10 | 15/19 | 1, 1, 1, 4 | 1.48 (68%) |
| **Derrick Jones Jr.: más de 8.5 pts+ast** | **64%** | 71% | 53% | 10.9 ± 3.8 | 7/10 | 16/19 | 11, 13, 19, 9 | 1.75 (57%) |
| **Jonathan Kuminga: más de 0.5 robos** | **62%** | 61% | 63% | 1.0 ± 1.0 | 7/10 | 14/21 | 0, 1 | 1.50 (67%) |
| **Jaden McDaniels: más de 2.5 asistencias** | **61%** | 62% | 59% | 3.2 ± 1.8 | 6/10 | 17/22 | 7, 3, 2, 0, 2 | 1.57 (64%) |
| **Rui Hachimura: menos de 2.5 triples** | **61%** | 60% | 62% | 2.2 ± 1.5 | 5/10 | 10/18 | 2, 1, 1, 2 | 1.52 (66%) |
| **Ayo Dosunmu: menos de 9.5 reb+ast** | **60%** | 64% | 55% | 8.7 ± 4.3 | 8/10 | 17/22 | 9, 3, 2, 7 | 1.70 (59%) |
| **Brandon Ingram: más de 0.5 robos** | **59%** | 57% | 61% | 1.1 ± 1.4 | 5/10 | 3/5 | 1, 0 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Jaden McDaniels (aleros/ala-pívots) vs LA Clippers

- Minutos esperados: **31.4** (± 3.6); 106 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias +0%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -6%, asistencias +1%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Jaden McDaniels: más de 0.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra aleros/ala-pívots en robos: -5% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 1.1 robos?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 13 de 22, con 0.8 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 12.0 balones por partido con él en pista y robó el 16%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±3.6).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (22 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -5% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 3, 1, 2 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias +0%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -6%, asistencias +1%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 11.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 33.9 | 33.5 | 31.9 | 32.2 |
| Robos | 1.8 | 1.9 | 1.3 | 1.0 | 1.4 |
| % de las pérdidas del rival que roba | 16.7% | 15.8% | 11.2% | 11.3% | 14.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil +1%; rebotes: vs defensa fuerte -10%, vs defensa media +9%, vs defensa débil +8%; asistencias: vs defensa fuerte -9%, vs defensa media -9%, vs defensa débil +13%; triples: vs defensa fuerte -5%, vs defensa media -7%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 49% | 45% | 46% |
| bajo el aro | 27% | 69% | 67% | 70% |
| triple frontal | 18% | 36% | 35% | 35% |
| triple de esquina | 13% | 41% | 38% | 39% |
| media distancia | 11% | 49% | 41% | 40% |

#### Derrick Jones Jr. (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **26.5** (± 3.0); 70 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Derrick Jones Jr.: menos de 1.5 asistencias** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en asistencias: -10% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 asistencias?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 15 de 19 esta temporada (falló con 2, 3, 3, 5)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 7 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 10 de 19, con 1.6 de media (últimos 60 partidos)
- El rival es #30 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.5%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- El rival no tiene a LaMelo Ball (5.6 asistencias por partido)
- Minutos: 27 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 26.5 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 6.9% de las canastas de sus compañeros en pista × 17.8 canastas de compañeros esperadas (su equipo 38.9 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -10% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -10%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 1, 4 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin LaMelo Ball (titular); +1.5% en esta estadística.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): asiste el 6.9% de las canastas de sus compañeros en pista × 17.8 canastas de compañeros esperadas (su equipo 38.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 26.5 | 27.8 | 26.9 | 28.8 |
| Asistencias | 1.2 | 1.0 | 1.2 | 1.4 | 1.8 |
| % de las canastas de compañeros que asiste | 6.5% | 5.2% | 6.1% | 6.6% | 8.4% |
| Pérdidas por jugada | 8.5% | 12.4% | 11.8% | 8.5% | 12.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -0%, vs defensa débil -4%; rebotes: vs defensa fuerte -13%, vs defensa media +14%, vs defensa débil -2%; asistencias: vs defensa fuerte +4%, vs defensa media -29%, vs defensa débil +13%; triples: vs defensa fuerte -14%, vs defensa media -17%, vs defensa débil +64%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 71% | 67% | 64% |
| triple frontal | 26% | 37% | 35% | 34% |
| triple de esquina | 18% | 39% | 38% | 37% |
| pintura | 18% | 42% | 45% | 42% |
| media distancia | 2% | 36% | 41% | 39% |

#### Jonathan Kuminga (aleros/ala-pívots) vs LA Clippers

- Minutos esperados: **32.5** (± 4.1); 63 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +3%, asistencias +3%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (17 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +4%, asistencias +3%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Jonathan Kuminga: más de 0.5 robos** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra aleros/ala-pívots en robos: -5% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.0 robos?** (línea 0.5; 32.5 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 7 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 2 de 5, con 0.6 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 10%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.2 por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±4.1).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (21 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -5% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +3%, asistencias +3%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (17 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +4%, asistencias +3%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 9.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 32.5 | 31.5 | 23.5 | 24.0 |
| Robos | 1.4 | 1.0 | 1.0 | 0.6 | 0.5 |
| % de las pérdidas del rival que roba | 14.6% | 10.0% | 10.2% | 7.8% | 6.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -4%, vs defensa débil +6%; rebotes: vs defensa fuerte -6%, vs defensa media +10%, vs defensa débil +2%; asistencias: vs defensa fuerte -6%, vs defensa media -20%, vs defensa débil +24%; triples: vs defensa fuerte +21%, vs defensa media +25%, vs defensa débil -34%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 65% | 67% | 70% |
| pintura | 23% | 39% | 45% | 46% |
| triple de esquina | 19% | 35% | 38% | 39% |
| triple frontal | 16% | 34% | 35% | 35% |
| media distancia | 7% | 38% | 41% | 40% |

#### Rui Hachimura (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **31.5** (± 3.8); 96 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Rui Hachimura: menos de 2.5 triples** (61%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.2 triples?** (línea 2.5; 31.5 minutos esperados)

En corto:

- La pasó en 10 de 18 esta temporada (falló con 3, 3, 4, 4)
- Con 28+ minutos (hoy se esperan 32): 5 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 11 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 7 de 11, con 2.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Su zona principal es triple frontal (29% de sus tiros, 43% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 42% (44% de acierto), creado 24% (44% de acierto), penetración 22% (51% de acierto); en recibe y tira el rival es #27 de 30 en lo que deja (#1 = el que más; 1.02 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.9 triples intentados esperados al 42%
- El rival no tiene a LaMelo Ball (3.3 triples por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.8).
- ➖ Forma: 2.6 en sus últimos 5, 2.3 esta temporada (18 partidos), 1.9 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 4.9 triples intentados (su ritmo 6.1 por 36'; el rival concede -8% de triples en su reparto) × 42% esperado.
- ✅ Defensa: el rival concede -10% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 1, 2 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ❌ Bajas del rival: sin LaMelo Ball (titular); +1.7% en esta estadística.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: falla en partidos normales (6 de 18 esta temporada).
- Triples **2.2** (por componentes 2.1 · por tasa por minuto y defensa rival 2.2): 4.9 triples intentados (su ritmo 6.1 por 36'; el rival concede -8% de triples en su reparto) × 42% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 31.1 | 30.4 | 29.7 | 29.8 |
| Triples anotados | 2.6 | 2.4 | 2.3 | 1.9 | 1.5 |
| Triples intentados | 5.8 | 5.1 | 5.6 | 4.1 | 4.2 |
| % triples | 44.8% | 47.1% | 42.0% | 46.6% | 35.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +4%, vs defensa débil +6%; rebotes: vs defensa fuerte -18%, vs defensa media +16%, vs defensa débil +8%; asistencias: vs defensa fuerte -20%, vs defensa media +16%, vs defensa débil +3%; triples: vs defensa fuerte -18%, vs defensa media +18%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 43% | 35% | 34% |
| media distancia | 21% | 45% | 41% | 39% |
| bajo el aro | 19% | 65% | 67% | 64% |
| triple de esquina | 16% | 44% | 38% | 37% |
| pintura | 15% | 47% | 45% | 42% |

#### Ayo Dosunmu (bases/escoltas) vs LA Clippers

- Minutos esperados: **34.4** (± 3.0); 101 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +3%, asistencias +6%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -3%, asistencias +2%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Ayo Dosunmu: menos de 9.5 reb+ast** (60%). Con 80% de probabilidad: más de 4.5 / menos de 12.5.
- Defensa de LA Clippers contra bases/escoltas en reb+ast: +0% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 8.7 reb+ast?** (línea 9.5; 34.4 minutos esperados)

En corto:

- La pasó en 17 de 22 esta temporada (falló con 12, 12, 20, 12)
- Con 30+ minutos (hoy se esperan 34): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 15 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 8 de 11, con 9.0 de media (últimos 60 partidos)
- El rival es #22 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #18 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #14 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 39.0 tiros fallados del rival y 33.5 de su equipo por partido; se queda el 9% y el 1%; el rival falla 46.7 tiros por partido (#24 de 30, #1 = el que más falla)
- Su equipo no tiene a LaMelo Ball, Anthony Edwards: más tiros y balón para él
- Minutos: 34 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 34.4 esperados (titular, ±3.0).
- ✅ Forma: 8.6 en sus últimos 5, 8.0 esta temporada (22 partidos), 7.6 la temporada pasada (línea 9.5).
- ➖ Cómo produce rebotes: defensivos 3.3 = captura el 10.0% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 47.0) × 72% del partido; ofensivos 0.8 = 2.4% de los fallos de su equipo × 45.0.
- ➖ Cómo produce asistencias: asiste el 16.2% de las canastas de sus compañeros en pista × 22.3 canastas de compañeros esperadas (su equipo 42.4 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -3% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado +0%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 9, 3, 2, 7 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +3%, asistencias +6%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -3%, asistencias +2%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: sin LaMelo Ball: más tiros para él.
- Rebotes **4.3** (por componentes 4.1 · por tasa por minuto y defensa rival 4.3): defensivos 3.3 = captura el 10.0% de los fallos del rival en pista × 45.6 fallos esperados del rival (liga 47.0) × 72% del partido; ofensivos 0.8 = 2.4% de los fallos de su equipo × 45.0.
- Asistencias **4.4** (por componentes 3.9 · por tasa por minuto y defensa rival 4.4): asiste el 16.2% de las canastas de sus compañeros en pista × 22.3 canastas de compañeros esperadas (su equipo 42.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.4 | 34.5 | 32.6 | 27.5 | 26.8 |
| Rebotes | 4.0 | 4.0 | 4.4 | 3.5 | 3.2 |
| % de los fallos del rival que captura | 8.7% | 9.0% | 9.9% | 9.9% | 11.5% |
| % de los fallos de su equipo que captura | 1.8% | 1.5% | 2.5% | 2.5% | 1.0% |
| Asistencias | 4.6 | 3.6 | 3.7 | 3.7 | 2.0 |
| % de las canastas de compañeros que asiste | 17.4% | 15.1% | 15.7% | 17.8% | 9.1% |
| Pérdidas por jugada | 9.8% | 14.0% | 13.5% | 10.6% | 12.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -11%, vs defensa débil +13%; rebotes: vs defensa fuerte -15%, vs defensa media -13%, vs defensa débil +28%; asistencias: vs defensa fuerte +4%, vs defensa media -10%, vs defensa débil +5%; triples: vs defensa fuerte -4%, vs defensa media -12%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 39% | 66% | 67% | 70% |
| triple frontal | 26% | 44% | 35% | 35% |
| pintura | 21% | 39% | 45% | 46% |
| triple de esquina | 11% | 40% | 38% | 39% |
| media distancia | 3% | 44% | 41% | 40% |
