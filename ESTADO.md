# ESTADO — admi-project-assistant

> Una página, al **2026-12-29**. Hallazgos, conexiones y decisiones completas: `traspasos/historial-estado.md`.

## Qué es
Plataforma de estudio del ramo Administración de Proyectos: Carta Gantt, CPM, 25 flashcards, simulador de 15 preguntas y resumen de la PP1.
React + Vite + Tailwind 3, sin backend. **No es Admi**, el producto. Terminado para la PP1 y sin actividad de código desde el 21-04-2026.

## Dónde vive
- Local: `~/Cariolaspace/Vectium/catalogo/admi-project-assistant`. La app está en `admi-platform/app`.
- GitHub: `CariolaFlex/admi-project-assistant`, **público**. Un push a `main` publica solo.
- Vercel: `admi-project-assistant.vercel.app`, equipo `andres-cariolas-projects`, sin variables. Si se mueve de equipo, transferir y no recrear.

```bash
cd admi-platform/app && npm install && npm run dev
```

## Pendientes, ninguno urgente
- Los enlaces directos (`/gantt`, `/cpm`…) daban 404 al 12-11: falta `admi-platform/app/vercel.json` con la reescritura a `/`.
- Decidir si sigue público y en el catálogo, o se archiva.
- Mejoras anotadas en `admi-platform/app/CONTEXT.md`: solo si vuelve el ramo.
