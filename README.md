# Portfolio - Franco Guanes

Sitio web portfolio personal, construido con HTML, CSS y JavaScript puro (sin frameworks ni dependencias).

🔗 **Sitio publicado:** https://guanesfranco.github.io/portfolio/

## Secciones

| Sección | Contenido |
|---|---|
| Sobre mí | Perfil, recorrido en fintech, formación en UNAJ, foco en IA y contacto |
| Experiencia | Reba Compañía Financiera (jun. 2021 – ene. 2025), dividida en desarrollo backend y análisis funcional |
| Proyectos | ProTraining, Asistente de Empleo con IA, SubastaYa, TenisAhora y Gutti |
| Habilidades | Lenguajes, bases de datos, arquitectura, IA y automatización, DevOps, testing y fintech |
| Educación | Ingeniería Informática (UNAJ) y Técnico en Programación |
| Cursos | Certificaciones con imágenes de los certificados |
| Contacto | WhatsApp, email, GitHub y LinkedIn |

## Proyectos destacados

- **ProTraining** — 5 microservicios .NET 8 con PostgreSQL por servicio, YARP, JWT, multi-tenant y microservicio Asistente (IA) conectado por MCP, privacidad Zero-PII, fallback en cadena (OpenAI → Gemini → reglas en C#) y worker nocturno de fatiga → [ProTrainingUNAJ](https://github.com/ProTrainingUNAJ)
- **Asistente de Empleo con IA** — pipeline diario en GitHub Actions a costo $0 con Python, SQLite, Gemini API + Pydantic, referencias salariales de Salancy, compilación de CV ATS en Typst y decisión Human-in-the-Loop vía Telegram
- **SubastaYa** — subastas en tiempo real con .NET 8, SignalR/WebSockets, React y PostgreSQL, escrow, anti-sniping, background workers y tests de concurrencia → [GuanesFranco/SubastaYa](https://github.com/GuanesFranco/SubastaYa)
- **TenisAhora** — gestión de turnos y reservas para clubes deportivos (C#, JavaScript, Docker y JWT), modelado relacional y panel de autogestión → [GuanesFranco/TenisAhora](https://github.com/GuanesFranco/TenisAhora)
- **Gutti** — pedidos, stock y ventas en Java, Spring Boot, JPA/Hibernate y PostgreSQL bajo Scrum, con diagramas UML y pruebas unitarias → [GuanesFranco/Gutti](https://github.com/GuanesFranco/Gutti)

## Estructura

```
├── index.html      # Contenido y estructura del sitio
├── style.css       # Estilos (incluye grilla de proyectos destacados y responsive)
├── script.js       # Menú móvil, navegación activa y año dinámico del footer
├── images/         # Certificados
└── README.md
```

## Cómo verlo localmente

Solo abrí `index.html` en el navegador (doble click), o usá una extensión como "Live Server" en VS Code.

## Despliegue en GitHub Pages

El sitio se publica desde la rama `main`, carpeta `/ (root)`.

```bash
git add index.html style.css script.js README.md
git commit -m "feat: actualizar proyectos y mejorar diseño del portfolio"
git push origin main
```

En un par de minutos GitHub Pages reconstruye el sitio automáticamente.

## Contacto directo desde el sitio

- Botón de WhatsApp: enlaza a `https://wa.me/5491156613138`
- Botón de GitHub: enlaza a `https://github.com/GuanesFranco`
- Botón de LinkedIn: enlaza a `https://www.linkedin.com/in/francoguanes/`
