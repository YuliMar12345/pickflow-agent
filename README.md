# PICKFLOW-AGENT

Agente de asignación de pedidos y rutas de *picking* en una bodega simulada, con sus pruebas de la Fase 3 y una app web en Streamlit (Parcial A, Opción A) que ejecuta el agente real desde cero.

## Estructura del repositorio

```
pickflow-agent/
├── app.py                  # App Streamlit (3 pestañas: instrucciones, ejecutar agente, pruebas)
├── core.py                 # Lógica que usa la app (se puede probar sin Streamlit)
├── pickflow_agent.py       # Agente de la Fase 2 (agente bajo prueba, sin cambios)
├── fase3_tests.py          # Pruebas de la Fase 3: 10 escenarios × 5 repeticiones + reproducibilidad
├── requirements.txt        # Dependencias de la app (streamlit, pandas)
├── referencia/
│   └── resumen_fase3_documento.csv   # Valores publicados en el documento; la app compara contra ellos
├── fase3/                  # Resultados publicados de la Fase 3 (evidencia del informe)
│   ├── resultados/
│   │   ├── resumen_fase3.csv           # Resultados agregados por escenario
│   │   ├── detalle_repeticiones.csv    # Resultado de cada repetición
│   │   ├── detalle_repeticiones.json
│   │   └── reproducibilidad.json       # Dos ejecuciones con la misma semilla
│   └── logs/               # Logs JSONL de cada ejecución (percepción, decisión, acción, finalización, evaluación)
├── docs/
│   └── fase3_overleaf.tex  # Informe de la Fase 3, listo para Overleaf
├── .streamlit/config.toml  # Configuración de Streamlit
└── .devcontainer/          # Entorno para GitHub Codespaces
```

Los archivos de código están en la raíz a propósito: `app.py` importa `core.py`, que importa `fase3_tests.py` y `pickflow_agent.py`, y Streamlit Community Cloud espera `app.py` en la raíz.

Al ejecutar `fase3_tests.py` o la app se crean `logs/` y `resultados/` en la raíz. Esas carpetas son salidas regeneradas y están en `.gitignore`; los resultados oficiales del informe son los de `fase3/`.

## Fase 3 — Pruebas del agente

### Ejecutar
Python 3.10 o superior. Las pruebas no requieren paquetes externos:

```bash
python fase3_tests.py
```

Corre 10 escenarios × 5 repeticiones (50 ejecuciones) y la prueba de reproducibilidad. Los resultados quedan en `resultados/` y `logs/`, y deben coincidir con los de `fase3/resultados/` (salvo las marcas de tiempo).

Para el informe, abre `docs/fase3_overleaf.tex` en Overleaf.

### Medidas y criterios
1. **Reducción temporal** respecto a una línea base FIFO simplificada: meta original del diseño ≥ 20 %.
2. **Tasa de finalización:** umbral complementario propuesto ≥ 90 %.
3. **Reproducibilidad:** la misma semilla debe producir las mismas decisiones, acciones y resultados (las marcas de tiempo varían).
4. **Robustez:** ubicaciones inválidas y ausencia de operarios deben tratarse de forma controlada.

### Interpretación responsable
Los resultados se obtienen en un simulador sintético. La línea base FIFO es una referencia experimental, no necesariamente el método actual de una bodega. La meta original de 20 % durante dos semanas no puede considerarse demostrada por estas pruebas simuladas. El escenario de ubicación inválida (S09) expone un `KeyError` en la implementación actual; está documentado como defecto detectado, no ocultado.

## App web (Parcial A, Opción A)

App en Streamlit que ejecuta el agente real desde cero (`pickflow_agent.py`, sin cambios) y las pruebas de la Fase 3 (`fase3_tests.py`, sin cambios).

### Ejecutar localmente
```bash
pip install -r requirements.txt
streamlit run app.py
```

### Desplegar en Streamlit Community Cloud (gratis)
1. Entra a https://share.streamlit.io con tu cuenta de GitHub → **Create app** → elige este repo, la rama `main` y `app.py` como archivo principal → **Deploy**.
2. Copia la URL pública (`https://<nombre>.streamlit.app`) y pégala en el documento, sección «Enlaces y evidencias».
3. Las apps gratuitas se duermen por inactividad: ábrela antes de la fecha de calificación para dejarla despierta y comprueba que carga en una ventana de incógnito.

### Casos de prueba sugeridos
| ID | Escenario | Tipo | Resultado esperado |
|----|-----------|------|--------------------|
| S01 | Carga estándar (semilla 42) | Típico | 4/4 pedidos completados, ~16 min simulados |
| S03 | Carga alta, 6 pedidos | Típico | 6/6 completados |
| S06 | Un operario | Capacidad limitada | 100 %, ~10 % menos que FIFO |
| S09 | Ubicación inválida Z99 | **Falla esperada** | `KeyError: 'Z99'`, 0 pedidos completados |
| S10 | Sin operarios | **Falla esperada** | Sin excepción, pedidos pendientes |

Para la tabla completa: pestaña 3 → «Ejecutar las 50 pruebas».

### Evidencia a capturar (pantallazos o video)
1. Pestaña 2, S01 → «Ejecutar agente» (tabla de decisiones y métricas visibles).
2. Pestaña 2, S09 → «Ejecutar agente» (mensaje de falla esperada con `KeyError: 'Z99'`).
3. Pestaña 3 → «Ejecutar las 50 pruebas» (tabla de resultados, reproducibilidad «CUMPLE», «10 / 10» iguales al documento).
4. La barra de direcciones con la URL pública en las capturas.
