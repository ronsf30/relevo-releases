<picture><source media="(prefers-color-scheme: dark)" srcset="marca-oscura.svg"><img src="marca.svg" alt="Relevo" width="320"></picture>

# Relevo

Aplicación de Windows que convierte los chats de trabajo en documentos cortos y al día: qué se decidió, quién se comprometió a qué y qué sigue esperando respuesta.

![Pantalla principal con datos de ejemplo](captura-hoy.png)

*Las capturas usan un equipo y unos proyectos inventados.*

## Cómo funciona

1. **Lee.** Un lector guarda en tu PC los mensajes de los chats que elijas. Solo lee: no puede enviar, borrar ni marcar como leído.
2. **Filtra.** Antes de que nada salga del PC se quitan claves, correos, teléfonos, frases sobre dinero y temas personales. El filtro reduce el riesgo, pero no garantiza que lo detecte todo.
3. **Extrae.** Claude Haiku saca hechos de los mensajes nuevos. Cada hecho debe citar los mensajes que lo prueban; si no cita ninguno real, se descarta.
4. **Redacta.** Claude Sonnet cambia en cada documento solo lo que esos hechos cambian. Cada dato termina con quién lo dijo y cuándo.
5. **Apruebas.** El resultado es un borrador con los cambios marcados. Nada se da por bueno hasta que lo apruebas.

![Un documento con los cambios marcados](captura-contextos.png)

## Qué controlas

- **El gasto:** hay un tope mensual, y antes de actualizar a mano ves el costo máximo.
- **Las voces:** ninguna se transcribe sin tu permiso. Las que autorices se envían completas a Google mediante Agy.
- **Los chats:** solo se leen los que agregues.

## Qué sale de tu PC

| Dato | A dónde |
|---|---|
| Mensajes filtrados de los chats elegidos | API de Claude, de Anthropic, con tu clave |
| Voces que autorices, sin filtrar | Google, mediante Agy |
| Contextos, base de mensajes y claves | Se quedan en tu PC |

## Antes de instalarla

- **Todavía no funciona sola en un PC nuevo.** El instalador trae el panel y el motor que redacta. El lector de WhatsApp y la actualización diaria se configuran aparte y no están incluidos.
- El lector de WhatsApp no es oficial. WhatsApp puede suspender un número por usar programas así.
- Avisa a las personas de esos chats de que sus mensajes se procesan con IA.
- El instalador no tiene firma digital, y Windows puede mostrar un aviso.

## Actualizaciones

La app busca versiones nuevas en este repositorio, las prepara y ofrece instalarlas. Si no pulsas el botón, se instalan al cerrarla.
