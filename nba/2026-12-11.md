# Props NBA 2026-12-11

> **Aviso:** las apuestas implican riesgo de perder dinero. Estas probabilidades son estimaciones estadísticas, no garantías: ningún modelo acierta siempre y las combinadas multiplican el riesgo. Apuesta solo lo que puedas permitirte perder. Si el juego deja de ser un entretenimiento, busca ayuda.

**Modelo** = minutos, tasa por minuto, bajas, defensa rival por posición, zonas de tiro y tipo de defensa, mezclado con el acierto real del jugador sobre esa línea. **Casa** = probabilidad implícita en las cuotas sin el margen. **Prob. final** = mezcla de ambas. Si modelo y casa discrepan mucho, la casa suele saber algo (rol, rotación, una baja): revísalo antes de apostar.

Cada media se construye desde las estadísticas que la producen (tiros × acierto por zona, % de los rebotes disponibles que captura, % de las canastas de sus compañeros que asiste...) y se muestra con esas estadísticas en sus últimos 5 y 10 partidos, la temporada y contra este rival. Todo queda guardado en la tabla `nba_analisis` de la base.

## Estado de calibración

**En calibración: todos los picks son de prueba.**  6 de 8 criterios cumplidos:

- ✅ Días con picks liquidados: 40 de 21
- ✅ Props de línea principal: muestra: 856 de 150
- ⬜ Props de línea principal: aciertan lo prometido: acierto 64.5% vs prometido 68.4%
- ✅ Picks seguros: muestra: 863 de 150
- ✅ Picks seguros: aciertan lo prometido: acierto 87.7% vs prometido 86.5%
- ⬜ Props con cuota: beneficio positivo: -19.59 u en 856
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

## Combinada segura del día

**Opción A, líneas principales con cuota real:**

Se elige por **probabilidad**, no por valor: la más probable de cada partido entre jugadores constantes (titulares con minutos estables, sin cambio de rol, traspaso ni lesión, que la habrían pasado en 7+ de sus últimos 10 y en el 60 %+ de esta temporada) y con cuota real de la casa. Si tu casa no ofrece esa línea, usa la siguiente de la lista "Las más seguras con cuota".

| Partido | Selección | Prob. | Cuota | Últ. 10 | Temporada |
|---|---|---|---|---|---|
| San Antonio Spurs @ Boston Celtics | **Derrick White: menos de 1.5 robos**<br>el rival concede -11% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11% | **72%** | 1.42 | 8/10 | 16/23 |

| Selecciones | Probabilidad de acertar todas | Cuota |
|---|---|---|

**Derrick White: menos de 1.5 robos** (72%):

- La pasó en 16 de 23 esta temporada (falló con 2, 2, 2, 2)
- Con 27+ minutos (hoy se esperan 31): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 21 de 24, con 0.8 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 10%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- Minutos: 31 esperados (titular, ±3)

### Las más seguras con cuota

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| San Antonio Spurs @ Boston Celtics | **Derrick White: menos de 1.5 robos** | **72%** | 76% | 66% | 0.9 ± 1.0 | 8/10 | 16/23 | 1, 0, 2 | 1.42 (70%) |
| San Antonio Spurs @ Boston Celtics | **Jordan Walsh: menos de 3.5 rebotes** | **65%** | 69% | 59% | 2.7 ± 1.9 | 7/10 | 16/22 | 0, 3 | 1.58 (63%) |

## Las más probables del día

