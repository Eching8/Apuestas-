# Props NBA 2026-12-12

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 41 de 21
- ✅ Props de línea principal: muestra: 861 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.5% vs prometido 68.4%
- ✅ Picks seguros: muestra: 863 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.7% vs prometido 86.5%
- ⬜ Props con cuota: beneficio positivo: -20.25 u en 861
- ✅ Combinadas: muestra: 325 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.9% vs prometido 34.3%

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 20 | 12 | 60% | 63% | - |
| Bet builder | 126 | 55 | 44% | 40% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 33 | 19 | 58% | 48% | +6.48 u en 33 |
| Segura cuota 3+ | 27 | 12 | 44% | 34% | +9.61 u en 27 |
| Segura cuota 5+ | 22 | 3 | 14% | 22% | -7.36 u en 22 |
| Doble de bet builders | 30 | 6 | 20% | 19% | - |
| Combinada segura B (principales) | 33 | 12 | 36% | 28% | +5.04 u en 33 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

### Doble: Denver Nuggets @ Utah Jazz + Milwaukee Bucks @ Memphis Grizzlies

Probabilidad de acertar los dos bet builders: **22%** (1 de cada 4); cuota justa **4.49**.

**Denver Nuggets @ Utah Jazz** — acertar las 4: **50%**, cuota justa 2.02

- Christian Braun 2+ asistencias (76%; esperado 2.9; últ. 10: 10/10)
- Nikola Jokic 1+ triples (76%; esperado 1.4; últ. 10: 10/10)
- Ace Bailey 1+ triples (84%; esperado 2.0; últ. 10: 9/10)

**Milwaukee Bucks @ Memphis Grizzlies** — acertar las 4: **45%**, cuota justa 2.23

- Cedric Coward 3+ asistencias (73%; esperado 3.9; últ. 10: 7/10)
- Tyler Herro 2+ triples (77%; esperado 3.1; últ. 10: 9/10)
- Jaylen Wells 1+ triples (80%; esperado 1.7; últ. 10: 9/10)

**Charlotte Hornets @ Washington Wizards** — acertar las 4: **40%**, cuota justa 2.51

- Grayson Allen 3+ asistencias (73%; esperado 4.2; últ. 10: 9/10)
- Naz Reid 2+ triples (72%; esperado 2.7; últ. 10: 8/10)
- Brandon Miller 2+ triples (75%; esperado 3.0; últ. 10: 8/10)

**Orlando Magic @ Philadelphia 76ers** — acertar las 4: **37%**, cuota justa 2.69

- Jalen Suggs 3+ asistencias (73%; esperado 4.2; últ. 10: 7/10)
- Tyrese Maxey 4+ asistencias (76%; esperado 5.1; últ. 10: 10/10)
- VJ Edgecombe 3+ asistencias (81%; esperado 4.3; últ. 10: 10/10)
- Desmond Bane 2+ asistencias (82%; esperado 3.3; últ. 10: 10/10)

**Atlanta Hawks @ Portland Trail Blazers** — acertar las 4: **36%**, cuota justa 2.76

- Nickeil Alexander-Walker 2+ asistencias (78%; esperado 3.0; últ. 10: 9/10)
- Ja Morant 1+ triples (74%; esperado 1.5; últ. 10: 9/10)
- Toumani Camara 4+ rebotes (78%; esperado 5.7; últ. 10: 10/10)
- Onyeka Okongwu 1+ triples (79%; esperado 1.8; últ. 10: 8/10)

**Minnesota Timberwolves @ Phoenix Suns** — acertar las 4: **33%**, cuota justa 3.03

- Devin Booker 4+ asistencias (74%; esperado 5.1; últ. 10: 8/10)
- Jaden McDaniels 1+ triples (72%; esperado 1.4; últ. 10: 8/10)
- Terrence Shannon Jr. 1+ triples (76%; esperado 1.8; últ. 10: 7/10)
- Dillon Brooks 1+ triples (80%; esperado 2.0; últ. 10: 8/10)

**New York Knicks @ Miami Heat** — acertar las 4: **32%**, cuota justa 3.09

- Karl-Anthony Towns 3+ asistencias (73%; esperado 3.9; últ. 10: 9/10)
- Mikal Bridges 2+ asistencias (79%; esperado 3.5; últ. 10: 9/10)
- Josh Hart 1+ triples (73%; esperado 1.8; últ. 10: 7/10)
- Landry Shamet 2+ triples (75%; esperado 2.8; últ. 10: 9/10)

**Golden State Warriors @ Cleveland Cavaliers** — acertar las 4: **30%**, cuota justa 3.33

- Brandin Podziemski 15+ puntos (73%; esperado 18.8; últ. 10: 7/10)
- Yaxel Lendeborg 3+ asistencias (73%; esperado 4.2; últ. 10: 8/10)
- James Harden 2+ triples (73%; esperado 2.6; últ. 10: 9/10)
- Peyton Watson 1+ triples (76%; esperado 1.5; últ. 10: 8/10)

## Combinada segura del día

**Opción A, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Charlotte Hornets @ Washington Wizards | **Alex Sarr: más de 0.5 triples**<br>el rival concede +20% de triples por minuto a pívots (defensa débil); ajuste aplicado +12%; en su zona principal (triple) el rival concede 37% (liga 35%) | **65%** | 1.52 | 8/10 | 16/23 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|

**Alex Sarr: más de 0.5 triples** (65%):

