# Props NBA 2026-12-25

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 52 de 21
- ✅ Props de línea principal: muestra: 1203 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.5% vs prometido 68.4%
- ✅ Picks seguros: muestra: 892 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.2% vs prometido 86.2%
- ⬜ Props con cuota: beneficio positivo: -28.58 u en 1203
- ✅ Combinadas: muestra: 417 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 38.4% vs prometido 35.2%

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 24 | 13 | 54% | 61% | - |
| Bet builder | 174 | 77 | 44% | 41% | - |
| Segura cuota 10+ | 9 | 0 | 0% | 13% | -9.00 u en 9 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 42 | 26 | 62% | 48% | +12.98 u en 42 |
| Segura cuota 3+ | 35 | 15 | 43% | 34% | +10.87 u en 35 |
| Segura cuota 5+ | 27 | 3 | 11% | 22% | -12.36 u en 27 |
| Doble de bet builders | 38 | 9 | 24% | 21% | - |
| Combinada segura B (principales) | 42 | 16 | 38% | 28% | +11.14 u en 42 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Denver Nuggets @ Golden State Warriors + Oklahoma City Thunder @ Minnesota Timberwolves

Probabilidad de acertar los dos bet builders: **20%** (1 de cada 5); cuota justa **5.05**.

**Denver Nuggets @ Golden State Warriors** — acertar las 4: **54%**, cuota justa 1.85

- Brandin Podziemski 3+ asistencias (77%; esperado 5.2; últ. 10: 8/10)
- Cameron Johnson 1+ triples (81%; esperado 1.7; últ. 10: 10/10)
- Rui Hachimura 1+ triples (86%; esperado 2.2; últ. 10: 10/10)

**Oklahoma City Thunder @ Minnesota Timberwolves** — acertar las 4: **37%**, cuota justa 2.73

- Isaiah Hartenstein 3+ asistencias (72%; esperado 4.3; últ. 10: 6/10)
- Jaden McDaniels 5+ rebotes (76%; esperado 6.9; últ. 10: 7/10)
- Shai Gilgeous-Alexander 1+ triples (81%; esperado 1.9; últ. 10: 8/10)
- Kenrich Williams 1+ triples (82%; esperado 1.8; últ. 10: 9/10)

**San Antonio Spurs @ New York Knicks** — acertar las 4: **30%**, cuota justa 3.35

- Jalen Brunson 22+ puntos (72%; esperado 26.7; últ. 10: 7/10)
- OG Anunoby 12+ puntos (73%; esperado 15.0; últ. 10: 8/10)
- Karl-Anthony Towns 3+ asistencias (73%; esperado 4.0; últ. 10: 7/10)
- Stephon Castle 14+ puntos (74%; esperado 17.3; últ. 10: 10/10)

## Combinada segura del día

**Opción A, líneas alternativas (la más segura):** el pick seguro más probable de cada partido, de titulares estables. Búscalas en las líneas alternativas de tu casa ("15+", "20+"...): cada una vale la pena si paga al menos su cuota mínima.

| Partido | Selección | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| San Antonio Spurs @ New York Knicks | **Mikal Bridges: más de 6.5 puntos** | **87%** | 1.15 | 14.3 | 9/10 |
| Denver Nuggets @ Golden State Warriors | **Yaxel Lendeborg: más de 3.5 asistencias** | **81%** | 1.23 | 6.8 | 8/10 |

| Selecciones | Probabilidad de acertar todas |
|---|---|
| 2 | **70%** |

**Opción B, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| San Antonio Spurs @ New York Knicks | **Julian Champagnie: más de 4.5 reb+ast**<br>el rival concede -3% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3% | **75%** | 1.51 | 8/10 | 26/33 |
| Oklahoma City Thunder @ Minnesota Timberwolves | **Jaden McDaniels: menos de 4.5 asistencias**<br>el rival concede -2% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -2% | **66%** | 1.66 | 7/10 | 22/30 |
| Philadelphia 76ers @ Los Angeles Lakers | **VJ Edgecombe: más de 3.5 asistencias**<br>el rival concede +9% de asistencias por minuto a bases/escoltas (defensa débil); ajuste aplicado +9% | **66%** | 1.62 | 8/10 | 19/29 |
| Denver Nuggets @ Golden State Warriors | **Cameron Johnson: más de 0.5 robos**<br>el rival concede +4% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +4% | **66%** | 1.51 | 7/10 | 20/25 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **49%** | 2.51 |
| 3 | **33%** | 4.08 |
| 4 | **21%** | 6.17 |

**Julian Champagnie: más de 4.5 reb+ast** (75%):

- La pasó en 26 de 33 esta temporada (falló con 4, 4, 2, 4)
- Con 28+ minutos (hoy se esperan 32): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 13 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 10 de 10, con 8.0 de media (últimos 60 partidos)
- El rival es #20 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #28 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #28 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 33.2 tiros fallados del rival y 32.7 de su equipo por partido; se queda el 14% y el 4%; el rival falla 48.6 tiros por partido (#9 de 30, #1 = el que más falla)
- El rival no tiene a Landry Shamet (5.4 reb+ast por partido)
- Minutos: 32 esperados (titular, ±3)

**Jaden McDaniels: menos de 4.5 asistencias** (66%):

- La pasó en 22 de 30 esta temporada (falló con 7, 7, 7, 5)
- Con 34+ minutos (hoy se esperan 38): 5 de 9 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 25 de 34 (74%)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 34+ minutos: 4 de 6, con 3.2 de media (últimos 60 partidos)
- El rival es #19 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.7%
- Oportunidades: asiste el 14% de las canastas de sus compañeros con él en pista
- El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
- Minutos: 38 esperados (titular, ±3)

**VJ Edgecombe: más de 3.5 asistencias** (66%):

