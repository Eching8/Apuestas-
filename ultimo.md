# Props NBA 2026-12-23

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 51 de 21
- ✅ Props de línea principal: muestra: 1157 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.6% vs prometido 68.4%
- ✅ Picks seguros: muestra: 891 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.2% vs prometido 86.2%
- ⬜ Props con cuota: beneficio positivo: -26.35 u en 1157
- ✅ Combinadas: muestra: 404 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 37.9% vs prometido 35.0%

## Seguimiento: combinadas de prueba del 2026-12-22

Ganadas 3 de 6 liquidadas.

**Combinada segura B (principales)** — ❌ perdida (prob. 29%, cuota 3.52)
  - ❌ Anthony Davis: más de 0.5 robos → 0
  - ❌ Isaiah Hartenstein: más de 0.5 robos → 0
  - ✅ Cooper Flagg: más de 0.5 tapones → 2

**Segura cuota 2+** — ❌ perdida (prob. 45%, cuota 2.26)
  - ❌ Anthony Davis: más de 0.5 robos → 0
  - ❌ Isaiah Hartenstein: más de 0.5 robos → 0

**Segura cuota 3+** — ❌ perdida (prob. 29%, cuota 3.52)
  - ❌ Anthony Davis: más de 0.5 robos → 0
  - ❌ Isaiah Hartenstein: más de 0.5 robos → 0
  - ✅ Cooper Flagg: más de 0.5 tapones → 2

**Bet builder (Detroit Pistons @ Oklahoma City Thunder)** — ✅ GANADA (prob. 53%)
  - ✅ Shai Gilgeous-Alexander: más de 0.5 triples → 1
  - ✅ Isaiah Joe: más de 1.5 triples → 4
  - ✅ Duncan Robinson: más de 1.5 triples → 5

**Bet builder (Toronto Raptors @ Washington Wizards)** — ✅ GANADA (prob. 49%)
  - ✅ AJ Dybantsa: más de 1.5 asistencias → 5
  - ✅ Immanuel Quickley: más de 1.5 triples → 4
  - ✅ Kyshawn George: más de 0.5 triples → 2

**Doble de bet builders** — ✅ GANADA (prob. 26%)
  - ✅ Shai Gilgeous-Alexander: más de 0.5 triples → 1
  - ✅ Isaiah Joe: más de 1.5 triples → 4
  - ✅ Duncan Robinson: más de 1.5 triples → 5
  - ✅ AJ Dybantsa: más de 1.5 asistencias → 5
  - ✅ Immanuel Quickley: más de 1.5 triples → 4
  - ✅ Kyshawn George: más de 0.5 triples → 2

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 24 | 13 | 54% | 61% | - |
| Bet builder | 166 | 73 | 44% | 40% | - |
| Segura cuota 10+ | 9 | 0 | 0% | 13% | -9.00 u en 9 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 41 | 25 | 61% | 48% | +11.91 u en 41 |
| Segura cuota 3+ | 34 | 14 | 41% | 34% | +8.87 u en 34 |
| Segura cuota 5+ | 26 | 3 | 12% | 22% | -11.36 u en 26 |
| Doble de bet builders | 37 | 9 | 24% | 20% | - |
| Combinada segura B (principales) | 41 | 15 | 37% | 28% | +7.96 u en 41 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Dallas Mavericks @ Sacramento Kings + Utah Jazz @ New York Knicks

Probabilidad de acertar los dos bet builders: **31%** (1 de cada 3); cuota justa **3.23**.

**Dallas Mavericks @ Sacramento Kings** — acertar las 4: **56%**, cuota justa 1.79

- Caleb Martin 2+ asistencias (82%; esperado 3.3; últ. 10: 10/10)
- Cooper Flagg 1+ triples (81%; esperado 1.7; últ. 10: 9/10)
- De'Andre Hunter 1+ triples (84%; esperado 2.1; últ. 10: 8/10)

**Utah Jazz @ New York Knicks** — acertar las 4: **56%**, cuota justa 1.80

- Lauri Markkanen 2+ triples (74%; esperado 2.9; últ. 10: 9/10)
- Ace Bailey 1+ triples (83%; esperado 2.0; últ. 10: 9/10)
- Mikal Bridges 1+ triples (90%; esperado 3.0; últ. 10: 9/10)

**Detroit Pistons @ Atlanta Hawks** — acertar las 4: **47%**, cuota justa 2.13

- Onyeka Okongwu 2+ asistencias (76%; esperado 3.2; últ. 10: 9/10)
- Isaiah Joe 2+ triples (77%; esperado 3.1; últ. 10: 8/10)
- Duncan Robinson 2+ triples (80%; esperado 3.3; últ. 10: 7/10)

**San Antonio Spurs @ Brooklyn Nets** — acertar las 4: **46%**, cuota justa 2.18

- Devin Vassell 2+ asistencias (74%; esperado 3.0; últ. 10: 8/10)
- Mikel Brown Jr. 2+ triples (76%; esperado 2.9; últ. 10: 8/10)
- Danny Wolf 1+ triples (81%; esperado 1.8; últ. 10: 9/10)

**Minnesota Timberwolves @ Milwaukee Bucks** — acertar las 4: **46%**, cuota justa 2.18

- Jaden McDaniels 3+ asistencias (73%; esperado 4.2; últ. 10: 6/10)
- Kyle Kuzma 1+ triples (75%; esperado 1.4; últ. 10: 9/10)
- Ryan Rollins 1+ triples (83%; esperado 2.4; últ. 10: 9/10)

**Cleveland Cavaliers @ Washington Wizards** — acertar las 4: **44%**, cuota justa 2.28

- Donovan Mitchell 4+ asistencias (75%; esperado 5.6; últ. 10: 7/10)
- Evan Mobley 1+ triples (76%; esperado 1.8; últ. 10: 7/10)
- James Harden 2+ triples (77%; esperado 2.8; últ. 10: 10/10)

**Oklahoma City Thunder @ New Orleans Pelicans** — acertar las 4: **43%**, cuota justa 2.32

- Jalen Green 1+ triples (79%; esperado 2.0; últ. 10: 7/10)
- Shai Gilgeous-Alexander 1+ triples (80%; esperado 1.7; últ. 10: 8/10)
- Kenrich Williams 1+ triples (82%; esperado 1.9; últ. 10: 9/10)
- Michael Porter Jr. 2+ triples (83%; esperado 3.6; últ. 10: 9/10)

**Golden State Warriors @ LA Clippers** — acertar las 4: **41%**, cuota justa 2.46

- Yaxel Lendeborg 3+ asistencias (73%; esperado 4.0; últ. 10: 10/10)
- Brandin Podziemski 2+ triples (74%; esperado 2.7; últ. 10: 9/10)
- Brook Lopez 1+ triples (74%; esperado 1.6; últ. 10: 7/10)

## Combinada segura del día

**Opción A, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Utah Jazz @ New York Knicks | **Mikal Bridges: más de 0.5 robos**<br>el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +16% | **74%** | 1.44 | 8/10 | 19/29 |
| Dallas Mavericks @ Sacramento Kings | **Zaccharie Risacher: menos de 1.5 robos**<br>el rival concede -1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1% | **73%** | 1.39 | 8/10 | 23/28 |
| Oklahoma City Thunder @ New Orleans Pelicans | **Yves Missi: menos de 1.5 tapones**<br>el rival concede -17% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -17% | **70%** | 1.44 | 8/10 | 14/19 |
| Cleveland Cavaliers @ Washington Wizards | **Jarrett Allen: más de 0.5 tapones**<br>el rival concede +7% de tapones por minuto a pívots (defensa débil); ajuste aplicado +7% | **70%** | 1.46 | 9/10 | 22/27 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **54%** | 1.99 |
| 3 | **38%** | 2.87 |
| 4 | **27%** | 4.17 |

**Mikal Bridges: más de 0.5 robos** (74%):

- La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 13 de 22 (59%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 34+ minutos: 1 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 14%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 38 esperados (titular, ±3)

**Zaccharie Risacher: menos de 1.5 robos** (73%):

- La pasó en 23 de 28 esta temporada (falló con 3, 2, 2, 3)
- Con 22+ minutos (hoy se esperan 26): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 16 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 4 de 5, con 1.0 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 11%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 26 esperados (titular, ±5)

**Yves Missi: menos de 1.5 tapones** (70%):

- La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 4)
- Con 15+ minutos (hoy se esperan 19): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 15+ minutos: 14 de 20, con 1.4 de media (últimos 60 partidos)
- El rival es #28 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 18.8 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
- El rival es #7 de 30 en tiros de 2 por partido (#1 = el que más; 53.7)
- El 43% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #26 de 30
- El rival no tiene a Ajay Mitchell (0.2 tapones por partido)
- Minutos: 19 esperados (titular, ±3)

**Jarrett Allen: más de 0.5 tapones** (70%):

- La pasó en 22 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 16 de 18, con 1.7 de media (últimos 60 partidos)
- El rival es #9 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 28.3 tiros de 2 del rival por partido con él en pista; taponó el 4.9%
- El rival es #9 de 30 en tiros de 2 por partido (#1 = el que más; 53.0)
- El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #20 de 30
- Minutos: 29 esperados (titular, ±3)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Utah Jazz @ New York Knicks | **Mikal Bridges: más de 0.5 robos** | **74%** | 79% | 66% | 1.7 ± 1.3 | 8/10 | 19/29 | 0, 1 | 1.44 (70%) |
| Dallas Mavericks @ Sacramento Kings | **Zaccharie Risacher: menos de 1.5 robos** | **73%** | 77% | 67% | 1.0 ± 1.0 | 8/10 | 23/28 | 1, 0, 1 | 1.39 (72%) |
| Oklahoma City Thunder @ New Orleans Pelicans | **Yves Missi: menos de 1.5 tapones** | **70%** | 74% | 65% | 1.0 ± 1.0 | 8/10 | 14/19 | 0, 4, 1, 2 | 1.44 (69%) |
| Cleveland Cavaliers @ Washington Wizards | **Jarrett Allen: más de 0.5 tapones** | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 22/27 | 3, 2, 1 | 1.46 (69%) |
| Houston Rockets @ Philadelphia 76ers | **Jaylen Brown: más de 0.5 robos** | **70%** | 75% | 63% | 1.4 ± 1.2 | 8/10 | 15/18 | 1 | 1.48 (68%) |
| Chicago Bulls @ Miami Heat | **Davion Mitchell: más de 0.5 robos** | **69%** | 69% | 68% | 1.2 ± 1.1 | 7/10 | 18/28 | 0, 1, 2, 1 | 1.41 (71%) |
| San Antonio Spurs @ Brooklyn Nets | **Trey Murphy III: más de 0.5 robos** | **68%** | 70% | 66% | 1.3 ± 1.3 | 8/10 | 16/20 | 0, 2, 1 | 1.44 (70%) |
| San Antonio Spurs @ Brooklyn Nets | **Day'Ron Sharpe: más de 0.5 tapones** | **67%** | 69% | 65% | 1.1 ± 1.1 | 8/10 | 20/28 | 1 | 1.48 (68%) |
| Golden State Warriors @ LA Clippers | **Brandin Podziemski: más de 0.5 robos** | **67%** | 68% | 65% | 1.1 ± 1.1 | 8/10 | 20/27 | 0, 0, 1, 0, 0 | 1.43 (70%) |
| Charlotte Hornets @ Orlando Magic | **Naz Reid: más de 0.5 robos** | **67%** | 69% | 63% | 1.2 ± 1.1 | 7/10 | 17/28 | 3, 0 | 1.51 (66%) |
| Cleveland Cavaliers @ Washington Wizards | **Evan Mobley: menos de 1.5 tapones** | **67%** | 69% | 63% | 1.2 ± 1.1 | 10/10 | 15/19 | 0, 0, 1 | 1.49 (67%) |
| Oklahoma City Thunder @ New Orleans Pelicans | **Jalen Green: más de 0.5 robos** | **66%** | 67% | 65% | 1.0 ± 1.0 | 9/10 | 19/28 | 0, 4, 1, 2, 1 | 1.46 (69%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.06, probabilidad de acertar todas **52%** (1 de cada 2)

- Mikal Bridges: más de 0.5 robos (74%, cuota 1.44) — Utah Jazz @ New York Knicks — 4 factores a favor, 0 en contra
  - La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
  - Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 13 de 22 (59%)
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 34+ minutos: 1 de 4, con 0.5 de media (últimos 60 partidos)
  - El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 14%
  - El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
  - El rival no tiene a Darryn Peterson (1.3 robos por partido)
  - Minutos: 38 esperados (titular, ±3)
- Yves Missi: menos de 1.5 tapones (70%, cuota 1.44) — Oklahoma City Thunder @ New Orleans Pelicans — 5 factores a favor, 0 en contra
  - La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 4)
  - Con 15+ minutos (hoy se esperan 19): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 15+ minutos: 14 de 20, con 1.4 de media (últimos 60 partidos)
  - El rival es #28 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 18.8 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
  - El rival es #7 de 30 en tiros de 2 por partido (#1 = el que más; 53.7)
  - El 43% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #26 de 30
  - El rival no tiene a Ajay Mitchell (0.2 tapones por partido)
  - Minutos: 19 esperados (titular, ±3)

**Segura, cuota 3+ (3 patas):** cuota 3.00, probabilidad de acertar todas **37%** (1 de cada 3)

- Mikal Bridges: más de 0.5 robos (74%, cuota 1.44) — Utah Jazz @ New York Knicks — 4 factores a favor, 0 en contra
  - La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
  - Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 13 de 22 (59%)
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 34+ minutos: 1 de 4, con 0.5 de media (últimos 60 partidos)
  - El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 14%
  - El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
  - El rival no tiene a Darryn Peterson (1.3 robos por partido)
  - Minutos: 38 esperados (titular, ±3)
- Yves Missi: menos de 1.5 tapones (70%, cuota 1.44) — Oklahoma City Thunder @ New Orleans Pelicans — 5 factores a favor, 0 en contra
  - La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 4)
  - Con 15+ minutos (hoy se esperan 19): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 15+ minutos: 14 de 20, con 1.4 de media (últimos 60 partidos)
  - El rival es #28 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 18.8 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
  - El rival es #7 de 30 en tiros de 2 por partido (#1 = el que más; 53.7)
  - El 43% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #26 de 30
  - El rival no tiene a Ajay Mitchell (0.2 tapones por partido)
  - Minutos: 19 esperados (titular, ±3)
- Jarrett Allen: más de 0.5 tapones (70%, cuota 1.46) — Cleveland Cavaliers @ Washington Wizards — 5 factores a favor, 1 en contra
  - La pasó en 22 de 27 esta temporada (falló con 0, 0, 0, 0)
  - Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 25+ minutos: 16 de 18, con 1.7 de media (últimos 60 partidos)
  - El rival es #9 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 28.3 tiros de 2 del rival por partido con él en pista; taponó el 4.9%
  - El rival es #9 de 30 en tiros de 2 por partido (#1 = el que más; 53.0)
  - El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #20 de 30
  - Minutos: 29 esperados (titular, ±3)

**Segura, cuota 5+ (4 patas):** cuota 5.01, probabilidad de acertar todas **23%** (1 de cada 4)

- Mikal Bridges: más de 0.5 robos (74%, cuota 1.44) — Utah Jazz @ New York Knicks — 4 factores a favor, 0 en contra
  - La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
  - Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
  - Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 13 de 22 (59%)
  - Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 34+ minutos: 1 de 4, con 0.5 de media (últimos 60 partidos)
  - El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 14%
  - El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
  - El rival no tiene a Darryn Peterson (1.3 robos por partido)
  - Minutos: 38 esperados (titular, ±3)
- Yves Missi: menos de 1.5 tapones (70%, cuota 1.44) — Oklahoma City Thunder @ New Orleans Pelicans — 5 factores a favor, 0 en contra
  - La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 4)
  - Con 15+ minutos (hoy se esperan 19): 10 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 15+ minutos: 14 de 20, con 1.4 de media (últimos 60 partidos)
  - El rival es #28 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 18.8 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
  - El rival es #7 de 30 en tiros de 2 por partido (#1 = el que más; 53.7)
  - El 43% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #26 de 30
  - El rival no tiene a Ajay Mitchell (0.2 tapones por partido)
  - Minutos: 19 esperados (titular, ±3)
- Jarrett Allen: más de 0.5 tapones (70%, cuota 1.46) — Cleveland Cavaliers @ Washington Wizards — 5 factores a favor, 1 en contra
  - La pasó en 22 de 27 esta temporada (falló con 0, 0, 0, 0)
  - Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 25+ minutos: 16 de 18, con 1.7 de media (últimos 60 partidos)
  - El rival es #9 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
  - El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
  - Oportunidades de tapón (últimos 10): 28.3 tiros de 2 del rival por partido con él en pista; taponó el 4.9%
  - El rival es #9 de 30 en tiros de 2 por partido (#1 = el que más; 53.0)
  - El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #20 de 30
  - Minutos: 29 esperados (titular, ±3)
