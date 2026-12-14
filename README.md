# RISKBEX

Monitor de riesgo del IBEX 35 basado en regímenes Markov Switching, XGBoost y
exposición adaptativa calculada a partir del CVaR de entrenamiento del TFM.

El producto reutiliza la API FastAPI y el dashboard Streamlit existentes con
sus seis pestañas. El motor principal es MAIN; ROBUST se conserva como referencia
académica y no participa en la publicación diaria.

**[Abrir la demo pública de RiskBEX](https://riskbex.streamlit.app/)**

## Logro: publicación automática de datos del IBEX 35

RiskBEX comprueba si hay nuevas sesiones del IBEX 35 mediante un flujo de
[GitHub Actions programado de lunes a viernes](https://github.com/apalomo75/RiskBEX/actions/workflows/cloud-publication.yml).
Cuando el proveedor entrega datos de una nueva sesión y estos superan las
validaciones, el flujo los publica automáticamente para la demo. Si no hay datos
nuevos validados, la demo conserva la última versión publicada y muestra la fecha
de la sesión correspondiente.

## Documentación

- [Backend y ejecución actual](backend/README.md)
- [Motor MAIN offline, ejemplos y plan mínimo de v0.1](backend/docs/sprint-2.md)
- [Manifiesto del paquete MAIN](backend/model_packages/main-v1/manifest.json)
- [Changelog](CHANGELOG.md)

La publicación incremental continuará con simulador (v0.2), cartera ficticia
(v0.3), explicabilidad/diagnósticos (v0.4) e integración completa (v1.0).
Las referencias académicas y los candidatos de inferencia permanecen separados.
