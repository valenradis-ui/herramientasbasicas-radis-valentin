# Desinformación gubernamental, violencia y democracia en América del Sur (2010–2025)

**Autor:** Valentín Radis · Universidad Nacional de Lanús
**Curso:** Herramientas básicas para el Análisis de Datos · **Cohorte:** 2026

## Objetivo

Explorar si la desinformación impulsada por los gobiernos en redes sociales se asocia con el deterioro de la democracia liberal y con tres formas de violencia: la organizada en redes, el discurso de odio partidario y la violencia política de actores no estatales. Además, comparar la trayectoria de Argentina con el resto de la región.

## Dataset

[V-Dem Country-Year Dataset v16](https://www.v-dem.net/data/the-v-dem-dataset/country-year-v-dem-fullothers-v16/) (28.092 filas × 4.618 columnas).

- **Original:** [CSV completo en Google Drive](https://drive.google.com/file/d/1_1IQtJYOqQAm-zFOJL-LYTqoZNkI4PhP/view) (388 MB; excede el límite de GitHub).
- **Recorte América del Sur:** [`data/raw/ViolPol_ALat_2010_2025.csv`](data/raw/ViolPol_ALat_2010_2025.csv) (10 países, 2010–2025, 160 observaciones país-año).

## Pasos realizados

1. **Selección:** cinco variables principales y tres de contexto, documentadas con el [codebook](https://www.v-dem.net/documents/70/codebook_v16.pdf).
2. **Limpieza:** auditoría de tipos, nulos y duplicados, e inversión de tres variables para que un valor más alto indique una situación peor.
3. **Exploración:** gráficos de líneas, mapas de calor y dispersión, con correlaciones de Pearson ([notebook en Colab](https://colab.research.google.com/drive/1jg3QS8hqZ-mDgf0fHtcDvtvtHHKBf3ca) · [.ipynb](notebooks/vdem_violpol_eda.ipynb) · [ver en nbviewer](https://nbviewer.org/github/valenradis-ui/herramientasbasicas-radis-valentin/blob/main/notebooks/vdem_violpol_eda.ipynb)).
4. **Dashboard:** tablero en Power BI con KPIs y filtros ([.pbix](dashboard/tablero_violpol.pbix) · [capturas](dashboard/)).

![Dashboard, página 1](dashboard/dashboard_pag1.png)
![Dashboard, página 2](dashboard/dashboard_pag2.png)

## Principales resultados

La desinformación gubernamental se asocia positivamente con el discurso de odio (r = 0,85), la violencia de actores no estatales (r = 0,75) y la violencia en redes (r = 0,67), y negativamente con la democracia liberal (r = −0,88). Argentina se ubica mayormente por debajo del promedio regional, aunque en 2024–2025 la desinformación y el discurso de odio aumentan.

Se trata de asociaciones, no de relaciones causales.

## Uso de inteligencia artificial

Se utilizó Claude (Anthropic) como asistencia para el código en Python, la consulta del codebook y la redacción y corrección de textos, incluidos borradores de interpretaciones. Todo el contenido fue revisado y verificado por el autor, quien asume la responsabilidad por el resultado final.

## Fuentes

- Coppedge, M. et al. (2026). *V-Dem Country-Year Dataset v16*. V-Dem Project. https://doi.org/10.23696/vdemds26
- Coppedge, M. et al. (2026). *V-Dem Codebook v16*. V-Dem Project. https://www.v-dem.net/documents/70/codebook_v16.pdf
- Boechat, G., & Vittorazzi, D. (2025). Bolsonaro é condenado a 27 anos e 3 meses de prisão por plano de golpe. *CNN Brasil*. https://www.cnnbrasil.com.br/politica/stf-pena-jair-bolsonaro/