- Grayson Allen: más de 2.5 asistencias (64%, cuota 1.67) — Charlotte Hornets @ Orlando Magic — 4 factores a favor, 3 en contra
  - La pasó en 16 de 24 esta temporada (falló con 2, 2, 1, 2)
  - Con 30+ minutos (hoy se esperan 34): 6 de 7 en sus últimos 15
  - Contra las ~10 mejores defensas en asistencias a bases/escoltas: 6 de 14 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 30+ minutos: 5 de 10, con 2.8 de media (últimos 60 partidos)
  - El rival es #27 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
  - Asistencias esperadas: 3.1 por partido si sus compañeros metieran lo normal (tiene 3.0; con él en pista metieron el 98% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.4%
  - Oportunidades: asiste el 16% de las canastas de sus compañeros con él en pista
  - El rival no tiene a Goga Bitadze (1.2 asistencias por partido)
  - Minutos: 34 esperados (titular, ±4)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Cleveland Cavaliers @ Washington Wizards | Donovan Mitchell | **más de 3.5 asistencias** | **75%** | 1.33 | 5.6 | 7/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Utah Jazz @ New York Knicks | **Mikal Bridges: más de 0.5 robos** | **74%** | 79% | 66% | 1.7 ± 1.3 | 8/10 | 19/29 | 0, 1 | 1.44 (70%) |
| Houston Rockets @ Philadelphia 76ers | **Amen Thompson: menos de 1.5 robos** | **74%** | 82% | 63% | 0.8 ± 0.9 | 8/10 | 24/28 | 1, 3, 3 | 1.47 (68%) |
| Dallas Mavericks @ Sacramento Kings | **Zaccharie Risacher: menos de 1.5 robos** | **73%** | 77% | 67% | 1.0 ± 1.0 | 8/10 | 23/28 | 1, 0, 1 | 1.39 (72%) |
| Portland Trail Blazers @ Boston Celtics | **Neemias Queta: menos de 0.5 triples** | **71%** | 70% | 74% | 0.3 ± 0.5 | 6/10 | 18/27 | 0, 0 | 1.27 (79%) |
| Indiana Pacers @ Phoenix Suns | **Dejounte Murray: menos de 1.5 triples** | **71%** | 77% | 64% | 0.9 ± 1.0 | 9/10 | 14/16 | 2 | 1.47 (68%) |
| Oklahoma City Thunder @ New Orleans Pelicans | **Yves Missi: menos de 1.5 tapones** | **70%** | 74% | 65% | 1.0 ± 1.0 | 8/10 | 14/19 | 0, 4, 1, 2 | 1.44 (69%) |
| Cleveland Cavaliers @ Washington Wizards | **Jarrett Allen: más de 0.5 tapones** | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 22/27 | 3, 2, 1 | 1.46 (69%) |
| Houston Rockets @ Philadelphia 76ers | **Jaylen Brown: más de 0.5 robos** | **70%** | 75% | 63% | 1.4 ± 1.2 | 8/10 | 15/18 | 1 | 1.48 (68%) |
| Portland Trail Blazers @ Boston Celtics | **Jayson Tatum: más de 0.5 robos** | **70%** | 73% | 65% | 1.4 ± 1.2 | 6/10 | 16/27 | - | 1.44 (70%) |
| Charlotte Hornets @ Orlando Magic | **Coby White: más de 0.5 robos+tapones** | **70%** | 71% | 67% | 1.4 ± 1.3 | 6/10 | 11/20 | 0, 0 | 1.43 (70%) |
| Houston Rockets @ Philadelphia 76ers | **Dean Wade: más de 0.5 robos** ⚠️ suplente | **69%** | 74% | 61% | 1.6 ± 1.3 | 4/10 | 10/17 | 1, 0 | 1.55 (65%) |
| Toronto Raptors @ Memphis Grizzlies | **Cam Spencer: más de 0.5 robos** | **69%** | 70% | 67% | 1.3 ± 1.1 | 8/10 | 18/31 | 2, 2 | 1.43 (70%) |
| Chicago Bulls @ Miami Heat | **Davion Mitchell: más de 0.5 robos** | **69%** | 69% | 68% | 1.2 ± 1.1 | 7/10 | 18/28 | 0, 1, 2, 1 | 1.41 (71%) |
| Golden State Warriors @ LA Clippers | **Aaron Gordon: menos de 1.5 triples** | **69%** | 77% | 65% | 0.9 ± 1.0 | 10/10 | 20/24 | 0, 0, 3 | 1.44 (69%) |
| Houston Rockets @ Philadelphia 76ers | **Anfernee Simons: menos de 3.5 reb+ast** ⚠️ suplente | **69%** | 76% | 57% | 2.3 ± 1.7 | 8/10 | 21/29 | 1, 1 | 1.64 (61%) |
| Utah Jazz @ New York Knicks | **Mikal Bridges: más de 1.5 triples** | **69%** | 75% | 59% | 3.0 ± 1.8 | 6/10 | 14/29 | 1, 0 | 1.58 (63%) |
| San Antonio Spurs @ Brooklyn Nets | **Trey Murphy III: más de 0.5 robos** | **68%** | 70% | 66% | 1.3 ± 1.3 | 8/10 | 16/20 | 0, 2, 1 | 1.44 (70%) |
| Cleveland Cavaliers @ Washington Wizards | **Anthony Davis: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 7/10 | 21/26 | 1 | 1.41 (71%) |
| Golden State Warriors @ LA Clippers | **Kobe Sanders: menos de 2.5 asistencias** | **68%** | 72% | 62% | 1.9 ± 1.7 | 10/10 | 20/27 | 0, 0, 3, 2, 1 | 1.52 (66%) |
| Charlotte Hornets @ Orlando Magic | **Jalen Suggs: menos de 18.5 puntos** | **68%** | 79% | 51% | 11.6 ± 6.6 | 5/10 | 15/20 | 12, 9 | 1.83 (55%) |
| Chicago Bulls @ Miami Heat | **Tre Jones: más de 11.5 puntos** ⚠️ suplente | **68%** | 78% | 52% | 16.6 ± 5.3 | 8/10 | 17/29 | 12, 13, 6 | 1.82 (55%) |
| Oklahoma City Thunder @ New Orleans Pelicans | **Yves Missi: menos de 14.5 pts+reb** | **67%** | 77% | 52% | 11.1 ± 4.1 | 8/10 | 14/19 | 11, 15, 8, 13 | 1.80 (56%) |
| Charlotte Hornets @ Orlando Magic | **Jalen Suggs: menos de 2.5 triples** | **67%** | 72% | 60% | 1.7 ± 1.3 | 6/10 | 15/20 | 2, 1 | 1.56 (64%) |
| San Antonio Spurs @ Brooklyn Nets | **Day'Ron Sharpe: más de 0.5 tapones** | **67%** | 69% | 65% | 1.1 ± 1.1 | 8/10 | 20/28 | 1 | 1.48 (68%) |
| Toronto Raptors @ Memphis Grizzlies | **Kris Murray: más de 0.5 robos** | **67%** | 69% | 64% | 1.1 ± 1.1 | 8/10 | 16/27 | 0, 2 | 1.44 (69%) |
| Golden State Warriors @ LA Clippers | **Brandin Podziemski: más de 0.5 robos** | **67%** | 68% | 65% | 1.1 ± 1.1 | 8/10 | 20/27 | 0, 0, 1, 0, 0 | 1.43 (70%) |
| Charlotte Hornets @ Orlando Magic | **Naz Reid: más de 0.5 robos** | **67%** | 69% | 63% | 1.2 ± 1.1 | 7/10 | 17/28 | 3, 0 | 1.51 (66%) |
| San Antonio Spurs @ Brooklyn Nets | **Tobias Harris: más de 0.5 robos** ⚠️ suplente | **67%** | 75% | 61% | 1.3 ± 1.2 | 9/10 | 4/4 | 0, 1, 1 | 1.55 (65%) |
| Cleveland Cavaliers @ Washington Wizards | **Evan Mobley: menos de 1.5 tapones** | **67%** | 69% | 63% | 1.2 ± 1.1 | 10/10 | 15/19 | 0, 0, 1 | 1.49 (67%) |
| Chicago Bulls @ Miami Heat | **Nic Claxton: menos de 2.5 asistencias** ⚠️ suplente | **67%** | 72% | 58% | 1.8 ± 1.6 | 7/10 | 15/19 | 3, 3, 1, 3, 8 | 1.61 (62%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **55%**
- 3 selecciones: **40%**
- 4 selecciones: **29%**
- 5 selecciones: **20%**
- 6 selecciones: **14%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Mikal Bridges: más de 0.5 robos (74%) — Utah Jazz @ New York Knicks

**¿Por qué 1.7 robos?** (línea 0.5; 38.3 minutos esperados)

En corto:

- La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 13 de 22 (59%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 34+ minutos: 1 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 14%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 38 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 38.3 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (29 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +16%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Landry Shamet (33 partidos): 34.6 min vs 31.2 con él; pts +7%/min, reb +8%/min, ast +19%/min.

- Robos **1.7** (por componentes 1.6 · por tasa por minuto y defensa rival 1.7): roba el 12.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.4 | 34.7 | 29.9 | 32.9 | 23.5 |
| Robos | 1.4 | 1.4 | 1.1 | 1.2 | 0.5 |
| % de las pérdidas del rival que roba | 14.3% | 14.0% | 13.1% | 13.1% | 7.7% |

#### Amen Thompson: menos de 1.5 robos (74%) — Houston Rockets @ Philadelphia 76ers

**¿Por qué 0.8 robos?** (línea 1.5; 31.9 minutos esperados)

En corto:

- La pasó en 24 de 28 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 16 de 22, con 1.0 de media (últimos 60 partidos)
- El rival es #27 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.6 balones por partido con él en pista y robó el 7%
- El rival es #29 de 30 en balones que pierde (#1 = el que más; 12.2 por partido)
- El rival no tiene a LeBron James (0.8 robos por partido), Joel Embiid (1.5 robos por partido)
- Minutos: 32 esperados (titular, ±6)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 31.9 esperados (titular, ±6.2).
- ✅ Forma: 0.2 en sus últimos 5, 0.9 esta temporada (28 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 10.3% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -12% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -12%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 3, 3 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jabari Smith Jr. (4 partidos): 37.0 min vs 36.7 con él; pts +11%/min.

- ⚠️ Alertas: minutos inestables.
- Robos **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): roba el 10.3% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 32.3 | 32.5 | 38.1 | 36.7 |
| Robos | 0.2 | 0.7 | 0.9 | 1.6 | 2.3 |
| % de las pérdidas del rival que roba | 1.9% | 7.3% | 9.3% | 15.0% | 24.1% |

#### Zaccharie Risacher: menos de 1.5 robos (73%) — Dallas Mavericks @ Sacramento Kings

**¿Por qué 1.0 robos?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 23 de 28 esta temporada (falló con 3, 2, 2, 3)
- Con 22+ minutos (hoy se esperan 26): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 16 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 4 de 5, con 1.0 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 11%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 26 esperados (titular, ±5)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 26.5 esperados (titular, ±4.9).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (28 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.4% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyrie Irving, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -1%, asistencias -1%).
- ⚠️ Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): roba el 11.4% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.6 | 25.4 | 24.4 | 21.8 | 20.0 |
| Robos | 0.6 | 1.0 | 1.0 | 0.9 | 0.7 |
| % de las pérdidas del rival que roba | 6.8% | 10.9% | 12.1% | 12.6% | 12.5% |

#### Neemias Queta: menos de 0.5 triples (71%) — Portland Trail Blazers @ Boston Celtics

**¿Por qué 0.3 triples?** (línea 0.5; 22.6 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
- Con 19+ minutos (hoy se esperan 23): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 19+ minutos: 18 de 21, con 0.1 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +21% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 46% de acierto); el rival es #21 de 30 en acierto que deja ahí (37%, liga 38%)
- Cómo tira (últimos 15): corte 30% (77% de acierto), penetración 19% (64% de acierto), palmeo 16% (58% de acierto); en corte el rival es #30 de 30 en lo que deja (#1 = el que más; 1.46 puntos por tiro frente a 1.54 de media)
- Oportunidades: 0.6 triples intentados esperados al 41%
- El rival no tiene a Ja Morant (1.8 triples por partido)
- Minutos: 23 esperados (titular, ±6)

Razonamiento (1 factores a favor, 4 en contra):

- ❌ Minutos: 22.6 esperados (titular, ±6.3).
- ❌ Forma: 0.6 en sus últimos 5, 0.3 esta temporada (27 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.6 triples intentados (su ritmo 0.9 por 36'; el rival concede -6% de triples en su reparto) × 41% esperado.
- ❌ Defensa: el rival concede +21% de triples por minuto a pívots (defensa débil); ajuste aplicado +9%; en su zona principal (esquina3) el rival concede 37% (liga 38%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Ja Morant (titular); +1.7% en esta estadística.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 10.5): los suplentes suelen jugar +2% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.3): 0.6 triples intentados (su ritmo 0.9 por 36'; el rival concede -6% de triples en su reparto) × 41% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.2 | 23.4 | 23.4 | 25.1 | 25.5 |
| Triples anotados | 0.6 | 0.4 | 0.3 | 0.0 | 0.0 |
| Triples intentados | 1.0 | 0.7 | 0.5 | 0.1 | 0.0 |
| % triples | 60.0% | 57.1% | 64.3% | 12.5% | - |

#### Dejounte Murray: menos de 1.5 triples (71%) — Indiana Pacers @ Phoenix Suns

**¿Por qué 0.9 triples?** (línea 1.5; 26.4 minutos esperados)

En corto:

- La pasó en 14 de 16 esta temporada (falló con 2, 2)
- Con 22+ minutos (hoy se esperan 26): 11 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 6 de 8, con 0.8 de media (últimos 60 partidos)
- El rival es #20 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (22% de sus tiros, 30% de acierto); el rival es #25 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 40% (54% de acierto), creado 34% (31% de acierto), recibe y tira 18% (31% de acierto); en penetración el rival es #11 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 31%
- Su equipo no tiene a Dillon Brooks: más tiros y balón para él
- Minutos: 26 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 26.4 esperados (titular, ±5.2).
- ✅ Forma: 0.8 en sus últimos 5, 0.8 esta temporada (16 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.7 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Dillon Brooks, la estrella de su equipo (2 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -2%, asistencias +5%).
- ⚠️ Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Dillon Brooks: más tiros para él.
- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): 3.3 triples intentados (su ritmo 4.7 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 24.5 | 28.4 | 27.9 | 34.0 |
| Triples anotados | 0.8 | 0.8 | 0.8 | 1.4 | 2.0 |
| Triples intentados | 4.0 | 2.9 | 3.1 | 4.4 | 5.0 |
| % triples | 20.0% | 27.6% | 26.5% | 30.6% | 40.0% |

#### Yves Missi: menos de 1.5 tapones (70%) — Oklahoma City Thunder @ New Orleans Pelicans

**¿Por qué 1.0 tapones?** (línea 1.5; 19.3 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 4)
- Con 15+ minutos (hoy se esperan 19): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 15+ minutos: 14 de 20, con 1.4 de media (últimos 60 partidos)
- El rival es #28 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 18.8 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
- El rival es #7 de 30 en tiros de 2 por partido (#1 = el que más; 53.7)
- El 43% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #26 de 30
- El rival no tiene a Ajay Mitchell (0.2 tapones por partido)
- Minutos: 19 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 19.3 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 5.7% de los tiros de 2 del rival en pista × 52.3 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -17% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -17%.
- ✅ Altura: mide 6'11", 2.4 pulgadas menos que los pívots del rival (-1.8% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 4, 1, 2 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Zion Williamson, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -6%, asistencias +6%).
- ⚠️ sin Zion Williamson (12 partidos): 17.5 min vs 20.2 con él.

- Tapones **1.0** (por componentes 1.2 · por tasa por minuto y defensa rival 0.9): tapona el 5.7% de los tiros de 2 del rival en pista × 52.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.6 | 17.9 | 20.6 | 19.6 | 22.0 |
| Tapones | 1.0 | 0.9 | 1.2 | 1.6 | 1.8 |
| % de los tiros de 2 del rival que tapona | 4.6% | 4.8% | 5.6% | 7.8% | 9.3% |

#### Jarrett Allen: más de 0.5 tapones (70%) — Cleveland Cavaliers @ Washington Wizards

**¿Por qué 1.4 tapones?** (línea 0.5; 29.0 minutos esperados)

En corto:

- La pasó en 22 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 16 de 18, con 1.7 de media (últimos 60 partidos)
- El rival es #9 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 28.3 tiros de 2 del rival por partido con él en pista; taponó el 4.9%
- El rival es #9 de 30 en tiros de 2 por partido (#1 = el que más; 53.0)
- El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #20 de 30
- Minutos: 29 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 29.0 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (27 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.2% de los tiros de 2 del rival en pista × 52.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +7% de tapones por minuto a pívots (defensa débil); ajuste aplicado +7%.
- ❌ Altura: mide 6'9", 3.0 pulgadas menos que los pívots del rival (-2.2% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): tapona el 4.2% de los tiros de 2 del rival en pista × 52.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.4 | 29.1 | 28.1 | 27.4 | 27.7 |
| Tapones | 1.4 | 1.4 | 1.3 | 1.1 | 2.0 |
| % de los tiros de 2 del rival que tapona | 4.8% | 4.9% | 4.3% | 3.6% | 6.3% |

#### Jaylen Brown: más de 0.5 robos (70%) — Houston Rockets @ Philadelphia 76ers

**¿Por qué 1.4 robos?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 15 de 18 esta temporada (falló con 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 8 de 11, con 1.0 de media (últimos 60 partidos)
- El rival es #14 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 14%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- El rival no tiene a Jabari Smith Jr. (0.5 robos por partido)
- Minutos: 30 esperados (titular, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±5.7).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (18 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.8% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin LeBron James (4 partidos): 35.5 min vs 31.9 con él.
- ⚠️ sin Joel Embiid, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias -0%).
- ⚠️ sin Joel Embiid (6 partidos): 31.3 min vs 33.4 con él.

- Robos **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): roba el 11.8% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 29.9 | 32.7 | 33.6 | 22.0 |
| Robos | 0.8 | 1.1 | 1.2 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 8.9% | 13.6% | 11.3% | 12.9% | 12.5% |

#### Jayson Tatum: más de 0.5 robos (70%) — Portland Trail Blazers @ Boston Celtics

**¿Por qué 1.4 robos?** (línea 0.5; 35.6 minutos esperados)

En corto:

- La pasó en 16 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 8 de 11, con 1.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +22% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.4 balones por partido con él en pista y robó el 10%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.9 por partido)
- El rival no tiene a Ja Morant (1.0 robos por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.6 esperados (titular, ±3.6).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (27 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 15.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +22% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +22%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.5): roba el 10.4% de las pérdidas del rival en pista × 15.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.0 | 36.1 | 35.2 | 33.6 | - |
| Robos | 1.2 | 1.1 | 1.0 | 1.3 | - |
| % de las pérdidas del rival que roba | 10.2% | 9.6% | 8.8% | 19.3% | - |

#### Coby White: más de 0.5 robos+tapones (70%) — Charlotte Hornets @ Orlando Magic

**¿Por qué 1.4 robos+tapones?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 11 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 20 (últimos 40 partidos)
- El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 12%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- El rival no tiene a Goga Bitadze (2.0 robos+tapones por partido)
- Minutos: 30 esperados (titular, ±4)

Razonamiento (2 factores a favor, 2 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±3.8).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (20 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.8% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 1.0% de los tiros de 2 del rival en pista × 49.5 tiros de 2 esperados del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Moussa Diabate (4 partidos): 20.2 min vs 22.8 con él; ast +16%/min.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 10.8% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- Tapones **0.4** (por componentes 0.3 · por tasa por minuto y defensa rival 0.4): tapona el 1.0% de los tiros de 2 del rival en pista × 49.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.4 | 30.8 | 26.1 | 24.8 | 20.0 |
| Robos | 1.0 | 1.0 | 0.8 | 0.5 | 0.0 |
| % de las pérdidas del rival que roba | 12.8% | 12.5% | 10.7% | 8.5% | 0.0% |
| Tapones | 0.2 | 0.2 | 0.3 | 0.1 | 0.0 |
| % de los tiros de 2 del rival que tapona | 0.7% | 0.6% | 1.2% | 0.4% | 0.0% |


## Detroit Pistons @ Atlanta Hawks

Diferencia esperada: Atlanta Hawks por 2.5.

Parte de lesiones: CJ McCollum (Out); Taurean Prince (Out); Aaron Wiggins (Out); Cade Cunningham (Out); Jalen Duren (Out); Jalen Johnson (Out); Mouhamed Gueye (Out); Asa Newell (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| ATL | Dyson Daniels | 11.3 | 9.6 | -4% | 7.2 | +2.2" |
| ATL | Nickeil Alexander-Walker | 22.8 | 20.3 | -4% | 3.8 | +0.2" |
| ATL | Kingston Flemings | 11.9 | 10.5 | -4% | 3.6 | -1.8" |
| DET | Daniss Jenkins | 15.3 | 18.7 | -1% | 3.5 | -0.8" |
| ATL | Onyeka Okongwu | 14.3 | 16.0 | -2% | 8.3 | +1.5" |
| DET | Duncan Robinson | 14.8 | 13.6 | +1% | 3.0 | -1.2" |
| DET | Isaiah Joe | 15.6 | 14.2 | -1% | 3.0 | -0.8" |
| DET | Ausar Thompson | 10.9 | 12.6 | -1% | 7.5 | +2.2" |
| ATL | Luguentz Dort | 10.9 | 11.0 | -5% | 3.4 | -0.8" |
| DET | John Collins | 14.8 | 16.1 | +1% | 6.3 | +0.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Ausar Thompson: más de 0.5 tapones** | **66%** | 69% | 61% | 1.4 ± 1.4 | 7/10 | 18/28 | 2, 1, 2, 1, 3 | 1.56 (64%) |
| **Onyeka Okongwu: más de 0.5 tapones** | **64%** | 65% | 62% | 1.1 ± 1.1 | 6/10 | 18/28 | 1, 0, 4, 3, 2 | 1.55 (65%) |
| **Daniss Jenkins: más de 0.5 robos** | **63%** | 63% | 64% | 1.0 ± 1.0 | 6/10 | 17/29 | 1, 1, 0, 0, 2 | 1.49 (67%) |
| **Nickeil Alexander-Walker: más de 0.5 robos** | **63%** | 62% | 66% | 1.1 ± 1.1 | 4/10 | 17/28 | 0, 0, 0, 2, 0 | 1.45 (69%) |
| **Corey Kispert: menos de 2.5 triples** ⚠️ suplente | **63%** | 65% | 59% | 2.1 ± 1.5 | 9/10 | 16/21 | 4, 1, 2 | 1.58 (63%) |
| **Luguentz Dort: menos de 1.5 robos** | **63%** | 60% | 66% | 1.3 ± 1.2 | 5/10 | 18/26 | 3, 0, 2 | 1.42 (70%) |
| **Duncan Robinson: más de 0.5 robos** | **62%** | 60% | 66% | 1.0 ± 1.1 | 6/10 | 14/22 | 0, 0, 1 | 1.44 (70%) |
| **Ausar Thompson: menos de 12.5 puntos** | **62%** | 68% | 52% | 10.9 ± 3.5 | 8/10 | 21/28 | 18, 18, 12, 8, 6 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Ausar Thompson (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **29.7** (± 3.0); 109 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -2%, triples -15%, asistencias +1%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Ausar Thompson: más de 0.5 tapones** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra bases/escoltas en tapones: +14% respecto a la media; ajuste por su historial contra defensas similares: +14%.

**¿Por qué 1.4 tapones?** (línea 0.5; 29.7 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en tapones a bases/escoltas: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 15 de 16, con 2.3 de media (últimos 60 partidos)
- El rival es #3 de 30 en tapones que concede a bases/escoltas por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de tapón (últimos 10): 32.4 tiros de 2 del rival por partido con él en pista; taponó el 4.0%
- El rival es #16 de 30 en tiros de 2 por partido (#1 = el que más; 51.2)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #15 de 30
- Minutos: 30 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 29.7 esperados (titular, ±3.0).
- ❌ Forma: 0.4 en sus últimos 5, 1.1 esta temporada (28 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.6% de los tiros de 2 del rival en pista × 49.0 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +14% de tapones por minuto a bases/escoltas (defensa débil); ajuste aplicado +14%.
- ✅ Altura: mide 6'7", 2.2 pulgadas más que los bases/escoltas del rival (+1.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 2, 1, 3 (5 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -2%, triples -15%, asistencias +1%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Tapones **1.4** (por componentes 1.1 · por tasa por minuto y defensa rival 1.5): tapona el 3.6% de los tiros de 2 del rival en pista × 49.0 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.4 | 30.8 | 30.0 | 26.6 | 30.0 |
| Tapones | 0.4 | 1.3 | 1.1 | 1.1 | 1.8 |
| % de los tiros de 2 del rival que tapona | 1.2% | 4.0% | 3.7% | 4.2% | 5.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media -0%, vs defensa débil +1%; rebotes: vs defensa fuerte -4%, vs defensa media +0%, vs defensa débil +4%; asistencias: vs defensa fuerte +4%, vs defensa media -0%, vs defensa débil -4%; triples: vs defensa fuerte -23%, vs defensa media +83%, vs defensa débil -43%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 57% | 67% | 67% | 67% |
| pintura | 33% | 39% | 45% | 44% |
| media distancia | 6% | 30% | 41% | 42% |
| triple de esquina | 3% | 28% | 38% | 37% |
| triple frontal | 1% | 34% | 35% | 35% |

#### Onyeka Okongwu (aleros/ala-pívots) vs Detroit Pistons

- Minutos esperados: **30.3** (± 4.3); 104 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Aaron Wiggins: muestra insuficiente (2 partidos sin él)
- sin Jalen Johnson, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -10%, asistencias +18%)
- Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Onyeka Okongwu: más de 0.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra aleros/ala-pívots en tapones: +14% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 tapones?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 7 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 8 de 11, con 1.2 de media (últimos 60 partidos)
- El rival es #3 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 31.0 tiros de 2 del rival por partido con él en pista; taponó el 3.5%
- El rival es #6 de 30 en tiros de 2 por partido (#1 = el que más; 54.1)
- El 52% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #2 de 30
- El rival no tiene a Jalen Duren (1.1 tapones por partido)
- Minutos: 30 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±4.3).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (28 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.0% de los tiros de 2 del rival en pista × 54.9 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +14% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ✅ Altura: mide 6'10", 1.5 pulgadas más que los aleros/ala-pívots del rival (+1.2% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 4, 3, 2 (4 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Aaron Wiggins: muestra insuficiente (2 partidos sin él).
- ⚠️ sin Jalen Johnson, la estrella de su equipo (14 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -10%, asistencias +18%).
- ⚠️ Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): tapona el 3.0% de los tiros de 2 del rival en pista × 54.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 30.1 | 30.7 | 31.2 | 30.2 |
| Tapones | 1.2 | 1.1 | 1.0 | 1.0 | 2.0 |
| % de los tiros de 2 del rival que tapona | 3.9% | 3.5% | 3.1% | 3.1% | 5.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -7%, vs defensa débil +7%; rebotes: vs defensa fuerte -5%, vs defensa media -0%, vs defensa débil +9%; asistencias: vs defensa fuerte -13%, vs defensa media +14%, vs defensa débil +4%; triples: vs defensa fuerte -1%, vs defensa media -26%, vs defensa débil +18%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 36% | 35% | 32% |
| pintura | 25% | 48% | 45% | 44% |
| bajo el aro | 25% | 72% | 67% | 66% |
| triple de esquina | 10% | 36% | 38% | 39% |
| media distancia | 1% | 41% | 41% | 40% |

#### Daniss Jenkins (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **32.7** (± 3.0); 110 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -7%, asistencias +12%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Daniss Jenkins: más de 0.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra bases/escoltas en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 robos?** (línea 0.5; 32.7 minutos esperados)

En corto:

- La pasó en 17 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 7 de 12, con 0.9 de media (últimos 60 partidos)
- El rival es #16 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.5 balones por partido con él en pista y robó el 7%
- El rival es #19 de 30 en balones que pierde (#1 = el que más; 13.8 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 32.7 esperados (titular, ±3.0).
- ❌ Forma: 0.4 en sus últimos 5, 0.9 esta temporada (29 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 9.2% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0, 0, 2 (3 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -7%, asistencias +12%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 9.2% de las pérdidas del rival en pista × 15.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 33.5 | 31.7 | 20.6 | 30.6 |
| Robos | 0.4 | 0.7 | 0.9 | 0.8 | 0.8 |
| % de las pérdidas del rival que roba | 4.4% | 6.7% | 8.9% | 11.0% | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +7%, vs defensa débil +6%; rebotes: vs defensa fuerte -5%, vs defensa media -7%, vs defensa débil +12%; asistencias: vs defensa fuerte -13%, vs defensa media +8%, vs defensa débil +5%; triples: vs defensa fuerte +0%, vs defensa media -15%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 37% | 35% | 35% |
| pintura | 24% | 36% | 45% | 44% |
| bajo el aro | 18% | 58% | 67% | 67% |
| media distancia | 15% | 46% | 41% | 42% |
| triple de esquina | 14% | 42% | 38% | 37% |

#### Nickeil Alexander-Walker (bases/escoltas) vs Detroit Pistons

- Minutos esperados: **33.2** (± 3.0); 108 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Aaron Wiggins: muestra insuficiente (2 partidos sin él)
- sin Jalen Johnson, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +11%, triples +16%, asistencias +7%)
- Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Nickeil Alexander-Walker: más de 0.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra bases/escoltas en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.2 minutos esperados)

En corto:

- La pasó en 17 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 11 de 13, con 1.8 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 8.3 balones por partido con él en pista y robó el 7%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- El rival no tiene a Jalen Duren (0.8 robos por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (2 factores a favor, 2 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (28 partidos), 1.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.0% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 0, 2, 0 (1 de 5 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Aaron Wiggins: muestra insuficiente (2 partidos sin él).
- ⚠️ sin Jalen Johnson, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +11%, triples +16%, asistencias +7%).
- ⚠️ Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 10.0% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 32.3 | 31.9 | 33.7 | 34.2 |
| Robos | 1.0 | 0.6 | 1.1 | 1.2 | 0.4 |
| % de las pérdidas del rival que roba | 11.1% | 7.2% | 9.5% | 11.9% | 3.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -5%, vs defensa débil +0%; rebotes: vs defensa fuerte -0%, vs defensa media +5%, vs defensa débil -4%; asistencias: vs defensa fuerte -1%, vs defensa media +7%, vs defensa débil -3%; triples: vs defensa fuerte +11%, vs defensa media -5%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 36% | 35% | 32% |
| bajo el aro | 23% | 60% | 67% | 66% |
| triple de esquina | 16% | 41% | 38% | 39% |
| pintura | 14% | 42% | 45% | 44% |
| media distancia | 9% | 40% | 41% | 40% |

#### Corey Kispert (aleros/ala-pívots) vs Detroit Pistons

- Minutos esperados: **22.5** (± 4.8); 80 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Aaron Wiggins: muestra insuficiente (2 partidos sin él)
- sin Jalen Johnson, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples +7%, asistencias +5%)
- Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Corey Kispert: menos de 2.5 triples** (63%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Detroit Pistons contra aleros/ala-pívots en triples: -4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.1 triples?** (línea 2.5; 22.5 minutos esperados)

En corto:

- La pasó en 16 de 21 esta temporada (falló con 4, 4, 3, 4)
- Con 19+ minutos (hoy se esperan 23): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 7 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 19+ minutos: 5 de 6, con 1.8 de media (últimos 60 partidos)
- El rival es #21 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (51% de sus tiros, 34% de acierto); el rival es #30 de 30 en acierto que deja ahí (32%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 49% (29% de acierto), penetración 21% (62% de acierto), creado 18% (43% de acierto); en recibe y tira el rival es #25 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.07 de media)
- Oportunidades: 6.1 triples intentados esperados al 34%
- El rival no tiene a Jalen Duren (0.2 triples por partido)
- Su equipo no tiene a Jalen Johnson: más tiros y balón para él
- Minutos: 23 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 22.5 esperados (suplente, ±4.8).
- ✅ Forma: 1.6 en sus últimos 5, 1.8 esta temporada (21 partidos), 1.4 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 6.1 triples intentados (su ritmo 9.5 por 36'; el rival concede +0% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede -3% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -4%; en su zona principal (triple) el rival concede 32% (liga 35%).
- ✅ Altura: mide 6'6", 2.5 pulgadas menos que los aleros/ala-pívots del rival (-0.9% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 1, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ❌ Bajas del rival: sin Jalen Duren (titular); +1.7% en esta estadística.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Aaron Wiggins: muestra insuficiente (2 partidos sin él).
- ⚠️ sin Jalen Johnson, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, triples +7%, asistencias +5%).
- ⚠️ Jalen Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Jalen Johnson: más tiros para él.
- Triples **2.1** (por componentes 2.1 · por tasa por minuto y defensa rival 2.2): 6.1 triples intentados (su ritmo 9.5 por 36'; el rival concede +0% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.2 | 20.7 | 16.4 | 17.8 | 18.0 |
| Triples anotados | 1.6 | 1.7 | 1.8 | 1.4 | 2.3 |
| Triples intentados | 6.6 | 5.8 | 4.9 | 3.9 | 5.3 |
| % triples | 24.2% | 29.3% | 36.3% | 35.5% | 43.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media -2%, vs defensa débil +18%; rebotes: vs defensa fuerte -15%, vs defensa media +31%, vs defensa débil -14%; asistencias: vs defensa fuerte -7%, vs defensa media -6%, vs defensa débil +12%; triples: vs defensa fuerte +7%, vs defensa media -4%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 51% | 34% | 35% | 32% |
| bajo el aro | 24% | 68% | 67% | 66% |
| pintura | 13% | 51% | 45% | 44% |
| triple de esquina | 11% | 42% | 38% | 39% |
| media distancia | 1% | 39% | 41% | 40% |

## Charlotte Hornets @ Orlando Magic

Diferencia esperada: Orlando Magic por 3.5.

Parte de lesiones: Goga Bitadze (Out); Paolo Banchero (Out); Moussa Diabate (Out); Franz Wagner (Out); Kon Knueppel (Out); Noah Penda (Out); Jase Richardson (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| CHA | Naz Reid | 19.7 | 14.9 | -3% | 8.8 | -1.1" |
| CHA | Grayson Allen | 16.9 | 14.0 | -1% | 3.4 | -2.3" |
| ORL | Desmond Bane | 20.7 | 21.2 | -2% | 3.4 | +3.2" |
| ORL | Tristan da Silva | 13.7 | 13.2 | +1% | 3.5 | -0.3" |
| CHA | Brandon Miller | 18.9 | 17.5 | -0% | 4.5 | -1.6" |
| ORL | Anthony Black | 15.2 | 9.8 | -2% | 3.7 | +4.2" |
| CHA | Coby White | 21.2 | 24.1 | -1% | 3.2 | -1.3" |
| ORL | Wendell Carter Jr. | 11.9 | 11.2 | -4% | 6.5 | -0.4" |
| ORL | Jalen Suggs | 11.6 | 17.8 | -2% | 3.8 | +2.2" |
| CHA | Ryan Kalkbrenner | 6.6 | 5.6 | -3% | 7.6 | +2.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Coby White: más de 0.5 robos+tapones** | **70%** | 71% | 67% | 1.4 ± 1.3 | 6/10 | 11/20 | 0, 0 | 1.43 (70%) |
| **Jalen Suggs: menos de 18.5 puntos** | **68%** | 79% | 51% | 11.6 ± 6.6 | 5/10 | 15/20 | 12, 9 | 1.83 (55%) |
| **Jalen Suggs: menos de 2.5 triples** | **67%** | 72% | 60% | 1.7 ± 1.3 | 6/10 | 15/20 | 2, 1 | 1.56 (64%) |
| **Naz Reid: más de 0.5 robos** | **67%** | 69% | 63% | 1.2 ± 1.1 | 7/10 | 17/28 | 3, 0 | 1.51 (66%) |
| **Desmond Bane: más de 0.5 robos** | **65%** | 66% | 64% | 1.1 ± 1.1 | 6/10 | 18/27 | 3, 1, 0, 0, 0 | 1.49 (67%) |
| **Grayson Allen: más de 0.5 robos** | **65%** | 65% | 65% | 1.3 ± 1.5 | 6/10 | 14/24 | 0, 1 | 1.47 (68%) |
| **Brandon Miller: más de 2.5 asistencias** | **65%** | 69% | 59% | 3.7 ± 2.1 | 8/10 | 17/26 | 1, 8, 4, 0 | 1.59 (63%) |
| **Grayson Allen: más de 2.5 asistencias** | **64%** | 70% | 56% | 3.8 ± 2.0 | 7/10 | 16/24 | 1, 2 | 1.67 (60%) |

### Fichas de los jugadores destacados

#### Coby White (bases/escoltas) vs Orlando Magic

- Minutos esperados: **30.3** (± 3.8); 72 partidos en la base.
- sin Moussa Diabate (4 partidos): 20.2 min vs 22.8 con él; ast +16%/min
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Coby White: más de 0.5 robos+tapones** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra bases/escoltas en robos+tapones: +1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.4 robos+tapones?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 11 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 20 (últimos 40 partidos)
- El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.0 balones por partido con él en pista y robó el 12%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- El rival no tiene a Goga Bitadze (2.0 robos+tapones por partido)
- Minutos: 30 esperados (titular, ±4)

Razonamiento (2 factores a favor, 2 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±3.8).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (20 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.8% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 1.0% de los tiros de 2 del rival en pista × 49.5 tiros de 2 esperados del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Moussa Diabate (4 partidos): 20.2 min vs 22.8 con él; ast +16%/min.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 10.8% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- Tapones **0.4** (por componentes 0.3 · por tasa por minuto y defensa rival 0.4): tapona el 1.0% de los tiros de 2 del rival en pista × 49.5 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.4 | 30.8 | 26.1 | 24.8 | 20.0 |
| Robos | 1.0 | 1.0 | 0.8 | 0.5 | 0.0 |
| % de las pérdidas del rival que roba | 12.8% | 12.5% | 10.7% | 8.5% | 0.0% |
| Tapones | 0.2 | 0.2 | 0.3 | 0.1 | 0.0 |
| % de los tiros de 2 del rival que tapona | 0.7% | 0.6% | 1.2% | 0.4% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +0%, vs defensa débil +1%; rebotes: vs defensa fuerte -19%, vs defensa media +21%, vs defensa débil +9%; asistencias: vs defensa fuerte -11%, vs defensa media +2%, vs defensa débil +9%; triples: vs defensa fuerte -1%, vs defensa media -2%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 36% | 35% | 34% |
| bajo el aro | 24% | 63% | 67% | 68% |
| pintura | 17% | 43% | 45% | 44% |
| media distancia | 9% | 34% | 41% | 42% |
| triple de esquina | 5% | 39% | 38% | 39% |

#### Jalen Suggs (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **28.7** (± 4.4); 83 partidos en la base.
- sin Goga Bitadze (15 partidos): 28.7 min vs 28.8 con él; pts -10%/min, reb -10%/min, ast +11%/min
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -2%, triples +1%, asistencias -2%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -6%, asistencias -0%)
- Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jalen Suggs: menos de 18.5 puntos** (68%). Con 80% de probabilidad: más de 5.5 / menos de 17.5.
- Defensa de Charlotte Hornets contra bases/escoltas en puntos: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 11.6 puntos?** (línea 18.5; 28.7 minutos esperados)

En corto:

- La pasó en 15 de 20 esta temporada (falló con 22, 21, 45, 26)
- Con 25+ minutos (hoy se esperan 29): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 15 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 19 de 24, con 12.8 de media (últimos 60 partidos)
- El rival es #27 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 33% de acierto); el rival es #3 de 30 en acierto que deja ahí (36%, liga 35%)
- El rival es #23 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; -7% frente a la media)
- Puntería: en sus últimos 10 metió el 104% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): penetración 32% (53% de acierto), creado 31% (34% de acierto), recibe y tira 31% (36% de acierto); en penetración el rival es #15 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.07 de media)
- Oportunidades: 9.6 tiros de campo y 2.2 libres esperados (1.01 puntos por tiro)
- Transición: el rival concede 12.7 puntos por partido al contraataque (#20 de 30, #1 = el que más); él anota 2.4 así por partido (ajuste aplicado -1.3%)
- El rival no tiene a Moussa Diabate (9.7 puntos por partido)
- Su equipo no tiene a Paolo Banchero, Franz Wagner: más tiros y balón para él
- Minutos: 29 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 28.7 esperados (titular, ±4.4).
- ❌ Forma: 25.0 en sus últimos 5, 13.3 esta temporada (20 partidos), 13.6 la temporada pasada (línea 18.5).
- ➖ Cómo produce puntos: 9.6 tiros de campo (su ritmo 14.7 por 36'; el rival concede -3% de tiros) × 1.01 puntos por tiro [triple frontal 41% de sus tiros al 33% (rival concede 36%, liga 35%); pintura 20% de sus tiros al 41% (rival concede 44%, liga 45%); bajo el aro 18% de sus tiros al 68% (rival concede 68%, liga 67%); triple de esquina 12% de sus tiros al 33% (rival concede 38%, liga 38%)] + 2.2 tiros libres × 80%.
- ➖ Defensa: el rival concede -4% de puntos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Altura: mide 6'5", 2.2 pulgadas más que los bases/escoltas del rival (+0.4% en esta estadística).
- ✅ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 12, 9 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ❌ Bajas del rival: sin Moussa Diabate (titular); +1.7% en esta estadística.
- ⚠️ sin Goga Bitadze (15 partidos): 28.7 min vs 28.8 con él; pts -10%/min, reb -10%/min, ast +11%/min.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -2%, triples +1%, asistencias -2%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, triples -6%, asistencias -0%).
- ⚠️ Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: muy lejos de la casa, sin Paolo Banchero: más tiros para él.
- Puntos **11.6** (por componentes 11.5 · por tasa por minuto y defensa rival 11.6): 9.6 tiros de campo (su ritmo 14.7 por 36'; el rival concede -3% de tiros) × 1.01 puntos por tiro [triple frontal 41% de sus tiros al 33% (rival concede 36%, liga 35%); pintura 20% de sus tiros al 41% (rival concede 44%, liga 45%); bajo el aro 18% de sus tiros al 68% (rival concede 68%, liga 67%); triple de esquina 12% de sus tiros al 33% (rival concede 38%, liga 38%)] + 2.2 tiros libres × 80%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 28.1 | 28.6 | 28.9 | 22.0 |
| Puntos | 25.0 | 17.8 | 13.3 | 13.4 | 10.5 |
| Tiros de campo intentados | 17.0 | 13.3 | 11.3 | 11.7 | 10.0 |
| % tiros de campo | 49.4% | 45.9% | 41.2% | 40.9% | 45.0% |
| Triples intentados | 6.6 | 6.4 | 5.3 | 6.6 | 5.0 |
| % triples | 33.3% | 34.4% | 32.7% | 31.8% | 30.0% |
| Tiros libres intentados | 7.2 | 4.2 | 3.0 | 2.0 | 0.0 |
| % tiros libres | 83.3% | 81.0% | 78.0% | 86.7% | - |
| Jugadas que usa por 36 min | 28.8 | 24.0 | 19.8 | 18.9 | 20.5 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -4%, vs defensa débil +6%; rebotes: vs defensa fuerte -7%, vs defensa media +10%, vs defensa débil +3%; asistencias: vs defensa fuerte -17%, vs defensa media +12%, vs defensa débil +12%; triples: vs defensa fuerte -14%, vs defensa media +9%, vs defensa débil +15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 33% | 35% | 36% |
| pintura | 20% | 41% | 45% | 44% |
| bajo el aro | 18% | 68% | 67% | 68% |
| triple de esquina | 12% | 33% | 38% | 38% |
| media distancia | 9% | 40% | 41% | 37% |

#### Naz Reid (pívots) vs Orlando Magic

- Minutos esperados: **36.3** (± 3.9); 112 partidos en la base.
- sin Moussa Diabate (3 partidos): 32.0 min vs 33.3 con él; pts +11%/min
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Naz Reid: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra pívots en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 robos?** (línea 0.5; 36.3 minutos esperados)

En corto:

- La pasó en 17 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a pívots: 9 de 21 (últimos 40 partidos)
- El rival es #13 de 30 en robos que concede a pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.9 balones por partido con él en pista y robó el 11%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- El rival no tiene a Goga Bitadze (0.2 robos por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 36.3 esperados (titular, ±3.9).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (28 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a pívots (defensa media); ajuste aplicado +1%.
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 0 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Moussa Diabate (3 partidos): 32.0 min vs 33.3 con él; pts +11%/min.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 10.7% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.2 | 35.0 | 33.1 | 26.3 | 25.0 |
| Robos | 1.0 | 1.0 | 0.9 | 0.9 | 1.5 |
| % de las pérdidas del rival que roba | 11.6% | 11.2% | 10.8% | 11.1% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -2%, vs defensa débil +10%; rebotes: vs defensa fuerte -4%, vs defensa media +1%, vs defensa débil +3%; asistencias: vs defensa fuerte -12%, vs defensa media -0%, vs defensa débil +11%; triples: vs defensa fuerte +2%, vs defensa media -7%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 33% | 35% | 34% |
| pintura | 25% | 40% | 45% | 44% |
| bajo el aro | 21% | 65% | 67% | 68% |
| triple de esquina | 13% | 40% | 38% | 39% |
| media distancia | 7% | 36% | 41% | 42% |

#### Desmond Bane (bases/escoltas) vs Charlotte Hornets

- Minutos esperados: **32.9** (± 3.8); 114 partidos en la base.
- sin Goga Bitadze (22 partidos): 34.5 min vs 33.9 con él; pts +13%/min, reb -10%/min, ast -7%/min
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias +1%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +0%, triples -15%, asistencias +5%)
- Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Desmond Bane: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra bases/escoltas en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.1 robos?** (línea 0.5; 32.9 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 10 de 14, con 1.6 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 10%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- El rival no tiene a Moussa Diabate (0.9 robos por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 32.9 esperados (titular, ±3.8).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (27 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.5% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 3, 1, 0, 0, 0 (2 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Goga Bitadze (22 partidos): 34.5 min vs 33.9 con él; pts +13%/min, reb -10%/min, ast -7%/min.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -1%, asistencias +1%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Franz Wagner, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +0%, triples -15%, asistencias +5%).
- ⚠️ Franz Wagner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 11.5% de las pérdidas del rival en pista × 15.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.6 | 33.3 | 34.0 | 34.0 | 30.8 |
| Robos | 1.0 | 0.9 | 1.0 | 1.2 | 0.8 |
| % de las pérdidas del rival que roba | 12.5% | 9.7% | 10.7% | 11.7% | 8.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -0%, vs defensa débil +11%; rebotes: vs defensa fuerte +14%, vs defensa media -11%, vs defensa débil -10%; asistencias: vs defensa fuerte -5%, vs defensa media +6%, vs defensa débil +1%; triples: vs defensa fuerte -12%, vs defensa media +1%, vs defensa débil +19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 41% | 35% | 36% |
| bajo el aro | 21% | 61% | 67% | 68% |
| pintura | 20% | 43% | 45% | 44% |
| media distancia | 11% | 43% | 41% | 37% |
| triple de esquina | 10% | 47% | 38% | 38% |

#### Grayson Allen (bases/escoltas) vs Orlando Magic

- Minutos esperados: **33.5** (± 4.4); 73 partidos en la base.
- sin Moussa Diabate (3 partidos): 27.3 min vs 29.2 con él; reb -7%/min, ast +8%/min
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Grayson Allen: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra bases/escoltas en robos: -1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.3 robos?** (línea 0.5; 33.5 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 7 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 4 de 7, con 1.3 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.9 balones por partido con él en pista y robó el 19%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- El rival no tiene a Goga Bitadze (0.2 robos por partido)
- Minutos: 34 esperados (titular, ±4)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 33.5 esperados (titular, ±4.4).
- ✅ Forma: 2.0 en sus últimos 5, 1.1 esta temporada (24 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.7% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ❌ Ritmo del partido: -3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Moussa Diabate (3 partidos): 27.3 min vs 29.2 con él; reb -7%/min, ast +8%/min.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.4): roba el 14.7% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 31.7 | 29.0 | 27.9 | 32.5 |
| Robos | 2.0 | 1.5 | 1.1 | 1.3 | 0.5 |
| % de las pérdidas del rival que roba | 25.0% | 19.0% | 13.8% | 14.4% | 4.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -4%, vs defensa débil +9%; rebotes: vs defensa fuerte -15%, vs defensa media -5%, vs defensa débil +30%; asistencias: vs defensa fuerte -27%, vs defensa media +13%, vs defensa débil +16%; triples: vs defensa fuerte +2%, vs defensa media -14%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 59% | 38% | 35% | 34% |
| pintura | 17% | 40% | 45% | 44% |
| bajo el aro | 12% | 72% | 67% | 68% |
| triple de esquina | 10% | 40% | 38% | 39% |
| media distancia | 2% | 39% | 41% | 42% |

## Cleveland Cavaliers @ Washington Wizards

Diferencia esperada: Cleveland Cavaliers por 8.5.

Parte de lesiones: Justin Champagnie (Out); Peyton Watson (Day-To-Day); Jamir Watkins (Out); Jaylon Tyson (Out); Tristan Vukcevic (Out); Nae'Qwan Tomlin (Out); Anthony Davis (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| CLE | Donovan Mitchell | 26.1 | 25.1 | -0% | 4.6 | -3.2" |
| CLE | James Harden | 19.4 | 18.9 | -0% | 4.8 | -0.2" |
| WSH | AJ Dybantsa | 17.2 | 17.7 | +2% | 7.0 | +1.0" |
| WSH | Anthony Davis | 23.3 | 23.0 | +2% | 10.6 | +2.0" |
| CLE | Evan Mobley | 18.4 | 14.1 | +8% | 9.2 | -1.0" |
| WSH | Trae Young | 17.2 | 17.5 | -0% | 2.7 | -2.2" |
| WSH | Kyshawn George | 17.0 | 16.2 | +2% | 4.6 | +0.0" |
| CLE | Jarrett Allen | 14.3 | 11.9 | +7% | 9.1 | -3.0" |
| CLE | Sam Merrill | 10.8 | 11.1 | +1% | 3.1 | -1.2" |
| WSH | Alex Sarr | 11.4 | 9.7 | +1% | 6.6 | +2.5" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Donovan Mitchell | **más de 3.5 asistencias** | **75%** | 1.33 | 5.6 | 7/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Jarrett Allen: más de 0.5 tapones** | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 22/27 | 3, 2, 1 | 1.46 (69%) |
| **Anthony Davis: más de 0.5 robos** | **68%** | 70% | 66% | 1.2 ± 1.1 | 7/10 | 21/26 | 1 | 1.41 (71%) |
| **Evan Mobley: menos de 1.5 tapones** | **67%** | 69% | 63% | 1.2 ± 1.1 | 10/10 | 15/19 | 0, 0, 1 | 1.49 (67%) |
| **Craig Porter Jr.: menos de 0.5 triples** ⚠️ suplente | **65%** | 71% | 55% | 0.4 ± 0.6 | 8/10 | 17/20 | 1, 0, 0, 0 | 1.61 (62%) |
| **Kyshawn George: más de 0.5 robos** | **64%** | 63% | 65% | 1.0 ± 1.1 | 7/10 | 19/30 | 0, 1, 1 | 1.47 (68%) |
| **Trae Young: más de 0.5 robos** | **63%** | 63% | 63% | 1.0 ± 1.0 | 4/10 | 20/30 | 0 | 1.51 (66%) |
| **Kyshawn George: más de 1.5 triples** | **63%** | 64% | 61% | 2.3 ± 1.6 | 7/10 | 20/30 | 0, 1, 3 | 1.55 (65%) |
| **Alex Sarr: menos de 1.5 triples** | **62%** | 61% | 64% | 1.3 ± 1.2 | 6/10 | 20/29 | 2, 0 | 1.47 (68%) |

### Fichas de los jugadores destacados

#### Jarrett Allen (pívots) vs Washington Wizards

- Minutos esperados: **29.0** (± 3.0); 94 partidos en la base.
- Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jarrett Allen: más de 0.5 tapones** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra pívots en tapones: +7% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.4 tapones?** (línea 0.5; 29.0 minutos esperados)

En corto:

- La pasó en 22 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 16 de 18, con 1.7 de media (últimos 60 partidos)
- El rival es #9 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 28.3 tiros de 2 del rival por partido con él en pista; taponó el 4.9%
- El rival es #9 de 30 en tiros de 2 por partido (#1 = el que más; 53.0)
- El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #20 de 30
- Minutos: 29 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 29.0 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (27 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.2% de los tiros de 2 del rival en pista × 52.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +7% de tapones por minuto a pívots (defensa débil); ajuste aplicado +7%.
- ❌ Altura: mide 6'9", 3.0 pulgadas menos que los pívots del rival (-2.2% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 2, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): tapona el 4.2% de los tiros de 2 del rival en pista × 52.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.4 | 29.1 | 28.1 | 27.4 | 27.7 |
| Tapones | 1.4 | 1.4 | 1.3 | 1.1 | 2.0 |
| % de los tiros de 2 del rival que tapona | 4.8% | 4.9% | 4.3% | 3.6% | 6.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +11%, vs defensa débil +17%; rebotes: vs defensa fuerte -8%, vs defensa media +7%, vs defensa débil +5%; asistencias: vs defensa fuerte -16%, vs defensa media -4%, vs defensa débil +33%; triples: vs defensa fuerte +42%, vs defensa media -21%, vs defensa débil -24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 60% | 75% | 67% | 69% |
| pintura | 32% | 47% | 45% | 42% |
| media distancia | 6% | 44% | 41% | 42% |
| triple frontal | 2% | 37% | 35% | 35% |
| triple de esquina | 1% | 34% | 38% | 40% |

#### Anthony Davis (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **33.8** (± 3.0); 42 partidos en la base.
- en el parte de lesiones: day-to-day
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Anthony Davis: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 robos?** (línea 0.5; 33.8 minutos esperados)

En corto:

- La pasó en 21 de 26 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 13 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 8 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.6 balones por partido con él en pista y robó el 14%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (26 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.0% de las pérdidas del rival en pista × 12.6 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: en el parte de lesiones, segunda noche y no favorito.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 13.0% de las pérdidas del rival en pista × 12.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.2 | 35.6 | 34.6 | 30.1 | 34.0 |
| Robos | 1.4 | 1.2 | 1.2 | 0.9 | 1.0 |
| % de las pérdidas del rival que roba | 14.9% | 14.0% | 13.4% | 12.8% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -8%, vs defensa débil +15%; rebotes: vs defensa fuerte -7%, vs defensa media +6%, vs defensa débil +6%; asistencias: vs defensa fuerte -15%, vs defensa media +2%, vs defensa débil +24%; triples: vs defensa fuerte -7%, vs defensa media -33%, vs defensa débil +37%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 36% | 75% | 67% | 65% |
| pintura | 31% | 41% | 45% | 44% |
| media distancia | 22% | 40% | 41% | 42% |
| triple frontal | 9% | 31% | 35% | 36% |
| triple de esquina | 2% | 40% | 38% | 39% |

#### Evan Mobley (pívots) vs Washington Wizards

- Minutos esperados: **33.5** (± 3.7); 95 partidos en la base.
- Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Evan Mobley: menos de 1.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra pívots en tapones: +7% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 tapones?** (línea 1.5; 33.5 minutos esperados)

En corto:

- La pasó en 15 de 19 esta temporada (falló con 3, 2, 2, 3)
- Con 29+ minutos (hoy se esperan 33): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 7 de 19, con 1.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +7% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 30.4 tiros de 2 del rival por partido con él en pista; taponó el 2.0%
- El rival es #9 de 30 en tiros de 2 por partido (#1 = el que más; 53.0)
- El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #20 de 30
- Minutos: 33 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.5 esperados (titular, ±3.7).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (19 partidos), 1.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.3% de los tiros de 2 del rival en pista × 52.7 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +7% de tapones por minuto a pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ⚠️ Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): tapona el 3.3% de los tiros de 2 del rival en pista × 52.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.2 | 32.2 | 32.5 | 32.5 | 32.0 |
| Tapones | 0.6 | 0.6 | 0.9 | 1.7 | 0.3 |
| % de los tiros de 2 del rival que tapona | 1.9% | 2.0% | 2.8% | 4.9% | 1.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -0%, vs defensa débil +19%; rebotes: vs defensa fuerte -6%, vs defensa media +3%, vs defensa débil +7%; asistencias: vs defensa fuerte -8%, vs defensa media +5%, vs defensa débil +9%; triples: vs defensa fuerte -9%, vs defensa media -15%, vs defensa débil +28%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 75% | 67% | 69% |
| pintura | 25% | 42% | 45% | 42% |
| triple frontal | 22% | 35% | 35% | 35% |
| triple de esquina | 6% | 41% | 38% | 40% |
| media distancia | 4% | 44% | 41% | 42% |

#### Craig Porter Jr. (bases/escoltas) vs Washington Wizards

- Minutos esperados: **17.8** (± 9.8); 86 partidos en la base.
- Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Craig Porter Jr.: menos de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Washington Wizards contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 0.4 triples?** (línea 0.5; 17.8 minutos esperados)

En corto:

- La pasó en 17 de 20 esta temporada (falló con 1, 1, 1)
- Con 14+ minutos (hoy se esperan 18): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 14+ minutos: 15 de 22, con 0.4 de media (últimos 60 partidos)
- El rival es #25 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (21% de sus tiros, 35% de acierto); el rival es #11 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 53% (50% de acierto), recibe y tira 26% (22% de acierto), creado 12% (25% de acierto); en penetración el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 1.3 triples intentados esperados al 35%
- Minutos: 18 esperados (suplente, ±10)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 17.8 esperados (suplente, ±9.8).
- ✅ Forma: 0.4 en sus últimos 5, 0.1 esta temporada (20 partidos), 0.5 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.3 triples intentados (su ritmo 2.6 por 36'; el rival concede -2% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -4% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'1", 4.2 pulgadas menos que los bases/escoltas del rival (-1.5% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 0, 0 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Jaylon Tyson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **0.4** (por componentes 0.5 · por tasa por minuto y defensa rival 0.3): 1.3 triples intentados (su ritmo 2.6 por 36'; el rival concede -2% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.4 | 15.2 | 12.6 | 16.8 | 18.2 |
| Triples anotados | 0.4 | 0.2 | 0.1 | 0.5 | 0.2 |
| Triples intentados | 1.2 | 0.8 | 0.6 | 1.3 | 0.8 |
| % triples | 33.3% | 25.0% | 25.0% | 34.9% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +6%, vs defensa media -53%, vs defensa débil +31%; rebotes: vs defensa fuerte -10%, vs defensa media -4%, vs defensa débil +11%; asistencias: vs defensa fuerte -1%, vs defensa media -13%, vs defensa débil +15%; triples: vs defensa fuerte -41%, vs defensa media +18%, vs defensa débil +55%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 30% | 37% | 45% | 42% |
| bajo el aro | 29% | 66% | 67% | 69% |
| triple frontal | 21% | 35% | 35% | 35% |
| triple de esquina | 13% | 34% | 38% | 40% |
| media distancia | 6% | 41% | 41% | 42% |

#### Kyshawn George (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **32.7** (± 3.0); 74 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Kyshawn George: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: -9%.

**¿Por qué 1.0 robos?** (línea 0.5; 32.7 minutos esperados)

En corto:

- La pasó en 19 de 30 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 13 de 19 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 5 de 8, con 0.6 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 18%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.6 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 32.7 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (30 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.7% de las pérdidas del rival en pista × 12.6 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: segunda noche y no favorito.
- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 12.7% de las pérdidas del rival en pista × 12.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 33.4 | 33.7 | 28.6 | 29.3 |
| Robos | 1.2 | 1.5 | 1.0 | 1.0 | 0.7 |
| % de las pérdidas del rival que roba | 12.5% | 17.6% | 12.0% | 12.8% | 8.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +0%, vs defensa débil +7%; rebotes: vs defensa fuerte -16%, vs defensa media +9%, vs defensa débil +17%; asistencias: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +4%; triples: vs defensa fuerte +5%, vs defensa media +3%, vs defensa débil -7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 34% | 35% | 36% |
| pintura | 22% | 40% | 45% | 44% |
| bajo el aro | 21% | 69% | 67% | 65% |
| media distancia | 12% | 40% | 41% | 42% |
| triple de esquina | 12% | 47% | 38% | 39% |

## Portland Trail Blazers @ Boston Celtics

Diferencia esperada: Boston Celtics por 10.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Robert Williams III (Day-To-Day); Ja Morant (Out); Neemias Queta (Day-To-Day); Vit Krejci (Out); Amari Williams (Out); Shaedon Sharpe (Out); Damian Lillard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 25.2 | 27.8 | -3% | 8.3 | +0.5" |
| POR | Deni Avdija | 24.9 | 20.4 | -3% | 7.6 | -0.0" |
| POR | Toumani Camara | 13.9 | 15.9 | -3% | 5.3 | -1.0" |
| BOS | Derrick White | 14.3 | 16.3 | -0% | 3.4 | -0.2" |
| POR | Jrue Holiday | 14.7 | 14.1 | -5% | 4.3 | -0.6" |
| BOS | Payton Pritchard | 14.7 | 14.4 | -0% | 2.8 | -2.2" |
| BOS | Paul George | 16.6 | 17.9 | -3% | 4.8 | +0.5" |
| POR | Donovan Clingan | 11.6 | 10.8 | -5% | 10.4 | +2.4" |
| POR | Scoot Henderson | 13.4 | 14.6 | -5% | 3.0 | -1.6" |
| BOS | Baylor Scheierman | 9.0 | 10.4 | -0% | 5.2 | +1.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Neemias Queta: menos de 0.5 triples** | **71%** | 70% | 74% | 0.3 ± 0.5 | 6/10 | 18/27 | 0, 0 | 1.27 (79%) |
| **Jayson Tatum: más de 0.5 robos** | **70%** | 73% | 65% | 1.4 ± 1.2 | 6/10 | 16/27 | - | 1.44 (70%) |
| **Scoot Henderson: menos de 2.5 triples** ⚠️ suplente | **64%** | 67% | 60% | 1.9 ± 1.4 | 6/10 | 22/29 | - | 1.56 (64%) |
| **Neemias Queta: más de 1.5 asistencias** | **63%** | 65% | 60% | 2.2 ± 1.6 | 8/10 | 18/27 | 6, 0 | 1.55 (64%) |
| **Sidy Cissoko: menos de 1.5 triples** ⚠️ suplente | **63%** | 63% | 62% | 1.3 ± 1.3 | 7/10 | 18/29 | 0, 0 | 1.51 (66%) |
| **Deni Avdija: más de 1.5 triples** | **61%** | 62% | 60% | 2.2 ± 1.6 | 5/10 | 17/27 | 3 | 1.61 (62%) |
| **Donovan Clingan: menos de 2.5 asistencias** | **61%** | 61% | 61% | 2.1 ± 1.5 | 5/10 | 18/29 | 1, 1 | 1.53 (65%) |
| **Payton Pritchard: menos de 2.5 triples** ⚠️ suplente | **61%** | 62% | 60% | 2.2 ± 1.6 | 7/10 | 17/27 | 5, 3 | 1.57 (64%) |

### Fichas de los jugadores destacados

#### Neemias Queta (pívots) vs Portland Trail Blazers

- Minutos esperados: **22.6** (± 6.3); 106 partidos en la base.
- en el parte de lesiones: day-to-day
- partido desigual (favorito por 10.5): los suplentes suelen jugar +2% de minutos si se rompe
- Su prop más probable hoy: **Neemias Queta: menos de 0.5 triples** (71%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Portland Trail Blazers contra pívots en triples: +9% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 0.3 triples?** (línea 0.5; 22.6 minutos esperados)

En corto:

- La pasó en 18 de 27 esta temporada (falló con 1, 1, 1, 1)
- Con 19+ minutos (hoy se esperan 23): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 8 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 19+ minutos: 18 de 21, con 0.1 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +21% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 46% de acierto); el rival es #21 de 30 en acierto que deja ahí (37%, liga 38%)
- Cómo tira (últimos 15): corte 30% (77% de acierto), penetración 19% (64% de acierto), palmeo 16% (58% de acierto); en corte el rival es #30 de 30 en lo que deja (#1 = el que más; 1.46 puntos por tiro frente a 1.54 de media)
- Oportunidades: 0.6 triples intentados esperados al 41%
- El rival no tiene a Ja Morant (1.8 triples por partido)
- Minutos: 23 esperados (titular, ±6)

Razonamiento (1 factores a favor, 4 en contra):

- ❌ Minutos: 22.6 esperados (titular, ±6.3).
- ❌ Forma: 0.6 en sus últimos 5, 0.3 esta temporada (27 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.6 triples intentados (su ritmo 0.9 por 36'; el rival concede -6% de triples en su reparto) × 41% esperado.
- ❌ Defensa: el rival concede +21% de triples por minuto a pívots (defensa débil); ajuste aplicado +9%; en su zona principal (esquina3) el rival concede 37% (liga 38%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Ja Morant (titular); +1.7% en esta estadística.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ partido desigual (favorito por 10.5): los suplentes suelen jugar +2% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.3): 0.6 triples intentados (su ritmo 0.9 por 36'; el rival concede -6% de triples en su reparto) × 41% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.2 | 23.4 | 23.4 | 25.1 | 25.5 |
| Triples anotados | 0.6 | 0.4 | 0.3 | 0.0 | 0.0 |
| Triples intentados | 1.0 | 0.7 | 0.5 | 0.1 | 0.0 |
| % triples | 60.0% | 57.1% | 64.3% | 12.5% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -6%, vs defensa débil +10%; rebotes: vs defensa fuerte -10%, vs defensa media +1%, vs defensa débil +7%; asistencias: vs defensa fuerte -12%, vs defensa media -13%, vs defensa débil +28%; triples: vs defensa fuerte +38%, vs defensa media -31%, vs defensa débil -13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 60% | 72% | 67% | 64% |
| pintura | 33% | 50% | 45% | 45% |
| media distancia | 3% | 37% | 41% | 41% |
| triple de esquina | 2% | 46% | 38% | 37% |
| triple frontal | 2% | 35% | 35% | 35% |

#### Jayson Tatum (aleros/ala-pívots) vs Portland Trail Blazers

- Minutos esperados: **35.6** (± 3.6); 49 partidos en la base.
- partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Jayson Tatum: más de 0.5 robos** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra aleros/ala-pívots en robos: +22% respecto a la media; ajuste por su historial contra defensas similares: +7%.

**¿Por qué 1.4 robos?** (línea 0.5; 35.6 minutos esperados)

En corto:

- La pasó en 16 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 32+ minutos (hoy se esperan 36): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 8 de 11, con 1.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +22% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.4 balones por partido con él en pista y robó el 10%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.9 por partido)
- El rival no tiene a Ja Morant (1.0 robos por partido)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.6 esperados (titular, ±3.6).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (27 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 15.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +22% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +22%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ partido desigual (favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Robos **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.5): roba el 10.4% de las pérdidas del rival en pista × 15.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 37.0 | 36.1 | 35.2 | 33.6 | - |
| Robos | 1.2 | 1.1 | 1.0 | 1.3 | - |
| % de las pérdidas del rival que roba | 10.2% | 9.6% | 8.8% | 19.3% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media -1%, vs defensa débil +9%; rebotes: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +11%; asistencias: vs defensa fuerte -7%, vs defensa media -10%, vs defensa débil +17%; triples: vs defensa fuerte -27%, vs defensa media +4%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 35% | 35% | 35% |
| bajo el aro | 22% | 65% | 67% | 64% |
| media distancia | 17% | 37% | 41% | 41% |
| pintura | 17% | 42% | 45% | 45% |
| triple de esquina | 4% | 35% | 38% | 37% |

#### Scoot Henderson (bases/escoltas) vs Boston Celtics

- Minutos esperados: **27.9** (± 4.2); 65 partidos en la base.
- sin Ja Morant, la estrella de su equipo (15 partidos suyos sin él): más tiros y balón para él por minuto (puntos -1%, triples -7%, asistencias -5%)
- sin Ja Morant (15 partidos): 24.9 min vs 25.9 con él
- sin Damian Lillard, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +7%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Scoot Henderson: menos de 2.5 triples** (64%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Boston Celtics contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.9 triples?** (línea 2.5; 27.9 minutos esperados)

En corto:

- La pasó en 22 de 29 esta temporada (falló con 3, 5, 3, 4)
- Con 24+ minutos (hoy se esperan 28): 5 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 6 de 9, con 2.0 de media (últimos 60 partidos)
- El rival es #18 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (37% de sus tiros, 33% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 34% (38% de acierto), penetración 32% (49% de acierto), creado 30% (35% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 6.1 triples intentados esperados al 32%
- Su equipo no tiene a Ja Morant, Damian Lillard: más tiros y balón para él
- Minutos: 28 esperados (suplente, ±4)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 27.9 esperados (suplente, ±4.2).
- ❌ Forma: 2.8 en sus últimos 5, 1.6 esta temporada (29 partidos), 2.0 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 6.1 triples intentados (su ritmo 7.7 por 36'; el rival concede +9% de triples en su reparto) × 32% esperado.
- ✅ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'3", 1.6 pulgadas menos que los bases/escoltas del rival (-0.5% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Ja Morant, la estrella de su equipo (15 partidos suyos sin él): más tiros y balón para él por minuto (puntos -1%, triples -7%, asistencias -5%).
- ⚠️ sin Ja Morant (15 partidos): 24.9 min vs 25.9 con él.
- ⚠️ sin Damian Lillard, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +7%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- ⚠️ Alertas: suplente, sin Ja Morant: más tiros para él.
- Triples **1.9** (por componentes 2.0 · por tasa por minuto y defensa rival 1.8): 6.1 triples intentados (su ritmo 7.7 por 36'; el rival concede +9% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 28.7 | 25.4 | 25.2 | - |
| Triples anotados | 2.8 | 2.4 | 1.6 | 2.0 | - |
| Triples intentados | 7.2 | 6.7 | 5.4 | 5.4 | - |
| % triples | 38.9% | 35.8% | 29.9% | 36.8% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -1%, vs defensa débil +8%; rebotes: vs defensa fuerte -11%, vs defensa media -3%, vs defensa débil +6%; asistencias: vs defensa fuerte -31%, vs defensa media +22%, vs defensa débil +9%; triples: vs defensa fuerte -9%, vs defensa media -9%, vs defensa débil +20%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 33% | 35% | 34% |
| bajo el aro | 21% | 61% | 67% | 66% |
| pintura | 18% | 38% | 45% | 42% |
| triple de esquina | 13% | 33% | 38% | 37% |
| media distancia | 10% | 41% | 41% | 43% |

#### Sidy Cissoko (bases/escoltas) vs Boston Celtics

- Minutos esperados: **24.6** (± 5.3); 107 partidos en la base.
- sin Ja Morant, la estrella de su equipo (15 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +16%, asistencias -1%)
- sin Ja Morant (15 partidos): 25.7 min vs 24.6 con él
- sin Damian Lillard, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos -1%, triples -8%, asistencias +1%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Sidy Cissoko: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.3 triples?** (línea 1.5; 24.6 minutos esperados)

En corto:

- La pasó en 18 de 29 esta temporada (falló con 2, 4, 2, 4)
- Con 21+ minutos (hoy se esperan 25): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #18 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple de esquina (32% de sus tiros, 34% de acierto); el rival es #25 de 30 en acierto que deja ahí (37%, liga 38%)
- Su segunda zona es triple frontal (31% de sus tiros, 31% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 63% (29% de acierto), penetración 24% (46% de acierto), poste 4% (25% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.4 triples intentados esperados al 31%
- Su equipo no tiene a Ja Morant, Damian Lillard: más tiros y balón para él
- Minutos: 25 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 24.6 esperados (suplente, ±5.3).
- ✅ Forma: 0.6 en sus últimos 5, 1.3 esta temporada (29 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.4 triples intentados (su ritmo 5.7 por 36'; el rival concede +9% de triples en su reparto) × 31% esperado.
- ✅ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -3%; en su zona principal (esquina3) el rival concede 37% (liga 38%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Ja Morant, la estrella de su equipo (15 partidos suyos sin él): más tiros y balón para él por minuto (puntos +9%, triples +16%, asistencias -1%).
- ⚠️ sin Ja Morant (15 partidos): 25.7 min vs 24.6 con él.
- ⚠️ sin Damian Lillard, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos -1%, triples -8%, asistencias +1%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Ja Morant: más tiros para él.
- Triples **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): 4.4 triples intentados (su ritmo 5.7 por 36'; el rival concede +9% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.6 | 25.5 | 25.2 | 18.7 | 23.5 |
| Triples anotados | 0.6 | 0.9 | 1.3 | 0.8 | 0.0 |
| Triples intentados | 2.4 | 3.7 | 4.0 | 2.6 | 2.5 |
| % triples | 25.0% | 24.3% | 32.2% | 30.0% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +12%, vs defensa media -7%, vs defensa débil -6%; rebotes: vs defensa fuerte -17%, vs defensa media +1%, vs defensa débil +12%; asistencias: vs defensa fuerte +18%, vs defensa media -7%, vs defensa débil -9%; triples: vs defensa fuerte -11%, vs defensa media -5%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple de esquina | 32% | 34% | 38% | 37% |
| triple frontal | 31% | 31% | 35% | 34% |
| bajo el aro | 26% | 67% | 67% | 66% |
| pintura | 10% | 33% | 45% | 42% |
| media distancia | 2% | 40% | 41% | 43% |

#### Deni Avdija (aleros/ala-pívots) vs Boston Celtics

- Minutos esperados: **34.9** (± 4.5); 97 partidos en la base.
- sin Ja Morant, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +10%, asistencias +0%)
- sin Ja Morant (13 partidos): 33.5 min vs 32.9 con él
- sin Damian Lillard, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias +3%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe
- Su prop más probable hoy: **Deni Avdija: más de 1.5 triples** (61%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Boston Celtics contra aleros/ala-pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.2 triples?** (línea 1.5; 34.9 minutos esperados)

En corto:

- La pasó en 17 de 27 esta temporada (falló con 0, 1, 1, 0)
- Con 31+ minutos (hoy se esperan 35): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 9 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 31+ minutos: 9 de 12, con 2.0 de media (últimos 60 partidos)
- El rival es #5 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Su zona principal es triple frontal (33% de sus tiros, 33% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 46% (53% de acierto), recibe y tira 29% (32% de acierto), creado 15% (33% de acierto); en penetración el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 7.0 triples intentados esperados al 32%
- Su equipo no tiene a Ja Morant, Damian Lillard: más tiros y balón para él
- Minutos: 35 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 34.9 esperados (titular, ±4.5).
- ❌ Forma: 1.4 en sus últimos 5, 2.1 esta temporada (27 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 7.0 triples intentados (su ritmo 6.4 por 36'; el rival concede +9% de triples en su reparto) × 32% esperado.
- ✅ Defensa: el rival concede +7% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Ja Morant, la estrella de su equipo (13 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +10%, asistencias +0%).
- ⚠️ sin Ja Morant (13 partidos): 33.5 min vs 32.9 con él.
- ⚠️ sin Damian Lillard, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias +3%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 10.5): los titulares suelen jugar -2% de minutos si se rompe.

- Triples **2.2** (por componentes 2.3 · por tasa por minuto y defensa rival 2.2): 7.0 triples intentados (su ritmo 6.4 por 36'; el rival concede +9% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.0 | 33.5 | 33.2 | 32.9 | 39.0 |
| Triples anotados | 1.4 | 1.7 | 2.1 | 1.8 | 3.0 |
| Triples intentados | 7.2 | 6.7 | 6.0 | 5.7 | 10.0 |
| % triples | 19.4% | 25.4% | 34.4% | 31.2% | 30.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -1%, vs defensa débil +1%; rebotes: vs defensa fuerte -8%, vs defensa media -2%, vs defensa débil +15%; asistencias: vs defensa fuerte -6%, vs defensa media +1%, vs defensa débil +3%; triples: vs defensa fuerte -3%, vs defensa media +10%, vs defensa débil -7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 64% | 67% | 66% |
| triple frontal | 33% | 33% | 35% | 34% |
| pintura | 24% | 43% | 45% | 42% |
| media distancia | 4% | 46% | 41% | 43% |
| triple de esquina | 4% | 35% | 38% | 37% |

## San Antonio Spurs @ Brooklyn Nets

Diferencia esperada: San Antonio Spurs por 11.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: De'Aaron Fox (Out); Keldon Johnson (Out); Jayden Quaintance (Out); Maliq Brown (Day-To-Day); Nolan Traore (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SA | Victor Wembanyama | 30.4 | 34.5 | +2% | 12.0 | +6.3" |
| BKN | Trey Murphy III | 16.5 | 18.5 | -5% | 4.6 | -1.6" |
| SA | Stephon Castle | 18.2 | 19.3 | -0% | 5.2 | +0.6" |
| BKN | Julius Randle | 18.9 | 22.2 | -5% | 6.1 | -0.6" |
| SA | Devin Vassell | 12.7 | 14.0 | -0% | 3.9 | -0.4" |
| SA | Julian Champagnie | 12.1 | 7.7 | +2% | 5.3 | -2.7" |
| BKN | Mikel Brown Jr. | 16.5 | 18.4 | -3% | 3.1 | +0.7" |
| SA | Dylan Harper | 17.8 | 19.8 | -0% | 4.6 | -0.4" |
| BKN | Day'Ron Sharpe | 10.1 | 9.5 | -3% | 8.7 | -1.5" |
| BKN | Danny Wolf | 8.9 | 9.3 | -5% | 5.5 | +1.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Trey Murphy III: más de 0.5 robos** | **68%** | 70% | 66% | 1.3 ± 1.3 | 8/10 | 16/20 | 0, 2, 1 | 1.44 (70%) |
| **Day'Ron Sharpe: más de 0.5 tapones** | **67%** | 69% | 65% | 1.1 ± 1.1 | 8/10 | 20/28 | 1 | 1.48 (68%) |
| **Tobias Harris: más de 0.5 robos** ⚠️ suplente | **67%** | 75% | 61% | 1.3 ± 1.2 | 9/10 | 4/4 | 0, 1, 1 | 1.55 (65%) |
| **Day'Ron Sharpe: menos de 1.5 robos** | **65%** | 66% | 64% | 1.2 ± 1.1 | 6/10 | 21/28 | 1 | 1.44 (69%) |
| **Dylan Harper: menos de 1.5 triples** | **65%** | 66% | 63% | 1.2 ± 1.1 | 7/10 | 17/25 | 1 | 1.52 (66%) |
| **Stephon Castle: menos de 1.5 robos** | **63%** | 62% | 66% | 1.3 ± 1.2 | 5/10 | 20/31 | 2 | 1.42 (71%) |
| **Stephon Castle: más de 1.5 triples** | **62%** | 67% | 55% | 2.2 ± 1.5 | 8/10 | 23/31 | 0 | 1.71 (58%) |
| **Dylan Harper: menos de 5.5 asistencias** | **62%** | 66% | 56% | 4.5 ± 2.4 | 5/10 | 15/25 | 7 | 1.67 (60%) |

### Fichas de los jugadores destacados

#### Trey Murphy III (aleros/ala-pívots) vs San Antonio Spurs

- Minutos esperados: **32.8** (± 3.0); 83 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Trey Murphy III: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra aleros/ala-pívots en robos: -10% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.3 robos?** (línea 0.5; 32.8 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 16 de 23, con 1.5 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.3 balones por partido con él en pista y robó el 18%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.5 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.8 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.5 esta temporada (20 partidos), 1.5 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.8% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -10% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -10%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 14.8% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 33.8 | 33.1 | 35.4 | 38.0 |
| Robos | 1.0 | 1.9 | 1.5 | 1.5 | 1.0 |
| % de las pérdidas del rival que roba | 11.1% | 18.4% | 15.2% | 14.5% | 9.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media +2%, vs defensa débil -4%; rebotes: vs defensa fuerte -2%, vs defensa media +5%, vs defensa débil -4%; asistencias: vs defensa fuerte +2%, vs defensa media -10%, vs defensa débil +7%; triples: vs defensa fuerte -8%, vs defensa media -8%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 50% | 37% | 35% | 35% |
| bajo el aro | 24% | 73% | 67% | 63% |
| pintura | 15% | 40% | 45% | 42% |
| triple de esquina | 6% | 44% | 38% | 35% |
| media distancia | 5% | 36% | 41% | 41% |

#### Day'Ron Sharpe (pívots) vs San Antonio Spurs

- Minutos esperados: **28.0** (± 3.0); 86 partidos en la base.
- Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Day'Ron Sharpe: más de 0.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra pívots en tapones: -8% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.1 tapones?** (línea 0.5; 28.0 minutos esperados)

En corto:

- La pasó en 20 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 7 de 9, con 1.0 de media (últimos 60 partidos)
- El rival es #22 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Oportunidades de tapón (últimos 10): 27.9 tiros de 2 del rival por partido con él en pista; taponó el 4.7%
- El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 28.0 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (28 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.4% de los tiros de 2 del rival en pista × 50.3 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -8% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Nolan Traore ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Tapones **1.1** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): tapona el 4.4% de los tiros de 2 del rival en pista × 50.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.4 | 28.9 | 25.8 | 18.9 | 19.0 |
| Tapones | 1.4 | 1.3 | 1.2 | 0.4 | 1.0 |
| % de los tiros de 2 del rival que tapona | 5.4% | 4.7% | 4.9% | 2.2% | 5.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +21%, vs defensa débil +5%; rebotes: vs defensa fuerte -5%, vs defensa media +4%, vs defensa débil +2%; asistencias: vs defensa fuerte -8%, vs defensa media +4%, vs defensa débil +6%; triples: vs defensa fuerte -14%, vs defensa media +14%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 67% | 66% | 67% | 63% |
| pintura | 19% | 45% | 45% | 42% |
| triple frontal | 7% | 34% | 35% | 35% |
| triple de esquina | 5% | 32% | 38% | 35% |
| media distancia | 1% | 37% | 41% | 41% |

#### Tobias Harris (aleros/ala-pívots) vs Brooklyn Nets

- Minutos esperados: **23.8** (± 4.6); 75 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- cambio de rol esta temporada (por minuto): reb +54%; se da más peso a la línea de la casa
- partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Tobias Harris: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra aleros/ala-pívots en robos: +10% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.3 robos?** (línea 0.5; 23.8 minutos esperados)

En corto:

- La pasó en 4 de 4 esta temporada
- Con 20+ minutos (hoy se esperan 24): 12 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 4 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 12 de 15, con 1.3 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 20%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 23.8 esperados (suplente, ±4.6).
- ✅ Forma: 1.6 en sus últimos 5, 1.8 esta temporada (4 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 17.2% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +10% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +10%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ✅ Racha: la pasó en sus 4 partidos de esta temporada (al inicio de 2025-26 estas rachas siguieron más de lo que esperaba el modelo).
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ cambio de rol esta temporada (por minuto): reb +54%; se da más peso a la línea de la casa.
- ⚠️ partido desigual (favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 17.2% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.8 | 28.3 | 21.5 | 28.6 | 25.3 |
| Robos | 1.6 | 1.7 | 1.8 | 1.0 | 0.7 |
| % de las pérdidas del rival que roba | 25.0% | 20.0% | 26.9% | 12.3% | 6.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -18%, vs defensa media +16%, vs defensa débil -1%; rebotes: vs defensa fuerte +1%, vs defensa media -10%, vs defensa débil +6%; asistencias: vs defensa fuerte +5%, vs defensa media -27%, vs defensa débil +32%; triples: vs defensa fuerte -23%, vs defensa media +16%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 29% | 47% | 45% | 46% |
| bajo el aro | 20% | 66% | 67% | 68% |
| triple frontal | 18% | 36% | 35% | 35% |
| media distancia | 18% | 42% | 41% | 39% |
| triple de esquina | 14% | 37% | 38% | 41% |

#### Dylan Harper (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **29.6** (± 6.6); 114 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Dylan Harper: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 triples?** (línea 1.5; 29.6 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 2, 2, 3, 2)
- Con 26+ minutos (hoy se esperan 30): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 6 de 7 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 11 de 17, con 1.2 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 34% de acierto); el rival es #12 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 44% (73% de acierto), creado 30% (33% de acierto), recibe y tira 16% (32% de acierto); en penetración el rival es #7 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 34%
- Minutos: 30 esperados (titular, ±7)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 29.6 esperados (titular, ±6.6).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (25 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 4.7 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede +1% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): 3.6 triples intentados (su ritmo 4.7 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.4 | 28.7 | 30.6 | 23.6 | 29.0 |
| Triples anotados | 0.8 | 0.9 | 1.0 | 1.0 | 1.0 |
| Triples intentados | 4.4 | 3.8 | 3.7 | 2.8 | 4.0 |
| % triples | 18.2% | 23.7% | 28.3% | 35.1% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -3%, vs defensa débil +12%; rebotes: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +1%; asistencias: vs defensa fuerte -20%, vs defensa media +9%, vs defensa débil +20%; triples: vs defensa fuerte -6%, vs defensa media +4%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 41% | 70% | 67% | 68% |
| pintura | 21% | 44% | 45% | 46% |
| triple frontal | 20% | 34% | 35% | 35% |
| media distancia | 11% | 39% | 41% | 39% |
| triple de esquina | 7% | 31% | 38% | 41% |

#### Stephon Castle (bases/escoltas) vs Brooklyn Nets

- Minutos esperados: **32.4** (± 3.2); 119 partidos en la base.
- De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Stephon Castle: menos de 1.5 robos** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Brooklyn Nets contra bases/escoltas en robos: +6% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.3 robos?** (línea 1.5; 32.4 minutos esperados)

En corto:

- La pasó en 20 de 31 esta temporada (falló con 2, 3, 2, 2)
- Con 28+ minutos (hoy se esperan 32): 8 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 14 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 9 de 18, con 1.5 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.4 balones por partido con él en pista y robó el 14%
- El rival es #3 de 30 en balones que pierde (#1 = el que más; 15.5 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (1 factores a favor, 3 en contra):

- ✅ Minutos: 32.4 esperados (titular, ±3.2).
- ❌ Forma: 1.8 en sus últimos 5, 1.2 esta temporada (31 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.3% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +6% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +6%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ De'Aaron Fox ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Keldon Johnson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: falla en partidos normales (10 de 31 esta temporada).
- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 12.3% de las pérdidas del rival en pista × 14.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.6 | 34.1 | 31.6 | 30.8 | 25.0 |
| Robos | 1.8 | 1.5 | 1.2 | 1.1 | 2.0 |
| % de las pérdidas del rival que roba | 15.8% | 14.4% | 12.2% | 12.8% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +6%; rebotes: vs defensa fuerte -11%, vs defensa media -0%, vs defensa débil +16%; asistencias: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +11%; triples: vs defensa fuerte -9%, vs defensa media +3%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 29% | 63% | 67% | 68% |
| triple frontal | 28% | 36% | 35% | 35% |
| pintura | 26% | 40% | 45% | 46% |
| media distancia | 9% | 38% | 41% | 39% |
| triple de esquina | 8% | 37% | 38% | 41% |

## Chicago Bulls @ Miami Heat

Diferencia esperada: Miami Heat por 9.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Jalen Smith (Out); Patrick Williams (Day-To-Day); Caleb Wilson (Out); Noa Essengue (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIA | Bam Adebayo | 21.6 | 21.4 | +4% | 9.7 | -2.0" |
| MIA | Davion Mitchell | 14.4 | 12.8 | +0% | 2.9 | -4.5" |
| MIA | Giannis Antetokounmpo | 28.1 | 26.3 | +4% | 12.7 | +3.8" |
| CHI | Norman Powell | 24.5 | 22.6 | +3% | 3.6 | +0.9" |
| CHI | Josh Giddey | 11.1 | 10.9 | +3% | 7.9 | +3.9" |
| CHI | Isaac Okoro | 8.8 | 8.1 | +0% | 4.2 | -5.0" |
| CHI | Matas Buzelis | 16.8 | 15.4 | +0% | 6.7 | -1.0" |
| MIA | Pelle Larsson | 11.9 | 11.0 | +0% | 3.7 | +0.5" |
| CHI | Nic Claxton | 11.2 | 8.2 | -0% | 6.4 | +1.9" |
| MIA | Klay Thompson | 15.6 | 14.6 | +1% | 2.3 | +0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Davion Mitchell: más de 0.5 robos** | **69%** | 69% | 68% | 1.2 ± 1.1 | 7/10 | 18/28 | 0, 1, 2, 1 | 1.41 (71%) |
| **Tre Jones: más de 11.5 puntos** ⚠️ suplente | **68%** | 78% | 52% | 16.6 ± 5.3 | 8/10 | 17/29 | 12, 13, 6 | 1.82 (55%) |
| **Nic Claxton: menos de 2.5 asistencias** ⚠️ suplente | **67%** | 72% | 58% | 1.8 ± 1.6 | 7/10 | 15/19 | 3, 3, 1, 3, 8 | 1.61 (62%) |
| **Giannis Antetokounmpo: más de 0.5 robos** | **66%** | 67% | 65% | 1.0 ± 1.0 | 8/10 | 19/27 | 0, 1, 1, 2 | 1.46 (69%) |
| **Norman Powell: más de 0.5 robos** | **66%** | 67% | 65% | 1.2 ± 1.1 | 7/10 | 13/19 | 2, 0 | 1.48 (68%) |
| **Isaac Okoro: más de 2.5 rebotes** | **66%** | 72% | 57% | 4.2 ± 2.2 | 7/10 | 16/29 | 3, 4, 3, 1, 2 | 1.64 (61%) |
| **Patrick Williams: más de 0.5 robos** ⚠️ suplente | **65%** | 72% | 56% | 1.3 ± 1.1 | 7/10 | 14/22 | 2, 0, 1, 0, 0 | 1.71 (58%) |
| **Andrew Wiggins: más de 0.5 robos+tapones** ⚠️ suplente | **65%** | 66% | 63% | 1.1 ± 1.2 | 8/10 | 18/27 | 0, 1, 4, 4, 1 | 1.50 (67%) |

### Fichas de los jugadores destacados

#### Davion Mitchell (bases/escoltas) vs Chicago Bulls

- Minutos esperados: **33.8** (± 3.5); 95 partidos en la base.
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Davion Mitchell: más de 0.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra bases/escoltas en robos: +13% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.2 robos?** (línea 0.5; 33.8 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 6 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 10 de 12, con 1.5 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +13% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.9 balones por partido con él en pista y robó el 9%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±3.5).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (28 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.8% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +13% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +13%.
- ✅ Ritmo del partido: +3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 2, 1 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 10.8% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 34.4 | 35.2 | 28.9 | 28.2 |
| Robos | 1.0 | 0.9 | 1.1 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 10.6% | 9.1% | 10.5% | 12.4% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media +4%, vs defensa débil -6%; rebotes: vs defensa fuerte -19%, vs defensa media +6%, vs defensa débil +21%; asistencias: vs defensa fuerte -2%, vs defensa media +3%, vs defensa débil +0%; triples: vs defensa fuerte -7%, vs defensa media +0%, vs defensa débil +10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 39% | 35% | 36% |
| bajo el aro | 29% | 64% | 67% | 66% |
| pintura | 23% | 49% | 45% | 44% |
| triple de esquina | 5% | 43% | 38% | 38% |
| media distancia | 5% | 43% | 41% | 41% |

#### Tre Jones (bases/escoltas) vs Miami Heat

- Minutos esperados: **21.9** (± 3.0); 91 partidos en la base.
- sin Jalen Smith (26 partidos): 26.1 min vs 24.2 con él; pts +21%/min, reb +12%/min, ast -11%/min
- sin Caleb Wilson, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -8%, asistencias +5%)
- Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe
- Su prop más probable hoy: **Tre Jones: más de 11.5 puntos** (68%). Con 80% de probabilidad: más de 11.5 / menos de 21.5.
- Defensa de Miami Heat contra bases/escoltas en puntos: +2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 16.6 puntos?** (línea 11.5; 21.9 minutos esperados)

En corto:

- La pasó en 17 de 29 esta temporada (falló con 11, 10, 10, 9)
- Con 18+ minutos (hoy se esperan 22): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 10 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 18+ minutos: 12 de 15, con 14.3 de media (últimos 60 partidos)
- El rival es #3 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +6% frente a la media)
- Su zona principal es bajo el aro (50% de sus tiros, 69% de acierto); el rival es #25 de 30 en acierto que deja ahí (65%, liga 67%)
- Su segunda zona es pintura (27% de sus tiros, 42% de acierto); el rival es #6 de 30 en acierto que deja ahí (47%, liga 45%)
- El rival es #14 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; +1% frente a la media)
- Puntería: en sus últimos 10 metió el 103% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): penetración 64% (57% de acierto), creado 16% (22% de acierto), recibe y tira 11% (19% de acierto); en penetración el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 11.9 tiros de campo y 4.2 libres esperados (1.12 puntos por tiro)
- Transición: el rival concede 13.0 puntos por partido al contraataque (#18 de 30, #1 = el que más); él anota 2.1 así por partido (ajuste aplicado -1.0%)
- Su equipo no tiene a Caleb Wilson: más tiros y balón para él
- Minutos: 22 esperados (suplente, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 21.9 esperados (suplente, ±3.0).
- ✅ Forma: 15.2 en sus últimos 5, 12.4 esta temporada (29 partidos), 14.3 la temporada pasada (línea 11.5).
- ➖ Cómo produce puntos: 11.9 tiros de campo (su ritmo 15.5 por 36'; el rival concede +4% de tiros) × 1.12 puntos por tiro [bajo el aro 50% de sus tiros al 69% (rival concede 65%, liga 67%); pintura 27% de sus tiros al 42% (rival concede 47%, liga 45%); triple frontal 13% de sus tiros al 27% (rival concede 36%, liga 35%)] + 4.2 tiros libres × 85%.
- ✅ Defensa: el rival concede +6% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +2%; en su zona principal (aro) el rival concede 65% (liga 67%).
- ➖ Altura: mide 6'1", 2.1 pulgadas menos que los bases/escoltas del rival (-0.4% en esta estadística).
- ✅ Ritmo del partido: +3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 12, 13, 6 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jalen Smith (26 partidos): 26.1 min vs 24.2 con él; pts +21%/min, reb +12%/min, ast -11%/min.
- ⚠️ sin Caleb Wilson, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -8%, asistencias +5%).
- ⚠️ Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe.

- ⚠️ Alertas: suplente, muy lejos de la casa.
- Puntos **16.6** (por componentes 16.8 · por tasa por minuto y defensa rival 16.9): 11.9 tiros de campo (su ritmo 15.5 por 36'; el rival concede +4% de tiros) × 1.12 puntos por tiro [bajo el aro 50% de sus tiros al 69% (rival concede 65%, liga 67%); pintura 27% de sus tiros al 42% (rival concede 47%, liga 45%); triple frontal 13% de sus tiros al 27% (rival concede 36%, liga 35%)] + 4.2 tiros libres × 85%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.0 | 20.3 | 20.3 | 26.8 | 18.7 |
| Puntos | 15.2 | 14.3 | 12.4 | 14.1 | 10.3 |
| Tiros de campo intentados | 9.4 | 9.6 | 8.8 | 9.5 | 8.7 |
| % tiros de campo | 61.7% | 53.1% | 50.6% | 55.4% | 46.2% |
| Triples intentados | 0.8 | 1.6 | 1.4 | 2.0 | 1.3 |
| % triples | 50.0% | 18.8% | 22.5% | 30.1% | 25.0% |
| Tiros libres intentados | 3.6 | 4.3 | 3.8 | 3.5 | 2.0 |
| % tiros libres | 88.9% | 88.4% | 85.5% | 84.7% | 100.0% |
| Jugadas que usa por 36 min | 24.6 | 23.6 | 21.1 | 16.7 | 22.9 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +12%, vs defensa débil -5%; rebotes: vs defensa fuerte -1%, vs defensa media +6%, vs defensa débil -3%; asistencias: vs defensa fuerte -6%, vs defensa media -8%, vs defensa débil +13%; triples: vs defensa fuerte -32%, vs defensa media +25%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 50% | 69% | 67% | 65% |
| pintura | 27% | 42% | 45% | 47% |
| triple frontal | 13% | 27% | 35% | 36% |
| triple de esquina | 6% | 34% | 38% | 39% |
| media distancia | 4% | 41% | 41% | 42% |

#### Nic Claxton (pívots) vs Miami Heat

- Minutos esperados: **27.5** (± 5.1); 84 partidos en la base.
- sin Jalen Smith (4 partidos): 28.0 min vs 19.9 con él; ast -11%/min
- sin Caleb Wilson, la estrella de su equipo (17 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +18%, asistencias +6%)
- Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Nic Claxton: menos de 2.5 asistencias** (67%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Miami Heat contra pívots en asistencias: -14% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.8 asistencias?** (línea 2.5; 27.5 minutos esperados)

En corto:

- La pasó en 15 de 19 esta temporada (falló con 3, 3, 3, 4)
- Con 24+ minutos (hoy se esperan 28): 4 de 6 en sus últimos 15
- Hoy juega más que de costumbre (28 min frente a 22): con 24+ minutos, esta temporada y la pasada, la pasó 14 de 51 (27%)
- Contra las ~10 mejores defensas en asistencias a pívots: 11 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 4 de 9, con 2.2 de media (últimos 60 partidos)
- El rival es #29 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; -14% frente a la media)
- Asistencias esperadas: 1.4 por partido si sus compañeros metieran lo normal (tiene 1.4; con él en pista metieron el 100% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.2%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Caleb Wilson: más tiros y balón para él
- Minutos: 28 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 27.5 esperados (suplente, ±5.1).
- ✅ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (19 partidos), 3.7 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 10.2% de las canastas de sus compañeros en pista × 20.3 canastas de compañeros esperadas (su equipo 43.5 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -14% de asistencias por minuto a pívots (defensa fuerte); ajuste aplicado -14%.
- ❌ Ritmo del partido: +3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 3, 1, 3, 8 (1 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Jalen Smith (4 partidos): 28.0 min vs 19.9 con él; ast -11%/min.
- ⚠️ sin Caleb Wilson, la estrella de su equipo (17 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +18%, asistencias +6%).
- ⚠️ Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Caleb Wilson: más tiros para él.
- Asistencias **1.8** (por componentes 2.0 · por tasa por minuto y defensa rival 1.7): asiste el 10.2% de las canastas de sus compañeros en pista × 20.3 canastas de compañeros esperadas (su equipo 43.5 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.4 | 21.7 | 21.6 | 28.0 | 29.6 |
| Asistencias | 1.8 | 1.4 | 1.3 | 3.7 | 3.6 |
| % de las canastas de compañeros que asiste | 9.4% | 8.3% | 7.7% | 19.6% | 16.8% |
| Pérdidas por jugada | 8.4% | 10.1% | 11.6% | 12.5% | 11.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +4%, vs defensa débil +3%; rebotes: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +0%; asistencias: vs defensa fuerte -16%, vs defensa media -10%, vs defensa débil +22%; triples: vs defensa fuerte -100%, vs defensa media +6%, vs defensa débil +85%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 58% | 69% | 67% | 65% |
| pintura | 34% | 44% | 45% | 47% |
| media distancia | 6% | 47% | 41% | 42% |
| triple frontal | 3% | 31% | 35% | 36% |
| triple de esquina | 0% | 37% | 38% | 39% |

#### Giannis Antetokounmpo (aleros/ala-pívots) vs Chicago Bulls

- Minutos esperados: **31.5** (± 3.0); 59 partidos en la base.
- partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Giannis Antetokounmpo: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Chicago Bulls contra aleros/ala-pívots en robos: +4% respecto a la media; ajuste por su historial contra defensas similares: -6%.

**¿Por qué 1.0 robos?** (línea 0.5; 31.5 minutos esperados)

En corto:

- La pasó en 19 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 11 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 8 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 10 de 17, con 0.6 de media (últimos 60 partidos)
- El rival es #10 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 12%
- El rival es #7 de 30 en balones que pierde (#1 = el que más; 14.8 por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (27 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.7% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +4% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +4%.
- ✅ Ritmo del partido: +3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1, 2 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ partido desigual (favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Robos **1.0** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): roba el 10.7% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 31.9 | 32.2 | 28.4 | 31.0 |
| Robos | 1.2 | 1.2 | 1.0 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 12.0% | 12.2% | 9.7% | 13.7% | 12.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +2%, vs defensa débil +3%; rebotes: vs defensa fuerte -9%, vs defensa media -4%, vs defensa débil +16%; asistencias: vs defensa fuerte -1%, vs defensa media -0%, vs defensa débil +1%; triples: vs defensa fuerte -28%, vs defensa media +50%, vs defensa débil -43%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 58% | 74% | 67% | 66% |
| pintura | 17% | 50% | 45% | 44% |
| media distancia | 15% | 38% | 41% | 41% |
| triple frontal | 10% | 29% | 35% | 36% |
| triple de esquina | 0% | 38% | 38% | 38% |

#### Norman Powell (bases/escoltas) vs Miami Heat

- Minutos esperados: **31.3** (± 4.3); 77 partidos en la base.
- sin Jalen Smith (4 partidos): 31.2 min vs 29.1 con él; reb +12%/min, ast -5%/min
- sin Caleb Wilson, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +2%, asistencias +5%)
- Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe
- Su prop más probable hoy: **Norman Powell: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Miami Heat contra bases/escoltas en robos: -8% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 robos?** (línea 0.5; 31.3 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 15 de 20, con 1.2 de media (últimos 60 partidos)
- El rival es #25 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 9%
- El rival es #22 de 30 en balones que pierde (#1 = el que más; 13.4 por partido)
- Minutos: 31 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±4.3).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.5% de las pérdidas del rival en pista × 12.6 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -8% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8%.
- ✅ Ritmo del partido: +3% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 0 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Jalen Smith (4 partidos): 31.2 min vs 29.1 con él; reb +12%/min, ast -5%/min.
- ⚠️ sin Caleb Wilson, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +2%, asistencias +5%).
- ⚠️ Caleb Wilson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 9.5): los titulares suelen jugar -1% de minutos si se rompe.

- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): roba el 12.5% de las pérdidas del rival en pista × 12.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.4 | 30.0 | 29.6 | 28.6 | 35.0 |
| Robos | 1.0 | 0.9 | 1.2 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 10.6% | 9.5% | 13.3% | 11.7% | 9.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -3%, vs defensa débil -0%; rebotes: vs defensa fuerte -6%, vs defensa media -17%, vs defensa débil +24%; asistencias: vs defensa fuerte -5%, vs defensa media +17%, vs defensa débil -6%; triples: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 37% | 35% | 36% |
| bajo el aro | 24% | 62% | 67% | 65% |
| pintura | 20% | 51% | 45% | 47% |
| media distancia | 11% | 39% | 41% | 42% |
| triple de esquina | 7% | 37% | 38% | 39% |

## Utah Jazz @ New York Knicks

Diferencia esperada: New York Knicks por 6.5.

Parte de lesiones: Jordan Clarkson (Out); Landry Shamet (Out); Jalen Brunson (Day-To-Day); Miles McBride (Out); Josh Green (Out); Darryn Peterson (Out); Mohamed Diawara (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NY | Mikal Bridges | 18.8 | 15.8 | +7% | 5.2 | +0.5" |
| NY | Jalen Brunson | 30.3 | 24.0 | +7% | 3.1 | -3.5" |
| NY | Josh Hart | 13.9 | 10.2 | +7% | 7.7 | -0.5" |
| NY | OG Anunoby | 16.7 | 16.1 | +3% | 5.1 | -2.2" |
| NY | Karl-Anthony Towns | 22.2 | 21.5 | +2% | 12.4 | +0.5" |
| UTAH | Keyonte George | 18.9 | 20.1 | -4% | 3.4 | +0.2" |
| UTAH | Ace Bailey | 14.2 | 17.5 | -5% | 4.9 | +5.2" |
| UTAH | Lauri Markkanen | 17.9 | 17.6 | -3% | 6.3 | +5.5" |
| UTAH | Brice Sensabaugh | 13.4 | 15.7 | -3% | 4.0 | -1.5" |
| UTAH | Svi Mykhailiuk | 8.3 | 11.4 | -4% | 2.4 | +3.2" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Mikal Bridges: más de 0.5 robos** | **74%** | 79% | 66% | 1.7 ± 1.3 | 8/10 | 19/29 | 0, 1 | 1.44 (70%) |
| **Mikal Bridges: más de 1.5 triples** | **69%** | 75% | 59% | 3.0 ± 1.8 | 6/10 | 14/29 | 1, 0 | 1.58 (63%) |
| **Jaren Jackson Jr.: más de 0.5 triples** ⚠️ suplente | **65%** | 66% | 64% | 1.1 ± 1.1 | 8/10 | 6/8 | 2 | 1.48 (68%) |
| **OG Anunoby: menos de 1.5 robos** | **64%** | 67% | 60% | 1.3 ± 1.3 | 8/10 | 17/23 | 2, 0 | 1.56 (64%) |
| **Josh Hart: más de 1.5 robos+tapones** | **62%** | 67% | 55% | 2.6 ± 1.7 | 4/10 | 12/24 | 1 | 1.74 (57%) |
| **OG Anunoby: menos de 24.5 pts+reb** | **61%** | 67% | 52% | 21.8 ± 6.8 | 7/10 | 16/23 | 24, 11 | 1.79 (56%) |
| **Ace Bailey: más de 0.5 robos** | **61%** | 61% | 61% | 0.9 ± 1.0 | 8/10 | 17/30 | 1, 1 | 1.56 (64%) |
| **Brice Sensabaugh: más de 1.5 triples** ⚠️ suplente | **60%** | 64% | 55% | 2.3 ± 1.7 | 7/10 | 16/30 | 6, 2 | 1.71 (59%) |

### Fichas de los jugadores destacados

#### Mikal Bridges (bases/escoltas) vs Utah Jazz

- Minutos esperados: **38.3** (± 3.0); 120 partidos en la base.
- sin Landry Shamet (33 partidos): 34.6 min vs 31.2 con él; pts +7%/min, reb +8%/min, ast +19%/min
- Su prop más probable hoy: **Mikal Bridges: más de 0.5 robos** (74%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Utah Jazz contra bases/escoltas en robos: +16% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.7 robos?** (línea 0.5; 38.3 minutos esperados)

En corto:

- La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 35): con 34+ minutos, esta temporada y la pasada, la pasó 13 de 22 (59%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 34+ minutos: 1 de 4, con 0.5 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 14%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 38 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 38.3 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (29 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +16%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Landry Shamet (33 partidos): 34.6 min vs 31.2 con él; pts +7%/min, reb +8%/min, ast +19%/min.

- Robos **1.7** (por componentes 1.6 · por tasa por minuto y defensa rival 1.7): roba el 12.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 36.4 | 34.7 | 29.9 | 32.9 | 23.5 |
| Robos | 1.4 | 1.4 | 1.1 | 1.2 | 0.5 |
| % de las pérdidas del rival que roba | 14.3% | 14.0% | 13.1% | 13.1% | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +3%, vs defensa débil +3%; rebotes: vs defensa fuerte -9%, vs defensa media -1%, vs defensa débil +9%; asistencias: vs defensa fuerte -10%, vs defensa media -5%, vs defensa débil +16%; triples: vs defensa fuerte -8%, vs defensa media +15%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 24% | 34% | 35% | 37% |
| bajo el aro | 20% | 76% | 67% | 71% |
| triple de esquina | 20% | 36% | 38% | 36% |
| pintura | 19% | 47% | 45% | 48% |
| media distancia | 16% | 44% | 41% | 42% |

#### Jaren Jackson Jr. (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **20.0** (± 6.5); 52 partidos en la base.
- Darryn Peterson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jaren Jackson Jr.: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 triples?** (línea 0.5; 20.0 minutos esperados)

En corto:

- La pasó en 6 de 8 esta temporada (falló con 0, 0)
- Con 16+ minutos (hoy se esperan 20): 13 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 12 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 16+ minutos: 13 de 15, con 1.7 de media (últimos 60 partidos)
- El rival es #8 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (23% de sus tiros, 35% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 52% (54% de acierto), recibe y tira 29% (33% de acierto), poste 8% (35% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.0 triples intentados esperados al 35%
- El rival no tiene a Landry Shamet (2.7 triples por partido)
- Minutos: 20 esperados (suplente, ±6)

Razonamiento (5 factores a favor, 1 en contra):

- ❌ Minutos: 20.0 esperados (suplente, ±6.5).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (8 partidos), 1.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.0 triples intentados (su ritmo 5.2 por 36'; el rival concede +8% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede +5% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'10", 2.5 pulgadas más que los aleros/ala-pívots del rival (+0.9% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Landry Shamet (titular); +1.7% en esta estadística.
- ⚠️ Darryn Peterson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.0): 3.0 triples intentados (su ritmo 5.2 por 36'; el rival concede +8% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 16.2 | 22.2 | 21.9 | 30.8 | 30.0 |
| Triples anotados | 0.6 | 1.1 | 1.0 | 1.8 | 2.0 |
| Triples intentados | 2.0 | 3.2 | 2.8 | 5.0 | 4.0 |
| % triples | 30.0% | 34.4% | 36.4% | 36.2% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -0%, vs defensa débil +3%; rebotes: vs defensa fuerte -11%, vs defensa media -4%, vs defensa débil +20%; asistencias: vs defensa fuerte -3%, vs defensa media -10%, vs defensa débil +15%; triples: vs defensa fuerte +4%, vs defensa media -11%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 44% | 49% | 45% | 41% |
| triple frontal | 23% | 35% | 35% | 34% |
| bajo el aro | 18% | 64% | 67% | 66% |
| triple de esquina | 8% | 40% | 38% | 38% |
| media distancia | 6% | 40% | 41% | 39% |

#### OG Anunoby (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **33.7** (± 3.0); 103 partidos en la base.
- sin Landry Shamet (26 partidos): 34.1 min vs 33.4 con él; pts -14%/min, reb -11%/min
- Su prop más probable hoy: **OG Anunoby: menos de 1.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en robos: +12% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.3 robos?** (línea 1.5; 33.7 minutos esperados)

En corto:

- La pasó en 17 de 23 esta temporada (falló con 3, 5, 2, 3)
- Con 30+ minutos (hoy se esperan 34): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 10 de 18, con 1.5 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.1 balones por partido con él en pista y robó el 15%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (1.3 robos por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.7 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.2 esta temporada (23 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +12% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +12%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 0 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Landry Shamet (26 partidos): 34.1 min vs 33.4 con él; pts -14%/min, reb -11%/min.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 12.9% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.6 | 33.4 | 33.6 | 33.5 | 27.0 |
| Robos | 0.6 | 1.4 | 1.2 | 1.5 | 1.0 |
| % de las pérdidas del rival que roba | 7.9% | 15.4% | 12.6% | 15.4% | 15.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -4%, vs defensa débil +3%; rebotes: vs defensa fuerte -7%, vs defensa media -9%, vs defensa débil +14%; asistencias: vs defensa fuerte -12%, vs defensa media +1%, vs defensa débil +13%; triples: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 66% | 67% | 71% |
| triple frontal | 26% | 36% | 35% | 37% |
| triple de esquina | 24% | 41% | 38% | 36% |
| pintura | 9% | 34% | 45% | 48% |
| media distancia | 6% | 38% | 41% | 42% |

#### Josh Hart (bases/escoltas) vs Utah Jazz

- Minutos esperados: **35.6** (± 3.0); 106 partidos en la base.
- sin Landry Shamet (24 partidos): 33.8 min vs 30.2 con él; pts +14%/min
- Su prop más probable hoy: **Josh Hart: más de 1.5 robos+tapones** (62%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Utah Jazz contra bases/escoltas en robos+tapones: +14% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.6 robos+tapones?** (línea 1.5; 35.6 minutos esperados)

En corto:

- La pasó en 12 de 24 esta temporada (falló con 0, 1, 1, 1)
- Con 32+ minutos (hoy se esperan 36): 5 de 10 en sus últimos 15
- Hoy juega más que de costumbre (36 min frente a 32): con 32+ minutos, esta temporada y la pasada, la pasó 17 de 35 (49%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 19 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 3 de 6, con 1.7 de media (últimos 60 partidos)
- El rival es #2 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 12%
- El rival es #2 de 30 en balones que pierde (#1 = el que más; 15.6 por partido)
- El rival no tiene a Darryn Peterson (2.4 robos+tapones por partido)
- Minutos: 36 esperados (titular, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 35.6 esperados (titular, ±3.0).
- ❌ Forma: 1.4 en sus últimos 5, 1.6 esta temporada (24 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- ➖ Cómo produce tapones: tapona el 0.9% de los tiros de 2 del rival en pista × 47.2 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +16% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +14%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1 (0 de 1 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ⚠️ sin Landry Shamet (24 partidos): 33.8 min vs 30.2 con él; pts +14%/min.

- Robos **2.2** (por componentes 2.1 · por tasa por minuto y defensa rival 2.2): roba el 14.6% de las pérdidas del rival en pista × 14.8 pérdidas esperadas del rival.
- Tapones **0.4** (por componentes 0.4 · por tasa por minuto y defensa rival 0.4): tapona el 0.9% de los tiros de 2 del rival en pista × 47.2 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 32.5 | 31.5 | 30.9 | 28.0 |
| Robos | 1.2 | 1.1 | 1.3 | 1.2 | 1.0 |
| % de las pérdidas del rival que roba | 14.6% | 12.5% | 15.8% | 13.8% | 9.1% |
| Tapones | 0.2 | 0.3 | 0.2 | 0.3 | 0.0 |
| % de los tiros de 2 del rival que tapona | 0.7% | 1.0% | 0.8% | 0.9% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -4%, vs defensa débil +2%; rebotes: vs defensa fuerte -14%, vs defensa media +2%, vs defensa débil +12%; asistencias: vs defensa fuerte -7%, vs defensa media +5%, vs defensa débil +3%; triples: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 34% | 35% | 37% |
| bajo el aro | 30% | 64% | 67% | 71% |
| triple de esquina | 15% | 41% | 38% | 36% |
| pintura | 15% | 47% | 45% | 48% |
| media distancia | 7% | 36% | 41% | 42% |

#### Ace Bailey (bases/escoltas) vs New York Knicks

- Minutos esperados: **31.3** (± 4.8); 99 partidos en la base.
- Darryn Peterson ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ace Bailey: más de 0.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra bases/escoltas en robos: -16% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 0.9 robos?** (línea 0.5; 31.3 minutos esperados)

En corto:

- La pasó en 17 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 9 de 17, con 0.8 de media (últimos 60 partidos)
- El rival es #29 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -16% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 14%
- El rival es #25 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- El rival no tiene a Landry Shamet (1.0 robos por partido)
- Minutos: 31 esperados (titular, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±4.8).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (30 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.7% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -16% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -16%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Darryn Peterson ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 12.7% de las pérdidas del rival en pista × 12.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.0 | 31.9 | 30.7 | 28.1 | 35.0 |
| Robos | 0.8 | 1.2 | 1.0 | 0.9 | 1.0 |
| % de las pérdidas del rival que roba | 12.9% | 13.6% | 12.4% | 10.9% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +3%, vs defensa débil +6%; rebotes: vs defensa fuerte +3%, vs defensa media -12%, vs defensa débil +8%; asistencias: vs defensa fuerte +8%, vs defensa media -13%, vs defensa débil +3%; triples: vs defensa fuerte -3%, vs defensa media -8%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 34% | 35% | 34% |
| bajo el aro | 20% | 70% | 67% | 66% |
| media distancia | 18% | 42% | 41% | 39% |
| pintura | 17% | 56% | 45% | 41% |
| triple de esquina | 15% | 34% | 38% | 38% |

## Houston Rockets @ Philadelphia 76ers

Diferencia esperada: Houston Rockets por 5.5.

Parte de lesiones: LeBron James (Out); Marcus Smart (Day-To-Day); Joel Embiid (Out); Jabari Smith Jr. (Out); Tari Eason (Day-To-Day); Ariel Hukporti (Out); Rayan Rupert (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHI | VJ Edgecombe | 20.7 | 12.1 | -2% | 7.1 | +1.5" |
| HOU | Kevin Durant | 22.5 | 21.3 | +0% | 5.3 | +2.6" |
| HOU | Alperen Sengun | 22.5 | 23.0 | -2% | 9.3 | -0.9" |
| PHI | Tyrese Maxey | 26.2 | 21.3 | -2% | 3.4 | -1.5" |
| HOU | Amen Thompson | 19.1 | 17.0 | -1% | 7.4 | +3.0" |
| PHI | Dean Wade | 7.8 | 5.0 | -3% | 5.4 | -0.9" |
| PHI | Jaylen Brown | 20.3 | 19.9 | -1% | 4.2 | +2.5" |
| HOU | Fred VanVleet | 12.8 | 10.3 | -1% | 3.0 | -4.0" |
| HOU | Tari Eason | 12.1 | 11.8 | +1% | 6.3 | -0.4" |
| PHI | Kentavious Caldwell-Pope | 8.1 | 6.3 | -2% | 2.6 | +1.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Amen Thompson: menos de 1.5 robos** | **74%** | 82% | 63% | 0.8 ± 0.9 | 8/10 | 24/28 | 1, 3, 3 | 1.47 (68%) |
| **Jaylen Brown: más de 0.5 robos** | **70%** | 75% | 63% | 1.4 ± 1.2 | 8/10 | 15/18 | 1 | 1.48 (68%) |
| **Dean Wade: más de 0.5 robos** ⚠️ suplente | **69%** | 74% | 61% | 1.6 ± 1.3 | 4/10 | 10/17 | 1, 0 | 1.55 (65%) |
| **Anfernee Simons: menos de 3.5 reb+ast** ⚠️ suplente | **69%** | 76% | 57% | 2.3 ± 1.7 | 8/10 | 21/29 | 1, 1 | 1.64 (61%) |
| **Tari Eason: más de 0.5 tapones** ⚠️ suplente | **65%** | 65% | 66% | 1.2 ± 1.1 | 8/10 | 17/29 | 2, 0, 0 | 1.45 (69%) |
| **Dominick Barlow: más de 0.5 robos+tapones** ⚠️ suplente | **65%** | 80% | 48% | 1.7 ± 1.4 | 10/10 | 10/11 | 6, 2 | 2.00 (50%) |
| **VJ Edgecombe: más de 20.5 pts+reb** | **64%** | 73% | 52% | 27.8 ± 7.5 | 3/10 | 11/28 | 18, 26, 16 | 1.83 (55%) |
| **VJ Edgecombe: más de 19.5 pts+ast** | **63%** | 71% | 52% | 25.5 ± 7.1 | 4/10 | 10/28 | 21, 28, 13 | 1.83 (55%) |

### Fichas de los jugadores destacados

#### Amen Thompson (bases/escoltas) vs Philadelphia 76ers

- Minutos esperados: **31.9** (± 6.2); 110 partidos en la base.
- sin Jabari Smith Jr. (4 partidos): 37.0 min vs 36.7 con él; pts +11%/min
- Su prop más probable hoy: **Amen Thompson: menos de 1.5 robos** (74%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Philadelphia 76ers contra bases/escoltas en robos: -12% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 0.8 robos?** (línea 1.5; 31.9 minutos esperados)

En corto:

- La pasó en 24 de 28 esta temporada (falló con 2, 2, 4, 2)
- Con 28+ minutos (hoy se esperan 32): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 12 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 16 de 22, con 1.0 de media (últimos 60 partidos)
- El rival es #27 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -12% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.6 balones por partido con él en pista y robó el 7%
- El rival es #29 de 30 en balones que pierde (#1 = el que más; 12.2 por partido)
- El rival no tiene a LeBron James (0.8 robos por partido), Joel Embiid (1.5 robos por partido)
- Minutos: 32 esperados (titular, ±6)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 31.9 esperados (titular, ±6.2).
- ✅ Forma: 0.2 en sus últimos 5, 0.9 esta temporada (28 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 10.3% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -12% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -12%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 3, 3 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jabari Smith Jr. (4 partidos): 37.0 min vs 36.7 con él; pts +11%/min.

- ⚠️ Alertas: minutos inestables.
- Robos **0.8** (por componentes 0.8 · por tasa por minuto y defensa rival 0.8): roba el 10.3% de las pérdidas del rival en pista × 11.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 32.3 | 32.5 | 38.1 | 36.7 |
| Robos | 0.2 | 0.7 | 0.9 | 1.6 | 2.3 |
| % de las pérdidas del rival que roba | 1.9% | 7.3% | 9.3% | 15.0% | 24.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +9%, vs defensa débil -1%; rebotes: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +5%; asistencias: vs defensa fuerte +1%, vs defensa media -2%, vs defensa débil +0%; triples: vs defensa fuerte -14%, vs defensa media +26%, vs defensa débil -11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 48% | 73% | 67% | 68% |
| pintura | 32% | 42% | 45% | 42% |
| media distancia | 8% | 31% | 41% | 40% |
| triple de esquina | 7% | 32% | 38% | 37% |
| triple frontal | 4% | 34% | 35% | 35% |

#### Jaylen Brown (bases/escoltas) vs Houston Rockets

- Minutos esperados: **30.3** (± 5.7); 95 partidos en la base.
- sin LeBron James (4 partidos): 35.5 min vs 31.9 con él
- sin Joel Embiid, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias -0%)
- sin Joel Embiid (6 partidos): 31.3 min vs 33.4 con él
- Su prop más probable hoy: **Jaylen Brown: más de 0.5 robos** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Houston Rockets contra bases/escoltas en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.4 robos?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 15 de 18 esta temporada (falló con 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 20 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 26+ minutos: 8 de 11, con 1.0 de media (últimos 60 partidos)
- El rival es #14 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 14%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- El rival no tiene a Jabari Smith Jr. (0.5 robos por partido)
- Minutos: 30 esperados (titular, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±5.7).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (18 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.8% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin LeBron James (4 partidos): 35.5 min vs 31.9 con él.
- ⚠️ sin Joel Embiid, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -4%, asistencias -0%).
- ⚠️ sin Joel Embiid (6 partidos): 31.3 min vs 33.4 con él.

- Robos **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): roba el 11.8% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.2 | 29.9 | 32.7 | 33.6 | 22.0 |
| Robos | 0.8 | 1.1 | 1.2 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 8.9% | 13.6% | 11.3% | 12.9% | 12.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +6%; rebotes: vs defensa fuerte -3%, vs defensa media +15%, vs defensa débil -10%; asistencias: vs defensa fuerte -8%, vs defensa media +4%, vs defensa débil +4%; triples: vs defensa fuerte +3%, vs defensa media -6%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 29% | 48% | 45% | 45% |
| bajo el aro | 23% | 67% | 67% | 67% |
| triple frontal | 22% | 33% | 35% | 33% |
| media distancia | 21% | 42% | 41% | 40% |
| triple de esquina | 5% | 39% | 38% | 38% |

#### Dean Wade (aleros/ala-pívots) vs Houston Rockets

- Minutos esperados: **31.7** (± 4.9); 87 partidos en la base.
- sin LeBron James (4 partidos): 31.0 min vs 24.7 con él; pts +7%/min, reb +7%/min, ast +33%/min
- sin Joel Embiid, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -1%, asistencias +15%)
- sin Joel Embiid (6 partidos): 29.5 min vs 24.4 con él
- Su prop más probable hoy: **Dean Wade: más de 0.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Houston Rockets contra aleros/ala-pívots en robos: +14% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.6 robos?** (línea 0.5; 31.7 minutos esperados)

En corto:

- La pasó en 10 de 17 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 2 de 5 en sus últimos 15
- Hoy juega más que de costumbre (32 min frente a 26): con 28+ minutos, esta temporada y la pasada, la pasó 12 de 20 (60%)
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 20 (últimos 40 partidos)
- El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +14% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.2 balones por partido con él en pista y robó el 7%
- El rival es #17 de 30 en balones que pierde (#1 = el que más; 13.9 por partido)
- El rival no tiene a Jabari Smith Jr. (0.5 robos por partido)
- Minutos: 32 esperados (suplente, ±5)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 31.7 esperados (suplente, ±4.9).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (17 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.6% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +14% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +14%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 0 (1 de 2 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ⚠️ sin LeBron James (4 partidos): 31.0 min vs 24.7 con él; pts +7%/min, reb +7%/min, ast +33%/min.
- ⚠️ sin Joel Embiid, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples -1%, asistencias +15%).
- ⚠️ sin Joel Embiid (6 partidos): 29.5 min vs 24.4 con él.

- ⚠️ Alertas: suplente.
- Robos **1.6** (por componentes 1.4 · por tasa por minuto y defensa rival 1.6): roba el 12.6% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.0 | 26.1 | 26.2 | 22.4 | 22.5 |
| Robos | 1.0 | 0.5 | 1.1 | 0.7 | 0.5 |
| % de las pérdidas del rival que roba | 11.4% | 6.9% | 14.3% | 11.4% | 6.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +13%, vs defensa débil -16%; rebotes: vs defensa fuerte +8%, vs defensa media -2%, vs defensa débil -11%; asistencias: vs defensa fuerte -2%, vs defensa media +13%, vs defensa débil -6%; triples: vs defensa fuerte -6%, vs defensa media +5%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 31% | 35% | 33% |
| triple de esquina | 30% | 44% | 38% | 38% |
| bajo el aro | 23% | 66% | 67% | 67% |
| pintura | 5% | 46% | 45% | 45% |
| media distancia | 3% | 40% | 41% | 40% |

#### Anfernee Simons (bases/escoltas) vs Houston Rockets

- Minutos esperados: **19.4** (± 5.2); 80 partidos en la base.
- sin LeBron James (6 partidos): 22.5 min vs 21.3 con él; pts +13%/min, reb -18%/min, ast +21%/min
- sin Joel Embiid, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias -3%)
- sin Joel Embiid (8 partidos): 19.4 min vs 22.3 con él
- Su prop más probable hoy: **Anfernee Simons: menos de 3.5 reb+ast** (69%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Houston Rockets contra bases/escoltas en reb+ast: -7% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 2.3 reb+ast?** (línea 3.5; 19.4 minutos esperados)

En corto:

- La pasó en 21 de 29 esta temporada (falló con 4, 5, 4, 5)
- Con 15+ minutos (hoy se esperan 19): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 13 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 15+ minutos: 13 de 22, con 3.4 de media (últimos 60 partidos)
- El rival es #30 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -10% frente a la media)
- El rival es #29 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #21 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 19.5 tiros fallados del rival y 19.9 de su equipo por partido; se queda el 5% y el 1%; el rival falla 44.6 tiros por partido (#30 de 30, #1 = el que más falla)
- El rival no tiene a Jabari Smith Jr. (8.4 reb+ast por partido)
- Su equipo no tiene a Joel Embiid: más tiros y balón para él
- Minutos: 19 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 19.4 esperados (suplente, ±5.2).
- ✅ Forma: 1.8 en sus últimos 5, 2.6 esta temporada (29 partidos), 4.9 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 0.8 = captura el 6.4% de los fallos del rival en pista × 45.4 fallos esperados del rival (liga 46.9) × 40% del partido; ofensivos 0.2 = 1.7% de los fallos de su equipo × 47.4.
- ➖ Cómo produce asistencias: asiste el 8.8% de las canastas de sus compañeros en pista × 12.1 canastas de compañeros esperadas (su equipo 39.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -10% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Jabari Smith Jr. (titular); +0.8% en esta estadística.
- ⚠️ sin LeBron James (6 partidos): 22.5 min vs 21.3 con él; pts +13%/min, reb -18%/min, ast +21%/min.
- ⚠️ sin Joel Embiid, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias -3%).
- ⚠️ sin Joel Embiid (8 partidos): 19.4 min vs 22.3 con él.

- ⚠️ Alertas: suplente, sin Joel Embiid: más tiros para él.
- Rebotes **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): defensivos 0.8 = captura el 6.4% de los fallos del rival en pista × 45.4 fallos esperados del rival (liga 46.9) × 40% del partido; ofensivos 0.2 = 1.7% de los fallos de su equipo × 47.4.
- Asistencias **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): asiste el 8.8% de las canastas de sus compañeros en pista × 12.1 canastas de compañeros esperadas (su equipo 39.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.6 | 20.4 | 21.5 | 24.6 | 17.5 |
| Rebotes | 1.4 | 1.1 | 1.5 | 2.4 | 1.0 |
| % de los fallos del rival que captura | 5.5% | 4.6% | 5.7% | 7.9% | 7.4% |
| % de los fallos de su equipo que captura | 2.2% | 1.0% | 1.4% | 2.1% | 0.0% |
| Asistencias | 0.4 | 0.9 | 1.1 | 2.5 | 0.0 |
| % de las canastas de compañeros que asiste | 3.0% | 6.1% | 6.6% | 13.3% | 0.0% |
| Pérdidas por jugada | 4.8% | 7.0% | 5.4% | 8.9% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +11%; rebotes: vs defensa fuerte -6%, vs defensa media +7%, vs defensa débil -1%; asistencias: vs defensa fuerte -27%, vs defensa media +35%, vs defensa débil +1%; triples: vs defensa fuerte -5%, vs defensa media +2%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 54% | 37% | 35% | 33% |
| pintura | 14% | 50% | 45% | 45% |
| media distancia | 13% | 42% | 41% | 40% |
| bajo el aro | 10% | 60% | 67% | 67% |
| triple de esquina | 9% | 40% | 38% | 38% |

#### Tari Eason (aleros/ala-pívots) vs Philadelphia 76ers

- Minutos esperados: **26.7** (± 5.4); 92 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Jabari Smith Jr. (5 partidos): 28.0 min vs 25.7 con él; ast +18%/min
- Su prop más probable hoy: **Tari Eason: más de 0.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Philadelphia 76ers contra aleros/ala-pívots en tapones: +5% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.2 tapones?** (línea 0.5; 26.7 minutos esperados)

En corto:

- La pasó en 17 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 23+ minutos (hoy se esperan 27): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 11 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 8 de 14, con 1.0 de media (últimos 60 partidos)
- El rival es #10 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de tapón (últimos 10): 27.1 tiros de 2 del rival por partido con él en pista; taponó el 5.5%
- El rival es #8 de 30 en tiros de 2 por partido (#1 = el que más; 53.6)
- El 46% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #18 de 30
- El rival no tiene a LeBron James (0.4 tapones por partido), Joel Embiid (1.4 tapones por partido)
- Minutos: 27 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 26.7 esperados (suplente, ±5.4).
- ✅ Forma: 1.6 en sus últimos 5, 1.0 esta temporada (29 partidos), 0.5 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 3.5% de los tiros de 2 del rival en pista × 54.0 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede +5% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Jabari Smith Jr. (5 partidos): 28.0 min vs 25.7 con él; ast +18%/min.

- ⚠️ Alertas: suplente, en el parte de lesiones.
- Tapones **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): tapona el 3.5% de los tiros de 2 del rival en pista × 54.0 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 23.9 | 24.1 | 26.6 | 26.0 |
| Tapones | 1.6 | 1.5 | 1.0 | 0.5 | 0.7 |
| % de los tiros de 2 del rival que tapona | 5.9% | 5.5% | 4.0% | 1.7% | 2.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -5%, vs defensa débil +16%; rebotes: vs defensa fuerte -6%, vs defensa media +3%, vs defensa débil +5%; asistencias: vs defensa fuerte +2%, vs defensa media -3%, vs defensa débil -1%; triples: vs defensa fuerte +4%, vs defensa media -21%, vs defensa débil +27%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 68% | 67% | 68% |
| triple de esquina | 23% | 40% | 38% | 37% |
| triple frontal | 19% | 31% | 35% | 35% |
| pintura | 18% | 33% | 45% | 42% |
| media distancia | 6% | 35% | 41% | 40% |

## Toronto Raptors @ Memphis Grizzlies

Diferencia esperada: Memphis Grizzlies por 6.5.

Parte de lesiones: Jakob Poeltl (Day-To-Day); Trayce Jackson-Davis (Out); Jamison Battle (Day-To-Day); Scottie Barnes (Out); Quinten Post (Out); Lawson Lovering (Day-To-Day); Cedric Coward (Day-To-Day); Jaylen Wells (Day-To-Day); Karim Lopez (Out); Kawhi Leonard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| TOR | RJ Barrett | 18.4 | 17.3 | -1% | 6.2 | -1.0" |
| MEM | Cam Spencer | 17.0 | 17.7 | +0% | 3.9 | +0.5" |
| TOR | Immanuel Quickley | 20.0 | 18.3 | +2% | 3.4 | -0.7" |
| MEM | Cedric Coward | 17.5 | 21.8 | -4% | 7.6 | -2.3" |
| TOR | Ja'Kobe Walter | 12.0 | 10.3 | +2% | 4.6 | +1.3" |
| TOR | Jamison Battle | 12.9 | 10.7 | -1% | 4.5 | -0.0" |
| MEM | Kris Murray | 6.6 | 5.8 | -3% | 4.4 | +0.7" |
| TOR | Jakob Poeltl | 12.2 | 13.4 | -0% | 8.1 | +0.5" |
| MEM | Ty Jerome | 20.4 | 17.6 | +0% | 3.2 | +2.5" |
| MEM | Cameron Boozer | 14.2 | 15.4 | -4% | 7.3 | +0.7" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Cam Spencer: más de 0.5 robos** | **69%** | 70% | 67% | 1.3 ± 1.1 | 8/10 | 18/31 | 2, 2 | 1.43 (70%) |
| **Kris Murray: más de 0.5 robos** | **67%** | 69% | 64% | 1.1 ± 1.1 | 8/10 | 16/27 | 0, 2 | 1.44 (69%) |
| **Cedric Coward: más de 0.5 robos** | **66%** | 67% | 65% | 1.1 ± 1.1 | 6/10 | 22/30 | 2, 1, 0 | 1.46 (68%) |
| **Ja'Kobe Walter: menos de 1.5 robos** ⚠️ suplente | **66%** | 67% | 65% | 1.2 ± 1.1 | 7/10 | 20/29 | 0, 2, 1 | 1.44 (69%) |
| **Jamal Shead: menos de 1.5 triples** | **64%** | 63% | 66% | 1.4 ± 1.2 | 8/10 | 23/29 | 4, 1, 2 | 1.44 (70%) |
| **Allen Graves: más de 0.5 triples** | **64%** | 63% | 65% | 1.1 ± 1.1 | 4/10 | 15/29 | 1 | 1.44 (69%) |
| **Jamison Battle: más de 1.5 triples** ⚠️ suplente | **63%** | 68% | 57% | 2.7 ± 1.8 | 6/10 | 16/27 | 5, 0, 0 | 1.65 (61%) |
| **Cameron Boozer: más de 9.5 reb+ast** | **63%** | 69% | 53% | 11.2 ± 3.8 | 9/10 | 16/17 | 15 | 1.77 (57%) |

### Fichas de los jugadores destacados

#### Cam Spencer (bases/escoltas) vs Toronto Raptors

- Minutos esperados: **32.5** (± 3.4); 99 partidos en la base.
- Su prop más probable hoy: **Cam Spencer: más de 0.5 robos** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra bases/escoltas en robos: -8% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.3 robos?** (línea 0.5; 32.5 minutos esperados)

En corto:

- La pasó en 18 de 31 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 7 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 4 de 5, con 1.6 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 8.7 balones por partido con él en pista y robó el 18%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- El rival no tiene a Scottie Barnes (1.2 robos por partido)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.4).
- ✅ Forma: 2.2 en sus últimos 5, 1.0 esta temporada (31 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.8% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -8% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 2 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.3** (por componentes 1.2 · por tasa por minuto y defensa rival 1.3): roba el 13.8% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.8 | 31.7 | 26.0 | 24.4 | 21.5 |
| Robos | 2.2 | 1.6 | 1.0 | 0.8 | 2.0 |
| % de las pérdidas del rival que roba | 22.0% | 18.4% | 13.6% | 10.0% | 26.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +16%; rebotes: vs defensa fuerte -3%, vs defensa media -18%, vs defensa débil +17%; asistencias: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +12%; triples: vs defensa fuerte -25%, vs defensa media +2%, vs defensa débil +27%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 44% | 35% | 35% |
| pintura | 24% | 50% | 45% | 44% |
| media distancia | 15% | 47% | 41% | 40% |
| bajo el aro | 8% | 67% | 67% | 68% |
| triple de esquina | 5% | 44% | 38% | 38% |

#### Kris Murray (aleros/ala-pívots) vs Toronto Raptors

- Minutos esperados: **27.8** (± 3.0); 86 partidos en la base.
- Su prop más probable hoy: **Kris Murray: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra aleros/ala-pívots en robos: -8% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.1 robos?** (línea 0.5; 27.8 minutos esperados)

En corto:

- La pasó en 16 de 27 esta temporada (falló con 0, 0, 0, 0)
- Con 24+ minutos (hoy se esperan 28): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 3 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 2 de 6, con 1.0 de media (últimos 60 partidos)
- El rival es #25 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 7.5 balones por partido con él en pista y robó el 13%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- El rival no tiene a Scottie Barnes (1.2 robos por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 27.8 esperados (titular, ±3.0).
- ✅ Forma: 0.8 en sus últimos 5, 1.0 esta temporada (27 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.6% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -8% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 2 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 14.6% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.8 | 27.7 | 19.9 | 21.8 | 13.5 |
| Robos | 0.8 | 1.0 | 1.0 | 0.8 | 1.0 |
| % de las pérdidas del rival que roba | 9.3% | 13.3% | 16.7% | 11.4% | 21.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -3%; rebotes: vs defensa fuerte -27%, vs defensa media +10%, vs defensa débil +19%; asistencias: vs defensa fuerte -37%, vs defensa media +4%, vs defensa débil +18%; triples: vs defensa fuerte +4%, vs defensa media +3%, vs defensa débil -12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 73% | 67% | 68% |
| triple de esquina | 35% | 28% | 38% | 38% |
| triple frontal | 15% | 29% | 35% | 35% |
| pintura | 8% | 42% | 45% | 44% |
| media distancia | 0% | 41% | 41% | 40% |

#### Cedric Coward (aleros/ala-pívots) vs Toronto Raptors

- Minutos esperados: **31.5** (± 3.9); 88 partidos en la base.
- en el parte de lesiones: day-to-day
- Su prop más probable hoy: **Cedric Coward: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Toronto Raptors contra aleros/ala-pívots en robos: -8% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.1 robos?** (línea 0.5; 31.5 minutos esperados)

En corto:

- La pasó en 22 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 5 de 6, con 1.5 de media (últimos 60 partidos)
- El rival es #25 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 9%
- El rival es #24 de 30 en balones que pierde (#1 = el que más; 12.7 por partido)
- El rival no tiene a Scottie Barnes (1.2 robos por partido)
- Minutos: 32 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.9).
- ✅ Forma: 1.2 en sus últimos 5, 1.3 esta temporada (30 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.8% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -8% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 12.8% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.0 | 31.3 | 29.6 | 26.0 | 28.0 |
| Robos | 1.2 | 0.8 | 1.3 | 0.6 | 1.0 |
| % de las pérdidas del rival que roba | 12.0% | 9.1% | 14.6% | 8.4% | 13.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +18%, vs defensa débil +3%; rebotes: vs defensa fuerte -10%, vs defensa media +4%, vs defensa débil +9%; asistencias: vs defensa fuerte -14%, vs defensa media -10%, vs defensa débil +20%; triples: vs defensa fuerte -9%, vs defensa media +11%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 39% | 35% | 35% |
| pintura | 26% | 47% | 45% | 44% |
| bajo el aro | 22% | 68% | 67% | 68% |
| triple de esquina | 9% | 31% | 38% | 38% |
| media distancia | 6% | 37% | 41% | 40% |

#### Ja'Kobe Walter (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **30.8** (± 3.0); 107 partidos en la base.
- sin Scottie Barnes, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +12%, asistencias -2%)
- Scottie Barnes ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Ja'Kobe Walter: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en robos: +7% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 robos?** (línea 1.5; 30.8 minutos esperados)

En corto:

- La pasó en 20 de 29 esta temporada (falló con 2, 2, 2, 3)
- Con 27+ minutos (hoy se esperan 31): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 27+ minutos: 7 de 10, con 1.2 de media (últimos 60 partidos)
- El rival es #8 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.8 balones por partido con él en pista y robó el 10%
- El rival es #6 de 30 en balones que pierde (#1 = el que más; 14.9 por partido)
- Minutos: 31 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 30.8 esperados (suplente, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (29 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.5% de las pérdidas del rival en pista × 16.6 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +7% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +12%, asistencias -2%).
- ⚠️ Scottie Barnes ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- ⚠️ Alertas: suplente.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.5% de las pérdidas del rival en pista × 16.6 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 31.2 | 31.4 | 21.6 | 24.3 |
| Robos | 1.2 | 1.1 | 1.1 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 11.1% | 10.2% | 11.2% | 14.7% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +10%, vs defensa débil -12%; rebotes: vs defensa fuerte -16%, vs defensa media +9%, vs defensa débil +6%; asistencias: vs defensa fuerte -13%, vs defensa media -20%, vs defensa débil +26%; triples: vs defensa fuerte -10%, vs defensa media +19%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 34% | 35% | 33% |
| triple de esquina | 27% | 41% | 38% | 40% |
| bajo el aro | 18% | 63% | 67% | 68% |
| pintura | 11% | 34% | 45% | 45% |
| media distancia | 4% | 42% | 41% | 42% |

#### Jamal Shead (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **26.5** (± 5.9); 114 partidos en la base.
- sin Scottie Barnes, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +14%, triples +19%, asistencias +9%)
- Scottie Barnes ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Jamal Shead: menos de 1.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.4 triples?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 23 de 29 esta temporada (falló con 2, 2, 3, 3)
- Con 23+ minutos (hoy se esperan 27): 5 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 11 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 23+ minutos: 8 de 16, con 1.9 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 31% de acierto); el rival es #28 de 30 en acierto que deja ahí (33%, liga 35%)
- Cómo tira (últimos 15): penetración 40% (36% de acierto), creado 29% (42% de acierto), recibe y tira 25% (27% de acierto); en penetración el rival es #21 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.4 triples intentados esperados al 31%
- Su equipo no tiene a Scottie Barnes: más tiros y balón para él
- Minutos: 27 esperados (titular, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 26.5 esperados (titular, ±5.9).
- ✅ Forma: 0.4 en sus últimos 5, 0.9 esta temporada (29 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.4 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede +4% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +0%; en su zona principal (triple) el rival concede 33% (liga 35%).
- ✅ Altura: mide 6'1", 1.7 pulgadas menos que los bases/escoltas del rival (-0.6% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 4, 1, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Scottie Barnes, la estrella de su equipo (11 partidos suyos sin él): más tiros y balón para él por minuto (puntos +14%, triples +19%, asistencias +9%).
- ⚠️ Scottie Barnes ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Kawhi Leonard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Scottie Barnes: más tiros para él.
- Triples **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): 4.4 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 25.2 | 23.7 | 23.6 | 25.0 |
| Triples anotados | 0.4 | 0.8 | 0.9 | 1.1 | 2.3 |
| Triples intentados | 2.6 | 2.9 | 3.1 | 3.5 | 5.0 |
| % triples | 15.4% | 27.6% | 28.6% | 32.3% | 46.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +3%, vs defensa media -13%, vs defensa débil +14%; rebotes: vs defensa fuerte -7%, vs defensa media +4%, vs defensa débil +2%; asistencias: vs defensa fuerte -12%, vs defensa media +5%, vs defensa débil +7%; triples: vs defensa fuerte -26%, vs defensa media -17%, vs defensa débil +43%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 31% | 35% | 33% |
| pintura | 23% | 37% | 45% | 45% |
| bajo el aro | 19% | 57% | 67% | 68% |
| triple de esquina | 10% | 34% | 38% | 40% |
| media distancia | 8% | 40% | 41% | 42% |

## Minnesota Timberwolves @ Milwaukee Bucks

Diferencia esperada: Minnesota Timberwolves por 11.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Caris LeVert (Out); Myles Turner (Out); Donte DiVincenzo (Out); Tyler Herro (Out); Terrence Shannon Jr. (Out); Jaime Jaquez Jr. (Out); Bones Hyland (Day-To-Day); Anthony Edwards (Out); Nate Ament (Day-To-Day); Joan Beringer (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIN | LaMelo Ball | 28.5 | 20.5 | +3% | 4.8 | +2.7" |
| MIN | Jaden McDaniels | 17.5 | 13.8 | +2% | 6.3 | +0.4" |
| MIN | Ayo Dosunmu | 20.9 | 17.3 | +3% | 3.8 | -0.3" |
| MIN | Jonathan Kuminga | 17.2 | 15.7 | +2% | 6.7 | -1.6" |
| MIN | Rudy Gobert | 12.0 | 11.3 | +2% | 11.3 | +1.3" |
| MIL | Kel'el Ware | 15.7 | 14.6 | -3% | 9.4 | -1.0" |
| MIL | Brayden Burries | 14.2 | 12.8 | -2% | 6.0 | -0.4" |
| MIL | Ryan Rollins | 16.2 | 15.8 | -2% | 4.3 | -1.4" |
| MIL | Kyle Kuzma | 13.7 | 13.3 | -3% | 4.9 | -0.6" |
| MIL | Pete Nance | 7.9 | 6.3 | -3% | 3.4 | +0.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **LaMelo Ball: menos de 1.5 robos** | **65%** | 67% | 62% | 1.2 ± 1.1 | 9/10 | 13/23 | 1, 2, 1, 0 | 1.49 (67%) |
| **Rudy Gobert: menos de 1.5 tapones** | **65%** | 67% | 63% | 1.2 ± 1.2 | 7/10 | 21/28 | 1, 1 | 1.48 (68%) |
| **Ayo Dosunmu: más de 0.5 robos** | **65%** | 64% | 65% | 1.0 ± 1.0 | 7/10 | 21/30 | 1, 2, 2, 2 | 1.42 (71%) |
| **Ousmane Dieng: menos de 1.5 triples** ⚠️ suplente | **64%** | 66% | 61% | 1.1 ± 1.1 | 8/10 | 15/21 | 0 | 1.54 (65%) |
| **LaMelo Ball: más de 3.5 triples** | **63%** | 69% | 54% | 5.2 ± 2.3 | 4/10 | 12/23 | 6, 2, 6, 2 | 1.74 (57%) |
| **Ayo Dosunmu: menos de 2.5 triples** | **63%** | 63% | 62% | 2.1 ± 1.6 | 8/10 | 20/30 | 1, 3, 0, 1 | 1.51 (66%) |
| **Kel'el Ware: menos de 1.5 triples** | **63%** | 64% | 61% | 1.2 ± 1.1 | 6/10 | 22/31 | 0, 1, 1 | 1.54 (65%) |
| **Ousmane Dieng: más de 6.5 puntos** ⚠️ suplente | **62%** | 69% | 52% | 9.2 ± 4.2 | 6/10 | 10/21 | 2 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### LaMelo Ball (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **35.1** (± 3.5); 93 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (6 partidos): 33.3 min vs 28.1 con él; pts +12%/min, reb -14%/min, ast +8%/min
- sin Anthony Edwards, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +1%, asistencias +1%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **LaMelo Ball: menos de 1.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 robos?** (línea 1.5; 35.1 minutos esperados)

En corto:

- La pasó en 13 de 23 esta temporada (falló con 2, 4, 2, 2)
- Con 31+ minutos (hoy se esperan 35): 6 de 6 en sus últimos 15
- Hoy juega más que de costumbre (35 min frente a 32): con 31+ minutos, esta temporada y la pasada, la pasó 18 de 19 (95%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 11 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 3 de 4, con 1.0 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.8 balones por partido con él en pista y robó el 8%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- El rival no tiene a Tyler Herro (0.7 robos por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 35.1 esperados (titular, ±3.5).
- ✅ Forma: 0.6 en sus últimos 5, 1.4 esta temporada (23 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.8% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 1, 0 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (6 partidos): 33.3 min vs 28.1 con él; pts +12%/min, reb -14%/min, ast +8%/min.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (19 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +1%, asistencias +1%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 13.8% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 31.7 | 29.5 | 27.8 | 28.8 |
| Robos | 0.6 | 0.8 | 1.4 | 1.2 | 1.0 |
| % de las pérdidas del rival que roba | 7.5% | 8.2% | 14.3% | 16.8% | 10.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media -2%, vs defensa débil +9%; rebotes: vs defensa fuerte +4%, vs defensa media +5%, vs defensa débil -9%; asistencias: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +10%; triples: vs defensa fuerte +5%, vs defensa media -8%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 52% | 37% | 35% | 36% |
| pintura | 21% | 44% | 45% | 43% |
| bajo el aro | 15% | 59% | 67% | 69% |
| triple de esquina | 7% | 37% | 38% | 39% |
| media distancia | 6% | 35% | 41% | 43% |

#### Rudy Gobert (pívots) vs Milwaukee Bucks

- Minutos esperados: **32.8** (± 6.9); 111 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (47 partidos): 31.3 min vs 30.8 con él; ast -17%/min
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, asistencias -2%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Rudy Gobert: menos de 1.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra pívots en tapones: -17% respecto a la media; ajuste por su historial contra defensas similares: -10%.

**¿Por qué 1.2 tapones?** (línea 1.5; 32.8 minutos esperados)

En corto:

- La pasó en 21 de 28 esta temporada (falló con 3, 3, 2, 3)
- Con 29+ minutos (hoy se esperan 33): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 17 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 14 de 18, con 1.0 de media (últimos 60 partidos)
- El rival es #29 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
- Oportunidades de tapón (últimos 10): 36.4 tiros de 2 del rival por partido con él en pista; taponó el 3.3%
- El rival es #25 de 30 en tiros de 2 por partido (#1 = el que más; 46.4)
- El 42% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #28 de 30
- El rival no tiene a Tyler Herro (0.3 tapones por partido)
- Minutos: 33 esperados (titular, ±7)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 32.8 esperados (titular, ±6.9).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (28 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 3.4% de los tiros de 2 del rival en pista × 49.6 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -17% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -17%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (47 partidos): 31.3 min vs 30.8 con él; ast -17%/min.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, asistencias -2%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Tapones **1.2** (por componentes 1.4 · por tasa por minuto y defensa rival 1.1): tapona el 3.4% de los tiros de 2 del rival en pista × 49.6 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 32.3 | 30.5 | 31.2 | 35.0 |
| Tapones | 1.4 | 1.2 | 1.0 | 1.6 | 1.0 |
| % de los tiros de 2 del rival que tapona | 4.1% | 3.3% | 3.1% | 4.4% | 2.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +4%, vs defensa débil +4%; rebotes: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +7%; asistencias: vs defensa fuerte -10%, vs defensa media -12%, vs defensa débil +17%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 81% | 66% | 67% | 69% |
| pintura | 16% | 39% | 45% | 43% |
| triple frontal | 2% | 28% | 35% | 36% |
| media distancia | 1% | 38% | 41% | 43% |
| triple de esquina | 0% | 36% | 38% | 39% |

#### Ayo Dosunmu (bases/escoltas) vs Milwaukee Bucks

- Minutos esperados: **34.3** (± 6.2); 106 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Terrence Shannon Jr. (18 partidos): 31.7 min vs 30.5 con él; reb -13%/min, ast +17%/min
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +3%, asistencias +2%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Ayo Dosunmu: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra bases/escoltas en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 robos?** (línea 0.5; 34.3 minutos esperados)

En corto:

- La pasó en 21 de 30 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 9 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 5 de 6, con 1.3 de media (últimos 60 partidos)
- El rival es #13 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 11%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- El rival no tiene a Tyler Herro (0.7 robos por partido)
- Minutos: 34 esperados (titular, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ❌ Minutos: 34.3 esperados (titular, ±6.2).
- ✅ Forma: 0.8 en sus últimos 5, 1.2 esta temporada (30 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.0% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 2, 2 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Terrence Shannon Jr. (18 partidos): 31.7 min vs 30.5 con él; reb -13%/min, ast +17%/min.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples +3%, asistencias +2%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: minutos inestables.
- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 12.0% de las pérdidas del rival en pista × 15.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.4 | 35.0 | 33.1 | 27.5 | 26.5 |
| Robos | 0.8 | 1.0 | 1.2 | 0.9 | 1.8 |
| % de las pérdidas del rival que roba | 10.5% | 10.9% | 11.9% | 12.0% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -14%, vs defensa débil +8%; rebotes: vs defensa fuerte -12%, vs defensa media -15%, vs defensa débil +25%; asistencias: vs defensa fuerte +10%, vs defensa media -10%, vs defensa débil -1%; triples: vs defensa fuerte -9%, vs defensa media -3%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 38% | 67% | 67% | 69% |
| triple frontal | 27% | 43% | 35% | 36% |
| pintura | 21% | 38% | 45% | 43% |
| triple de esquina | 10% | 38% | 38% | 39% |
| media distancia | 4% | 45% | 41% | 43% |

#### Ousmane Dieng (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **23.2** (± 5.2); 76 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Tyler Herro, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +5%)
- Tyler Herro ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe
- Su prop más probable hoy: **Ousmane Dieng: menos de 1.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en triples: -7% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.1 triples?** (línea 1.5; 23.2 minutos esperados)

En corto:

- La pasó en 15 de 21 esta temporada (falló con 2, 3, 3, 2)
- Con 19+ minutos (hoy se esperan 23): 4 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 13 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 19+ minutos: 11 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #28 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -12% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 33% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 35% (44% de acierto), penetración 32% (59% de acierto), creado 27% (40% de acierto); en recibe y tira el rival es #23 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 34%
- El rival no tiene a Terrence Shannon Jr. (1.8 triples por partido)
- Su equipo no tiene a Tyler Herro: más tiros y balón para él
- Minutos: 23 esperados (suplente, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 23.2 esperados (suplente, ±5.2).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (21 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 5.4 por 36'; el rival concede -9% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede -12% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -7%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Terrence Shannon Jr. (titular); +1.7% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tyler Herro, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +5%).
- ⚠️ Tyler Herro ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los suplentes suelen jugar +3% de minutos si se rompe.

- ⚠️ Alertas: suplente, sin Tyler Herro: más tiros para él.
- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.4 triples intentados (su ritmo 5.4 por 36'; el rival concede -9% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 22.0 | 17.7 | 19.7 | 4.0 |
| Triples anotados | 0.6 | 0.9 | 0.9 | 1.1 | 0.0 |
| Triples intentados | 2.6 | 3.0 | 2.6 | 3.3 | 1.0 |
| % triples | 23.1% | 30.0% | 34.5% | 34.6% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -6%, vs defensa débil +2%; rebotes: vs defensa fuerte -0%, vs defensa media -6%, vs defensa débil +9%; asistencias: vs defensa fuerte -15%, vs defensa media +10%, vs defensa débil +6%; triples: vs defensa fuerte -25%, vs defensa media -12%, vs defensa débil +53%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 33% | 35% | 34% |
| pintura | 21% | 43% | 45% | 42% |
| bajo el aro | 18% | 69% | 67% | 64% |
| media distancia | 13% | 41% | 41% | 39% |
| triple de esquina | 8% | 43% | 38% | 38% |

#### Kel'el Ware (pívots) vs Minnesota Timberwolves

- Minutos esperados: **29.0** (± 3.7); 105 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Tyler Herro, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +13%, triples +1%, asistencias +1%)
- Tyler Herro ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe
- Su prop más probable hoy: **Kel'el Ware: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Minnesota Timberwolves contra pívots en triples: -0% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 triples?** (línea 1.5; 29.0 minutos esperados)

En corto:

- La pasó en 22 de 31 esta temporada (falló con 2, 2, 3, 2)
- Con 25+ minutos (hoy se esperan 29): 5 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 7 de 11 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 2 de 5, con 1.6 de media (últimos 60 partidos)
- El rival es #14 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Su zona principal es triple frontal (26% de sus tiros, 32% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 34% (36% de acierto), corte 19% (74% de acierto), palmeo 17% (43% de acierto); en recibe y tira el rival es #23 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 34%
- El rival no tiene a Terrence Shannon Jr. (1.8 triples por partido)
- Su equipo no tiene a Tyler Herro: más tiros y balón para él
- Minutos: 29 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 29.0 esperados (titular, ±3.7).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (31 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 4.5 por 36'; el rival concede -9% de triples en su reparto) × 34% esperado.
- ➖ Defensa: el rival concede +1% de triples por minuto a pívots (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 1, 1 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Terrence Shannon Jr. (titular); +1.7% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Tyler Herro, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +13%, triples +1%, asistencias +1%).
- ⚠️ Tyler Herro ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaime Jaquez Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ partido desigual (no favorito por 11.5): los titulares suelen jugar -3% de minutos si se rompe.

- ⚠️ Alertas: sin Tyler Herro: más tiros para él.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.4 triples intentados (su ritmo 4.5 por 36'; el rival concede -9% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 29.9 | 23.1 | 22.5 | 24.7 |
| Triples anotados | 1.2 | 1.2 | 0.9 | 1.2 | 0.7 |
| Triples intentados | 3.8 | 3.8 | 3.0 | 3.1 | 3.0 |
| % triples | 31.6% | 31.6% | 30.9% | 39.0% | 22.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +4%, vs defensa débil +13%; rebotes: vs defensa fuerte -4%, vs defensa media +0%, vs defensa débil +5%; asistencias: vs defensa fuerte -1%, vs defensa media +11%, vs defensa débil -7%; triples: vs defensa fuerte -13%, vs defensa media -4%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 48% | 67% | 67% | 64% |
| triple frontal | 26% | 32% | 35% | 34% |
| pintura | 15% | 38% | 45% | 42% |
| triple de esquina | 8% | 44% | 38% | 38% |
| media distancia | 3% | 41% | 41% | 39% |

## Oklahoma City Thunder @ New Orleans Pelicans

Diferencia esperada: Oklahoma City Thunder por 2.5.

Parte de lesiones: Alex Caruso (Out); Zion Williamson (Out); Jaylin Williams (Day-To-Day); Jalen Williams (Out); Bennedict Mathurin (Out); Ajay Mitchell (Out); Karlo Matkovic (Out); Thomas Sorber (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NO | Jeremiah Fears | 21.7 | 13.3 | -4% | 4.7 | -2.0" |
| OKC | Shai Gilgeous-Alexander | 31.9 | 28.7 | +4% | 4.0 | +1.9" |
| NO | Michael Porter Jr. | 20.8 | 20.4 | -2% | 7.5 | +1.9" |
| NO | Jalen Green | 17.4 | 15.6 | -3% | 4.2 | -1.0" |
| OKC | Jared McCain | 16.9 | 17.8 | +4% | 3.3 | -1.1" |
| OKC | Isaiah Hartenstein | 12.7 | 9.4 | +5% | 12.0 | +2.0" |
| OKC | Kenrich Williams | 13.6 | 9.6 | +4% | 4.9 | +2.9" |
| OKC | Aday Mara | 14.7 | 14.0 | +5% | 8.7 | +5.0" |
| NO | Saddiq Bey | 11.9 | 11.4 | -2% | 5.0 | -0.1" |
| NO | Derik Queen | 12.4 | 8.8 | -6% | 6.7 | -4.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Yves Missi: menos de 1.5 tapones** | **70%** | 74% | 65% | 1.0 ± 1.0 | 8/10 | 14/19 | 0, 4, 1, 2 | 1.44 (69%) |
| **Yves Missi: menos de 14.5 pts+reb** | **67%** | 77% | 52% | 11.1 ± 4.1 | 8/10 | 14/19 | 11, 15, 8, 13 | 1.80 (56%) |
| **Jalen Green: más de 0.5 robos** | **66%** | 67% | 65% | 1.0 ± 1.0 | 9/10 | 19/28 | 0, 4, 1, 2, 1 | 1.46 (69%) |
| **Jeremiah Fears: menos de 1.5 robos** | **65%** | 65% | 64% | 1.3 ± 1.6 | 8/10 | 20/31 | 0, 3, 0, 0 | 1.44 (69%) |
| **Michael Porter Jr.: más de 2.5 triples** | **64%** | 68% | 59% | 3.6 ± 1.9 | 8/10 | 20/28 | 6, 6, 1 | 1.60 (62%) |
| **Saddiq Bey: menos de 17.5 pts+ast** ⚠️ suplente | **63%** | 71% | 50% | 14.1 ± 6.1 | 8/10 | 19/31 | 24, 21, 2 | 2.00 (50%) |
| **Shai Gilgeous-Alexander: menos de 1.5 robos** | **63%** | 62% | 64% | 1.3 ± 1.2 | 5/10 | 19/28 | 0, 0, 3, 1 | 1.46 (69%) |
| **Michael Porter Jr.: más de 0.5 robos** | **61%** | 60% | 63% | 0.8 ± 0.9 | 7/10 | 20/28 | 0, 1, 2 | 1.51 (66%) |

### Fichas de los jugadores destacados

#### Yves Missi (pívots) vs Oklahoma City Thunder

- Minutos esperados: **19.3** (± 3.0); 83 partidos en la base.
- sin Zion Williamson, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -6%, asistencias +6%)
- sin Zion Williamson (12 partidos): 17.5 min vs 20.2 con él
- Su prop más probable hoy: **Yves Missi: menos de 1.5 tapones** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra pívots en tapones: -17% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.0 tapones?** (línea 1.5; 19.3 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 2, 2, 2, 4)
- Con 15+ minutos (hoy se esperan 19): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 15+ minutos: 14 de 20, con 1.4 de media (últimos 60 partidos)
- El rival es #28 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -17% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de tapón (últimos 10): 18.8 tiros de 2 del rival por partido con él en pista; taponó el 4.8%
- El rival es #7 de 30 en tiros de 2 por partido (#1 = el que más; 53.7)
- El 43% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #26 de 30
- El rival no tiene a Ajay Mitchell (0.2 tapones por partido)
- Minutos: 19 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 19.3 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.2 esta temporada (19 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 5.7% de los tiros de 2 del rival en pista × 52.3 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -17% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -17%.
- ✅ Altura: mide 6'11", 2.4 pulgadas menos que los pívots del rival (-1.8% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 4, 1, 2 (2 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Zion Williamson, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -6%, asistencias +6%).
- ⚠️ sin Zion Williamson (12 partidos): 17.5 min vs 20.2 con él.

- Tapones **1.0** (por componentes 1.2 · por tasa por minuto y defensa rival 0.9): tapona el 5.7% de los tiros de 2 del rival en pista × 52.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.6 | 17.9 | 20.6 | 19.6 | 22.0 |
| Tapones | 1.0 | 0.9 | 1.2 | 1.6 | 1.8 |
| % de los tiros de 2 del rival que tapona | 4.6% | 4.8% | 5.6% | 7.8% | 9.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -6%, vs defensa débil +5%; rebotes: vs defensa fuerte -9%, vs defensa media +2%, vs defensa débil +8%; asistencias: vs defensa fuerte +10%, vs defensa media -0%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 73% | 60% | 67% | 62% |
| pintura | 24% | 33% | 45% | 41% |
| media distancia | 2% | 36% | 41% | 40% |
| triple frontal | 1% | 34% | 35% | 36% |
| triple de esquina | 0% | 38% | 38% | 39% |

#### Jalen Green (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **31.2** (± 3.0); 66 partidos en la base.
- sin Zion Williamson, la estrella de su equipo (0 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +4%, asistencias +6%)
- Su prop más probable hoy: **Jalen Green: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en robos: -12% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.0 robos?** (línea 0.5; 31.2 minutos esperados)

En corto:

- La pasó en 19 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 10 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 9 de 13, con 1.3 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -12% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 13%
- El rival es #30 de 30 en balones que pierde (#1 = el que más; 11.8 por partido)
- El rival no tiene a Ajay Mitchell (0.9 robos por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.2 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (28 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.5% de las pérdidas del rival en pista × 12.0 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -12% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -12%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 4, 1, 2, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Zion Williamson, la estrella de su equipo (0 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +4%, asistencias +6%).

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): roba el 12.5% de las pérdidas del rival en pista × 12.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 29.8 | 28.2 | 27.9 | 36.4 |
| Robos | 1.2 | 1.2 | 1.0 | 1.2 | 1.6 |
| % de las pérdidas del rival que roba | 12.2% | 12.6% | 11.9% | 13.6% | 19.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media -3%, vs defensa débil +16%; rebotes: vs defensa fuerte -4%, vs defensa media +4%, vs defensa débil +0%; asistencias: vs defensa fuerte +5%, vs defensa media +6%, vs defensa débil -14%; triples: vs defensa fuerte -14%, vs defensa media -4%, vs defensa débil +16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 29% | 35% | 36% |
| bajo el aro | 26% | 62% | 67% | 62% |
| pintura | 17% | 39% | 45% | 41% |
| media distancia | 16% | 43% | 41% | 40% |
| triple de esquina | 9% | 39% | 38% | 39% |

#### Jeremiah Fears (bases/escoltas) vs Oklahoma City Thunder

- Minutos esperados: **35.4** (± 4.8); 110 partidos en la base.
- sin Zion Williamson, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +26%, triples +11%, asistencias -12%)
- sin Zion Williamson (22 partidos): 30.1 min vs 26.5 con él
- Su prop más probable hoy: **Jeremiah Fears: menos de 1.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Oklahoma City Thunder contra bases/escoltas en robos: -12% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.3 robos?** (línea 1.5; 35.4 minutos esperados)

En corto:

- La pasó en 20 de 31 esta temporada (falló con 6, 2, 6, 3)
- Con 31+ minutos (hoy se esperan 35): 4 de 9 en sus últimos 15
- Hoy juega más que de costumbre (35 min frente a 31): con 31+ minutos, esta temporada y la pasada, la pasó 9 de 22 (41%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 2 de 8, con 1.9 de media (últimos 60 partidos)
- El rival es #28 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -12% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 8.4 balones por partido con él en pista y robó el 11%
- El rival es #30 de 30 en balones que pierde (#1 = el que más; 11.8 por partido)
- El rival no tiene a Ajay Mitchell (0.9 robos por partido)
- Minutos: 35 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 35.4 esperados (titular, ±4.8).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (31 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.8% de las pérdidas del rival en pista × 12.0 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -12% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -12%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 3, 0, 0 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Zion Williamson, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +26%, triples +11%, asistencias -12%).
- ⚠️ sin Zion Williamson (22 partidos): 30.1 min vs 26.5 con él.

- Robos **1.3** (por componentes 1.3 · por tasa por minuto y defensa rival 1.3): roba el 14.8% de las pérdidas del rival en pista × 12.0 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 30.9 | 30.9 | 25.8 | 26.8 |
| Robos | 1.4 | 0.9 | 1.3 | 1.2 | 0.8 |
| % de las pérdidas del rival que roba | 15.2% | 10.7% | 14.5% | 15.7% | 9.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -0%, vs defensa débil +2%; rebotes: vs defensa fuerte -14%, vs defensa media -1%, vs defensa débil +13%; asistencias: vs defensa fuerte -13%, vs defensa media +2%, vs defensa débil +12%; triples: vs defensa fuerte -22%, vs defensa media -2%, vs defensa débil +26%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 37% | 57% | 67% | 62% |
| triple frontal | 26% | 30% | 35% | 36% |
| pintura | 23% | 38% | 45% | 41% |
| media distancia | 11% | 32% | 41% | 40% |
| triple de esquina | 3% | 41% | 38% | 39% |

#### Michael Porter Jr. (aleros/ala-pívots) vs Oklahoma City Thunder

- Minutos esperados: **32.5** (± 3.4); 76 partidos en la base.
- sin Zion Williamson, la estrella de su equipo (0 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +4%, asistencias +6%)
- Su prop más probable hoy: **Michael Porter Jr.: más de 2.5 triples** (64%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Oklahoma City Thunder contra aleros/ala-pívots en triples: +9% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 3.6 triples?** (línea 2.5; 32.5 minutos esperados)

En corto:

- La pasó en 20 de 28 esta temporada (falló con 2, 0, 2, 0)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 5 de 10 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 13 de 16, con 4.1 de media (últimos 60 partidos)
- El rival es #1 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +16% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (45% de sus tiros, 37% de acierto); el rival es #9 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 37% (43% de acierto), creado 33% (39% de acierto), penetración 18% (54% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 8.9 triples intentados esperados al 38%
- El rival no tiene a Ajay Mitchell (1.3 triples por partido)
- Su equipo no tiene a Zion Williamson: más tiros y balón para él
- Minutos: 33 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 32.5 esperados (titular, ±3.4).
- ➖ Forma: 2.4 en sus últimos 5, 3.2 esta temporada (28 partidos), 3.4 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 8.9 triples intentados (su ritmo 8.8 por 36'; el rival concede +8% de triples en su reparto) × 38% esperado.
- ✅ Defensa: el rival concede +16% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +9%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'10", 1.9 pulgadas más que los aleros/ala-pívots del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 6, 6, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Ajay Mitchell (titular); +1.7% en esta estadística.
- ⚠️ sin Zion Williamson, la estrella de su equipo (0 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +4%, asistencias +6%).

- Triples **3.6** (por componentes 3.4 · por tasa por minuto y defensa rival 3.5): 8.9 triples intentados (su ritmo 8.8 por 36'; el rival concede +8% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 34.3 | 33.4 | 32.6 | 39.0 |
| Triples anotados | 2.4 | 3.5 | 3.2 | 3.4 | 4.3 |
| Triples intentados | 9.0 | 9.3 | 8.4 | 9.5 | 11.7 |
| % triples | 26.7% | 37.6% | 37.9% | 36.0% | 37.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -4%, vs defensa débil +10%; rebotes: vs defensa fuerte -8%, vs defensa media +1%, vs defensa débil +8%; asistencias: vs defensa fuerte -18%, vs defensa media +9%, vs defensa débil +15%; triples: vs defensa fuerte -18%, vs defensa media +3%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 37% | 35% | 36% |
| bajo el aro | 21% | 75% | 67% | 62% |
| media distancia | 13% | 39% | 41% | 40% |
| pintura | 12% | 43% | 45% | 41% |
| triple de esquina | 9% | 35% | 38% | 39% |

#### Saddiq Bey (aleros/ala-pívots) vs Oklahoma City Thunder

- Minutos esperados: **24.0** (± 4.7); 100 partidos en la base.
- sin Zion Williamson, la estrella de su equipo (18 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -15%, asistencias +11%)
- sin Zion Williamson (18 partidos): 31.1 min vs 30.4 con él
- Su prop más probable hoy: **Saddiq Bey: menos de 17.5 pts+ast** (63%). Con 80% de probabilidad: más de 8.5 / menos de 19.5.
- Defensa de Oklahoma City Thunder contra aleros/ala-pívots en pts+ast: -2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 14.1 pts+ast?** (línea 17.5; 24.0 minutos esperados)

En corto:

- La pasó en 19 de 31 esta temporada (falló con 18, 23, 24, 24)
- Con 20+ minutos (hoy se esperan 24): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 9 de 19, con 18.3 de media (últimos 60 partidos)
- El rival es #22 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (31% de sus tiros, 33% de acierto); el rival es #9 de 30 en acierto que deja ahí (36%, liga 35%)
- Su segunda zona es bajo el aro (24% de sus tiros, 62% de acierto); el rival es #30 de 30 en acierto que deja ahí (62%, liga 67%)
- El rival es #19 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; -3% frente a la media)
- Puntería: en sus últimos 10 metió el 98% de las canastas esperadas por sus tipos de tiro
- Cómo tira (últimos 15): recibe y tira 43% (29% de acierto), creado 22% (33% de acierto), penetración 22% (57% de acierto); en recibe y tira el rival es #14 de 30 en lo que deja (#1 = el que más; 1.08 puntos por tiro frente a 1.07 de media)
- Oportunidades: 9.9 tiros de campo y 2.3 libres esperados (1.01 puntos por tiro)
- Transición: el rival concede 12.6 puntos por partido al contraataque (#21 de 30, #1 = el que más); él anota 1.9 así por partido (ajuste aplicado -1.8%)
- El rival no tiene a Ajay Mitchell (21.9 pts+ast por partido)
- Su equipo no tiene a Zion Williamson: más tiros y balón para él
- Minutos: 24 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 24.0 esperados (suplente, ±4.7).
- ✅ Forma: 12.4 en sus últimos 5, 16.4 esta temporada (31 partidos), 21.3 la temporada pasada (línea 17.5).
- ➖ Cómo produce puntos: 9.9 tiros de campo (su ritmo 14.7 por 36'; el rival concede -0% de tiros) × 1.01 puntos por tiro [triple frontal 31% de sus tiros al 33% (rival concede 36%, liga 35%); bajo el aro 24% de sus tiros al 62% (rival concede 62%, liga 67%); pintura 22% de sus tiros al 44% (rival concede 41%, liga 45%); triple de esquina 15% de sus tiros al 40% (rival concede 39%, liga 38%)] + 2.3 tiros libres × 83%.
- ➖ Cómo produce asistencias: asiste el 11.6% de las canastas de sus compañeros en pista × 15.0 canastas de compañeros esperadas (su equipo 38.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de puntos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 24, 21, 2 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Ajay Mitchell (titular); +1.6% en esta estadística.
- ⚠️ sin Zion Williamson, la estrella de su equipo (18 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -15%, asistencias +11%).
- ⚠️ sin Zion Williamson (18 partidos): 31.1 min vs 30.4 con él.

- ⚠️ Alertas: suplente, sin Zion Williamson: más tiros para él.
- Puntos **11.9** (por componentes 11.9 · por tasa por minuto y defensa rival 11.7): 9.9 tiros de campo (su ritmo 14.7 por 36'; el rival concede -0% de tiros) × 1.01 puntos por tiro [triple frontal 31% de sus tiros al 33% (rival concede 36%, liga 35%); bajo el aro 24% de sus tiros al 62% (rival concede 62%, liga 67%); pintura 22% de sus tiros al 44% (rival concede 41%, liga 45%); triple de esquina 15% de sus tiros al 40% (rival concede 39%, liga 38%)] + 2.3 tiros libres × 83%.
- Asistencias **2.2** (por componentes 1.9 · por tasa por minuto y defensa rival 2.1): asiste el 11.6% de las canastas de sus compañeros en pista × 15.0 canastas de compañeros esperadas (su equipo 38.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.6 | 24.9 | 28.6 | 31.4 | 29.7 |
| Puntos | 11.4 | 11.4 | 14.1 | 17.9 | 13.0 |
| Tiros de campo intentados | 9.4 | 9.3 | 11.6 | 13.6 | 12.3 |
| % tiros de campo | 46.8% | 41.9% | 41.2% | 45.2% | 35.1% |
| Triples intentados | 4.8 | 5.3 | 5.9 | 5.7 | 6.0 |
| % triples | 37.5% | 37.7% | 34.4% | 36.4% | 38.9% |
| Tiros libres intentados | 1.0 | 1.8 | 2.9 | 4.2 | 2.0 |
| % tiros libres | 80.0% | 88.9% | 84.6% | 84.5% | 100.0% |
| Jugadas que usa por 36 min | 16.3 | 15.6 | 17.2 | 18.8 | 16.8 |
| Asistencias | 1.0 | 1.6 | 2.4 | 2.6 | 2.7 |
| % de las canastas de compañeros que asiste | 6.7% | 9.0% | 11.7% | 11.1% | 13.3% |
| Pérdidas por jugada | 3.9% | 6.5% | 5.7% | 5.7% | 4.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +7%; rebotes: vs defensa fuerte -12%, vs defensa media -3%, vs defensa débil +28%; asistencias: vs defensa fuerte +7%, vs defensa media -9%, vs defensa débil -0%; triples: vs defensa fuerte -7%, vs defensa media -0%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 33% | 35% | 36% |
| bajo el aro | 24% | 62% | 67% | 62% |
| pintura | 22% | 44% | 45% | 41% |
| triple de esquina | 15% | 40% | 38% | 39% |
| media distancia | 8% | 37% | 41% | 40% |

## Indiana Pacers @ Phoenix Suns

Diferencia esperada: Phoenix Suns por 2.5.

Parte de lesiones: T.J. McConnell (Day-To-Day); Kelly Oubre Jr. (Day-To-Day); Dillon Brooks (Out); Ivica Zubac (Day-To-Day); Miles Bridges (Day-To-Day); Collin Gillespie (Out); Mark Williams (Out); Koa Peat (Out); Braden Smith (Day-To-Day); Johnny Furphy (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHX | Devin Booker | 30.1 | 29.8 | +2% | 4.3 | +0.2" |
| IND | Andrew Nembhard | 14.8 | 9.5 | +1% | 3.0 | +0.4" |
| PHX | Miles Bridges | 17.5 | 18.0 | +1% | 6.9 | -0.8" |
| IND | Pascal Siakam | 21.6 | 21.5 | -3% | 5.1 | +0.0" |
| IND | Aaron Nesmith | 14.6 | 17.4 | +0% | 4.0 | +1.4" |
| IND | Kelly Oubre Jr. | 14.5 | 15.3 | +0% | 4.2 | +4.4" |
| IND | Ivica Zubac | 13.2 | 13.6 | +2% | 11.0 | -1.9" |
| PHX | Dejounte Murray | 13.5 | 10.3 | +2% | 4.2 | -0.8" |
| PHX | Khaman Maluach | 9.6 | 7.7 | +4% | 8.4 | +1.8" |
| PHX | Oso Ighodaro | 8.1 | 3.9 | +1% | 5.7 | +3.2" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Dejounte Murray: menos de 1.5 triples** | **71%** | 77% | 64% | 0.9 ± 1.0 | 9/10 | 14/16 | 2 | 1.47 (68%) |
| **Dejounte Murray: menos de 1.5 robos** | **65%** | 67% | 61% | 1.2 ± 1.1 | 8/10 | 10/16 | 2 | 1.53 (66%) |
| **Khaman Maluach: más de 0.5 tapones** | **64%** | 64% | 64% | 1.2 ± 1.2 | 5/10 | 18/29 | 0, 1 | 1.49 (67%) |
| **Andrew Nembhard: más de 0.5 robos** | **64%** | 63% | 65% | 0.9 ± 1.0 | 9/10 | 17/25 | 1, 0 | 1.44 (70%) |
| **Aaron Nesmith: menos de 2.5 triples** | **61%** | 61% | 61% | 2.2 ± 1.6 | 4/10 | 17/26 | 1 | 1.54 (65%) |
| **Miles Bridges: más de 0.5 robos** | **60%** | 61% | 58% | 0.9 ± 1.0 | 8/10 | 19/29 | 0, 2, 1, 1 | 1.60 (63%) |
| **Devin Booker: más de 0.5 robos** | **60%** | 62% | 56% | 1.0 ± 1.0 | 6/10 | 18/29 | 1, 0 | 1.69 (59%) |
| **Aaron Nesmith: menos de 4.5 rebotes** | **59%** | 62% | 56% | 4.0 ± 2.1 | 6/10 | 19/26 | 3 | 1.68 (60%) |

### Fichas de los jugadores destacados

#### Dejounte Murray (bases/escoltas) vs Indiana Pacers

- Minutos esperados: **26.4** (± 5.2); 30 partidos en la base.
- sin Dillon Brooks, la estrella de su equipo (2 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -2%, asistencias +5%)
- Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dejounte Murray: menos de 1.5 triples** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 0.9 triples?** (línea 1.5; 26.4 minutos esperados)

En corto:

- La pasó en 14 de 16 esta temporada (falló con 2, 2)
- Con 22+ minutos (hoy se esperan 26): 11 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 10 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 6 de 8, con 0.8 de media (últimos 60 partidos)
- El rival es #20 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (22% de sus tiros, 30% de acierto); el rival es #25 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 40% (54% de acierto), creado 34% (31% de acierto), recibe y tira 18% (31% de acierto); en penetración el rival es #11 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.3 triples intentados esperados al 31%
- Su equipo no tiene a Dillon Brooks: más tiros y balón para él
- Minutos: 26 esperados (titular, ±5)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 26.4 esperados (titular, ±5.2).
- ✅ Forma: 0.8 en sus últimos 5, 0.8 esta temporada (16 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.7 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Dillon Brooks, la estrella de su equipo (2 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples -2%, asistencias +5%).
- ⚠️ Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Dillon Brooks: más tiros para él.
- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): 3.3 triples intentados (su ritmo 4.7 por 36'; el rival concede -5% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 24.5 | 28.4 | 27.9 | 34.0 |
| Triples anotados | 0.8 | 0.8 | 0.8 | 1.4 | 2.0 |
| Triples intentados | 4.0 | 2.9 | 3.1 | 4.4 | 5.0 |
| % triples | 20.0% | 27.6% | 26.5% | 30.6% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -8%, vs defensa débil +6%; rebotes: vs defensa fuerte +13%, vs defensa media -20%, vs defensa débil +0%; asistencias: vs defensa fuerte -0%, vs defensa media -6%, vs defensa débil +10%; triples: vs defensa fuerte -32%, vs defensa media +30%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 28% | 42% | 45% | 48% |
| bajo el aro | 25% | 64% | 67% | 67% |
| triple frontal | 22% | 30% | 35% | 34% |
| media distancia | 17% | 48% | 41% | 42% |
| triple de esquina | 8% | 33% | 38% | 40% |

#### Khaman Maluach (pívots) vs Indiana Pacers

- Minutos esperados: **24.1** (± 3.9); 78 partidos en la base.
- sin Dillon Brooks, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +40%, asistencias -15%)
- sin Dillon Brooks (23 partidos): 13.5 min vs 13.1 con él
- Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Khaman Maluach: más de 0.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra pívots en tapones: -3% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.2 tapones?** (línea 0.5; 24.1 minutos esperados)

En corto:

- La pasó en 18 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 5 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 20+ minutos: 3 de 4, con 1.5 de media (últimos 60 partidos)
- El rival es #18 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Oportunidades de tapón (últimos 10): 26.2 tiros de 2 del rival por partido con él en pista; taponó el 3.8%
- El rival es #13 de 30 en tiros de 2 por partido (#1 = el que más; 51.8)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #23 de 30
- Minutos: 24 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 24.1 esperados (titular, ±3.9).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (29 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.7% de los tiros de 2 del rival en pista × 51.3 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -3% de tapones por minuto a pívots (defensa media); ajuste aplicado -3%.
- ✅ Altura: mide 7'2", 1.8 pulgadas más que los pívots del rival (+1.3% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 1 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Dillon Brooks, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +40%, asistencias -15%).
- ⚠️ sin Dillon Brooks (23 partidos): 13.5 min vs 13.1 con él.
- ⚠️ Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): tapona el 4.7% de los tiros de 2 del rival en pista × 51.3 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 23.2 | 20.2 | 9.0 | 10.0 |
| Tapones | 1.2 | 1.0 | 1.0 | 0.7 | 0.5 |
| % de los tiros de 2 del rival que tapona | 4.8% | 3.8% | 4.6% | 7.9% | 7.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +8%, vs defensa débil -2%; rebotes: vs defensa fuerte -5%, vs defensa media +20%, vs defensa débil -14%; asistencias: vs defensa fuerte -35%, vs defensa media +5%, vs defensa débil +31%; triples: vs defensa fuerte -44%, vs defensa media -10%, vs defensa débil +149%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 62% | 72% | 67% | 67% |
| pintura | 25% | 44% | 45% | 48% |
| triple frontal | 7% | 28% | 35% | 34% |
| triple de esquina | 4% | 36% | 38% | 40% |
| media distancia | 2% | 42% | 41% | 42% |

#### Andrew Nembhard (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **33.8** (± 4.0); 81 partidos en la base.
- Su prop más probable hoy: **Andrew Nembhard: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Phoenix Suns contra bases/escoltas en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 0.9 robos?** (línea 0.5; 33.8 minutos esperados)

En corto:

- La pasó en 17 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 6 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 6 de 17, con 0.6 de media (últimos 60 partidos)
- El rival es #23 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 14%
- El rival es #23 de 30 en balones que pierde (#1 = el que más; 13.3 por partido)
- El rival no tiene a Dillon Brooks (0.5 robos por partido), Collin Gillespie (1.1 robos por partido)
- Minutos: 34 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.8 esperados (titular, ±4.0).
- ✅ Forma: 1.0 en sus últimos 5, 0.8 esta temporada (25 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.0% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -7% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 1, 0 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- Robos **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 11.0% de las pérdidas del rival en pista × 12.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 32.9 | 32.7 | 31.6 | 22.0 |
| Robos | 1.0 | 1.2 | 0.8 | 0.9 | 0.5 |
| % de las pérdidas del rival que roba | 11.1% | 14.1% | 9.9% | 12.0% | 10.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -3%, vs defensa débil +5%; rebotes: vs defensa fuerte +7%, vs defensa media -7%, vs defensa débil -3%; asistencias: vs defensa fuerte -10%, vs defensa media -3%, vs defensa débil +12%; triples: vs defensa fuerte -6%, vs defensa media +0%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 37% | 35% | 36% |
| pintura | 22% | 45% | 45% | 45% |
| media distancia | 20% | 38% | 41% | 41% |
| bajo el aro | 16% | 61% | 67% | 68% |
| triple de esquina | 4% | 34% | 38% | 36% |

#### Aaron Nesmith (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **31.5** (± 3.3); 68 partidos en la base.
- Su prop más probable hoy: **Aaron Nesmith: menos de 2.5 triples** (61%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Phoenix Suns contra bases/escoltas en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 2.2 triples?** (línea 2.5; 31.5 minutos esperados)

En corto:

- La pasó en 17 de 26 esta temporada (falló con 4, 3, 3, 3)
- Con 27+ minutos (hoy se esperan 31): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 11 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 9 de 13, con 1.5 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +0% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 35% de acierto); el rival es #8 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 46% (36% de acierto), penetración 35% (54% de acierto), creado 15% (43% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.12 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.7 triples intentados esperados al 36%
- El rival no tiene a Dillon Brooks (2.1 triples por partido), Collin Gillespie (2.4 triples por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.3).
- ❌ Forma: 3.8 en sus últimos 5, 1.9 esta temporada (26 partidos), 2.3 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.7 triples intentados (su ritmo 6.8 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +0% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ❌ Bajas del rival: sin Dillon Brooks, Collin Gillespie (titulares); +3.4% en esta estadística.

- Triples **2.2** (por componentes 2.0 · por tasa por minuto y defensa rival 2.1): 5.7 triples intentados (su ritmo 6.8 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.8 | 31.8 | 28.9 | 29.5 | 20.0 |
| Triples anotados | 3.8 | 2.9 | 1.9 | 2.3 | 1.0 |
| Triples intentados | 6.8 | 6.3 | 5.5 | 6.1 | 3.0 |
| % triples | 55.9% | 46.0% | 34.3% | 37.1% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +1%, vs defensa media -8%, vs defensa débil +8%; rebotes: vs defensa fuerte -10%, vs defensa media +13%, vs defensa débil +2%; asistencias: vs defensa fuerte -11%, vs defensa media -6%, vs defensa débil +15%; triples: vs defensa fuerte -2%, vs defensa media -7%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 35% | 35% | 36% |
| triple de esquina | 19% | 37% | 38% | 36% |
| bajo el aro | 18% | 60% | 67% | 68% |
| pintura | 17% | 43% | 45% | 45% |
| media distancia | 11% | 41% | 41% | 41% |

#### Miles Bridges (aleros/ala-pívots) vs Indiana Pacers

- Minutos esperados: **33.0** (± 5.0); 104 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Dillon Brooks, la estrella de su equipo (2 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +4%, asistencias -4%)
- Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Miles Bridges: más de 0.5 robos** (60%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Indiana Pacers contra aleros/ala-pívots en robos: -5% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 0.9 robos?** (línea 0.5; 33.0 minutos esperados)

En corto:

- La pasó en 19 de 29 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 5 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 6 de 13, con 0.5 de media (últimos 60 partidos)
- El rival es #23 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 11%
- El rival es #21 de 30 en balones que pierde (#1 = el que más; 13.5 por partido)
- Minutos: 33 esperados (titular, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 33.0 esperados (titular, ±5.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (29 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -5% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 1, 1 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Dillon Brooks, la estrella de su equipo (2 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +4%, asistencias -4%).
- ⚠️ Collin Gillespie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Robos **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 10.4% de las pérdidas del rival en pista × 14.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 30.9 | 29.8 | 31.0 | 30.2 |
| Robos | 1.0 | 1.0 | 1.0 | 0.6 | 1.0 |
| % de las pérdidas del rival que roba | 9.4% | 11.4% | 10.7% | 7.9% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +11%; rebotes: vs defensa fuerte -2%, vs defensa media +1%, vs defensa débil +1%; asistencias: vs defensa fuerte -2%, vs defensa media -18%, vs defensa débil +14%; triples: vs defensa fuerte +1%, vs defensa media +8%, vs defensa débil -10%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 34% | 35% | 34% |
| bajo el aro | 28% | 67% | 67% | 67% |
| pintura | 25% | 49% | 45% | 48% |
| triple de esquina | 13% | 37% | 38% | 40% |
| media distancia | 4% | 41% | 41% | 42% |

## Denver Nuggets @ Los Angeles Lakers

Diferencia esperada: Los Angeles Lakers por 3.5.

Parte de lesiones: Trevon Brazile (Out); Adou Thiero (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| LAL | Austin Reaves | 25.2 | 26.8 | -1% | 4.3 | +0.6" |
| LAL | Luka Doncic | 33.4 | 34.3 | -1% | 6.6 | +3.6" |
| DEN | Nikola Jokic | 21.6 | 22.7 | +0% | 9.6 | -2.9" |
| DEN | Jamal Murray | 23.1 | 25.3 | -0% | 3.7 | -1.1" |
| LAL | Walker Kessler | 12.9 | 10.8 | -1% | 11.9 | +3.0" |
| LAL | Jake LaRavia | 9.4 | 7.9 | +4% | 4.7 | -1.5" |
| LAL | Quentin Grimes | 13.7 | 13.5 | -1% | 3.1 | -0.4" |
| DEN | Christian Braun | 11.1 | 10.2 | +0% | 3.8 | +0.9" |
| DEN | Rui Hachimura | 12.8 | 13.9 | -0% | 5.1 | -0.1" |
| DEN | Cameron Johnson | 11.0 | 11.1 | -0% | 3.0 | -0.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Christian Braun: menos de 1.5 robos** | **66%** | 66% | 65% | 1.2 ± 1.1 | 9/10 | 15/26 | 1, 1, 0 | 1.44 (70%) |
| **Jake LaRavia: más de 0.5 triples** | **66%** | 65% | 66% | 1.1 ± 1.1 | 7/10 | 18/28 | 2, 0, 0, 0 | 1.41 (71%) |
| **Walker Kessler: menos de 2.5 tapones** | **64%** | 66% | 62% | 2.0 ± 1.5 | 6/10 | 18/28 | 3 | 1.50 (67%) |
| **Cameron Johnson: menos de 2.5 asistencias** | **63%** | 66% | 59% | 1.8 ± 1.7 | 7/10 | 15/24 | 0, 3 | 1.59 (63%) |
| **Matisse Thybulle: menos de 1.5 triples** | **63%** | 65% | 60% | 1.2 ± 1.2 | 9/10 | 16/28 | 4, 1, 1 | 1.57 (63%) |
| **DeMar DeRozan: más de 6.5 puntos** ⚠️ suplente | **63%** | 69% | 53% | 9.9 ± 5.0 | 7/10 | 18/25 | 4, 9, 32, 22 | 1.76 (57%) |
| **Nikola Jokic: menos de 1.5 triples** | **63%** | 64% | 61% | 1.2 ± 1.1 | 6/10 | 17/27 | 1, 2, 0 | 1.53 (65%) |
| **Jamal Murray: más de 1.5 robos+tapones** | **62%** | 64% | 59% | 2.0 ± 1.4 | 9/10 | 21/26 | 3, 2, 0, 0 | 1.61 (62%) |

### Fichas de los jugadores destacados

#### Christian Braun (bases/escoltas) vs Los Angeles Lakers

- Minutos esperados: **29.2** (± 5.6); 72 partidos en la base.
- Su prop más probable hoy: **Christian Braun: menos de 1.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Los Angeles Lakers contra bases/escoltas en robos: +10% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.2 robos?** (línea 1.5; 29.2 minutos esperados)

En corto:

- La pasó en 15 de 26 esta temporada (falló con 2, 4, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 17 de 24, con 1.2 de media (últimos 60 partidos)
- El rival es #4 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +10% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 9%
- El rival es #10 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- Minutos: 29 esperados (titular, ±6)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 29.2 esperados (titular, ±5.6).
- ✅ Forma: 1.0 en sus últimos 5, 1.6 esta temporada (26 partidos), 0.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 14.0% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede +10% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +10%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- ⚠️ Alertas: falla en partidos normales (9 de 26 esta temporada).
- Robos **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): roba el 14.0% de las pérdidas del rival en pista × 12.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.2 | 30.7 | 32.5 | 31.8 | 35.3 |
| Robos | 1.0 | 0.8 | 1.6 | 0.7 | 0.7 |
| % de las pérdidas del rival que roba | 11.4% | 8.7% | 15.6% | 9.5% | 7.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -22%, vs defensa media +2%, vs defensa débil +13%; rebotes: vs defensa fuerte -0%, vs defensa media -1%, vs defensa débil +1%; asistencias: vs defensa fuerte -4%, vs defensa media -9%, vs defensa débil +14%; triples: vs defensa fuerte -22%, vs defensa media +22%, vs defensa débil +0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 40% | 73% | 67% | 70% |
| triple frontal | 23% | 34% | 35% | 35% |
| triple de esquina | 19% | 37% | 38% | 37% |
| pintura | 14% | 39% | 45% | 44% |
| media distancia | 4% | 39% | 41% | 43% |

#### Jake LaRavia (aleros/ala-pívots) vs Denver Nuggets

- Minutos esperados: **30.4** (± 5.3); 114 partidos en la base.
- Su prop más probable hoy: **Jake LaRavia: más de 0.5 triples** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Denver Nuggets contra aleros/ala-pívots en triples: +3% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.1 triples?** (línea 0.5; 30.4 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 10 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 3 de 6, con 0.8 de media (últimos 60 partidos)
- El rival es #4 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +8% frente a la media)
- Su zona principal es triple frontal (23% de sus tiros, 35% de acierto); el rival es #14 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (22% de sus tiros, 37% de acierto); el rival es #26 de 30 en acierto que deja ahí (36%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 36% (40% de acierto), penetración 30% (55% de acierto), corte 10% (90% de acierto); en recibe y tira el rival es #9 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.2 triples intentados esperados al 35%
- Minutos: 30 esperados (titular, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 30.4 esperados (titular, ±5.3).
- ✅ Forma: 1.4 en sus últimos 5, 1.0 esta temporada (28 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 3.7 por 36'; el rival concede +2% de triples en su reparto) × 35% esperado.
- ✅ Defensa: el rival concede +8% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +3%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Altura: mide 6'7", 1.5 pulgadas menos que los aleros/ala-pívots del rival (-0.5% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 0, 0, 0 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.2 triples intentados (su ritmo 3.7 por 36'; el rival concede +2% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.2 | 27.6 | 26.8 | 24.1 | 21.5 |
| Triples anotados | 1.4 | 1.1 | 1.0 | 0.9 | 0.5 |
| Triples intentados | 3.2 | 2.9 | 2.5 | 2.8 | 2.5 |
| % triples | 43.8% | 37.9% | 41.4% | 31.9% | 20.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +23%, vs defensa débil -11%; rebotes: vs defensa fuerte -3%, vs defensa media -6%, vs defensa débil +10%; asistencias: vs defensa fuerte +24%, vs defensa media -35%, vs defensa débil +4%; triples: vs defensa fuerte +9%, vs defensa media +10%, vs defensa débil -23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 67% | 67% | 70% |
| triple frontal | 23% | 35% | 35% | 35% |
| triple de esquina | 22% | 37% | 38% | 36% |
| pintura | 21% | 41% | 45% | 46% |
| media distancia | 2% | 33% | 41% | 40% |

#### Walker Kessler (pívots) vs Denver Nuggets

- Minutos esperados: **33.5** (± 3.0); 30 partidos en la base.
- Su prop más probable hoy: **Walker Kessler: menos de 2.5 tapones** (64%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Denver Nuggets contra pívots en tapones: -16% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 2.0 tapones?** (línea 2.5; 33.5 minutos esperados)

En corto:

- La pasó en 18 de 28 esta temporada (falló con 3, 3, 4, 6)
- Contra las ~10 mejores defensas en tapones a pívots: 6 de 8 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 29+ minutos: 4 de 6, con 2.2 de media (últimos 60 partidos)
- El rival es #26 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -16% frente a la media)
- Oportunidades de tapón (últimos 10): 37.8 tiros de 2 del rival por partido con él en pista; taponó el 6.9%
- El rival es #10 de 30 en tiros de 2 por partido (#1 = el que más; 52.2)
- El 47% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #12 de 30
- Minutos: 33 esperados (titular, ±3)

Razonamiento (2 factores a favor, 3 en contra):

- ✅ Minutos: 33.5 esperados (titular, ±3.0).
- ❌ Forma: 3.6 en sus últimos 5, 2.2 esta temporada (28 partidos), 0.5 la temporada pasada (línea 2.5).
- ➖ Cómo produce tapones: tapona el 6.4% de los tiros de 2 del rival en pista × 51.7 tiros de 2 esperados del rival.
- ✅ Defensa: el rival concede -16% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -16%.
- ❌ Altura: mide 7'2", 3.0 pulgadas más que los pívots del rival (+2.2% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Tapones **2.0** (por componentes 2.3 · por tasa por minuto y defensa rival 1.9): tapona el 6.4% de los tiros de 2 del rival en pista × 51.7 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 33.4 | 32.1 | 30.5 | 35.0 |
| Tapones | 3.6 | 2.6 | 2.2 | 0.5 | 3.0 |
| % de los tiros de 2 del rival que tapona | 9.1% | 6.9% | 6.9% | 1.8% | 7.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media -0%, vs defensa débil +8%; rebotes: vs defensa fuerte +4%, vs defensa media -2%, vs defensa débil +1%; asistencias: vs defensa fuerte +36%, vs defensa media -10%, vs defensa débil -6%; triples: vs defensa fuerte -3%, vs defensa media -100%, vs defensa débil +425%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 81% | 70% | 67% | 70% |
| pintura | 15% | 48% | 45% | 46% |
| triple frontal | 1% | 37% | 35% | 35% |
| triple de esquina | 1% | 40% | 38% | 36% |
| media distancia | 1% | 38% | 41% | 40% |

#### Cameron Johnson (aleros/ala-pívots) vs Los Angeles Lakers

- Minutos esperados: **24.9** (± 4.5); 80 partidos en la base.
- Su prop más probable hoy: **Cameron Johnson: menos de 2.5 asistencias** (63%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Los Angeles Lakers contra aleros/ala-pívots en asistencias: -8% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.8 asistencias?** (línea 2.5; 24.9 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 8, 3, 3, 3)
- Con 21+ minutos (hoy se esperan 25): 6 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 14 de 21 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 16 de 30, con 2.6 de media (últimos 60 partidos)
- El rival es #28 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 2.0 por partido si sus compañeros metieran lo normal (tiene 2.1; con él en pista metieron el 106% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.5%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Minutos: 25 esperados (titular, ±4)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 24.9 esperados (titular, ±4.5).
- ➖ Forma: 2.4 en sus últimos 5, 2.3 esta temporada (24 partidos), 2.5 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 10.8% de las canastas de sus compañeros en pista × 17.9 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -8% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- ⚠️ Alertas: falla en partidos normales (9 de 24 esta temporada).
- Asistencias **1.8** (por componentes 1.9 · por tasa por minuto y defensa rival 1.8): asiste el 10.8% de las canastas de sus compañeros en pista × 17.9 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 25.8 | 27.8 | 30.7 | 36.0 |
| Asistencias | 2.4 | 2.1 | 2.3 | 2.5 | 1.5 |
| % de las canastas de compañeros que asiste | 11.9% | 10.6% | 10.7% | 9.7% | 5.9% |
| Pérdidas por jugada | 2.2% | 7.5% | 9.9% | 8.0% | 7.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +5%, vs defensa débil +7%; rebotes: vs defensa fuerte +6%, vs defensa media -7%, vs defensa débil +2%; asistencias: vs defensa fuerte -2%, vs defensa media -21%, vs defensa débil +20%; triples: vs defensa fuerte -8%, vs defensa media +7%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 37% | 35% | 35% |
| bajo el aro | 23% | 72% | 67% | 70% |
| triple de esquina | 20% | 41% | 38% | 37% |
| pintura | 13% | 41% | 45% | 44% |
| media distancia | 8% | 40% | 41% | 43% |

#### Matisse Thybulle (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **20.3** (± 7.5); 60 partidos en la base.
- Su prop más probable hoy: **Matisse Thybulle: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Denver Nuggets contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 triples?** (línea 1.5; 20.3 minutos esperados)

En corto:

- La pasó en 16 de 28 esta temporada (falló con 2, 2, 4, 2)
- Con 16+ minutos (hoy se esperan 20): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 12 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 4 de 8, con 1.8 de media (últimos 60 partidos)
- El rival es #16 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (40% de sus tiros, 34% de acierto); el rival es #14 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es triple de esquina (32% de sus tiros, 38% de acierto); el rival es #26 de 30 en acierto que deja ahí (36%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 66% (33% de acierto), penetración 23% (67% de acierto), palmeo 5% (100% de acierto); en recibe y tira el rival es #9 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 35%
- Minutos: 20 esperados (titular, ±8)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 20.3 esperados (titular, ±7.5).
- ✅ Forma: 0.6 en sus últimos 5, 1.4 esta temporada (28 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 6.1 por 36'; el rival concede +2% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 1, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.

- ⚠️ Alertas: minutos inestables, falla en partidos normales (11 de 28 esta temporada).
- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.2): 3.6 triples intentados (su ritmo 6.1 por 36'; el rival concede +2% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.4 | 20.9 | 23.5 | 15.7 | 23.7 |
| Triples anotados | 0.6 | 0.7 | 1.4 | 1.1 | 2.0 |
| Triples intentados | 3.2 | 3.1 | 3.9 | 3.1 | 4.7 |
| % triples | 18.8% | 22.6% | 35.5% | 36.0% | 42.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media -4%, vs defensa débil +13%; rebotes: vs defensa fuerte -13%, vs defensa media -16%, vs defensa débil +20%; asistencias: vs defensa fuerte -20%, vs defensa media +10%, vs defensa débil +10%; triples: vs defensa fuerte -30%, vs defensa media +5%, vs defensa débil +23%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 34% | 35% | 35% |
| triple de esquina | 32% | 38% | 38% | 36% |
| bajo el aro | 15% | 74% | 67% | 70% |
| pintura | 12% | 44% | 45% | 46% |
| media distancia | 1% | 38% | 41% | 40% |

## Dallas Mavericks @ Sacramento Kings

Diferencia esperada: Dallas Mavericks por 7.5.

Parte de lesiones: Domantas Sabonis (Day-To-Day); Ben Simmons (Out); P.J. Washington (Out); Daeqwon Plowden (Day-To-Day); Leaky Black (Day-To-Day); Keegan Murray (Out); Dereck Lively II (Out); Jett Howard (Out); Tarik Biberovic (Out); Kyrie Irving (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DAL | Cooper Flagg | 30.9 | 30.8 | +6% | 6.9 | +1.1" |
| SAC | Darius Acuff Jr. | 24.3 | 24.5 | +1% | 3.7 | -1.7" |
| SAC | De'Andre Hunter | 16.2 | 14.7 | +1% | 4.8 | -1.5" |
| SAC | Zach LaVine | 17.5 | 16.4 | +1% | 3.5 | +1.3" |
| SAC | Domantas Sabonis | 14.2 | 12.3 | +2% | 10.9 | +1.5" |
| DAL | Daniel Gafford | 14.0 | 13.2 | +6% | 7.6 | +2.1" |
| SAC | Precious Achiuwa | 12.3 | 10.8 | +2% | 6.4 | -0.5" |
| DAL | Zaccharie Risacher | 13.3 | 10.6 | +5% | 4.4 | +0.1" |
| DAL | Caleb Martin | 9.1 | 7.8 | +5% | 3.8 | -2.9" |
| DAL | Morez Johnson Jr. | 10.9 | 8.2 | +6% | 6.1 | +1.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Zaccharie Risacher: menos de 1.5 robos** | **73%** | 77% | 67% | 1.0 ± 1.0 | 8/10 | 23/28 | 1, 0, 1 | 1.39 (72%) |
| **Caleb Martin: más de 2.5 asistencias** | **62%** | 65% | 58% | 3.3 ± 1.9 | 8/10 | 13/21 | 0, 2, 2, 1 | 1.60 (63%) |
| **De'Andre Hunter: más de 1.5 asistencias** | **62%** | 69% | 51% | 2.6 ± 1.6 | 5/10 | 15/26 | 2 | 1.82 (55%) |
| **Precious Achiuwa: más de 0.5 robos** | **61%** | 59% | 64% | 0.9 ± 1.0 | 6/10 | 15/25 | 2, 3, 1, 2 | 1.48 (67%) |
| **Precious Achiuwa: menos de 7.5 rebotes** | **61%** | 67% | 52% | 6.4 ± 3.2 | 7/10 | 18/25 | 10, 12, 9, 9 | 1.80 (56%) |
| **De'Andre Hunter: más de 1.5 triples** | **61%** | 62% | 59% | 2.1 ± 1.5 | 7/10 | 18/26 | 0 | 1.57 (64%) |
| **Domantas Sabonis: menos de 4.5 asistencias** | **61%** | 62% | 58% | 4.1 ± 2.5 | 9/10 | 15/27 | 4 | 1.61 (62%) |
| **Zaccharie Risacher: menos de 1.5 asistencias** | **60%** | 62% | 58% | 1.4 ± 1.2 | 7/10 | 19/28 | 1, 0, 1 | 1.62 (62%) |

### Fichas de los jugadores destacados

#### Zaccharie Risacher (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **26.5** (± 4.9); 96 partidos en la base.
- P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyrie Irving, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -1%, asistencias -1%)
- Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Zaccharie Risacher: menos de 1.5 robos** (73%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en robos: -1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.0 robos?** (línea 1.5; 26.5 minutos esperados)

En corto:

- La pasó en 23 de 28 esta temporada (falló con 3, 2, 2, 3)
- Con 22+ minutos (hoy se esperan 26): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 16 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 4 de 5, con 1.0 de media (últimos 60 partidos)
- El rival es #18 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 11%
- El rival es #11 de 30 en balones que pierde (#1 = el que más; 14.4 por partido)
- El rival no tiene a Keegan Murray (0.8 robos por partido)
- Minutos: 26 esperados (titular, ±5)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 26.5 esperados (titular, ±4.9).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (28 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 11.4% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede -1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -1%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyrie Irving, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -1%, asistencias -1%).
- ⚠️ Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.0): roba el 11.4% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.6 | 25.4 | 24.4 | 21.8 | 20.0 |
| Robos | 0.6 | 1.0 | 1.0 | 0.9 | 0.7 |
| % de las pérdidas del rival que roba | 6.8% | 10.9% | 12.1% | 12.6% | 12.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -0%, vs defensa débil +3%; rebotes: vs defensa fuerte -5%, vs defensa media -6%, vs defensa débil +14%; asistencias: vs defensa fuerte +3%, vs defensa media +6%, vs defensa débil -7%; triples: vs defensa fuerte -7%, vs defensa media +13%, vs defensa débil -4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 67% | 67% | 71% |
| triple frontal | 33% | 35% | 35% | 37% |
| pintura | 14% | 45% | 45% | 51% |
| triple de esquina | 12% | 34% | 38% | 38% |
| media distancia | 6% | 38% | 41% | 43% |

#### Caleb Martin (aleros/ala-pívots) vs Sacramento Kings

- Minutos esperados: **26.1** (± 5.6); 76 partidos en la base.
- P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyrie Irving, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +6%, asistencias +5%)
- Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Caleb Martin: más de 2.5 asistencias** (62%). Con 80% de probabilidad: más de 1.5 / menos de 5.5.
- Defensa de Sacramento Kings contra aleros/ala-pívots en asistencias: +5% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 3.3 asistencias?** (línea 2.5; 26.1 minutos esperados)

En corto:

- La pasó en 13 de 21 esta temporada (falló con 2, 2, 2, 0)
- Con 22+ minutos (hoy se esperan 26): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 5 de 13 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 8 de 10, con 3.7 de media (últimos 60 partidos)
- El rival es #9 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Asistencias esperadas: 3.3 por partido si sus compañeros metieran lo normal (tiene 3.5; con él en pista metieron el 106% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.5%
- Oportunidades: asiste el 15% de las canastas de sus compañeros con él en pista
- El rival no tiene a Keegan Murray (1.5 asistencias por partido)
- Su equipo no tiene a Kyrie Irving: más tiros y balón para él
- Minutos: 26 esperados (titular, ±6)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 26.1 esperados (titular, ±5.6).
- ✅ Forma: 3.6 en sus últimos 5, 2.9 esta temporada (21 partidos), 1.4 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 14.5% de las canastas de sus compañeros en pista × 20.3 canastas de compañeros esperadas (su equipo 43.7 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +5% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 2, 2, 1 (0 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Keegan Murray (titular); +1.5% en esta estadística.
- ⚠️ P.J. Washington ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyrie Irving, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples +6%, asistencias +5%).
- ⚠️ Kyrie Irving ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **3.3** (por componentes 3.1 · por tasa por minuto y defensa rival 3.4): asiste el 14.5% de las canastas de sus compañeros en pista × 20.3 canastas de compañeros esperadas (su equipo 43.7 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.4 | 25.1 | 23.2 | 15.3 | 15.2 |
| Asistencias | 3.6 | 3.5 | 2.9 | 1.4 | 1.2 |
| % de las canastas de compañeros que asiste | 14.9% | 16.5% | 15.3% | 11.4% | 10.7% |
| Pérdidas por jugada | 8.4% | 10.5% | 11.3% | 14.9% | 11.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -10%, vs defensa débil +20%; rebotes: vs defensa fuerte -3%, vs defensa media +12%, vs defensa débil -19%; asistencias: vs defensa fuerte -14%, vs defensa media -9%, vs defensa débil +18%; triples: vs defensa fuerte -47%, vs defensa media +26%, vs defensa débil +34%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 24% | 39% | 35% | 37% |
| bajo el aro | 22% | 70% | 67% | 71% |
| triple de esquina | 20% | 38% | 38% | 38% |
| media distancia | 17% | 41% | 41% | 43% |
| pintura | 16% | 36% | 45% | 51% |

#### De'Andre Hunter (aleros/ala-pívots) vs Dallas Mavericks

- Minutos esperados: **33.7** (± 4.0); 69 partidos en la base.
- Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **De'Andre Hunter: más de 1.5 asistencias** (62%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Dallas Mavericks contra aleros/ala-pívots en asistencias: +4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.6 asistencias?** (línea 1.5; 33.7 minutos esperados)

En corto:

- La pasó en 15 de 26 esta temporada (falló con 1, 1, 1, 1)
- Con 30+ minutos (hoy se esperan 34): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 6 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 30+ minutos: 7 de 10, con 2.4 de media (últimos 60 partidos)
- El rival es #10 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 2.2 por partido si sus compañeros metieran lo normal (tiene 2.0; con él en pista metieron el 89% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +6.4%
- Oportunidades: asiste el 9% de las canastas de sus compañeros con él en pista
- El rival no tiene a P.J. Washington (1.3 asistencias por partido), Kyrie Irving (5.6 asistencias por partido)
- Minutos: 34 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 33.7 esperados (titular, ±4.0).
- ✅ Forma: 1.8 en sus últimos 5, 2.1 esta temporada (26 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 9.2% de las canastas de sus compañeros en pista × 24.5 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +4% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ✅ Bajas del rival: sin P.J. Washington, Kyrie Irving (titulares); +3.0% en esta estadística.
- ⚠️ Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.6** (por componentes 2.2 · por tasa por minuto y defensa rival 2.3): asiste el 9.2% de las canastas de sus compañeros en pista × 24.5 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 34.3 | 34.2 | 26.2 | 36.0 |
| Asistencias | 1.8 | 2.0 | 2.1 | 1.9 | 2.0 |
| % de las canastas de compañeros que asiste | 7.2% | 8.2% | 8.6% | 9.1% | 6.7% |
| Pérdidas por jugada | 12.5% | 14.5% | 11.0% | 11.8% | 13.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +7%, vs defensa débil +4%; rebotes: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +4%; asistencias: vs defensa fuerte -15%, vs defensa media +22%, vs defensa débil +0%; triples: vs defensa fuerte -11%, vs defensa media +7%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 34% | 35% | 35% |
| pintura | 24% | 48% | 45% | 45% |
| bajo el aro | 15% | 64% | 67% | 68% |
| media distancia | 13% | 41% | 41% | 43% |
| triple de esquina | 12% | 42% | 38% | 36% |

#### Precious Achiuwa (aleros/ala-pívots) vs Dallas Mavericks

- Minutos esperados: **26.5** (± 8.0); 98 partidos en la base.
- Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Precious Achiuwa: más de 0.5 robos** (61%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Dallas Mavericks contra aleros/ala-pívots en robos: -3% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 0.9 robos?** (línea 0.5; 26.5 minutos esperados)

En corto:

- La pasó en 15 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 4 de 6 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 5 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 7 de 11, con 1.1 de media (últimos 60 partidos)
- El rival es #21 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Oportunidades de robo (últimos 10): el rival perdió 6.4 balones por partido con él en pista y robó el 12%
- El rival es #15 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- El rival no tiene a P.J. Washington (0.9 robos por partido), Kyrie Irving (1.0 robos por partido)
- Minutos: 26 esperados (titular, ±8)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 26.5 esperados (titular, ±8.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (25 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.5% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -3% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 3, 1, 2 (4 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Robos **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.9): roba el 13.5% de las pérdidas del rival en pista × 13.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 24.9 | 23.8 | 24.0 | 26.8 |
| Robos | 0.6 | 0.8 | 1.0 | 0.9 | 2.0 |
| % de las pérdidas del rival que roba | 9.4% | 12.5% | 14.5% | 13.8% | 19.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +10%, vs defensa media -13%, vs defensa débil -3%; rebotes: vs defensa fuerte -4%, vs defensa media +2%, vs defensa débil +2%; asistencias: vs defensa fuerte -20%, vs defensa media +9%, vs defensa débil +14%; triples: vs defensa fuerte +0%, vs defensa media -3%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 42% | 67% | 67% | 68% |
| pintura | 39% | 46% | 45% | 45% |
| triple frontal | 8% | 34% | 35% | 35% |
| triple de esquina | 6% | 31% | 38% | 36% |
| media distancia | 4% | 36% | 41% | 43% |

#### Domantas Sabonis (aleros/ala-pívots) vs Dallas Mavericks

- Minutos esperados: **27.8** (± 7.2); 43 partidos en la base.
- en el parte de lesiones: day-to-day
- Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Domantas Sabonis: menos de 4.5 asistencias** (61%). Con 80% de probabilidad: más de 1.5 / menos de 6.5.
- Defensa de Dallas Mavericks contra aleros/ala-pívots en asistencias: +4% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 4.1 asistencias?** (línea 4.5; 27.8 minutos esperados)

En corto:

- La pasó en 15 de 27 esta temporada (falló con 6, 6, 8, 8)
- Con 24+ minutos (hoy se esperan 28): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 11 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 5 de 10, con 4.8 de media (últimos 60 partidos)
- El rival es #10 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +4% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 2.9 por partido si sus compañeros metieran lo normal (tiene 2.7; con él en pista metieron el 92% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +4.6%
- Oportunidades: asiste el 19% de las canastas de sus compañeros con él en pista
- El rival no tiene a P.J. Washington (1.3 asistencias por partido), Kyrie Irving (5.6 asistencias por partido)
- Minutos: 28 esperados (titular, ±7)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 27.8 esperados (titular, ±7.2).
- ✅ Forma: 2.2 en sus últimos 5, 4.5 esta temporada (27 partidos), 4.4 la temporada pasada (línea 4.5).
- ➖ Cómo produce asistencias: asiste el 18.7% de las canastas de sus compañeros en pista × 19.0 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +4% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +4%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ❌ Bajas del rival: sin P.J. Washington, Kyrie Irving (titulares); +3.0% en esta estadística.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Keegan Murray ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Asistencias **4.1** (por componentes 3.6 · por tasa por minuto y defensa rival 3.8): asiste el 18.7% de las canastas de sus compañeros en pista × 19.0 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.0 | 27.4 | 31.2 | 28.9 | 31.0 |
| Asistencias | 2.2 | 2.7 | 4.5 | 4.4 | 4.0 |
| % de las canastas de compañeros que asiste | 11.4% | 14.1% | 20.6% | 21.1% | 15.9% |
| Pérdidas por jugada | 17.2% | 20.6% | 21.5% | 15.9% | 45.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -3%, vs defensa débil +4%; rebotes: vs defensa fuerte -2%, vs defensa media -1%, vs defensa débil +2%; asistencias: vs defensa fuerte -15%, vs defensa media +23%, vs defensa débil -4%; triples: vs defensa fuerte -15%, vs defensa media +33%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 56% | 66% | 67% | 68% |
| pintura | 32% | 53% | 45% | 45% |
| triple frontal | 7% | 32% | 35% | 35% |
| media distancia | 4% | 43% | 41% | 43% |
| triple de esquina | 1% | 34% | 38% | 36% |

## Golden State Warriors @ LA Clippers

Diferencia esperada: Golden State Warriors por 4.5.

Parte de lesiones: Al Horford (Day-To-Day); Stephen Curry (Day-To-Day); De'Anthony Melton (Out); Jordan Miller (Out); Isaiah Jackson (Out); Moses Moody (Out); Keaton Wagler (Out); Bradley Beal (Out); Draymond Green (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| GS | Brandin Podziemski | 16.7 | 19.2 | +2% | 4.8 | -0.3" |
| GS | Yaxel Lendeborg | 18.1 | 18.0 | -1% | 6.7 | +1.0" |
| LAC | Darius Garland | 19.2 | 17.5 | +2% | 2.3 | -1.5" |
| GS | Stephen Curry | 25.7 | 28.2 | +2% | 3.7 | -2.3" |
| LAC | Brandon Ingram | 15.9 | 16.1 | +1% | 4.4 | +0.5" |
| LAC | Max Strus | 9.4 | 7.7 | +1% | 4.2 | +2.5" |
| LAC | Aaron Gordon | 10.6 | 8.0 | +1% | 4.7 | +0.5" |
| GS | Gui Santos | 10.9 | 10.2 | -0% | 4.3 | -1.0" |
| GS | Charles Bassey | 12.3 | 10.7 | +2% | 8.5 | -2.7" |
| LAC | Brook Lopez | 12.1 | 10.3 | +1% | 4.9 | +3.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Aaron Gordon: menos de 1.5 triples** | **69%** | 77% | 65% | 0.9 ± 1.0 | 10/10 | 20/24 | 0, 0, 3 | 1.44 (69%) |
| **Kobe Sanders: menos de 2.5 asistencias** | **68%** | 72% | 62% | 1.9 ± 1.7 | 10/10 | 20/27 | 0, 0, 3, 2, 1 | 1.52 (66%) |
| **Brandin Podziemski: más de 0.5 robos** | **67%** | 68% | 65% | 1.1 ± 1.1 | 8/10 | 20/27 | 0, 0, 1, 0, 0 | 1.43 (70%) |
| **Max Strus: menos de 2.5 triples** ⚠️ suplente | **64%** | 66% | 61% | 2.1 ± 1.7 | 8/10 | 15/22 | 4, 6 | 1.54 (65%) |
| **Gui Santos: más de 0.5 triples** | **62%** | 60% | 64% | 1.2 ± 1.2 | 5/10 | 14/26 | 0, 0, 2, 0, 1 | 1.44 (69%) |
| **Brandon Ingram: menos de 5.5 rebotes** | **62%** | 67% | 55% | 4.4 ± 2.6 | 7/10 | 8/12 | 7, 4, 4 | 1.69 (59%) |
| **Brandon Ingram: menos de 19.5 puntos** | **61%** | 70% | 52% | 15.9 ± 8.0 | 7/10 | 9/12 | 8, 22, 26 | 1.83 (55%) |
| **Darius Garland: más de 0.5 robos** | **61%** | 60% | 63% | 0.9 ± 1.0 | 7/10 | 16/27 | 1, 1, 1, 0, 1 | 1.51 (66%) |

### Fichas de los jugadores destacados

#### Aaron Gordon (aleros/ala-pívots) vs Golden State Warriors

- Minutos esperados: **25.2** (± 4.0); 60 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Keaton Wagler: muestra insuficiente (0 partidos sin él)
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- solo 1 partidos con su equipo actual: su rol puede haber cambiado, se da más peso a la línea de la casa
- Su prop más probable hoy: **Aaron Gordon: menos de 1.5 triples** (69%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra aleros/ala-pívots en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 0.9 triples?** (línea 1.5; 25.2 minutos esperados)

En corto:

- La pasó en 20 de 24 esta temporada (falló con 2, 2, 2, 3)
- Con 21+ minutos (hoy se esperan 25): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 17 de 22 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 8 de 14, con 1.6 de media (últimos 60 partidos)
- El rival es #16 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +0% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (27% de sus tiros, 29% de acierto); el rival es #16 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 27% (34% de acierto), penetración 18% (48% de acierto), creado 15% (22% de acierto); en recibe y tira el rival es #11 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.1 triples intentados esperados al 32%
- El rival no tiene a Draymond Green (1.0 triples por partido)
- Minutos: 25 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 25.2 esperados (titular, ±4.0).
- ✅ Forma: 0.4 en sus últimos 5, 0.8 esta temporada (24 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.1 triples intentados (su ritmo 4.4 por 36'; el rival concede +0% de triples en su reparto) × 32% esperado.
- ➖ Defensa: el rival concede +0% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 3 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Draymond Green (titular); +1.7% en esta estadística.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Keaton Wagler: muestra insuficiente (0 partidos sin él).
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ solo 1 partidos con su equipo actual: su rol puede haber cambiado, se da más peso a la línea de la casa.

- ⚠️ Alertas: traspaso reciente.
- Triples **0.9** (por componentes 1.0 · por tasa por minuto y defensa rival 0.8): 3.1 triples intentados (su ritmo 4.4 por 36'; el rival concede +0% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 26.2 | 28.0 | 27.6 | 22.3 |
| Triples anotados | 0.4 | 0.5 | 0.8 | 1.5 | 1.0 |
| Triples intentados | 1.8 | 2.4 | 3.2 | 4.2 | 2.3 |
| % triples | 22.2% | 20.8% | 26.0% | 34.9% | 42.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +11%, vs defensa débil +3%; rebotes: vs defensa fuerte -17%, vs defensa media -2%, vs defensa débil +19%; asistencias: vs defensa fuerte -6%, vs defensa media -21%, vs defensa débil +13%; triples: vs defensa fuerte -8%, vs defensa media +27%, vs defensa débil -16%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 69% | 67% | 70% |
| triple frontal | 27% | 29% | 35% | 35% |
| pintura | 16% | 33% | 45% | 48% |
| triple de esquina | 12% | 38% | 38% | 39% |
| media distancia | 10% | 42% | 41% | 43% |

#### Kobe Sanders (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **20.4** (± 7.6); 94 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Keaton Wagler: muestra insuficiente (0 partidos sin él)
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kobe Sanders: menos de 2.5 asistencias** (68%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Golden State Warriors contra bases/escoltas en asistencias: +2% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.9 asistencias?** (línea 2.5; 20.4 minutos esperados)

En corto:

- La pasó en 20 de 27 esta temporada (falló con 3, 4, 7, 4)
- Con 16+ minutos (hoy se esperan 20): 6 de 7 en sus últimos 15
- Hoy juega más que de costumbre (20 min frente a 17): con 16+ minutos, esta temporada y la pasada, la pasó 34 de 54 (63%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 12 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 11 de 12, con 1.6 de media (últimos 60 partidos)
- El rival es #13 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 0.9; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.4%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- El rival no tiene a Draymond Green (4.7 asistencias por partido)
- Minutos: 20 esperados (titular, ±8)

Razonamiento (3 factores a favor, 3 en contra):

- ❌ Minutos: 20.4 esperados (titular, ±7.6).
- ✅ Forma: 1.4 en sus últimos 5, 1.7 esta temporada (27 partidos), 1.7 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 11.9% de las canastas de sus compañeros en pista × 14.3 canastas de compañeros esperadas (su equipo 40.1 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +2% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 3, 2, 1 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 10 de 10.
- ❌ Bajas del rival: sin Draymond Green (titular); +1.5% en esta estadística.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Keaton Wagler: muestra insuficiente (0 partidos sin él).
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Asistencias **1.9** (por componentes 1.7 · por tasa por minuto y defensa rival 1.8): asiste el 11.9% de las canastas de sus compañeros en pista × 14.3 canastas de compañeros esperadas (su equipo 40.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 17.2 | 19.2 | 20.2 | 18.4 |
| Asistencias | 1.4 | 0.9 | 1.7 | 1.7 | 1.2 |
| % de las canastas de compañeros que asiste | 8.6% | 7.0% | 12.0% | 10.6% | 8.2% |
| Pérdidas por jugada | 10.9% | 9.2% | 13.3% | 16.4% | 13.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -10%, vs defensa media +5%, vs defensa débil +5%; rebotes: vs defensa fuerte -1%, vs defensa media +4%, vs defensa débil -3%; asistencias: vs defensa fuerte -4%, vs defensa media -6%, vs defensa débil +9%; triples: vs defensa fuerte -15%, vs defensa media +20%, vs defensa débil -3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 36% | 35% | 35% |
| pintura | 18% | 41% | 45% | 48% |
| bajo el aro | 17% | 67% | 67% | 70% |
| triple de esquina | 16% | 43% | 38% | 39% |
| media distancia | 11% | 38% | 41% | 43% |

#### Brandin Podziemski (bases/escoltas) vs LA Clippers

- Minutos esperados: **32.9** (± 3.0); 106 partidos en la base.
- De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Draymond Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- segundo partido en dos noches: -3% de minutos
- Su prop más probable hoy: **Brandin Podziemski: más de 0.5 robos** (67%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra bases/escoltas en robos: +8% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.1 robos?** (línea 0.5; 32.9 minutos esperados)

En corto:

- La pasó en 20 de 27 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 13 de 20, con 1.0 de media (últimos 60 partidos)
- El rival es #6 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +8% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.2 balones por partido con él en pista y robó el 11%
- El rival es #12 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 32.9 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (27 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.6% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +8% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +8%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 1, 0, 0 (1 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Draymond Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ segundo partido en dos noches: -3% de minutos.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 10.6% de las pérdidas del rival en pista × 15.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.0 | 34.2 | 33.1 | 28.7 | 34.0 |
| Robos | 1.2 | 1.1 | 1.0 | 1.1 | 0.2 |
| % de las pérdidas del rival que roba | 13.3% | 10.8% | 10.1% | 12.1% | 1.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +1%, vs defensa débil +0%; rebotes: vs defensa fuerte -3%, vs defensa media -4%, vs defensa débil +6%; asistencias: vs defensa fuerte -11%, vs defensa media -12%, vs defensa débil +20%; triples: vs defensa fuerte -9%, vs defensa media +3%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 42% | 35% | 35% | 36% |
| pintura | 21% | 52% | 45% | 45% |
| bajo el aro | 15% | 68% | 67% | 70% |
| media distancia | 13% | 44% | 41% | 40% |
| triple de esquina | 9% | 51% | 38% | 39% |

#### Max Strus (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **25.3** (± 5.7); 49 partidos en la base.
- Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Keaton Wagler: muestra insuficiente (0 partidos sin él)
- Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Max Strus: menos de 2.5 triples** (64%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Golden State Warriors contra bases/escoltas en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.1 triples?** (línea 2.5; 25.3 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 7, 4, 3, 5)
- Con 21+ minutos (hoy se esperan 25): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 11 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 11 de 17, con 2.4 de media (últimos 60 partidos)
- El rival es #10 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- El rival jugó anoche y él no: +1.5% de puntos y +2% de asistencias aplicados (2024-26)
- Su zona principal es triple frontal (59% de sus tiros, 36% de acierto); el rival es #16 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 62% (39% de acierto), penetración 16% (29% de acierto), creado 13% (29% de acierto); en recibe y tira el rival es #11 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.5 triples intentados esperados al 36%
- El rival no tiene a Draymond Green (1.0 triples por partido)
- Minutos: 25 esperados (suplente, ±6)

Razonamiento (1 factores a favor, 4 en contra):

- ❌ Minutos: 25.3 esperados (suplente, ±5.7).
- ➖ Forma: 2.4 en sus últimos 5, 2.0 esta temporada (22 partidos), 2.2 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.5 triples intentados (su ritmo 7.8 por 36'; el rival concede +0% de triples en su reparto) × 36% esperado.
- ➖ Defensa: el rival concede +1% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Altura: mide 6'5", 2.5 pulgadas más que los bases/escoltas del rival (+0.9% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 4, 6 (0 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ❌ Bajas del rival: sin Draymond Green (titular); +1.7% en esta estadística.
- ⚠️ Jordan Miller ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Keaton Wagler: muestra insuficiente (0 partidos sin él).
- ⚠️ Bradley Beal ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **2.1** (por componentes 2.0 · por tasa por minuto y defensa rival 2.0): 5.5 triples intentados (su ritmo 7.8 por 36'; el rival concede +0% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.2 | 25.4 | 24.6 | 25.0 | 26.5 |
| Triples anotados | 2.4 | 2.0 | 2.0 | 2.2 | 5.0 |
| Triples intentados | 6.0 | 5.2 | 5.5 | 6.0 | 8.0 |
| % triples | 40.0% | 38.5% | 36.4% | 36.8% | 62.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -17%, vs defensa media +4%, vs defensa débil +14%; rebotes: vs defensa fuerte -6%, vs defensa media -6%, vs defensa débil +12%; asistencias: vs defensa fuerte +3%, vs defensa media -10%, vs defensa débil +1%; triples: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 59% | 36% | 35% | 35% |
| bajo el aro | 16% | 60% | 67% | 70% |
| triple de esquina | 14% | 40% | 38% | 39% |
| pintura | 10% | 34% | 45% | 48% |
| media distancia | 1% | 41% | 41% | 43% |

#### Gui Santos (aleros/ala-pívots) vs LA Clippers

- Minutos esperados: **24.8** (± 3.0); 92 partidos en la base.
- De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Draymond Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Gui Santos: más de 0.5 triples** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de LA Clippers contra aleros/ala-pívots en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 1.2 triples?** (línea 0.5; 24.8 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 10 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 15 de 22, con 1.2 de media (últimos 60 partidos)
- El rival es #26 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Su zona principal es triple frontal (31% de sus tiros, 33% de acierto); el rival es #6 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 43% (35% de acierto), penetración 26% (50% de acierto), corte 15% (75% de acierto); en recibe y tira el rival es #10 de 30 en lo que deja (#1 = el que más; 1.10 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 36%
- Minutos: 25 esperados (titular, ±3)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 24.8 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.3 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 5.2 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.
- ❌ Defensa: el rival concede -9% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 0, 2, 0, 1 (2 de 5 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ De'Anthony Melton ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Draymond Green ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.1): 3.5 triples intentados (su ritmo 5.2 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 23.8 | 20.7 | 21.7 | 21.2 |
| Triples anotados | 1.2 | 1.3 | 1.0 | 1.2 | 0.6 |
| Triples intentados | 3.8 | 3.7 | 2.8 | 3.4 | 2.0 |
| % triples | 31.6% | 35.1% | 34.7% | 34.8% | 30.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +7%, vs defensa débil +4%; rebotes: vs defensa fuerte -15%, vs defensa media +2%, vs defensa débil +16%; asistencias: vs defensa fuerte -0%, vs defensa media -4%, vs defensa débil +4%; triples: vs defensa fuerte -17%, vs defensa media -4%, vs defensa débil +27%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 68% | 67% | 70% |
| triple frontal | 31% | 33% | 35% | 36% |
| pintura | 20% | 47% | 45% | 45% |
| triple de esquina | 15% | 39% | 38% | 39% |
| media distancia | 1% | 42% | 41% | 40% |
