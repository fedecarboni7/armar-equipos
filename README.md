# Armar Equipos

Aplicación web para registrar jugadores, administrar clubes y partidos, y formar equipos de fútbol más parejos según las habilidades de cada jugador.

## Funcionalidades

- **Creación de jugadores:** permite crear perfiles con puntuaciones de habilidades y fotos para futuros partidos.
- **Composición de equipos:** analiza los perfiles individuales y sugiere combinaciones óptimas basadas en sus habilidades.
- **Emparejamiento de habilidades:** identifica jugadores con habilidades complementarias para mejorar el rendimiento de los equipos.
- **Visualización de habilidades:** muestra una tabla y gráficos de radar para comparar las fortalezas y debilidades de los equipos sugeridos.
- **Clubes:** permite crear clubes, organizar a sus jugadores y gestionar miembros e invitaciones con distintos roles.
- **Partidos:** permite registrar partidos, jugadores participantes, resultados, goles, asistencias y notas.

## Beneficios

- **Mejora el rendimiento del equipo:** optimiza la composición para formar grupos más balanceados y competitivos.
- **Mayor eficiencia:** automatiza la selección de equipos y reduce el tiempo necesario para organizar un partido.
- **Selección justa y objetiva:** usa las habilidades cargadas y los perfiles de los jugadores como base para comparar combinaciones.
- **Colaboración mejorada:** permite compartir clubes, recibir integrantes y considerar habilidades complementarias.
- **Análisis rápido:** facilita comparar visualmente las fortalezas y debilidades de los equipos antes y después de armarlos.

## Tecnologías

- Python 3.12 y FastAPI.
- SQLAlchemy síncrono y PostgreSQL.
- Alembic para migraciones de base de datos.
- Pydantic, Jinja2, PyJWT y sesiones con Itsdangerous.
- HTML, CSS y JavaScript vanilla sin proceso de build.
- Gateway opcional en Node.js 20+ con Express.
- Dependencias Python administradas con `uv`.

## Requisitos

- Python 3.12.
- `uv`.
- PostgreSQL.
- Node.js 20+ solo si se ejecuta el gateway.

## Configuración local

1. Instalá las dependencias:

```bash
uv sync --group dev
```

2. Configurá `DATABASE_URL` y `SECRET_KEY` en un archivo `.env` o en el entorno:

```dotenv
DATABASE_URL=postgresql+psycopg://usuario:contraseña@localhost:5432/armar_equipos
SECRET_KEY=una-clave-segura
FRONTEND_URL=http://localhost:8000
ENVIRONMENT=local
```

Las integraciones opcionales usan variables como `GROQ_API_KEY`, `GROQ_MODEL`, `BREVO_API_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`, las variables `R2_*`, `SENTRY_DSN` y `CRON_SECRET_TOKEN`.

3. Aplicá las migraciones:

```bash
uv run alembic upgrade head
```

4. Iniciá la aplicación:

```bash
uv run uvicorn app.main:app --reload
```

La aplicación estará disponible en `http://localhost:8000`.

## Gateway opcional

El gateway de Express redirige los hosts externos al dominio canónico y funciona como proxy hacia el backend.

```bash
cd gateway
pnpm install
BACKEND_URL=http://localhost:8000 pnpm start
```

## Pruebas y calidad

Las pruebas requieren PostgreSQL y `DATABASE_URL`.

```bash
uv run alembic upgrade head
uv run ruff format --check .
uv run ruff check .
uv run pytest -v -m "not brevo"
```

Para ejecutar también las pruebas marcadas como `brevo`:

```bash
uv run pytest -v
```

Las pruebas del gateway se ejecutan con Node.js:

```bash
cd gateway
pnpm test
```

## Despliegue

El backend incluye un `Dockerfile` basado en Python 3.12. Al iniciar el contenedor aplica las migraciones de Alembic y levanta Uvicorn en el puerto `8080`.

Más detalles sobre el modelo de datos están disponibles en [DATABASE.md](DATABASE.md) y la estructura completa del repositorio en [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md).

## Contribuir

Las contribuciones son bienvenidas. Consultá las [Guías de Contribución](CONTRIBUTING.md) antes de enviar cambios.

## Licencia

Este proyecto está licenciado bajo la [Licencia MIT](LICENSE).