- La pasó en 19 de 29 esta temporada (falló con 3, 3, 3, 2)
- Con 30+ minutos (hoy se esperan 34): 13 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 12 de 25 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 9 de 11, con 6.1 de media (últimos 60 partidos)
- El rival es #2 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
- Asistencias esperadas: 4.9 por partido si sus compañeros metieran lo normal (tiene 4.8; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.8%
- Oportunidades: asiste el 18% de las canastas de sus compañeros con él en pista
- El rival no tiene a Luka Doncic (8.0 asistencias por partido)
- Su equipo no tiene a Joel Embiid: más tiros y balón para él
- Minutos: 34 esperados (titular, ±4)

**Cameron Johnson: más de 0.5 robos** (66%):

- La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 18 de 25, con 1.3 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.3 balones por partido con él en pista y robó el 19%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.3 por partido)
- El rival no tiene a Draymond Green (0.9 robos por partido)
- Minutos: 24 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| San Antonio Spurs @ New York Knicks | **Julian Champagnie: más de 4.5 reb+ast** | **75%** | 83% | 62% | 7.5 ± 2.8 | 8/10 | 26/33 | 8, 8, 4, 5, 11 | 1.51 (66%) |
| San Antonio Spurs @ New York Knicks | **Jalen Brunson: más de 20.5 puntos** | **67%** | 77% | 53% | 26.7 ± 6.9 | 7/10 | 23/29 | 45, 36, 32, 20, 30 | 1.77 (57%) |
| Oklahoma City Thunder @ Minnesota Timberwolves | **Jaden McDaniels: menos de 4.5 asistencias** | **66%** | 72% | 57% | 3.3 ± 1.8 | 7/10 | 22/30 | 5, 1, 4, 2, 3 | 1.66 (60%) |
| Philadelphia 76ers @ Los Angeles Lakers | **VJ Edgecombe: más de 3.5 asistencias** | **66%** | 72% | 58% | 4.9 ± 2.3 | 8/10 | 19/29 | 2, 3 | 1.62 (62%) |
| Denver Nuggets @ Golden State Warriors | **Cameron Johnson: más de 0.5 robos** | **66%** | 67% | 63% | 1.1 ± 1.1 | 7/10 | 20/25 | 0, 1, 0, 1 | 1.51 (66%) |
| Miami Heat @ Boston Celtics | **Jayson Tatum: más de 0.5 robos** | **66%** | 67% | 63% | 1.1 ± 1.1 | 7/10 | 17/28 | 2 | 1.48 (67%) |
| Miami Heat @ Boston Celtics | **Giannis Antetokounmpo: más de 0.5 tapones** | **65%** | 67% | 62% | 1.2 ± 1.2 | 9/10 | 22/28 | 1 | 1.49 (67%) |
| San Antonio Spurs @ New York Knicks | **Jalen Brunson: más de 26.5 pts+ast** | **63%** | 73% | 48% | 32.0 ± 7.3 | 7/10 | 21/29 | 48, 43, 37, 26, 32 | 1.94 (52%) |
| San Antonio Spurs @ New York Knicks | **Stephon Castle: más de 3.5 rebotes** | **62%** | 70% | 51% | 4.9 ± 2.4 | 7/10 | 25/32 | 5, 5, 5, 4, 8 | 1.85 (54%) |
| Denver Nuggets @ Golden State Warriors | **Rui Hachimura: más de 1.5 triples** | **62%** | 64% | 60% | 2.2 ± 1.5 | 8/10 | 18/25 | 3, 4, 2, 4 | 1.56 (64%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.51, probabilidad de acertar todas **49%** (1 de cada 2)

- Julian Champagnie: más de 4.5 reb+ast (75%, cuota 1.51) — San Antonio Spurs @ New York Knicks — 5 factores a favor, 1 en contra
  - La pasó en 26 de 33 esta temporada (falló con 4, 4, 2, 4)
  - Con 28+ minutos (hoy se esperan 32): 13 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 13 de 15 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 28+ minutos: 10 de 10, con 8.0 de media (últimos 60 partidos)
  - El rival es #20 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
  - El rival es #28 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #28 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 33.2 tiros fallados del rival y 32.7 de su equipo por partido; se queda el 14% y el 4%; el rival falla 48.6 tiros por partido (#9 de 30, #1 = el que más falla)
  - El rival no tiene a Landry Shamet (5.4 reb+ast por partido)
  - Minutos: 32 esperados (titular, ±3)
- Jaden McDaniels: menos de 4.5 asistencias (66%, cuota 1.66) — Oklahoma City Thunder @ Minnesota Timberwolves — 5 factores a favor, 1 en contra
  - La pasó en 22 de 30 esta temporada (falló con 7, 7, 7, 5)
  - Con 34+ minutos (hoy se esperan 38): 5 de 9 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 25 de 34 (74%)
  - Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 12 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 34+ minutos: 4 de 6, con 3.2 de media (últimos 60 partidos)
  - El rival es #19 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
  - Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.7%
  - Oportunidades: asiste el 14% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
  - Minutos: 38 esperados (titular, ±3)

**Segura, cuota 3+ (3 patas):** cuota 4.08, probabilidad de acertar todas **33%** (1 de cada 3)

- Julian Champagnie: más de 4.5 reb+ast (75%, cuota 1.51) — San Antonio Spurs @ New York Knicks — 5 factores a favor, 1 en contra
  - La pasó en 26 de 33 esta temporada (falló con 4, 4, 2, 4)
  - Con 28+ minutos (hoy se esperan 32): 13 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 13 de 15 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 28+ minutos: 10 de 10, con 8.0 de media (últimos 60 partidos)
  - El rival es #20 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
  - El rival es #28 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #28 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 33.2 tiros fallados del rival y 32.7 de su equipo por partido; se queda el 14% y el 4%; el rival falla 48.6 tiros por partido (#9 de 30, #1 = el que más falla)
  - El rival no tiene a Landry Shamet (5.4 reb+ast por partido)
  - Minutos: 32 esperados (titular, ±3)
- Jaden McDaniels: menos de 4.5 asistencias (66%, cuota 1.66) — Oklahoma City Thunder @ Minnesota Timberwolves — 5 factores a favor, 1 en contra
  - La pasó en 22 de 30 esta temporada (falló con 7, 7, 7, 5)
  - Con 34+ minutos (hoy se esperan 38): 5 de 9 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 25 de 34 (74%)
  - Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 12 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 34+ minutos: 4 de 6, con 3.2 de media (últimos 60 partidos)
  - El rival es #19 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
  - Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.7%
  - Oportunidades: asiste el 14% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
  - Minutos: 38 esperados (titular, ±3)
- VJ Edgecombe: más de 3.5 asistencias (66%, cuota 1.62) — Philadelphia 76ers @ Los Angeles Lakers — 5 factores a favor, 1 en contra
  - La pasó en 19 de 29 esta temporada (falló con 3, 3, 3, 2)
  - Con 30+ minutos (hoy se esperan 34): 13 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a bases/escoltas: 12 de 25 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 30+ minutos: 9 de 11, con 6.1 de media (últimos 60 partidos)
  - El rival es #2 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
  - Asistencias esperadas: 4.9 por partido si sus compañeros metieran lo normal (tiene 4.8; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.8%
  - Oportunidades: asiste el 18% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Luka Doncic (8.0 asistencias por partido)
  - Su equipo no tiene a Joel Embiid: más tiros y balón para él
  - Minutos: 34 esperados (titular, ±4)

**Segura, cuota 5+ (4 patas):** cuota 6.17, probabilidad de acertar todas **21%** (1 de cada 5)

- Julian Champagnie: más de 4.5 reb+ast (75%, cuota 1.51) — San Antonio Spurs @ New York Knicks — 5 factores a favor, 1 en contra
  - La pasó en 26 de 33 esta temporada (falló con 4, 4, 2, 4)
  - Con 28+ minutos (hoy se esperan 32): 13 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 13 de 15 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 28+ minutos: 10 de 10, con 8.0 de media (últimos 60 partidos)
  - El rival es #20 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
  - El rival es #28 de 30 en rebotes que concede en total (#1 = el que más)
  - El rival es #28 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
  - Rebotes disponibles con él en pista (últimos 10): 33.2 tiros fallados del rival y 32.7 de su equipo por partido; se queda el 14% y el 4%; el rival falla 48.6 tiros por partido (#9 de 30, #1 = el que más falla)
  - El rival no tiene a Landry Shamet (5.4 reb+ast por partido)
  - Minutos: 32 esperados (titular, ±3)
- Jaden McDaniels: menos de 4.5 asistencias (66%, cuota 1.66) — Oklahoma City Thunder @ Minnesota Timberwolves — 5 factores a favor, 1 en contra
  - La pasó en 22 de 30 esta temporada (falló con 7, 7, 7, 5)
  - Con 34+ minutos (hoy se esperan 38): 5 de 9 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 25 de 34 (74%)
  - Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 12 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 34+ minutos: 4 de 6, con 3.2 de media (últimos 60 partidos)
  - El rival es #19 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
  - Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.7%
  - Oportunidades: asiste el 14% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
  - Minutos: 38 esperados (titular, ±3)
- VJ Edgecombe: más de 3.5 asistencias (66%, cuota 1.62) — Philadelphia 76ers @ Los Angeles Lakers — 5 factores a favor, 1 en contra
  - La pasó en 19 de 29 esta temporada (falló con 3, 3, 3, 2)
  - Con 30+ minutos (hoy se esperan 34): 13 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a bases/escoltas: 12 de 25 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 30+ minutos: 9 de 11, con 6.1 de media (últimos 60 partidos)
  - El rival es #2 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
  - Asistencias esperadas: 4.9 por partido si sus compañeros metieran lo normal (tiene 4.8; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.8%
  - Oportunidades: asiste el 18% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Luka Doncic (8.0 asistencias por partido)
  - Su equipo no tiene a Joel Embiid: más tiros y balón para él
  - Minutos: 34 esperados (titular, ±4)
- Cameron Johnson: más de 0.5 robos (66%, cuota 1.51) — Denver Nuggets @ Golden State Warriors — 4 factores a favor, 0 en contra
  - La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
  - Con 20+ minutos (hoy se esperan 24): 10 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 11 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 20+ minutos: 18 de 25, con 1.3 de media (últimos 60 partidos)
  - El rival es #10 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 7.3 balones por partido con él en pista y robó el 19%
  - El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.3 por partido)
  - El rival no tiene a Draymond Green (0.9 robos por partido)
  - Minutos: 24 esperados (titular, ±4)

**Segura, cuota 10+ (5 patas):** cuota 10.69, probabilidad de acertar todas **13%** (1 de cada 8)

- Jalen Brunson: más de 20.5 puntos (67%, cuota 1.77) — San Antonio Spurs @ New York Knicks — 4 factores a favor, 1 en contra
  - La pasó en 23 de 29 esta temporada (falló con 17, 13, 20, 19)
  - Con 33+ minutos (hoy se esperan 37): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en puntos a bases/escoltas: 7 de 12 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 33+ minutos: 14 de 21, con 26.0 de media (últimos 60 partidos)
  - El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
  - Su zona principal es pintura (29% de sus tiros, 46% de acierto); el rival es #26 de 30 en acierto que deja ahí (42%, liga 45%)
  - Su segunda zona es triple frontal (29% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
  - El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
  - Puntería: en sus últimos 10 metió el 94% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
  - Cómo tira (últimos 15): creado 43% (41% de acierto), penetración 35% (47% de acierto), recibe y tira 14% (30% de acierto); en creado el rival es #29 de 30 en lo que deja (#1 = el que más; 0.87 puntos por tiro frente a 0.94 de media)
  - Oportunidades: 23.0 tiros de campo y 5.7 libres esperados (0.99 puntos por tiro)
  - Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 0.9 así por partido (ajuste aplicado -0.5%)
  - Minutos: 37 esperados (titular, ±3)
- Jaden McDaniels: menos de 4.5 asistencias (66%, cuota 1.66) — Oklahoma City Thunder @ Minnesota Timberwolves — 5 factores a favor, 1 en contra
  - La pasó en 22 de 30 esta temporada (falló con 7, 7, 7, 5)
  - Con 34+ minutos (hoy se esperan 38): 5 de 9 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 25 de 34 (74%)
  - Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 12 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 34+ minutos: 4 de 6, con 3.2 de media (últimos 60 partidos)
  - El rival es #19 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
  - Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.7%
  - Oportunidades: asiste el 14% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
  - Minutos: 38 esperados (titular, ±3)
- VJ Edgecombe: más de 3.5 asistencias (66%, cuota 1.62) — Philadelphia 76ers @ Los Angeles Lakers — 5 factores a favor, 1 en contra
  - La pasó en 19 de 29 esta temporada (falló con 3, 3, 3, 2)
  - Con 30+ minutos (hoy se esperan 34): 13 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a bases/escoltas: 12 de 25 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 30+ minutos: 9 de 11, con 6.1 de media (últimos 60 partidos)
  - El rival es #2 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +9% frente a la media)
  - Asistencias esperadas: 4.9 por partido si sus compañeros metieran lo normal (tiene 4.8; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.8%
  - Oportunidades: asiste el 18% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Luka Doncic (8.0 asistencias por partido)
  - Su equipo no tiene a Joel Embiid: más tiros y balón para él
  - Minutos: 34 esperados (titular, ±4)
- Cameron Johnson: más de 0.5 robos (66%, cuota 1.51) — Denver Nuggets @ Golden State Warriors — 4 factores a favor, 0 en contra
  - La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
  - Con 20+ minutos (hoy se esperan 24): 10 de 14 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 11 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 20+ minutos: 18 de 25, con 1.3 de media (últimos 60 partidos)
  - El rival es #10 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 7.3 balones por partido con él en pista y robó el 19%
  - El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.3 por partido)
  - El rival no tiene a Draymond Green (0.9 robos por partido)
  - Minutos: 24 esperados (titular, ±4)
- Jayson Tatum: más de 0.5 robos (66%, cuota 1.48) — Miami Heat @ Boston Celtics — 5 factores a favor, 0 en contra
  - La pasó en 17 de 28 esta temporada (falló con 0, 0, 0, 0)
  - Con 33+ minutos (hoy se esperan 37): 9 de 12 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 20 (últimos 40 partidos)
  - Contra defensas medias como la de hoy y con 33+ minutos: 3 de 6, con 0.8 de media (últimos 60 partidos)
  - El rival es #12 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 11.8 balones por partido con él en pista y robó el 10%
  - El rival es #22 de 30 en balones que pierde (#1 = el que más; 13.4 por partido)
  - Minutos: 37 esperados (titular, ±4)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| San Antonio Spurs @ New York Knicks | Mikal Bridges | **más de 6.5 puntos** | **87%** | 1.15 | 14.3 | 9/10 |
| San Antonio Spurs @ New York Knicks | Stephon Castle | **más de 19.5 pts+reb+ast** | **87%** | 1.15 | 28.8 | 10/10 |
| San Antonio Spurs @ New York Knicks | Stephon Castle | **más de 10.5 puntos** | **86%** | 1.17 | 17.3 | 10/10 |
| San Antonio Spurs @ New York Knicks | Mikal Bridges | **más de 13.5 pts+reb+ast** | **86%** | 1.17 | 22.1 | 9/10 |
| San Antonio Spurs @ New York Knicks | OG Anunoby | **más de 9.5 puntos** | **86%** | 1.17 | 15.0 | 10/10 |
| San Antonio Spurs @ New York Knicks | Dylan Harper | **más de 9.5 puntos** | **85%** | 1.17 | 17.5 | 9/10 |
| San Antonio Spurs @ New York Knicks | Jalen Brunson | **más de 18.5 puntos** | **85%** | 1.18 | 26.7 | 8/10 |
| San Antonio Spurs @ New York Knicks | Dylan Harper | **más de 18.5 pts+reb+ast** | **82%** | 1.22 | 26.8 | 9/10 |
| Denver Nuggets @ Golden State Warriors | Yaxel Lendeborg | **más de 3.5 asistencias** | **81%** | 1.23 | 6.8 | 8/10 |
| Denver Nuggets @ Golden State Warriors | Brandin Podziemski | **más de 23.5 pts+reb+ast** | **80%** | 1.24 | 32.8 | 7/10 |
| San Antonio Spurs @ New York Knicks | Jalen Brunson | **más de 27.5 pts+reb+ast** | **78%** | 1.28 | 34.9 | 7/10 |
| Denver Nuggets @ Golden State Warriors | Brandin Podziemski | **más de 14.5 puntos** | **78%** | 1.28 | 21.1 | 7/10 |
| San Antonio Spurs @ New York Knicks | Karl-Anthony Towns | **más de 31.5 pts+reb+ast** | **76%** | 1.31 | 37.6 | 8/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| San Antonio Spurs @ New York Knicks | **Victor Wembanyama: menos de 2.5 robos** | **84%** | 88% | 79% | 1.1 ± 1.1 | 9/10 | 27/30 | 0, 0, 2, 2, 1 | 1.22 (82%) |
| San Antonio Spurs @ New York Knicks | **Carter Bryant: menos de 9.5 puntos** ⚠️ suplente | **82%** | 74% | 95% | 7.0 ± 4.4 | 8/10 | 28/32 | 0, 5, 3, 0, 1 | 1.03 (97%) |
| San Antonio Spurs @ New York Knicks | **OG Anunoby: menos de 3.5 asistencias** | **79%** | 82% | 74% | 2.0 ± 1.6 | 9/10 | 22/24 | 0, 1, 1, 3, 0 | 1.28 (78%) |
| San Antonio Spurs @ New York Knicks | **OG Anunoby: menos de 1.5 robos** | **78%** | 75% | 84% | 1.0 ± 1.1 | 8/10 | 18/24 | 3, 1, 0, 2, 1 | 1.15 (87%) |
| San Antonio Spurs @ New York Knicks | **Mikal Bridges: más de 8.5 pts+reb+ast** | **78%** | 94% | 53% | 22.1 ± 6.6 | 10/10 | 25/30 | 20, 11, 9, 32, 15 | 1.77 (56%) |
| San Antonio Spurs @ New York Knicks | **Jose Alvarado: menos de 9.5 puntos** ⚠️ suplente | **77%** | 80% | 72% | 5.2 ± 4.7 | 9/10 | 19/22 | 0, 8, 4, 2, 7 | 1.28 (78%) |
| San Antonio Spurs @ New York Knicks | **Mikal Bridges: más de 2.5 puntos** | **77%** | 95% | 50% | 14.3 ± 6.1 | 10/10 | 28/30 | 14, 7, 2, 20, 9 | 2.00 (50%) |
| San Antonio Spurs @ New York Knicks | **Stephon Castle: más de 12.5 pts+ast** | **76%** | 92% | 52% | 23.9 ± 7.3 | 10/10 | 30/32 | 10, 18, 28, 18, 20 | 1.83 (55%) |
| San Antonio Spurs @ New York Knicks | **Mikal Bridges: más de 4.5 pts+ast** | **76%** | 95% | 47% | 17.7 ± 6.4 | 10/10 | 27/30 | 18, 9, 4, 26, 12 | 1.98 (51%) |
| San Antonio Spurs @ New York Knicks | **Mikal Bridges: más de 6.5 pts+reb** | **76%** | 93% | 49% | 18.7 ± 6.4 | 9/10 | 26/30 | 16, 9, 7, 26, 12 | 1.89 (53%) |
| San Antonio Spurs @ New York Knicks | **Dylan Harper: más de 7.5 puntos** | **76%** | 91% | 53% | 17.5 ± 6.8 | 9/10 | 25/26 | 25, 21, 13, 15, 16 | 1.77 (57%) |
| San Antonio Spurs @ New York Knicks | **OG Anunoby: más de 6.5 puntos** | **75%** | 93% | 49% | 15.0 ± 5.0 | 10/10 | 24/24 | 11, 33, 28, 17, 17 | 2.00 (50%) |
| San Antonio Spurs @ New York Knicks | **Julian Champagnie: más de 2.5 rebotes** | **75%** | 88% | 57% | 5.6 ± 2.4 | 9/10 | 30/33 | 7, 5, 1, 4, 10 | 1.62 (62%) |
| San Antonio Spurs @ New York Knicks | **Stephon Castle: más de 16.5 pts+reb+ast** | **75%** | 92% | 50% | 28.8 ± 7.9 | 10/10 | 30/32 | 15, 23, 33, 22, 28 | 1.92 (52%) |
| San Antonio Spurs @ New York Knicks | **Dylan Harper: más de 11.5 pts+reb** | **75%** | 90% | 53% | 22.4 ± 7.5 | 9/10 | 25/26 | 30, 25, 22, 21, 24 | 1.85 (54%) |
| San Antonio Spurs @ New York Knicks | **Josh Hart: menos de 2.5 triples** | **75%** | 73% | 78% | 1.7 ± 1.5 | 7/10 | 20/25 | 3, 1, 4, 0, 0 | 1.25 (80%) |
| San Antonio Spurs @ New York Knicks | **Jalen Brunson: menos de 5.5 rebotes** | **75%** | 88% | 55% | 3.0 ± 1.7 | 10/10 | 27/29 | 3, 5, 5, 5, 3 | 1.70 (59%) |
| San Antonio Spurs @ New York Knicks | **Stephon Castle: más de 10.5 pts+reb** | **75%** | 93% | 47% | 22.3 ± 7.0 | 10/10 | 31/32 | 11, 18, 28, 18, 25 | 2.00 (50%) |
| San Antonio Spurs @ New York Knicks | **Julian Champagnie: más de 4.5 reb+ast** | **75%** | 83% | 62% | 7.5 ± 2.8 | 8/10 | 26/33 | 8, 8, 4, 5, 11 | 1.51 (66%) |
| San Antonio Spurs @ New York Knicks | **Devin Vassell: menos de 6.5 rebotes** | **74%** | 87% | 55% | 3.9 ± 2.0 | 10/10 | 29/30 | 7, 5, 4, 9, 9 | 1.64 (61%) |
| San Antonio Spurs @ New York Knicks | **Josh Hart: menos de 1.5 robos** | **74%** | 68% | 84% | 1.2 ± 1.1 | 8/10 | 16/25 | 0, 2, 0, 1, 4 | 1.15 (87%) |
| San Antonio Spurs @ New York Knicks | **OG Anunoby: más de 10.5 pts+ast** | **74%** | 87% | 55% | 17.0 ± 5.5 | 10/10 | 23/24 | 11, 34, 29, 20, 17 | 1.71 (58%) |
| San Antonio Spurs @ New York Knicks | **Stephon Castle: más de 6.5 puntos** | **74%** | 94% | 44% | 17.3 ± 6.2 | 10/10 | 30/32 | 6, 13, 23, 14, 17 | 2.14 (47%) |
| San Antonio Spurs @ New York Knicks | **Dylan Harper: menos de 9.5 asistencias** | **74%** | 92% | 46% | 4.4 ± 2.4 | 10/10 | 25/26 | 4, 3, 4, 3, 1 | 2.01 (50%) |
| San Antonio Spurs @ New York Knicks | **OG Anunoby: más de 12.5 pts+reb** | **73%** | 86% | 53% | 20.2 ± 6.5 | 9/10 | 23/24 | 19, 37, 33, 21, 20 | 1.77 (57%) |
| San Antonio Spurs @ New York Knicks | **Julian Champagnie: menos de 2.5 asistencias** | **72%** | 68% | 78% | 1.9 ± 1.4 | 8/10 | 23/33 | 1, 3, 3, 1, 1 | 1.19 (84%) |
| San Antonio Spurs @ New York Knicks | **Josh Hart: menos de 22.5 pts+reb** | **71%** | 80% | 56% | 17.3 ± 6.0 | 9/10 | 24/25 | 24, 14, 25, 6, 18 | 1.67 (60%) |
| Philadelphia 76ers @ Los Angeles Lakers | **Dean Wade: más de 0.5 robos+tapones** ⚠️ suplente | **70%** | 73% | 66% | 1.4 ± 1.2 | 6/10 | 12/18 | 1 | 1.44 (70%) |
| Oklahoma City Thunder @ Minnesota Timberwolves | **LaMelo Ball: menos de 1.5 robos** | **70%** | 75% | 64% | 1.0 ± 1.0 | 10/10 | 14/24 | 1, 0 | 1.44 (69%) |
| Philadelphia 76ers @ Los Angeles Lakers | **LeBron James: menos de 1.5 robos** | **69%** | 71% | 66% | 1.2 ± 1.1 | 9/10 | 18/23 | - | 1.40 (72%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **59%**
- 3 selecciones: **42%**
- 4 selecciones: **28%**
- 5 selecciones: **18%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Victor Wembanyama: menos de 2.5 robos (84%) — San Antonio Spurs @ New York Knicks

**¿Por qué 1.1 robos?** (línea 2.5; 33.9 minutos esperados)

En corto:

- La pasó en 27 de 30 esta temporada (falló con 3, 4, 4)
- Con 30+ minutos (hoy se esperan 34): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 19 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 19 de 20, con 1.4 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.4 balones por partido con él en pista y robó el 13%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- El rival no tiene a Landry Shamet (1.0 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.2).
- ✅ Forma: 1.0 en sus últimos 5, 1.3 esta temporada (30 partidos), 1.1 la temporada pasada (línea 2.5).
- ➖ Cómo produce robos: roba el 13.6% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -15% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -15%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 2, 2, 1 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 13.6% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 34.5 | 32.0 | 29.7 | 39.8 |
| Robos | 1.0 | 1.2 | 1.3 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 9.8% | 12.8% | 14.1% | 12.1% | 9.8% |

#### Carter Bryant: menos de 9.5 puntos (82%) — San Antonio Spurs @ New York Knicks

**¿Por qué 7.0 puntos?** (línea 9.5; 23.6 minutos esperados)

En corto:

- La pasó en 28 de 32 esta temporada (falló con 19, 10, 12, 10)
- Con 20+ minutos (hoy se esperan 24): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 21 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 7 de 9, con 7.8 de media (últimos 60 partidos)
- El rival es #21 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple de esquina (34% de sus tiros, 33% de acierto); el rival es #16 de 30 en acierto que deja ahí (38%, liga 38%)
- Su segunda zona es triple frontal (33% de sus tiros, 38% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #14 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +0% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 70% (38% de acierto), penetración 17% (67% de acierto), creado 6% (25% de acierto); en recibe y tira el rival es #20 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 6.0 tiros de campo y 0.9 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 11.7 puntos por partido al contraataque (#26 de 30, #1 = el que más); él anota 1.0 así por partido (ajuste aplicado -2.8%)
- El rival no tiene a Landry Shamet (12.0 puntos por partido)
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 23.6 esperados (suplente, ±5.4).
- ✅ Forma: 9.0 en sus últimos 5, 4.8 esta temporada (32 partidos), 4.7 la temporada pasada (línea 9.5).
- ➖ Cómo produce puntos: 6.0 tiros de campo (su ritmo 9.0 por 36'; el rival concede -3% de tiros) × 1.07 puntos por tiro [triple de esquina 34% de sus tiros al 33% (rival concede 38%, liga 38%); triple frontal 33% de sus tiros al 38% (rival concede 34%, liga 35%); bajo el aro 24% de sus tiros al 67% (rival concede 66%, liga 67%)] + 0.9 tiros libres × 74%.
- ✅ Defensa: el rival concede -2% de puntos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -2%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 5, 3, 0, 1 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Landry Shamet (titular); +1.7% en esta estadística.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Puntos **7.0** (por componentes 7.1 · por tasa por minuto y defensa rival 7.2): 6.0 tiros de campo (su ritmo 9.0 por 36'; el rival concede -3% de tiros) × 1.07 puntos por tiro [triple de esquina 34% de sus tiros al 33% (rival concede 38%, liga 38%); triple frontal 33% de sus tiros al 38% (rival concede 34%, liga 35%); bajo el aro 24% de sus tiros al 67% (rival concede 66%, liga 67%)] + 0.9 tiros libres × 74%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 23.2 | 16.3 | 11.0 | 4.4 |
| Puntos | 9.0 | 6.3 | 4.8 | 3.9 | 1.8 |
| Tiros de campo intentados | 6.4 | 4.8 | 4.2 | 3.4 | 1.0 |
| % tiros de campo | 50.0% | 47.9% | 40.6% | 42.4% | 60.0% |
| Triples intentados | 4.4 | 3.2 | 3.1 | 2.0 | 0.6 |
| % triples | 40.9% | 37.5% | 35.0% | 34.8% | 66.7% |
| Tiros libres intentados | 0.8 | 0.8 | 0.5 | 0.5 | 0.4 |
| % tiros libres | 100.0% | 62.5% | 68.8% | 64.4% | 50.0% |
| Jugadas que usa por 36 min | 11.7 | 9.1 | 10.9 | 13.4 | 12.9 |

#### OG Anunoby: menos de 3.5 asistencias (79%) — San Antonio Spurs @ New York Knicks

**¿Por qué 2.0 asistencias?** (línea 3.5; 32.5 minutos esperados)

En corto:

- La pasó en 22 de 24 esta temporada (falló con 7, 8)
- Con 29+ minutos (hoy se esperan 33): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 5 de 6 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 21 de 23, con 1.5 de media (últimos 60 partidos)
- El rival es #15 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 2.5 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.0%
- Oportunidades: asiste el 9% de las canastas de sus compañeros con él en pista
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.0).
- ✅ Forma: 2.6 en sus últimos 5, 2.2 esta temporada (24 partidos), 2.0 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 9.4% de las canastas de sus compañeros en pista × 21.7 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1, 3, 0 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.0** (por componentes 2.0 · por tasa por minuto y defensa rival 2.0): asiste el 9.4% de las canastas de sus compañeros en pista × 21.7 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 32.9 | 33.5 | 33.5 | 36.0 |
| Asistencias | 2.6 | 2.5 | 2.2 | 2.0 | 1.0 |
| % de las canastas de compañeros que asiste | 11.6% | 10.8% | 9.4% | 8.0% | 4.4% |
| Pérdidas por jugada | 9.4% | 7.3% | 10.7% | 10.1% | 3.9% |

#### OG Anunoby: menos de 1.5 robos (78%) — San Antonio Spurs @ New York Knicks

**¿Por qué 1.0 robos?** (línea 1.5; 32.5 minutos esperados)

En corto:

- La pasó en 18 de 24 esta temporada (falló con 3, 5, 2, 3)
- Con 29+ minutos (hoy se esperan 33): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 14 de 21, con 1.4 de media (últimos 60 partidos)
- El rival es #27 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 13%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.0).
- ✅ Forma: 0.4 en sus últimos 5, 1.2 esta temporada (24 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.2% de las pérdidas del rival en pista × 11.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -10% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -10%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 1, 0, 2, 1 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 12.2% de las pérdidas del rival en pista × 11.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 32.9 | 33.5 | 33.5 | 36.0 |
| Robos | 0.4 | 1.3 | 1.2 | 1.5 | 1.4 |
| % de las pérdidas del rival que roba | 4.5% | 13.0% | 12.0% | 15.4% | 14.9% |

#### Mikal Bridges: más de 8.5 pts+reb+ast (78%) — San Antonio Spurs @ New York Knicks

**¿Por qué 22.1 pts+reb+ast?** (línea 8.5; 36.5 minutos esperados)

En corto:

- La pasó en 25 de 30 esta temporada (falló con 5, 8, 3, 5)
- Con 32+ minutos (hoy se esperan 36): 10 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 9 de 9, con 20.9 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (20% de sus tiros, 77% de acierto); el rival es #29 de 30 en acierto que deja ahí (63%, liga 67%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 49% (39% de acierto), creado 29% (47% de acierto), penetración 11% (70% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 13.5 tiros de campo y 1.0 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 3.1 así por partido (ajuste aplicado -2.5%)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.1).
- ✅ Forma: 25.8 en sus últimos 5, 18.4 esta temporada (30 partidos), 19.4 la temporada pasada (línea 8.5).
- ➖ Cómo produce puntos: 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- ➖ Cómo produce rebotes: defensivos 3.3 = captura el 9.1% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 76% del partido; ofensivos 1.1 = 2.9% de los fallos de su equipo × 49.9.
- ➖ Cómo produce asistencias: asiste el 14.5% de las canastas de sus compañeros en pista × 24.2 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'6", 1.6 pulgadas más que los bases/escoltas del rival (+0.9% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 20, 11, 9, 32, 15 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **14.3** (por componentes 15.0 · por tasa por minuto y defensa rival 14.7): 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- Rebotes **4.4** (por componentes 4.4 · por tasa por minuto y defensa rival 4.4): defensivos 3.3 = captura el 9.1% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 76% del partido; ofensivos 1.1 = 2.9% de los fallos de su equipo × 49.9.
- Asistencias **3.4** (por componentes 3.5 · por tasa por minuto y defensa rival 3.4): asiste el 14.5% de las canastas de sus compañeros en pista × 24.2 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.8 | 35.8 | 30.2 | 32.8 | 33.0 |
| Puntos | 18.8 | 17.9 | 11.8 | 14.0 | 10.4 |
| Tiros de campo intentados | 16.2 | 15.1 | 10.6 | 11.5 | 8.6 |
| % tiros de campo | 45.7% | 47.0% | 45.3% | 49.2% | 46.5% |
| Triples intentados | 10.2 | 8.7 | 5.2 | 4.8 | 3.8 |
| % triples | 39.2% | 36.8% | 34.4% | 35.6% | 42.1% |
| Tiros libres intentados | 0.0 | 0.8 | 0.5 | 1.2 | 1.2 |
| % tiros libres | - | 62.5% | 68.8% | 84.8% | 66.7% |
| Jugadas que usa por 36 min | 17.0 | 16.6 | 14.4 | 14.3 | 10.6 |
| Rebotes | 3.2 | 3.6 | 3.7 | 3.6 | 3.6 |
| % de los fallos del rival que captura | 6.6% | 8.2% | 9.1% | 8.7% | 9.2% |
| % de los fallos de su equipo que captura | 2.2% | 2.3% | 3.2% | 2.6% | 1.2% |
| Asistencias | 3.8 | 4.2 | 2.9 | 3.4 | 3.4 |
| % de las canastas de compañeros que asiste | 16.1% | 17.5% | 13.8% | 13.7% | 15.5% |
| Pérdidas por jugada | 6.9% | 6.6% | 10.5% | 7.7% | 6.2% |

#### Jose Alvarado: menos de 9.5 puntos (77%) — San Antonio Spurs @ New York Knicks

**¿Por qué 5.2 puntos?** (línea 9.5; 14.6 minutos esperados)

En corto:

- La pasó en 19 de 22 esta temporada (falló con 10, 21, 11)
- Con 11+ minutos (hoy se esperan 15): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 13 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 11+ minutos: 13 de 16, con 5.9 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (45% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 107% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 61% (46% de acierto), penetración 18% (64% de acierto), creado 16% (60% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 4.7 tiros de campo y 0.4 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 0.5 así por partido (ajuste aplicado -2.0%)
- Minutos: 15 esperados (suplente, ±8)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 14.6 esperados (suplente, ±8.4).
- ✅ Forma: 4.8 en sus últimos 5, 4.5 esta temporada (22 partidos), 6.0 la temporada pasada (línea 9.5).
- ➖ Cómo produce puntos: 4.7 tiros de campo (su ritmo 11.0 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 45% de sus tiros al 36% (rival concede 35%, liga 35%); pintura 18% de sus tiros al 45% (rival concede 42%, liga 45%); triple de esquina 17% de sus tiros al 39% (rival concede 35%, liga 38%); bajo el aro 17% de sus tiros al 65% (rival concede 63%, liga 67%)] + 0.4 tiros libres × 78%.
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'0", 4.4 pulgadas menos que los bases/escoltas del rival (-0.9% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 8, 4, 2, 7 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables.
- Puntos **5.2** (por componentes 5.3 · por tasa por minuto y defensa rival 5.4): 4.7 tiros de campo (su ritmo 11.0 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 45% de sus tiros al 36% (rival concede 35%, liga 35%); pintura 18% de sus tiros al 45% (rival concede 42%, liga 45%); triple de esquina 17% de sus tiros al 39% (rival concede 35%, liga 38%); bajo el aro 17% de sus tiros al 65% (rival concede 63%, liga 67%)] + 0.4 tiros libres × 78%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 13.8 | 12.6 | 12.3 | 18.1 | 12.0 |
| Puntos | 4.8 | 3.9 | 4.5 | 6.9 | 4.2 |
| Tiros de campo intentados | 4.0 | 3.2 | 3.6 | 6.0 | 4.8 |
| % tiros de campo | 45.0% | 46.9% | 46.2% | 42.2% | 33.3% |
| Triples intentados | 3.0 | 2.2 | 2.4 | 3.7 | 2.4 |
| % triples | 40.0% | 40.9% | 42.3% | 35.7% | 25.0% |
| Tiros libres intentados | 0.0 | 0.0 | 0.2 | 0.6 | 0.6 |
| % tiros libres | - | - | 80.0% | 76.9% | 66.7% |
| Jugadas que usa por 36 min | 12.5 | 11.4 | 13.5 | 14.6 | 16.4 |

#### Mikal Bridges: más de 2.5 puntos (77%) — San Antonio Spurs @ New York Knicks

**¿Por qué 14.3 puntos?** (línea 2.5; 36.5 minutos esperados)

En corto:

- La pasó en 28 de 30 esta temporada; los fallos, en partidos raros (jugó 17 min, jugó 22 min)
- Con 32+ minutos (hoy se esperan 36): 10 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 9 de 9, con 14.6 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (20% de sus tiros, 77% de acierto); el rival es #29 de 30 en acierto que deja ahí (63%, liga 67%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 49% (39% de acierto), creado 29% (47% de acierto), penetración 11% (70% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 13.5 tiros de campo y 1.0 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 3.1 así por partido (ajuste aplicado -2.5%)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.1).
- ✅ Forma: 18.8 en sus últimos 5, 11.8 esta temporada (30 partidos), 13.2 la temporada pasada (línea 2.5).
- ➖ Cómo produce puntos: 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- ❌ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'6", 1.6 pulgadas más que los bases/escoltas del rival (+0.3% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 14, 7, 2, 20, 9 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **14.3** (por componentes 15.0 · por tasa por minuto y defensa rival 14.7): 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.8 | 35.8 | 30.2 | 32.8 | 33.0 |
| Puntos | 18.8 | 17.9 | 11.8 | 14.0 | 10.4 |
| Tiros de campo intentados | 16.2 | 15.1 | 10.6 | 11.5 | 8.6 |
| % tiros de campo | 45.7% | 47.0% | 45.3% | 49.2% | 46.5% |
| Triples intentados | 10.2 | 8.7 | 5.2 | 4.8 | 3.8 |
| % triples | 39.2% | 36.8% | 34.4% | 35.6% | 42.1% |
| Tiros libres intentados | 0.0 | 0.8 | 0.5 | 1.2 | 1.2 |
| % tiros libres | - | 62.5% | 68.8% | 84.8% | 66.7% |
| Jugadas que usa por 36 min | 17.0 | 16.6 | 14.4 | 14.3 | 10.6 |

#### Stephon Castle: más de 12.5 pts+ast (76%) — San Antonio Spurs @ New York Knicks

**¿Por qué 23.9 pts+ast?** (línea 12.5; 33.1 minutos esperados)

En corto:

- La pasó en 30 de 32 esta temporada; los fallos, en partidos raros (paliza de 26, jugó 22 min)
- Con 29+ minutos (hoy se esperan 33): 14 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 13 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 15 de 16, con 23.1 de media (últimos 60 partidos)
- El rival es #28 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Su zona principal es bajo el aro (29% de sus tiros, 63% de acierto); el rival es #24 de 30 en acierto que deja ahí (66%, liga 67%)
- Su segunda zona es triple frontal (28% de sus tiros, 37% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #15 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; +0% frente a la media)
- Puntería: en sus últimos 10 metió el 90% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): recibe y tira 34% (41% de acierto), penetración 31% (53% de acierto), creado 26% (31% de acierto); en recibe y tira el rival es #20 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 13.9 tiros de campo y 4.4 libres esperados (1.00 puntos por tiro)
- Transición: el rival concede 11.7 puntos por partido al contraataque (#26 de 30, #1 = el que más); él anota 2.3 así por partido (ajuste aplicado -2.4%)
- El rival no tiene a Landry Shamet (13.8 pts+ast por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 33.1 esperados (titular, ±3.0).
- ✅ Forma: 26.2 en sus últimos 5, 24.6 esta temporada (32 partidos), 24.1 la temporada pasada (línea 12.5).
- ➖ Cómo produce puntos: 13.9 tiros de campo (su ritmo 15.9 por 36'; el rival concede -3% de tiros) × 1.00 puntos por tiro [bajo el aro 29% de sus tiros al 63% (rival concede 66%, liga 67%); triple frontal 28% de sus tiros al 37% (rival concede 34%, liga 35%); pintura 25% de sus tiros al 40% (rival concede 42%, liga 45%)] + 4.4 tiros libres × 75%.
- ➖ Cómo produce asistencias: asiste el 29.7% de las canastas de sus compañeros en pista × 20.8 canastas de compañeros esperadas (su equipo 38.9 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -6% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%; en su zona principal (aro) el rival concede 66% (liga 67%).
- ➖ Altura: mide 6'6", 2.2 pulgadas más que los bases/escoltas del rival (+0.4% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 10, 18, 28, 18, 20 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ✅ Bajas del rival: sin Landry Shamet (titular); +1.6% en esta estadística.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **17.3** (por componentes 17.3 · por tasa por minuto y defensa rival 17.2): 13.9 tiros de campo (su ritmo 15.9 por 36'; el rival concede -3% de tiros) × 1.00 puntos por tiro [bajo el aro 29% de sus tiros al 63% (rival concede 66%, liga 67%); triple frontal 28% de sus tiros al 37% (rival concede 34%, liga 35%); pintura 25% de sus tiros al 40% (rival concede 42%, liga 45%)] + 4.4 tiros libres × 75%.
- Asistencias **6.6** (por componentes 6.2 · por tasa por minuto y defensa rival 6.7): asiste el 29.7% de las canastas de sus compañeros en pista × 20.8 canastas de compañeros esperadas (su equipo 38.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 33.8 | 31.7 | 30.7 | 31.6 |
| Puntos | 18.2 | 18.0 | 17.8 | 16.9 | 14.6 |
| Tiros de campo intentados | 14.6 | 14.3 | 14.4 | 12.3 | 12.2 |
| % tiros de campo | 42.5% | 40.6% | 43.1% | 46.3% | 37.7% |
| Triples intentados | 5.8 | 6.2 | 6.3 | 3.7 | 4.0 |
| % triples | 37.9% | 37.1% | 38.6% | 33.7% | 30.0% |
| Tiros libres intentados | 5.0 | 6.2 | 3.9 | 5.6 | 5.2 |
| % tiros libres | 72.0% | 66.1% | 74.2% | 77.0% | 80.8% |
| Jugadas que usa por 36 min | 22.5 | 21.1 | 21.3 | 20.9 | 19.7 |
| Asistencias | 8.0 | 7.3 | 6.8 | 7.2 | 4.2 |
| % de las canastas de compañeros que asiste | 38.0% | 32.1% | 30.2% | 31.2% | 20.9% |
| Pérdidas por jugada | 16.0% | 14.1% | 14.0% | 17.5% | 16.2% |

#### Mikal Bridges: más de 4.5 pts+ast (76%) — San Antonio Spurs @ New York Knicks

**¿Por qué 17.7 pts+ast?** (línea 4.5; 36.5 minutos esperados)

En corto:

- La pasó en 27 de 30 esta temporada; los fallos, en partidos raros (jugó 17 min, jugó 13 min, jugó 22 min)
- Con 32+ minutos (hoy se esperan 36): 10 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 9 de 9, con 17.3 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (20% de sus tiros, 77% de acierto); el rival es #29 de 30 en acierto que deja ahí (63%, liga 67%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 49% (39% de acierto), creado 29% (47% de acierto), penetración 11% (70% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 13.5 tiros de campo y 1.0 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 3.1 así por partido (ajuste aplicado -2.5%)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.1).
- ✅ Forma: 22.6 en sus últimos 5, 14.7 esta temporada (30 partidos), 16.3 la temporada pasada (línea 4.5).
- ➖ Cómo produce puntos: 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- ➖ Cómo produce asistencias: asiste el 14.5% de las canastas de sus compañeros en pista × 24.2 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Altura: mide 6'6", 1.6 pulgadas más que los bases/escoltas del rival (+0.3% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 18, 9, 4, 26, 12 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **14.3** (por componentes 15.0 · por tasa por minuto y defensa rival 14.7): 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- Asistencias **3.4** (por componentes 3.5 · por tasa por minuto y defensa rival 3.4): asiste el 14.5% de las canastas de sus compañeros en pista × 24.2 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.8 | 35.8 | 30.2 | 32.8 | 33.0 |
| Puntos | 18.8 | 17.9 | 11.8 | 14.0 | 10.4 |
| Tiros de campo intentados | 16.2 | 15.1 | 10.6 | 11.5 | 8.6 |
| % tiros de campo | 45.7% | 47.0% | 45.3% | 49.2% | 46.5% |
| Triples intentados | 10.2 | 8.7 | 5.2 | 4.8 | 3.8 |
| % triples | 39.2% | 36.8% | 34.4% | 35.6% | 42.1% |
| Tiros libres intentados | 0.0 | 0.8 | 0.5 | 1.2 | 1.2 |
| % tiros libres | - | 62.5% | 68.8% | 84.8% | 66.7% |
| Jugadas que usa por 36 min | 17.0 | 16.6 | 14.4 | 14.3 | 10.6 |
| Asistencias | 3.8 | 4.2 | 2.9 | 3.4 | 3.4 |
| % de las canastas de compañeros que asiste | 16.1% | 17.5% | 13.8% | 13.7% | 15.5% |
| Pérdidas por jugada | 6.9% | 6.6% | 10.5% | 7.7% | 6.2% |

#### Mikal Bridges: más de 6.5 pts+reb (76%) — San Antonio Spurs @ New York Knicks

**¿Por qué 18.7 pts+reb?** (línea 6.5; 36.5 minutos esperados)

En corto:

- La pasó en 26 de 30 esta temporada (falló con 6, 3, 3, 1)
- Con 32+ minutos (hoy se esperan 36): 10 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 11 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 9 de 9, con 18.1 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (20% de sus tiros, 77% de acierto); el rival es #29 de 30 en acierto que deja ahí (63%, liga 67%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 49% (39% de acierto), creado 29% (47% de acierto), penetración 11% (70% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 13.5 tiros de campo y 1.0 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 3.1 así por partido (ajuste aplicado -2.5%)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.1).
- ✅ Forma: 22.0 en sus últimos 5, 15.4 esta temporada (30 partidos), 16.3 la temporada pasada (línea 6.5).
- ➖ Cómo produce puntos: 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- ➖ Cómo produce rebotes: defensivos 3.3 = captura el 9.1% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 76% del partido; ofensivos 1.1 = 2.9% de los fallos de su equipo × 49.9.
- ❌ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'6", 1.6 pulgadas más que los bases/escoltas del rival (+0.9% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 16, 9, 7, 26, 12 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **14.3** (por componentes 15.0 · por tasa por minuto y defensa rival 14.7): 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- Rebotes **4.4** (por componentes 4.4 · por tasa por minuto y defensa rival 4.4): defensivos 3.3 = captura el 9.1% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 76% del partido; ofensivos 1.1 = 2.9% de los fallos de su equipo × 49.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.8 | 35.8 | 30.2 | 32.8 | 33.0 |
| Puntos | 18.8 | 17.9 | 11.8 | 14.0 | 10.4 |
| Tiros de campo intentados | 16.2 | 15.1 | 10.6 | 11.5 | 8.6 |
| % tiros de campo | 45.7% | 47.0% | 45.3% | 49.2% | 46.5% |
| Triples intentados | 10.2 | 8.7 | 5.2 | 4.8 | 3.8 |
| % triples | 39.2% | 36.8% | 34.4% | 35.6% | 42.1% |
| Tiros libres intentados | 0.0 | 0.8 | 0.5 | 1.2 | 1.2 |
| % tiros libres | - | 62.5% | 68.8% | 84.8% | 66.7% |
| Jugadas que usa por 36 min | 17.0 | 16.6 | 14.4 | 14.3 | 10.6 |
| Rebotes | 3.2 | 3.6 | 3.7 | 3.6 | 3.6 |
| % de los fallos del rival que captura | 6.6% | 8.2% | 9.1% | 8.7% | 9.2% |
| % de los fallos de su equipo que captura | 2.2% | 2.3% | 3.2% | 2.6% | 1.2% |


## San Antonio Spurs @ New York Knicks

Diferencia esperada: San Antonio Spurs por 1.9.

Parte de lesiones: Landry Shamet (Out); De'Aaron Fox (Out); Keldon Johnson (Out); Miles McBride (Out); Jayden Quaintance (Out); Victor Wembanyama (Day-To-Day); Maliq Brown (Day-To-Day); Mohamed Diawara (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NY | Jalen Brunson | 26.7 | 24.2 | -3% | 3.0 | -2.4" |
| NY | Mikal Bridges | 14.3 | 17.9 | -4% | 4.4 | +1.6" |
| NY | Karl-Anthony Towns | 19.9 | 21.8 | -2% | 13.7 | +0.7" |
| NY | Josh Hart | 10.0 | 9.8 | -4% | 7.3 | +0.6" |
| SA | Victor Wembanyama | 30.7 | 33.0 | -2% | 12.8 | +8.5" |
| SA | Stephon Castle | 17.3 | 18.0 | -4% | 4.9 | +2.2" |
| SA | Devin Vassell | 11.6 | 12.8 | -4% | 3.9 | +1.2" |
| NY | OG Anunoby | 15.0 | 15.7 | -5% | 5.2 | -2.6" |
| SA | Julian Champagnie | 11.4 | 8.8 | -2% | 5.6 | -0.5" |
| SA | Dylan Harper | 17.5 | 20.5 | -4% | 4.9 | +1.2" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Mikal Bridges | **más de 6.5 puntos** | **87%** | 1.15 | 14.3 | 9/10 |
| Stephon Castle | **más de 19.5 pts+reb+ast** | **87%** | 1.15 | 28.8 | 10/10 |
| Stephon Castle | **más de 10.5 puntos** | **86%** | 1.17 | 17.3 | 10/10 |
| Mikal Bridges | **más de 13.5 pts+reb+ast** | **86%** | 1.17 | 22.1 | 9/10 |
| OG Anunoby | **más de 9.5 puntos** | **86%** | 1.17 | 15.0 | 10/10 |
| Dylan Harper | **más de 9.5 puntos** | **85%** | 1.17 | 17.5 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Victor Wembanyama: menos de 2.5 robos** | **84%** | 88% | 79% | 1.1 ± 1.1 | 9/10 | 27/30 | 0, 0, 2, 2, 1 | 1.22 (82%) |
| **Carter Bryant: menos de 9.5 puntos** ⚠️ suplente | **82%** | 74% | 95% | 7.0 ± 4.4 | 8/10 | 28/32 | 0, 5, 3, 0, 1 | 1.03 (97%) |
| **OG Anunoby: menos de 3.5 asistencias** | **79%** | 82% | 74% | 2.0 ± 1.6 | 9/10 | 22/24 | 0, 1, 1, 3, 0 | 1.28 (78%) |
| **OG Anunoby: menos de 1.5 robos** | **78%** | 75% | 84% | 1.0 ± 1.1 | 8/10 | 18/24 | 3, 1, 0, 2, 1 | 1.15 (87%) |
| **Mikal Bridges: más de 8.5 pts+reb+ast** | **78%** | 94% | 53% | 22.1 ± 6.6 | 10/10 | 25/30 | 20, 11, 9, 32, 15 | 1.77 (56%) |
| **Jose Alvarado: menos de 9.5 puntos** ⚠️ suplente | **77%** | 80% | 72% | 5.2 ± 4.7 | 9/10 | 19/22 | 0, 8, 4, 2, 7 | 1.28 (78%) |
| **Mikal Bridges: más de 2.5 puntos** | **77%** | 95% | 50% | 14.3 ± 6.1 | 10/10 | 28/30 | 14, 7, 2, 20, 9 | 2.00 (50%) |
| **Stephon Castle: más de 12.5 pts+ast** | **76%** | 92% | 52% | 23.9 ± 7.3 | 10/10 | 30/32 | 10, 18, 28, 18, 20 | 1.83 (55%) |

### Fichas de los jugadores destacados

#### Victor Wembanyama (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **33.9** (± 3.2); 114 partidos en la base.
- en el parte de lesiones: day-to-day
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Victor Wembanyama: menos de 2.5 robos** (84%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en robos: -15% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.1 robos?** (línea 2.5; 33.9 minutos esperados)

En corto:

- La pasó en 27 de 30 esta temporada (falló con 3, 4, 4)
- Con 30+ minutos (hoy se esperan 34): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 19 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 19 de 20, con 1.4 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -15% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.4 balones por partido con él en pista y robó el 13%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- El rival no tiene a Landry Shamet (1.0 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.9 esperados (titular, ±3.2).
- ✅ Forma: 1.0 en sus últimos 5, 1.3 esta temporada (30 partidos), 1.1 la temporada pasada (línea 2.5).
- ➖ Cómo produce robos: roba el 13.6% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -15% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -15%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 2, 2, 1 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 13.6% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 34.5 | 32.0 | 29.7 | 39.8 |
| Robos | 1.0 | 1.2 | 1.3 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 9.8% | 12.8% | 14.1% | 12.1% | 9.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +4%, vs defensa débil +11%; rebotes: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +4%; asistencias: vs defensa fuerte -13%, vs defensa media -0%, vs defensa débil +21%; triples: vs defensa fuerte -7%, vs defensa media -0%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 37% | 72% | 67% | 66% |
| triple frontal | 29% | 33% | 35% | 34% |
| media distancia | 17% | 40% | 41% | 39% |
| pintura | 15% | 48% | 45% | 42% |
| triple de esquina | 2% | 42% | 38% | 38% |

#### Carter Bryant (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **23.6** (± 5.4); 120 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Carter Bryant: menos de 9.5 puntos** (82%). Con 80% de probabilidad: más de 2.5 / menos de 10.5.
- Defensa de New York Knicks contra aleros/ala-pívots en puntos: -2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 7.0 puntos?** (línea 9.5; 23.6 minutos esperados)

En corto:

- La pasó en 28 de 32 esta temporada (falló con 19, 10, 12, 10)
- Con 20+ minutos (hoy se esperan 24): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 21 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 7 de 9, con 7.8 de media (últimos 60 partidos)
- El rival es #21 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple de esquina (34% de sus tiros, 33% de acierto); el rival es #16 de 30 en acierto que deja ahí (38%, liga 38%)
- Su segunda zona es triple frontal (33% de sus tiros, 38% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- El rival es #14 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; +0% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 70% (38% de acierto), penetración 17% (67% de acierto), creado 6% (25% de acierto); en recibe y tira el rival es #20 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 6.0 tiros de campo y 0.9 libres esperados (1.07 puntos por tiro)
- Transición: el rival concede 11.7 puntos por partido al contraataque (#26 de 30, #1 = el que más); él anota 1.0 así por partido (ajuste aplicado -2.8%)
- El rival no tiene a Landry Shamet (12.0 puntos por partido)
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 23.6 esperados (suplente, ±5.4).
- ✅ Forma: 9.0 en sus últimos 5, 4.8 esta temporada (32 partidos), 4.7 la temporada pasada (línea 9.5).
- ➖ Cómo produce puntos: 6.0 tiros de campo (su ritmo 9.0 por 36'; el rival concede -3% de tiros) × 1.07 puntos por tiro [triple de esquina 34% de sus tiros al 33% (rival concede 38%, liga 38%); triple frontal 33% de sus tiros al 38% (rival concede 34%, liga 35%); bajo el aro 24% de sus tiros al 67% (rival concede 66%, liga 67%)] + 0.9 tiros libres × 74%.
- ✅ Defensa: el rival concede -2% de puntos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -2%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 5, 3, 0, 1 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Landry Shamet (titular); +1.7% en esta estadística.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Puntos **7.0** (por componentes 7.1 · por tasa por minuto y defensa rival 7.2): 6.0 tiros de campo (su ritmo 9.0 por 36'; el rival concede -3% de tiros) × 1.07 puntos por tiro [triple de esquina 34% de sus tiros al 33% (rival concede 38%, liga 38%); triple frontal 33% de sus tiros al 38% (rival concede 34%, liga 35%); bajo el aro 24% de sus tiros al 67% (rival concede 66%, liga 67%)] + 0.9 tiros libres × 74%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 23.2 | 16.3 | 11.0 | 4.4 |
| Puntos | 9.0 | 6.3 | 4.8 | 3.9 | 1.8 |
| Tiros de campo intentados | 6.4 | 4.8 | 4.2 | 3.4 | 1.0 |
| % tiros de campo | 50.0% | 47.9% | 40.6% | 42.4% | 60.0% |
| Triples intentados | 4.4 | 3.2 | 3.1 | 2.0 | 0.6 |
| % triples | 40.9% | 37.5% | 35.0% | 34.8% | 66.7% |
| Tiros libres intentados | 0.8 | 0.8 | 0.5 | 0.5 | 0.4 |
| % tiros libres | 100.0% | 62.5% | 68.8% | 64.4% | 50.0% |
| Jugadas que usa por 36 min | 11.7 | 9.1 | 10.9 | 13.4 | 12.9 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +6%; rebotes: vs defensa fuerte -11%, vs defensa media +4%, vs defensa débil +5%; asistencias: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +9%; triples: vs defensa fuerte -4%, vs defensa media -8%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple de esquina | 34% | 33% | 38% | 38% |
| triple frontal | 33% | 38% | 35% | 34% |
| bajo el aro | 24% | 67% | 67% | 66% |
| pintura | 8% | 37% | 45% | 42% |
| media distancia | 2% | 38% | 41% | 39% |

#### OG Anunoby (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **32.5** (± 3.0); 104 partidos en la base.
- Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **OG Anunoby: menos de 3.5 asistencias** (79%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 2.0 asistencias?** (línea 3.5; 32.5 minutos esperados)

En corto:

- La pasó en 22 de 24 esta temporada (falló con 7, 8)
- Con 29+ minutos (hoy se esperan 33): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 5 de 6 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 21 de 23, con 1.5 de media (últimos 60 partidos)
- El rival es #15 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 2.5 por partido si sus compañeros metieran lo normal (tiene 2.5; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.0%
- Oportunidades: asiste el 9% de las canastas de sus compañeros con él en pista
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.0).
- ✅ Forma: 2.6 en sus últimos 5, 2.2 esta temporada (24 partidos), 2.0 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 9.4% de las canastas de sus compañeros en pista × 21.7 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1, 3, 0 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.0** (por componentes 2.0 · por tasa por minuto y defensa rival 2.0): asiste el 9.4% de las canastas de sus compañeros en pista × 21.7 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 32.9 | 33.5 | 33.5 | 36.0 |
| Asistencias | 2.6 | 2.5 | 2.2 | 2.0 | 1.0 |
| % de las canastas de compañeros que asiste | 11.6% | 10.8% | 9.4% | 8.0% | 4.4% |
| Pérdidas por jugada | 9.4% | 7.3% | 10.7% | 10.1% | 3.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +1%; rebotes: vs defensa fuerte -7%, vs defensa media -9%, vs defensa débil +14%; asistencias: vs defensa fuerte +3%, vs defensa media -17%, vs defensa débil +16%; triples: vs defensa fuerte -3%, vs defensa media -7%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 66% | 67% | 63% |
| triple frontal | 27% | 36% | 35% | 35% |
| triple de esquina | 24% | 40% | 38% | 35% |
| pintura | 9% | 34% | 45% | 42% |
| media distancia | 6% | 38% | 41% | 41% |

#### Mikal Bridges (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **36.5** (± 3.1); 120 partidos en la base.
- Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Mikal Bridges: más de 8.5 pts+reb+ast** (78%). Con 80% de probabilidad: más de 16.5 / menos de 27.5.
- Defensa de San Antonio Spurs contra bases/escoltas en pts+reb+ast: -3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 22.1 pts+reb+ast?** (línea 8.5; 36.5 minutos esperados)

En corto:

- La pasó en 25 de 30 esta temporada (falló con 5, 8, 3, 5)
- Con 32+ minutos (hoy se esperan 36): 10 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 9 de 9, con 20.9 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 35% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es bajo el aro (20% de sus tiros, 77% de acierto); el rival es #29 de 30 en acierto que deja ahí (63%, liga 67%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 110% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 49% (39% de acierto), creado 29% (47% de acierto), penetración 11% (70% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 13.5 tiros de campo y 1.0 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 3.1 así por partido (ajuste aplicado -2.5%)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 36.5 esperados (titular, ±3.1).
- ✅ Forma: 25.8 en sus últimos 5, 18.4 esta temporada (30 partidos), 19.4 la temporada pasada (línea 8.5).
- ➖ Cómo produce puntos: 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- ➖ Cómo produce rebotes: defensivos 3.3 = captura el 9.1% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 76% del partido; ofensivos 1.1 = 2.9% de los fallos de su equipo × 49.9.
- ➖ Cómo produce asistencias: asiste el 14.5% de las canastas de sus compañeros en pista × 24.2 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'6", 1.6 pulgadas más que los bases/escoltas del rival (+0.9% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 20, 11, 9, 32, 15 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa.
- Puntos **14.3** (por componentes 15.0 · por tasa por minuto y defensa rival 14.7): 13.5 tiros de campo (su ritmo 12.9 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 25% de sus tiros al 35% (rival concede 35%, liga 35%); bajo el aro 20% de sus tiros al 77% (rival concede 63%, liga 67%); triple de esquina 20% de sus tiros al 37% (rival concede 35%, liga 38%); pintura 19% de sus tiros al 47% (rival concede 42%, liga 45%); media distancia 16% de sus tiros al 44% (rival concede 41%, liga 41%)] + 1.0 tiros libres × 76%.
- Rebotes **4.4** (por componentes 4.4 · por tasa por minuto y defensa rival 4.4): defensivos 3.3 = captura el 9.1% de los fallos del rival en pista × 47.1 fallos esperados del rival (liga 46.9) × 76% del partido; ofensivos 1.1 = 2.9% de los fallos de su equipo × 49.9.
- Asistencias **3.4** (por componentes 3.5 · por tasa por minuto y defensa rival 3.4): asiste el 14.5% de las canastas de sus compañeros en pista × 24.2 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.8 | 35.8 | 30.2 | 32.8 | 33.0 |
| Puntos | 18.8 | 17.9 | 11.8 | 14.0 | 10.4 |
| Tiros de campo intentados | 16.2 | 15.1 | 10.6 | 11.5 | 8.6 |
| % tiros de campo | 45.7% | 47.0% | 45.3% | 49.2% | 46.5% |
| Triples intentados | 10.2 | 8.7 | 5.2 | 4.8 | 3.8 |
| % triples | 39.2% | 36.8% | 34.4% | 35.6% | 42.1% |
| Tiros libres intentados | 0.0 | 0.8 | 0.5 | 1.2 | 1.2 |
| % tiros libres | - | 62.5% | 68.8% | 84.8% | 66.7% |
| Jugadas que usa por 36 min | 17.0 | 16.6 | 14.4 | 14.3 | 10.6 |
| Rebotes | 3.2 | 3.6 | 3.7 | 3.6 | 3.6 |
| % de los fallos del rival que captura | 6.6% | 8.2% | 9.1% | 8.7% | 9.2% |
| % de los fallos de su equipo que captura | 2.2% | 2.3% | 3.2% | 2.6% | 1.2% |
| Asistencias | 3.8 | 4.2 | 2.9 | 3.4 | 3.4 |
| % de las canastas de compañeros que asiste | 16.1% | 17.5% | 13.8% | 13.7% | 15.5% |
| Pérdidas por jugada | 6.9% | 6.6% | 10.5% | 7.7% | 6.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +3%, vs defensa débil +4%; rebotes: vs defensa fuerte -8%, vs defensa media -2%, vs defensa débil +8%; asistencias: vs defensa fuerte -9%, vs defensa media -6%, vs defensa débil +16%; triples: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 25% | 35% | 35% | 35% |
| bajo el aro | 20% | 77% | 67% | 63% |
| triple de esquina | 20% | 37% | 38% | 35% |
| pintura | 19% | 47% | 45% | 42% |
| media distancia | 16% | 44% | 41% | 41% |

#### Jose Alvarado (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **14.6** (± 8.4); 105 partidos en la base.
- Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jose Alvarado: menos de 9.5 puntos** (77%). Con 80% de probabilidad: más de 0.5 / menos de 8.5.
- Defensa de San Antonio Spurs contra bases/escoltas en puntos: -3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 5.2 puntos?** (línea 9.5; 14.6 minutos esperados)

En corto:

- La pasó en 19 de 22 esta temporada (falló con 10, 21, 11)
- Con 11+ minutos (hoy se esperan 15): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 13 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 11+ minutos: 13 de 16, con 5.9 de media (últimos 60 partidos)
- El rival es #25 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (45% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- El rival es #28 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -12% frente a la media)
- Puntería: en sus últimos 10 metió el 107% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 61% (46% de acierto), penetración 18% (64% de acierto), creado 16% (60% de acierto); en recibe y tira el rival es #13 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.08 de media)
- Oportunidades: 4.7 tiros de campo y 0.4 libres esperados (1.06 puntos por tiro)
- Transición: el rival concede 12.2 puntos por partido al contraataque (#22 de 30, #1 = el que más); él anota 0.5 así por partido (ajuste aplicado -2.0%)
- Minutos: 15 esperados (suplente, ±8)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 14.6 esperados (suplente, ±8.4).
- ✅ Forma: 4.8 en sus últimos 5, 4.5 esta temporada (22 partidos), 6.0 la temporada pasada (línea 9.5).
- ➖ Cómo produce puntos: 4.7 tiros de campo (su ritmo 11.0 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 45% de sus tiros al 36% (rival concede 35%, liga 35%); pintura 18% de sus tiros al 45% (rival concede 42%, liga 45%); triple de esquina 17% de sus tiros al 39% (rival concede 35%, liga 38%); bajo el aro 17% de sus tiros al 65% (rival concede 63%, liga 67%)] + 0.4 tiros libres × 78%.
- ✅ Defensa: el rival concede -3% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'0", 4.4 pulgadas menos que los bases/escoltas del rival (-0.9% en esta estadística).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 8, 4, 2, 7 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Landry Shamet ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables.
- Puntos **5.2** (por componentes 5.3 · por tasa por minuto y defensa rival 5.4): 4.7 tiros de campo (su ritmo 11.0 por 36'; el rival concede +2% de tiros) × 1.06 puntos por tiro [triple frontal 45% de sus tiros al 36% (rival concede 35%, liga 35%); pintura 18% de sus tiros al 45% (rival concede 42%, liga 45%); triple de esquina 17% de sus tiros al 39% (rival concede 35%, liga 38%); bajo el aro 17% de sus tiros al 65% (rival concede 63%, liga 67%)] + 0.4 tiros libres × 78%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 13.8 | 12.6 | 12.3 | 18.1 | 12.0 |
| Puntos | 4.8 | 3.9 | 4.5 | 6.9 | 4.2 |
| Tiros de campo intentados | 4.0 | 3.2 | 3.6 | 6.0 | 4.8 |
| % tiros de campo | 45.0% | 46.9% | 46.2% | 42.2% | 33.3% |
| Triples intentados | 3.0 | 2.2 | 2.4 | 3.7 | 2.4 |
| % triples | 40.0% | 40.9% | 42.3% | 35.7% | 25.0% |
| Tiros libres intentados | 0.0 | 0.0 | 0.2 | 0.6 | 0.6 |
| % tiros libres | - | - | 80.0% | 76.9% | 66.7% |
| Jugadas que usa por 36 min | 12.5 | 11.4 | 13.5 | 14.6 | 16.4 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +6%, vs defensa débil +1%; rebotes: vs defensa fuerte -14%, vs defensa media -8%, vs defensa débil +18%; asistencias: vs defensa fuerte +6%, vs defensa media -6%, vs defensa débil +0%; triples: vs defensa fuerte +19%, vs defensa media -30%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 36% | 35% | 35% |
| pintura | 18% | 45% | 45% | 42% |
| triple de esquina | 17% | 39% | 38% | 35% |
| bajo el aro | 17% | 65% | 67% | 63% |
| media distancia | 2% | 40% | 41% | 41% |

## Miami Heat @ Boston Celtics

Diferencia esperada: Boston Celtics por 6.5.

Parte de lesiones: Amari Williams (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 27.8 | 28.1 | +1% | 9.0 | -1.0" |
| BOS | Derrick White | 16.0 | 16.4 | +4% | 4.3 | +0.9" |
| MIA | Davion Mitchell | 13.2 | 12.6 | -5% | 2.6 | -4.5" |
| MIA | Bam Adebayo | 17.6 | 21.0 | -5% | 8.4 | -2.6" |
| BOS | Paul George | 19.5 | 17.2 | +1% | 5.3 | -1.0" |
| MIA | Giannis Antetokounmpo | 24.0 | 25.5 | -3% | 11.3 | +3.0" |
| BOS | Payton Pritchard | 15.1 | 14.1 | +4% | 3.2 | -1.1" |
| MIA | Pelle Larsson | 10.8 | 10.9 | -5% | 3.3 | +0.5" |
| MIA | Klay Thompson | 13.7 | 13.3 | -5% | 2.2 | +0.5" |
| BOS | Baylor Scheierman | 9.4 | 10.0 | +4% | 5.9 | +2.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Neemias Queta: menos de 0.5 triples** | **68%** | 67% | 69% | 0.4 ± 0.7 | 5/10 | 18/28 | 0, 0, 0, 0 | 1.36 (74%) |
| **Pelle Larsson: más de 0.5 triples** | **66%** | 66% | 66% | 1.1 ± 1.1 | 6/10 | 20/26 | 2, 0, 0 | 1.43 (70%) |
| **Jayson Tatum: más de 0.5 robos** | **66%** | 67% | 63% | 1.1 ± 1.1 | 7/10 | 17/28 | 2 | 1.48 (67%) |
| **Giannis Antetokounmpo: más de 0.5 tapones** | **65%** | 67% | 62% | 1.2 ± 1.2 | 9/10 | 22/28 | 1 | 1.49 (67%) |
| **Baylor Scheierman: más de 3.5 rebotes** ⚠️ suplente | **64%** | 71% | 53% | 5.9 ± 3.3 | 8/10 | 17/30 | 2, 7, 3, 1 | 1.77 (56%) |
| **Bobby Portis: más de 3.5 rebotes** ⚠️ suplente | **63%** | 68% | 56% | 4.7 ± 2.5 | 9/10 | 22/30 | 1, 12, 10 | 1.67 (60%) |
| **Giannis Antetokounmpo: menos de 5.5 asistencias** | **63%** | 67% | 57% | 4.3 ± 2.3 | 5/10 | 16/28 | 2 | 1.65 (60%) |
| **Mitchell Robinson: más de 0.5 tapones** ⚠️ suplente | **62%** | 63% | 61% | 1.3 ± 1.4 | 7/10 | 15/24 | 1, 0, 0 | 1.55 (65%) |

### Fichas de los jugadores destacados

#### Neemias Queta (pívots) vs Miami Heat

- Minutos esperados: **23.0** (± 5.8); 106 partidos en la base.
- Su prop más probable hoy: **Neemias Queta: menos de 0.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Miami Heat contra pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 0.4 triples?** (línea 0.5; 23.0 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 3, 1, 1, 1)
- Con 19+ minutos (hoy se esperan 23): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 19+ minutos: 9 de 10, con 0.1 de media (últimos 60 partidos)
- El rival es #10 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (3% de sus tiros, 41% de acierto); el rival es #7 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): corte 27% (76% de acierto), penetración 20% (62% de acierto), palmeo 18% (48% de acierto); en corte el rival es #19 de 30 en lo que deja (#1 = el que más; 1.52 puntos por tiro frente a 1.54 de media)
- Oportunidades: 0.7 triples intentados esperados al 45%
- Minutos: 23 esperados (titular, ±6)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 23.0 esperados (titular, ±5.8).
- ❌ Forma: 1.0 en sus últimos 5, 0.4 esta temporada (28 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.7 triples intentados (su ritmo 1.1 por 36'; el rival concede +0% de triples en su reparto) × 45% esperado.
- ❌ Defensa: el rival concede +3% de triples por minuto a pívots (defensa media); ajuste aplicado +3%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ❌ Altura: mide 7'0", 2.9 pulgadas más que los pívots del rival (+1.0% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.

- Triples **0.4** (por componentes 0.3 · por tasa por minuto y defensa rival 0.4): 0.7 triples intentados (su ritmo 1.1 por 36'; el rival concede +0% de triples en su reparto) × 45% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.2 | 22.8 | 23.5 | 25.1 | 25.0 |
| Triples anotados | 1.0 | 0.7 | 0.4 | 0.0 | 0.0 |
| Triples intentados | 1.4 | 0.9 | 0.6 | 0.1 | 0.0 |
| % triples | 71.4% | 77.8% | 70.6% | 14.3% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -11%, vs defensa débil +14%; rebotes: vs defensa fuerte -10%, vs defensa media +2%, vs defensa débil +7%; asistencias: vs defensa fuerte -17%, vs defensa media -0%, vs defensa débil +15%; triples: vs defensa fuerte -1%, vs defensa media -42%, vs defensa débil +33%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 71% | 67% | 65% |
| pintura | 33% | 50% | 45% | 46% |
| media distancia | 3% | 37% | 41% | 42% |
| triple frontal | 3% | 41% | 35% | 36% |
| triple de esquina | 2% | 46% | 38% | 39% |

#### Pelle Larsson (bases/escoltas) vs Boston Celtics

- Minutos esperados: **27.6** (± 3.9); 92 partidos en la base.
- Su prop más probable hoy: **Pelle Larsson: más de 0.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: -8%.

**¿Por qué 1.1 triples?** (línea 0.5; 27.6 minutos esperados)

En corto:

- La pasó en 20 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 12 de 22, con 0.7 de media (últimos 60 partidos)
- El rival es #21 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 33% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 39% (31% de acierto), penetración 28% (63% de acierto), aro 12% (85% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.4 triples intentados esperados al 34%
- Minutos: 28 esperados (titular, ±4)

Razonamiento (2 factores a favor, 2 en contra):

- ✅ Minutos: 27.6 esperados (titular, ±3.9).
- ✅ Forma: 1.6 en sus últimos 5, 1.2 esta temporada (26 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 4.2 por 36'; el rival concede +9% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Triples **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): 3.4 triples intentados (su ritmo 4.2 por 36'; el rival concede +9% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.6 | 26.9 | 28.0 | 27.3 | 26.7 |
| Triples anotados | 1.6 | 0.9 | 1.2 | 0.8 | 0.7 |
| Triples intentados | 3.6 | 2.8 | 3.1 | 2.7 | 2.3 |
| % triples | 44.4% | 32.1% | 39.5% | 31.3% | 28.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -2%, vs defensa débil +1%; rebotes: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +7%; asistencias: vs defensa fuerte -19%, vs defensa media +4%, vs defensa débil +13%; triples: vs defensa fuerte -33%, vs defensa media +24%, vs defensa débil +22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 70% | 67% | 66% |
| triple frontal | 27% | 33% | 35% | 34% |
| pintura | 24% | 46% | 45% | 43% |
| triple de esquina | 10% | 41% | 38% | 36% |
| media distancia | 2% | 33% | 41% | 43% |

#### Jayson Tatum (aleros/ala-pívots) vs Miami Heat

- Minutos esperados: **37.4** (± 3.7); 50 partidos en la base.
- Su prop más probable hoy: **Jayson Tatum: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra aleros/ala-pívots en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.1 robos?** (línea 0.5; 37.4 minutos esperados)

En corto:

- La pasó en 17 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 33+ minutos (hoy se esperan 37): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 33+ minutos: 3 de 6, con 0.8 de media (últimos 60 partidos)
- El rival es #12 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.8 balones por partido con él en pista y robó el 10%
- El rival es #22 de 30 en balones que pierde (#1 = el que más; 13.4 por partido)
- Minutos: 37 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 37.4 esperados (titular, ±3.7).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (28 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 10.4% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.0 | 37.1 | 35.4 | 33.6 | 37.0 |
| Robos | 1.4 | 1.2 | 1.0 | 1.3 | 2.0 |
| % de las pérdidas del rival que roba | 11.5% | 10.2% | 8.8% | 19.3% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +5%, vs defensa débil +3%; rebotes: vs defensa fuerte -8%, vs defensa media -0%, vs defensa débil +12%; asistencias: vs defensa fuerte -5%, vs defensa media -4%, vs defensa débil +10%; triples: vs defensa fuerte -31%, vs defensa media +5%, vs defensa débil +19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 34% | 35% | 36% |
| bajo el aro | 22% | 66% | 67% | 65% |
| media distancia | 17% | 38% | 41% | 42% |
| pintura | 17% | 40% | 45% | 46% |
| triple de esquina | 4% | 34% | 38% | 39% |

#### Giannis Antetokounmpo (aleros/ala-pívots) vs Boston Celtics

- Minutos esperados: **30.2** (± 3.4); 60 partidos en la base.
- Su prop más probable hoy: **Giannis Antetokounmpo: más de 0.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra aleros/ala-pívots en tapones: -11% respecto a la media; ajuste por su historial contra defensas similares: +9%.

**¿Por qué 1.2 tapones?** (línea 0.5; 30.2 minutos esperados)

En corto:

- La pasó en 22 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 11 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 26+ minutos: 15 de 20, con 1.4 de media (últimos 60 partidos)
- El rival es #27 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -11% frente a la media)
- Oportunidades de tapón (últimos 10): 35.3 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
- El rival es #25 de 30 en tiros de 2 por partido (#1 = el que más; 46.5)
- El 38% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #30 de 30
- Minutos: 30 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 30.2 esperados (titular, ±3.4).
- ✅ Forma: 2.2 en sus últimos 5, 1.4 esta temporada (28 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.7% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -11% de tapones por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -11%.
- ✅ Altura: mide 6'11", 3.0 pulgadas más que los aleros/ala-pívots del rival (+2.2% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Tapones **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): tapona el 3.7% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 31.2 | 32.0 | 28.4 | 25.0 |
| Tapones | 2.2 | 1.7 | 1.4 | 0.6 | 1.0 |
| % de los tiros de 2 del rival que tapona | 6.2% | 4.8% | 4.1% | 2.0% | 3.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -0%, vs defensa débil +4%; rebotes: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +15%; asistencias: vs defensa fuerte +0%, vs defensa media +6%, vs defensa débil -4%; triples: vs defensa fuerte -36%, vs defensa media +18%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 58% | 74% | 67% | 66% |
| pintura | 17% | 49% | 45% | 43% |
| media distancia | 15% | 38% | 41% | 43% |
| triple frontal | 10% | 30% | 35% | 34% |
| triple de esquina | 0% | 38% | 38% | 36% |

#### Baylor Scheierman (bases/escoltas) vs Miami Heat

- Minutos esperados: **24.7** (± 5.2); 110 partidos en la base.
- Su prop más probable hoy: **Baylor Scheierman: más de 3.5 rebotes** (64%). Con 80% de probabilidad: más de 2.5 / menos de 8.5.
- Defensa de Miami Heat contra bases/escoltas en rebotes: +7% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 5.9 rebotes?** (línea 3.5; 24.7 minutos esperados)

En corto:

- La pasó en 17 de 30 esta temporada (falló con 2, 3, 2, 3)
- Con 21+ minutos (hoy se esperan 25): 6 de 6 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 7 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 12 de 14, con 6.6 de media (últimos 60 partidos)
- El rival es #3 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #3 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #10 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 25.7 tiros fallados del rival y 23.3 de su equipo por partido; se queda el 18% y el 8%; el rival falla 46.8 tiros por partido (#22 de 30, #1 = el que más falla)
- Minutos: 25 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 24.7 esperados (suplente, ±5.2).
- ✅ Forma: 7.8 en sus últimos 5, 4.6 esta temporada (30 partidos), 4.1 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 3.8 = captura el 14.8% de los fallos del rival en pista × 49.3 fallos esperados del rival (liga 46.9) × 51% del partido; ofensivos 1.6 = 6.1% de los fallos de su equipo × 50.2.
- ✅ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ✅ Altura: mide 6'6", 2.9 pulgadas más que los bases/escoltas del rival (+1.0% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 7, 3, 1 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- ⚠️ Alertas: suplente.
- Rebotes **5.9** (por componentes 5.3 · por tasa por minuto y defensa rival 6.1): defensivos 3.8 = captura el 14.8% de los fallos del rival en pista × 49.3 fallos esperados del rival (liga 46.9) × 51% del partido; ofensivos 1.6 = 6.1% de los fallos de su equipo × 50.2.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.4 | 23.2 | 20.1 | 18.7 | 12.0 |
| Rebotes | 7.8 | 6.5 | 4.6 | 3.5 | 3.2 |
| % de los fallos del rival que captura | 20.4% | 18.3% | 14.9% | 14.3% | 17.7% |
| % de los fallos de su equipo que captura | 7.2% | 7.7% | 6.7% | 4.1% | 4.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +10%, vs defensa media -5%, vs defensa débil -11%; rebotes: vs defensa fuerte -8%, vs defensa media -3%, vs defensa débil +9%; asistencias: vs defensa fuerte +0%, vs defensa media +5%, vs defensa débil -5%; triples: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 38% | 35% | 36% |
| triple de esquina | 23% | 43% | 38% | 39% |
| pintura | 15% | 43% | 45% | 46% |
| bajo el aro | 8% | 72% | 67% | 65% |
| media distancia | 8% | 42% | 41% | 42% |

## Philadelphia 76ers @ Los Angeles Lakers

Diferencia esperada: Los Angeles Lakers por 1.5.

Parte de lesiones: LeBron James (Day-To-Day); Joel Embiid (Out); Luka Doncic (Out); Ariel Hukporti (Out); Adem Bona (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Austin Reaves | 25.3 | 25.9 | -1% | 4.4 | +0.9" |
| PHI | VJ Edgecombe | 16.7 | 11.9 | +1% | 5.6 | -0.1" |
| PHI | LeBron James | 19.6 | 20.1 | +0% | 6.0 | +0.8" |
| PHI | Tyrese Maxey | 24.2 | 21.6 | +1% | 3.0 | -3.1" |
| LAL | Quentin Grimes | 15.9 | 13.2 | -1% | 3.6 | -0.1" |
| LAL | Walker Kessler | 12.3 | 10.2 | -1% | 11.6 | +2.0" |
| PHI | Jaylen Brown | 19.5 | 19.9 | +1% | 4.0 | +0.9" |
| PHI | Dean Wade | 6.6 | 5.6 | -1% | 4.6 | +0.8" |
| LAL | Jake LaRavia | 8.0 | 7.8 | +1% | 4.5 | -1.4" |
| LAL | Ziaire Williams | 9.6 | 9.4 | +1% | 2.9 | +0.6" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Dean Wade: más de 0.5 robos+tapones** ⚠️ suplente | **70%** | 73% | 66% | 1.4 ± 1.2 | 6/10 | 12/18 | 1 | 1.44 (70%) |
| **LeBron James: menos de 1.5 robos** | **69%** | 71% | 66% | 1.2 ± 1.1 | 9/10 | 18/23 | - | 1.40 (72%) |
| **Jake LaRavia: menos de 1.5 triples** | **69%** | 72% | 64% | 0.9 ± 1.0 | 6/10 | 18/29 | 0, 1 | 1.46 (69%) |
| **Tyrese Maxey: menos de 1.5 robos** | **67%** | 69% | 64% | 1.2 ± 1.2 | 6/10 | 19/29 | 4, 2 | 1.46 (69%) |
| **Kentavious Caldwell-Pope: más de 0.5 triples** ⚠️ suplente | **66%** | 70% | 61% | 1.2 ± 1.1 | 8/10 | 24/30 | 1, 4, 2 | 1.56 (64%) |
| **VJ Edgecombe: más de 3.5 asistencias** | **66%** | 72% | 58% | 4.9 ± 2.3 | 8/10 | 19/29 | 2, 3 | 1.62 (62%) |
| **Dean Wade: más de 3.5 puntos** ⚠️ suplente | **65%** | 75% | 51% | 6.6 ± 3.5 | 7/10 | 11/18 | 11 | 1.83 (55%) |
| **Sandro Mamukelashvili: menos de 4.5 rebotes** ⚠️ suplente | **64%** | 69% | 56% | 3.4 ± 2.2 | 6/10 | 20/30 | 2, 1, 2, 3 | 1.64 (61%) |

### Fichas de los jugadores destacados

#### Dean Wade (aleros/ala-pívots) vs Los Angeles Lakers

- Minutos esperados: **27.9** (± 4.5); 87 partidos en la base.
- sin Joel Embiid, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -0%, asistencias +14%)
- sin Joel Embiid (7 partidos): 28.6 min vs 24.4 con él
- Su prop más probable hoy: **Dean Wade: más de 0.5 robos+tapones** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra aleros/ala-pívots en robos+tapones: -3% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.4 robos+tapones?** (línea 0.5; 27.9 minutos esperados)

En corto:

- La pasó en 12 de 18 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 5 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 19 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 6 de 6, con 2.3 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.5 balones por partido con él en pista y robó el 7%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Luka Doncic (1.9 robos+tapones por partido)
- Minutos: 28 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 27.9 esperados (suplente, ±4.5).
- ✅ Forma: 1.0 en sus últimos 5, 1.5 esta temporada (18 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.8% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 1.7% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +4% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -3%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Joel Embiid, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -0%, asistencias +14%).
- ⚠️ sin Joel Embiid (7 partidos): 28.6 min vs 24.4 con él.

- ⚠️ Alertas: suplente.
- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 11.8% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- Tapones **0.4** (por componentes 0.5 · por tasa por minuto y defensa rival 0.4): tapona el 1.7% de los tiros de 2 del rival en pista × 48.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 26.3 | 26.0 | 22.4 | 18.0 |
| Robos | 0.6 | 0.5 | 1.0 | 0.8 | 1.0 |
| % de las pérdidas del rival que roba | 6.8% | 6.7% | 13.3% | 11.5% | 20.0% |
| Tapones | 0.4 | 0.5 | 0.5 | 0.3 | 0.0 |
| % de los tiros de 2 del rival que tapona | 1.5% | 1.7% | 1.8% | 1.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +9%, vs defensa débil -12%; rebotes: vs defensa fuerte +8%, vs defensa media -2%, vs defensa débil -11%; asistencias: vs defensa fuerte -3%, vs defensa media +18%, vs defensa débil -11%; triples: vs defensa fuerte +5%, vs defensa media +16%, vs defensa débil -29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 30% | 35% | 35% |
| triple de esquina | 30% | 45% | 38% | 37% |
| bajo el aro | 23% | 66% | 67% | 70% |
| pintura | 5% | 46% | 45% | 44% |
| media distancia | 3% | 40% | 41% | 43% |

#### LeBron James (aleros/ala-pívots) vs Los Angeles Lakers

- Minutos esperados: **33.8** (± 3.3); 96 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Joel Embiid, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +9%, asistencias +8%)
- sin Joel Embiid (5 partidos): 33.0 min vs 32.8 con él
- Su prop más probable hoy: **LeBron James: menos de 1.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra aleros/ala-pívots en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.2 robos?** (línea 1.5; 33.8 minutos esperados)

En corto:

- La pasó en 18 de 23 esta temporada (falló con 3, 3, 2, 2)
- Con 30+ minutos (hoy se esperan 34): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 13 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 12 de 17, con 1.1 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.6 balones por partido con él en pista y robó el 8%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Luka Doncic (1.5 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±3.3).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (23 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.5% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +4% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +4%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Joel Embiid, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +9%, asistencias +8%).
- ⚠️ sin Joel Embiid (5 partidos): 33.0 min vs 32.8 con él.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.5% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 33.2 | 32.9 | 32.8 | - |
| Robos | 1.0 | 0.8 | 1.0 | 1.2 | - |
| % de las pérdidas del rival que roba | 9.6% | 8.3% | 11.7% | 12.4% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +1%; rebotes: vs defensa fuerte -12%, vs defensa media +2%, vs defensa débil +14%; asistencias: vs defensa fuerte -7%, vs defensa media -2%, vs defensa débil +10%; triples: vs defensa fuerte -7%, vs defensa media +37%, vs defensa débil -28%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 74% | 67% | 70% |
| triple frontal | 23% | 35% | 35% | 35% |
| pintura | 22% | 42% | 45% | 44% |
| media distancia | 15% | 41% | 41% | 43% |
| triple de esquina | 6% | 38% | 38% | 37% |

#### Jake LaRavia (aleros/ala-pívots) vs Philadelphia 76ers

- Minutos esperados: **27.7** (± 7.0); 114 partidos en la base.
- sin Luka Doncic, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -4%, triples -15%, asistencias -5%)
- sin Luka Doncic (28 partidos): 24.1 min vs 24.7 con él
- Su prop más probable hoy: **Jake LaRavia: menos de 1.5 triples** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Philadelphia 76ers contra aleros/ala-pívots en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 0.9 triples?** (línea 1.5; 27.7 minutos esperados)

En corto:

- La pasó en 18 de 29 esta temporada (falló con 2, 2, 2, 2)
- Con 24+ minutos (hoy se esperan 28): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 14 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 6 de 8, con 1.2 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (23% de sus tiros, 34% de acierto); el rival es #17 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (22% de sus tiros, 36% de acierto); el rival es #20 de 30 en acierto que deja ahí (37%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 39% (39% de acierto), penetración 29% (54% de acierto), corte 9% (89% de acierto); en recibe y tira el rival es #19 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.08 de media)
- Oportunidades: 2.5 triples intentados esperados al 35%
- El rival no tiene a Joel Embiid (0.6 triples por partido)
- Su equipo no tiene a Luka Doncic: más tiros y balón para él
- Minutos: 28 esperados (titular, ±7)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 27.7 esperados (titular, ±7.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (29 partidos), 0.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.5 triples intentados (su ritmo 3.7 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Joel Embiid (titular); +1.7% en esta estadística.
- ⚠️ sin Luka Doncic, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -4%, triples -15%, asistencias -5%).
- ⚠️ sin Luka Doncic (28 partidos): 24.1 min vs 24.7 con él.

- ⚠️ Alertas: minutos inestables, sin Luka Doncic: más tiros para él.
- Triples **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): 2.5 triples intentados (su ritmo 3.7 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 26.8 | 26.5 | 23.9 | 20.0 |
| Triples anotados | 1.2 | 1.1 | 1.0 | 0.8 | 0.5 |
| Triples intentados | 2.8 | 2.9 | 2.5 | 2.7 | 3.0 |
| % triples | 42.9% | 37.9% | 41.1% | 30.6% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +23%, vs defensa débil -11%; rebotes: vs defensa fuerte -3%, vs defensa media -7%, vs defensa débil +11%; asistencias: vs defensa fuerte +18%, vs defensa media -31%, vs defensa débil +5%; triples: vs defensa fuerte +4%, vs defensa media +14%, vs defensa débil -19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 67% | 67% | 68% |
| triple frontal | 23% | 34% | 35% | 35% |
| triple de esquina | 22% | 36% | 38% | 37% |
| pintura | 21% | 40% | 45% | 42% |
| media distancia | 2% | 32% | 41% | 40% |

#### Tyrese Maxey (bases/escoltas) vs Los Angeles Lakers

- Minutos esperados: **33.3** (± 3.0); 110 partidos en la base.
- sin Joel Embiid, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +14%, asistencias +3%)
- sin Joel Embiid (48 partidos): 36.5 min vs 37.9 con él
- Su prop más probable hoy: **Tyrese Maxey: menos de 1.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra bases/escoltas en robos: +10% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.2 robos?** (línea 1.5; 33.3 minutos esperados)

En corto:

- La pasó en 19 de 29 esta temporada (falló con 3, 3, 4, 2)
- Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 14 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 6 de 8, con 0.9 de media (últimos 60 partidos)
- El rival es #5 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.8 balones por partido con él en pista y robó el 12%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Luka Doncic (1.5 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (2 factores a favor, 2 en contra):

- ✅ Minutos: 33.3 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (29 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.2% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +10% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +10%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 4, 2 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Joel Embiid, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +14%, asistencias +3%).
- ⚠️ sin Joel Embiid (48 partidos): 36.5 min vs 37.9 con él.

- ⚠️ Alertas: falla en partidos normales (10 de 29 esta temporada).
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.2% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 33.5 | 35.0 | 37.0 | 38.0 |
| Robos | 0.8 | 1.3 | 1.1 | 1.7 | 3.0 |
| % de las pérdidas del rival que roba | 6.6% | 12.0% | 10.9% | 15.7% | 20.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +3%, vs defensa débil +7%; rebotes: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +13%; asistencias: vs defensa fuerte -7%, vs defensa media -6%, vs defensa débil +17%; triples: vs defensa fuerte -10%, vs defensa media +8%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 35% | 35% | 35% |
| bajo el aro | 27% | 68% | 67% | 70% |
| pintura | 20% | 43% | 45% | 44% |
| media distancia | 13% | 42% | 41% | 43% |
| triple de esquina | 4% | 27% | 38% | 37% |

#### Kentavious Caldwell-Pope (bases/escoltas) vs Los Angeles Lakers

- Minutos esperados: **23.1** (± 4.5); 76 partidos en la base.
- sin Joel Embiid, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -0%, asistencias +1%)
- sin Joel Embiid (9 partidos): 24.1 min vs 23.6 con él
- Su prop más probable hoy: **Kentavious Caldwell-Pope: más de 0.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 triples?** (línea 0.5; 23.1 minutos esperados)

En corto:

- La pasó en 24 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 19+ minutos (hoy se esperan 23): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 11 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 19+ minutos: 12 de 13, con 1.7 de media (últimos 60 partidos)
- El rival es #17 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (36% de sus tiros, 35% de acierto); el rival es #20 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 57% (47% de acierto), creado 26% (43% de acierto), penetración 16% (31% de acierto); en recibe y tira el rival es #8 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.2 triples intentados esperados al 37%
- El rival no tiene a Luka Doncic (4.5 triples por partido)
- Su equipo no tiene a Joel Embiid: más tiros y balón para él
- Minutos: 23 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 23.1 esperados (suplente, ±4.5).
- ✅ Forma: 1.0 en sus últimos 5, 1.3 esta temporada (30 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 5.0 por 36'; el rival concede +0% de triples en su reparto) × 37% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 4, 2 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Luka Doncic (titular); +1.7% en esta estadística.
- ⚠️ sin Joel Embiid, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -0%, asistencias +1%).
- ⚠️ sin Joel Embiid (9 partidos): 24.1 min vs 23.6 con él.

- ⚠️ Alertas: suplente.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.2 triples intentados (su ritmo 5.0 por 36'; el rival concede +0% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 24.2 | 23.8 | 20.9 | 24.0 |
| Triples anotados | 1.0 | 1.2 | 1.3 | 1.0 | 2.3 |
| Triples intentados | 2.6 | 2.9 | 3.1 | 3.3 | 5.0 |
| % triples | 38.5% | 41.4% | 43.0% | 31.8% | 46.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -22%, vs defensa media +28%, vs defensa débil +10%; rebotes: vs defensa fuerte +6%, vs defensa media +9%, vs defensa débil -19%; asistencias: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +12%; triples: vs defensa fuerte -29%, vs defensa media +26%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 35% | 35% | 35% |
| triple de esquina | 19% | 41% | 38% | 37% |
| media distancia | 19% | 45% | 41% | 43% |
| pintura | 14% | 45% | 45% | 44% |
| bajo el aro | 12% | 59% | 67% | 70% |

## Oklahoma City Thunder @ Minnesota Timberwolves

Diferencia esperada: Minnesota Timberwolves por 4.5.

Parte de lesiones: Donte DiVincenzo (Out); Jaylin Williams (Out); Terrence Shannon Jr. (Out); Jonathan Kuminga (Day-To-Day); Bones Hyland (Out); Jalen Williams (Out); Cason Wallace (Out); Ajay Mitchell (Out); Thomas Sorber (Out); Joan Beringer (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIN | Jaden McDaniels | 16.1 | 13.4 | -3% | 6.9 | +0.9" |
| MIN | LaMelo Ball | 24.7 | 21.0 | -3% | 4.7 | +2.0" |
| MIN | Ayo Dosunmu | 17.0 | 15.3 | -4% | 3.9 | -1.0" |
| MIN | Rudy Gobert | 12.6 | 12.3 | -7% | 10.6 | -0.5" |
| OKC | Shai Gilgeous-Alexander | 30.4 | 27.6 | -2% | 4.2 | +1.6" |
| MIN | Jonathan Kuminga | 17.2 | 16.6 | -3% | 7.4 | -1.1" |
| OKC | Jared McCain | 16.3 | 19.1 | -2% | 3.2 | -1.4" |
| OKC | Isaiah Hartenstein | 10.3 | 8.9 | -4% | 11.9 | -1.0" |
| OKC | Aday Mara | 13.6 | 15.5 | -4% | 8.9 | +2.0" |
| OKC | Kenrich Williams | 11.1 | 9.8 | -2% | 5.1 | +2.6" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **LaMelo Ball: menos de 1.5 robos** | **70%** | 75% | 64% | 1.0 ± 1.0 | 10/10 | 14/24 | 1, 0 | 1.44 (69%) |
| **Alex Caruso: menos de 1.5 robos** | **66%** | 73% | 57% | 1.0 ± 1.1 | 7/10 | 15/20 | 2, 3, 0, 0 | 1.63 (61%) |
| **Jaden McDaniels: menos de 4.5 asistencias** | **66%** | 72% | 57% | 3.3 ± 1.8 | 7/10 | 22/30 | 5, 1, 4, 2, 3 | 1.66 (60%) |
| **Shai Gilgeous-Alexander: menos de 1.5 robos** | **64%** | 68% | 58% | 1.1 ± 1.1 | 5/10 | 20/29 | 0, 2, 1, 2, 3 | 1.55 (65%) |
| **Rudy Gobert: más de 1.5 asistencias** | **64%** | 66% | 61% | 2.5 ± 1.8 | 8/10 | 18/29 | 0, 2, 3, 1, 3 | 1.54 (65%) |
| **Jonathan Kuminga: más de 7.5 reb+ast** | **63%** | 69% | 54% | 9.9 ± 3.6 | 7/10 | 18/30 | 6, 8, 7 | 1.73 (58%) |
| **Trey Lyles: menos de 16.5 pts+reb** ⚠️ suplente | **62%** | 64% | 59% | 14.7 ± 6.0 | 6/10 | 25/31 | 19 | 1.36 (73%) |
| **Isaiah Hartenstein: más de 0.5 robos** | **62%** | 63% | 61% | 1.0 ± 1.0 | 6/10 | 17/28 | 2, 0, 0, 0, 1 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### LaMelo Ball (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **35.8** (± 3.0); 93 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (7 partidos): 33.0 min vs 28.1 con él; pts +8%/min, reb -13%/min, ast +9%/min
- sin Bones Hyland: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **LaMelo Ball: menos de 1.5 robos** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en robos: -12% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.0 robos?** (línea 1.5; 35.8 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 2, 4, 2, 2)
- Con 32+ minutos (hoy se esperan 36): 6 de 6 en sus últimos 15
- Hoy juega más que de costumbre (36 min frente a 32): con 32+ minutos, esta temporada y la pasada, la pasó 18 de 19 (95%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 10 de 10, con 0.6 de media (últimos 60 partidos)
- El rival es #27 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 6%
- El rival es #30 de 30 en balones que pierde (#1 = el que más; 11.8 por partido)
- El rival no tiene a Ajay Mitchell (0.9 robos por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 35.8 esperados (titular, ±3.0).
- ✅ Forma: 0.4 en sus últimos 5, 1.4 esta temporada (24 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.2% de las pérdidas del rival en pista × 12.3 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -12% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -12%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (7 partidos): 33.0 min vs 28.1 con él; pts +8%/min, reb -13%/min, ast +9%/min.
- ⚠️ sin Bones Hyland: muestra insuficiente (2 partidos sin él).

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): roba el 13.2% de las pérdidas del rival en pista × 12.3 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 32.4 | 29.5 | 27.7 | 27.0 |
| Robos | 0.4 | 0.6 | 1.4 | 1.1 | 0.5 |
| % de las pérdidas del rival que roba | 4.3% | 5.9% | 13.7% | 16.7% | 12.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -2%, vs defensa débil +8%; rebotes: vs defensa fuerte +5%, vs defensa media +4%, vs defensa débil -8%; asistencias: vs defensa fuerte -14%, vs defensa media +5%, vs defensa débil +11%; triples: vs defensa fuerte +7%, vs defensa media -7%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 52% | 37% | 35% | 36% |
| pintura | 21% | 44% | 45% | 41% |
| bajo el aro | 15% | 59% | 67% | 62% |
| triple de esquina | 7% | 37% | 38% | 39% |
| media distancia | 6% | 35% | 41% | 40% |

#### Alex Caruso (bases/escoltas) vs Minnesota Timberwolves

- Minutos esperados: **24.2** (± 8.9); 88 partidos en la base.
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Ajay Mitchell (20 partidos): 21.2 min vs 19.2 con él; reb -23%/min, ast -16%/min
- Su prop más probable hoy: **Alex Caruso: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra bases/escoltas en robos: -4% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.0 robos?** (línea 1.5; 24.2 minutos esperados)

En corto:

- La pasó en 15 de 20 esta temporada (falló con 3, 2, 4, 3)
- Con 20+ minutos (hoy se esperan 24): 6 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 9 de 18, con 1.6 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.9 balones por partido con él en pista y robó el 20%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- El rival no tiene a Terrence Shannon Jr. (0.6 robos por partido)
- Minutos: 24 esperados (titular, ±9)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 24.2 esperados (titular, ±8.9).
- ✅ Forma: 0.6 en sus últimos 5, 1.2 esta temporada (20 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 16.4% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -4% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 3, 0, 0 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Ajay Mitchell (20 partidos): 21.2 min vs 19.2 con él; reb -23%/min, ast -16%/min.

- ⚠️ Alertas: minutos inestables.
- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 16.4% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.6 | 22.5 | 21.4 | 19.1 | 23.2 |
| Robos | 0.6 | 1.4 | 1.2 | 1.3 | 1.2 |
| % de las pérdidas del rival que roba | 10.3% | 20.3% | 16.8% | 17.8% | 13.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +12%, vs defensa media -7%, vs defensa débil -7%; rebotes: vs defensa fuerte -3%, vs defensa media +8%, vs defensa débil -2%; asistencias: vs defensa fuerte -18%, vs defensa media +13%, vs defensa débil +24%; triples: vs defensa fuerte +5%, vs defensa media +2%, vs defensa débil -12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 40% | 35% | 34% |
| bajo el aro | 25% | 66% | 67% | 64% |
| triple de esquina | 24% | 33% | 38% | 38% |
| pintura | 12% | 43% | 45% | 41% |
| media distancia | 2% | 47% | 41% | 39% |

#### Jaden McDaniels (aleros/ala-pívots) vs Oklahoma City Thunder

- Minutos esperados: **38.5** (± 3.5); 109 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (49 partidos): 32.8 min vs 32.2 con él; reb -6%/min
- sin Bones Hyland (15 partidos): 34.9 min vs 32.1 con él; pts -10%/min, ast -20%/min
- Su prop más probable hoy: **Jaden McDaniels: menos de 4.5 asistencias** (66%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Oklahoma City Thunder contra aleros/ala-pívots en asistencias: -2% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 3.3 asistencias?** (línea 4.5; 38.5 minutos esperados)

En corto:

- La pasó en 22 de 30 esta temporada (falló con 7, 7, 7, 5)
- Con 34+ minutos (hoy se esperan 38): 5 de 9 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 25 de 34 (74%)
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 12 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 34+ minutos: 4 de 6, con 3.2 de media (últimos 60 partidos)
- El rival es #19 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.9; con él en pista metieron el 103% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.7%
- Oportunidades: asiste el 14% de las canastas de sus compañeros con él en pista
- El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
- Minutos: 38 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 38.5 esperados (titular, ±3.5).
- ✅ Forma: 3.4 en sus últimos 5, 3.8 esta temporada (30 partidos), 2.7 la temporada pasada (línea 4.5).
- ➖ Cómo produce asistencias: asiste el 14.0% de las canastas de sus compañeros en pista × 25.7 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -2% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 5, 1, 4, 2, 3 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ❌ Bajas del rival: sin Ajay Mitchell (titular); +1.5% en esta estadística.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (49 partidos): 32.8 min vs 32.2 con él; reb -6%/min.
- ⚠️ sin Bones Hyland (15 partidos): 34.9 min vs 32.1 con él; pts -10%/min, ast -20%/min.

- Asistencias **3.3** (por componentes 3.0 · por tasa por minuto y defensa rival 3.3): asiste el 14.0% de las canastas de sus compañeros en pista × 25.7 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.0 | 35.0 | 34.3 | 31.8 | 30.2 |
| Asistencias | 3.4 | 3.9 | 3.8 | 2.8 | 3.0 |
| % de las canastas de compañeros que asiste | 11.9% | 14.4% | 15.0% | 11.5% | 15.1% |
| Pérdidas por jugada | 13.2% | 16.8% | 14.2% | 12.7% | 14.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +6%, vs defensa débil -1%; rebotes: vs defensa fuerte -10%, vs defensa media +8%, vs defensa débil +5%; asistencias: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +7%; triples: vs defensa fuerte -6%, vs defensa media -18%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 31% | 48% | 45% | 41% |
| bajo el aro | 26% | 70% | 67% | 62% |
| triple frontal | 19% | 35% | 35% | 36% |
| media distancia | 12% | 50% | 41% | 40% |
| triple de esquina | 12% | 41% | 38% | 39% |

#### Shai Gilgeous-Alexander (bases/escoltas) vs Minnesota Timberwolves

- Minutos esperados: **35.3** (± 3.0); 106 partidos en la base.
- Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Ajay Mitchell ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Shai Gilgeous-Alexander: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra bases/escoltas en robos: -4% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.1 robos?** (línea 1.5; 35.3 minutos esperados)

En corto:

- La pasó en 20 de 29 esta temporada (falló con 3, 2, 2, 2)
- Con 31+ minutos (hoy se esperan 35): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 11 de 19, con 1.4 de media (últimos 60 partidos)
- El rival es #20 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.4 balones por partido con él en pista y robó el 15%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- El rival no tiene a Terrence Shannon Jr. (0.6 robos por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 35.3 esperados (titular, ±3.0).
- ❌ Forma: 1.6 en sus últimos 5, 1.0 esta temporada (29 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.3% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -4% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -4%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2, 1, 2, 3 (2 de 5 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Jalen Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Cason Wallace ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Ajay Mitchell ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: falla en partidos normales (9 de 29 esta temporada).
- Robos **1.1** (por componentes 1.3 · por tasa por minuto y defensa rival 1.0): roba el 11.3% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 35.3 | 34.4 | 33.5 | 35.0 |
| Robos | 1.6 | 1.4 | 1.0 | 1.4 | 1.6 |
| % de las pérdidas del rival que roba | 16.7% | 14.9% | 10.4% | 12.2% | 14.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +7%; rebotes: vs defensa fuerte -3%, vs defensa media +12%, vs defensa débil -4%; asistencias: vs defensa fuerte -7%, vs defensa media +9%, vs defensa débil +3%; triples: vs defensa fuerte -19%, vs defensa media -8%, vs defensa débil +42%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| media distancia | 29% | 47% | 41% | 39% |
| pintura | 25% | 50% | 45% | 41% |
| bajo el aro | 23% | 67% | 67% | 64% |
| triple frontal | 22% | 38% | 35% | 34% |
| triple de esquina | 1% | 35% | 38% | 38% |

#### Rudy Gobert (pívots) vs Oklahoma City Thunder

- Minutos esperados: **35.7** (± 6.8); 111 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (48 partidos): 31.5 min vs 30.7 con él; pts +5%/min, ast -16%/min
- sin Bones Hyland (14 partidos): 31.4 min vs 31.0 con él; pts +6%/min, reb -7%/min, ast +26%/min
- Su prop más probable hoy: **Rudy Gobert: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Oklahoma City Thunder contra pívots en asistencias: -5% respecto a la media; ajuste por su historial contra defensas similares: -8%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 35.7 minutos esperados)

En corto:

- La pasó en 18 de 29 esta temporada (falló con 1, 1, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 4 de 9 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 32+ minutos: 3 de 8, con 1.4 de media (últimos 60 partidos)
- El rival es #22 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 2.9; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.4%
- Oportunidades: asiste el 9% de las canastas de sus compañeros con él en pista
- El rival no tiene a Ajay Mitchell (4.5 asistencias por partido)
- Minutos: 36 esperados (titular, ±7)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 35.7 esperados (titular, ±6.8).
- ✅ Forma: 3.0 en sus últimos 5, 2.2 esta temporada (29 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 9.4% de las canastas de sus compañeros en pista × 24.5 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -5% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 3, 1, 3 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Ajay Mitchell (titular); +1.5% en esta estadística.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (48 partidos): 31.5 min vs 30.7 con él; pts +5%/min, ast -16%/min.
- ⚠️ sin Bones Hyland (14 partidos): 31.4 min vs 31.0 con él; pts +6%/min, reb -7%/min, ast +26%/min.

- ⚠️ Alertas: minutos inestables.
- Asistencias **2.5** (por componentes 2.4 · por tasa por minuto y defensa rival 2.4): asiste el 9.4% de las canastas de sus compañeros en pista × 24.5 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.0 | 32.8 | 30.8 | 31.1 | 32.0 |
| Asistencias | 3.0 | 2.9 | 2.2 | 1.7 | 1.8 |
| % de las canastas de compañeros que asiste | 11.0% | 11.3% | 8.9% | 7.1% | 7.8% |
| Pérdidas por jugada | 6.9% | 6.6% | 10.9% | 14.7% | 15.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +1%, vs defensa débil +8%; rebotes: vs defensa fuerte -8%, vs defensa media -3%, vs defensa débil +10%; asistencias: vs defensa fuerte -15%, vs defensa media +1%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 81% | 67% | 67% | 62% |
| pintura | 16% | 40% | 45% | 41% |
| triple frontal | 2% | 28% | 35% | 36% |
| media distancia | 1% | 38% | 41% | 40% |
| triple de esquina | 0% | 36% | 38% | 39% |

## Denver Nuggets @ Golden State Warriors

Diferencia esperada: Denver Nuggets por 4.5.

Parte de lesiones: Stephen Curry (Day-To-Day); DeMar DeRozan (Out); De'Anthony Melton (Out); Moses Moody (Out); Spencer Jones (Out); Trevon Brazile (Out); Jimmy Butler III (Out); Draymond Green (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| GS | Brandin Podziemski | 21.1 | 19.2 | -1% | 6.5 | -0.4" |
| GS | Yaxel Lendeborg | 23.7 | 16.3 | +4% | 6.6 | +0.5" |
| DEN | Nikola Jokic | 21.7 | 21.7 | +2% | 9.7 | +1.8" |
| DEN | Jamal Murray | 24.5 | 25.6 | +1% | 4.2 | +1.5" |
| GS | Stephen Curry | 23.9 | 28.5 | -1% | 3.5 | -2.4" |
| DEN | Rui Hachimura | 14.2 | 13.7 | +1% | 5.4 | +0.5" |
| DEN | Christian Braun | 11.5 | 9.1 | +2% | 3.7 | +3.5" |
| GS | Charles Bassey | 14.2 | 10.2 | -1% | 9.9 | -1.0" |
| GS | Gui Santos | 13.0 | 10.0 | +4% | 4.1 | -1.5" |
| DEN | Cameron Johnson | 11.8 | 11.2 | +1% | 3.1 | +0.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Yaxel Lendeborg | **más de 3.5 asistencias** | **81%** | 1.23 | 6.8 | 8/10 |
| Brandin Podziemski | **más de 23.5 pts+reb+ast** | **80%** | 1.24 | 32.8 | 7/10 |
| Brandin Podziemski | **más de 14.5 puntos** | **78%** | 1.28 | 21.1 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Cameron Johnson: más de 0.5 robos** | **66%** | 67% | 63% | 1.1 ± 1.1 | 7/10 | 20/25 | 0, 1, 0, 1 | 1.51 (66%) |
| **Brandin Podziemski: más de 19.5 pts+ast** | **64%** | 73% | 51% | 26.2 ± 8.1 | 6/10 | 16/28 | 30, 23, 25, 27, 10 | 1.83 (55%) |
| **Derrick Jones Jr.: más de 0.5 triples** ⚠️ suplente | **64%** | 64% | 64% | 1.2 ± 1.2 | 6/10 | 19/27 | 1, 1, 1, 0, 0 | 1.46 (69%) |
| **Brandin Podziemski: más de 21.5 pts+reb** | **64%** | 73% | 49% | 27.6 ± 6.8 | 6/10 | 15/28 | 30, 25, 28, 33, 9 | 1.91 (52%) |
| **Gui Santos: más de 0.5 triples** | **63%** | 62% | 64% | 1.3 ± 1.3 | 5/10 | 14/27 | 4, 1, 1, 2, 0 | 1.46 (69%) |
| **Gui Santos: más de 15.5 pts+reb+ast** | **63%** | 71% | 51% | 20.9 ± 6.8 | 6/10 | 12/27 | 23, 17, 22, 29, 5 | 1.83 (55%) |
| **Jamal Murray: menos de 1.5 robos** | **63%** | 61% | 65% | 1.2 ± 1.1 | 5/10 | 17/27 | 2, 3, 2, 1, 2 | 1.42 (71%) |
| **Rui Hachimura: más de 1.5 triples** | **62%** | 64% | 60% | 2.2 ± 1.5 | 8/10 | 18/25 | 3, 4, 2, 4 | 1.56 (64%) |

### Fichas de los jugadores destacados

#### Cameron Johnson (aleros/ala-pívots) vs Golden State Warriors

- Minutos esperados: **23.7** (± 4.5); 80 partidos en la base.
- Su prop más probable hoy: **Cameron Johnson: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra aleros/ala-pívots en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.1 robos?** (línea 0.5; 23.7 minutos esperados)

En corto:

- La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 18 de 25, con 1.3 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.3 balones por partido con él en pista y robó el 19%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.3 por partido)
- El rival no tiene a Draymond Green (0.9 robos por partido)
- Minutos: 24 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 23.7 esperados (titular, ±4.5).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (25 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.8% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1, 0, 1 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 14.8% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.4 | 25.1 | 27.5 | 30.8 | 25.8 |
| Robos | 1.4 | 1.4 | 1.3 | 0.8 | 0.5 |
| % de las pérdidas del rival que roba | 21.2% | 19.2% | 15.6% | 10.8% | 5.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +12%; rebotes: vs defensa fuerte +7%, vs defensa media -9%, vs defensa débil +4%; asistencias: vs defensa fuerte +1%, vs defensa media -20%, vs defensa débil +20%; triples: vs defensa fuerte -8%, vs defensa media -3%, vs defensa débil +29%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 37% | 35% | 35% |
| bajo el aro | 23% | 72% | 67% | 70% |
| triple de esquina | 20% | 41% | 38% | 39% |
| pintura | 14% | 42% | 45% | 47% |
| media distancia | 8% | 40% | 41% | 43% |

#### Brandin Podziemski (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **35.4** (± 3.0); 106 partidos en la base.
- De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +8%, triples -10%, asistencias -5%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Draymond Green (21 partidos): 30.7 min vs 29.7 con él; pts +9%/min, reb +20%/min, ast +28%/min
- Su prop más probable hoy: **Brandin Podziemski: más de 19.5 pts+ast** (64%). Con 80% de probabilidad: más de 18.5 / menos de 33.5.
- Defensa de Denver Nuggets contra bases/escoltas en pts+ast: -0% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 26.2 pts+ast?** (línea 19.5; 35.4 minutos esperados)

En corto:

- La pasó en 16 de 28 esta temporada (falló con 18, 18, 9, 13)
- Con 31+ minutos (hoy se esperan 35): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 7 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 11 de 13, con 24.2 de media (últimos 60 partidos)
- El rival es #24 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (42% de sus tiros, 36% de acierto); el rival es #13 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es pintura (21% de sus tiros, 51% de acierto); el rival es #9 de 30 en acierto que deja ahí (45%, liga 45%)
- El rival es #27 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -9% frente a la media)
- Puntería: en sus últimos 10 metió el 126% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): recibe y tira 41% (49% de acierto), penetración 29% (62% de acierto), creado 26% (44% de acierto); en recibe y tira el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.08 de media)
- Oportunidades: 15.9 tiros de campo y 4.2 libres esperados (1.13 puntos por tiro)
- Transición: el rival concede 15.3 puntos por partido al contraataque (#8 de 30, #1 = el que más); él anota 1.8 así por partido (ajuste aplicado +0.4%)
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.4 esperados (titular, ±3.0).
- ✅ Forma: 26.2 en sus últimos 5, 21.3 esta temporada (28 partidos), 18.6 la temporada pasada (línea 19.5).
- ➖ Cómo produce puntos: 15.9 tiros de campo (su ritmo 13.3 por 36'; el rival concede +2% de tiros) × 1.13 puntos por tiro [triple frontal 42% de sus tiros al 36% (rival concede 35%, liga 35%); pintura 21% de sus tiros al 51% (rival concede 45%, liga 45%); bajo el aro 15% de sus tiros al 68% (rival concede 69%, liga 67%); media distancia 13% de sus tiros al 43% (rival concede 40%, liga 41%)] + 4.2 tiros libres × 74%.
- ➖ Cómo produce asistencias: asiste el 17.2% de las canastas de sus compañeros en pista × 23.0 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -2% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 30, 23, 25, 27, 10 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +8%, triples -10%, asistencias -5%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Draymond Green (21 partidos): 30.7 min vs 29.7 con él; pts +9%/min, reb +20%/min, ast +28%/min.

- Puntos **21.1** (por componentes 21.0 · por tasa por minuto y defensa rival 21.8): 15.9 tiros de campo (su ritmo 13.3 por 36'; el rival concede +2% de tiros) × 1.13 puntos por tiro [triple frontal 42% de sus tiros al 36% (rival concede 35%, liga 35%); pintura 21% de sus tiros al 51% (rival concede 45%, liga 45%); bajo el aro 15% de sus tiros al 68% (rival concede 69%, liga 67%); media distancia 13% de sus tiros al 43% (rival concede 40%, liga 41%)] + 4.2 tiros libres × 74%.
- Asistencias **5.2** (por componentes 4.8 · por tasa por minuto y defensa rival 5.3): asiste el 17.2% de las canastas de sus compañeros en pista × 23.0 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 34.5 | 33.3 | 28.7 | 32.0 |
| Puntos | 21.6 | 19.2 | 17.3 | 14.1 | 17.8 |
| Tiros de campo intentados | 14.0 | 12.1 | 12.2 | 10.7 | 12.6 |
| % tiros de campo | 52.9% | 54.5% | 48.8% | 45.6% | 54.0% |
| Triples intentados | 8.0 | 6.8 | 7.0 | 5.1 | 5.8 |
| % triples | 47.5% | 48.5% | 41.8% | 37.0% | 51.7% |
| Tiros libres intentados | 3.4 | 3.6 | 3.4 | 3.1 | 1.6 |
| % tiros libres | 88.2% | 75.0% | 70.8% | 79.8% | 75.0% |
| Jugadas que usa por 36 min | 18.7 | 16.6 | 16.8 | 17.3 | 16.5 |
| Asistencias | 4.6 | 4.7 | 4.0 | 3.7 | 5.2 |
| % de las canastas de compañeros que asiste | 19.5% | 18.7% | 17.2% | 17.5% | 20.5% |
| Pérdidas por jugada | 13.4% | 13.9% | 11.7% | 12.3% | 9.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +0%, vs defensa débil +1%; rebotes: vs defensa fuerte -3%, vs defensa media -4%, vs defensa débil +7%; asistencias: vs defensa fuerte -10%, vs defensa media -14%, vs defensa débil +22%; triples: vs defensa fuerte -9%, vs defensa media +0%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 42% | 36% | 35% | 35% |
| pintura | 21% | 51% | 45% | 45% |
| bajo el aro | 15% | 68% | 67% | 69% |
| media distancia | 13% | 43% | 41% | 40% |
| triple de esquina | 9% | 51% | 38% | 36% |

#### Derrick Jones Jr. (aleros/ala-pívots) vs Golden State Warriors

- Minutos esperados: **23.6** (± 4.7); 74 partidos en la base.
- Su prop más probable hoy: **Derrick Jones Jr.: más de 0.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra aleros/ala-pívots en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 triples?** (línea 0.5; 23.6 minutos esperados)

En corto:

- La pasó en 19 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 8 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 20+ minutos: 15 de 21, con 1.2 de media (últimos 60 partidos)
- El rival es #17 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -0% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 37% de acierto); el rival es #19 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 35% (38% de acierto), corte 23% (83% de acierto), penetración 22% (65% de acierto); en recibe y tira el rival es #6 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.08 de media)
- Oportunidades: 2.9 triples intentados esperados al 40%
- El rival no tiene a Draymond Green (1.0 triples por partido)
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 23.6 esperados (suplente, ±4.7).
- ✅ Forma: 1.6 en sus últimos 5, 1.5 esta temporada (27 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 2.9 triples intentados (su ritmo 4.4 por 36'; el rival concede +0% de triples en su reparto) × 40% esperado.
- ➖ Defensa: el rival concede -0% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 1, 0, 0 (3 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Draymond Green (titular); +1.7% en esta estadística.

- ⚠️ Alertas: suplente.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): 2.9 triples intentados (su ritmo 4.4 por 36'; el rival concede +0% de triples en su reparto) × 40% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.8 | 25.6 | 27.0 | 27.3 | 24.4 |
| Triples anotados | 1.6 | 1.3 | 1.5 | 1.0 | 0.6 |
| Triples intentados | 3.0 | 2.8 | 3.4 | 3.0 | 3.4 |
| % triples | 53.3% | 46.4% | 44.0% | 34.5% | 17.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -1%, vs defensa débil -9%; rebotes: vs defensa fuerte -11%, vs defensa media +21%, vs defensa débil -8%; asistencias: vs defensa fuerte -12%, vs defensa media +2%, vs defensa débil +11%; triples: vs defensa fuerte -9%, vs defensa media -15%, vs defensa débil +48%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 38% | 72% | 67% | 70% |
| triple frontal | 25% | 37% | 35% | 35% |
| triple de esquina | 18% | 42% | 38% | 39% |
| pintura | 17% | 42% | 45% | 47% |
| media distancia | 2% | 36% | 41% | 43% |

#### Gui Santos (aleros/ala-pívots) vs Denver Nuggets

- Minutos esperados: **24.8** (± 3.0); 92 partidos en la base.
- De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +16%, triples +3%, asistencias +15%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Draymond Green (21 partidos): 21.9 min vs 21.6 con él; ast +14%/min
- Su prop más probable hoy: **Gui Santos: más de 0.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Denver Nuggets contra aleros/ala-pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.3 triples?** (línea 0.5; 24.8 minutos esperados)

En corto:

- La pasó en 14 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 10 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 15 de 18, con 2.0 de media (últimos 60 partidos)
- El rival es #4 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Su zona principal es triple frontal (31% de sus tiros, 33% de acierto); el rival es #13 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 44% (35% de acierto), penetración 26% (56% de acierto), corte 14% (73% de acierto); en recibe y tira el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.6 triples intentados esperados al 34%
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 25 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 24.8 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (27 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 5.1 por 36'; el rival concede +2% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede +8% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +3%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 1, 1, 2, 0 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +16%, triples +3%, asistencias +15%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Draymond Green (21 partidos): 21.9 min vs 21.6 con él; ast +14%/min.

- Triples **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): 3.6 triples intentados (su ritmo 5.1 por 36'; el rival concede +2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.2 | 24.4 | 20.8 | 22.0 | 23.8 |
| Triples anotados | 1.2 | 1.3 | 0.9 | 1.2 | 1.6 |
| Triples intentados | 3.8 | 3.8 | 2.7 | 3.4 | 3.2 |
| % triples | 31.6% | 34.2% | 33.8% | 35.0% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +8%, vs defensa débil +4%; rebotes: vs defensa fuerte -14%, vs defensa media +0%, vs defensa débil +17%; asistencias: vs defensa fuerte -2%, vs defensa media -1%, vs defensa débil +2%; triples: vs defensa fuerte -15%, vs defensa media -2%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 68% | 67% | 69% |
| triple frontal | 31% | 33% | 35% | 35% |
| pintura | 20% | 47% | 45% | 45% |
| triple de esquina | 15% | 39% | 38% | 36% |
| media distancia | 1% | 42% | 41% | 40% |

#### Jamal Murray (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **32.8** (± 4.7); 105 partidos en la base.
- Su prop más probable hoy: **Jamal Murray: menos de 1.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra bases/escoltas en robos: +10% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 robos?** (línea 1.5; 32.8 minutos esperados)

En corto:

- La pasó en 17 de 27 esta temporada (falló con 3, 2, 2, 2)
- Con 29+ minutos (hoy se esperan 33): 6 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 16 de 26, con 1.2 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 14%
- El rival es #4 de 30 en balones que pierde (#1 = el que más; 15.3 por partido)
- El rival no tiene a Draymond Green (0.9 robos por partido)
- Minutos: 33 esperados (titular, ±5)

Razonamiento (2 factores a favor, 2 en contra):

- ✅ Minutos: 32.8 esperados (titular, ±4.7).
- ✅ Forma: 1.2 en sus últimos 5, 1.3 esta temporada (27 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +10% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +10%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 3, 2, 1, 2 (1 de 5 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 12.0% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 33.7 | 35.7 | 35.1 | 34.2 |
| Robos | 1.2 | 1.4 | 1.3 | 0.9 | 2.0 |
| % de las pérdidas del rival que roba | 12.2% | 13.6% | 11.9% | 10.8% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +1%, vs defensa débil +2%; rebotes: vs defensa fuerte -12%, vs defensa media +17%, vs defensa débil -0%; asistencias: vs defensa fuerte -13%, vs defensa media +10%, vs defensa débil +9%; triples: vs defensa fuerte -1%, vs defensa media -4%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 42% | 35% | 35% |
| pintura | 22% | 44% | 45% | 47% |
| media distancia | 20% | 46% | 41% | 43% |
| bajo el aro | 17% | 69% | 67% | 70% |
| triple de esquina | 5% | 45% | 38% | 39% |
