# video-scripter

Guiones de vídeo en **español de España**, con markup de secciones y briefs de clip.

## Skill

La skill del agente está en [`.agents/skills/guion-video/`](.agents/skills/guion-video/) (convención portable; Cursor también carga `.cursor/skills/`).

Menciónala como `guion-video`, con `/guion-video`, o pide un guion de vídeo en este proyecto.

Por defecto asume formato **16:9 1080p** y pregunta marca/canal, CTA y formato si hace falta. **No genera vídeo**: solo guion y descripciones para buscar o producir clips en otro flujo.

## Guiones

Los guiones van en markdown con etiquetas (`b-roll`, `talking-head`, `explicacion`, etc.). En b-roll y explicación, un fence `descripcion` describe el clip visual; un fence `texto` lleva la narración copiable.