| Partido | Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|---|
| San Antonio Spurs @ Boston Celtics | **Derrick White: menos de 1.5 robos** | **72%** | 76% | 66% | 0.9 ± 1.0 | 8/10 | 16/23 | 1, 0, 2 | 1.42 (70%) |
| San Antonio Spurs @ Boston Celtics | **Neemias Queta: menos de 0.5 triples** | **71%** | 73% | 68% | 0.3 ± 0.5 | 7/10 | 16/23 | 0, 0, 0 | 1.24 (81%) |
| San Antonio Spurs @ Boston Celtics | **Victor Wembanyama: menos de 1.5 robos** | **68%** | 70% | 65% | 1.1 ± 1.0 | 6/10 | 15/23 | 2, 1, 0 | 1.43 (70%) |
| San Antonio Spurs @ Boston Celtics | **Dylan Harper: menos de 4.5 asistencias** | **67%** | 74% | 58% | 3.1 ± 2.3 | 8/10 | 13/20 | 6, 5, 1 | 1.62 (62%) |
| San Antonio Spurs @ Boston Celtics | **De'Aaron Fox: menos de 1.5 triples** | **65%** | 67% | 63% | 1.2 ± 1.1 | 8/10 | 15/22 | 0, 2, 1 | 1.49 (67%) |

### En qué se basan las 10 más probables

#### Derrick White: menos de 1.5 robos (72%) — San Antonio Spurs @ Boston Celtics

**¿Por qué 0.9 robos?** (línea 1.5; 30.8 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 2, 2, 2, 2)
- Con 27+ minutos (hoy se esperan 31): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 21 de 24, con 0.8 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 10%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 30.8 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (23 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.3% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -11% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): roba el 12.3% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 30.9 | 30.0 | 34.2 | 36.3 |
| Robos | 1.2 | 1.0 | 1.2 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 15.0% | 9.9% | 12.2% | 13.2% | 12.5% |

#### Neemias Queta: menos de 0.5 triples (71%) — San Antonio Spurs @ Boston Celtics

