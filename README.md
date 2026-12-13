# Modelo SEIR de la ola Ómicron en Bolivia

Proyecto final de **SIS-216 Modelado, Dinámica de Sistemas y Simulación**
Universidad Católica Boliviana “San Pablo” — La Paz, diciembre de 2026

**Integrantes:** Dayana Gretel Rojas Valencia · Luis Daniel Rojas Caceres · Frederick Aguirre · Aylen Adriana Claros Marquez
**Docente:** Bryan Carlos Camargo Pacheco

## Descripción

Modelo de dinámica de sistemas (SEIR) que simula el crecimiento de infectados durante la ola de la variante Ómicron del COVID-19 en Bolivia, entre el 20 de diciembre de 2021 y el 3 de abril de 2022, y evalúa cuatro políticas de mitigación: vacunación acelerada, barbijo y aforos, cuarentena de dos semanas y una política combinada.

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `covid_omicron_seir.mdl` | Modelo en Vensim PLE |
| `E0_base.vdfx` … `E4_combinada.vdfx` | Resultados de las cinco corridas (escenarios) |
| `datos_covid_omicron_bolivia.xlsx` | Casos diarios y semanales, vacunación y fuentes |
| `Informe_Simulacion_COVID_Omicron_Bolivia.pdf` | Informe final con conclusiones |
| `Informe_Simulacion_COVID_Omicron_Bolivia.docx` | Informe editable |
| `Modelo SEIR de la ola Ómicron en Bolivia.pptx` | Presentación de la defensa |
| Video | [enlace al video] |

## Cómo ejecutar el modelo

1. Instalar Vensim PLE (gratuito para uso académico): https://vensim.com/free-download/
2. Abrir `covid_omicron_seir.mdl` con *File → Open Model*.
3. Escribir un nombre en *Run Name* y presionar *Run*.
4. Resultado esperado del escenario base: *Casos reportados acumulados* ≈ 342 281 al día 105.

## Escenarios

| Escenario | Constante a cambiar | Casos reportados (día 105) |
|---|---|---|
| E0 Base | — | 342 281 |
| E1 Vacunación acelerada | `Vacunas diarias = 33200` | 321 179 (−6,2 %) |
| E2 Barbijo y aforos | `Intensidad barbijo = 0.2` | 290 721 (−15,1 %) |
| E3 Cuarentena de 2 semanas | `Intensidad cuarentena = 0.5` | 303 234 (−11,4 %) |
| E4 Combinada | `Vacunas diarias = 33200` e `Intensidad barbijo = 0.2` | 267 912 (−21,7 %) |

## Validación

R² semanal = 0,976 · error del total de casos = +1,3 % · prueba t pareada p = 0,77 · U de Theil = 0,056. El pico simulado coincide con la semana real (16/01/2022).

## Fuentes de datos

- Johns Hopkins University CSSE, COVID-19 Data Repository: https://github.com/CSSEGISandData/COVID-19
- Our World in Data, COVID-19 vaccinations: https://github.com/owid/covid-19-data
