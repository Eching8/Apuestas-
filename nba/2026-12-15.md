# Props NBA 2026-12-15

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 43 de 21
- ✅ Props de línea principal: muestra: 897 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.9% vs prometido 68.5%
- ✅ Picks seguros: muestra: 868 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.7% vs prometido 86.5%
- ⬜ Props con cuota: beneficio positivo: -21.66 u en 897
- ✅ Combinadas: muestra: 335 de 30
- ✅ Combinadas: ganan lo prometido: ganadas 36.4% vs prometido 34.4%

### Acumulado de las combinadas de prueba

| Tipo | Jugadas | Ganadas | % ganadas | Prob. prometida | Beneficio (1 u, con cuota) |
|---|---|---|---|---|---|
| Combinada segura A (alternas) | 20 | 12 | 60% | 63% | - |
| Bet builder | 135 | 57 | 42% | 40% | - |
| Segura cuota 10+ | 8 | 0 | 0% | 13% | -8.00 u en 8 |
| Segura cuota 15+ | 3 | 0 | 0% | 8% | -3.00 u en 3 |
| Segura cuota 2+ | 33 | 19 | 58% | 48% | +6.48 u en 33 |
| Segura cuota 3+ | 27 | 12 | 44% | 34% | +9.61 u en 27 |
| Segura cuota 5+ | 22 | 3 | 14% | 22% | -7.36 u en 22 |
| Doble de bet builders | 31 | 6 | 19% | 20% | - |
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

**San Antonio Spurs @ Cleveland Cavaliers** — acertar las 4: **36%**, cuota justa 2.82

- Victor Wembanyama 29+ puntos (74%; esperado 37.2; últ. 10: 9/10)
- Peyton Watson 1+ triples (73%; esperado 1.4; últ. 10: 8/10)
- James Harden 2+ triples (75%; esperado 2.8; últ. 10: 9/10)
- Stephon Castle 1+ triples (86%; esperado 2.3; últ. 10: 10/10)

## Combinada segura del día

**Opción A, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| Denver Nuggets @ Portland Trail Blazers | **Cameron Johnson: más de 0.5 robos**<br>el rival concede +25% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +25% | **68%** | 1.54 | 7/10 | 16/20 |
| San Antonio Spurs @ Cleveland Cavaliers | **Jarrett Allen: más de 0.5 tapones**<br>el rival concede -6% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -6% | **64%** | 1.58 | 7/10 | 17/22 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|
| 2 | **44%** | 2.44 |

**Cameron Johnson: más de 0.5 robos** (68%):

- La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 17 de 22, con 1.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +25% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 16%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.9 por partido)
- Minutos: 26 esperados (titular, ±6)

**Jarrett Allen: más de 0.5 tapones** (64%):

- La pasó en 17 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 12 de 16, con 1.1 de media (últimos 60 partidos)
- El rival es #20 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de tapón (últimos 10): 29.6 tiros de 2 del rival por partido con él en pista; taponó el 3.7%
- El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
- El rival no tiene a De'Aaron Fox (0.3 tapones por partido)
- Minutos: 29 esperados (titular, ±4)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Denver Nuggets @ Portland Trail Blazers | **Cameron Johnson: más de 0.5 robos** | **68%** | 73% | 60% | 1.3 ± 1.2 | 7/10 | 16/20 | 2, 0, 2, 2, 0 | 1.54 (65%) |
| San Antonio Spurs @ Cleveland Cavaliers | **Jarrett Allen: más de 0.5 tapones** | **64%** | 67% | 60% | 1.1 ± 1.1 | 7/10 | 17/22 | 0 | 1.58 (63%) |
| Denver Nuggets @ Portland Trail Blazers | **Deni Avdija: más de 0.5 robos** | **64%** | 66% | 61% | 1.0 ± 1.0 | 7/10 | 16/23 | 0, 1, 0, 0, 0 | 1.56 (64%) |
| San Antonio Spurs @ Cleveland Cavaliers | **Stephon Castle: más de 1.5 triples** | **64%** | 67% | 59% | 2.3 ± 1.6 | 9/10 | 19/26 | 0 | 1.61 (62%) |
| San Antonio Spurs @ Cleveland Cavaliers | **Devin Vassell: menos de 3.5 asistencias** | **62%** | 65% | 59% | 3.0 ± 2.0 | 8/10 | 18/25 | 0, 3 | 1.59 (63%) |
| Denver Nuggets @ Portland Trail Blazers | **Ja Morant: menos de 3.5 rebotes** | **62%** | 66% | 58% | 3.0 ± 1.8 | 8/10 | 8/10 | - | 1.61 (62%) |
| San Antonio Spurs @ Cleveland Cavaliers | **Evan Mobley: más de 0.5 tapones** | **62%** | 64% | 60% | 1.1 ± 1.1 | 7/10 | 9/14 | 3, 2 | 1.59 (63%) |

## Combinadas con cuota objetivo

La combinación de jugadores constantes (mismos filtros que la opción B, partidos distintos) con más probabilidad de acertar todas cuya cuota llega al objetivo. Se registran como picks de prueba y se liquidan solas: `nba rendimiento` dice cuándo el sistema está listo para dinero real. Una cuota alta nunca es segura: cuota 15 justa acierta 1 de cada 15. Lo que la data puede hacer es acercarse o superar esa probabilidad. Se eligen solo por probabilidad de acertar (nunca por valor): como mucho 5 patas, sin "menos" de anotación dudosos.

**Segura, cuota 2+ (2 patas):** cuota 2.44, probabilidad de acertar todas **44%** (1 de cada 2)

- Cameron Johnson: más de 0.5 robos (68%, cuota 1.54) — Denver Nuggets @ Portland Trail Blazers — 5 factores a favor, 0 en contra
  - La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
  - Con 22+ minutos (hoy se esperan 26): 11 de 13 en sus últimos 15
  - Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 12 (últimos 40 partidos)
  - Contra defensas débiles como la de hoy y con 22+ minutos: 17 de 22, con 1.3 de media (últimos 60 partidos)
  - El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +25% frente a la media)
  - Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 16%
  - El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.9 por partido)
  - Minutos: 26 esperados (titular, ±6)
