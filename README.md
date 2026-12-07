## ¿Qué dice mi historial sobre mis hábitos?

## Objetivo del análisis

Explorar mi historial de reproducción en Spotify durante 2025 para describir cómo escucho música: en qué momentos del día lo hago, qué artistas se repiten con más frecuencia y con qué frecuencia salto canciones. El análisis busca responder la pregunta de partida a través de tres preguntas específicas:

1. ¿A qué hora escucho más?
2. ¿Quiénes son mis artistas favoritos?
3. ¿Qué porcentaje de canciones salto?

## Alcance

- **Periodo:** año 2025 completo.
- **Contenido:** solo canciones. Se excluyen podcasts, episodios, audiolibros y videos musicales.
- **Fuente:** historial de reproducción entregado por Spotify a solicitud del usuario.
- **Herramientas:** Google Sheets (fórmulas, tablas dinámicas y gráficos).
- **Privacidad:** se eliminó la columna `ip_addr` antes de trabajar con los datos, y el repositorio no incluye el historial completo.

## Definiciones

- **Canción escuchada:** reproducción de una canción con `ms_played` mayor a 30 segundos.
- **Canción saltada:** reproducción con `skipped = TRUE`, según el campo que entrega Spotify.

## Estructura del repositorio

- `data/`: tablas de resultados agregados en CSV.
- `img/`: capturas de gráficos y tablas clave.
- `notas/`: decisiones de limpieza, transformación y preguntas que surgieron durante el análisis.

## Limitaciones

- Los datos reflejan solo mi escucha en Spotify, no la de otras plataformas ni la de otras personas.
- Los resultados describen mi historial y no pretenden representar los hábitos de otros usuarios.