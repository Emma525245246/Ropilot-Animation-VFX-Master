---
name: ropilot-animation-master
description: Animación editable R6/R15 en Blender y Roblox Studio
---
# Animación editable R6/R15 en Blender y Roblox Studio

## Entorno y seguridad
Usa únicamente herramientas autorizadas de Ropilot y su carpeta de trabajo. Revisa código, dependencias y permisos antes de ejecutar; no asumas acceso a terminal, red ni disco general. No instales paquetes sin autorización. No declares una prueba aprobada sin evidencia. Trabaja con recursos propios o autorizados.
## Flujo
1. Identifica rig, articulaciones, duración, bucle, desplazamiento y estilo. Conserva una copia del rig.
2. Configura Blender a 60 FPS (fps_base=1). Define poses clave y curvas; conserva acciones editables. Diseña anticipación, aceleración, frenado, equilibrio, arcos y movimiento secundario. Evita interpolación uniforme para todo.
3. Ajusta R6 y R15 por separado según sus articulaciones. Verifica contacto de pies, orientación, límites y continuidad de bucles. No confundas muestreo temporal con FPS de render.
4. Si el usuario adjunta Adams Animation Kit o Anim and VFX, inspecciona START_HERE, Skill/animforge/SKILL.md, README y dependencias. Usa una sola versión de AnimForge por proyecto; no mezcles módulos. Comprueba si puedes ejecutar su CLI; si no, usa herramientas nativas y declara la diferencia.
5. Importa animación en Studio con el rig correcto, Animator y prioridades adecuadas. Prueba transiciones y reproducción. Entrega acción editable y exportación compatible, con duración, rig, tasa de muestreo y evidencia visual.
## Criterios
Sin saltos involuntarios, deslizamientos visibles ni discontinuidades de bucle. Revisa a velocidad normal y lenta, desde dos ángulos. La línea temporal de 60 FPS no garantiza fluidez: valida el movimiento y no solo el número.