- Jarrett Allen: más de 0.5 tapones (64%, cuota 1.58) — San Antonio Spurs @ Cleveland Cavaliers — 3 factores a favor, 3 en contra
  - La pasó en 17 de 22 esta temporada (falló con 0, 0, 0, 0)
  - Con 25+ minutos (hoy se esperan 29): 9 de 11 en sus últimos 15
  - Contra las ~10 mejores defensas en tapones a pívots: 11 de 15 (últimos 40 partidos)
  - Contra defensas fuertes como la de hoy y con 25+ minutos: 12 de 16, con 1.1 de media (últimos 60 partidos)
  - El rival es #20 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -6% frente a la media)
  - Oportunidades de tapón (últimos 10): 29.6 tiros de 2 del rival por partido con él en pista; taponó el 3.7%
  - El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
  - El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
  - El rival no tiene a De'Aaron Fox (0.3 tapones por partido)
  - Minutos: 29 esperados (titular, ±4)

## Picks seguros de titulares estables

Líneas bajas (alternativas) de titulares con 30+ minutos: mejor un "15+ puntos" casi seguro de una estrella que la línea normal de un suplente. En el backtest, elegidas al 85 % acertaron el 89-96 %. **Cuota mínima** = la que hace falta para que valga la pena (1 / probabilidad); búscala en las líneas alternativas de tu casa.

| Partido | Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|---|
| San Antonio Spurs @ Cleveland Cavaliers | Victor Wembanyama | **más de 44.5 pts+reb+ast** | **76%** | 1.31 | 56.4 | 9/10 |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| Denver Nuggets @ Portland Trail Blazers | **Cameron Johnson: más de 0.5 robos** | **68%** | 73% | 60% | 1.3 ± 1.2 | 7/10 | 16/20 | 2, 0, 2, 2, 0 | 1.54 (65%) |
| San Antonio Spurs @ Cleveland Cavaliers | **Dylan Harper: menos de 1.5 triples** | **68%** | 69% | 66% | 1.1 ± 1.1 | 6/10 | 14/21 | 1, 0 | 1.42 (70%) |
| San Antonio Spurs @ Cleveland Cavaliers | **Stephon Castle: más de 0.5 robos** | **68%** | 70% | 64% | 1.5 ± 1.4 | 5/10 | 14/26 | 1 | 1.48 (67%) |
| Denver Nuggets @ Portland Trail Blazers | **Scoot Henderson: menos de 2.5 triples** ⚠️ suplente | **65%** | 67% | 62% | 1.9 ± 1.5 | 6/10 | 19/25 | 2, 4, 1, 3 | 1.51 (66%) |

**Si haces combinada:** cada selección que añades multiplica el riesgo. Probabilidad de acertar todas con las más probables de partidos distintos:

- 2 selecciones: **46%**

Dentro de un mismo partido (bet builder) las selecciones no son independientes y el cálculo es aún menos fiable. Con 12 selecciones al 65 % la probabilidad de acertar todas es menor del 1 %.

### En qué se basan las 10 más probables

#### Cameron Johnson: más de 0.5 robos (68%) — Denver Nuggets @ Portland Trail Blazers

**¿Por qué 1.3 robos?** (línea 0.5; 25.8 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 17 de 22, con 1.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +25% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 16%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.9 por partido)
- Minutos: 26 esperados (titular, ±6)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 25.8 esperados (titular, ±5.9).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.8% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +25% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +25%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 2, 2, 0 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.3** (por componentes 1.0 · por tasa por minuto y defensa rival 1.4): roba el 13.8% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 28.3 | 28.3 | 30.4 | 31.4 |
| Robos | 1.4 | 1.4 | 1.2 | 0.8 | 1.2 |
| % de las pérdidas del rival que roba | 17.5% | 15.9% | 14.5% | 10.5% | 12.8% |

#### Dylan Harper: menos de 1.5 triples (68%) — San Antonio Spurs @ Cleveland Cavaliers

