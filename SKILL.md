---
name: ropilot-animation-vfx-sync
description: Sincronización de animación, efectos y audio en Roblox
---
# Sincronización de animación, efectos y audio en Roblox

## Entorno y seguridad
Usa únicamente herramientas autorizadas de Ropilot y su carpeta de trabajo. Revisa código, dependencias y permisos antes de ejecutar; no asumas acceso a terminal, red ni disco general. No instales paquetes sin autorización. No declares una prueba aprobada sin evidencia. Trabaja con recursos propios o autorizados.
## Flujo
1. Coordina las skills animation-master y vfx-master. Establece una línea temporal común en segundos y fotogramas a 60 FPS.
2. Define marcadores semánticos para inicio, evento visual, audio y final. Vincula los efectos a marcadores de animación cuando sea viable; gestiona cancelación, repetición y limpieza.
3. Si el usuario aporta Anim and VFX, revisa Effects/README.txt y Skill/animforge/README.md. Importa el modelo original únicamente con autorización. No mezcles las dos versiones de AnimForge.
4. Prueba reproducción normal, cambios de velocidad, interrupciones y repeticiones. Comprueba que audio y VFX no se duplican y que se liberan recursos.
5. Entrega tabla de marcadores, archivos editables y resultados de pruebas. Registra cualquier herramienta o dependencia no disponible.
