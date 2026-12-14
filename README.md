# Modelo SEIR de la ola Ómicron en Bolivia

![Vensim PLE](https://img.shields.io/badge/Vensim-PLE%2010.5-1F7A8C) ![Enfoque](https://img.shields.io/badge/Enfoque-Din%C3%A1mica%20de%20sistemas-14213D) ![Materia](https://img.shields.io/badge/UCB-SIS--216-E07A2F)

Proyecto final de **SIS-216 Modelado, Dinámica de Sistemas y Simulación**
Universidad Católica Boliviana “San Pablo” · La Paz, diciembre de 2026

| Integrantes | Docente |
|---|---|
| Dayana Gretel Rojas Valencia · Luis Daniel Rojas Caceres · Frederick Aguirre · Aylen Adriana Claros Marquez · Brandon Oscar Gutierrez Paz | Bryan Carlos Camargo Pacheco |

> **Pregunta del proyecto:** ¿qué política habría reducido más los efectos de la ola Ómicron en Bolivia: acelerar la vacunación, usar barbijo y limitar aforos, una cuarentena corta o combinar medidas?

---

## Resultados en una línea

El modelo reproduce la ola real con **R² = 0,976** y el pico en la misma semana (16/01/2022). La mejor política es la **combinada (vacunación + barbijo)**: **−21,7 % de casos** y unos **540 fallecidos evitados**.

---

## 1. El sistema

Entre el 20 de diciembre de 2021 y el 3 de abril de 2022, la variante Ómicron produjo la ola más grande de la pandemia en Bolivia: los casos semanales se multiplicaron por seis en tres semanas y llegaron a **71 904** en la semana del 16 de enero de 2022. En total se reportaron **337 750 casos** y **2 456 fallecidos**.

## 2. Modelo

Modelo compartimental **SEIR**: la población se divide en Susceptibles, Expuestos, Infectados y Recuperados.

![Diagrama de Forrester del modelo SEIR](imagenes/forrester.png)

![Diagrama del modelo en Vensim](imagenes/diagrama_vensim.png)

| Parámetro | Valor |
|---|---|
| Población total | 12 077 154 |
| Tasa de contacto β | 2,107 por día (calibrada) |
| Periodo de latencia / infeccioso | 4 días / 3 días |
| Fracción de casos reportados | 10 % |
| Vacunas diarias · eficacia contra la infección | 16 600 · 0,30 |
| Simulación | 105 días, paso de 0,25 días, método de Euler |

```
dS/dt = −β(1 − m)·S·I/N − v
dE/dt =  β(1 − m)·S·I/N − E/L
dI/dt =  E/L − I/D
dR/dt =  I/D + v
```

## 3. Validación

![Casos semanales reales y simulados](imagenes/validacion.png)

| Indicador | Resultado |
|---|---|
| R² semanal | 0,976 |
| Error del total de casos | +1,3 % |
| Prueba t pareada | p = 0,77 (sin diferencia significativa) |
| U de Theil | 0,056 |
| Semana del pico | Igual a la real: 16/01/2022 |

## 4. Escenarios de mitigación

| Escenario | Constante en Vensim | Casos reportados (día 105) | Pico semanal |
|---|---|---|---|
| E0 Base (lo ocurrido) | — | 342 281 | 76 081 |
| E1 Vacunación acelerada | `Vacunas diarias = 33200` | 321 179 (−6,2 %) | −6,0 % |
| E2 Barbijo y aforos | `Intensidad barbijo = 0.2` | 290 721 (−15,1 %) | −34,4 % |
| E3 Cuarentena de 2 semanas | `Intensidad cuarentena = 0.5` | 303 234 (−11,4 %) | −44,0 % |
| **E4 Combinada** | `Vacunas diarias = 33200` e `Intensidad barbijo = 0.2` | **267 912 (−21,7 %)** | −38,4 % |

![Casos semanales por escenario](imagenes/escenarios.png)

**Corridas en Vensim:**

![Casos reportados acumulados por escenario en Vensim](imagenes/escenarios_vensim.png)

![Tabla de resultados al día 105 en Vensim](imagenes/tabla_vensim.png)

## 5. Propuesta de mejora

1. **Barbijo y aforos apenas se detecte la variante:** bajan el pico un tercio, con menor costo que una cuarentena.
2. **Cuarentena corta solo ante riesgo de colapso hospitalario:** reduce el pico 44 %, pero alarga la ola; debe aplicarse en la subida.
3. **Vacunar y reforzar antes de la ola:** con 10 % menos susceptibles al inicio, los contagios bajan 17 %.
4. **Combinar medidas:** es la política que más casos y fallecidos evita.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `covid_omicron_seir.mdl` | Modelo en Vensim PLE |
| `E0_base.vdfx` … `E4_combinada.vdfx` | Resultados de las cinco corridas |
| `datos_covid_omicron_bolivia.xlsx` | Casos diarios y semanales, vacunación y fuentes |
| `Informe_Simulacion_COVID_Omicron_Bolivia.pdf` | Informe final con conclusiones |
| `Informe_Simulacion_COVID_Omicron_Bolivia.docx` | Informe editable |
| `Modelo SEIR de la ola Ómicron en Bolivia.pptx` | Presentación de la defensa |
| `imagenes/` | Figuras usadas en este README |
| `video/Video_defensa.mp4` | Video de la defensa (5 min) |

## 🎥 Video de la defensa

▶️ [Ver el video de la defensa](video/Video_defensa.mp4)

## Cómo ejecutar el modelo

1. Instalar **Vensim PLE** (gratuito para uso académico): https://vensim.com/free-download/
2. Abrir `covid_omicron_seir.mdl` con *File → Open Model*.
3. Escribir un nombre en *Run Name* (por ejemplo `E0_base`) y presionar **Run**.
4. Comprobar: *Casos reportados acumulados* ≈ **342 281** al día 105.
5. Para cada escenario, cambiar la constante indicada en la tabla de la sección 4 y volver a correr con otro nombre.

## Fuentes de datos

- Johns Hopkins University CSSE, COVID-19 Data Repository: https://github.com/CSSEGISandData/COVID-19
- Our World in Data, COVID-19 vaccinations: https://github.com/owid/covid-19-data
- Sterman, J. D. (2000). *Business Dynamics: Systems Thinking and Modeling for a Complex World*. McGraw-Hill.