**¿Por qué 1.1 triples?** (línea 1.5; 28.8 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 2, 3, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 7 de 12, con 1.2 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 35% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): penetración 42% (73% de acierto), creado 26% (35% de acierto), recibe y tira 17% (35% de acierto); en penetración el rival es #16 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.3 triples intentados esperados al 35%
- Minutos: 29 esperados (titular, ±10)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 28.8 esperados (titular, ±9.6).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.5 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.
- ❌ Defensa: el rival concede +4% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin De'Aaron Fox (11 partidos): 27.0 min vs 24.7 con él; reb +12%/min, ast +15%/min.
- ⚠️ sin Keldon Johnson: muestra insuficiente (1 partidos sin él).

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Triples **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): 3.3 triples intentados (su ritmo 4.5 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 28.7 | 30.2 | 23.7 | 20.0 |
| Triples anotados | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| Triples intentados | 3.8 | 3.7 | 3.5 | 2.7 | 3.5 |
| % triples | 26.3% | 27.0% | 30.1% | 35.0% | 14.3% |

#### Stephon Castle: más de 0.5 robos (68%) — San Antonio Spurs @ Cleveland Cavaliers

**¿Por qué 1.5 robos?** (línea 0.5; 39.1 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 35+ minutos (hoy se esperan 39): 3 de 5 en sus últimos 15
- Hoy juega más que de costumbre (39 min frente a 34): con 35+ minutos, esta temporada y la pasada, la pasó 12 de 16 (75%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 19 (últimos 40 partidos)
- El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.7 balones por partido con él en pista y robó el 8%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 39 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 39.1 esperados (titular, ±3.1).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.4% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -4% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -4%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin De'Aaron Fox (16 partidos): 34.8 min vs 30.3 con él; reb -7%/min.
- ⚠️ sin Keldon Johnson: muestra insuficiente (2 partidos sin él).

- Robos **1.5** (por componentes 1.5 · por tasa por minuto y defensa rival 1.5): roba el 11.4% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.6 | 34.5 | 31.4 | 30.8 | 34.0 |
| Robos | 1.2 | 0.8 | 1.0 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 12.8% | 8.2% | 11.3% | 12.8% | 9.1% |

#### Scoot Henderson: menos de 2.5 triples (65%) — Denver Nuggets @ Portland Trail Blazers

**¿Por qué 1.9 triples?** (línea 2.5; 27.7 minutos esperados)

En corto:

- La pasó en 19 de 25 esta temporada (falló con 5, 3, 4, 3)
- Con 24+ minutos (hoy se esperan 28): 3 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 4 de 6, con 1.8 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -0% frente a la media)
- Su zona principal es triple frontal (37% de sus tiros, 33% de acierto); el rival es #14 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): creado 35% (33% de acierto), penetración 34% (50% de acierto), recibe y tira 27% (38% de acierto); en creado el rival es #27 de 30 en lo que deja (#1 = el que más; 0.90 puntos por tiro frente a 0.94 de media)
- Oportunidades: 6.3 triples intentados esperados al 33%
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 28 esperados (suplente, ±5)

Razonamiento (0 factores a favor, 1 en contra):

- ❌ Minutos: 27.7 esperados (suplente, ±4.9).
- ➖ Forma: 2.6 en sus últimos 5, 1.5 esta temporada (25 partidos), 2.0 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 6.3 triples intentados (su ritmo 7.5 por 36'; el rival concede +2% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede -0% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 4, 1, 3 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +6%, asistencias +9%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Damian Lillard: más tiros para él.
- Triples **1.9** (por componentes 2.1 · por tasa por minuto y defensa rival 1.9): 6.3 triples intentados (su ritmo 7.5 por 36'; el rival concede +2% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.2 | 27.8 | 25.0 | 25.2 | 27.5 |
| Triples anotados | 2.6 | 2.1 | 1.5 | 2.0 | 2.5 |
| Triples intentados | 6.4 | 6.4 | 5.2 | 5.4 | 6.5 |
| % triples | 40.6% | 32.8% | 29.2% | 36.8% | 38.5% |


## San Antonio Spurs @ Cleveland Cavaliers

Diferencia esperada: San Antonio Spurs por 4.5.

Parte de lesiones: Luke Kornet (Out); De'Aaron Fox (Out); Keldon Johnson (Out); Dylan Harper (Day-To-Day); Jayden Quaintance (Out); Nae'Qwan Tomlin (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| SA | Victor Wembanyama | 37.2 | 37.6 | +2% | 14.8 | +8.0" |
| SA | Stephon Castle | 21.4 | 20.3 | -1% | 6.1 | +1.6" |
| SA | Devin Vassell | 14.7 | 12.9 | +0% | 4.5 | +0.6" |
| CLE | Donovan Mitchell | 24.7 | 27.7 | -3% | 4.7 | -2.4" |
| CLE | James Harden | 18.5 | 21.0 | -3% | 4.8 | +0.6" |
| SA | Julian Champagnie | 11.4 | 10.0 | +3% | 5.2 | -1.0" |
| CLE | Evan Mobley | 15.0 | 15.0 | -3% | 7.5 | -1.1" |
| SA | Dylan Harper | 17.4 | 19.1 | -1% | 5.1 | +0.6" |
| CLE | Jarrett Allen | 12.6 | 12.8 | -3% | 8.2 | -3.1" |
| CLE | Peyton Watson | 11.6 | 11.8 | -4% | 4.6 | +3.6" |

Picks seguros de titulares estables:

| Jugador | Pick seguro | Prob. | Cuota mínima | Esperado | Últ. 10 |
|---|---|---|---|---|---|
| Victor Wembanyama | **más de 44.5 pts+reb+ast** | **76%** | 1.31 | 56.4 | 9/10 |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Dylan Harper: menos de 1.5 triples** | **68%** | 69% | 66% | 1.1 ± 1.1 | 6/10 | 14/21 | 1, 0 | 1.42 (70%) |
| **Stephon Castle: más de 0.5 robos** | **68%** | 70% | 64% | 1.5 ± 1.4 | 5/10 | 14/26 | 1 | 1.48 (67%) |
| **Jarrett Allen: más de 0.5 tapones** | **64%** | 67% | 60% | 1.1 ± 1.1 | 7/10 | 17/22 | 0 | 1.58 (63%) |
| **Stephon Castle: más de 1.5 triples** | **64%** | 67% | 59% | 2.3 ± 1.6 | 9/10 | 19/26 | 0 | 1.61 (62%) |
| **Jaylon Tyson: más de 1.5 asistencias** | **63%** | 66% | 58% | 2.4 ± 1.6 | 6/10 | 10/15 | 2, 2 | 1.03 (97%) |
| **Jaylon Tyson: más de 9.5 pts+reb** | **63%** | 68% | 55% | 13.9 ± 6.1 | 5/10 | 7/15 | 14, 30 | 1.10 (90%) |
| **Devin Vassell: menos de 3.5 asistencias** | **62%** | 65% | 59% | 3.0 ± 2.0 | 8/10 | 18/25 | 0, 3 | 1.59 (63%) |
| **Evan Mobley: más de 0.5 tapones** | **62%** | 64% | 60% | 1.1 ± 1.1 | 7/10 | 9/14 | 3, 2 | 1.59 (63%) |

### Fichas de los jugadores destacados

#### Dylan Harper (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **28.8** (± 9.6); 114 partidos en la base.
- en el parte de lesiones: day-to-day
- sin De'Aaron Fox (11 partidos): 27.0 min vs 24.7 con él; reb +12%/min, ast +15%/min
- sin Keldon Johnson: muestra insuficiente (1 partidos sin él)
- Su prop más probable hoy: **Dylan Harper: menos de 1.5 triples** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en triples: +4% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 1.1 triples?** (línea 1.5; 28.8 minutos esperados)

En corto:

- La pasó en 14 de 21 esta temporada (falló con 2, 3, 2, 2)
- Con 25+ minutos (hoy se esperan 29): 9 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 11 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 25+ minutos: 7 de 12, con 1.2 de media (últimos 60 partidos)
- El rival es #9 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; +4% frente a la media)
- Su zona principal es triple frontal (20% de sus tiros, 35% de acierto); el rival es #5 de 30 en acierto que deja ahí (36%, liga 35%)
- Cómo tira (últimos 15): penetración 42% (73% de acierto), creado 26% (35% de acierto), recibe y tira 17% (35% de acierto); en penetración el rival es #16 de 30 en lo que deja (#1 = el que más; 1.07 puntos por tiro frente a 1.08 de media)
- Oportunidades: 3.3 triples intentados esperados al 35%
- Minutos: 29 esperados (titular, ±10)

Razonamiento (2 factores a favor, 2 en contra):

- ❌ Minutos: 28.8 esperados (titular, ±9.6).
- ✅ Forma: 1.0 en sus últimos 5, 1.0 esta temporada (21 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 3.3 triples intentados (su ritmo 4.5 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.
- ❌ Defensa: el rival concede +4% de triples por minuto a bases/escoltas (defensa débil); ajuste aplicado +4%; en su zona principal (triple) el rival concede 36% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin De'Aaron Fox (11 partidos): 27.0 min vs 24.7 con él; reb +12%/min, ast +15%/min.
- ⚠️ sin Keldon Johnson: muestra insuficiente (1 partidos sin él).

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Triples **1.1** (por componentes 1.2 · por tasa por minuto y defensa rival 1.0): 3.3 triples intentados (su ritmo 4.5 por 36'; el rival concede +1% de triples en su reparto) × 35% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.6 | 28.7 | 30.2 | 23.7 | 20.0 |
| Triples anotados | 1.0 | 1.0 | 1.0 | 1.0 | 0.5 |
| Triples intentados | 3.8 | 3.7 | 3.5 | 2.7 | 3.5 |
| % triples | 26.3% | 27.0% | 30.1% | 35.0% | 14.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -6%, vs defensa media -0%, vs defensa débil +9%; rebotes: vs defensa fuerte -5%, vs defensa media +8%, vs defensa débil -5%; asistencias: vs defensa fuerte -16%, vs defensa media +12%, vs defensa débil +21%; triples: vs defensa fuerte +1%, vs defensa media -4%, vs defensa débil +3%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 69% | 67% | 65% |
| pintura | 20% | 45% | 45% | 44% |
| triple frontal | 20% | 35% | 35% | 36% |
| media distancia | 11% | 38% | 41% | 42% |
| triple de esquina | 7% | 31% | 38% | 40% |

#### Stephon Castle (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **39.1** (± 3.1); 118 partidos en la base.
- sin De'Aaron Fox (16 partidos): 34.8 min vs 30.3 con él; reb -7%/min
- sin Keldon Johnson: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Stephon Castle: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 3.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en robos: -4% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.5 robos?** (línea 0.5; 39.1 minutos esperados)

En corto:

- La pasó en 14 de 26 esta temporada (falló con 0, 0, 0, 0)
- Con 35+ minutos (hoy se esperan 39): 3 de 5 en sus últimos 15
- Hoy juega más que de costumbre (39 min frente a 34): con 35+ minutos, esta temporada y la pasada, la pasó 12 de 16 (75%)
- Contra las ~10 mejores defensas en robos a bases/escoltas: 13 de 19 (últimos 40 partidos)
- El rival es #19 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -4% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.7 balones por partido con él en pista y robó el 8%
- El rival es #20 de 30 en balones que pierde (#1 = el que más; 13.7 por partido)
- Minutos: 39 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 39.1 esperados (titular, ±3.1).
- ✅ Forma: 1.2 en sus últimos 5, 1.0 esta temporada (26 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.4% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -4% de robos por minuto a bases/escoltas (defensa media); ajuste aplicado -4%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1 (1 de 1 a favor).
- ➖ Últimos 10: la habría pasado 5 de 10.
- ⚠️ sin De'Aaron Fox (16 partidos): 34.8 min vs 30.3 con él; reb -7%/min.
- ⚠️ sin Keldon Johnson: muestra insuficiente (2 partidos sin él).

- Robos **1.5** (por componentes 1.5 · por tasa por minuto y defensa rival 1.5): roba el 11.4% de las pérdidas del rival en pista × 12.4 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.6 | 34.5 | 31.4 | 30.8 | 34.0 |
| Robos | 1.2 | 0.8 | 1.0 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 12.8% | 8.2% | 11.3% | 12.8% | 9.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +12%, vs defensa débil +2%; rebotes: vs defensa fuerte -6%, vs defensa media -2%, vs defensa débil +15%; asistencias: vs defensa fuerte -12%, vs defensa media +15%, vs defensa débil +8%; triples: vs defensa fuerte -9%, vs defensa media +6%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 30% | 64% | 67% | 65% |
| triple frontal | 28% | 36% | 35% | 36% |
| pintura | 26% | 39% | 45% | 44% |
| triple de esquina | 9% | 36% | 38% | 40% |
| media distancia | 8% | 40% | 41% | 42% |

#### Jarrett Allen (pívots) vs San Antonio Spurs

- Minutos esperados: **28.6** (± 3.9); 93 partidos en la base.
- Su prop más probable hoy: **Jarrett Allen: más de 0.5 tapones** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra pívots en tapones: -6% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.1 tapones?** (línea 0.5; 28.6 minutos esperados)

En corto:

- La pasó en 17 de 22 esta temporada (falló con 0, 0, 0, 0)
- Con 25+ minutos (hoy se esperan 29): 9 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en tapones a pívots: 11 de 15 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 25+ minutos: 12 de 16, con 1.1 de media (últimos 60 partidos)
- El rival es #20 de 30 en tapones que concede a pívots por minuto (#1 = el que más concede; -6% frente a la media)
- Oportunidades de tapón (últimos 10): 29.6 tiros de 2 del rival por partido con él en pista; taponó el 3.7%
- El rival es #15 de 30 en tiros de 2 por partido (#1 = el que más; 51.6)
- El 44% de los tiros del rival son cerca del aro (penetración, corte, poste, palmeo): #22 de 30
- El rival no tiene a De'Aaron Fox (0.3 tapones por partido)
- Minutos: 29 esperados (titular, ±4)

Razonamiento (3 factores a favor, 3 en contra):

- ✅ Minutos: 28.6 esperados (titular, ±3.9).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (22 partidos), 1.1 la temporada pasada (línea 0.5).
- ➖ Cómo produce tapones: tapona el 4.1% de los tiros de 2 del rival en pista × 51.4 tiros de 2 esperados del rival.
- ❌ Defensa: el rival concede -6% de tapones por minuto a pívots (defensa fuerte); ajuste aplicado -6%.
- ❌ Altura: mide 6'9", 3.1 pulgadas menos que los pívots del rival (-2.3% en esta estadística).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0 (0 de 1 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Tapones **1.1** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): tapona el 4.1% de los tiros de 2 del rival en pista × 51.4 tiros de 2 esperados del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.8 | 29.9 | 27.9 | 27.4 | 28.0 |
| Tapones | 1.4 | 1.1 | 1.2 | 1.1 | 0.0 |
| % de los tiros de 2 del rival que tapona | 5.1% | 3.7% | 4.2% | 3.5% | 0.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -14%, vs defensa media +19%, vs defensa débil +12%; rebotes: vs defensa fuerte -9%, vs defensa media +4%, vs defensa débil +9%; asistencias: vs defensa fuerte -17%, vs defensa media +4%, vs defensa débil +27%; triples: vs defensa fuerte +36%, vs defensa media -20%, vs defensa débil -22%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 59% | 74% | 67% | 63% |
| pintura | 33% | 47% | 45% | 42% |
| media distancia | 6% | 44% | 41% | 41% |
| triple frontal | 2% | 38% | 35% | 35% |
| triple de esquina | 1% | 34% | 38% | 35% |

#### Jaylon Tyson (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **26.9** (± 4.6); 95 partidos en la base.
- Su prop más probable hoy: **Jaylon Tyson: más de 1.5 asistencias** (63%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de San Antonio Spurs contra bases/escoltas en asistencias: -6% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 2.4 asistencias?** (línea 1.5; 26.9 minutos esperados)

En corto:

- La pasó en 10 de 15 esta temporada (falló con 0, 0, 1, 1)
- Con 23+ minutos (hoy se esperan 27): 7 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 10 de 22 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 23+ minutos: 8 de 12, con 2.8 de media (últimos 60 partidos)
- El rival es #26 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -6% frente a la media)
- Asistencias esperadas: 2.0 por partido si sus compañeros metieran lo normal (tiene 2.0; con él en pista metieron el 101% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.3%
- Oportunidades: asiste el 12% de las canastas de sus compañeros con él en pista
- El rival no tiene a De'Aaron Fox (5.7 asistencias por partido)
- Minutos: 27 esperados (titular, ±5)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 26.9 esperados (titular, ±4.6).
- ✅ Forma: 2.0 en sus últimos 5, 2.3 esta temporada (15 partidos), 2.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 12.5% de las canastas de sus compañeros en pista × 18.8 canastas de compañeros esperadas (su equipo 40.6 por 48' contra esta defensa).
- ❌ Defensa: el rival concede -6% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -6%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 2 (2 de 2 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ✅ Bajas del rival: sin De'Aaron Fox (titular); +1.5% en esta estadística.

- Asistencias **2.4** (por componentes 2.3 · por tasa por minuto y defensa rival 2.4): asiste el 12.5% de las canastas de sus compañeros en pista × 18.8 canastas de compañeros esperadas (su equipo 40.6 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 27.4 | 26.5 | 24.6 | 24.5 | 27.5 |
| Asistencias | 2.0 | 2.0 | 2.3 | 2.1 | 2.0 |
| % de las canastas de compañeros que asiste | 9.4% | 9.7% | 11.8% | 10.9% | 9.1% |
| Pérdidas por jugada | 21.3% | 18.6% | 16.8% | 12.1% | 11.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -3%, vs defensa media +4%, vs defensa débil -0%; rebotes: vs defensa fuerte +4%, vs defensa media -0%, vs defensa débil -4%; asistencias: vs defensa fuerte +0%, vs defensa media -4%, vs defensa débil +3%; triples: vs defensa fuerte -1%, vs defensa media +6%, vs defensa débil -11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 30% | 37% | 35% | 35% |
| bajo el aro | 29% | 59% | 67% | 63% |
| triple de esquina | 19% | 40% | 38% | 35% |
| pintura | 17% | 42% | 45% | 42% |
| media distancia | 5% | 45% | 41% | 41% |

#### Devin Vassell (bases/escoltas) vs Cleveland Cavaliers

- Minutos esperados: **37.5** (± 3.6); 116 partidos en la base.
- sin De'Aaron Fox (16 partidos): 35.4 min vs 31.0 con él; ast -18%/min
- sin Keldon Johnson: muestra insuficiente (2 partidos sin él)
- Su prop más probable hoy: **Devin Vassell: menos de 3.5 asistencias** (62%). Con 80% de probabilidad: más de 0.5 / menos de 5.5.
- Defensa de Cleveland Cavaliers contra bases/escoltas en asistencias: +3% respecto a la media; ajuste por su historial contra defensas similares: -1%.

**¿Por qué 3.0 asistencias?** (línea 3.5; 37.5 minutos esperados)

En corto:

- La pasó en 18 de 25 esta temporada (falló con 5, 9, 4, 4)
- Con 34+ minutos (hoy se esperan 38): 4 de 7 en sus últimos 15
- Hoy juega más que de costumbre (38 min frente a 34): con 34+ minutos, esta temporada y la pasada, la pasó 23 de 32 (72%)
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 19 de 24 (últimos 40 partidos)
- El rival es #11 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Asistencias esperadas: 3.2 por partido si sus compañeros metieran lo normal (tiene 3.2; con él en pista metieron el 101% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -0.3%
- Oportunidades: asiste el 13% de las canastas de sus compañeros con él en pista
- Minutos: 38 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 37.5 esperados (titular, ±3.6).
- ✅ Forma: 2.8 en sus últimos 5, 3.0 esta temporada (25 partidos), 2.6 la temporada pasada (línea 3.5).
- ➖ Cómo produce asistencias: asiste el 13.0% de las canastas de sus compañeros en pista × 27.9 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).
- ❌ Defensa: el rival concede +3% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 3 (2 de 2 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin De'Aaron Fox (16 partidos): 35.4 min vs 31.0 con él; ast -18%/min.
- ⚠️ sin Keldon Johnson: muestra insuficiente (2 partidos sin él).

- Asistencias **3.0** (por componentes 2.9 · por tasa por minuto y defensa rival 3.0): asiste el 13.0% de las canastas de sus compañeros en pista × 27.9 canastas de compañeros esperadas (su equipo 42.3 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 33.8 | 33.5 | 31.5 | 31.6 | 30.0 |
| Asistencias | 2.8 | 3.2 | 3.0 | 2.5 | 1.5 |
| % de las canastas de compañeros que asiste | 11.9% | 13.1% | 12.7% | 10.4% | 7.6% |
| Pérdidas por jugada | 10.3% | 7.4% | 7.5% | 7.0% | 9.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +0%, vs defensa media -7%, vs defensa débil +7%; rebotes: vs defensa fuerte +2%, vs defensa media -6%, vs defensa débil +6%; asistencias: vs defensa fuerte -11%, vs defensa media +1%, vs defensa débil +17%; triples: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +14%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 38% | 38% | 35% | 36% |
| media distancia | 19% | 43% | 41% | 42% |
| triple de esquina | 18% | 36% | 38% | 40% |
| bajo el aro | 13% | 65% | 67% | 65% |
| pintura | 12% | 44% | 45% | 44% |

## Denver Nuggets @ Portland Trail Blazers

Diferencia esperada: Denver Nuggets por 1.5.

Parte de lesiones: Jrue Holiday (Out); Toumani Camara (Day-To-Day); Vit Krejci (Out); Spencer Jones (Out); Shaedon Sharpe (Out); Damian Lillard (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| DEN | Jamal Murray | 23.8 | 25.6 | -0% | 4.0 | -0.0" |
| POR | Toumani Camara | 16.4 | 13.1 | +4% | 5.0 | -1.5" |
| DEN | Nikola Jokic | 23.1 | 23.5 | +4% | 10.5 | -1.0" |
| POR | Deni Avdija | 25.5 | 23.9 | +4% | 7.5 | -0.5" |
| DEN | Christian Braun | 12.4 | 14.4 | -1% | 4.2 | +2.0" |
| POR | Ja Morant | 19.5 | 17.1 | -0% | 3.0 | -2.4" |
| POR | Donovan Clingan | 12.9 | 12.1 | -0% | 12.0 | +3.0" |
| POR | Scoot Henderson | 14.6 | 14.8 | -1% | 3.0 | -1.4" |
| DEN | Aaron Gordon | 10.2 | 9.0 | -3% | 4.7 | +0.5" |
| DEN | Cameron Johnson | 10.8 | 13.4 | -3% | 3.3 | +0.5" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Cameron Johnson: más de 0.5 robos** | **68%** | 73% | 60% | 1.3 ± 1.2 | 7/10 | 16/20 | 2, 0, 2, 2, 0 | 1.54 (65%) |
| **Scoot Henderson: menos de 2.5 triples** ⚠️ suplente | **65%** | 67% | 62% | 1.9 ± 1.5 | 6/10 | 19/25 | 2, 4, 1, 3 | 1.51 (66%) |
| **Ja Morant: más de 0.5 robos** | **65%** | 63% | 67% | 1.0 ± 1.0 | 6/10 | 6/10 | - | 1.43 (70%) |
| **Deni Avdija: más de 0.5 robos** | **64%** | 66% | 61% | 1.0 ± 1.0 | 7/10 | 16/23 | 0, 1, 0, 0, 0 | 1.56 (64%) |
| **Sidy Cissoko: más de 1.5 asistencias** | **63%** | 66% | 60% | 2.5 ± 1.6 | 6/10 | 14/25 | 0, 0, 1, 1 | 1.56 (64%) |
| **Toumani Camara: más de 0.5 robos** | **63%** | 61% | 66% | 1.0 ± 1.1 | 5/10 | 14/25 | 0, 1, 0, 1, 2 | 1.43 (70%) |
| **Ja Morant: menos de 3.5 rebotes** | **62%** | 66% | 58% | 3.0 ± 1.8 | 8/10 | 8/10 | - | 1.61 (62%) |
| **Aaron Gordon: más de 0.5 triples** | **62%** | 60% | 64% | 1.0 ± 1.0 | 6/10 | 15/22 | 1, 4, 2, 0 | 1.44 (69%) |

### Fichas de los jugadores destacados

#### Cameron Johnson (aleros/ala-pívots) vs Portland Trail Blazers

- Minutos esperados: **25.8** (± 5.9); 79 partidos en la base.
- Su prop más probable hoy: **Cameron Johnson: más de 0.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Portland Trail Blazers contra aleros/ala-pívots en robos: +25% respecto a la media; ajuste por su historial contra defensas similares: +6%.

**¿Por qué 1.3 robos?** (línea 0.5; 25.8 minutos esperados)

En corto:

- La pasó en 16 de 20 esta temporada (falló con 0, 0, 0, 0)
- Con 22+ minutos (hoy se esperan 26): 11 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 6 de 12 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 22+ minutos: 17 de 22, con 1.3 de media (últimos 60 partidos)
- El rival es #1 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; +25% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 8.8 balones por partido con él en pista y robó el 16%
- El rival es #1 de 30 en balones que pierde (#1 = el que más; 15.9 por partido)
- Minutos: 26 esperados (titular, ±6)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 25.8 esperados (titular, ±5.9).
- ✅ Forma: 1.4 en sus últimos 5, 1.2 esta temporada (20 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 13.8% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede +25% de robos por minuto a aleros/ala-pívots (defensa débil); ajuste aplicado +25%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 0, 2, 2, 0 (3 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Robos **1.3** (por componentes 1.0 · por tasa por minuto y defensa rival 1.4): roba el 13.8% de las pérdidas del rival en pista × 13.9 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.8 | 28.3 | 28.3 | 30.4 | 31.4 |
| Robos | 1.4 | 1.4 | 1.2 | 0.8 | 1.2 |
| % de las pérdidas del rival que roba | 17.5% | 15.9% | 14.5% | 10.5% | 12.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media +2%, vs defensa débil +1%; rebotes: vs defensa fuerte +6%, vs defensa media -3%, vs defensa débil -5%; asistencias: vs defensa fuerte +3%, vs defensa media -16%, vs defensa débil +15%; triples: vs defensa fuerte -7%, vs defensa media +16%, vs defensa débil -19%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 35% | 37% | 35% | 35% |
| bajo el aro | 23% | 71% | 67% | 64% |
| triple de esquina | 20% | 40% | 38% | 38% |
| pintura | 13% | 42% | 45% | 45% |
| media distancia | 8% | 40% | 41% | 42% |

#### Scoot Henderson (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **27.7** (± 4.9); 61 partidos en la base.
- Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +6%, asistencias +9%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Scoot Henderson: menos de 2.5 triples** (65%). Con 80% de probabilidad: más de 0.5 / menos de 3.5.
- Defensa de Denver Nuggets contra bases/escoltas en triples: -0% respecto a la media; ajuste por su historial contra defensas similares: -5%.

**¿Por qué 1.9 triples?** (línea 2.5; 27.7 minutos esperados)

En corto:

- La pasó en 19 de 25 esta temporada (falló con 5, 3, 4, 3)
- Con 24+ minutos (hoy se esperan 28): 3 de 8 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 10 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 24+ minutos: 4 de 6, con 1.8 de media (últimos 60 partidos)
- El rival es #12 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -0% frente a la media)
- Su zona principal es triple frontal (37% de sus tiros, 33% de acierto); el rival es #14 de 30 en acierto que deja ahí (35%, liga 35%)
- Cómo tira (últimos 15): creado 35% (33% de acierto), penetración 34% (50% de acierto), recibe y tira 27% (38% de acierto); en creado el rival es #27 de 30 en lo que deja (#1 = el que más; 0.90 puntos por tiro frente a 0.94 de media)
- Oportunidades: 6.3 triples intentados esperados al 33%
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 28 esperados (suplente, ±5)

Razonamiento (0 factores a favor, 1 en contra):

- ❌ Minutos: 27.7 esperados (suplente, ±4.9).
- ➖ Forma: 2.6 en sus últimos 5, 1.5 esta temporada (25 partidos), 2.0 la temporada pasada (línea 2.5).
- ➖ Cómo produce triples: 6.3 triples intentados (su ritmo 7.5 por 36'; el rival concede +2% de triples en su reparto) × 33% esperado.
- ➖ Defensa: el rival concede -0% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -0%; en su zona principal (triple) el rival concede 35% (liga 35%).
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Contra este rival: 2, 4, 1, 3 (2 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +7%, triples +6%, asistencias +9%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- ⚠️ Alertas: suplente, sin Damian Lillard: más tiros para él.
- Triples **1.9** (por componentes 2.1 · por tasa por minuto y defensa rival 1.9): 6.3 triples intentados (su ritmo 7.5 por 36'; el rival concede +2% de triples en su reparto) × 33% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 28.2 | 27.8 | 25.0 | 25.2 | 27.5 |
| Triples anotados | 2.6 | 2.1 | 1.5 | 2.0 | 2.5 |
| Triples intentados | 6.4 | 6.4 | 5.2 | 5.4 | 6.5 |
| % triples | 40.6% | 32.8% | 29.2% | 36.8% | 38.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media -3%, vs defensa débil +9%; rebotes: vs defensa fuerte -15%, vs defensa media +6%, vs defensa débil +5%; asistencias: vs defensa fuerte -32%, vs defensa media +23%, vs defensa débil +12%; triples: vs defensa fuerte -4%, vs defensa media -21%, vs defensa débil +21%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 37% | 33% | 35% | 35% |
| bajo el aro | 21% | 63% | 67% | 70% |
| pintura | 19% | 39% | 45% | 46% |
| triple de esquina | 13% | 33% | 38% | 37% |
| media distancia | 10% | 42% | 41% | 40% |

#### Ja Morant (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **31.4** (± 5.0); 30 partidos en la base.
- Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +1%, asistencias +8%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Ja Morant: más de 0.5 robos** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Denver Nuggets contra bases/escoltas en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: +3%.

**¿Por qué 1.0 robos?** (línea 0.5; 31.4 minutos esperados)

En corto:

- La pasó en 6 de 10 esta temporada (falló con 0, 0, 0, 0)
- Con 27+ minutos (hoy se esperan 31): 8 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 5 de 8 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 3 de 5, con 1.0 de media (últimos 60 partidos)
- El rival es #24 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 6.9 balones por partido con él en pista y robó el 13%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 31 esperados (titular, ±5)

Razonamiento (2 factores a favor, 1 en contra):

- ✅ Minutos: 31.4 esperados (titular, ±5.0).
- ✅ Forma: 0.8 en sus últimos 5, 0.9 esta temporada (10 partidos), 1.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 12.3% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -7% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Damian Lillard, la estrella de su equipo (6 partidos suyos sin él): más tiros y balón para él por minuto (puntos +5%, triples +1%, asistencias +8%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 12.3% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 29.1 | 29.1 | 28.4 | - |
| Robos | 0.8 | 0.9 | 0.9 | 1.0 | - |
| % de las pérdidas del rival que roba | 11.1% | 13.0% | 13.0% | 11.2% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -21%, vs defensa media +4%, vs defensa débil +12%; rebotes: vs defensa fuerte -19%, vs defensa media +9%, vs defensa débil +16%; asistencias: vs defensa fuerte +11%, vs defensa media -17%, vs defensa débil +4%; triples: vs defensa fuerte -17%, vs defensa media -25%, vs defensa débil +40%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 37% | 49% | 45% | 46% |
| triple frontal | 26% | 31% | 35% | 35% |
| bajo el aro | 24% | 58% | 67% | 70% |
| media distancia | 10% | 36% | 41% | 40% |
| triple de esquina | 3% | 36% | 38% | 37% |

#### Deni Avdija (aleros/ala-pívots) vs Denver Nuggets

- Minutos esperados: **33.5** (± 5.6); 97 partidos en la base.
- Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -2%, asistencias +3%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Deni Avdija: más de 0.5 robos** (64%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Denver Nuggets contra aleros/ala-pívots en robos: -7% respecto a la media; ajuste por su historial contra defensas similares: +2%.

**¿Por qué 1.0 robos?** (línea 0.5; 33.5 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 0, 0, 0, 0)
- Con 30+ minutos (hoy se esperan 34): 10 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 13 de 23, con 0.9 de media (últimos 60 partidos)
- El rival es #25 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -7% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 9.0 balones por partido con él en pista y robó el 13%
- El rival es #28 de 30 en balones que pierde (#1 = el que más; 12.3 por partido)
- Minutos: 34 esperados (titular, ±6)

Razonamiento (3 factores a favor, 2 en contra):

- ✅ Minutos: 33.5 esperados (titular, ±5.6).
- ✅ Forma: 1.4 en sus últimos 5, 1.1 esta temporada (23 partidos), 0.8 la temporada pasada (línea 0.5).
- ➖ Cómo produce robos: roba el 11.8% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.
- ❌ Defensa: el rival concede -7% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -7%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 1, 0, 0, 0 (1 de 5 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.
- ⚠️ Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +3%, triples -2%, asistencias +3%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Robos **1.0** (por componentes 1.0 · por tasa por minuto y defensa rival 1.0): roba el 11.8% de las pérdidas del rival en pista × 12.5 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 35.0 | 32.9 | 32.7 | 32.8 | 34.2 |
| Robos | 1.4 | 1.2 | 1.1 | 0.7 | 0.2 |
| % de las pérdidas del rival que roba | 15.6% | 13.3% | 12.6% | 7.6% | 2.4% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media +2%, vs defensa débil -2%; rebotes: vs defensa fuerte -12%, vs defensa media +6%, vs defensa débil +14%; asistencias: vs defensa fuerte -10%, vs defensa media +2%, vs defensa débil +6%; triples: vs defensa fuerte -6%, vs defensa media +12%, vs defensa débil -8%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 35% | 64% | 67% | 70% |
| triple frontal | 32% | 35% | 35% | 35% |
| pintura | 24% | 43% | 45% | 46% |
| media distancia | 4% | 45% | 41% | 40% |
| triple de esquina | 4% | 37% | 38% | 37% |

#### Sidy Cissoko (bases/escoltas) vs Denver Nuggets

- Minutos esperados: **27.3** (± 3.8); 104 partidos en la base.
- Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -6%, asistencias +3%)
- Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos
- Su prop más probable hoy: **Sidy Cissoko: más de 1.5 asistencias** (63%). Con 80% de probabilidad: más de 0.5 / menos de 4.5.
- Defensa de Denver Nuggets contra bases/escoltas en asistencias: +3% respecto a la media; ajuste por su historial contra defensas similares: +1%.

**¿Por qué 2.5 asistencias?** (línea 1.5; 27.3 minutos esperados)

En corto:

- La pasó en 14 de 25 esta temporada (falló con 1, 0, 0, 1)
- Con 23+ minutos (hoy se esperan 27): 7 de 13 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 5 de 15 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 23+ minutos: 5 de 6, con 2.5 de media (últimos 60 partidos)
- El rival es #12 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; +3% frente a la media)
- Asistencias esperadas: 2.2 por partido si sus compañeros metieran lo normal (tiene 1.9; con él en pista metieron el 88% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado +7.1%
- Oportunidades: asiste el 11% de las canastas de sus compañeros con él en pista
- Su equipo no tiene a Damian Lillard: más tiros y balón para él
- Minutos: 27 esperados (titular, ±4)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 27.3 esperados (titular, ±3.8).
- ✅ Forma: 2.8 en sus últimos 5, 2.0 esta temporada (25 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce asistencias: asiste el 11.0% de las canastas de sus compañeros en pista × 20.3 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).
- ✅ Defensa: el rival concede +3% de asistencias por minuto a bases/escoltas (defensa media); ajuste aplicado +3%.
- ➖ Ritmo del partido: +1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 0, 0, 1, 1 (0 de 4 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ Jrue Holiday ya no jugó en sus últimos partidos: la baja ya está en sus minutos.
- ⚠️ sin Damian Lillard, la estrella de su equipo (7 partidos suyos sin él): más tiros y balón para él por minuto (puntos +1%, triples -6%, asistencias +3%).
- ⚠️ Damian Lillard ya no jugó en sus últimos partidos: la baja ya está en sus minutos.

- Asistencias **2.5** (por componentes 2.3 · por tasa por minuto y defensa rival 2.4): asiste el 11.0% de las canastas de sus compañeros en pista × 20.3 canastas de compañeros esperadas (su equipo 41.2 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 26.0 | 27.3 | 25.7 | 18.5 | 16.2 |
| Asistencias | 2.8 | 1.9 | 2.0 | 1.4 | 0.5 |
| % de las canastas de compañeros que asiste | 14.2% | 9.3% | 10.1% | 9.5% | 3.9% |
| Pérdidas por jugada | 12.3% | 10.0% | 9.8% | 15.6% | 11.8% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte +15%, vs defensa media -14%, vs defensa débil -7%; rebotes: vs defensa fuerte -20%, vs defensa media +0%, vs defensa débil +18%; asistencias: vs defensa fuerte +9%, vs defensa media -9%, vs defensa débil -3%; triples: vs defensa fuerte -6%, vs defensa media -9%, vs defensa débil +11%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 31% | 29% | 35% | 35% |
| triple de esquina | 31% | 35% | 38% | 37% |
| bajo el aro | 26% | 69% | 67% | 70% |
| pintura | 10% | 33% | 45% | 46% |
| media distancia | 2% | 40% | 41% | 40% |
