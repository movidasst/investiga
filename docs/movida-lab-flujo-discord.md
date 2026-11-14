# Movida LAB — Flujo de propuestas desde Discord

## Estado de la integración

- GitHub → Discord: notificaciones de Issues mediante webhook (configurado manualmente en el servidor).
- Discord → GitHub: **no automatizado todavía**. El webhook saliente de GitHub no permite crear Issues desde mensajes de Discord.
- No incluir tokens de Discord, URLs de webhooks ni datos personales en este repositorio.

## Recepción y aprobación

1. La comunidad publica una idea en el foro de Discord `#ideas-y-necesidades`.
2. La persona responsable revisa duplicados, alcance, privacidad, riesgos y viabilidad técnica.
3. Solo si la propuesta se aprueba, se crea una incidencia usando la [plantilla Movida LAB](https://github.com/movidasst/investiga/issues/new/choose), con etiqueta `movida-lab` y enlace a la discusión original.
4. GitHub notifica al canal `#github-avisos` mediante el webhook ya configurado.
5. La incidencia se actualiza durante el desarrollo y se cierra tras comprobar el resultado.

## Próxima automatización (requiere autorización en Discord)

Desarrollar un bot de Discord con un comando de moderación como `/aprobar-propuesta`. Debe comprobar roles autorizados, mostrar una vista previa y solicitar confirmación antes de crear la incidencia. Usar un servicio backend con credenciales guardadas como secretos; aplicar controles de duplicados, límites de uso y registro de auditoría. Nunca crear Issues automáticamente a partir de cualquier mensaje de usuarios.

## Primera prueba

Proyecto piloto: MAC — Árbol de Causas. No alterar el código de la aplicación para habilitar este flujo.
