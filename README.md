# Detección de anomalías en índices bursátiles

¿Qué días se movió un índice fuera de lo normal? Este script descarga 3 años de precios diarios de 7 índices y marca los días raros con dos métodos independientes, para comparar en cuáles coinciden.

![Isolation Forest sobre el S&P 500](out/%5EGSPC_if_plot_2025-10-27.png)

## Métodos

- **Bandas móviles:** marca el cierre que toca o rebasa 2 desviaciones estándar respecto a su media de 20 días.
- **Isolation Forest:** marca el 5 % de los días más atípicos según su rendimiento diario y su volatilidad de 10 días.

## Resultados

Última corrida: 27 de octubre de 2025. Datos desde el 27 de octubre de 2022, de Yahoo Finance.

| Índice | Días | Bandas | Isolation Forest | Ambos |
|---|---|---|---|---|
| IPC México (`^MXX`) | 752 | 70 | 38 | 10 |
| S&P 500 (`^GSPC`) | 752 | 74 | 38 | 9 |
| S&P 500 (`^SPX`) | 751 | 73 | 38 | 9 |
| Dow Jones (`^DJI`) | 751 | 83 | 38 | 13 |
| Bovespa (`^BVSP`) | 750 | 75 | 38 | 7 |
| Nikkei 225 (`^N225`) | 735 | 85 | 37 | 8 |
| VIX (`^VIX`) | 752 | 64 | 38 | 10 |

Los métodos coinciden poco porque miden cosas distintas: las bandas ven el nivel del precio y el modelo, el rendimiento y la volatilidad.

Fuente: `out/all_tickers_anomalies.csv`.

## Limitaciones

- El modelo marca alrededor de 5 % de los días porque así está configurado (`CONTAMINATION`). Ese número no mide cuántas anomalías reales hubo.
- El modelo se entrena con todo el periodo, así que describe el pasado. No predice ni avisa en tiempo real.
- No hay anomalías etiquetadas, por lo que no se puede medir el acierto.
- `^SPX` y `^GSPC` son el mismo índice: cuentan como uno.
- `out/ticker_images.csv` arma cada liga con la fecha de la corrida. Si el último dato es de otro día, la liga no abre.

No es una recomendación de inversión.

## Cómo correrlo

```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python run_detection.py
```

Los resultados se guardan en `out/`: una gráfica por índice, `all_tickers_anomalies.csv` (cada día con sus marcas), `summary_daily.csv` (conteos) y `ticker_images.csv` (ligas a las gráficas, para Power BI).

El flujo de GitHub Actions en `.github/workflows/schedule.yml` corre el script cada 12 horas y guarda los resultados. Hoy está desactivado.
