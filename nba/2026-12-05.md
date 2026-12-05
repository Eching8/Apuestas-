# Props NBA 2026-12-05

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 36 de 21
- ✅ Props de línea principal: muestra: 686 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 65.2% vs prometido 67.7%
- ✅ Picks seguros: muestra: 849 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 88.5% vs prometido 86.6%
- ⬜ Props con cuota: beneficio positivo: -9.00 u en 686
- ✅ Combinadas: muestra: 301 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.2% vs prometido 33.8%

## Seguimiento: combinadas de prueba del 2026-12-04

Ganadas 2 de 5 liquidadas.

**Combinada segura B (principales)** — ✅ GANADA (prob. 45%, cuota 2.22)
  - ✅ Kyrie Irving: menos de 1.5 robos → 0
  - ✅ Tyrese Maxey: menos de 0.5 tapones → 0

**Segura cuota 2+** — ✅ GANADA (prob. 45%, cuota 2.22)
  - ✅ Kyrie Irving: menos de 1.5 robos → 0
  - ✅ Tyrese Maxey: menos de 0.5 tapones → 0

**Bet builder (Philadelphia 76ers @ Atlanta Hawks)** — ❌ perdida (prob. 37%)
  - ✅ Kingston Flemings: más de 2.5 asistencias → 9
  - ✅ Nickeil Alexander-Walker: más de 1.5 asistencias → 2
  - ✅ VJ Edgecombe: más de 0.5 triples → 2
  - ❌ Onyeka Okongwu: más de 0.5 triples → 0

**Bet builder (San Antonio Spurs @ Dallas Mavericks)** — ❌ perdida (prob. 34%)
  - ✅ Devin Vassell: más de 1.5 asistencias → 2
  - ✅ Victor Wembanyama: más de 1.5 asistencias → 2
  - ❌ Julian Champagnie: más de 3.5 rebotes → 2
  - ✅ Cooper Flagg: más de 0.5 triples → 2

**Doble de bet builders** — ❌ perdida (prob. 13%)
  - ✅ Kingston Flemings: más de 2.5 asistencias → 9
  - ✅ Nickeil Alexander-Walker: más de 1.5 asistencias → 2
  - ✅ VJ Edgecombe: más de 0.5 triples → 2
  - ❌ Onyeka Okongwu: más de 0.5 triples → 0
  - ✅ Devin Vassell: más de 1.5 asistencias → 2
  - ✅ Victor Wembanyama: más de 1.5 asistencias → 2
  - ❌ Julian Champagnie: más de 3.5 rebotes → 2
  - ✅ Cooper Flagg: más de 0.5 triples → 2

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 18 | 12 | 67% | 64% | - |
| Bet builder | 115 | 48 | 42% | 39% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 30 | 17 | 57% | 47% | +5.34 u en 30 |
| Segura cuota 3+ | 25 | 12 | 48% | 34% | +11.61 u en 25 |
| Segura cuota 5+ | 21 | 3 | 14% | 21% | -6.36 u en 21 |
| Doble de bet builders | 28 | 5 | 18% | 19% | - |
| Combinada segura B (principales) | 30 | 11 | 37% | 27% | +5.98 u en 30 |
| Rachas de temporada (4 patas) | 5 | 0 | 0% | 16% | -5.00 u en 5 |
| Rachas de temporada (8 patas) | 3 | 0 | 0% | 3% | -3.00 u en 3 |
| Tus apuestas | 39 | 3 | 8% | 12% | -31.28 u en 38 |
| De valor cuota 10+ | 4 | 0 | 0% | 13% | -4.00 u en 4 |
| De valor cuota 15+ | 3 | 1 | 33% | 9% | +12.17 u en 3 |
| De valor cuota 30+ | 2 | 0 | 0% | 5% | -2.00 u en 2 |
| De valor cuota 5+ | 6 | 0 | 0% | 22% | -6.00 u en 6 |

## Bet builders del día

Por partido, 4 "más de" de titulares estables sin alertas, en líneas un poco por debajo de su nivel (cada pierna ~72 %+). La probabilidad de acertar todas tiene en cuenta que los jugadores de un mismo partido se mueven algo juntos. **Cuota justa** = 1 / probabilidad (solo para saber cuánto debería pagar; se elige por probabilidad). Backtest 2025-26: prometían ~32 % y acertaron 38-40 % (conservador).

**Boston Celtics @ Detroit Pistons** — acertar las 4: **34%**, cuota justa 2.97

- Ausar Thompson 9+ puntos (72%; esperado 10.9; últ. 10: 9/10)
- Derrick White 3+ asistencias (72%; esperado 3.9; últ. 10: 7/10)
- Kevin Huerter 2+ asistencias (78%; esperado 3.4; últ. 10: 7/10)
- Daniss Jenkins 1+ triples (80%; esperado 2.0; últ. 10: 9/10)

## Combinada segura del día

**Opción A, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Memphis Grizzlies @ Portland Trail Blazers | **Cedric Coward: más de 0.5 robos**<br>el rival concede +23% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +23% | **71%** | 1.45 | 7/10 | 16/22 |
| Boston Celtics @ Detroit Pistons | **Paul George: menos de 0.5 tapones**<br>el rival concede +17% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +17% | **67%** | 1.43 | 8/10 | 14/18 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **47%** | 2.06 |

**Cedric Coward: más de 0.5 robos** (71%):

- La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +23% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 13%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.8 por partido)
- El rival no tiene a Jrue Holiday (1.5 robos por partido), Damian Lillard (0.6 robos por partido)
- Minutos: 30 esperados (titular, ±3)

**Paul George: menos de 0.5 tapones** (67%):

