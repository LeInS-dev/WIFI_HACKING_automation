# Oficina de Inteligencia — Agentes

Repositorio base para el desarrollo de agentes de la oficina de inteligencia.

## Estado

Repositorio limpio, listo para construir. La estructura y los agentes se
definirán a continuación.

## Estructura propuesta

```
agents/        # Definiciones e implementaciones de cada agente
shared/        # Utilidades y componentes comunes
config/        # Configuración (claves vía variables de entorno, nunca en el repo)
docs/          # Documentación de diseño y operación
```

## Convenciones

- No se versionan secretos, credenciales ni claves de API. Usar variables de
  entorno y archivos `.env` locales (ignorados por git).
- Cada agente vive en su propio directorio bajo `agents/` con su README.
