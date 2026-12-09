# Ice Gaming Analytics — Estrategia Comercial 2017

Análisis exploratorio de datos (EDA), ciclo de vida de plataformas, perfilamiento regional y pruebas de hipótesis estadísticas sobre ventas históricas de videojuegos (1980–2016) para apoyar la planificación de campañas comerciales en **2017**.

## Propósito del proyecto

La tienda online **Ice**, dedicada a la venta global de videojuegos, requiere identificar patrones históricos que determinen el éxito comercial de un videojuego. El objetivo de este estudio es analizar el comportamiento de plataformas, géneros, reseñas de usuarios y críticos, y clasificaciones ESRB hasta 2016, con el fin de detectar proyectos prometedores y fundamentar la planificación de campañas publicitarias para el año 2017.

## Hallazgos clave y estrategia 2017

- **Ciclo de vida y contracción de lanzamientos:** Tras el *boom* de 1994–2009 (picos de 1,427 títulos en 2008 y 1,426 en 2009), los lanzamientos anuales se contraen gradualmente desde 2010 (502 en 2016), reflejando un mercado más selectivo. Las consolas muestran ciclos comerciales típicos de 7 a 10 años con relevos generacionales solapados.
- **Ventas asimétricas y peso de los *hits*:** Lideran históricamente PS2 (1,255.77M), X360 (971.42M), PS3 (939.65M), Wii (907.51M) y DS (806.12M), seguidas por PS, GBA, PS4 (314.14M), PSP y PC (259.52M). En todas las plataformas la media supera ampliamente a la mediana (por ejemplo, en PS4: media de 0.80M vs. mediana de 0.20M; en Wii: media de 0.69M vs. mediana de 0.19M, desv. est. de 3.13M), evidenciando distribuciones sesgadas hacia títulos de alto impacto. PC mantiene presencia continua con promedios y medianas menores (0.27M y 0.05M).
- **Reseñas y ventas:** `total_sales` presenta correlación moderada con la crítica (`r = 0.40`) y casi nula con usuarios (`r = 0.10`), por lo que una buena valoración acompaña el rendimiento pero no garantiza por sí sola grandes ventas.
- **Mercados regionales y ESRB:**
  - **NA:** Mayor volumen global, con X360 y PS2 al frente y dominio de *Action* (~880M), *Sports* y *Shooter*.
  - **EU:** Fuerte afinidad por PS2 y PS3, con podio de *Action*, *Sports* y *Shooter*, sumando *Racing* en el 4.º lugar.
  - **JP:** Dinámica propia centrada en DS, PS, PS2, SNES y 3DS; *Role-Playing* lidera con más de 350M (más del doble de *Action*, ~160M) y *Shooter* no figura en el Top 5. *Action*, *Sports* y *Misc* son los únicos géneros en el Top 5 de las tres regiones.
  - **ESRB:** *E (Everyone)* lidera en las tres regiones (NA: 1,292.99M, EU: 710.25M, JP: 198.11M), mientras *M (Mature)* cae fuertemente en JP (64.24M vs. 748.48M en NA y 483.97M en EU).
- **Pruebas de hipótesis (`α = 0.05`, prueba *t* de Welch):**
  - **Xbox One vs. PC (`user_score`):** Se rechaza $H_0$ ($p = 0.000004935 < 0.05$), confirmando diferencias en la valoración promedio entre ambas comunidades.
  - **Acción vs. Deportes (`user_score`):** No se rechaza $H_0$ ($p = 0.114838188 \ge 0.05$), sin evidencia de diferencia en la puntuación promedio de usuarios entre ambos géneros.
- **Recomendaciones para 2017:** Priorizar plataformas vigentes y evitar consolas en declive (con matices propios para el ecosistema y relevo de plataformas en Japón); concentrar presupuesto en lanzamientos de alto potencial en vez de repartirlo de forma uniforme; adaptar campañas y clasificaciones ESRB por región; ajustar el mensaje entre Xbox One y PC; y decidir entre *Action* y *Sports* según demanda regional, calendario y afinidad de audiencia.

## Stack y metodología

- **Lenguaje y análisis:** Python, Pandas, NumPy, SciPy
- **Visualización:** Matplotlib, Seaborn
- **Entorno:** Jupyter Notebook
- **Metodología:** Limpieza y preprocesamiento (manejo de nulos y valores `"tbd"`, tipos de datos, cálculo de `total_sales`), análisis de ciclo de vida de plataformas, *boxplots* y correlaciones, análisis regional y por clasificación ESRB, y pruebas *t* de Welch (`equal_var=False`, $\alpha = 0.05$).

## Estructura del repositorio

- `Proyecto_6_Ice_Gaming_Analytics.ipynb`: *Notebook* completo con código, visualizaciones ejecutadas, pruebas estadísticas, conclusiones y recomendaciones.
- `README.md`: Resumen ejecutivo y documentación del proyecto.

*Nota sobre los datos: Proyecto desarrollado en el programa de Data Science de TripleTen sobre el conjunto histórico de videojuegos (`/datasets/games.csv`); el notebook contiene las salidas y gráficos ejecutados.*