- La pasó en 14 de 18 esta temporada (falló con 1, 1, 2, 2)
- Con 26+ minutos (hoy se esperan 30): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 14 de 19, con 0.5 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +17% frente a la media)
- Oportunidades de tapón (últimos 10): 27.7 tiros de 2 del rival por partido con él en pista; taponó el 0.7%
- El rival es #6 de 30 en tiros de 2 por partido (#1 = el que más; 55.1)
- El 52% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #2 de 30
- Minutos: 30 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Memphis Grizzlies @ Portland Trail Blazers | **Cedric Coward: más de 0.5 robos** | **71%** | 74% | 66% | 1.5 ± 1.3 | 7/10 | 16/22 | 3, 3, 0 | 1.45 (69%) |
| Boston Celtics @ Detroit Pistons | **Paul George: menos de 0.5 tapones** | **67%** | 68% | 66% | 0.4 ± 0.7 | 8/10 | 14/18 | 0, 0 | 1.43 (70%) |
| Boston Celtics @ Detroit Pistons | **Derrick White: más de 0.5 robos** | **65%** | 67% | 62% | 1.0 ± 1.0 | 8/10 | 17/21 | 1, 0, 1, 3, 4 | 1.50 (67%) |
| Boston Celtics @ Detroit Pistons | **Ausar Thompson: más de 0.5 tapones** | **64%** | 66% | 62% | 1.1 ± 1.1 | 7/10 | 13/20 | 0, 1, 0, 1, 0 | 1.49 (67%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.06, probabilidad de acertar todas **47%** (1 de cada 2)

- Cedric Coward: más de 0.5 robos (71%, cuota 1.45) — Memphis Grizzlies @ Portland Trail Blazers — 5 factores a favor, 0 en contra
  - La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
  - Con 26+ minutos (hoy se esperan 30): 9 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 26+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
  - El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +23% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 13%
  - El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.8 por partido)
  - El rival no tiene a Jrue Holiday (1.5 robos por partido), Damian Lillard (0.6 robos por partido)
  - Minutos: 30 esperados (titular, ±3)