- La pasó en 16 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 10 de 13, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +20% frente a la media)
- Su zona principal es triple frontal (24% de sus tiros, 35% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 49% (38% de acierto), penetración 16% (58% de acierto), corte 15% (72% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.17 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.9 triples intentados esperados al 36%
- Minutos: 25 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Charlotte Hornets @ Washington Wizards | **Alex Sarr: más de 0.5 triples** | **65%** | 67% | 62% | 1.1 ± 1.1 | 8/10 | 16/23 | 1, 1, 0, 1, 0 | 1.52 (66%) |
| Charlotte Hornets @ Washington Wizards | **Moussa Diabate: más de 0.5 robos** | **64%** | 69% | 57% | 1.4 ± 1.3 | 7/10 | 13/19 | 2, 2, 1, 1, 0 | 1.69 (59%) |

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| Orlando Magic @ Philadelphia 76ers | VJ Edgecombe | **más de 2.5 asistencias** | **81%** | 1.24 | 4.3 | 10/10 |
| Orlando Magic @ Philadelphia 76ers | Tyrese Maxey | **más de 3.5 asistencias** | **76%** | 1.31 | 5.1 | 10/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Orlando Magic @ Philadelphia 76ers | **Dominick Barlow: menos de 0.5 triples** | **75%** | 75% | 75% | 0.3 ± 0.6 | 9/10 | 6/7 | 0, 0, 1 | 1.25 (80%) |
| Orlando Magic @ Philadelphia 76ers | **Kentavious Caldwell-Pope: más de 0.5 triples** ⚠️ suplente | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 21/25 | 2, 1, 0 | 1.46 (69%) |
| Orlando Magic @ Philadelphia 76ers | **Anthony Black: más de 0.5 triples** ⚠️ suplente | **68%** | 72% | 63% | 1.4 ± 1.2 | 6/10 | 13/18 | 2, 1, 3, 4, 1 | 1.48 (68%) |
| Milwaukee Bucks @ Memphis Grizzlies | **Taylor Hendricks: más de 0.5 asistencias** ⚠️ suplente | **68%** | 70% | 64% | 1.4 ± 1.2 | 6/10 | 10/20 | 0 | 1.44 (69%) |
| Milwaukee Bucks @ Memphis Grizzlies | **Brayden Burries: más de 0.5 triples** ⚠️ suplente | **68%** | 70% | 65% | 1.2 ± 1.1 | 8/10 | 20/25 | - | 1.44 (69%) |
| Golden State Warriors @ Cleveland Cavaliers | **Gui Santos: menos de 1.5 triples** ⚠️ suplente | **68%** | 67% | 68% | 1.2 ± 1.1 | 6/10 | 16/20 | 2, 2 | 1.37 (73%) |
| Orlando Magic @ Philadelphia 76ers | **Anthony Black: más de 6.5 reb+ast** ⚠️ suplente | **66%** | 75% | 53% | 9.0 ± 3.6 | 9/10 | 16/18 | 8, 9, 7, 4, 5 | 1.79 (56%) |
| Orlando Magic @ Philadelphia 76ers | **Tyrese Maxey: menos de 2.5 triples** | **66%** | 70% | 60% | 1.8 ± 1.4 | 8/10 | 14/24 | 3, 3, 1, 4 | 1.57 (64%) |
| Milwaukee Bucks @ Memphis Grizzlies | **AJ Green: más de 0.5 asistencias** ⚠️ suplente | **66%** | 70% | 59% | 1.5 ± 1.3 | 6/10 | 15/23 | 1, 1 | 1.44 (69%) |
| Golden State Warriors @ Cleveland Cavaliers | **Draymond Green: menos de 5.5 rebotes** | **66%** | 72% | 56% | 4.2 ± 2.1 | 7/10 | 14/19 | 9 | 1.69 (59%) |
| Milwaukee Bucks @ Memphis Grizzlies | **Ousmane Dieng: menos de 1.5 triples** ⚠️ suplente | **65%** | 66% | 63% | 1.2 ± 1.2 | 5/10 | 10/15 | 1, 1, 0 | 1.47 (68%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **51%**
- 3 selecciones: **34%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Dominick Barlow: menos de 0.5 triples (75%) — Orlando Magic @ Philadelphia 76ers

**¿Por qué 0.3 triples?** (línea 0.5; 21.6 minutos esperados)

En corto:

- La pasó en 6 de 7 esta temporada; los fallos, en partidos raros (jugó 11 min)
- Con 18+ minutos (hoy se esperan 22): 4 de 4 en sus últimos 15
- Hoy juega más que de costumbre (22 min frente a 18): con 18+ minutos, esta temporada y la pasada, la pasó 43 de 58 (74%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 11 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 10 de 14, con 0.3 de media (últimos 60 partidos)
- El rival es #21 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple de esquina (14% de sus tiros, 30% de acierto); el rival es #10 de 30 en acierto que deja ahí (39%, liga 38%)
- Cómo tira (últimos 15): penetración 30% (74% de acierto), corte 22% (93% de acierto), aro 17% (73% de acierto); en penetración el rival es #19 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.07 de media)
- Oportunidades: 1.1 triples intentados esperados al 31%
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 22 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 21.6 esperados (titular, ±5.5).
- ✅ Forma: 0.0 en sus últimos 5, 0.1 esta temporada (7 partidos), 0.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.1 triples intentados (su ritmo 1.8 por 36'; el rival concede -3% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -1%; en su zona principal (esquina3) el rival concede 39% (liga 38%).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos -0%, triples +4%, asistencias -0%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ cambio de rol esta temporada (por minuto): pts +68%, reb +48%; se da más peso a la línea de la casa.

- ⚠️ Alertas: sin Jaylen Brown: más tiros para él.
- Triples **0.3** (por componentes 0.3 · por tasa por minuto y defensa rival 0.3): 1.1 triples intentados (su ritmo 1.8 por 36'; el rival concede -3% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 18.2 | 19.9 | 22.1 | 21.7 |
| Triples anotados | 0.0 | 0.1 | 0.1 | 0.3 | 0.3 |
| Triples intentados | 0.0 | 0.2 | 0.3 | 1.0 | 1.3 |
| % triples | - | 50.0% | 50.0% | 25.0% | 25.0% |

#### Kentavious Caldwell-Pope: más de 0.5 triples (70%) — Orlando Magic @ Philadelphia 76ers

**¿Por qué 1.4 triples?** (línea 0.5; 25.7 minutos esperados)

En corto:

- La pasó en 21 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 10 de 10, con 1.6 de media (últimos 60 partidos)
- El rival es #23 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 68% (47% de acierto), creado 17% (46% de acierto), penetración 13% (20% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.14 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 37%
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.7 esperados (suplente, ±4.8).
- ✅ Forma: 1.4 en sus últimos 5, 1.4 esta temporada (25 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 5.1 por 36'; el rival concede -3% de triples en su reparto) × 37% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +5%, asistencias -1%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **1.4** (por componentes 1.3 · por tasa por minuto y defensa rival 1.5): 3.6 triples intentados (su ritmo 5.1 por 36'; el rival concede -3% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 26.2 | 24.0 | 21.3 | 21.0 |
| Triples anotados | 1.4 | 1.5 | 1.4 | 1.1 | 1.0 |
| Triples intentados | 3.2 | 3.4 | 3.2 | 3.4 | 3.7 |
| % triples | 43.8% | 44.1% | 43.8% | 31.6% | 27.3% |

#### Anthony Black: más de 0.5 triples (68%) — Orlando Magic @ Philadelphia 76ers

**¿Por qué 1.4 triples?** (línea 0.5; 29.2 minutos esperados)

En corto:

- La pasó en 13 de 18 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 9 de 13, con 1.5 de media (últimos 60 partidos)
- El rival es #25 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 33% de acierto); el rival es #21 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 46% (44% de acierto), recibe y tira 33% (26% de acierto), creado 12% (55% de acierto); en penetración el rival es #3 de 30 en lo que deja (#1 = el que más; 1.15 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.3 triples intentados esperados al 34%
- Su equipo no tiene a Paolo Banchero: más tiros y balón para él
- Minutos: 29 esperados (suplente, ±5)

Razonamiento (2 factores a favor, 4 en contra):

- ❌ Minutos: 29.2 esperados (suplente, ±5.3).
- ❌ Forma: 0.2 en sus últimos 5, 1.6 esta temporada (18 partidos), 1.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 4.3 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede -5% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'7", 2.9 pulgadas más que los bases/escoltas del rival (+1.0% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 3, 4, 1 (5 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +4%, asistencias -3%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): 4.3 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 31.3 | 31.4 | 29.6 | 30.8 |
| Triples anotados | 0.2 | 1.1 | 1.6 | 1.5 | 2.2 |
| Triples intentados | 1.6 | 3.6 | 4.2 | 4.5 | 5.0 |
| % triples | 12.5% | 30.6% | 37.3% | 32.7% | 44.0% |

#### Taylor Hendricks: más de 0.5 asistencias (68%) — Milwaukee Bucks @ Memphis Grizzlies

**¿Por qué 1.4 asistencias?** (línea 0.5; 24.2 minutos esperados)

En corto:

- La pasó en 10 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 7 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 8 de 10, con 1.7 de media (últimos 60 partidos)
- El rival es #4 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Asistencias esperadas: 0.9 por partido si sus compañeros metieran lo normal (tiene 0.9; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- El rival no tiene a Kyle Kuzma (2.0 asistencias por partido)
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 24 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 24.2 esperados (suplente, ±3.5).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (20 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 7.1% de las canastas de sus compañeros en pista × 16.4 canastas de compañeros esperadas (su equipo 41.8 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +7% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Kyle Kuzma (titular); +1.5% en esta estadística.
- ⚠️ sin Ty Jerome (20 partidos): 22.3 min vs 21.0 con él; pts +18%/min, reb +14%/min.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +1%, asistencias +2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Asistencias **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): asiste el 7.1% de las canastas de sus compañeros en pista × 16.4 canastas de compañeros esperadas (su equipo 41.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.8 | 23.0 | 18.1 | 19.0 | 12.0 |
| Asistencias | 0.8 | 0.9 | 0.9 | 0.9 | 0.0 |
| % de las canastas de compañeros que asiste | 5.5% | 5.3% | 6.4% | 6.3% | 0.0% |
| Pérdidas por jugada | 13.3% | 11.8% | 12.3% | 11.5% | 0.0% |

#### Brayden Burries: más de 0.5 triples (68%) — Milwaukee Bucks @ Memphis Grizzlies

**¿Por qué 1.2 triples?** (línea 0.5; 24.1 minutos esperados)

En corto:

- La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 4 de 4, con 1.5 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (29% de sus tiros, 32% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 40% (47% de acierto), creado 29% (50% de acierto), recibe y tira 22% (28% de acierto); en penetración el rival es #24 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.7 triples intentados esperados al 32%
- El rival no tiene a Ty Jerome (1.9 triples por partido)
- Minutos: 24 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 24.1 esperados (suplente, ±5.8).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (25 partidos) (línea 0.5).
- ➖ Cómo produce triples: 3.7 triples intentados (su ritmo 5.5 por 36'; el rival concede +0% de triples en su reparto) × 32% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Ty Jerome (titular); +1.7% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma: muestra insuficiente (2 partidos sin él).

- ⚠️ Alertas: suplente.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.7 triples intentados (su ritmo 5.5 por 36'; el rival concede +0% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 25.2 | 23.4 | - | - |
| Triples anotados | 0.8 | 1.1 | 1.1 | - | - |
| Triples intentados | 2.4 | 3.4 | 3.5 | - | - |
| % triples | 33.3% | 32.4% | 30.7% | - | - |

#### Gui Santos: menos de 1.5 triples (68%) — Golden State Warriors @ Cleveland Cavaliers

**¿Por qué 1.2 triples?** (línea 1.5; 21.0 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 4, 2, 2, 3)
- Con 17+ minutos (hoy se esperan 21): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 13 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 17+ minutos: 3 de 13, con 2.5 de media (últimos 60 partidos)
- El rival es #5 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Su zona principal es triple frontal (32% de sus tiros, 33% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 38% (38% de acierto), penetración 25% (41% de acierto), corte 19% (71% de acierto); en recibe y tira el rival es #4 de 30 en lo que deja (#1 = el que más; 1.12 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.8 triples intentados esperados al 37%
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 21 esperados (suplente, ±5)

Razonamiento (0 factores a favor, 4 en contra):

- ❌ Minutos: 21.0 esperados (suplente, ±4.9).
- ❌ Forma: 1.6 en sus últimos 5, 0.9 esta temporada (20 partidos), 1.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.8 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 37% esperado.
- ❌ Defensa: el rival concede +7% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 2 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +11%, triples -5%, asistencias +16%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Jimmy Butler III: más tiros para él.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): 2.8 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.2 | 20.2 | 19.4 | 20.9 | 29.0 |
| Triples anotados | 1.6 | 1.4 | 0.9 | 1.1 | 2.0 |
| Triples intentados | 3.0 | 3.1 | 2.5 | 3.3 | 5.0 |
| % triples | 53.3% | 45.2% | 38.8% | 34.9% | 40.0% |

#### Anthony Black: más de 6.5 reb+ast (66%) — Orlando Magic @ Philadelphia 76ers

**¿Por qué 9.0 reb+ast?** (línea 6.5; 29.2 minutos esperados)

En corto:

- La pasó en 16 de 18 esta temporada (falló con 6, 3)
- Con 25+ minutos (hoy se esperan 29): 12 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 7 de 18 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 14 de 15, con 9.4 de media (últimos 60 partidos)
- El rival es #2 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; +7% frente a la media)
- El rival es #8 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #14 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 29.0 tiros fallados del rival y 29.5 de su equipo por partido; se queda el 11% y el 4%; el rival falla 47.6 tiros por partido (#17 de 30, #1 = el que más falla)
- Su equipo no tiene a Paolo Banchero: más tiros y balón para él
- Minutos: 29 esperados (suplente, ±5)

Razonamiento (5 factores a favor, 2 en contra):

- ❌ Minutos: 29.2 esperados (suplente, ±5.3).
- ✅ Forma: 10.0 en sus últimos 5, 10.3 esta temporada (18 partidos), 7.7 la temporada pasada (línea 6.5).
- ➖ Cómo produce rebotes: defensivos 3.5 = captura el 12.3% de los fallos del rival en pista × 46.1 fallos esperados del rival (liga 47.0) × 61% del partido; ofensivos 1.1 = 3.7% de los fallos de su equipo × 46.7.
- ➖ Cómo produce asistencias: asiste el 21.2% de las canastas de sus compañeros en pista × 19.4 canastas de compañeros esperadas (su equipo 39.6 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +7% de rebotes por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%.
- ✅ Altura: mide 6'7", 2.9 pulgadas más que los bases/escoltas del rival (+1.0% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8, 9, 7, 4, 5 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +4%, asistencias -3%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Rebotes **4.9** (por componentes 4.6 · por tasa por minuto y defensa rival 4.9): defensivos 3.5 = captura el 12.3% de los fallos del rival en pista × 46.1 fallos esperados del rival (liga 47.0) × 61% del partido; ofensivos 1.1 = 3.7% de los fallos de su equipo × 46.7.
- Asistencias **4.2** (por componentes 4.0 · por tasa por minuto y defensa rival 4.3): asiste el 21.2% de las canastas de sus compañeros en pista × 19.4 canastas de compañeros esperadas (su equipo 39.6 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 31.3 | 31.4 | 29.6 | 30.8 |
| Rebotes | 5.2 | 4.4 | 5.1 | 3.8 | 3.0 |
| % de los fallos del rival que captura | 15.7% | 11.4% | 13.1% | 10.8% | 8.3% |
| % de los fallos de su equipo que captura | 4.7% | 3.7% | 4.2% | 2.5% | 1.6% |
| Asistencias | 4.8 | 5.0 | 5.2 | 3.5 | 3.6 |
| % de las canastas de compañeros que asiste | 24.9% | 22.0% | 23.6% | 16.2% | 15.8% |
| Pérdidas por jugada | 24.8% | 21.6% | 19.1% | 12.6% | 14.9% |

#### Tyrese Maxey: menos de 2.5 triples (66%) — Orlando Magic @ Philadelphia 76ers

**¿Por qué 1.8 triples?** (línea 2.5; 34.4 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 3, 4, 5, 3)
- Con 30+ minutos (hoy se esperan 34): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 11 de 21, con 2.4 de media (últimos 60 partidos)
- El rival es #23 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): creado 38% (39% de acierto), penetración 37% (62% de acierto), recibe y tira 19% (27% de acierto); en creado el rival es #9 de 30 en lo que deja (#1 = el que más; 0.95 puntos por tiro frente a 0.93 de media)
- Oportunidades: 5.4 triples intentados esperados al 35%
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 34 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 34.4 esperados (titular, ±4.1).
- ✅ Forma: 1.0 en sus últimos 5, 2.1 esta temporada (24 partidos), 2.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.4 triples intentados (su ritmo 6.7 por 36'; el rival concede -3% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'2", 3.3 pulgadas menos que los bases/escoltas del rival (-1.2% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 3, 1, 4 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -10%, asistencias +1%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Jaylen Brown: más tiros para él, falla en partidos normales (9 de 24 esta temporada).
- Triples **1.8** (por componentes 1.9 · por tasa por minuto y defensa rival 1.8): 5.4 triples intentados (su ritmo 6.7 por 36'; el rival concede -3% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.0 | 34.2 | 35.4 | 37.3 | 38.5 |
| Triples anotados | 1.0 | 1.4 | 2.1 | 2.9 | 2.8 |
| Triples intentados | 6.0 | 5.8 | 6.6 | 8.1 | 8.2 |
| % triples | 16.7% | 24.1% | 32.3% | 36.2% | 33.3% |

#### AJ Green: más de 0.5 asistencias (66%) — Milwaukee Bucks @ Memphis Grizzlies

**¿Por qué 1.5 asistencias?** (línea 0.5; 19.9 minutos esperados)

En corto:

- La pasó en 15 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 16+ minutos (hoy se esperan 20): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (20 min frente a 14): con 16+ minutos, esta temporada y la pasada, la pasó 58 de 67 (87%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 15 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 10 de 13, con 1.4 de media (últimos 60 partidos)
- El rival es #16 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.5%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- El rival no tiene a Ty Jerome (4.8 asistencias por partido)
- Minutos: 20 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 19.9 esperados (suplente, ±5.8).
- ✅ Forma: 1.8 en sus últimos 5, 1.2 esta temporada (23 partidos), 2.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 10.5% de las canastas de sus compañeros en pista × 14.4 canastas de compañeros esperadas (su equipo 41.0 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Ty Jerome (titular); +1.5% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma (14 partidos): 30.2 min vs 25.5 con él; reb +17%/min.
- ⚠️ partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Asistencias **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): asiste el 10.5% de las canastas de sus compañeros en pista × 14.4 canastas de compañeros esperadas (su equipo 41.0 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.8 | 14.1 | 15.9 | 29.1 | 31.0 |
| Asistencias | 1.8 | 1.0 | 1.2 | 1.9 | 1.0 |
| % de las canastas de compañeros que asiste | 11.1% | 8.6% | 9.8% | 8.6% | 4.1% |
| Pérdidas por jugada | 10.4% | 7.4% | 9.7% | 10.4% | 20.0% |

#### Draymond Green: menos de 5.5 rebotes (66%) — Golden State Warriors @ Cleveland Cavaliers

**¿Por qué 4.2 rebotes?** (línea 5.5; 25.3 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 10, 6, 8, 6)
- Con 21+ minutos (hoy se esperan 25): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 11 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 11 de 18, con 5.4 de media (últimos 60 partidos)
- El rival es #25 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- El rival es #17 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #19 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 25.7 tiros fallados del rival y 27.9 de su equipo por partido; se queda el 12% y el 5%; el rival falla 48.3 tiros por partido (#13 de 30, #1 = el que más falla)
- Minutos: 25 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 25.3 esperados (titular, ±3.0).
- ✅ Forma: 4.8 en sus últimos 5, 4.8 esta temporada (19 partidos), 5.5 la temporada pasada (línea 5.5).
- ➖ Cómo produce rebotes: defensivos 3.1 = captura el 14.0% de los fallos del rival en pista × 45.7 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 1.1 = 4.5% de los fallos de su equipo × 48.0.
- ✅ Defensa: el rival concede -4% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -4%.
- ✅ Altura: mide 6'6", 2.0 pulgadas menos que los aleros/ala-pívots del rival (-0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 9 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +29%, triples +36%, asistencias +1%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Rebotes **4.2** (por componentes 4.2 · por tasa por minuto y defensa rival 4.2): defensivos 3.1 = captura el 14.0% de los fallos del rival en pista × 45.7 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 1.1 = 4.5% de los fallos de su equipo × 48.0.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 24.7 | 25.7 | 27.7 | 35.0 |
| Rebotes | 4.8 | 4.7 | 4.8 | 5.5 | 9.0 |
| % de los fallos del rival que captura | 12.2% | 12.5% | 13.2% | 17.4% | 24.1% |
| % de los fallos de su equipo que captura | 6.2% | 5.4% | 4.7% | 2.9% | 4.9% |


## Milwaukee Bucks @ Memphis Grizzlies

Diferencia esperada: Memphis Grizzlies por 9.5 — algo desigual: titulares hasta -1.5% de minutos.

Parte de lesiones: Myles Turner (Out); Kyle Kuzma (Out); Ty Jerome (Out); Gary Trent Jr. (Day-To-Day); Cameron Boozer (Out); Richie Saunders (Out); GG Jackson (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| MIL | Tyler Herro | 22.2 | 24.0 | +2% | 4.6 | +1.8" |
| MEM | Cam Spencer | 17.1 | 15.0 | +2% | 3.8 | -1.3" |
| MEM | Cedric Coward | 19.6 | 17.2 | +2% | 6.5 | -3.2" |
| MIL | Jaime Jaquez Jr. | 14.4 | 11.7 | +0% | 5.3 | -1.1" |
| MIL | Kel'el Ware | 13.7 | 13.1 | -0% | 10.1 | +0.6" |
| MIL | Ryan Rollins | 15.1 | 12.1 | +2% | 3.6 | -0.2" |
| MEM | Kris Murray | 7.0 | 6.9 | +3% | 3.3 | -0.2" |
| MEM | Jaylen Wells | 11.3 | 11.1 | +3% | 4.2 | -1.2" |
| MEM | Taylor Hendricks | 14.4 | 8.8 | +3% | 5.8 | +0.8" |
| MIL | Brayden Burries | 12.2 | 13.7 | +2% | 5.6 | +0.8" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Taylor Hendricks: más de 0.5 asistencias** ⚠️ suplente | **68%** | 70% | 64% | 1.4 ± 1.2 | 6/10 | 10/20 | 0 | 1.44 (69%) |
| **Brayden Burries: más de 0.5 triples** ⚠️ suplente | **68%** | 70% | 65% | 1.2 ± 1.1 | 8/10 | 20/25 | - | 1.44 (69%) |
| **AJ Green: más de 0.5 asistencias** ⚠️ suplente | **66%** | 70% | 59% | 1.5 ± 1.3 | 6/10 | 15/23 | 1, 1 | 1.44 (69%) |
| **Ousmane Dieng: menos de 1.5 triples** ⚠️ suplente | **65%** | 66% | 63% | 1.2 ± 1.2 | 5/10 | 10/15 | 1, 1, 0 | 1.47 (68%) |
| **Kel'el Ware: menos de 1.5 triples** | **64%** | 65% | 62% | 1.2 ± 1.1 | 6/10 | 18/25 | 1, 1 | 1.50 (67%) |
| **Taylor Hendricks: más de 10.5 pts+ast** ⚠️ suplente | **63%** | 71% | 52% | 15.8 ± 6.5 | 5/10 | 8/20 | 11 | 1.80 (56%) |
| **Kris Murray: más de 0.5 triples** | **63%** | 65% | 59% | 1.2 ± 1.2 | 6/10 | 9/21 | 1, 0 | 1.57 (64%) |
| **Nate Ament: menos de 13.5 pts+reb+ast** ⚠️ suplente | **62%** | 70% | 50% | 11.2 ± 6.0 | 8/10 | 19/23 | - | 1.94 (52%) |

### Fichas de los jugadores destacados

#### Taylor Hendricks (aleros/ala-pívots) vs Milwaukee Bucks

- Minutos esperados: **24.2** (± 3.5); 79 partidos en la base.
- sin Ty Jerome (20 partidos): 22.3 min vs 21.0 con él; pts +18%/min, reb +14%/min
- sin Cameron Boozer, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +1%, asistencias +2%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Taylor Hendricks: más de 0.5 asistencias** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Milwaukee Bucks contra aleros/ala-pívots en asistencias: +7% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.4 asistencias?** (línea 0.5; 24.2 minutos esperados)

En corto:

- La pasó en 10 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 7 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 7 de 15 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 8 de 10, con 1.7 de media (últimos 60 partidos)
- El rival es #4 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Asistencias esperadas: 0.9 por partido si sus compañeros metieran lo normal (tiene 0.9; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.6%
- Oportunidades: asiste el 7% de las canastas de sus compañeros con él en pista
- El rival no tiene a Kyle Kuzma (2.0 asistencias por partido)
- Su equipo no tiene a Cameron Boozer: más tiros y balón para él
- Minutos: 24 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 24.2 esperados (suplente, ±3.5).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (20 partidos), 0.9 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 7.1% de las canastas de sus compañeros en pista × 16.4 canastas de compañeros esperadas (su equipo 41.8 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +7% de asistencias por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +7%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Kyle Kuzma (titular); +1.5% en esta estadística.
- ⚠️ sin Ty Jerome (20 partidos): 22.3 min vs 21.0 con él; pts +18%/min, reb +14%/min.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +1%, asistencias +2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Asistencias **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): asiste el 7.1% de las canastas de sus compañeros en pista × 16.4 canastas de compañeros esperadas (su equipo 41.8 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.8 | 23.0 | 18.1 | 19.0 | 12.0 |
| Asistencias | 0.8 | 0.9 | 0.9 | 0.9 | 0.0 |
| % de las canastas de compañeros que asiste | 5.5% | 5.3% | 6.4% | 6.3% | 0.0% |
| Pérdidas por jugada | 13.3% | 11.8% | 12.3% | 11.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -25%, vs defensa media +12%, vs defensa débil +29%; rebotes: vs defensa fuerte -9%, vs defensa media +3%, vs defensa débil +8%; asistencias: vs defensa fuerte -9%, vs defensa media -13%, vs defensa débil +25%; triples: vs defensa fuerte -44%, vs defensa media +40%, vs defensa débil +27%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 65% | 67% | 68% |
| triple frontal | 29% | 35% | 35% | 36% |
| triple de esquina | 20% | 36% | 38% | 40% |
| pintura | 16% | 51% | 45% | 42% |
| media distancia | 1% | 41% | 41% | 43% |

#### Brayden Burries (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **24.1** (± 5.8); 25 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Brayden Burries: más de 0.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en triples: +1% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.2 triples?** (línea 0.5; 24.1 minutos esperados)

En corto:

- La pasó en 20 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 20+ minutos (hoy se esperan 24): 11 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 4 de 4, con 1.5 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (29% de sus tiros, 32% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 40% (47% de acierto), creado 29% (50% de acierto), recibe y tira 22% (28% de acierto); en penetración el rival es #24 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.7 triples intentados esperados al 32%
- El rival no tiene a Ty Jerome (1.9 triples por partido)
- Minutos: 24 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 24.1 esperados (suplente, ±5.8).
- ✅ Forma: 0.8 en sus últimos 5, 1.1 esta temporada (25 partidos) (línea 0.5).
- ➖ Cómo produce triples: 3.7 triples intentados (su ritmo 5.5 por 36'; el rival concede +0% de triples en su reparto) × 32% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +1%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ✅ Bajas del rival: sin Ty Jerome (titular); +1.7% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma: muestra insuficiente (2 partidos sin él).

- ⚠️ Alertas: suplente.
- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.7 triples intentados (su ritmo 5.5 por 36'; el rival concede +0% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 25.2 | 23.4 | - | - |
| Triples anotados | 0.8 | 1.1 | 1.1 | - | - |
| Triples intentados | 2.4 | 3.4 | 3.5 | - | - |
| % triples | 33.3% | 32.4% | 30.7% | - | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +6%, vs defensa media -15%, vs defensa débil +1%; rebotes: vs defensa fuerte +2%, vs defensa media -5%, vs defensa débil +1%; asistencias: vs defensa fuerte +0%, vs defensa media -1%, vs defensa débil +1%; triples: vs defensa fuerte +19%, vs defensa media -28%, vs defensa débil +24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 29% | 32% | 35% | 34% |
| pintura | 28% | 44% | 45% | 45% |
| bajo el aro | 24% | 68% | 67% | 68% |
| triple de esquina | 10% | 34% | 38% | 39% |
| media distancia | 8% | 45% | 41% | 42% |

#### AJ Green (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **19.9** (± 5.8); 101 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma (14 partidos): 30.2 min vs 25.5 con él; reb +17%/min
- partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe
- Su prop más probable hoy: **AJ Green: más de 0.5 asistencias** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en asistencias: +1% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.5 asistencias?** (línea 0.5; 19.9 minutos esperados)

En corto:

- La pasó en 15 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 16+ minutos (hoy se esperan 20): 5 de 6 en sus últimos 15
- Hoy juega más que de costumbre (20 min frente a 14): con 16+ minutos, esta temporada y la pasada, la pasó 58 de 67 (87%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 15 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 16+ minutos: 10 de 13, con 1.4 de media (últimos 60 partidos)
- El rival es #16 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 1.0; con él en pista metieron el 102% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.5%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- El rival no tiene a Ty Jerome (4.8 asistencias por partido)
- Minutos: 20 esperados (suplente, ±6)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 19.9 esperados (suplente, ±5.8).
- ✅ Forma: 1.8 en sus últimos 5, 1.2 esta temporada (23 partidos), 2.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce asistencias: asiste el 10.5% de las canastas de sus compañeros en pista × 14.4 canastas de compañeros esperadas (su equipo 41.0 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin Ty Jerome (titular); +1.5% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma (14 partidos): 30.2 min vs 25.5 con él; reb +17%/min.
- ⚠️ partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe.

- ⚠️ Alertas: suplente.
- Asistencias **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): asiste el 10.5% de las canastas de sus compañeros en pista × 14.4 canastas de compañeros esperadas (su equipo 41.0 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.8 | 14.1 | 15.9 | 29.1 | 31.0 |
| Asistencias | 1.8 | 1.0 | 1.2 | 1.9 | 1.0 |
| % de las canastas de compañeros que asiste | 11.1% | 8.6% | 9.8% | 8.6% | 4.1% |
| Pérdidas por jugada | 10.4% | 7.4% | 9.7% | 10.4% | 20.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +2%, vs defensa débil +1%; rebotes: vs defensa fuerte -13%, vs defensa media -1%, vs defensa débil +17%; asistencias: vs defensa fuerte -7%, vs defensa media -12%, vs defensa débil +21%; triples: vs defensa fuerte -10%, vs defensa media +14%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 65% | 39% | 35% | 34% |
| triple de esquina | 24% | 49% | 38% | 39% |
| media distancia | 4% | 37% | 41% | 42% |
| pintura | 3% | 52% | 45% | 45% |
| bajo el aro | 3% | 65% | 67% | 68% |

#### Ousmane Dieng (aleros/ala-pívots) vs Memphis Grizzlies

- Minutos esperados: **23.9** (± 8.6); 72 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma (11 partidos): 31.5 min vs 20.7 con él; ast +28%/min
- partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe
- Su prop más probable hoy: **Ousmane Dieng: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra aleros/ala-pívots en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 triples?** (línea 1.5; 23.9 minutos esperados)

En corto:

- La pasó en 10 de 15 esta temporada (falló con 3, 3, 2, 2)
- Con 20+ minutos (hoy se esperan 24): 3 de 6 en sus últimos 15
- Hoy juega más que de costumbre (24 min frente a 18): con 20+ minutos, esta temporada y la pasada, la pasó 21 de 36 (58%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 12 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 10 de 15, con 1.5 de media (últimos 60 partidos)
- El rival es #20 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (41% de sus tiros, 33% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 43% (43% de acierto), penetración 29% (55% de acierto), creado 27% (42% de acierto); en recibe y tira el rival es #27 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.2 triples intentados esperados al 34%
- El rival no tiene a Ty Jerome (1.9 triples por partido)
- Minutos: 24 esperados (suplente, ±9)

Razonamiento (2 factores a favor, 4 en contra):

- ❌ Minutos: 23.9 esperados (suplente, ±8.6).
- ❌ Forma: 1.8 en sus últimos 5, 1.1 esta temporada (15 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.2 triples intentados (su ritmo 5.9 por 36'; el rival concede +0% de triples en su reparto) × 34% esperado.
- ✅ Defensa: el rival concede -3% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'9", 1.9 pulgadas más que los aleros/ala-pívots del rival (+0.7% en esta estadística).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ❌ Bajas del rival: sin Ty Jerome (titular); +1.7% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma (11 partidos): 31.5 min vs 20.7 con él; ast +28%/min.
- ⚠️ partido desigual (no favorito por 9.5): los suplentes suelen jugar +1% de minutos si se rompe.

- ⚠️ Alertas: suplente, minutos inestables.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.2 triples intentados (su ritmo 5.9 por 36'; el rival concede +0% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 23.8 | 18.3 | 16.1 | 19.4 | 15.0 |
| Triples anotados | 1.8 | 1.5 | 1.1 | 1.1 | 0.7 |
| Triples intentados | 4.0 | 3.3 | 2.7 | 3.2 | 2.0 |
| % triples | 45.0% | 45.5% | 40.0% | 34.1% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +7%, vs defensa media -4%, vs defensa débil -9%; rebotes: vs defensa fuerte +3%, vs defensa media -12%, vs defensa débil +12%; asistencias: vs defensa fuerte -3%, vs defensa media -0%, vs defensa débil +3%; triples: vs defensa fuerte -16%, vs defensa media +4%, vs defensa débil +24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 41% | 33% | 35% | 34% |
| pintura | 20% | 43% | 45% | 45% |
| bajo el aro | 17% | 69% | 67% | 68% |
| media distancia | 14% | 40% | 41% | 42% |
| triple de esquina | 8% | 44% | 38% | 39% |

#### Kel'el Ware (pívots) vs Memphis Grizzlies

- Minutos esperados: **27.9** (± 3.7); 103 partidos en la base.
- Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Kyle Kuzma: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Kel'el Ware: menos de 1.5 triples** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra pívots en triples: -5% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 triples?** (línea 1.5; 27.9 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 3, 2, 2, 2)
- Con 24+ minutos (hoy se esperan 28): 3 de 7 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 9 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 24+ minutos: 7 de 8, con 1.2 de media (últimos 60 partidos)
- El rival es #21 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 34% de acierto); el rival es #28 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 32% (40% de acierto), palmeo 22% (52% de acierto), corte 18% (79% de acierto); en recibe y tira el rival es #27 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 35%
- El rival no tiene a Ty Jerome (1.9 triples por partido)
- Minutos: 28 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 27.9 esperados (titular, ±3.7).
- ✅ Forma: 1.4 en sus últimos 5, 0.9 esta temporada (25 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 4.5 por 36'; el rival concede +0% de triples en su reparto) × 35% esperado.
- ✅ Defensa: el rival concede -7% de triples por minuto a pívots (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ❌ Bajas del rival: sin Ty Jerome (titular); +1.7% en esta estadística.
- ⚠️ Myles Turner ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Kyle Kuzma: muestra insuficiente (2 partidos sin él).

- Triples **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): 3.5 triples intentados (su ritmo 4.5 por 36'; el rival concede +0% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.0 | 26.3 | 21.4 | 22.4 | 21.0 |
| Triples anotados | 1.4 | 1.2 | 0.9 | 1.2 | 1.0 |
| Triples intentados | 3.6 | 3.0 | 2.8 | 3.1 | 1.5 |
| % triples | 38.9% | 40.0% | 31.4% | 39.0% | 66.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -12%, vs defensa media +9%, vs defensa débil +11%; rebotes: vs defensa fuerte -5%, vs defensa media -0%, vs defensa débil +7%; asistencias: vs defensa fuerte -5%, vs defensa media +3%, vs defensa débil +5%; triples: vs defensa fuerte -16%, vs defensa media +2%, vs defensa débil +13%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 48% | 68% | 67% | 68% |
| triple frontal | 27% | 34% | 35% | 34% |
| pintura | 15% | 35% | 45% | 45% |
| triple de esquina | 8% | 42% | 38% | 39% |
| media distancia | 2% | 38% | 41% | 42% |

## Charlotte Hornets @ Washington Wizards

Diferencia esperada: Washington Wizards por 1.5.

Parte de lesiones: Justin Champagnie (Out); Jamir Watkins (Out); Tristan Vukcevic (Out); Kon Knueppel (Out); Felix Okpara (Suspension).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| WSH | Anthony Davis | 23.8 | 24.4 | +0% | 10.4 | +1.9" |
| CHA | Naz Reid | 21.1 | 19.2 | +7% | 9.7 | -3.0" |
| WSH | AJ Dybantsa | 18.0 | 19.6 | +0% | 7.3 | +0.9" |
| WSH | Kyshawn George | 18.2 | 18.7 | +1% | 4.6 | -0.1" |
| CHA | Moussa Diabate | 12.2 | 12.0 | +5% | 11.5 | +1.3" |
| WSH | Trae Young | 16.7 | 16.6 | -1% | 2.6 | -1.4" |
| CHA | Brandon Miller | 20.5 | 17.6 | +4% | 4.9 | -1.7" |
| CHA | Grayson Allen | 15.7 | 14.0 | +0% | 3.7 | -1.9" |
| CHA | Coby White | 21.5 | 21.8 | +0% | 3.7 | -0.9" |
| WSH | Alex Sarr | 10.4 | 6.9 | -2% | 5.6 | +1.9" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Alex Sarr: más de 0.5 triples** | **65%** | 67% | 62% | 1.1 ± 1.1 | 8/10 | 16/23 | 1, 1, 0, 1, 0 | 1.52 (66%) |
| **Moussa Diabate: más de 0.5 robos** | **64%** | 69% | 57% | 1.4 ± 1.3 | 7/10 | 13/19 | 2, 2, 1, 1, 0 | 1.69 (59%) |
| **Kyshawn George: más de 0.5 robos** | **62%** | 65% | 57% | 1.1 ± 1.0 | 8/10 | 15/24 | 2, 1, 0, 1, 2 | 1.68 (60%) |
| **AJ Dybantsa: menos de 3.5 asistencias** | **62%** | 63% | 60% | 3.0 ± 1.8 | 6/10 | 15/20 | 4, 1 | 1.56 (64%) |
| **AJ Dybantsa: menos de 1.5 triples** | **62%** | 61% | 63% | 1.3 ± 1.1 | 5/10 | 14/20 | 2, 1 | 1.49 (67%) |
| **Naz Reid: más de 17.5 puntos** | **61%** | 67% | 52% | 21.1 ± 5.7 | 6/10 | 11/22 | 16, 12, 18, 9, 28 | 1.82 (55%) |
| **Grayson Allen: más de 0.5 robos** | **60%** | 63% | 56% | 1.1 ± 1.1 | 7/10 | 10/18 | 0, 0, 0, 1 | 1.69 (59%) |
| **Moussa Diabate: más de 9.5 puntos** | **60%** | 65% | 53% | 12.2 ± 5.0 | 7/10 | 11/19 | 7, 10, 11, 11, 12 | 1.76 (57%) |

### Fichas de los jugadores destacados

#### Alex Sarr (pívots) vs Charlotte Hornets

- Minutos esperados: **25.1** (± 4.3); 71 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Alex Sarr: más de 0.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra pívots en triples: +12% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.1 triples?** (línea 0.5; 25.1 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 21+ minutos (hoy se esperan 25): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 21+ minutos: 10 de 13, con 1.2 de media (últimos 60 partidos)
- El rival es #2 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +20% frente a la media)
- Su zona principal es triple frontal (24% de sus tiros, 35% de acierto); el rival es #1 de 30 en acierto que deja ahí (37%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 49% (38% de acierto), penetración 16% (58% de acierto), corte 15% (72% de acierto); en recibe y tira el rival es #1 de 30 en lo que deja (#1 = el que más; 1.17 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.9 triples intentados esperados al 36%
- Minutos: 25 esperados (titular, ±4)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 25.1 esperados (titular, ±4.3).
- ✅ Forma: 0.6 en sus últimos 5, 1.1 esta temporada (23 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 2.9 triples intentados (su ritmo 4.3 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.
- ✅ Defensa: el rival concede +20% de triples por minuto a pívots (defensa débil); ajuste aplicado +12%; en su zona principal (triple) el rival concede 37% (liga 35%).
- ✅ Altura: mide 7'0", 1.9 pulgadas más que los pívots del rival (+0.7% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 0, 1, 0 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.1): 2.9 triples intentados (su ritmo 4.3 por 36'; el rival concede -2% de triples en su reparto) × 36% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.4 | 25.0 | 26.3 | 27.2 | 27.6 |
| Triples anotados | 0.6 | 1.1 | 1.1 | 1.0 | 0.6 |
| Triples intentados | 2.6 | 3.0 | 3.3 | 3.1 | 2.2 |
| % triples | 23.1% | 36.7% | 32.9% | 33.3% | 27.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +9%, vs defensa débil -1%; rebotes: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +8%; asistencias: vs defensa fuerte +3%, vs defensa media -14%, vs defensa débil +10%; triples: vs defensa fuerte -13%, vs defensa media +7%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 76% | 67% | 68% |
| pintura | 31% | 39% | 45% | 45% |
| triple frontal | 24% | 35% | 35% | 37% |
| media distancia | 7% | 36% | 41% | 38% |
| triple de esquina | 6% | 32% | 38% | 38% |

#### Moussa Diabate (aleros/ala-pívots) vs Washington Wizards

- Minutos esperados: **33.1** (± 3.2); 94 partidos en la base.
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Moussa Diabate: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Washington Wizards contra aleros/ala-pívots en robos: +13% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.4 robos?** (línea 0.5; 33.1 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 7 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 29+ minutos: 8 de 14, con 1.2 de media (últimos 60 partidos)
- El rival es #3 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +13% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.5 balones por partido con él en pista y robó el 12%
- El rival es #13 de 30 en balones que pierde (#1 = el que más; 14.3 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 33.1 esperados (titular, ±3.2).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (19 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.1% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +13% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +13%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 2, 1, 1, 0 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.4** (por componentes 1.2 · por tasa por minuto y defensa rival 1.4): roba el 14.1% de las pérdidas del rival en pista × 12.8 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 32.7 | 30.8 | 26.1 | 32.8 |
| Robos | 1.4 | 1.0 | 1.3 | 0.7 | 1.2 |
| % de las pérdidas del rival que roba | 16.3% | 11.8% | 16.0% | 10.9% | 15.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +2%, vs defensa débil +10%; rebotes: vs defensa fuerte -6%, vs defensa media -8%, vs defensa débil +9%; asistencias: vs defensa fuerte +19%, vs defensa media +3%, vs defensa débil -20%; triples: vs defensa fuerte +167%, vs defensa media -100%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 75% | 73% | 67% | 69% |
| pintura | 22% | 37% | 45% | 42% |
| media distancia | 2% | 38% | 41% | 43% |
| triple frontal | 1% | 34% | 35% | 35% |
| triple de esquina | 0% | 39% | 38% | 40% |

#### Kyshawn George (aleros/ala-pívots) vs Charlotte Hornets

- Minutos esperados: **34.9** (± 3.2); 72 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kyshawn George: más de 0.5 robos** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Charlotte Hornets contra aleros/ala-pívots en robos: -6% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 1.1 robos?** (línea 0.5; 34.9 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 12 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 13 de 16, con 1.2 de media (últimos 60 partidos)
- El rival es #21 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.2 balones por partido con él en pista y robó el 15%
- El rival es #5 de 30 en balones que pierde (#1 = el que más; 15.0 por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 34.9 esperados (titular, ±3.2).
- ✅ Forma: 1.4 en sus últimos 5, 0.9 esta temporada (24 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.2% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -6% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -6%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0, 1, 2 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): roba el 12.2% de las pérdidas del rival en pista × 13.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.4 | 35.4 | 34.0 | 28.9 | 27.4 |
| Robos | 1.4 | 1.1 | 0.9 | 1.0 | 1.2 |
| % de las pérdidas del rival que roba | 22.6% | 15.3% | 11.2% | 12.9% | 17.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -4%, vs defensa débil +13%; rebotes: vs defensa fuerte -13%, vs defensa media +14%, vs defensa débil +8%; asistencias: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +12%; triples: vs defensa fuerte -0%, vs defensa media +22%, vs defensa débil -15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 35% | 35% | 37% |
| pintura | 22% | 41% | 45% | 45% |
| bajo el aro | 21% | 69% | 67% | 68% |
| media distancia | 12% | 40% | 41% | 38% |
| triple de esquina | 11% | 49% | 38% | 38% |

#### AJ Dybantsa (aleros/ala-pívots) vs Charlotte Hornets

- Minutos esperados: **35.3** (± 3.0); 20 partidos en la base.
- Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **AJ Dybantsa: menos de 3.5 asistencias** (62%). Con 80% de probabilidad: más de 1.5 / menos de 4.5.
- Defensa de Charlotte Hornets contra aleros/ala-pívots en asistencias: -3% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 3.0 asistencias?** (línea 3.5; 35.3 minutos esperados)

En corto:

- La pasó en 15 de 20 esta temporada (falló con 4, 7, 6, 6)
- Con 31+ minutos (hoy se esperan 35): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 8 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 5 de 9, con 3.4 de media (últimos 60 partidos)
- El rival es #22 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.8; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.5%
- Oportunidades: asiste el 13% de las canastas de sus compañeros con él en pista
- Minutos: 35 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 35.3 esperados (titular, ±3.0).
- ✅ Forma: 2.8 en sus últimos 5, 3.0 esta temporada (20 partidos) (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 12.9% de las canastas de sus compañeros en pista × 23.0 canastas de compañeros esperadas (su equipo 40.1 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 4, 1 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Justin Champagnie ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jamir Watkins ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **3.0** (por componentes 3.0 · por tasa por minuto y defensa rival 3.0): asiste el 12.9% de las canastas de sus compañeros en pista × 23.0 canastas de compañeros esperadas (su equipo 40.1 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 35.5 | 34.5 | - | 31.5 |
| Asistencias | 2.8 | 3.8 | 3.0 | - | 2.5 |
| % de las canastas de compañeros que asiste | 12.2% | 16.1% | 12.8% | - | 14.0% |
| Pérdidas por jugada | 10.2% | 10.5% | 11.7% | - | 8.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +7%, vs defensa débil -11%; rebotes: vs defensa fuerte -5%, vs defensa débil +2%; asistencias: vs defensa fuerte -2%, vs defensa media -12%, vs defensa débil +28%; triples: vs defensa fuerte -7%, vs defensa media -62%, vs defensa débil +54%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 64% | 67% | 68% |
| pintura | 28% | 37% | 45% | 45% |
| media distancia | 14% | 40% | 41% | 38% |
| triple frontal | 14% | 30% | 35% | 37% |
| triple de esquina | 11% | 33% | 38% | 38% |

#### Naz Reid (pívots) vs Washington Wizards

- Minutos esperados: **35.7** (± 3.9); 110 partidos en la base.
- Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Naz Reid: más de 17.5 puntos** (61%). Con 80% de probabilidad: más de 15.5 / menos de 26.5.
- Defensa de Washington Wizards contra pívots en puntos: +7% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 21.1 puntos?** (línea 17.5; 35.7 minutos esperados)

En corto:

- La pasó en 11 de 22 esta temporada (falló con 9, 16, 12, 17)
- Con 32+ minutos (hoy se esperan 36): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a pívots: 4 de 16 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 32+ minutos: 4 de 6, con 20.2 de media (últimos 60 partidos)
- El rival es #1 de 30 en puntos que concede a pívots por minuto (#1 = el que más concede; +15% frente a la media)
- Su zona principal es triple frontal (34% de sus tiros, 34% de acierto); el rival es #16 de 30 en acierto que deja ahí (35%, liga 35%)
- Su segunda zona es pintura (26% de sus tiros, 41% de acierto); el rival es #29 de 30 en acierto que deja ahí (42%, liga 45%)
- El rival es #6 de 30 en tiros libres que concede a pívots (#1 = el que más; +9% frente a la media)
- Puntería: en sus últimos 10 metió el 80% de las canastas esperadas por sus tipos de tiro (viene frío: suele volver a su nivel)
- Cómo tira (últimos 15): penetración 42% (41% de acierto), recibe y tira 27% (37% de acierto), creado 16% (26% de acierto); en penetración el rival es #15 de 30 en lo que deja (#1 = el que más; 1.09 puntos por tiro frente a 1.07 de media)
- Oportunidades: 17.6 tiros de campo y 4.2 libres esperados (1.03 puntos por tiro)
- Transición: el rival concede 13.8 puntos por partido al contraataque (#14 de 30, #1 = el que más); él anota 1.5 así por partido (ajuste aplicado -0.0%)
- Minutos: 36 esperados (titular, ±4)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 35.7 esperados (titular, ±3.9).
- ✅ Forma: 19.6 en sus últimos 5, 18.1 esta temporada (22 partidos), 13.2 la temporada pasada (línea 17.5).
- ➖ Cómo produce puntos: 17.6 tiros de campo (su ritmo 17.9 por 36'; el rival concede +4% de tiros) × 1.03 puntos por tiro [triple frontal 34% de sus tiros al 34% (rival concede 35%, liga 35%); pintura 26% de sus tiros al 41% (rival concede 42%, liga 45%); bajo el aro 19% de sus tiros al 66% (rival concede 69%, liga 67%); triple de esquina 13% de sus tiros al 41% (rival concede 40%, liga 38%)] + 4.2 tiros libres × 74%.
- ✅ Defensa: el rival concede +15% de puntos por minuto a pívots (defensa débil); ajuste aplicado +7%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Altura: mide 6'9", 3.0 pulgadas menos que los pívots del rival (-0.6% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 16, 12, 18, 9, 28 (2 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Kon Knueppel ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Puntos **21.1** (por componentes 21.2 · por tasa por minuto y defensa rival 20.7): 17.6 tiros de campo (su ritmo 17.9 por 36'; el rival concede +4% de tiros) × 1.03 puntos por tiro [triple frontal 34% de sus tiros al 34% (rival concede 35%, liga 35%); pintura 26% de sus tiros al 41% (rival concede 42%, liga 45%); bajo el aro 19% de sus tiros al 66% (rival concede 69%, liga 67%); triple de esquina 13% de sus tiros al 41% (rival concede 40%, liga 38%)] + 4.2 tiros libres × 74%.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 35.6 | 32.5 | 26.1 | 27.2 |
| Puntos | 19.6 | 19.2 | 18.1 | 13.4 | 16.6 |
| Tiros de campo intentados | 15.0 | 17.3 | 16.9 | 11.1 | 15.8 |
| % tiros de campo | 40.0% | 36.4% | 38.5% | 45.8% | 40.5% |
| Triples intentados | 6.0 | 7.4 | 7.0 | 5.7 | 6.6 |
| % triples | 36.7% | 33.8% | 34.6% | 36.6% | 33.3% |
| Tiros libres intentados | 6.6 | 5.3 | 3.8 | 1.6 | 2.6 |
| % tiros libres | 81.8% | 77.4% | 72.3% | 72.7% | 61.5% |
| Jugadas que usa por 36 min | 21.3 | 22.2 | 23.3 | 18.5 | 25.3 |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -8%, vs defensa media +2%, vs defensa débil +6%; rebotes: vs defensa fuerte -3%, vs defensa media +3%, vs defensa débil +1%; asistencias: vs defensa fuerte -14%, vs defensa media -5%, vs defensa débil +19%; triples: vs defensa fuerte +3%, vs defensa media -7%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 34% | 34% | 35% | 35% |
| pintura | 26% | 41% | 45% | 42% |
| bajo el aro | 19% | 66% | 67% | 69% |
| triple de esquina | 13% | 41% | 38% | 40% |
| media distancia | 8% | 36% | 41% | 43% |

## Orlando Magic @ Philadelphia 76ers

Diferencia esperada: Philadelphia 76ers por 3.5.

Parte de lesiones: Dean Wade (Out); Jaylen Brown (Out); Jonathan Isaac (Out); Paolo Banchero (Out); Alex Morales (Day-To-Day); Ariel Hukporti (Out); Izaiyah Nelson (Out); Noah Penda (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| ORL | Franz Wagner | 25.0 | 25.7 | +0% | 7.1 | +1.7" |
| PHI | Tyrese Maxey | 22.8 | 21.3 | -0% | 3.8 | -3.3" |
| ORL | Desmond Bane | 18.3 | 19.3 | -2% | 3.9 | +1.9" |
| PHI | VJ Edgecombe | 14.4 | 15.2 | +0% | 5.5 | -0.3" |
| PHI | LeBron James | 19.1 | 19.8 | +0% | 6.4 | +0.0" |
| ORL | Wendell Carter Jr. | 12.6 | 11.7 | -1% | 8.5 | -2.1" |
| PHI | Joel Embiid | 20.4 | 20.9 | -4% | 8.5 | +1.9" |
| ORL | Anthony Black | 14.7 | 10.3 | -1% | 4.9 | +2.9" |
| ORL | Tristan da Silva | 12.4 | 13.8 | +0% | 4.2 | -0.3" |
| PHI | Kentavious Caldwell-Pope | 7.6 | 6.9 | +0% | 2.9 | -0.3" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| VJ Edgecombe | **más de 2.5 asistencias** | **81%** | 1.24 | 4.3 | 10/10 |
| Tyrese Maxey | **más de 3.5 asistencias** | **76%** | 1.31 | 5.1 | 10/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Dominick Barlow: menos de 0.5 triples** | **75%** | 75% | 75% | 0.3 ± 0.6 | 9/10 | 6/7 | 0, 0, 1 | 1.25 (80%) |
| **Kentavious Caldwell-Pope: más de 0.5 triples** ⚠️ suplente | **70%** | 74% | 64% | 1.4 ± 1.2 | 9/10 | 21/25 | 2, 1, 0 | 1.46 (69%) |
| **Anthony Black: más de 0.5 triples** ⚠️ suplente | **68%** | 72% | 63% | 1.4 ± 1.2 | 6/10 | 13/18 | 2, 1, 3, 4, 1 | 1.48 (68%) |
| **Anthony Black: más de 6.5 reb+ast** ⚠️ suplente | **66%** | 75% | 53% | 9.0 ± 3.6 | 9/10 | 16/18 | 8, 9, 7, 4, 5 | 1.79 (56%) |
| **Tyrese Maxey: menos de 2.5 triples** | **66%** | 70% | 60% | 1.8 ± 1.4 | 8/10 | 14/24 | 3, 3, 1, 4 | 1.57 (64%) |
| **LeBron James: más de 0.5 robos** | **62%** | 66% | 57% | 1.1 ± 1.1 | 4/10 | 13/19 | 0, 3, 0 | 1.66 (60%) |
| **Kentavious Caldwell-Pope: más de 8.5 pts+reb+ast** ⚠️ suplente | **62%** | 69% | 52% | 12.3 ± 5.8 | 7/10 | 14/25 | 17, 9, 4 | 1.80 (56%) |
| **Franz Wagner: menos de 1.5 triples** | **61%** | 59% | 64% | 1.4 ± 1.2 | 8/10 | 15/22 | 1, 0, 1, 1 | 1.46 (69%) |

### Fichas de los jugadores destacados

#### Dominick Barlow (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **21.6** (± 5.5); 88 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos -0%, triples +4%, asistencias -0%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- cambio de rol esta temporada (por minuto): pts +68%, reb +48%; se da más peso a la línea de la casa
- Su prop más probable hoy: **Dominick Barlow: menos de 0.5 triples** (75%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -8%.

**¿Por qué 0.3 triples?** (línea 0.5; 21.6 minutos esperados)

En corto:

- La pasó en 6 de 7 esta temporada; los fallos, en partidos raros (jugó 11 min)
- Con 18+ minutos (hoy se esperan 22): 4 de 4 en sus últimos 15
- Hoy juega más que de costumbre (22 min frente a 18): con 18+ minutos, esta temporada y la pasada, la pasó 43 de 58 (74%)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 11 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 10 de 14, con 0.3 de media (últimos 60 partidos)
- El rival es #21 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple de esquina (14% de sus tiros, 30% de acierto); el rival es #10 de 30 en acierto que deja ahí (39%, liga 38%)
- Cómo tira (últimos 15): penetración 30% (74% de acierto), corte 22% (93% de acierto), aro 17% (73% de acierto); en penetración el rival es #19 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.07 de media)
- Oportunidades: 1.1 triples intentados esperados al 31%
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 22 esperados (titular, ±5)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 21.6 esperados (titular, ±5.5).
- ✅ Forma: 0.0 en sus últimos 5, 0.1 esta temporada (7 partidos), 0.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 1.1 triples intentados (su ritmo 1.8 por 36'; el rival concede -3% de triples en su reparto) × 31% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -1%; en su zona principal (esquina3) el rival concede 39% (liga 38%).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos -0%, triples +4%, asistencias -0%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ cambio de rol esta temporada (por minuto): pts +68%, reb +48%; se da más peso a la línea de la casa.

- ⚠️ Alertas: sin Jaylen Brown: más tiros para él.
- Triples **0.3** (por componentes 0.3 · por tasa por minuto y defensa rival 0.3): 1.1 triples intentados (su ritmo 1.8 por 36'; el rival concede -3% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 18.2 | 19.9 | 22.1 | 21.7 |
| Triples anotados | 0.0 | 0.1 | 0.1 | 0.3 | 0.3 |
| Triples intentados | 0.0 | 0.2 | 0.3 | 1.0 | 1.3 |
| % triples | - | 50.0% | 50.0% | 25.0% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media +2%, vs defensa débil -2%; rebotes: vs defensa fuerte -0%, vs defensa media +8%, vs defensa débil -4%; asistencias: vs defensa fuerte +3%, vs defensa media -33%, vs defensa débil +23%; triples: vs defensa fuerte +20%, vs defensa media +10%, vs defensa débil -31%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 60% | 71% | 67% | 68% |
| pintura | 20% | 45% | 45% | 44% |
| triple de esquina | 14% | 30% | 38% | 39% |
| triple frontal | 4% | 34% | 35% | 35% |
| media distancia | 3% | 35% | 41% | 43% |

#### Kentavious Caldwell-Pope (bases/escoltas) vs Orlando Magic

- Minutos esperados: **25.7** (± 4.8); 76 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +5%, asistencias -1%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Kentavious Caldwell-Pope: más de 0.5 triples** (70%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra bases/escoltas en triples: -1% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.4 triples?** (línea 0.5; 25.7 minutos esperados)

En corto:

- La pasó en 21 de 25 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 9 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 10 de 10, con 1.6 de media (últimos 60 partidos)
- El rival es #23 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 68% (47% de acierto), creado 17% (46% de acierto), penetración 13% (20% de acierto); en recibe y tira el rival es #2 de 30 en lo que deja (#1 = el que más; 1.14 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 37%
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 26 esperados (suplente, ±5)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.7 esperados (suplente, ±4.8).
- ✅ Forma: 1.4 en sus últimos 5, 1.4 esta temporada (25 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 5.1 por 36'; el rival concede -3% de triples en su reparto) × 37% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -1%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 9 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (9 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples +5%, asistencias -1%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **1.4** (por componentes 1.3 · por tasa por minuto y defensa rival 1.5): 3.6 triples intentados (su ritmo 5.1 por 36'; el rival concede -3% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 26.2 | 24.0 | 21.3 | 21.0 |
| Triples anotados | 1.4 | 1.5 | 1.4 | 1.1 | 1.0 |
| Triples intentados | 3.2 | 3.4 | 3.2 | 3.4 | 3.7 |
| % triples | 43.8% | 44.1% | 43.8% | 31.6% | 27.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -19%, vs defensa media +15%, vs defensa débil +7%; rebotes: vs defensa fuerte +1%, vs defensa media +5%, vs defensa débil -6%; asistencias: vs defensa fuerte -2%, vs defensa media -8%, vs defensa débil +8%; triples: vs defensa fuerte -28%, vs defensa media +22%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 36% | 35% | 35% |
| triple de esquina | 19% | 39% | 38% | 39% |
| media distancia | 19% | 46% | 41% | 43% |
| pintura | 15% | 44% | 45% | 44% |
| bajo el aro | 11% | 60% | 67% | 68% |

#### Anthony Black (bases/escoltas) vs Philadelphia 76ers

- Minutos esperados: **29.2** (± 5.3); 91 partidos en la base.
- sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +4%, asistencias -3%)
- Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Anthony Black: más de 0.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Philadelphia 76ers contra bases/escoltas en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.4 triples?** (línea 0.5; 29.2 minutos esperados)

En corto:

- La pasó en 13 de 18 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 9 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 9 de 13, con 1.5 de media (últimos 60 partidos)
- El rival es #25 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 33% de acierto); el rival es #21 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 46% (44% de acierto), recibe y tira 33% (26% de acierto), creado 12% (55% de acierto); en penetración el rival es #3 de 30 en lo que deja (#1 = el que más; 1.15 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.3 triples intentados esperados al 34%
- Su equipo no tiene a Paolo Banchero: más tiros y balón para él
- Minutos: 29 esperados (suplente, ±5)

Razonamiento (2 factores a favor, 4 en contra):

- ❌ Minutos: 29.2 esperados (suplente, ±5.3).
- ❌ Forma: 0.2 en sus últimos 5, 1.6 esta temporada (18 partidos), 1.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 4.3 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede -5% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'7", 2.9 pulgadas más que los bases/escoltas del rival (+1.0% en esta estadística).
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 3, 4, 1 (5 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Paolo Banchero, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +4%, asistencias -3%).
- ⚠️ Paolo Banchero ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente.
- Triples **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): 4.3 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 31.3 | 31.4 | 29.6 | 30.8 |
| Triples anotados | 0.2 | 1.1 | 1.6 | 1.5 | 2.2 |
| Triples intentados | 1.6 | 3.6 | 4.2 | 4.5 | 5.0 |
| % triples | 12.5% | 30.6% | 37.3% | 32.7% | 44.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -20%, vs defensa débil +14%; rebotes: vs defensa fuerte -5%, vs defensa media +7%, vs defensa débil +2%; asistencias: vs defensa fuerte -10%, vs defensa media -3%, vs defensa débil +15%; triples: vs defensa fuerte -8%, vs defensa media +3%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 28% | 68% | 67% | 68% |
| triple frontal | 27% | 33% | 35% | 34% |
| pintura | 27% | 36% | 45% | 43% |
| triple de esquina | 12% | 37% | 38% | 37% |
| media distancia | 7% | 35% | 41% | 40% |

#### Tyrese Maxey (bases/escoltas) vs Orlando Magic

- Minutos esperados: **34.4** (± 4.1); 109 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -10%, asistencias +1%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Tyrese Maxey: menos de 2.5 triples** (66%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Orlando Magic contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.8 triples?** (línea 2.5; 34.4 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 3, 4, 5, 3)
- Con 30+ minutos (hoy se esperan 34): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 8 de 14 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 11 de 21, con 2.4 de media (últimos 60 partidos)
- El rival es #23 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 36% de acierto); el rival es #15 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): creado 38% (39% de acierto), penetración 37% (62% de acierto), recibe y tira 19% (27% de acierto); en creado el rival es #9 de 30 en lo que deja (#1 = el que más; 0.95 puntos por tiro frente a 0.93 de media)
- Oportunidades: 5.4 triples intentados esperados al 35%
- Su equipo no tiene a Jaylen Brown: más tiros y balón para él
- Minutos: 34 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 34.4 esperados (titular, ±4.1).
- ✅ Forma: 1.0 en sus últimos 5, 2.1 esta temporada (24 partidos), 2.6 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.4 triples intentados (su ritmo 6.7 por 36'; el rival concede -3% de triples en su reparto) × 35% esperado.
- ➖ Defensa: el rival concede -3% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -2%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'2", 3.3 pulgadas menos que los bases/escoltas del rival (-1.2% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 3, 1, 4 (1 de 4 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (8 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -10%, asistencias +1%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin Jaylen Brown: más tiros para él, falla en partidos normales (9 de 24 esta temporada).
- Triples **1.8** (por componentes 1.9 · por tasa por minuto y defensa rival 1.8): 5.4 triples intentados (su ritmo 6.7 por 36'; el rival concede -3% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.0 | 34.2 | 35.4 | 37.3 | 38.5 |
| Triples anotados | 1.0 | 1.4 | 2.1 | 2.9 | 2.8 |
| Triples intentados | 6.0 | 5.8 | 6.6 | 8.1 | 8.2 |
| % triples | 16.7% | 24.1% | 32.3% | 36.2% | 33.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -1%, vs defensa débil +5%; rebotes: vs defensa fuerte -10%, vs defensa media +3%, vs defensa débil +12%; asistencias: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +14%; triples: vs defensa fuerte -12%, vs defensa media +8%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 36% | 35% | 35% |
| bajo el aro | 28% | 67% | 67% | 68% |
| pintura | 20% | 42% | 45% | 44% |
| media distancia | 13% | 42% | 41% | 43% |
| triple de esquina | 3% | 28% | 38% | 39% |

#### LeBron James (aleros/ala-pívots) vs Orlando Magic

- Minutos esperados: **33.2** (± 3.4); 92 partidos en la base.
- Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jaylen Brown, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +6%, asistencias +1%)
- Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **LeBron James: más de 0.5 robos** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Orlando Magic contra aleros/ala-pívots en robos: +5% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.1 robos?** (línea 0.5; 33.2 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 9 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 13 de 19, con 1.3 de media (últimos 60 partidos)
- El rival es #11 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 7.4 balones por partido con él en pista y robó el 8%
- El rival es #14 de 30 en balones que pierde (#1 = el que más; 14.1 por partido)
- Minutos: 33 esperados (titular, ±3)

Razonamiento (3 factores a favor, 3 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±3.4).
- ✅ Forma: 0.6 en sus últimos 5, 1.0 esta temporada (19 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.7% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +5% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +5%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 3, 0 (1 de 3 a favor).
- ❌ Últimos 10: la habría pasado 4 de 10.
- ⚠️ Dean Wade ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jaylen Brown, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples +6%, asistencias +1%).
- ⚠️ Jaylen Brown ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 11.7% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.6 | 32.6 | 32.7 | 32.8 | 32.3 |
| Robos | 0.6 | 0.6 | 1.0 | 1.2 | 1.0 |
| % de las pérdidas del rival que roba | 7.0% | 8.1% | 11.9% | 12.4% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +8%, vs defensa débil -1%; rebotes: vs defensa fuerte -10%, vs defensa media +0%, vs defensa débil +11%; asistencias: vs defensa fuerte -13%, vs defensa media +7%, vs defensa débil +9%; triples: vs defensa fuerte -7%, vs defensa media +27%, vs defensa débil -15%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 74% | 67% | 68% |
| triple frontal | 22% | 34% | 35% | 35% |
| pintura | 22% | 42% | 45% | 44% |
| media distancia | 15% | 41% | 41% | 43% |
| triple de esquina | 6% | 36% | 38% | 39% |

## Golden State Warriors @ Cleveland Cavaliers

Diferencia esperada: Cleveland Cavaliers por 3.5.

Parte de lesiones: De'Anthony Melton (Day-To-Day); Charles Bassey (Day-To-Day); Moses Moody (Out); Craig Porter Jr. (Day-To-Day); Norchad Omier (Out); Meleek Thomas (Day-To-Day); Nae'Qwan Tomlin (Out); Jimmy Butler III (Out); Draymond Green (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| GS | Brandin Podziemski | 18.8 | 16.7 | -0% | 5.3 | -0.4" |
| CLE | Donovan Mitchell | 25.3 | 27.8 | +1% | 4.5 | -0.6" |
| CLE | James Harden | 18.8 | 21.4 | +1% | 4.7 | +2.4" |
| GS | Yaxel Lendeborg | 20.9 | 17.8 | +2% | 7.5 | +1.0" |
| CLE | Jarrett Allen | 14.5 | 13.7 | +2% | 9.3 | -0.2" |
| CLE | Evan Mobley | 15.1 | 14.9 | +1% | 7.4 | +1.8" |
| CLE | Peyton Watson | 12.9 | 11.5 | +2% | 4.3 | +5.4" |
| GS | Stephen Curry | 20.9 | 30.1 | -0% | 2.7 | -2.4" |
| GS | Draymond Green | 7.6 | 5.2 | +3% | 4.2 | -2.0" |
| GS | De'Anthony Melton | 11.9 | 9.0 | -0% | 4.0 | -2.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Gui Santos: menos de 1.5 triples** ⚠️ suplente | **68%** | 67% | 68% | 1.2 ± 1.1 | 6/10 | 16/20 | 2, 2 | 1.37 (73%) |
| **Draymond Green: menos de 5.5 rebotes** | **66%** | 72% | 56% | 4.2 ± 2.1 | 7/10 | 14/19 | 9 | 1.69 (59%) |
| **Stephen Curry: menos de 8.5 reb+ast** | **65%** | 74% | 55% | 6.1 ± 3.4 | 6/10 | 8/12 | - | 1.71 (58%) |
| **Jaylon Tyson: más de 1.5 asistencias** | **64%** | 67% | 59% | 2.5 ± 1.6 | 6/10 | 10/15 | 3 | 1.59 (63%) |
| **Evan Mobley: menos de 1.5 triples** | **63%** | 63% | 63% | 1.2 ± 1.3 | 6/10 | 7/13 | 0, 0 | 1.49 (67%) |
| **Gui Santos: menos de 4.5 rebotes** ⚠️ suplente | **63%** | 67% | 58% | 3.6 ± 2.2 | 5/10 | 12/20 | 4, 3 | 1.62 (62%) |
| **Peyton Watson: más de 1.5 asistencias** | **62%** | 64% | 58% | 2.2 ± 1.5 | 6/10 | 14/20 | 5, 1, 1 | 1.61 (62%) |
| **Stephen Curry: menos de 4.5 asistencias** | **61%** | 70% | 51% | 3.4 ± 2.2 | 5/10 | 7/12 | - | 1.87 (53%) |

### Fichas de los jugadores destacados

#### Gui Santos (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **21.0** (± 4.9); 90 partidos en la base.
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +11%, triples -5%, asistencias +16%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Gui Santos: menos de 1.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en triples: +5% respecto a la media; ajuste por su historial contra defensas similares: +8%.

**¿Por qué 1.2 triples?** (línea 1.5; 21.0 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 4, 2, 2, 3)
- Con 17+ minutos (hoy se esperan 21): 7 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 13 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 17+ minutos: 3 de 13, con 2.5 de media (últimos 60 partidos)
- El rival es #5 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +7% frente a la media)
- Su zona principal es triple frontal (32% de sus tiros, 33% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 38% (38% de acierto), penetración 25% (41% de acierto), corte 19% (71% de acierto); en recibe y tira el rival es #4 de 30 en lo que deja (#1 = el que más; 1.12 puntos por tiro frente a 1.07 de media)
- Oportunidades: 2.8 triples intentados esperados al 37%
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 21 esperados (suplente, ±5)

Razonamiento (0 factores a favor, 4 en contra):

- ❌ Minutos: 21.0 esperados (suplente, ±4.9).
- ❌ Forma: 1.6 en sus últimos 5, 0.9 esta temporada (20 partidos), 1.3 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 2.8 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 37% esperado.
- ❌ Defensa: el rival concede +7% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +5%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 2 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +11%, triples -5%, asistencias +16%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Jimmy Butler III: más tiros para él.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.2): 2.8 triples intentados (su ritmo 5.0 por 36'; el rival concede +1% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 19.2 | 20.2 | 19.4 | 20.9 | 29.0 |
| Triples anotados | 1.6 | 1.4 | 0.9 | 1.1 | 2.0 |
| Triples intentados | 3.0 | 3.1 | 2.5 | 3.3 | 5.0 |
| % triples | 53.3% | 45.2% | 38.8% | 34.9% | 40.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +2%, vs defensa débil +8%; rebotes: vs defensa fuerte -17%, vs defensa media +6%, vs defensa débil +13%; asistencias: vs defensa fuerte -13%, vs defensa media +13%, vs defensa débil +1%; triples: vs defensa fuerte -14%, vs defensa media -16%, vs defensa débil +38%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 33% | 68% | 67% | 64% |
| triple frontal | 32% | 33% | 35% | 36% |
| pintura | 20% | 48% | 45% | 44% |
| triple de esquina | 14% | 42% | 38% | 40% |
| media distancia | 1% | 40% | 41% | 42% |

#### Draymond Green (aleros/ala-pívots) vs Cleveland Cavaliers

- Minutos esperados: **25.3** (± 3.0); 89 partidos en la base.
- en el parte de lesiones: day-to-day
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +29%, triples +36%, asistencias +1%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Draymond Green: menos de 5.5 rebotes** (66%). Con 80% de probabilidad: más de 1.5 / menos de 6.5.
- Defensa de Cleveland Cavaliers contra aleros/ala-pívots en rebotes: -4% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 4.2 rebotes?** (línea 5.5; 25.3 minutos esperados)

En corto:

- La pasó en 14 de 19 esta temporada (falló con 10, 6, 8, 6)
- Con 21+ minutos (hoy se esperan 25): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 11 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 21+ minutos: 11 de 18, con 5.4 de media (últimos 60 partidos)
- El rival es #25 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -4% frente a la media)
- El rival es #17 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #19 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 25.7 tiros fallados del rival y 27.9 de su equipo por partido; se queda el 12% y el 5%; el rival falla 48.3 tiros por partido (#13 de 30, #1 = el que más falla)
- Minutos: 25 esperados (titular, ±3)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 25.3 esperados (titular, ±3.0).
- ✅ Forma: 4.8 en sus últimos 5, 4.8 esta temporada (19 partidos), 5.5 la temporada pasada (línea 5.5).
- ➖ Cómo produce rebotes: defensivos 3.1 = captura el 14.0% de los fallos del rival en pista × 45.7 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 1.1 = 4.5% de los fallos de su equipo × 48.0.
- ✅ Defensa: el rival concede -4% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -4%.
- ✅ Altura: mide 6'6", 2.0 pulgadas menos que los aleros/ala-pívots del rival (-0.7% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 9 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +29%, triples +36%, asistencias +1%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: en el parte de lesiones.
- Rebotes **4.2** (por componentes 4.2 · por tasa por minuto y defensa rival 4.2): defensivos 3.1 = captura el 14.0% de los fallos del rival en pista × 45.7 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 1.1 = 4.5% de los fallos de su equipo × 48.0.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 24.7 | 25.7 | 27.7 | 35.0 |
| Rebotes | 4.8 | 4.7 | 4.8 | 5.5 | 9.0 |
| % de los fallos del rival que captura | 12.2% | 12.5% | 13.2% | 17.4% | 24.1% |
| % de los fallos de su equipo que captura | 6.2% | 5.4% | 4.7% | 2.9% | 4.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +4%, vs defensa media -10%, vs defensa débil +5%; rebotes: vs defensa fuerte +1%, vs defensa media -10%, vs defensa débil +10%; asistencias: vs defensa fuerte +6%, vs defensa media -20%, vs defensa débil +13%; triples: vs defensa fuerte -12%, vs defensa media -31%, vs defensa débil +67%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 29% | 35% | 36% |
| bajo el aro | 25% | 66% | 67% | 64% |
| triple de esquina | 21% | 41% | 38% | 40% |
| pintura | 12% | 41% | 45% | 44% |
| media distancia | 3% | 36% | 41% | 42% |

#### Stephen Curry (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **25.6** (± 8.9); 57 partidos en la base.
- Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Jimmy Butler III, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -9%, triples -10%, asistencias -9%)
- Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Stephen Curry: menos de 8.5 reb+ast** (65%). Con 80% de probabilidad: más de 2.5 / menos de 9.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en reb+ast: +1% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 6.1 reb+ast?** (línea 8.5; 25.6 minutos esperados)

En corto:

- La pasó en 8 de 12 esta temporada (falló con 12, 13, 10, 14)
- Con 22+ minutos (hoy se esperan 26): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a bases/escoltas: 13 de 18 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 13 de 21, con 7.7 de media (últimos 60 partidos)
- El rival es #21 de 30 en rebotes que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- El rival es #17 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #19 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 29.6 tiros fallados del rival y 24.0 de su equipo por partido; se queda el 11% y el 1%; el rival falla 48.3 tiros por partido (#13 de 30, #1 = el que más falla)
- Su equipo no tiene a Jimmy Butler III: más tiros y balón para él
- Minutos: 26 esperados (titular, ±9)

Razonamiento (2 factores a favor, 1 en contra):

- ❌ Minutos: 25.6 esperados (titular, ±8.9).
- ✅ Forma: 6.2 en sus últimos 5, 7.3 esta temporada (12 partidos), 8.2 la temporada pasada (línea 8.5).
- ➖ Cómo produce rebotes: defensivos 2.4 = captura el 10.5% de los fallos del rival en pista × 45.7 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.3 = 1.4% de los fallos de su equipo × 48.0.
- ➖ Cómo produce asistencias: asiste el 21.4% de las canastas de sus compañeros en pista × 15.3 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -2% de rebotes por minuto a bases/escoltas (defensa fuerte); ajuste aplicado +1%.
- ✅ Altura: mide 6'2", 2.4 pulgadas menos que los bases/escoltas del rival (-0.8% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Moses Moody ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Jimmy Butler III, la estrella de su equipo (12 partidos suyos sin él): más tiros y balón para él por minuto (puntos -9%, triples -10%, asistencias -9%).
- ⚠️ Jimmy Butler III ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables, sin Jimmy Butler III: más tiros para él, falla en partidos normales (4 de 12 esta temporada).
- Rebotes **2.7** (por componentes 2.7 · por tasa por minuto y defensa rival 2.7): defensivos 2.4 = captura el 10.5% de los fallos del rival en pista × 45.7 fallos esperados del rival (liga 47.0) × 53% del partido; ofensivos 0.3 = 1.4% de los fallos de su equipo × 48.0.
- Asistencias **3.4** (por componentes 3.0 · por tasa por minuto y defensa rival 3.6): asiste el 21.4% de las canastas de sus compañeros en pista × 15.3 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.2 | 27.2 | 26.9 | 31.2 | - |
| Rebotes | 2.8 | 3.6 | 3.3 | 3.5 | - |
| % de los fallos del rival que captura | 10.3% | 11.5% | 10.9% | 10.3% | - |
| % de los fallos de su equipo que captura | 0.0% | 0.8% | 1.0% | 1.3% | - |
| Asistencias | 3.4 | 4.3 | 4.0 | 4.7 | - |
| % de las canastas de compañeros que asiste | 19.4% | 23.5% | 22.4% | 22.1% | - |
| Pérdidas por jugada | 12.7% | 10.0% | 9.2% | 12.0% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +7%, vs defensa media +1%, vs defensa débil -6%; rebotes: vs defensa fuerte -9%, vs defensa media -2%, vs defensa débil +13%; asistencias: vs defensa fuerte +3%, vs defensa media -0%, vs defensa débil -4%; triples: vs defensa fuerte +13%, vs defensa media -11%, vs defensa débil -3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 55% | 41% | 35% | 36% |
| pintura | 15% | 51% | 45% | 44% |
| bajo el aro | 13% | 70% | 67% | 64% |
| media distancia | 12% | 44% | 41% | 42% |
| triple de esquina | 5% | 44% | 38% | 40% |

#### Jaylon Tyson (bases/escoltas) vs Golden State Warriors

- Minutos esperados: **26.9** (± 4.6); 95 partidos en la base.
- Su prop más probable hoy: **Jaylon Tyson: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Golden State Warriors contra bases/escoltas en asistencias: +2% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 26.9 minutos esperados)

En corto:

- La pasó en 10 de 15 esta temporada (falló con 0, 0, 1, 1)
- Con 23+ minutos (hoy se esperan 27): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 10 de 22 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 23+ minutos: 6 de 8, con 2.5 de media (últimos 60 partidos)
- El rival es #14 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Asistencias esperadas: 2.0 por partido si sus compañeros metieran lo normal (tiene 2.0; con él en pista metieron el 101% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.3%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- Minutos: 27 esperados (titular, ±5)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 26.9 esperados (titular, ±4.6).
- ✅ Forma: 2.0 en sus últimos 5, 2.3 esta temporada (15 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.5% de las canastas de sus compañeros en pista × 19.5 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede +2% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Asistencias **2.5** (por componentes 2.4 · por tasa por minuto y defensa rival 2.5): asiste el 12.5% de las canastas de sus compañeros en pista × 19.5 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 26.5 | 24.6 | 24.5 | 34.0 |
| Asistencias | 2.0 | 2.0 | 2.3 | 2.1 | 3.0 |
| % de las canastas de compañeros que asiste | 9.4% | 9.7% | 11.8% | 10.9% | 13.1% |
| Pérdidas por jugada | 21.3% | 18.6% | 16.8% | 12.1% | 7.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media +3%, vs defensa débil -2%; rebotes: vs defensa fuerte +5%, vs defensa media -2%, vs defensa débil -4%; asistencias: vs defensa fuerte +0%, vs defensa media -4%, vs defensa débil +3%; triples: vs defensa fuerte -1%, vs defensa media +6%, vs defensa débil -11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 37% | 35% | 34% |
| bajo el aro | 29% | 59% | 67% | 70% |
| triple de esquina | 19% | 40% | 38% | 39% |
| pintura | 17% | 42% | 45% | 47% |
| media distancia | 5% | 45% | 41% | 43% |

#### Evan Mobley (pívots) vs Golden State Warriors

- Minutos esperados: **29.4** (± 4.0); 93 partidos en la base.
- Su prop más probable hoy: **Evan Mobley: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Golden State Warriors contra pívots en triples: -3% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 1.2 triples?** (línea 1.5; 29.4 minutos esperados)

En corto:

- La pasó en 7 de 13 esta temporada (falló con 2, 3, 3, 5)
- Con 25+ minutos (hoy se esperan 29): 7 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 15 de 18, con 0.9 de media (últimos 60 partidos)
- El rival es #19 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple frontal (23% de sus tiros, 34% de acierto); el rival es #24 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 30% (50% de acierto), penetración 20% (52% de acierto), corte 18% (87% de acierto); en recibe y tira el rival es #7 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.1 triples intentados esperados al 35%
- Minutos: 29 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 29.4 esperados (titular, ±4.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.8 esta temporada (13 partidos), 0.8 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.1 triples intentados (su ritmo 3.8 por 36'; el rival concede +0% de triples en su reparto) × 35% esperado.
- ✅ Defensa: el rival concede -5% de triples por minuto a pívots (defensa media); ajuste aplicado -3%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ❌ Altura: mide 6'11", 1.8 pulgadas más que los pívots del rival (+0.6% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: falla en partidos normales (4 de 13 esta temporada).
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): 3.1 triples intentados (su ritmo 3.8 por 36'; el rival concede +0% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.4 | 30.3 | 31.5 | 32.5 | 33.5 |
| Triples anotados | 1.2 | 1.6 | 1.8 | 1.0 | 0.0 |
| Triples intentados | 2.8 | 3.7 | 3.8 | 3.3 | 3.5 |
| % triples | 42.9% | 43.2% | 46.9% | 30.7% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +11%, vs defensa débil +7%; rebotes: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +13%; asistencias: vs defensa fuerte -8%, vs defensa media +10%, vs defensa débil +6%; triples: vs defensa fuerte -13%, vs defensa media -12%, vs defensa débil +30%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 74% | 67% | 70% |
| pintura | 25% | 41% | 45% | 47% |
| triple frontal | 23% | 34% | 35% | 34% |
| media distancia | 4% | 44% | 41% | 43% |
| triple de esquina | 4% | 39% | 38% | 39% |

## New York Knicks @ Miami Heat

Diferencia esperada: Miami Heat por 2.5.

Parte de lesiones: Jordan Clarkson (Out); OG Anunoby (Day-To-Day); Miles McBride (Out); Pelle Larsson (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| NY | Jalen Brunson | 27.0 | 23.8 | +3% | 3.5 | -0.9" |
| NY | OG Anunoby | 17.5 | 15.8 | +1% | 6.2 | -1.5" |
| NY | Karl-Anthony Towns | 21.4 | 23.0 | -0% | 13.4 | +2.9" |
| MIA | Davion Mitchell | 13.3 | 15.0 | -4% | 2.5 | -3.7" |
| NY | Mikal Bridges | 13.4 | 13.8 | +3% | 4.3 | +3.1" |
| NY | Josh Hart | 10.2 | 9.0 | +3% | 7.3 | +2.1" |
| MIA | Bam Adebayo | 16.7 | 18.6 | -6% | 8.0 | -2.6" |
| MIA | Giannis Antetokounmpo | 24.8 | 28.5 | -3% | 11.2 | +2.9" |
| MIA | Pelle Larsson | 10.0 | 10.7 | -4% | 2.8 | +1.3" |
| MIA | Klay Thompson | 12.9 | 13.2 | -4% | 2.1 | +1.3" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Bam Adebayo: menos de 1.5 triples** | **65%** | 65% | 63% | 1.2 ± 1.2 | 6/10 | 17/23 | 1, 0, 1 | 1.48 (68%) |
| **Landry Shamet: más de 12.5 pts+reb** | **64%** | 73% | 51% | 16.0 ± 4.8 | 7/10 | 14/24 | 20, 13, 38, 1 | 1.82 (55%) |
| **Andrew Wiggins: menos de 3.5 rebotes** ⚠️ suplente | **63%** | 65% | 58% | 2.9 ± 1.8 | 6/10 | 16/23 | 4, 5, 4, 7, 5 | 1.59 (63%) |
| **Bobby Portis: menos de 1.5 triples** ⚠️ suplente | **62%** | 62% | 61% | 1.3 ± 1.2 | 6/10 | 15/23 | 1, 2, 1, 1 | 1.52 (66%) |
| **Giannis Antetokounmpo: menos de 33.5 pts+ast** | **62%** | 69% | 52% | 29.3 ± 6.5 | 5/10 | 10/21 | 25, 38, 44 | 1.81 (55%) |
| **Klay Thompson: menos de 2.5 rebotes** | **62%** | 63% | 60% | 2.1 ± 1.6 | 5/10 | 15/22 | 2, 5, 2 | 1.56 (64%) |
| **Jalen Brunson: más de 2.5 rebotes** | **62%** | 65% | 56% | 3.5 ± 1.9 | 7/10 | 14/24 | 3, 3, 5 | 1.66 (60%) |
| **Andrew Wiggins: menos de 1.5 triples** ⚠️ suplente | **61%** | 62% | 58% | 1.3 ± 1.1 | 7/10 | 15/23 | 1, 2, 0, 1, 1 | 1.62 (62%) |

### Fichas de los jugadores destacados

#### Bam Adebayo (pívots) vs New York Knicks

- Minutos esperados: **32.0** (± 6.1); 97 partidos en la base.
- Su prop más probable hoy: **Bam Adebayo: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +11%.

**¿Por qué 1.2 triples?** (línea 1.5; 32.0 minutos esperados)

En corto:

- La pasó en 17 de 23 esta temporada (falló con 3, 2, 2, 3)
- Con 28+ minutos (hoy se esperan 32): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 13 de 17 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 7 de 18, con 2.2 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +6% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 31% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 36% (38% de acierto), penetración 24% (65% de acierto), creado 18% (47% de acierto); en recibe y tira el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.4 triples intentados esperados al 32%
- Minutos: 32 esperados (titular, ±6)

Razonamiento (2 factores a favor, 3 en contra):

- ❌ Minutos: 32.0 esperados (titular, ±6.1).
- ❌ Forma: 1.6 en sus últimos 5, 1.0 esta temporada (23 partidos), 1.7 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.4 triples intentados (su ritmo 3.8 por 36'; el rival concede +7% de triples en su reparto) × 32% esperado.
- ❌ Defensa: el rival concede +6% de triples por minuto a pívots (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'9", 2.6 pulgadas menos que los pívots del rival (-0.9% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1 (3 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: minutos inestables.
- Triples **1.2** (por componentes 1.1 · por tasa por minuto y defensa rival 1.3): 3.4 triples intentados (su ritmo 3.8 por 36'; el rival concede +7% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.2 | 32.1 | 33.0 | 32.1 | 36.3 |
| Triples anotados | 1.6 | 1.3 | 1.0 | 1.7 | 0.7 |
| Triples intentados | 3.0 | 3.1 | 3.1 | 5.4 | 4.0 |
| % triples | 53.3% | 41.9% | 31.0% | 31.8% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +0%, vs defensa débil +16%; rebotes: vs defensa fuerte -2%, vs defensa media +3%, vs defensa débil +0%; asistencias: vs defensa fuerte +1%, vs defensa media -13%, vs defensa débil +10%; triples: vs defensa fuerte -22%, vs defensa media +4%, vs defensa débil +24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 32% | 48% | 45% | 42% |
| bajo el aro | 25% | 70% | 67% | 66% |
| triple frontal | 20% | 31% | 35% | 34% |
| media distancia | 12% | 36% | 41% | 39% |
| triple de esquina | 11% | 35% | 38% | 38% |

#### Landry Shamet (bases/escoltas) vs Miami Heat

- Minutos esperados: **32.0** (± 3.5); 93 partidos en la base.
- Su prop más probable hoy: **Landry Shamet: más de 12.5 pts+reb** (64%). Con 80% de probabilidad: más de 11.5 / menos de 20.5.
- Defensa de Miami Heat contra bases/escoltas en pts+reb: +4% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 16.0 pts+reb?** (línea 12.5; 32.0 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 12, 9, 11, 8)
- Con 28+ minutos (hoy se esperan 32): 8 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a bases/escoltas: 5 de 20 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 6 de 7, con 17.0 de media (últimos 60 partidos)
- El rival es #3 de 30 en puntos que concede a bases/escoltas por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (44% de sus tiros, 40% de acierto); el rival es #9 de 30 en acierto que deja ahí (36%, liga 35%)
- Su segunda zona es triple de esquina (26% de sus tiros, 45% de acierto); el rival es #7 de 30 en acierto que deja ahí (39%, liga 38%)
- El rival es #14 de 30 en tiros libres que concede a bases/escoltas (#1 = el que más; +0% frente a la media)
- Puntería: en sus últimos 10 metió el 119% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): recibe y tira 45% (55% de acierto), creado 30% (50% de acierto), penetración 11% (38% de acierto); en recibe y tira el rival es #6 de 30 en lo que deja (#1 = el que más; 1.11 puntos por tiro frente a 1.07 de media)
- Oportunidades: 9.6 tiros de campo y 1.9 libres esperados (1.23 puntos por tiro)
- Transición: el rival concede 12.8 puntos por partido al contraataque (#20 de 30, #1 = el que más); él anota 2.4 así por partido (ajuste aplicado -1.7%)
- Minutos: 32 esperados (titular, ±3)

Razonamiento (6 factores a favor, 0 en contra):

- ✅ Minutos: 32.0 esperados (titular, ±3.5).
- ✅ Forma: 14.8 en sus últimos 5, 13.7 esta temporada (24 partidos), 10.1 la temporada pasada (línea 12.5).
- ➖ Cómo produce puntos: 9.6 tiros de campo (su ritmo 9.9 por 36'; el rival concede +4% de tiros) × 1.23 puntos por tiro [triple frontal 44% de sus tiros al 40% (rival concede 36%, liga 35%); triple de esquina 26% de sus tiros al 45% (rival concede 39%, liga 38%); bajo el aro 18% de sus tiros al 64% (rival concede 66%, liga 67%)] + 1.9 tiros libres × 79%.
- ➖ Cómo produce rebotes: defensivos 2.1 = captura el 6.7% de los fallos del rival en pista × 47.9 fallos esperados del rival (liga 47.0) × 67% del partido; ofensivos 0.7 = 2.2% de los fallos de su equipo × 48.3.
- ✅ Defensa: el rival concede +5% de puntos por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ✅ Altura: mide 6'5", 2.1 pulgadas más que los bases/escoltas del rival (+1.1% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 20, 13, 38, 1 (3 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Puntos **13.0** (por componentes 13.2 · por tasa por minuto y defensa rival 13.5): 9.6 tiros de campo (su ritmo 9.9 por 36'; el rival concede +4% de tiros) × 1.23 puntos por tiro [triple frontal 44% de sus tiros al 40% (rival concede 36%, liga 35%); triple de esquina 26% de sus tiros al 45% (rival concede 39%, liga 38%); bajo el aro 18% de sus tiros al 64% (rival concede 66%, liga 67%)] + 1.9 tiros libres × 79%.
- Rebotes **3.0** (por componentes 2.8 · por tasa por minuto y defensa rival 3.1): defensivos 2.1 = captura el 6.7% de los fallos del rival en pista × 47.9 fallos esperados del rival (liga 47.0) × 67% del partido; ofensivos 0.7 = 2.2% de los fallos de su equipo × 48.3.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 30.6 | 31.9 | 28.3 | 21.1 | 32.5 |
| Puntos | 11.4 | 12.8 | 11.4 | 8.3 | 14.8 |
| Tiros de campo intentados | 7.0 | 8.2 | 7.7 | 6.4 | 11.2 |
| % tiros de campo | 48.6% | 51.2% | 49.7% | 43.6% | 42.2% |
| Triples intentados | 5.0 | 5.3 | 5.2 | 4.6 | 6.5 |
| % triples | 52.0% | 52.8% | 46.8% | 40.1% | 30.8% |
| Tiros libres intentados | 2.8 | 2.0 | 1.6 | 1.2 | 3.5 |
| % tiros libres | 71.4% | 80.0% | 79.5% | 72.0% | 92.9% |
| Jugadas que usa por 36 min | 11.1 | 11.3 | 11.9 | 12.8 | 14.7 |
| Rebotes | 3.4 | 3.0 | 2.2 | 1.6 | 3.2 |
| % de los fallos del rival que captura | 8.7% | 7.8% | 5.7% | 5.9% | 7.5% |
| % de los fallos de su equipo que captura | 3.0% | 1.7% | 2.2% | 1.9% | 1.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -15%, vs defensa media +12%, vs defensa débil +6%; rebotes: vs defensa fuerte -14%, vs defensa media +3%, vs defensa débil +8%; asistencias: vs defensa fuerte -4%, vs defensa media -24%, vs defensa débil +30%; triples: vs defensa fuerte -11%, vs defensa media +19%, vs defensa débil -5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 44% | 40% | 35% | 36% |
| triple de esquina | 26% | 45% | 38% | 39% |
| bajo el aro | 18% | 64% | 67% | 66% |
| pintura | 6% | 39% | 45% | 47% |
| media distancia | 6% | 44% | 41% | 42% |

#### Andrew Wiggins (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **22.1** (± 3.0); 92 partidos en la base.
- Su prop más probable hoy: **Andrew Wiggins: menos de 3.5 rebotes** (63%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de New York Knicks contra aleros/ala-pívots en rebotes: -3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.9 rebotes?** (línea 3.5; 22.1 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 5, 4, 4, 5)
- Con 18+ minutos (hoy se esperan 22): 9 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 9 de 16 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 18+ minutos: 9 de 19, con 4.3 de media (últimos 60 partidos)
- El rival es #23 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #28 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #29 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 23.4 tiros fallados del rival y 22.4 de su equipo por partido; se queda el 9% y el 4%; el rival falla 48.3 tiros por partido (#12 de 30, #1 = el que más falla)
- Minutos: 22 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 22.1 esperados (suplente, ±3.0).
- ✅ Forma: 3.0 en sus últimos 5, 2.9 esta temporada (23 partidos), 4.9 la temporada pasada (línea 3.5).
- ➖ Cómo produce rebotes: defensivos 2.1 = captura el 9.6% de los fallos del rival en pista × 48.3 fallos esperados del rival (liga 47.0) × 46% del partido; ofensivos 0.9 = 4.2% de los fallos de su equipo × 47.9.
- ✅ Defensa: el rival concede -3% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 4, 5, 4, 7, 5 (0 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: suplente.
- Rebotes **2.9** (por componentes 3.1 · por tasa por minuto y defensa rival 2.8): defensivos 2.1 = captura el 9.6% de los fallos del rival en pista × 48.3 fallos esperados del rival (liga 47.0) × 46% del partido; ofensivos 0.9 = 4.2% de los fallos de su equipo × 47.9.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 21.2 | 23.6 | 25.0 | 30.5 | 29.6 |
| Rebotes | 3.0 | 3.0 | 2.9 | 4.9 | 5.0 |
| % de los fallos del rival que captura | 10.3% | 9.0% | 8.2% | 10.2% | 11.7% |
| % de los fallos de su equipo que captura | 3.7% | 4.0% | 3.7% | 5.3% | 4.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +10%, vs defensa débil -3%; rebotes: vs defensa fuerte -6%, vs defensa media -1%, vs defensa débil +8%; asistencias: vs defensa fuerte -13%, vs defensa media -10%, vs defensa débil +25%; triples: vs defensa fuerte -18%, vs defensa media -9%, vs defensa débil +24%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 37% | 35% | 34% |
| bajo el aro | 23% | 67% | 67% | 66% |
| pintura | 22% | 41% | 45% | 42% |
| triple de esquina | 12% | 42% | 38% | 38% |
| media distancia | 11% | 43% | 41% | 39% |

#### Bobby Portis (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **17.7** (± 3.0); 90 partidos en la base.
- Su prop más probable hoy: **Bobby Portis: menos de 1.5 triples** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de New York Knicks contra aleros/ala-pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.3 triples?** (línea 1.5; 17.7 minutos esperados)

En corto:

- La pasó en 15 de 23 esta temporada (falló con 2, 2, 2, 2)
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 5 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 5 de 23, con 2.2 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +5% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 39% de acierto); el rival es #26 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 57% (32% de acierto), poste 14% (47% de acierto), penetración 11% (33% de acierto); en recibe y tira el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.6 triples intentados esperados al 39%
- Minutos: 18 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 1 en contra):

- ❌ Minutos: 17.7 esperados (suplente, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 1.3 esta temporada (23 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.6 triples intentados (su ritmo 7.0 por 36'; el rival concede +7% de triples en su reparto) × 39% esperado.
- ➖ Defensa: el rival concede +5% de triples por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 2, 1, 1 (3 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: suplente.
- Triples **1.3** (por componentes 1.4 · por tasa por minuto y defensa rival 1.3): 3.6 triples intentados (su ritmo 7.0 por 36'; el rival concede +7% de triples en su reparto) × 39% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.4 | 17.8 | 18.9 | 24.1 | 16.5 |
| Triples anotados | 1.4 | 1.3 | 1.3 | 2.0 | 1.2 |
| Triples intentados | 3.2 | 3.8 | 3.9 | 4.4 | 4.0 |
| % triples | 43.8% | 34.2% | 32.6% | 45.6% | 31.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media +8%, vs defensa débil -3%; rebotes: vs defensa fuerte -5%, vs defensa media +4%, vs defensa débil +1%; asistencias: vs defensa fuerte +5%, vs defensa media +29%, vs defensa débil -27%; triples: vs defensa fuerte -7%, vs defensa media -5%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 25% | 39% | 35% | 34% |
| media distancia | 25% | 43% | 41% | 39% |
| triple de esquina | 18% | 42% | 38% | 38% |
| pintura | 17% | 47% | 45% | 42% |
| bajo el aro | 14% | 64% | 67% | 66% |

#### Giannis Antetokounmpo (aleros/ala-pívots) vs New York Knicks

- Minutos esperados: **31.3** (± 3.0); 57 partidos en la base.
- Su prop más probable hoy: **Giannis Antetokounmpo: menos de 33.5 pts+ast** (62%). Con 80% de probabilidad: más de 23.5 / menos de 35.5.
- Defensa de New York Knicks contra aleros/ala-pívots en pts+ast: -3% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 29.3 pts+ast?** (línea 33.5; 31.3 minutos esperados)

En corto:

- La pasó en 10 de 21 esta temporada (falló con 40, 36, 36, 42)
- Con 27+ minutos (hoy se esperan 31): 7 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en puntos a aleros/ala-pívots: 8 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 6 de 13, con 34.2 de media (últimos 60 partidos)
- El rival es #22 de 30 en puntos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- Su zona principal es bajo el aro (58% de sus tiros, 75% de acierto); el rival es #24 de 30 en acierto que deja ahí (66%, liga 67%)
- El rival es #22 de 30 en tiros libres que concede a aleros/ala-pívots (#1 = el que más; -2% frente a la media)
- Puntería: en sus últimos 10 metió el 118% de las canastas esperadas por sus tipos de tiro (viene caliente: suele bajar un poco)
- Cómo tira (últimos 15): penetración 41% (69% de acierto), creado 21% (47% de acierto), aro 13% (76% de acierto); en penetración el rival es #23 de 30 en lo que deja (#1 = el que más; 1.04 puntos por tiro frente a 1.07 de media)
- Oportunidades: 16.1 tiros de campo y 8.3 libres esperados (1.21 puntos por tiro)
- Transición: el rival concede 12.0 puntos por partido al contraataque (#27 de 30, #1 = el que más); él anota 2.9 así por partido (ajuste aplicado -1.7%)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±3.0).
- ✅ Forma: 31.4 en sus últimos 5, 33.2 esta temporada (21 partidos), 33.0 la temporada pasada (línea 33.5).
- ➖ Cómo produce puntos: 16.1 tiros de campo (su ritmo 20.0 por 36'; el rival concede -4% de tiros) × 1.21 puntos por tiro [bajo el aro 58% de sus tiros al 75% (rival concede 66%, liga 67%); pintura 17% de sus tiros al 50% (rival concede 42%, liga 45%); media distancia 14% de sus tiros al 37% (rival concede 39%, liga 41%)] + 8.3 tiros libres × 65%.
- ➖ Cómo produce asistencias: asiste el 23.8% de las canastas de sus compañeros en pista × 16.6 canastas de compañeros esperadas (su equipo 40.0 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -3% de puntos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%; en su zona principal (aro) el rival concede 66% (liga 67%).
- ❌ Altura: mide 6'11", 2.9 pulgadas más que los aleros/ala-pívots del rival (+0.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 25, 38, 44 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.

- Puntos **24.8** (por componentes 24.9 · por tasa por minuto y defensa rival 25.9): 16.1 tiros de campo (su ritmo 20.0 por 36'; el rival concede -4% de tiros) × 1.21 puntos por tiro [bajo el aro 58% de sus tiros al 75% (rival concede 66%, liga 67%); pintura 17% de sus tiros al 50% (rival concede 42%, liga 45%); media distancia 14% de sus tiros al 37% (rival concede 39%, liga 41%)] + 8.3 tiros libres × 65%.
- Asistencias **4.5** (por componentes 3.9 · por tasa por minuto y defensa rival 4.8): asiste el 23.8% de las canastas de sus compañeros en pista × 16.6 canastas de compañeros esperadas (su equipo 40.0 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 31.6 | 32.2 | 28.9 | 31.0 |
| Puntos | 27.0 | 28.5 | 28.1 | 27.6 | 29.7 |
| Tiros de campo intentados | 18.0 | 16.7 | 18.0 | 16.6 | 18.3 |
| % tiros de campo | 61.1% | 65.3% | 60.5% | 62.4% | 65.5% |
| Triples intentados | 1.8 | 1.6 | 2.0 | 1.2 | 2.3 |
| % triples | 33.3% | 31.2% | 25.6% | 33.3% | 0.0% |
| Tiros libres intentados | 8.0 | 9.5 | 9.2 | 9.9 | 9.0 |
| % tiros libres | 55.0% | 65.3% | 63.4% | 65.0% | 63.0% |
| Jugadas que usa por 36 min | 27.7 | 27.0 | 28.1 | 30.1 | 29.4 |
| Asistencias | 4.4 | 5.1 | 5.1 | 5.4 | 6.0 |
| % de las canastas de compañeros que asiste | 21.9% | 24.6% | 24.9% | 29.3% | 33.6% |
| Pérdidas por jugada | 10.8% | 11.8% | 12.3% | 13.2% | 11.9% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -1%, vs defensa débil +4%; rebotes: vs defensa fuerte -6%, vs defensa media -10%, vs defensa débil +16%; asistencias: vs defensa fuerte +5%, vs defensa media -1%, vs defensa débil -4%; triples: vs defensa fuerte +7%, vs defensa media +30%, vs defensa débil -33%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 58% | 75% | 67% | 66% |
| pintura | 17% | 50% | 45% | 42% |
| media distancia | 14% | 37% | 41% | 39% |
| triple frontal | 10% | 30% | 35% | 34% |
| triple de esquina | 0% | 38% | 38% | 38% |

## Minnesota Timberwolves @ Phoenix Suns

Diferencia esperada: Minnesota Timberwolves por 1.5.

Parte de lesiones: Luke Kennard (Day-To-Day); Donte DiVincenzo (Out); Jaylen Clark (Out); LaMelo Ball (Out); Anthony Edwards (Out); Mark Williams (Out); Joan Beringer (Day-To-Day).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| PHX | Devin Booker | 24.2 | 24.7 | -3% | 3.3 | +0.5" |
| MIN | Jaden McDaniels | 16.7 | 18.4 | -2% | 6.3 | +1.0" |
| MIN | Ayo Dosunmu | 19.4 | 17.2 | +1% | 4.7 | +0.4" |
| MIN | Jonathan Kuminga | 16.3 | 16.0 | -3% | 5.9 | -1.0" |
| PHX | Dillon Brooks | 17.4 | 21.0 | -3% | 4.0 | -1.7" |
| MIN | Rudy Gobert | 11.3 | 9.3 | +2% | 11.0 | -0.9" |
| MIN | Terrence Shannon Jr. | 16.9 | 14.5 | +1% | 3.5 | +2.4" |
| PHX | Miles Bridges | 12.9 | 12.9 | -3% | 6.1 | -1.7" |
| PHX | Collin Gillespie | 10.3 | 10.9 | -2% | 3.6 | -3.5" |
| PHX | Dejounte Murray | 12.8 | 13.3 | -3% | 4.1 | -0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Rudy Gobert: más de 1.5 asistencias** | **64%** | 67% | 60% | 2.5 ± 1.7 | 7/10 | 13/23 | 1, 1, 4 | 1.56 (64%) |
| **Dillon Brooks: menos de 2.5 asistencias** | **63%** | 64% | 62% | 2.0 ± 1.7 | 5/10 | 14/23 | 2, 1 | 1.51 (66%) |
| **Collin Gillespie: menos de 2.5 triples** | **62%** | 63% | 61% | 2.0 ± 1.5 | 6/10 | 14/23 | 3, 3, 4 | 1.54 (65%) |
| **Bones Hyland: menos de 4.5 asistencias** ⚠️ suplente | **61%** | 64% | 57% | 3.9 ± 2.4 | 8/10 | 20/25 | 5, 3 | 1.65 (61%) |
| **Ayo Dosunmu: menos de 2.5 triples** | **60%** | 61% | 59% | 2.2 ± 1.7 | 6/10 | 16/25 | 1 | 1.59 (63%) |
| **Terrence Shannon Jr.: menos de 3.5 asistencias** | **59%** | 60% | 59% | 3.1 ± 1.8 | 6/10 | 13/22 | 0 | 1.59 (63%) |
| **Dillon Brooks: más de 1.5 triples** | **59%** | 59% | 59% | 2.0 ± 1.4 | 8/10 | 15/23 | 2, 4 | 1.59 (63%) |
| **Devin Booker: más de 1.5 triples** | **59%** | 59% | 59% | 2.0 ± 1.4 | 7/10 | 16/23 | 1, 1 | 1.59 (63%) |

### Fichas de los jugadores destacados

#### Rudy Gobert (pívots) vs Phoenix Suns

- Minutos esperados: **31.6** (± 3.8); 110 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, asistencias +12%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, asistencias +1%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Rudy Gobert: más de 1.5 asistencias** (64%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Phoenix Suns contra pívots en asistencias: +11% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 31.6 minutos esperados)

En corto:

- La pasó en 13 de 23 esta temporada (falló con 1, 0, 0, 1)
- Con 28+ minutos (hoy se esperan 32): 6 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a pívots: 5 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 28+ minutos: 8 de 16, con 1.9 de media (últimos 60 partidos)
- El rival es #3 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; +11% frente a la media)
- Asistencias esperadas: 2.1 por partido si sus compañeros metieran lo normal (tiene 2.1; con él en pista metieron el 99% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +0.3%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a LaMelo Ball, Anthony Edwards: más tiros y balón para él
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.6 esperados (titular, ±3.8).
- ✅ Forma: 2.8 en sus últimos 5, 1.9 esta temporada (23 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 8.4% de las canastas de sus compañeros en pista × 22.5 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +11% de asistencias por minuto a pívots (defensa débil); ajuste aplicado +11%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 1, 4 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +10%, asistencias +12%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -3%, asistencias +1%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.5** (por componentes 2.1 · por tasa por minuto y defensa rival 2.7): asiste el 8.4% de las canastas de sus compañeros en pista × 22.5 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.6 | 30.6 | 29.9 | 31.1 | 31.0 |
| Asistencias | 2.8 | 2.1 | 1.9 | 1.7 | 2.0 |
| % de las canastas de compañeros que asiste | 11.8% | 8.9% | 7.8% | 7.0% | 8.7% |
| Pérdidas por jugada | 6.5% | 12.2% | 12.5% | 14.7% | 11.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +3%, vs defensa débil +9%; rebotes: vs defensa fuerte -9%, vs defensa media +0%, vs defensa débil +8%; asistencias: vs defensa fuerte -9%, vs defensa media +11%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 82% | 67% | 67% | 69% |
| pintura | 15% | 40% | 45% | 45% |
| triple frontal | 2% | 28% | 35% | 35% |
| media distancia | 1% | 36% | 41% | 41% |
| triple de esquina | 0% | 36% | 38% | 37% |

#### Dillon Brooks (aleros/ala-pívots) vs Minnesota Timberwolves

- Minutos esperados: **31.9** (± 3.9); 85 partidos en la base.
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Dillon Brooks: menos de 2.5 asistencias** (63%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Minnesota Timberwolves contra aleros/ala-pívots en asistencias: -12% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 2.0 asistencias?** (línea 2.5; 31.9 minutos esperados)

En corto:

- La pasó en 14 de 23 esta temporada (falló con 3, 4, 7, 3)
- Con 28+ minutos (hoy se esperan 32): 5 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 16 de 21 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 16 de 22, con 2.0 de media (últimos 60 partidos)
- El rival es #30 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -12% frente a la media)
- Asistencias esperadas: 2.8 por partido si sus compañeros metieran lo normal (tiene 2.7; con él en pista metieron el 98% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.3%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 31.9 esperados (titular, ±3.9).
- ✅ Forma: 1.0 en sus últimos 5, 2.3 esta temporada (23 partidos), 1.8 la temporada pasada (línea 2.5).
- ➖ Cómo produce asistencias: asiste el 10.8% de las canastas de sus compañeros en pista × 20.1 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -12% de asistencias por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -12%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.0** (por componentes 2.2 · por tasa por minuto y defensa rival 2.0): asiste el 10.8% de las canastas de sus compañeros en pista × 20.1 canastas de compañeros esperadas (su equipo 39.9 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.6 | 30.7 | 29.7 | 30.9 | 34.0 |
| Asistencias | 1.0 | 2.7 | 2.3 | 1.8 | 1.5 |
| % de las canastas de compañeros que asiste | 5.3% | 13.3% | 11.1% | 8.6% | 6.5% |
| Pérdidas por jugada | 11.4% | 10.0% | 11.0% | 8.6% | 11.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -2%, vs defensa débil +9%; rebotes: vs defensa fuerte -6%, vs defensa media -3%, vs defensa débil +10%; asistencias: vs defensa fuerte -11%, vs defensa media -9%, vs defensa débil +19%; triples: vs defensa fuerte -1%, vs defensa media -14%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 37% | 35% | 34% |
| pintura | 29% | 46% | 45% | 42% |
| media distancia | 21% | 45% | 41% | 39% |
| bajo el aro | 12% | 66% | 67% | 64% |
| triple de esquina | 7% | 42% | 38% | 38% |

#### Collin Gillespie (bases/escoltas) vs Minnesota Timberwolves

- Minutos esperados: **27.0** (± 4.5); 109 partidos en la base.
- Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Collin Gillespie: menos de 2.5 triples** (62%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Minnesota Timberwolves contra bases/escoltas en triples: -7% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 2.0 triples?** (línea 2.5; 27.0 minutos esperados)

En corto:

- La pasó en 14 de 23 esta temporada (falló con 3, 3, 3, 3)
- Con 23+ minutos (hoy se esperan 27): 5 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 7 de 15, con 3.1 de media (últimos 60 partidos)
- El rival es #30 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- Su zona principal es triple frontal (58% de sus tiros, 38% de acierto); el rival es #27 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): creado 46% (44% de acierto), recibe y tira 38% (39% de acierto), penetración 10% (62% de acierto); en creado el rival es #24 de 30 en lo que deja (#1 = el que más; 0.90 puntos por tiro frente a 0.93 de media)
- Oportunidades: 5.7 triples intentados esperados al 37%
- Minutos: 27 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 27.0 esperados (titular, ±4.5).
- ✅ Forma: 2.0 en sus últimos 5, 2.1 esta temporada (23 partidos), 2.8 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.7 triples intentados (su ritmo 8.2 por 36'; el rival concede -9% de triples en su reparto) × 37% esperado.
- ✅ Defensa: el rival concede -11% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 6'1", 3.5 pulgadas menos que los bases/escoltas del rival (-1.2% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 3, 3, 4 (0 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Mark Williams ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: falla en partidos normales (8 de 23 esta temporada).
- Triples **2.0** (por componentes 2.1 · por tasa por minuto y defensa rival 2.1): 5.7 triples intentados (su ritmo 8.2 por 36'; el rival concede -9% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 26.0 | 25.3 | 28.2 | 34.7 |
| Triples anotados | 2.0 | 2.0 | 2.1 | 2.8 | 3.3 |
| Triples intentados | 5.8 | 5.4 | 6.0 | 7.1 | 7.7 |
| % triples | 34.5% | 37.0% | 35.5% | 40.0% | 43.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +7%, vs defensa débil -2%; rebotes: vs defensa fuerte -3%, vs defensa media -5%, vs defensa débil +12%; asistencias: vs defensa fuerte -14%, vs defensa media -4%, vs defensa débil +20%; triples: vs defensa fuerte -6%, vs defensa media -5%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 58% | 38% | 35% | 34% |
| pintura | 14% | 45% | 45% | 42% |
| media distancia | 11% | 44% | 41% | 39% |
| triple de esquina | 10% | 39% | 38% | 38% |
| bajo el aro | 7% | 64% | 67% | 64% |

#### Bones Hyland (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **23.8** (± 3.9); 104 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +3%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -6%, triples -9%, asistencias +2%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Bones Hyland: menos de 4.5 asistencias** (61%). Con 80% de probabilidad: más de 1.5 / menos de 6.5.
- Defensa de Phoenix Suns contra bases/escoltas en asistencias: -8% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 3.9 asistencias?** (línea 4.5; 23.8 minutos esperados)

En corto:

- La pasó en 20 de 25 esta temporada (falló con 8, 6, 5, 8)
- Con 20+ minutos (hoy se esperan 24): 6 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 13 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 20+ minutos: 5 de 8, con 3.5 de media (últimos 60 partidos)
- El rival es #29 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -8% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 3.7; con él en pista metieron el 97% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +1.6%
- Oportunidades: asiste el 22% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a LaMelo Ball, Anthony Edwards: más tiros y balón para él
- Minutos: 24 esperados (suplente, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ❌ Minutos: 23.8 esperados (suplente, ±3.9).
- ✅ Forma: 4.0 en sus últimos 5, 3.2 esta temporada (25 partidos), 2.7 la temporada pasada (línea 4.5).
- ➖ Cómo produce asistencias: asiste el 22.4% de las canastas de sus compañeros en pista × 15.3 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -8% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -8%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 5, 3 (1 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +5%, asistencias +3%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos -6%, triples -9%, asistencias +2%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin LaMelo Ball: más tiros para él.
- Asistencias **3.9** (por componentes 3.6 · por tasa por minuto y defensa rival 4.0): asiste el 22.4% de las canastas de sus compañeros en pista × 15.3 canastas de compañeros esperadas (su equipo 41.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 21.6 | 17.0 | 16.3 | 22.5 |
| Asistencias | 4.0 | 3.7 | 3.2 | 2.6 | 4.0 |
| % de las canastas de compañeros que asiste | 22.8% | 23.0% | 24.4% | 19.7% | 24.7% |
| Pérdidas por jugada | 13.6% | 13.9% | 12.4% | 12.3% | 20.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +3%, vs defensa débil +9%; rebotes: vs defensa fuerte -12%, vs defensa media -0%, vs defensa débil +15%; asistencias: vs defensa fuerte -14%, vs defensa media +12%, vs defensa débil +2%; triples: vs defensa fuerte -14%, vs defensa media +6%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 55% | 41% | 35% | 35% |
| bajo el aro | 20% | 63% | 67% | 69% |
| media distancia | 9% | 45% | 41% | 41% |
| triple de esquina | 8% | 36% | 38% | 37% |
| pintura | 7% | 38% | 45% | 45% |

#### Ayo Dosunmu (bases/escoltas) vs Phoenix Suns

- Minutos esperados: **34.2** (± 3.0); 104 partidos en la base.
- Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin LaMelo Ball, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias +2%)
- LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -0%, asistencias +5%)
- Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ayo Dosunmu: menos de 2.5 triples** (60%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Phoenix Suns contra bases/escoltas en triples: +0% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.2 triples?** (línea 2.5; 34.2 minutos esperados)

En corto:

- La pasó en 16 de 25 esta temporada (falló con 4, 4, 4, 4)
- Con 30+ minutos (hoy se esperan 34): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 13 de 16 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 30+ minutos: 7 de 10, con 1.9 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +0% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 43% de acierto); el rival es #12 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 48% (52% de acierto), recibe y tira 26% (41% de acierto), creado 18% (41% de acierto); en penetración el rival es #18 de 30 en lo que deja (#1 = el que más; 1.06 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.2 triples intentados esperados al 42%
- Su equipo no tiene a LaMelo Ball, Anthony Edwards: más tiros y balón para él
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 34.2 esperados (titular, ±3.0).
- ✅ Forma: 1.4 en sus últimos 5, 2.2 esta temporada (25 partidos), 1.7 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.2 triples intentados (su ritmo 5.8 por 36'; el rival concede -2% de triples en su reparto) × 42% esperado.
- ➖ Defensa: el rival concede +0% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado +0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Donte DiVincenzo ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin LaMelo Ball, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias +2%).
- ⚠️ LaMelo Ball ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Anthony Edwards, la estrella de su equipo (20 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -0%, asistencias +5%).
- ⚠️ Anthony Edwards ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: sin LaMelo Ball: más tiros para él.
- Triples **2.2** (por componentes 2.2 · por tasa por minuto y defensa rival 2.2): 5.2 triples intentados (su ritmo 5.8 por 36'; el rival concede -2% de triples en su reparto) × 42% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.6 | 34.1 | 32.6 | 27.5 | 34.0 |
| Triples anotados | 1.4 | 2.2 | 2.2 | 1.8 | 1.0 |
| Triples intentados | 5.6 | 5.9 | 5.1 | 4.1 | 4.0 |
| % triples | 25.0% | 37.3% | 42.2% | 43.8% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -8%, vs defensa débil +10%; rebotes: vs defensa fuerte -18%, vs defensa media -9%, vs defensa débil +29%; asistencias: vs defensa fuerte +6%, vs defensa media -11%, vs defensa débil +5%; triples: vs defensa fuerte -7%, vs defensa media -4%, vs defensa débil +12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 38% | 66% | 67% | 69% |
| triple frontal | 27% | 43% | 35% | 35% |
| pintura | 21% | 39% | 45% | 45% |
| triple de esquina | 10% | 40% | 38% | 37% |
| media distancia | 4% | 46% | 41% | 41% |

## Denver Nuggets @ Utah Jazz

Diferencia esperada: Denver Nuggets por 5.5.

Parte de lesiones: Jusuf Nurkic (Day-To-Day); Svi Mykhailiuk (Out); Jaren Jackson Jr. (Out); Josh Green (Out); Spencer Jones (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| UTAH | Keyonte George | 22.6 | 21.5 | -1% | 4.1 | -0.4" |
| DEN | Nikola Jokic | 23.9 | 24.0 | +3% | 11.3 | -0.7" |
| DEN | Jamal Murray | 25.8 | 25.3 | +6% | 4.4 | -1.6" |
| UTAH | Ace Bailey | 16.0 | 16.2 | -1% | 5.7 | +4.6" |
| UTAH | Darryn Peterson | 17.6 | 15.7 | -1% | 4.4 | +0.6" |
| DEN | Christian Braun | 14.5 | 13.5 | +6% | 4.6 | +0.4" |
| UTAH | Lauri Markkanen | 21.9 | 19.7 | +4% | 7.4 | +4.6" |
| DEN | Cameron Johnson | 13.3 | 12.9 | +2% | 3.3 | -0.1" |
| UTAH | Brice Sensabaugh | 15.4 | 12.8 | +4% | 3.9 | -2.4" |
| DEN | Aaron Gordon | 10.8 | 9.6 | +3% | 4.6 | -0.1" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Cameron Johnson: menos de 2.5 triples** | **64%** | 66% | 62% | 2.0 ± 1.5 | 6/10 | 13/19 | 2, 3, 4, 6 | 1.54 (65%) |
| **Aaron Gordon: más de 0.5 triples** | **62%** | 61% | 64% | 1.0 ± 1.0 | 6/10 | 14/21 | 0, 1, 0 | 1.46 (69%) |
| **Lauri Markkanen: más de 5.5 rebotes** | **61%** | 67% | 55% | 7.4 ± 3.3 | 7/10 | 7/9 | 8 | 1.67 (60%) |
| **Cameron Johnson: más de 1.5 asistencias** | **61%** | 61% | 60% | 2.2 ± 1.6 | 7/10 | 12/19 | 3, 6, 0, 4 | 1.55 (65%) |
| **Keyonte George: menos de 7.5 asistencias** | **59%** | 62% | 53% | 6.8 ± 3.1 | 8/10 | 15/24 | 4, 2, 7 | 1.77 (57%) |
| **Aaron Gordon: menos de 2.5 asistencias** | **58%** | 58% | 58% | 2.4 ± 1.8 | 5/10 | 13/21 | 4, 2, 1 | 1.61 (62%) |
| **Ace Bailey: más de 1.5 triples** | **58%** | 59% | 56% | 2.0 ± 1.5 | 6/10 | 11/25 | 1, 1, 1, 2, 1 | 1.66 (60%) |
| **Lauri Markkanen: más de 27.5 pts+reb+ast** | **58%** | 64% | 52% | 32.0 ± 10.0 | 7/10 | 6/9 | 36 | 1.80 (56%) |

### Fichas de los jugadores destacados

#### Cameron Johnson (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **26.6** (± 6.4); 78 partidos en la base.
- Su prop más probable hoy: **Cameron Johnson: menos de 2.5 triples** (64%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: +4%.

**¿Por qué 2.0 triples?** (línea 2.5; 26.6 minutos esperados)

En corto:

- La pasó en 13 de 19 esta temporada (falló con 3, 3, 4, 4)
- Con 23+ minutos (hoy se esperan 27): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 17 de 23 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 23+ minutos: 9 de 17, con 2.6 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (35% de sus tiros, 38% de acierto); el rival es #3 de 30 en acierto que deja ahí (36%, liga 35%)
- Su segunda zona es triple de esquina (20% de sus tiros, 39% de acierto); el rival es #29 de 30 en acierto que deja ahí (36%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 50% (33% de acierto), penetración 28% (62% de acierto), creado 17% (37% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 0.98 puntos por tiro frente a 1.07 de media)
- Oportunidades: 5.4 triples intentados esperados al 38%
- Minutos: 27 esperados (titular, ±6)

Razonamiento (1 factores a favor, 2 en contra):

- ❌ Minutos: 26.6 esperados (titular, ±6.4).
- ✅ Forma: 2.0 en sus últimos 5, 2.1 esta temporada (19 partidos), 2.0 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 5.4 triples intentados (su ritmo 6.9 por 36'; el rival concede +4% de triples en su reparto) × 38% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +2%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2, 3, 4, 6 (1 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: minutos inestables.
- Triples **2.0** (por componentes 2.1 · por tasa por minuto y defensa rival 1.9): 5.4 triples intentados (su ritmo 6.9 por 36'; el rival concede +4% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 28.6 | 28.6 | 30.4 | 29.5 |
| Triples anotados | 2.0 | 2.2 | 2.1 | 2.0 | 3.8 |
| Triples intentados | 6.6 | 6.2 | 5.9 | 4.8 | 7.0 |
| % triples | 30.3% | 35.5% | 34.8% | 41.3% | 53.6% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media +5%, vs defensa débil +1%; rebotes: vs defensa fuerte +9%, vs defensa media -9%, vs defensa débil +2%; asistencias: vs defensa fuerte +6%, vs defensa media -13%, vs defensa débil +7%; triples: vs defensa fuerte -4%, vs defensa media +6%, vs defensa débil -2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 38% | 35% | 36% |
| bajo el aro | 23% | 70% | 67% | 71% |
| triple de esquina | 20% | 39% | 38% | 36% |
| pintura | 14% | 42% | 45% | 48% |
| media distancia | 8% | 40% | 41% | 42% |

#### Aaron Gordon (aleros/ala-pívots) vs Utah Jazz

- Minutos esperados: **25.8** (± 5.6); 60 partidos en la base.
- Su prop más probable hoy: **Aaron Gordon: más de 0.5 triples** (62%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Utah Jazz contra aleros/ala-pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 1.0 triples?** (línea 0.5; 25.8 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 8 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 15 de 18 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 22+ minutos: 16 de 21, con 1.8 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +3% frente a la media)
- Su zona principal es triple frontal (28% de sus tiros, 30% de acierto); el rival es #3 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 30% (30% de acierto), penetración 16% (60% de acierto), aro 14% (61% de acierto); en recibe y tira el rival es #29 de 30 en lo que deja (#1 = el que más; 0.98 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.5 triples intentados esperados al 33%
- Minutos: 26 esperados (titular, ±6)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 25.8 esperados (titular, ±5.6).
- ✅ Forma: 0.6 en sus últimos 5, 0.9 esta temporada (21 partidos), 1.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.5 triples intentados (su ritmo 4.6 por 36'; el rival concede +4% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede +3% de triples por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +2%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 1, 0 (1 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- Triples **1.0** (por componentes 1.2 · por tasa por minuto y defensa rival 0.9): 3.5 triples intentados (su ritmo 4.6 por 36'; el rival concede +4% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 27.2 | 28.3 | 28.0 | 29.0 |
| Triples anotados | 0.6 | 0.7 | 0.9 | 1.6 | 0.3 |
| Triples intentados | 2.2 | 2.8 | 3.4 | 4.4 | 3.0 |
| % triples | 27.3% | 25.0% | 26.4% | 37.4% | 11.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -0%, vs defensa débil +13%; rebotes: vs defensa fuerte -15%, vs defensa media -7%, vs defensa débil +22%; asistencias: vs defensa fuerte -17%, vs defensa media +7%, vs defensa débil +12%; triples: vs defensa fuerte -18%, vs defensa media +22%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 34% | 71% | 67% | 71% |
| triple frontal | 28% | 30% | 35% | 36% |
| pintura | 15% | 34% | 45% | 48% |
| triple de esquina | 13% | 39% | 38% | 36% |
| media distancia | 11% | 41% | 41% | 42% |

#### Lauri Markkanen (aleros/ala-pívots) vs Denver Nuggets

- Minutos esperados: **31.0** (± 8.0); 51 partidos en la base.
- sin Svi Mykhailiuk (8 partidos): 31.1 min vs 34.2 con él; reb +17%/min, ast +20%/min
- Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- cambio de rol esta temporada (por minuto): tpm +46%; se da más peso a la línea de la casa
- Su prop más probable hoy: **Lauri Markkanen: más de 5.5 rebotes** (61%). Con 80% de probabilidad: más de 4.5 / menos de 10.5.
- Defensa de Denver Nuggets contra aleros/ala-pívots en rebotes: -3% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 7.4 rebotes?** (línea 5.5; 31.0 minutos esperados)

En corto:

- La pasó en 7 de 9 esta temporada (falló con 5, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en rebotes a aleros/ala-pívots: 11 de 13 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 11 de 15, con 7.6 de media (últimos 60 partidos)
- El rival es #22 de 30 en rebotes que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -3% frente a la media)
- El rival es #21 de 30 en rebotes que concede en total (#1 = el que más)
- El rival es #17 de 30 en rebotes ofensivos que concede en total (#1 = el que más)
- Rebotes disponibles con él en pista (últimos 10): 29.5 tiros fallados del rival y 33.1 de su equipo por partido; se queda el 16% y el 5%; el rival falla 45.4 tiros por partido (#28 de 30, #1 = el que más falla)
- Minutos: 31 esperados (titular, ±8)

Razonamiento (4 factores a favor, 2 en contra):

- ❌ Minutos: 31.0 esperados (titular, ±8.0).
- ✅ Forma: 7.4 en sus últimos 5, 6.6 esta temporada (9 partidos), 6.9 la temporada pasada (línea 5.5).
- ➖ Cómo produce rebotes: defensivos 5.2 = captura el 15.7% de los fallos del rival en pista × 43.7 fallos esperados del rival (liga 47.0) × 65% del partido; ofensivos 1.8 = 5.1% de los fallos de su equipo × 47.8.
- ❌ Defensa: el rival concede -3% de rebotes por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -3%.
- ✅ Altura: mide 7'1", 4.6 pulgadas más que los aleros/ala-pívots del rival (+1.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 8 (1 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Svi Mykhailiuk (8 partidos): 31.1 min vs 34.2 con él; reb +17%/min, ast +20%/min.
- ⚠️ Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ cambio de rol esta temporada (por minuto): tpm +46%; se da más peso a la línea de la casa.

- ⚠️ Alertas: minutos inestables.
- Rebotes **7.4** (por componentes 7.0 · por tasa por minuto y defensa rival 7.4): defensivos 5.2 = captura el 15.7% de los fallos del rival en pista × 43.7 fallos esperados del rival (liga 47.0) × 65% del partido; ofensivos 1.8 = 5.1% de los fallos de su equipo × 47.8.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 32.4 | 30.8 | 30.7 | 34.4 | 36.0 |
| Rebotes | 7.4 | 6.2 | 6.6 | 6.9 | 8.0 |
| % de los fallos del rival que captura | 18.1% | 15.6% | 16.7% | 14.0% | 18.2% |
| % de los fallos de su equipo que captura | 4.4% | 4.8% | 4.8% | 5.7% | 4.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -4%, vs defensa débil +14%; rebotes: vs defensa fuerte +12%, vs defensa media -5%, vs defensa débil -7%; asistencias: vs defensa fuerte -12%, vs defensa media +20%, vs defensa débil -3%; triples: vs defensa fuerte -4%, vs defensa media +10%, vs defensa débil -12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 36% | 35% | 35% | 35% |
| bajo el aro | 24% | 68% | 67% | 70% |
| pintura | 22% | 47% | 45% | 46% |
| triple de esquina | 9% | 41% | 38% | 37% |
| media distancia | 9% | 31% | 41% | 40% |

#### Keyonte George (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **36.9** (± 3.2); 78 partidos en la base.
- Svi Mykhailiuk ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Keyonte George: menos de 7.5 asistencias** (59%). Con 80% de probabilidad: más de 3.5 / menos de 9.5.
- Defensa de Denver Nuggets contra bases/escoltas en asistencias: +2% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 6.8 asistencias?** (línea 7.5; 36.9 minutos esperados)

En corto:

- La pasó en 15 de 24 esta temporada (falló con 13, 10, 11, 8)
- Con 33+ minutos (hoy se esperan 37): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 13 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 33+ minutos: 6 de 10, con 7.0 de media (últimos 60 partidos)
- El rival es #13 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Asistencias esperadas: 6.2 por partido si sus compañeros metieran lo normal (tiene 6.2; con él en pista metieron el 101% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.2%
- Oportunidades: asiste el 26% de las canastas de sus compañeros con él en pista
- Minutos: 37 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 36.9 esperados (titular, ±3.2).
- ✅ Forma: 6.6 en sus últimos 5, 6.6 esta temporada (24 partidos), 6.1 la temporada pasada (línea 7.5).
- ➖ Cómo produce asistencias: asiste el 26.3% de las canastas de sus compañeros en pista × 25.0 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +2% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 4, 2, 7 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Svi Mykhailiuk ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **6.8** (por componentes 6.6 · por tasa por minuto y defensa rival 6.9): asiste el 26.3% de las canastas de sus compañeros en pista × 25.0 canastas de compañeros esperadas (su equipo 42.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 38.2 | 36.3 | 34.3 | 33.1 | 34.0 |
| Asistencias | 6.6 | 6.2 | 6.6 | 6.1 | 4.3 |
| % de las canastas de compañeros que asiste | 23.8% | 24.7% | 28.8% | 26.2% | 19.3% |
| Pérdidas por jugada | 18.8% | 18.6% | 17.0% | 13.7% | 20.2% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +2%, vs defensa media -5%, vs defensa débil +6%; rebotes: vs defensa fuerte -14%, vs defensa media +10%, vs defensa débil +4%; asistencias: vs defensa fuerte -9%, vs defensa media +0%, vs defensa débil +12%; triples: vs defensa fuerte -9%, vs defensa media +13%, vs defensa débil -12%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 37% | 35% | 35% |
| pintura | 30% | 50% | 45% | 46% |
| media distancia | 15% | 43% | 41% | 40% |
| bajo el aro | 12% | 68% | 67% | 70% |
| triple de esquina | 5% | 36% | 38% | 37% |

#### Ace Bailey (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **33.2** (± 4.0); 97 partidos en la base.
- Svi Mykhailiuk ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ace Bailey: más de 1.5 triples** (58%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Denver Nuggets contra bases/escoltas en triples: -0% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.0 triples?** (línea 1.5; 33.2 minutos esperados)

En corto:

- La pasó en 11 de 25 esta temporada (falló con 1, 1, 1, 0)
- Con 29+ minutos (hoy se esperan 33): 8 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 6 de 13 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 29+ minutos: 8 de 11, con 2.9 de media (últimos 60 partidos)
- El rival es #11 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +1% frente a la media)
- Su zona principal es triple frontal (31% de sus tiros, 34% de acierto); el rival es #13 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 40% (34% de acierto), creado 24% (52% de acierto), penetración 11% (52% de acierto); en recibe y tira el rival es #3 de 30 en lo que deja (#1 = el que más; 1.12 puntos por tiro frente a 1.07 de media)
- Oportunidades: 6.4 triples intentados esperados al 33%
- Minutos: 33 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 33.2 esperados (titular, ±4.0).
- ✅ Forma: 2.4 en sus últimos 5, 1.7 esta temporada (25 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 6.4 triples intentados (su ritmo 6.7 por 36'; el rival concede +2% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede +1% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ✅ Altura: mide 6'9", 4.6 pulgadas más que los bases/escoltas del rival (+1.6% en esta estadística).
- ➖ Ritmo del partido: +0% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 1, 1, 2, 1 (1 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Svi Mykhailiuk ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jaren Jackson Jr. ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **2.0** (por componentes 2.1 · por tasa por minuto y defensa rival 2.0): 6.4 triples intentados (su ritmo 6.7 por 36'; el rival concede +2% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 31.5 | 31.0 | 27.6 | 28.0 |
| Triples anotados | 2.4 | 1.9 | 1.7 | 1.9 | 1.2 |
| Triples intentados | 5.2 | 5.4 | 5.6 | 5.5 | 6.2 |
| % triples | 46.2% | 35.2% | 30.0% | 34.4% | 19.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -4%, vs defensa media -0%, vs defensa débil +6%; rebotes: vs defensa fuerte +1%, vs defensa media -8%, vs defensa débil +6%; asistencias: vs defensa fuerte +7%, vs defensa media -4%, vs defensa débil -5%; triples: vs defensa fuerte +3%, vs defensa media -7%, vs defensa débil +6%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 34% | 35% | 35% |
| bajo el aro | 20% | 68% | 67% | 70% |
| media distancia | 18% | 40% | 41% | 40% |
| pintura | 17% | 57% | 45% | 46% |
| triple de esquina | 14% | 32% | 38% | 37% |

## Atlanta Hawks @ Portland Trail Blazers

Diferencia esperada: Portland Trail Blazers por 1.5.

Parte de lesiones: CJ McCollum (Out); Jrue Holiday (Out); Luguentz Dort (Out); Vit Krejci (Out); Mouhamed Gueye (Out); Asa Newell (Out); Shaedon Sharpe (Out); Henri Veesaar (Out); Damian Lillard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| POR | Deni Avdija | 26.4 | 24.1 | +1% | 9.0 | -0.3" |
| ATL | Dyson Daniels | 11.6 | 10.1 | -1% | 8.2 | +3.0" |
| POR | Toumani Camara | 15.4 | 12.9 | +1% | 5.7 | -1.3" |
| ATL | Jalen Johnson | 19.8 | 21.0 | -3% | 9.2 | +0.6" |
| ATL | Onyeka Okongwu | 14.1 | 13.6 | -3% | 8.4 | +2.6" |
| ATL | Nickeil Alexander-Walker | 20.6 | 18.9 | -0% | 3.3 | +1.0" |
| POR | Donovan Clingan | 13.8 | 11.8 | +1% | 12.5 | +3.0" |
| POR | Sidy Cissoko | 11.5 | 8.9 | -2% | 3.3 | +1.0" |
| POR | Ja Morant | 18.0 | 17.4 | -2% | 3.0 | -3.0" |
| ATL | Aaron Wiggins | 14.3 | 13.6 | -0% | 3.4 | +1.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Robert Williams III: menos de 1.5 asistencias** ⚠️ suplente | **64%** | 67% | 60% | 1.2 ± 1.2 | 8/10 | 14/18 | 2 | 1.56 (64%) |
| **Sidy Cissoko: más de 1.5 asistencias** | **63%** | 66% | 59% | 2.5 ± 1.6 | 6/10 | 13/24 | 1, 1 | 1.59 (63%) |
| **Jalen Johnson: menos de 1.5 triples** | **63%** | 67% | 58% | 1.2 ± 1.1 | 7/10 | 14/20 | 0, 0 | 1.61 (62%) |
| **Donovan Clingan: más de 0.5 triples** | **63%** | 61% | 65% | 1.1 ± 1.1 | 5/10 | 14/24 | 2, 0 | 1.44 (69%) |
| **Toumani Camara: más de 1.5 asistencias** | **62%** | 66% | 56% | 2.5 ± 1.6 | 6/10 | 10/24 | 2, 1 | 1.67 (60%) |
| **Ja Morant: menos de 3.5 rebotes** | **62%** | 65% | 59% | 3.0 ± 1.8 | 8/10 | 7/9 | 2 | 1.59 (63%) |
| **Sidy Cissoko: más de 9.5 pts+ast** | **62%** | 69% | 51% | 14.0 ± 5.9 | 5/10 | 11/24 | 7, 7 | 1.82 (55%) |
| **Dyson Daniels: menos de 0.5 triples** | **61%** | 61% | 61% | 0.6 ± 0.9 | 6/10 | 17/23 | 0, 0 | 1.53 (65%) |

### Fichas de los jugadores destacados

#### Robert Williams III (pívots) vs Atlanta Hawks

- Minutos esperados: **17.6** (± 3.0); 83 partidos en la base.
- sin Jrue Holiday (22 partidos): 17.3 min vs 17.3 con él; pts -11%/min, reb +6%/min
- sin Damian Lillard, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -9%, asistencias -4%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Robert Williams III: menos de 1.5 asistencias** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra pívots en asistencias: +15% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 asistencias?** (línea 1.5; 17.6 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 4, 2, 2, 2)
- Contra las ~10 mejores defensas en asistencias a pívots: 8 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 15 de 21, con 1.1 de media (últimos 60 partidos)
- El rival es #1 de 30 en asistencias que concede a pívots por minuto (#1 = el que más concede; +15% frente a la media)
- Asistencias esperadas: 1.0 por partido si sus compañeros metieran lo normal (tiene 0.9; con él en pista metieron el 91% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +5.6%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 18 esperados (suplente, ±3)

Razonamiento (2 factores a favor, 4 en contra):

- ❌ Minutos: 17.6 esperados (suplente, ±3.0).
- ✅ Forma: 0.4 en sus últimos 5, 0.9 esta temporada (18 partidos), 1.2 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 8.2% de las canastas de sus compañeros en pista × 12.1 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +15% de asistencias por minuto a pívots (defensa débil); ajuste aplicado +15%.
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 2 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jrue Holiday (22 partidos): 17.3 min vs 17.3 con él; pts -11%/min, reb +6%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (3 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -9%, asistencias -4%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Damian Lillard: más tiros para él.
- Asistencias **1.2** (por componentes 0.9 · por tasa por minuto y defensa rival 1.2): asiste el 8.2% de las canastas de sus compañeros en pista × 12.1 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.8 | 17.1 | 16.7 | 17.4 | 20.0 |
| Asistencias | 0.4 | 0.9 | 0.9 | 1.1 | 2.0 |
| % de las canastas de compañeros que asiste | 3.0% | 7.1% | 7.4% | 8.5% | 12.0% |
| Pérdidas por jugada | 4.3% | 11.4% | 12.9% | 13.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media +9%, vs defensa débil -5%; rebotes: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +13%; asistencias: vs defensa fuerte -29%, vs defensa media +16%, vs defensa débil +10%; triples: vs defensa fuerte -52%, vs defensa media -14%, vs defensa débil +89%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 73% | 72% | 67% | 67% |
| pintura | 15% | 52% | 45% | 44% |
| triple de esquina | 7% | 38% | 38% | 37% |
| media distancia | 3% | 43% | 41% | 42% |
| triple frontal | 2% | 33% | 35% | 34% |

#### Sidy Cissoko (bases/escoltas) vs Atlanta Hawks

- Minutos esperados: **30.9** (± 4.1); 103 partidos en la base.
- sin Jrue Holiday (31 partidos): 23.6 min vs 18.6 con él; pts +14%/min, reb -21%/min
- sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -4%, asistencias +1%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Sidy Cissoko: más de 1.5 asistencias** (63%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Atlanta Hawks contra bases/escoltas en asistencias: -1% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 30.9 minutos esperados)

En corto:

- La pasó en 13 de 24 esta temporada (falló con 1, 0, 0, 1)
- Con 27+ minutos (hoy se esperan 31): 7 de 10 en sus últimos 15
- Hoy juega más que de costumbre (31 min frente a 28): con 27+ minutos, esta temporada y la pasada, la pasó 15 de 22 (68%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 5 de 16 (últimos 40 partidos)
- El rival es #19 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -1% frente a la media)
- Asistencias esperadas: 1.9 por partido si sus compañeros metieran lo normal (tiene 1.7; con él en pista metieron el 89% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +6.3%
- Oportunidades: asiste el 10% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 31 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 30.9 esperados (titular, ±4.1).
- ✅ Forma: 1.8 en sus últimos 5, 1.8 esta temporada (24 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 10.4% de las canastas de sus compañeros en pista × 22.0 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -1% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado -1%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 1 (0 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Jrue Holiday (31 partidos): 23.6 min vs 18.6 con él; pts +14%/min, reb -21%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -4%, asistencias +1%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.5** (por componentes 2.4 · por tasa por minuto y defensa rival 2.4): asiste el 10.4% de las canastas de sus compañeros en pista × 22.0 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 27.5 | 25.5 | 18.5 | 20.0 |
| Asistencias | 1.8 | 1.7 | 1.8 | 1.4 | 1.0 |
| % de las canastas de compañeros que asiste | 9.3% | 8.4% | 9.5% | 9.5% | 6.5% |
| Pérdidas por jugada | 8.6% | 8.5% | 9.5% | 15.6% | 13.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +9%, vs defensa media +1%, vs defensa débil -10%; rebotes: vs defensa fuerte -21%, vs defensa media -2%, vs defensa débil +20%; asistencias: vs defensa fuerte +11%, vs defensa media -15%, vs defensa débil -1%; triples: vs defensa fuerte -10%, vs defensa media -4%, vs defensa débil +9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 32% | 29% | 35% | 34% |
| triple de esquina | 31% | 36% | 38% | 37% |
| bajo el aro | 25% | 69% | 67% | 67% |
| pintura | 10% | 34% | 45% | 44% |
| media distancia | 2% | 40% | 41% | 42% |

#### Jalen Johnson (aleros/ala-pívots) vs Portland Trail Blazers

- Minutos esperados: **34.6** (± 3.0); 101 partidos en la base.
- CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Luguentz Dort: muestra insuficiente (1 partidos sin él)
- Su prop más probable hoy: **Jalen Johnson: menos de 1.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra aleros/ala-pívots en triples: -4% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.2 triples?** (línea 1.5; 34.6 minutos esperados)

En corto:

- La pasó en 14 de 20 esta temporada (falló con 2, 2, 3, 2)
- Con 31+ minutos (hoy se esperan 35): 8 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a aleros/ala-pívots: 6 de 11 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 31+ minutos: 5 de 11, con 1.5 de media (últimos 60 partidos)
- El rival es #25 de 30 en triples que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -8% frente a la media)
- Su zona principal es triple frontal (25% de sus tiros, 32% de acierto); el rival es #18 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): penetración 38% (65% de acierto), recibe y tira 23% (25% de acierto), creado 15% (38% de acierto); en penetración el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.1 triples intentados esperados al 32%
- El rival no tiene a Jrue Holiday (2.4 triples por partido)
- Minutos: 35 esperados (titular, ±3)

Razonamiento (5 factores a favor, 2 en contra):

- ✅ Minutos: 34.6 esperados (titular, ±3.0).
- ✅ Forma: 1.0 en sus últimos 5, 0.9 esta temporada (20 partidos), 1.6 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.1 triples intentados (su ritmo 4.5 por 36'; el rival concede -6% de triples en su reparto) × 32% esperado.
- ✅ Defensa: el rival concede -8% de triples por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -4%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ❌ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ❌ Bajas del rival: sin Jrue Holiday (titular); +1.7% en esta estadística.
- ⚠️ CJ McCollum ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Luguentz Dort: muestra insuficiente (1 partidos sin él).

- ⚠️ Alertas: falla en partidos normales (6 de 20 esta temporada).
- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 4.1 triples intentados (su ritmo 4.5 por 36'; el rival concede -6% de triples en su reparto) × 32% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.2 | 34.2 | 34.2 | 34.2 | 34.0 |
| Triples anotados | 1.0 | 1.1 | 0.9 | 1.6 | 0.0 |
| Triples intentados | 3.6 | 3.9 | 4.0 | 4.6 | 2.5 |
| % triples | 27.8% | 28.2% | 23.5% | 34.8% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +5%, vs defensa débil +6%; rebotes: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +2%; asistencias: vs defensa fuerte -7%, vs defensa media -5%, vs defensa débil +11%; triples: vs defensa fuerte -12%, vs defensa media +3%, vs defensa débil +7%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 32% | 71% | 67% | 64% |
| pintura | 31% | 43% | 45% | 45% |
| triple frontal | 25% | 32% | 35% | 35% |
| media distancia | 10% | 41% | 41% | 42% |
| triple de esquina | 2% | 31% | 38% | 38% |

#### Donovan Clingan (pívots) vs Atlanta Hawks

- Minutos esperados: **31.5** (± 3.8); 107 partidos en la base.
- sin Jrue Holiday (27 partidos): 28.6 min vs 26.4 con él; ast +11%/min
- sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -2%, asistencias +1%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Donovan Clingan: más de 0.5 triples** (63%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Atlanta Hawks contra pívots en triples: -5% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.1 triples?** (línea 0.5; 31.5 minutos esperados)

En corto:

- La pasó en 14 de 24 esta temporada (falló con 0, 0, 0, 0)
- Con 28+ minutos (hoy se esperan 32): 6 de 9 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 7 de 12 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 28+ minutos: 5 de 6, con 1.7 de media (últimos 60 partidos)
- El rival es #24 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -9% frente a la media)
- Su zona principal es triple frontal (33% de sus tiros, 35% de acierto); el rival es #25 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): recibe y tira 26% (30% de acierto), corte 20% (77% de acierto), palmeo 19% (58% de acierto); en recibe y tira el rival es #21 de 30 en lo que deja (#1 = el que más; 1.05 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.1 triples intentados esperados al 34%
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 32 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 31.5 esperados (titular, ±3.8).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (24 partidos), 1.2 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 3.1 triples intentados (su ritmo 3.5 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.
- ❌ Defensa: el rival concede -9% de triples por minuto a pívots (defensa fuerte); ajuste aplicado -5%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ✅ Altura: mide 7'2", 3.0 pulgadas más que los pívots del rival (+1.0% en esta estadística).
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 0 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin Jrue Holiday (27 partidos): 28.6 min vs 26.4 con él; ast +11%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -2%, asistencias +1%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Triples **1.1** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): 3.1 triples intentados (su ritmo 3.5 por 36'; el rival concede -2% de triples en su reparto) × 34% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 29.5 | 27.3 | 26.9 | 29.5 |
| Triples anotados | 0.8 | 0.9 | 0.9 | 1.1 | 1.0 |
| Triples intentados | 3.0 | 2.6 | 2.5 | 3.3 | 4.0 |
| % triples | 26.7% | 34.6% | 36.1% | 32.5% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media -2%, vs defensa débil +7%; rebotes: vs defensa fuerte -10%, vs defensa media +8%, vs defensa débil +6%; asistencias: vs defensa fuerte -12%, vs defensa media +3%, vs defensa débil +6%; triples: vs defensa fuerte -11%, vs defensa media +9%, vs defensa débil -1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 51% | 66% | 67% | 67% |
| triple frontal | 33% | 35% | 35% | 34% |
| pintura | 12% | 48% | 45% | 44% |
| triple de esquina | 2% | 31% | 38% | 37% |
| media distancia | 1% | 45% | 41% | 42% |

#### Toumani Camara (aleros/ala-pívots) vs Atlanta Hawks

- Minutos esperados: **35.1** (± 3.0); 112 partidos en la base.
- sin Jrue Holiday (31 partidos): 33.7 min vs 32.5 con él; ast +20%/min
- sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +5%, asistencias +2%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Toumani Camara: más de 1.5 asistencias** (62%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Atlanta Hawks contra aleros/ala-pívots en asistencias: -2% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 35.1 minutos esperados)

En corto:

- La pasó en 10 de 24 esta temporada (falló con 1, 0, 1, 0)
- Con 31+ minutos (hoy se esperan 35): 4 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a aleros/ala-pívots: 2 de 8 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 10 de 16, con 2.1 de media (últimos 60 partidos)
- El rival es #18 de 30 en asistencias que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -2% frente a la media)
- Asistencias esperadas: 2.0 por partido si sus compañeros metieran lo normal (tiene 1.9; con él en pista metieron el 93% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +4.3%
- Oportunidades: asiste el 8% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 35 esperados (titular, ±3)

Razonamiento (3 factores a favor, 0 en contra):

- ✅ Minutos: 35.1 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 1.5 esta temporada (24 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 7.9% de las canastas de sus compañeros en pista × 24.0 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).
- ➖ Defensa: el rival concede -2% de asistencias por minuto a aleros/ala-pívots (defensa media); ajuste aplicado -2%.
- ✅ Ritmo del partido: +2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 1 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Jrue Holiday (31 partidos): 33.7 min vs 32.5 con él; ast +20%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +5%, asistencias +2%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.5** (por componentes 2.3 · por tasa por minuto y defensa rival 2.5): asiste el 7.9% de las canastas de sus compañeros en pista × 24.0 canastas de compañeros esperadas (su equipo 40.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.8 | 33.7 | 31.0 | 33.3 | 36.5 |
| Asistencias | 1.6 | 1.9 | 1.5 | 2.4 | 1.5 |
| % de las canastas de compañeros que asiste | 7.1% | 8.1% | 6.9% | 9.5% | 5.6% |
| Pérdidas por jugada | 11.0% | 11.4% | 10.7% | 13.2% | 3.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -13%, vs defensa media +1%, vs defensa débil +20%; rebotes: vs defensa fuerte -4%, vs defensa media +1%, vs defensa débil +5%; asistencias: vs defensa fuerte -5%, vs defensa media -7%, vs defensa débil +11%; triples: vs defensa fuerte -12%, vs defensa media +11%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 45% | 38% | 35% | 34% |
| triple de esquina | 22% | 34% | 38% | 37% |
| bajo el aro | 21% | 67% | 67% | 67% |
| pintura | 10% | 42% | 45% | 44% |
| media distancia | 2% | 40% | 41% | 42% |
