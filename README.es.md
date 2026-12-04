# Harncraft

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

**Mejores harnesses. Mejores agentes.**

Transforma el conocimiento humano en flujos de trabajo de IA fiables y portables. Harncraft es un constructor de harnesses de código abierto, independiente del proveedor, para Claude Code y Codex. Aporta tus documentos, describe tu objetivo y deja que el agente de IA que ya utilizas diseñe el harness más pequeño que resulte útil.

## Inicio rápido — copia, pega y describe

Abre tu proyecto en Claude Code o Codex. Copia el siguiente texto y pégalo en el chat del agente:

> Quiero crear un harness con Harncraft en mi proyecto actual. Lee https://github.com/lucas-explica/harncraft/blob/main/BOOTSTRAP.md y sigue su protocolo. Si es necesario, obtén el repositorio en un directorio temporal, revisa el código fuente antes de ejecutarlo y no sobrescribas mis archivos existentes. Proporcionaré el objetivo y los documentos. Investiga antes de preguntar, toma decisiones seguras y reversibles de forma autónoma y pregunta únicamente cuando haya una incertidumbre relevante o una aprobación obligatoria. Admite Claude Code y Codex de forma predeterminada.

Después, describe lo que necesitas o adjunta tus documentos. El agente se encarga del descubrimiento, la aclaración, la especificación, la instalación y la verificación. Utiliza tu idioma, sin imponer una entrevista fija. Si no puede acceder a GitHub, descarga el repositorio e indícale el archivo `BOOTSTRAP.md` local. Revisa el repositorio y, preferiblemente, fija una versión o un commit de confianza antes de ejecutar el código. Se requiere Node.js 20 o superior; la CLI en sí no necesita una clave de API, `npm install` ni una cuenta de servicio. Siguen aplicándose las condiciones de acceso y los límites de tu plan y herramienta de IA. **La URL de GitHub es la ubicación prevista para la publicación; el paquete inicial de código fuente debe publicarse allí para que funcione este inicio rápido.**

## Eficiencia operativa — Lean por defecto