- Paul George: menos de 0.5 tapones (67%, cuota 1.43) — Boston Celtics @ Detroit Pistons — 5 factores a favor, 1 en contra
  - La pasó en 14 de 18 esta temporada (falló con 1, 1, 2, 2)
  - Con 26+ minutos (hoy se esperan 30): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 26+ minutos: 14 de 19, con 0.5 de media (últimos 60 partidos)
  - El rival es #2 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +17% frente a la media)
  - Oportunidades de tapón (últimos 10): 27.7 tiros de 2 del rival por partido con él en pista; taponó el 0.7%
  - El rival es #6 de 30 en tiros de 2 por partido (#1 = el que más; 55.1)
  - El 52% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #2 de 30
  - Minutos: 30 esperados (titular, ±4)

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Boston Celtics @ Detroit Pistons | **Neemias Queta: menos de 0.5 triples** | **80%** | 76% | 87% | 0.2 ± 0.5 | 7/10 | 16/21 | 0, 0, 0, 0 | 1.09 (92%) |
| Memphis Grizzlies @ Portland Trail Blazers | **Cedric Coward: más de 0.5 robos** | **71%** | 74% | 66% | 1.5 ± 1.3 | 7/10 | 16/22 | 3, 3, 0 | 1.45 (69%) |
| Memphis Grizzlies @ Portland Trail Blazers | **Ty Jerome: más de 0.5 robos** | **68%** | 69% | 65% | 1.4 ± 1.3 | 6/10 | 11/18 | 2, 1 | 1.46 (69%) |
| Boston Celtics @ Detroit Pistons | **Paul George: menos de 0.5 tapones** | **67%** | 68% | 66% | 0.4 ± 0.7 | 8/10 | 14/18 | 0, 0 | 1.43 (70%) |
| Memphis Grizzlies @ Portland Trail Blazers | **Sidy Cissoko: más de 0.5 robos** | **66%** | 70% | 61% | 1.2 ± 1.1 | 8/10 | 13/22 | 1, 1, 2, 2, 0 | 1.56 (64%) |
| Boston Celtics @ Detroit Pistons | **Isaiah Joe: más de 0.5 robos** | **66%** | 68% | 63% | 1.2 ± 1.1 | 7/10 | 8/11 | 1, 0, 0 | 1.49 (67%) |
| Boston Celtics @ Detroit Pistons | **Derrick White: más de 0.5 robos** | **65%** | 67% | 62% | 1.0 ± 1.0 | 8/10 | 17/21 | 1, 0, 1, 3, 4 | 1.50 (67%) |
| Memphis Grizzlies @ Portland Trail Blazers | **Zach Edey: menos de 1.5 tapones** | **65%** | 66% | 64% | 1.2 ± 1.2 | 8/10 | 10/17 | 0, 0 | 1.46 (69%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **57%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Neemias Queta: menos de 0.5 triples (80%) — Boston Celtics @ Detroit Pistons

**¿Por qué 0.2 triples?** (línea 0.5; 25.0 minutos esperados)

En corto:

- La pasó en 16 de 21 esta temporada (falló con 1, 1, 1, 1)
- Con 21+ minutos (hoy se esperan 25): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 12 de 14, con 0.1 de media (últimos 60 partidos)
- El rival es #19 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 44% de acierto); el rival es #13 de 30 en acierto que deja ahí (38%, liga 38%)
- Cómo tira (últimos 15): corte 34% (70% de acierto), penetración 21% (61% de acierto), palmeo 20% (73% de acierto); en corte el rival es #4 de 30 en lo que deja (#1 = el que más; 1.57 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.5 triples intentados esperados al 38%
- Minutos: 25 esperados (titular, ±5)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 25.0 esperados (titular, ±4.6).
- ✅ Forma: 0.0 en sus últimos 5, 0.2 esta temporada (21 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.5 triples intentados (su ritmo 0.8 por 36'; el rival concede +2% de triples en su reparto) × 38% esperado.
- ✅ Defensa: el rival concede -5% de triples por minuto a pívots (defensa media); ajuste aplicado -4%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ❌ Altura: mide 7'0", 4.0 pulgadas más que los pívots del rival (+1.4% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Triples **0.2** (por componentes 0.2 · por tasa por minuto y defensa rival 0.2): 0.5 triples intentados (su ritmo 0.8 por 36'; el rival concede +2% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 25.7 | 23.6 | 25.0 | 27.5 |
| Triples anotados | 0.0 | 0.3 | 0.2 | 0.0 | 0.0 |
| Triples intentados | 0.2 | 0.5 | 0.4 | 0.1 | 0.0 |
| % triples | 0.0% | 60.0% | 62.5% | 12.5% | - |

#### Cedric Coward: más de 0.5 robos (71%) — Memphis Grizzlies @ Portland Trail Blazers

**¿Por qué 1.5 robos?** (línea 0.5; 29.6 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +23% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 13%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.8 por partido)
- El rival no tiene a Jrue Holiday (1.5 robos por partido), Damian Lillard (0.6 robos por partido)
- Minutos: 30 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 29.6 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.4 esta temporada (22 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +23% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +23%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 3, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -1%, asistencias +0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): roba el 13.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.2 | 29.1 | 29.0 | 25.8 | 25.7 |
| Robos | 0.6 | 1.2 | 1.4 | 0.6 | 2.0 |
| % de las pérdidas del rival que roba | 6.7% | 12.6% | 15.9% | 8.8% | 23.1% |

#### Ty Jerome: más de 0.5 robos (68%) — Memphis Grizzlies @ Portland Trail Blazers

**¿Por qué 1.4 robos?** (línea 0.5; 27.6 minutos esperados)

En corto:

- La pasó en 11 de 18 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +20% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 16%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.8 por partido)
- El rival no tiene a Jrue Holiday (1.5 robos por partido), Damian Lillard (0.6 robos por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 27.6 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 1.1 esta temporada (18 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +20% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +20%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias +2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): roba el 14.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 28.3 | 29.3 | 22.7 | 22.0 |
| Robos | 1.6 | 1.3 | 1.1 | 1.1 | 1.5 |
| % de las pérdidas del rival que roba | 20.5% | 16.0% | 14.2% | 17.4% | 25.0% |

#### Paul George: menos de 0.5 tapones (67%) — Boston Celtics @ Detroit Pistons

**¿Por qué 0.4 tapones?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 1, 1, 2, 2)
- Con 26+ minutos (hoy se esperan 30): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 14 de 19, con 0.5 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +17% frente a la media)
- Oportunidades de tapón (últimos 10): 27.7 tiros de 2 del rival por partido con él en pista; taponó el 0.7%
- El rival es #6 de 30 en tiros de 2 por partido (#1 = el que más; 55.1)
- El 52% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #2 de 30
- Minutos: 30 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±4.2).
- ✅ Forma: 0.2 en sus últimos 5, 0.3 esta temporada (18 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 1.3% de los tiros de 2 del rival en pista × 49.9 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +17% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +17%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Tapones **0.4** (por componentes 0.4 · por tasa por minuto y defensa rival 0.4): tapona el 1.3% de los tiros de 2 del rival en pista × 49.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.6 | 30.0 | 30.2 | 31.9 | 29.5 |
| Tapones | 0.2 | 0.2 | 0.3 | 0.4 | 0.0 |
| % de los tiros de 2 del rival que tapona | 0.7% | 0.7% | 1.2% | 1.3% | 0.0% |

#### Sidy Cissoko: más de 0.5 robos (66%) — Memphis Grizzlies @ Portland Trail Blazers

**¿Por qué 1.2 robos?** (línea 0.5; 32.7 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 6 de 7 en sus últimos 15
- Hoy juega más que de costumbre (33 min frente a 29): con 29+ minutos, esta temporada y la pasada, la pasó 11 de 15 (73%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 20 (últimos 40 partidos)
- El rival es #13 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.6 balones por partido con él en pista y robó el 13%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.7 esperados (titular, ±3.8).
- ✅ Forma: 1.0 en sus últimos 5, 0.7 esta temporada (22 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.0% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 2, 2, 0 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jrue Holiday (29 partidos): 23.6 min vs 18.6 con él; pts +13%/min, reb -21%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -6%, asistencias -1%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.0% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 28.7 | 25.7 | 18.5 | 24.6 |
| Robos | 1.0 | 1.1 | 0.7 | 0.7 | 1.2 |
| % de las pérdidas del rival que roba | 12.2% | 12.8% | 10.1% | 11.3% | 13.3% |

#### Isaiah Joe: más de 0.5 robos (66%) — Boston Celtics @ Detroit Pistons

**¿Por qué 1.2 robos?** (línea 0.5; 28.6 minutos esperados)

En corto:

- La pasó en 8 de 11 esta temporada; los fallos, en partidos raros (jugó 18 min, jugó 4 min, jugó 18 min)
- Con 25+ minutos (hoy se esperan 29): 6 de 6 en sus últimos 15
- Hoy juega más que de costumbre (29 min frente a 24): con 25+ minutos, esta temporada y la pasada, la pasó 14 de 20 (70%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 6 de 7, con 2.1 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 15%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 29 esperados (titular, ±8)

Razonamiento (2 factores a favor, 4 en contra):

- ❌ Minutos: 28.6 esperados (titular, ±7.6).
- ✅ Forma: 2.0 en sus últimos 5, 1.4 esta temporada (11 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.3% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -18% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -18%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 0, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias -3%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 14.3% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 23.9 | 23.5 | 19.9 | 14.7 |
| Robos | 2.0 | 1.4 | 1.4 | 0.7 | 0.3 |
| % de las pérdidas del rival que roba | 15.9% | 15.2% | 15.5% | 9.9% | 7.1% |

#### Derrick White: más de 0.5 robos (65%) — Boston Celtics @ Detroit Pistons

**¿Por qué 1.0 robos?** (línea 0.5; 29.4 minutos esperados)

En corto:

- La pasó en 17 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 10 de 14, con 1.0 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.1 balones por partido con él en pista y robó el 9%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 29.4 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (21 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1, 3, 4 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.1): roba el 11.6% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 30.4 | 29.7 | 34.2 | 36.0 |
| Robos | 1.2 | 1.0 | 1.1 | 1.1 | 1.8 |
| % de las pérdidas del rival que roba | 12.2% | 9.0% | 11.5% | 13.2% | 17.0% |

#### Zach Edey: menos de 1.5 tapones (65%) — Memphis Grizzlies @ Portland Trail Blazers

**¿Por qué 1.2 tapones?** (línea 1.5; 18.3 minutos esperados)

En corto:

- La pasó en 10 de 17 esta temporada (falló con 2, 2, 2, 2)
- Con 14+ minutos (hoy se esperan 18): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 5 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 6 de 12, con 1.5 de media (últimos 60 partidos)
- El rival es #3 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +18% frente a la media)
- Oportunidades de tapón (últimos 10): 20.5 tiros de 2 del rival por partido con él en pista; taponó el 3.9%
- El rival es #26 de 30 en tiros de 2 por partido (#1 = el que más; 46.4)
- El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
- El rival no tiene a Jrue Holiday (0.3 tapones por partido), Damian Lillard (0.2 tapones por partido)
- Minutos: 18 esperados (titular, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 18.3 esperados (titular, ±5.4).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (17 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 5.4% de los tiros de 2 del rival en pista × 47.1 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +18% de tapones por minuto a pívots (defensa débil); ajuste aplicado +18%.
- ❌ Altura: mide 7'3", 2.8 pulgadas más que los pívots del rival (+2.1% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -14%, asistencias +1%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.0 · por tasa por minuto y defensa rival 1.3): tapona el 5.4% de los tiros de 2 del rival en pista × 47.1 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.8 | 19.4 | 19.9 | 25.8 | 20.5 |
| Tapones | 1.0 | 0.8 | 1.1 | 1.9 | 0.0 |
| % de los tiros de 2 del rival que tapona | 6.8% | 3.9% | 5.2% | 7.5% | 0.0% |


## Boston Celtics @ Detroit Pistons

Diferencia esperada: Boston Celtics por 5.5.

Parte de lesiones: Taurean Prince (Out); Cade Cunningham (Out); Jalen Duren (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 23.6 | 25.4 | -3% | 8.0 | -0.7" |
| DET | Daniss Jenkins | 15.7 | 14.2 | -5% | 3.9 | -0.2" |
| DET | Ausar Thompson | 10.9 | 11.5 | -5% | 6.9 | +2.8" |
| BOS | Paul George | 16.7 | 19.0 | -3% | 5.0 | -0.7" |
| BOS | Derrick White | 12.1 | 13.3 | -5% | 3.0 | -1.1" |
| DET | Kevin Huerter | 11.8 | 11.0 | -5% | 3.7 | +1.8" |
| DET | Isaiah Joe | 15.8 | 15.2 | -5% | 3.0 | -0.2" |
| BOS | Payton Pritchard | 12.6 | 12.6 | -5% | 2.8 | -3.1" |
| DET | Duncan Robinson | 13.9 | 15.6 | -4% | 2.9 | -1.3" |
| BOS | Neemias Queta | 10.4 | 12.5 | -7% | 7.7 | +4.0" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Neemias Queta: menos de 0.5 triples** | **80%** | 76% | 87% | 0.2 ± 0.5 | 7/10 | 16/21 | 0, 0, 0, 0 | 1.09 (92%) |
| **Paul George: menos de 0.5 tapones** | **67%** | 68% | 66% | 0.4 ± 0.7 | 8/10 | 14/18 | 0, 0 | 1.43 (70%) |
| **Isaiah Joe: más de 0.5 robos** | **66%** | 68% | 63% | 1.2 ± 1.1 | 7/10 | 8/11 | 1, 0, 0 | 1.49 (67%) |
| **Derrick White: más de 0.5 robos** | **65%** | 67% | 62% | 1.0 ± 1.0 | 8/10 | 17/21 | 1, 0, 1, 3, 4 | 1.50 (67%) |
| **Baylor Scheierman: menos de 1.5 triples** ⚠️ suplente | **65%** | 66% | 63% | 1.1 ± 1.1 | 6/10 | 13/22 | 2, 1, 0, 3, 0 | 1.49 (67%) |
| **Ausar Thompson: más de 0.5 tapones** | **64%** | 66% | 62% | 1.1 ± 1.1 | 7/10 | 13/20 | 0, 1, 0, 1, 0 | 1.49 (67%) |
| **Neemias Queta: más de 0.5 tapones** | **64%** | 65% | 63% | 1.3 ± 1.1 | 5/10 | 12/21 | 2, 1, 1, 3 | 1.48 (68%) |
| **John Collins: menos de 1.5 robos+tapones** | **64%** | 64% | 64% | 1.2 ± 1.1 | 6/10 | 11/21 | 2, 0, 0 | 1.45 (69%) |

### Fichas de los jugadores destacados

#### Neemias Queta (pívots) vs Detroit Pistons

- Minutos esperados: **25.0** (± 4.6); 104 partidos en la base.
- Su prop más probable hoy: **Neemias Queta: menos de 0.5 triples** (80%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Detroit Pistons contra pívots en triples: -4% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 0.2 triples?** (línea 0.5; 25.0 minutos esperados)

En corto:

- La pasó en 16 de 21 esta temporada (falló con 1, 1, 1, 1)
- Con 21+ minutos (hoy se esperan 25): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 11 de 14 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 21+ minutos: 12 de 14, con 0.1 de media (últimos 60 partidos)
- El rival es #19 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; -5% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 44% de acierto); el rival es #13 de 30 en acierto que deja ahí (38%, liga 38%)
- Cómo tira (últimos 15): corte 34% (70% de acierto), penetración 21% (61% de acierto), palmeo 20% (73% de acierto); en corte el rival es #4 de 30 en lo que deja (#1 = el que más; 1.57 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.5 triples intentados esperados al 38%
- Minutos: 25 esperados (titular, ±5)

Razonamiento (6 factores a favor, 1 en contra):

- ✅ Minutos: 25.0 esperados (titular, ±4.6).
- ✅ Forma: 0.0 en sus últimos 5, 0.2 esta temporada (21 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.5 triples intentados (su ritmo 0.8 por 36'; el rival concede +2% de triples en su reparto) × 38% esperado.
- ✅ Defensa: el rival concede -5% de triples por minuto a pívots (defensa media); ajuste aplicado -4%; en su zona principal (esquina3) el rival concede 38% (liga 38%).
- ❌ Altura: mide 7'0", 4.0 pulgadas más que los pívots del rival (+1.4% en esta estadística).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0, 0 (4 de 4 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Triples **0.2** (por componentes 0.2 · por tasa por minuto y defensa rival 0.2): 0.5 triples intentados (su ritmo 0.8 por 36'; el rival concede +2% de triples en su reparto) × 38% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 24.8 | 25.7 | 23.6 | 25.0 | 27.5 |
| Triples anotados | 0.0 | 0.3 | 0.2 | 0.0 | 0.0 |
| Triples intentados | 0.2 | 0.5 | 0.4 | 0.1 | 0.0 |
| % triples | 0.0% | 60.0% | 62.5% | 12.5% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +1%, vs defensa débil +9%; rebotes: vs defensa fuerte -11%, vs defensa media +6%, vs defensa débil +4%; asistencias: vs defensa fuerte -6%, vs defensa media +2%, vs defensa débil +4%; triples: vs defensa fuerte +37%, vs defensa media +59%, vs defensa débil -100%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 62% | 73% | 67% | 65% |
| pintura | 32% | 51% | 45% | 44% |
| media distancia | 3% | 36% | 41% | 39% |
| triple de esquina | 2% | 44% | 38% | 38% |
| triple frontal | 1% | 31% | 35% | 32% |

#### Paul George (aleros/ala-pívots) vs Detroit Pistons

- Minutos esperados: **30.3** (± 4.2); 67 partidos en la base.
- Su prop más probable hoy: **Paul George: menos de 0.5 tapones** (67%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de Detroit Pistons contra aleros/ala-pívots en tapones: +17% respecto a la media; ajuste por su historial contra defensas similares: -4%.

**¿Por qué 0.4 tapones?** (línea 0.5; 30.3 minutos esperados)

En corto:

- La pasó en 14 de 18 esta temporada (falló con 1, 1, 2, 2)
- Con 26+ minutos (hoy se esperan 30): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a aleros/ala-pívots: 7 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 14 de 19, con 0.5 de media (últimos 60 partidos)
- El rival es #2 de 30 en tapones que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +17% frente a la media)
- Oportunidades de tapón (últimos 10): 27.7 tiros de 2 del rival por partido con él en pista; taponó el 0.7%
- El rival es #6 de 30 en tiros de 2 por partido (#1 = el que más; 55.1)
- El 52% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #2 de 30
- Minutos: 30 esperados (titular, ±4)

Razonamiento (5 factores a favor, 1 en contra):

- ✅ Minutos: 30.3 esperados (titular, ±4.2).
- ✅ Forma: 0.2 en sus últimos 5, 0.3 esta temporada (18 partidos), 0.4 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 1.3% de los tiros de 2 del rival en pista × 49.9 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +17% de tapones por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +17%.
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Tapones **0.4** (por componentes 0.4 · por tasa por minuto y defensa rival 0.4): tapona el 1.3% de los tiros de 2 del rival en pista × 49.9 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.6 | 30.0 | 30.2 | 31.9 | 29.5 |
| Tapones | 0.2 | 0.2 | 0.3 | 0.4 | 0.0 |
| % de los tiros de 2 del rival que tapona | 0.7% | 0.7% | 1.2% | 1.3% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -17%, vs defensa media +5%, vs defensa débil +14%; rebotes: vs defensa fuerte +1%, vs defensa media -5%, vs defensa débil +2%; asistencias: vs defensa fuerte -10%, vs defensa media -9%, vs defensa débil +19%; triples: vs defensa fuerte -21%, vs defensa media +1%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 39% | 40% | 35% | 32% |
| media distancia | 22% | 40% | 41% | 39% |
| pintura | 15% | 48% | 45% | 44% |
| bajo el aro | 14% | 61% | 67% | 65% |
| triple de esquina | 11% | 43% | 38% | 38% |

#### Isaiah Joe (bases/escoltas) vs Boston Celtics

- Minutos esperados: **28.6** (± 7.6); 94 partidos en la base.
- sin Cade Cunningham, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias -3%)
- Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Isaiah Joe: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en robos: -18% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.2 robos?** (línea 0.5; 28.6 minutos esperados)

En corto:

- La pasó en 8 de 11 esta temporada; los fallos, en partidos raros (jugó 18 min, jugó 4 min, jugó 18 min)
- Con 25+ minutos (hoy se esperan 29): 6 de 6 en sus últimos 15
- Hoy juega más que de costumbre (29 min frente a 24): con 25+ minutos, esta temporada y la pasada, la pasó 14 de 20 (70%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 20 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 6 de 7, con 2.1 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -18% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.2 balones por partido con él en pista y robó el 15%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 29 esperados (titular, ±8)

Razonamiento (2 factores a favor, 4 en contra):

- ❌ Minutos: 28.6 esperados (titular, ±7.6).
- ✅ Forma: 2.0 en sus últimos 5, 1.4 esta temporada (11 partidos), 0.7 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.3% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -18% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -18%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 1, 0, 0 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ sin Cade Cunningham, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -1%, asistencias -3%).
- ⚠️ Cade Cunningham ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ Jalen Duren ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 14.3% de las pérdidas del rival en pista × 14.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.4 | 23.9 | 23.5 | 19.9 | 14.7 |
| Robos | 2.0 | 1.4 | 1.4 | 0.7 | 0.3 |
| % de las pérdidas del rival que roba | 15.9% | 15.2% | 15.5% | 9.9% | 7.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -26%, vs defensa media +17%, vs defensa débil +4%; rebotes: vs defensa fuerte -5%, vs defensa media +1%, vs defensa débil +5%; asistencias: vs defensa fuerte -22%, vs defensa media +16%, vs defensa débil +10%; triples: vs defensa fuerte -17%, vs defensa media +10%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 61% | 38% | 35% | 34% |
| triple de esquina | 16% | 47% | 38% | 36% |
| bajo el aro | 9% | 64% | 67% | 66% |
| pintura | 7% | 51% | 45% | 43% |
| media distancia | 7% | 53% | 41% | 42% |

#### Derrick White (bases/escoltas) vs Detroit Pistons

- Minutos esperados: **29.4** (± 3.0); 105 partidos en la base.
- Su prop más probable hoy: **Derrick White: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra bases/escoltas en robos: +2% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 1.0 robos?** (línea 0.5; 29.4 minutos esperados)

En corto:

- La pasó en 17 de 21 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 10 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 10 de 17 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 25+ minutos: 10 de 14, con 1.0 de media (últimos 60 partidos)
- El rival es #15 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +2% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 11.1 balones por partido con él en pista y robó el 9%
- El rival es #16 de 30 en balones que pierde (#1 = el que más; 14.0 por partido)
- Minutos: 29 esperados (titular, ±3)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 29.4 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.1 esta temporada (21 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.6% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +2% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +2%.
- ❌ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 1, 3, 4 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **1.0** (por componentes 0.9 · por tasa por minuto y defensa rival 1.1): roba el 11.6% de las pérdidas del rival en pista × 13.1 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 30.4 | 29.7 | 34.2 | 36.0 |
| Robos | 1.2 | 1.0 | 1.1 | 1.1 | 1.8 |
| % de las pérdidas del rival que roba | 12.2% | 9.0% | 11.5% | 13.2% | 17.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -0%, vs defensa media -4%, vs defensa débil +4%; rebotes: vs defensa fuerte -3%, vs defensa media -14%, vs defensa débil +9%; asistencias: vs defensa fuerte -12%, vs defensa media -12%, vs defensa débil +26%; triples: vs defensa fuerte -6%, vs defensa media +6%, vs defensa débil +4%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 49% | 32% | 35% | 32% |
| pintura | 23% | 44% | 45% | 44% |
| media distancia | 11% | 41% | 41% | 39% |
| bajo el aro | 10% | 69% | 67% | 65% |
| triple de esquina | 8% | 38% | 38% | 38% |

#### Baylor Scheierman (bases/escoltas) vs Detroit Pistons

- Minutos esperados: **16.8** (± 3.0); 106 partidos en la base.
- Su prop más probable hoy: **Baylor Scheierman: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Detroit Pistons contra bases/escoltas en triples: -6% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.1 triples?** (línea 1.5; 16.8 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 3, 2, 2, 2)
- Con 13+ minutos (hoy se esperan 17): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 14 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 13+ minutos: 14 de 23, con 1.5 de media (últimos 60 partidos)
- El rival es #28 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Su zona principal es triple frontal (46% de sus tiros, 37% de acierto); el rival es #30 de 30 en acierto que deja ahí (32%, liga 35%)
- Su segunda zona es triple de esquina (24% de sus tiros, 42% de acierto); el rival es #13 de 30 en acierto que deja ahí (38%, liga 38%)
- Cómo tira (últimos 15): recibe y tira 53% (38% de acierto), penetración 22% (47% de acierto), creado 22% (29% de acierto); en recibe y tira el rival es #27 de 30 en lo que deja (#1 = el que más; 1.02 puntos por tiro frente a 1.07 de media)
- Oportunidades: 3.0 triples intentados esperados al 37%
- Minutos: 17 esperados (suplente, ±3)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 16.8 esperados (suplente, ±3.0).
- ❌ Forma: 1.6 en sus últimos 5, 1.3 esta temporada (22 partidos), 1.5 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.0 triples intentados (su ritmo 6.6 por 36'; el rival concede +2% de triples en su reparto) × 37% esperado.
- ✅ Defensa: el rival concede -7% de triples por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%; en su zona principal (triple) el rival concede 32% (liga 35%).
- ✅ Ritmo del partido: -2% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0, 3, 0 (3 de 5 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.

- ⚠️ Alertas: suplente.
- Triples **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): 3.0 triples intentados (su ritmo 6.6 por 36'; el rival concede +2% de triples en su reparto) × 37% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.2 | 16.1 | 18.6 | 18.2 | 16.6 |
| Triples anotados | 1.6 | 1.1 | 1.3 | 1.2 | 1.2 |
| Triples intentados | 3.6 | 3.7 | 3.3 | 3.1 | 2.4 |
| % triples | 44.4% | 29.7% | 38.4% | 39.8% | 50.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +8%, vs defensa media +6%, vs defensa débil -19%; rebotes: vs defensa fuerte +2%, vs defensa media -13%, vs defensa débil +7%; asistencias: vs defensa fuerte -0%, vs defensa media -7%, vs defensa débil +7%; triples: vs defensa fuerte -8%, vs defensa media +10%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 46% | 37% | 35% | 32% |
| triple de esquina | 24% | 42% | 38% | 38% |
| pintura | 15% | 46% | 45% | 44% |
| bajo el aro | 9% | 71% | 67% | 65% |
| media distancia | 7% | 40% | 41% | 39% |

## Memphis Grizzlies @ Portland Trail Blazers

Diferencia esperada: Portland Trail Blazers por 4.5.

Parte de lesiones: Jerami Grant (Out); Jrue Holiday (Out); Scotty Pippen Jr. (Out); Vit Krejci (Out); Shaedon Sharpe (Out); Cameron Boozer (Out); Richie Saunders (Out); GG Jackson (Out); Yang Hansen (Out); Damian Lillard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| POR | Deni Avdija | 24.8 | 25.3 | +0% | 8.3 | +0.9" |
| POR | Toumani Camara | 15.4 | 12.0 | -0% | 5.6 | -0.1" |
| POR | Donovan Clingan | 14.8 | 12.2 | +0% | 13.6 | +2.3" |
| POR | Sidy Cissoko | 12.1 | 8.4 | +2% | 3.7 | +3.0" |
| MEM | Cedric Coward | 16.8 | 18.4 | -3% | 7.7 | -2.4" |
| POR | Scoot Henderson | 16.0 | 15.1 | +2% | 3.3 | -0.0" |
| MEM | Ty Jerome | 21.0 | 18.8 | +0% | 3.3 | +0.9" |
| MEM | Cam Spencer | 14.1 | 14.9 | +0% | 3.3 | -1.1" |
| MEM | Kris Murray | 6.9 | 6.0 | -4% | 4.2 | +0.6" |
| MEM | Jaylen Wells | 10.8 | 10.8 | -3% | 3.4 | -0.4" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Cedric Coward: más de 0.5 robos** | **71%** | 74% | 66% | 1.5 ± 1.3 | 7/10 | 16/22 | 3, 3, 0 | 1.45 (69%) |
| **Ty Jerome: más de 0.5 robos** | **68%** | 69% | 65% | 1.4 ± 1.3 | 6/10 | 11/18 | 2, 1 | 1.46 (69%) |
| **Sidy Cissoko: más de 0.5 robos** | **66%** | 70% | 61% | 1.2 ± 1.1 | 8/10 | 13/22 | 1, 1, 2, 2, 0 | 1.56 (64%) |
| **Zach Edey: menos de 1.5 tapones** | **65%** | 66% | 64% | 1.2 ± 1.2 | 8/10 | 10/17 | 0, 0 | 1.46 (69%) |
| **Deni Avdija: más de 0.5 robos** | **64%** | 64% | 63% | 1.1 ± 1.1 | 6/10 | 13/20 | 0, 3 | 1.51 (66%) |
| **Cedric Coward: menos de 2.5 triples** | **64%** | 64% | 62% | 2.1 ± 1.5 | 6/10 | 13/22 | 3, 1, 0 | 1.51 (66%) |
| **Ja Morant: más de 0.5 robos** | **62%** | 58% | 65% | 0.9 ± 1.0 | 6/10 | 3/7 | 0 | 1.42 (70%) |
| **Sidy Cissoko: más de 13.5 pts+reb+ast** | **62%** | 68% | 52% | 18.2 ± 6.0 | 4/10 | 8/22 | 12, 7, 21, 12, 10 | 1.81 (55%) |

### Fichas de los jugadores destacados

#### Cedric Coward (aleros/ala-pívots) vs Portland Trail Blazers

- Minutos esperados: **29.6** (± 3.0); 84 partidos en la base.
- Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -1%, asistencias +0%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Cedric Coward: más de 0.5 robos** (71%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra aleros/ala-pívots en robos: +23% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.5 robos?** (línea 0.5; 29.6 minutos esperados)

En corto:

- La pasó en 16 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 26+ minutos (hoy se esperan 30): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 26+ minutos: 8 de 12, con 1.0 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +23% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.5 balones por partido con él en pista y robó el 13%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.8 por partido)
- El rival no tiene a Jrue Holiday (1.5 robos por partido), Damian Lillard (0.6 robos por partido)
- Minutos: 30 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 29.6 esperados (titular, ±3.0).
- ✅ Forma: 0.6 en sus últimos 5, 1.4 esta temporada (22 partidos), 0.6 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +23% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +23%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 3, 3, 0 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +6%, triples -1%, asistencias +0%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.5** (por componentes 1.4 · por tasa por minuto y defensa rival 1.5): roba el 13.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.2 | 29.1 | 29.0 | 25.8 | 25.7 |
| Robos | 0.6 | 1.2 | 1.4 | 0.6 | 2.0 |
| % de las pérdidas del rival que roba | 6.7% | 12.6% | 15.9% | 8.8% | 23.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -11%, vs defensa media +10%, vs defensa débil +7%; rebotes: vs defensa fuerte -8%, vs defensa media +8%, vs defensa débil +2%; asistencias: vs defensa fuerte -3%, vs defensa media -13%, vs defensa débil +12%; triples: vs defensa fuerte -12%, vs defensa media +13%, vs defensa débil +1%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 38% | 35% | 35% |
| pintura | 26% | 47% | 45% | 45% |
| bajo el aro | 23% | 68% | 67% | 64% |
| triple de esquina | 9% | 33% | 38% | 37% |
| media distancia | 6% | 37% | 41% | 42% |

#### Ty Jerome (bases/escoltas) vs Portland Trail Blazers

- Minutos esperados: **27.6** (± 3.0); 33 partidos en la base.
- Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias +2%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ty Jerome: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra bases/escoltas en robos: +20% respecto a la media; ajuste por su historial contra defensas similares: +5%.

**¿Por qué 1.4 robos?** (línea 0.5; 27.6 minutos esperados)

En corto:

- La pasó en 11 de 18 esta temporada (falló con 0, 0, 0, 0)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 7 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 24+ minutos: 8 de 10, con 1.5 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +20% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.1 balones por partido con él en pista y robó el 16%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.8 por partido)
- El rival no tiene a Jrue Holiday (1.5 robos por partido), Damian Lillard (0.6 robos por partido)
- Minutos: 28 esperados (titular, ±3)

Razonamiento (4 factores a favor, 0 en contra):

- ✅ Minutos: 27.6 esperados (titular, ±3.0).
- ✅ Forma: 1.6 en sus últimos 5, 1.1 esta temporada (18 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 14.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +20% de robos por minuto a bases/escoltas (defensa débil); ajuste aplicado +20%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples +2%, asistencias +2%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.4** (por componentes 1.4 · por tasa por minuto y defensa rival 1.4): roba el 14.8% de las pérdidas del rival en pista × 16.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.8 | 28.3 | 29.3 | 22.7 | 22.0 |
| Robos | 1.6 | 1.3 | 1.1 | 1.1 | 1.5 |
| % de las pérdidas del rival que roba | 20.5% | 16.0% | 14.2% | 17.4% | 25.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -5%, vs defensa media -13%, vs defensa débil +12%; rebotes: vs defensa fuerte -2%, vs defensa media -9%, vs defensa débil +21%; asistencias: vs defensa fuerte -16%, vs defensa media +10%, vs defensa débil +7%; triples: vs defensa fuerte +3%, vs defensa media +7%, vs defensa débil -9%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 40% | 35% | 35% | 35% |
| pintura | 34% | 53% | 45% | 45% |
| media distancia | 15% | 42% | 41% | 42% |
| bajo el aro | 9% | 69% | 67% | 64% |
| triple de esquina | 2% | 41% | 38% | 37% |

#### Sidy Cissoko (bases/escoltas) vs Memphis Grizzlies

- Minutos esperados: **32.7** (± 3.8); 101 partidos en la base.
- sin Jrue Holiday (29 partidos): 23.6 min vs 18.6 con él; pts +13%/min, reb -21%/min
- sin Damian Lillard, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -6%, asistencias -1%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Sidy Cissoko: más de 0.5 robos** (66%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra bases/escoltas en robos: +3% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.2 robos?** (línea 0.5; 32.7 minutos esperados)

En corto:

- La pasó en 13 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 29+ minutos (hoy se esperan 33): 6 de 7 en sus últimos 15
- Hoy juega más que de costumbre (33 min frente a 29): con 29+ minutos, esta temporada y la pasada, la pasó 11 de 15 (73%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 8 de 20 (últimos 40 partidos)
- El rival es #13 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.6 balones por partido con él en pista y robó el 13%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- Minutos: 33 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 32.7 esperados (titular, ±3.8).
- ✅ Forma: 1.0 en sus últimos 5, 0.7 esta temporada (22 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.0% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +3% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 1, 2, 2, 0 (4 de 5 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Jrue Holiday (29 partidos): 23.6 min vs 18.6 con él; pts +13%/min, reb -21%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +2%, triples -6%, asistencias -1%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.2** (por componentes 1.2 · por tasa por minuto y defensa rival 1.2): roba el 11.0% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 28.7 | 25.7 | 18.5 | 24.6 |
| Robos | 1.0 | 1.1 | 0.7 | 0.7 | 1.2 |
| % de las pérdidas del rival que roba | 12.2% | 12.8% | 10.1% | 11.3% | 13.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +10%, vs defensa media -3%, vs defensa débil -9%; rebotes: vs defensa fuerte -19%, vs defensa media -3%, vs defensa débil +22%; asistencias: vs defensa fuerte +13%, vs defensa media -18%, vs defensa débil -2%; triples: vs defensa fuerte -0%, vs defensa media -19%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 33% | 29% | 35% | 33% |
| triple de esquina | 30% | 36% | 38% | 39% |
| bajo el aro | 25% | 70% | 67% | 69% |
| pintura | 10% | 35% | 45% | 45% |
| media distancia | 2% | 40% | 41% | 42% |

#### Zach Edey (pívots) vs Portland Trail Blazers

- Minutos esperados: **18.3** (± 5.4); 28 partidos en la base.
- Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Cameron Boozer, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -14%, asistencias +1%)
- Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Zach Edey: menos de 1.5 tapones** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra pívots en tapones: +18% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.2 tapones?** (línea 1.5; 18.3 minutos esperados)

En corto:

- La pasó en 10 de 17 esta temporada (falló con 2, 2, 2, 2)
- Con 14+ minutos (hoy se esperan 18): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 5 de 8 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 14+ minutos: 6 de 12, con 1.5 de media (últimos 60 partidos)
- El rival es #3 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; +18% frente a la media)
- Oportunidades de tapón (últimos 10): 20.5 tiros de 2 del rival por partido con él en pista; taponó el 3.9%
- El rival es #26 de 30 en tiros de 2 por partido (#1 = el que más; 46.4)
- El 45% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #21 de 30
- El rival no tiene a Jrue Holiday (0.3 tapones por partido), Damian Lillard (0.2 tapones por partido)
- Minutos: 18 esperados (titular, ±5)

Razonamiento (4 factores a favor, 2 en contra):

- ✅ Minutos: 18.3 esperados (titular, ±5.4).
- ✅ Forma: 1.0 en sus últimos 5, 1.1 esta temporada (17 partidos), 1.9 la temporada pasada (línea 1.5).
- ➖ Cómo produce tapones: tapona el 5.4% de los tiros de 2 del rival en pista × 47.1 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede +18% de tapones por minuto a pívots (defensa débil); ajuste aplicado +18%.
- ❌ Altura: mide 7'3", 2.8 pulgadas más que los pívots del rival (+2.1% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ Jerami Grant ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Cameron Boozer, la estrella de su equipo (5 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -14%, asistencias +1%).
- ⚠️ Cameron Boozer ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Tapones **1.2** (por componentes 1.0 · por tasa por minuto y defensa rival 1.3): tapona el 5.4% de los tiros de 2 del rival en pista × 47.1 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 17.8 | 19.4 | 19.9 | 25.8 | 20.5 |
| Tapones | 1.0 | 0.8 | 1.1 | 1.9 | 0.0 |
| % de los tiros de 2 del rival que tapona | 6.8% | 3.9% | 5.2% | 7.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -22%, vs defensa media +0%, vs defensa débil +10%; rebotes: vs defensa fuerte -6%, vs defensa media +9%, vs defensa débil -3%; asistencias: vs defensa fuerte -53%, vs defensa media +45%, vs defensa débil +9%; triples: vs defensa fuerte +115%, vs defensa media -100%, vs defensa débil +41%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 53% | 72% | 67% | 64% |
| pintura | 42% | 48% | 45% | 45% |
| triple frontal | 3% | 36% | 35% | 35% |
| media distancia | 1% | 39% | 41% | 42% |
| triple de esquina | 0% | 38% | 38% | 37% |

#### Deni Avdija (aleros/ala-pívots) vs Memphis Grizzlies

- Minutos esperados: **34.8** (± 7.0); 94 partidos en la base.
- sin Jrue Holiday (28 partidos): 35.9 min vs 32.1 con él; ast +18%/min
- sin Damian Lillard, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -7%, asistencias +5%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Deni Avdija: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Memphis Grizzlies contra aleros/ala-pívots en robos: +1% respecto a la media; ajuste por su historial contra defensas similares: -3%.

**¿Por qué 1.1 robos?** (línea 0.5; 34.8 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 31+ minutos (hoy se esperan 35): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 10 de 19 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 31+ minutos: 5 de 12, con 0.6 de media (últimos 60 partidos)
- El rival es #17 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +1% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.3 balones por partido con él en pista y robó el 12%
- El rival es #8 de 30 en balones que pierde (#1 = el que más; 14.7 por partido)
- Minutos: 35 esperados (titular, ±7)

Razonamiento (1 factores a favor, 1 en contra):

- ❌ Minutos: 34.8 esperados (titular, ±7.0).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 10.4% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.
- ➖ Defensa: el rival concede +1% de robos por minuto a aleros/ala-pívots (defensa media); ajuste aplicado +1%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 0, 3 (1 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ sin Jrue Holiday (28 partidos): 35.9 min vs 32.1 con él; ast +18%/min.
- ⚠️ sin Damian Lillard, la estrella de su equipo (4 partidos suyos sin él): más tiros y balón para él por minuto (puntos +4%, triples -7%, asistencias +5%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: minutos inestables.
- Robos **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): roba el 10.4% de las pérdidas del rival en pista × 15.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.2 | 32.2 | 32.2 | 32.8 | 31.5 |
| Robos | 1.0 | 1.1 | 1.0 | 0.7 | 1.5 |
| % de las pérdidas del rival que roba | 11.1% | 11.8% | 11.2% | 7.6% | 16.7% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +4%, vs defensa débil -0%; rebotes: vs defensa fuerte -12%, vs defensa media +5%, vs defensa débil +17%; asistencias: vs defensa fuerte -12%, vs defensa media +2%, vs defensa débil +6%; triples: vs defensa fuerte -6%, vs defensa media +13%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 65% | 67% | 69% |
| triple frontal | 32% | 34% | 35% | 33% |
| pintura | 25% | 44% | 45% | 45% |
| media distancia | 4% | 43% | 41% | 42% |
| triple de esquina | 4% | 38% | 38% | 39% |
