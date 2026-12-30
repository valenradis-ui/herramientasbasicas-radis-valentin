# Desinformación gubernamental, violencia y democracia en América del Sur (2010–2025)

* **Autor:** Valentín Radis · Lic. en Ciencia Política y Gobierno · Universidad Nacional de Lanús
* **Curso:** Herramientas básicas para el Análisis de Datos · Universidad Tecnológica Nacional ·Centro de E-Learning
* **Cohorte:** 186376

## Objetivo

En este trabajo me propongo explorar si la desinformación impulsada por los gobiernos a través de las redes sociales se asocia con el deterioro de la democracia liberal y con tres formas de violencia: la organizada a través de las redes, los discursos de odio en la retórica de los partidos políticos y la violencia política llevada a cabo por actores no estatales. Además, comparo la trayectoria de Argentina con la del resto de la región.

## Dataset

Utilizo el [V-Dem Country-Year Dataset v16](https://www.v-dem.net/data/the-v-dem-dataset/country-year-v-dem-fullothers-v16/) (28.092 filas y 4.618 columnas). Como el archivo original pesa 388 MB y excede el límite de GitHub, lo dejé disponible en [Google Drive](https://drive.google.com/file/d/1_1IQtJYOqQAm-zFOJL-LYTqoZNkI4PhP/view). En el repositorio incluyo el [recorte analizado](data/raw/ViolPol_ALat_2010_2025.csv): diez países de América del Sur entre 2010 y 2025, con 160 observaciones país-año.

## Pasos realizados

1. **Selección:** seleccioné cinco variables principales y tres de contexto a partir del [codebook](https://www.v-dem.net/documents/70/codebook_v16.pdf) de V-Dem.
2. **Limpieza:** revisé tipos de datos, valores nulos y duplicados, e invertí tres variables para que, en todas, un valor más alto indique una situación más desfavorable.
3. **Exploración:** elaboré gráficos de líneas, mapas de calor y de dispersión, y calculé correlaciones de Pearson ([Colab](https://colab.research.google.com/drive/1jg3QS8hqZ-mDgf0fHtcDvtvtHHKBf3ca) · [.ipynb](notebooks/vdem_violpol_eda.ipynb) · [nbviewer](https://nbviewer.org/github/valenradis-ui/herramientasbasicas-radis-valentin/blob/main/notebooks/vdem_violpol_eda.ipynb)).
4. **Dashboard:** construí un tablero en Power BI con KPIs y filtros ([.pbix](dashboard/tablero_violpol.pbix) · [capturas](dashboard/)).

![Dashboard, página 1](dashboard/dashboard_pag1.png)
![Dashboard, página 2](dashboard/dashboard_pag2.png)

## Principales resultados

La desinformación gubernamental se asocia de forma positiva con los discursos de odio partidarios (r = 0,85), la violencia de actores no estatales (r = 0,75) y la violencia organizada en redes (r = 0,67), y de forma negativa con la democracia liberal (r = −0,88). Argentina se ubica la mayor parte del período por debajo del promedio regional, aunque en 2024–2025 la desinformación y los discursos de odio aumentan. Al tratarse de un análisis exploratorio, los resultados indican asociaciones y no relaciones causales.

## Declaración de uso de inteligencia artificial

Para la elaboración de este trabajo utilicé Claude (Anthropic) como herramienta de asistencia para la escritura y depuración del código en Python, la consulta del codebook de V-Dem y la redacción y corrección de textos, incluidos borradores de interpretaciones. Revisé y verifiqué todo el contenido, y asumo la responsabilidad por el resultado final y su corrección.

## Fuentes

- Coppedge, M. et al. (2026). *V-Dem Country-Year Dataset v16*. V-Dem Project. https://doi.org/10.23696/vdemds26
- Coppedge, M. et al. (2026). *V-Dem Codebook v16*. V-Dem Project. https://www.v-dem.net/documents/70/codebook_v16.pdf
- Boechat, G., & Vittorazzi, D. (2025). Bolsonaro é condenado a 27 anos e 3 meses de prisão por plano de golpe. *CNN Brasil*. https://www.cnnbrasil.com.br/politica/stf-pena-jair-bolsonaro/