Harncraft minimiza el trabajo, no solo la longitud de las respuestas. Inspirado en [Ponytail](https://github.com/DietrichGebert/ponytail), prioriza la reutilización, las funciones nativas, los cambios pequeños y completos, las lecturas específicas y las comprobaciones deterministas locales. No requiere otro plugin ni una clave de API. El perfil predeterminado `lean` recomienda especialistas opcionales solo en etapas complejas; las revisiones obligatorias, los criterios de aceptación y las aprobaciones humanas permanecen intactos. `balanced` y `deep` permiten más delegaciones discrecionales.

Usa `node .harncraft/runtime.mjs context` para la etapa actual, `status --compact` para el progreso, `preflight` para comprobaciones sin modificar el estado y `efficiency` para diagnosticar el tamaño del contexto local. Para el historial completo, usa `status`. Ejecuta `npm run benchmark -- --efficiency` para planificar la comparación emparejada de perfiles; añade `--live` solo cuando estés dispuesto a consumir la cuota del agente. No se promete un porcentaje fijo de ahorro. Consulta [eficiencia operativa](docs/efficiency.md).

## ¿Qué está implementado en la v0.3?

- Descubrimiento, aclaración y diseño de un harness mínimo, dirigidos por el agente mediante el protocolo de inicialización.
- Especificación JSON canónica, reglas trazables, autonomía, skills portables y subagentes especializados nativos para Claude Code y Codex.
- CLI local sin dependencias externas: compilación en modo de simulación (dry-run), detección de colisiones, conservación de instrucciones y configuraciones existentes, hashes y verificación.
- Hooks nativos `PreToolUse` y `SessionStart` (activación mediante la especificación; habilitados de forma predeterminada para nuevos destinos nativos inicializados). Protegen frente a escrituras explícitas en artefactos protegidos, comandos de shell claramente peligrosos y comandos de control reservados al usuario. No hay elevación de permisos.
- Estado persistente de las tareas, aprobaciones vinculadas a artefactos verificados, límite de reintentos tras fallos de verificación y detección de cambios en artefactos previamente aprobados.
- Propuestas automáticas de evolución basadas en evidencias, al finalizar una tarea o agotar los reintentos, a partir de fallos recurrentes de verificación y comentarios explícitos; hashes de las propuestas y aplicación controlada por el usuario.
- Ejecutor de benchmarks con CLI reales: comparación por pares entre ejecuciones sin y con harness, tareas sintéticas, evaluación independiente de artefactos, duración y estado del proceso. Ejecútalo solo en proyectos sintéticos, fiables y desechables; utiliza tu agente autenticado y puede consumir tu cuota.

El runtime es cooperativo, no una barrera de seguridad. Los hooks deben estar habilitados y autorizados en el agente anfitrión; los scripts de shell arbitrarios, las llamadas MCP, las vías alternativas de herramientas y el acceso directo al sistema de archivos pueden eludir las heurísticas. Codex hereda el sandbox y los permisos del agente principal; las instrucciones de solo lectura no constituyen una barrera de acceso estricta en ese entorno. No hay escalamiento automático ni planificador en segundo plano. El razonamiento semántico sigue a cargo del agente anfitrión. Consulta [seguridad y evolución](docs/security-evolution.md) y [benchmarks](benchmarks/README.md).

## Desarrollo local / configuración manual

```sh
node bin/harncraft.mjs init --root /path/to/project
# Pide a tu agente que complete /path/to/project/.harncraft/spec.json
node bin/harncraft.mjs validate --root /path/to/project
node bin/harncraft.mjs compile --root /path/to/project
node bin/harncraft.mjs compile --apply --root /path/to/project
node bin/harncraft.mjs verify --root /path/to/project
npm test
```

Ejemplo: `examples/research.json` es una especificación canónica sintética y válida. Cópiala en `.harncraft/spec.json` de un proyecto temporal para probar el compilador. Nunca utilices material privado de usuarios como datos públicos de prueba.

En un proyecto compilado, pide a tu agente: «Ejecuta esta tarea utilizando Harncraft: [tarea]». La guía generada explica cómo iniciar, completar, reanudar y verificar las etapas. Cuando sea necesaria una aprobación explícita, ejecuta personalmente `node .harncraft/runtime.mjs approve --step STEP_ID`. El comando `node .harncraft/runtime.mjs status` muestra la tarea actual. Para iniciar una nueva tarea, la anterior debe haber finalizado. Una verificación fallida incrementa el contador de reintentos; el usuario puede reiniciar una etapa bloqueada con `retry --step ID`. Después de completar una ejecución, `evolve` propone mejoras; revisa la propuesta antes de ejecutar personalmente `evolve-apply`. Reinicia o recarga el agente anfitrión y revisa los hooks nativos antes de depender de ellos. Revisa los archivos generados antes de hacer commit; no incluyas accidentalmente datos privados ni registros operativos.

## Arquitectura

Intención humana → descubrimiento → aclaración → especificación canónica → compilador → instrucciones nativas de los agentes + skills → runtime cooperativo → evidencias y aprobación.

La especificación canónica pertenece al usuario. Los adaptadores de plataforma la convierten a formatos nativos sin debilitar las reglas de forma silenciosa. El runtime utiliza archivos locales y verificaciones integradas. Consulta la [especificación](docs/specification.md) y la [hoja de ruta](docs/roadmap.md).

## Cómo contribuir

Ejecuta `npm test`. Añade pruebas de regresión para las salidas de los adaptadores, los conflictos y los cambios en los flujos de trabajo. Mantén el núcleo sin dependencias externas, salvo cuando una dependencia aporte un beneficio concreto. Prioriza la complejidad mínima, la portabilidad y la autonomía que aporta valor. Las pull requests son bienvenidas.

Licencia: Apache-2.0.