**¿Por qué 0.3 triples?** (línea 0.5; 24.5 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 1, 1, 1, 1)
- Con 20+ minutos (hoy se esperan 24): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 9 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 14 de 15, con 0.1 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 48% de acierto); el rival es #30 de 30 en acierto que deja ahí (35%, liga 38%)
- Cómo tira (últimos 15): corte 33% (71% de acierto), penetración 21% (64% de acierto), palmeo 16% (71% de acierto); en corte el rival es #20 de 30 en lo que deja (#1 = el que más; 1.51 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.6 triples intentados esperados al 40%
- Minutos: 24 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 24.5 esperados (titular, ±4.2).
- ✅ Forma: 0.4 en sus últimos 5, 0.3 esta temporada (23 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.6 triples intentados (su ritmo 0.8 por 36'; el rival concede -5% de triples en su reparto) × 40% esperado.
- ❌ Defensa: el rival concede +10% de triples por minuto a pívots (defensa débil); ajuste aplicado +2%; en su zona principal (esquina3) el rival concede 35% (liga 38%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.3): 0.6 triples intentados (su ritmo 0.8 por 36'; el rival concede -5% de triples en su reparto) × 40% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 25.7 | 23.6 | 25.0 | 21.3 |
| Triples anotados | 0.4 | 0.3 | 0.3 | 0.0 | 0.0 |
| Triples intentados | 0.4 | 0.5 | 0.4 | 0.1 | 0.0 |
| % triples | 100.0% | 60.0% | 70.0% | 12.5% | - |

#### Victor Wembanyama: menos de 1.5 robos (68%) — San Antonio Spurs @ Boston Celtics

**¿Por qué 1.1 robos?** (línea 1.5; 34.4 minutos esperados)

En corto:

- La pasó en 15 de 23 esta temporada (falló con 2, 2, 4, 4)
- Con 30+ minutos (hoy se esperan 34): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 13 de 21, con 1.3 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -25% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 17%
- El rival es #27 de 30 en balones que pierde (#1 = el que más; 12.4 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 34.4 esperados (titular, ±3.0).
- ❌ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (23 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.9% de las pérdidas del rival en pista × 11.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -25% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -25%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Keldon Johnson: muestra insuficiente (0 partidos sin él).

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 13.9% de las pérdidas del rival en pista × 11.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 34.1 | 31.4 | 29.9 | 31.3 |
| Robos | 1.8 | 1.7 | 1.3 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 17.6% | 17.0% | 14.3% | 12.3% | 15.0% |

#### Dylan Harper: menos de 4.5 asistencias (67%) — San Antonio Spurs @ Boston Celtics

**¿Por qué 3.1 asistencias?** (línea 4.5; 25.7 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 6, 10, 8, 6)
- Con 22+ minutos (hoy se esperan 26): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 23 de 28 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 24 de 32, con 3.4 de media (últimos 60 partidos)
- El rival es #22 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 4.1; con él en pista metieron el 107% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.7%
- Oportunidades: asiste el 19% de las canastas de sus compañeros con él en pista
- Minutos: 26 esperados (titular, ±10)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.7 esperados (titular, ±10.3).
- ✅ Forma: 3.4 en sus últimos 5, 4.2 esta temporada (20 partidos), 3.6 la temporada pasada (línea 4.5).
- ➖ Cómo produce asistencias: asiste el 18.9% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 38.4 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -5% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 6, 5, 1 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Keldon Johnson: muestra insuficiente (0 partidos sin él).

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Asistencias **3.1** (por componentes 2.8 · por tasa por minuto y defensa rival 3.3): asiste el 18.9% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 38.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 28.1 | 30.1 | 23.7 | 25.0 |
| Asistencias | 3.4 | 4.1 | 4.2 | 3.5 | 4.0 |
| % de las canastas de compañeros que asiste | 20.0% | 20.4% | 19.5% | 19.3% | 20.8% |
| Pérdidas por jugada | 12.7% | 9.3% | 9.3% | 11.9% | 12.1% |

#### De'Aaron Fox: menos de 1.5 triples (65%) — San Antonio Spurs @ Boston Celtics

**¿Por qué 1.2 triples?** (línea 1.5; 31.3 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 2, 2, 2, 2)
- Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 7 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 8 de 18, con 1.6 de media (últimos 60 partidos)
- El rival es #18 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 31% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 35% (62% de acierto), creado 32% (33% de acierto), recibe y tira 25% (21% de acierto); en penetración el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.3 triples intentados esperados al 31%
- Minutos: 31 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±3.7).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (22 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.3 triples intentados (su ritmo 4.7 por 36'; el rival concede +9% de triples en su reparto) × 31% esperado.
- ✅ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Keldon Johnson: muestra insuficiente (0 partidos sin él).

- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 4.3 triples intentados (su ritmo 4.7 por 36'; el rival concede +9% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 29.8 | 29.8 | 30.8 | 32.3 |
| Triples anotados | 1.2 | 0.6 | 0.9 | 1.7 | 1.0 |
| Triples intentados | 4.2 | 3.5 | 3.3 | 5.2 | 3.7 |
| % triples | 28.6% | 17.1% | 26.4% | 32.4% | 27.3% |


## San Antonio Spurs @ Boston Celtics

Diferencia esperada: San Antonio Spurs por 1.5.

Parte de lesiones: Luke Kornet (Out); Keldon Johnson (Out); Dylan Harper (Day-To-Day); Victor Wembanyama (Day-To-Day); Tobias Harris (Out).

Ventajas del partido (los dos lados): puntos esperados frente a su media de los últimos 10, ajuste por la defensa rival y diferencia de estatura con los rivales de su posición.

| Equipo | Jugador | Puntos esperados | Su media (últ. 10) | Defensa rival en puntos | Rebotes esperados | Altura vs rival |
|---|---|---|---|---|---|---|
| BOS | Jayson Tatum | 24.0 | 25.8 | -4% | 7.9 | -1.1" |
| SA | Victor Wembanyama | 30.6 | 35.1 | -4% | 12.7 | +7.8" |
| SA | Stephon Castle | 17.6 | 20.2 | -5% | 5.8 | +1.8" |
| SA | Devin Vassell | 12.2 | 12.9 | -5% | 4.0 | +0.8" |
| BOS | Paul George | 17.4 | 15.2 | -4% | 5.2 | -1.1" |
| SA | De'Aaron Fox | 13.2 | 11.0 | -5% | 4.1 | -1.2" |
| BOS | Derrick White | 13.0 | 12.6 | -3% | 3.6 | -0.3" |
| BOS | Payton Pritchard | 14.4 | 13.8 | -3% | 3.2 | -2.3" |
| SA | Julian Champagnie | 10.9 | 12.2 | -4% | 5.2 | -1.2" |
| BOS | Neemias Queta | 10.1 | 12.4 | -3% | 7.6 | -0.2" |

Las 8 más probables (máximo 2 por jugador: las de un mismo jugador suelen ganar o perder juntas).

| Prop | Prob. final | Modelo | Casa | Esperado | Últ. 10 | Temporada | vs este rival | Cuota (implícita) |
|---|---|---|---|---|---|---|---|---|
| **Derrick White: menos de 1.5 robos** | **72%** | 76% | 66% | 0.9 ± 1.0 | 8/10 | 16/23 | 1, 0, 2 | 1.42 (70%) |
| **Neemias Queta: menos de 0.5 triples** | **71%** | 73% | 68% | 0.3 ± 0.5 | 7/10 | 16/23 | 0, 0, 0 | 1.24 (81%) |
| **Victor Wembanyama: menos de 1.5 robos** | **68%** | 70% | 65% | 1.1 ± 1.0 | 6/10 | 15/23 | 2, 1, 0 | 1.43 (70%) |
| **Dylan Harper: menos de 4.5 asistencias** | **67%** | 74% | 58% | 3.1 ± 2.3 | 8/10 | 13/20 | 6, 5, 1 | 1.62 (62%) |
| **De'Aaron Fox: menos de 1.5 triples** | **65%** | 67% | 63% | 1.2 ± 1.1 | 8/10 | 15/22 | 0, 2, 1 | 1.49 (67%) |
| **Jordan Walsh: menos de 3.5 rebotes** | **65%** | 69% | 59% | 2.7 ± 1.9 | 7/10 | 16/22 | 0, 3 | 1.58 (63%) |
| **Victor Wembanyama: menos de 3.5 asistencias** | **64%** | 68% | 58% | 2.8 ± 1.7 | 7/10 | 16/23 | 3, 3, 1 | 1.60 (63%) |
| **Dylan Harper: menos de 9.5 reb+ast** | **63%** | 69% | 54% | 7.3 ± 4.2 | 7/10 | 11/20 | 11, 9, 5 | 1.71 (58%) |

### Fichas de los jugadores destacados

#### Derrick White (bases/escoltas) vs San Antonio Spurs

- Minutos esperados: **30.8** (± 3.0); 107 partidos en la base.
- Su prop más probable hoy: **Derrick White: menos de 1.5 robos** (72%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de San Antonio Spurs contra bases/escoltas en robos: -11% respecto a la media; ajuste por su historial contra defensas similares: -7%.

**¿Por qué 0.9 robos?** (línea 1.5; 30.8 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 2, 2, 2, 2)
- Con 27+ minutos (hoy se esperan 31): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en robos a bases/escoltas: 15 de 17 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 27+ minutos: 21 de 24, con 0.8 de media (últimos 60 partidos)
- El rival es #26 de 30 en robos que concede a bases/escoltas por minuto (#1 = el que más concede; -11% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.1 balones por partido con él en pista y robó el 10%
- El rival es #26 de 30 en balones que pierde (#1 = el que más; 12.6 por partido)
- Minutos: 31 esperados (titular, ±3)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 30.8 esperados (titular, ±3.0).
- ✅ Forma: 1.2 en sus últimos 5, 1.2 esta temporada (23 partidos), 1.0 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 12.3% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -11% de robos por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -11%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 1, 0, 2 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.

- Robos **0.9** (por componentes 0.9 · por tasa por minuto y defensa rival 0.9): roba el 12.3% de las pérdidas del rival en pista × 11.7 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 29.8 | 30.9 | 30.0 | 34.2 | 36.3 |
| Robos | 1.2 | 1.0 | 1.2 | 1.1 | 1.0 |
| % de las pérdidas del rival que roba | 15.0% | 9.9% | 12.2% | 13.2% | 12.5% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -1%, vs defensa media -4%, vs defensa débil +4%; rebotes: vs defensa fuerte -6%, vs defensa media -8%, vs defensa débil +9%; asistencias: vs defensa fuerte -11%, vs defensa media -12%, vs defensa débil +25%; triples: vs defensa fuerte -1%, vs defensa media -1%, vs defensa débil +5%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| triple frontal | 48% | 32% | 35% | 35% |
| pintura | 24% | 44% | 45% | 42% |
| media distancia | 10% | 42% | 41% | 41% |
| bajo el aro | 10% | 69% | 67% | 62% |
| triple de esquina | 8% | 39% | 38% | 35% |

#### Neemias Queta (pívots) vs San Antonio Spurs

- Minutos esperados: **24.5** (± 4.2); 106 partidos en la base.
- Su prop más probable hoy: **Neemias Queta: menos de 0.5 triples** (71%). Con 80% de probabilidad: más de - / menos de 1.5.
- Defensa de San Antonio Spurs contra pívots en triples: +2% respecto a la media; ajuste por su historial contra defensas similares: -11%.

**¿Por qué 0.3 triples?** (línea 0.5; 24.5 minutos esperados)

En corto:

- La pasó en 16 de 23 esta temporada (falló con 1, 1, 1, 1)
- Con 20+ minutos (hoy se esperan 24): 9 de 12 en sus últimos 15
- Contra las ~10 mejores defensas en triples a pívots: 9 de 14 (últimos 40 partidos)
- Contra defensas débiles como la de hoy y con 20+ minutos: 14 de 15, con 0.1 de media (últimos 60 partidos)
- El rival es #7 de 30 en triples que concede a pívots por minuto (#1 = el que más concede; +10% frente a la media)
- Su zona principal es triple de esquina (2% de sus tiros, 48% de acierto); el rival es #30 de 30 en acierto que deja ahí (35%, liga 38%)
- Cómo tira (últimos 15): corte 33% (71% de acierto), penetración 21% (64% de acierto), palmeo 16% (71% de acierto); en corte el rival es #20 de 30 en lo que deja (#1 = el que más; 1.51 puntos por tiro frente a 1.53 de media)
- Oportunidades: 0.6 triples intentados esperados al 40%
- Minutos: 24 esperados (titular, ±4)

Razonamiento (4 factores a favor, 1 en contra):

- ✅ Minutos: 24.5 esperados (titular, ±4.2).
- ✅ Forma: 0.4 en sus últimos 5, 0.3 esta temporada (23 partidos), 0.0 la temporada pasada (línea 0.5).
- ➖ Cómo produce triples: 0.6 triples intentados (su ritmo 0.8 por 36'; el rival concede -5% de triples en su reparto) × 40% esperado.
- ❌ Defensa: el rival concede +10% de triples por minuto a pívots (defensa débil); ajuste aplicado +2%; en su zona principal (esquina3) el rival concede 35% (liga 38%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 0, 0 (3 de 3 a favor).
- ✅ Últimos 10: la habría pasado 7 de 10.

- Triples **0.3** (por componentes 0.2 · por tasa por minuto y defensa rival 0.3): 0.6 triples intentados (su ritmo 0.8 por 36'; el rival concede -5% de triples en su reparto) × 40% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 22.4 | 25.7 | 23.6 | 25.0 | 21.3 |
| Triples anotados | 0.4 | 0.3 | 0.3 | 0.0 | 0.0 |
| Triples intentados | 0.4 | 0.5 | 0.4 | 0.1 | 0.0 |
| % triples | 100.0% | 60.0% | 70.0% | 12.5% | - |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +2%, vs defensa débil +7%; rebotes: vs defensa fuerte -11%, vs defensa media +4%, vs defensa débil +7%; asistencias: vs defensa fuerte -7%, vs defensa media -12%, vs defensa débil +16%; triples: vs defensa fuerte +60%, vs defensa media -9%, vs defensa débil -63%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 61% | 73% | 67% | 62% |
| pintura | 32% | 51% | 45% | 42% |
| media distancia | 3% | 38% | 41% | 41% |
| triple de esquina | 2% | 48% | 38% | 35% |
| triple frontal | 1% | 31% | 35% | 35% |

#### Victor Wembanyama (aleros/ala-pívots) vs Boston Celtics

- Minutos esperados: **34.4** (± 3.0); 112 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Keldon Johnson: muestra insuficiente (0 partidos sin él)
- Su prop más probable hoy: **Victor Wembanyama: menos de 1.5 robos** (68%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra aleros/ala-pívots en robos: -25% respecto a la media; ajuste por su historial contra defensas similares: -0%.

**¿Por qué 1.1 robos?** (línea 1.5; 34.4 minutos esperados)

En corto:

- La pasó en 15 de 23 esta temporada (falló con 2, 2, 4, 4)
- Con 30+ minutos (hoy se esperan 34): 6 de 11 en sus últimos 15
- Contra las ~10 mejores defensas en robos a aleros/ala-pívots: 11 de 19 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 30+ minutos: 13 de 21, con 1.3 de media (últimos 60 partidos)
- El rival es #30 de 30 en robos que concede a aleros/ala-pívots por minuto (#1 = el que más concede; -25% frente a la media)
- Oportunidades de robo (últimos 10): el rival perdió 10.0 balones por partido con él en pista y robó el 17%
- El rival es #27 de 30 en balones que pierde (#1 = el que más; 12.4 por partido)
- Minutos: 34 esperados (titular, ±3)

Razonamiento (3 factores a favor, 1 en contra):

- ✅ Minutos: 34.4 esperados (titular, ±3.0).
- ❌ Forma: 1.8 en sus últimos 5, 1.3 esta temporada (23 partidos), 1.1 la temporada pasada (línea 1.5).
- ➖ Cómo produce robos: roba el 13.9% de las pérdidas del rival en pista × 11.2 pérdidas esperadas del rival.
- ✅ Defensa: el rival concede -25% de robos por minuto a aleros/ala-pívots (defensa fuerte); ajuste aplicado -25%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 2, 1, 0 (2 de 3 a favor).
- ➖ Últimos 10: la habría pasado 6 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Keldon Johnson: muestra insuficiente (0 partidos sin él).

- ⚠️ Alertas: en el parte de lesiones.
- Robos **1.1** (por componentes 1.1 · por tasa por minuto y defensa rival 1.1): roba el 13.9% de las pérdidas del rival en pista × 11.2 pérdidas esperadas del rival.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 34.4 | 34.1 | 31.4 | 29.9 | 31.3 |
| Robos | 1.8 | 1.7 | 1.3 | 1.0 | 1.0 |
| % de las pérdidas del rival que roba | 17.6% | 17.0% | 14.3% | 12.3% | 15.0% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -7%, vs defensa media +1%, vs defensa débil +18%; rebotes: vs defensa fuerte -5%, vs defensa media -2%, vs defensa débil +7%; asistencias: vs defensa fuerte -14%, vs defensa media -6%, vs defensa débil +30%; triples: vs defensa fuerte -8%, vs defensa media +9%, vs defensa débil +0%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 37% | 73% | 67% | 66% |
| triple frontal | 29% | 34% | 35% | 34% |
| media distancia | 16% | 38% | 41% | 42% |
| pintura | 15% | 49% | 45% | 43% |
| triple de esquina | 2% | 42% | 38% | 36% |

#### Dylan Harper (bases/escoltas) vs Boston Celtics

- Minutos esperados: **25.7** (± 10.3); 113 partidos en la base.
- en el parte de lesiones: day-to-day
- sin Keldon Johnson: muestra insuficiente (0 partidos sin él)
- Su prop más probable hoy: **Dylan Harper: menos de 4.5 asistencias** (67%). Con 80% de probabilidad: más de 0.5 / menos de 5.5.
- Defensa de Boston Celtics contra bases/escoltas en asistencias: -5% respecto a la media; ajuste por su historial contra defensas similares: -2%.

**¿Por qué 3.1 asistencias?** (línea 4.5; 25.7 minutos esperados)

En corto:

- La pasó en 13 de 20 esta temporada (falló con 6, 10, 8, 6)
- Con 22+ minutos (hoy se esperan 26): 10 de 14 en sus últimos 15
- Contra las ~10 mejores defensas en asistencias a bases/escoltas: 23 de 28 (últimos 40 partidos)
- Contra defensas fuertes como la de hoy y con 22+ minutos: 24 de 32, con 3.4 de media (últimos 60 partidos)
- El rival es #22 de 30 en asistencias que concede a bases/escoltas por minuto (#1 = el que más concede; -5% frente a la media)
- Asistencias esperadas: 3.8 por partido si sus compañeros metieran lo normal (tiene 4.1; con él en pista metieron el 107% de lo esperado por tipo de tiro, últimos 10); ajuste aplicado -1.7%
- Oportunidades: asiste el 19% de las canastas de sus compañeros con él en pista
- Minutos: 26 esperados (titular, ±10)

Razonamiento (3 factores a favor, 2 en contra):

- ❌ Minutos: 25.7 esperados (titular, ±10.3).
- ✅ Forma: 3.4 en sus últimos 5, 4.2 esta temporada (20 partidos), 3.6 la temporada pasada (línea 4.5).
- ➖ Cómo produce asistencias: asiste el 18.9% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 38.4 por 48' contra esta defensa).
- ✅ Defensa: el rival concede -5% de asistencias por minuto a bases/escoltas (defensa fuerte); ajuste aplicado -5%.
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ❌ Contra este rival: 6, 5, 1 (1 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ en el parte de lesiones: day-to-day.
- ⚠️ sin Keldon Johnson: muestra insuficiente (0 partidos sin él).

- ⚠️ Alertas: minutos inestables, en el parte de lesiones.
- Asistencias **3.1** (por componentes 2.8 · por tasa por minuto y defensa rival 3.3): asiste el 18.9% de las canastas de sus compañeros en pista × 14.9 canastas de compañeros esperadas (su equipo 38.4 por 48' contra esta defensa).

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 25.0 | 28.1 | 30.1 | 23.7 | 25.0 |
| Asistencias | 3.4 | 4.1 | 4.2 | 3.5 | 4.0 |
| % de las canastas de compañeros que asiste | 20.0% | 20.4% | 19.5% | 19.3% | 20.8% |
| Pérdidas por jugada | 12.7% | 9.3% | 9.3% | 11.9% | 12.1% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -2%, vs defensa media -4%, vs defensa débil +8%; rebotes: vs defensa fuerte -3%, vs defensa media +7%, vs defensa débil -5%; asistencias: vs defensa fuerte -17%, vs defensa media +13%, vs defensa débil +22%; triples: vs defensa fuerte +3%, vs defensa media -4%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| bajo el aro | 43% | 69% | 67% | 66% |
| triple frontal | 20% | 35% | 35% | 34% |
| pintura | 20% | 45% | 45% | 43% |
| media distancia | 11% | 40% | 41% | 42% |
| triple de esquina | 7% | 31% | 38% | 36% |

#### De'Aaron Fox (bases/escoltas) vs Boston Celtics

- Minutos esperados: **31.3** (± 3.7); 119 partidos en la base.
- sin Keldon Johnson: muestra insuficiente (0 partidos sin él)
- Su prop más probable hoy: **De'Aaron Fox: menos de 1.5 triples** (65%). Con 80% de probabilidad: más de - / menos de 2.5.
- Defensa de Boston Celtics contra bases/escoltas en triples: -2% respecto a la media; ajuste por su historial contra defensas similares: +0%.

**¿Por qué 1.2 triples?** (línea 1.5; 31.3 minutos esperados)

En corto:

- La pasó en 15 de 22 esta temporada (falló con 2, 2, 2, 2)
- Con 27+ minutos (hoy se esperan 31): 6 de 10 en sus últimos 15
- Contra las ~10 mejores defensas en triples a bases/escoltas: 7 de 12 (últimos 40 partidos)
- Contra defensas medias como la de hoy y con 27+ minutos: 8 de 18, con 1.6 de media (últimos 60 partidos)
- El rival es #18 de 30 en triples que concede a bases/escoltas por minuto (#1 = el que más concede; -2% frente a la media)
- Su zona principal es triple frontal (27% de sus tiros, 31% de acierto); el rival es #23 de 30 en acierto que deja ahí (34%, liga 35%)
- Cómo tira (últimos 15): penetración 35% (62% de acierto), creado 32% (33% de acierto), recibe y tira 25% (21% de acierto); en penetración el rival es #29 de 30 en lo que deja (#1 = el que más; 1.00 puntos por tiro frente a 1.07 de media)
- Oportunidades: 4.3 triples intentados esperados al 31%
- Minutos: 31 esperados (titular, ±4)

Razonamiento (5 factores a favor, 0 en contra):

- ✅ Minutos: 31.3 esperados (titular, ±3.7).
- ✅ Forma: 1.2 en sus últimos 5, 0.9 esta temporada (22 partidos), 1.4 la temporada pasada (línea 1.5).
- ➖ Cómo produce triples: 4.3 triples intentados (su ritmo 4.7 por 36'; el rival concede +9% de triples en su reparto) × 31% esperado.
- ✅ Defensa: el rival concede -2% de triples por minuto a bases/escoltas (defensa media); ajuste aplicado -2%; en su zona principal (triple) el rival concede 34% (liga 35%).
- ➖ Ritmo del partido: -1% de posesiones frente a la media (ya incluido en lo que concede el rival).
- ✅ Contra este rival: 0, 2, 1 (2 de 3 a favor).
- ✅ Últimos 10: la habría pasado 8 de 10.
- ⚠️ sin Keldon Johnson: muestra insuficiente (0 partidos sin él).

- Triples **1.2** (por componentes 1.3 · por tasa por minuto y defensa rival 1.1): 4.3 triples intentados (su ritmo 4.7 por 36'; el rival concede +9% de triples en su reparto) × 31% esperado.

| Estadística | Últ. 5 | Últ. 10 | Temporada | Temp. anterior | vs este rival |
|---|---|---|---|---|---|
| Minutos | 31.8 | 29.8 | 29.8 | 30.8 | 32.3 |
| Triples anotados | 1.2 | 0.6 | 0.9 | 1.7 | 1.0 |
| Triples intentados | 4.2 | 3.5 | 3.3 | 5.2 | 3.7 |
| % triples | 28.6% | 17.1% | 26.4% | 32.4% | 27.3% |

- Rendimiento por minuto según la defensa rival (frente a su media): puntos: vs defensa fuerte -9%, vs defensa media +10%, vs defensa débil +4%; rebotes: vs defensa fuerte -8%, vs defensa media -0%, vs defensa débil +14%; asistencias: vs defensa fuerte -5%, vs defensa media +4%, vs defensa débil +6%; triples: vs defensa fuerte +1%, vs defensa media -3%, vs defensa débil +2%.

| Zona | Reparto de sus tiros | Su acierto | Media liga | Concede el rival |
|---|---|---|---|---|
| pintura | 30% | 50% | 45% | 43% |
| triple frontal | 27% | 31% | 35% | 34% |
| bajo el aro | 23% | 68% | 67% | 66% |
| media distancia | 11% | 47% | 41% | 42% |
| triple de esquina | 10% | 34% | 38% | 36% |
