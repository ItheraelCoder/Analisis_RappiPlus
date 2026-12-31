# RappiPlus: diagnóstico de rentabilidad y conversión (H1 2025)

Análisis de pedidos, marketing, comportamiento de usuarios y un experimento A/B de un servicio de comercio en Colombia, México y Argentina, de enero a junio de 2025. Proyecto final del bootcamp Data Analyst de TripleTen.

**Pregunta:** ¿el negocio es rentable, dónde pierde dinero y dónde pierde usuarios?

## Resultados

| Indicador                   | Valor              |
| --------------------------- | ------------------ |
| Ingresos                    | 9.603.663          |
| Margen bruto                | 5.776.475 (60,1 %) |
| Gasto en marketing          | 2.871.844          |
| Margen después de marketing | 2.904.631 (30,2 %) |
| Ticket promedio             | 385,91             |

Las cifras están en la unidad monetaria del dataset. El margen solo descuenta costo de producto y marketing; no es utilidad neta.

### Hallazgos

- **Se vende por debajo del costo.** 4.376 pedidos (17,6 %) tienen precio unitario menor al costo de catálogo.
- **Laptop-Gaming-16GB pierde dinero:** margen bruto de -93.756 sobre 1.084.258 de ingresos.
- **La mayor fuga del embudo** está entre iniciar el checkout y agregar el pago: 13,3 % de los usuarios.
- **Retención estable:** entre 40 % y 44 % en las semanas 1 a 3, en las cinco cohortes.
- **El cambio de UI del checkout no demostró efecto:** 16,29 % frente a 15,69 % del control (prueba Z, p = 0,416).

### Recomendaciones

1. Revisar precios y descuentos de los productos que se venden bajo costo, empezando por la laptop.
2. Investigar el paso de pago del checkout (errores, métodos disponibles, fricción en el formulario).
3. No lanzar la nueva UI por esta métrica; definir antes el efecto mínimo y el tamaño de muestra, y repetir la prueba.

## Metodología

1. **Limpieza (Python, pandas):** de 25.100 a 24.886 pedidos, eliminando duplicados, nulos no recuperables, cantidades negativas y 10 registros atípicos (10.000 y 20.000 unidades). Los países faltantes se marcaron como `desconocido`.
2. **Rentabilidad:** cruce de pedidos, catálogo y marketing.
3. **Embudo y retención (SQL, PostgreSQL).**
4. **Experimento A/B:** prueba Z bilateral de dos proporciones, alfa 0,05.
5. **Dashboard (Power BI):** páginas _Resumen Ejecutivo_ y _Detalle Operativo_.

## Limitaciones

- El embudo cuenta usuarios únicos por evento, sin exigir orden. Por eso `add_to_cart` supera a `select_item`.
- No se investigó la causa de las ventas bajo costo (promociones, errores de captura o precios mal definidos).

## Estructura

- `S12 Estudiante_Proyecto_Final_Terminado.ipynb`: análisis completo
- `rappiplus_diagnostico_estrategico_h1_2025.pbix`: dashboard
- `datasets/`: datos originales y limpios

## Cómo ejecutarlo

Requiere Python 3.12 o superior y [uv](https://docs.astral.sh/uv/).

```bash
uv sync
uv run jupyter lab
```

Las secciones de embudo y retención necesitan una base PostgreSQL privada del curso, así que no son reproducibles sin acceso. Con acceso, crea un archivo `.env` local (no lo subas al repositorio):

```
DB_USER=
DB_PWD=
DB_HOST=
DB_PORT=
DB_NAME=
```

## Tecnologías

Python, pandas, statsmodels, SQLAlchemy, PostgreSQL, Power BI.
