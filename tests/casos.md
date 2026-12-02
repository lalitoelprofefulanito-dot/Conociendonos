# Casos de prueba · Conociéndonos 2.0 (prototipo)
> Tabla de Eduardo: la IA la lee, no la cambia (marca `[pruebas-aprobadas]`).
> «Resultado esperado» lo propuso Claude; Eduardo confirma (✔) o corrige.

| # | Situación | Datos de entrada | Resultado esperado | ✔ |
|---|---|---|---|---|
| 1 | Espacios separados | Crear una observación en Familia; entrar a Escuela | No aparece en Escuela | |
| 2 | Puente puntual | Compartir UNA estrategia por el Puente | Escuela ve solo esa estrategia, no el historial | |
| 3 | Autorización vencida | Autorización con vigencia de ayer | Ya no da acceso | |
| 4 | Revocar | Revocar una autorización vigente | El acceso se corta de inmediato | |
| 5 | Trazabilidad | Compartir y luego revocar | Las dos acciones aparecen en el panel | |
| 6 | Nada permanente | Cerrar la pestaña y volver a abrir | Vuelven los datos de ejemplo; nada de lo hecho se guardó | |
| 7 | Simulación declarada | Buscar acciones de «servidor» (enviar, verificar acceso) | Todas dicen que son simuladas | |
