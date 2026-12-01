# MeSientoChill: roadmap

El plan completo del proyecto (estado, fases, piloto, precios, legal, eventos, textos y preguntas abiertas) se mantiene en un único documento:

**[Plan del proyecto MeSientoChill](https://claude.ai/artifact/JsXvNgLEfwFuPohp4GodNm)**

Copia descargable a 11 de noviembre de 2026: [docs/MeSientoChill_plan_de_proyecto_v03.docx](docs/MeSientoChill_plan_de_proyecto_v03.docx). Si cambia algo del plan, cámbialo en el documento, no aquí.

## Pendiente en el código

Lista técnica mínima; el orden y el contexto están en el documento.

- Horario real de los directos: crear las clases en Supabase y añadir las horas a Chillsi (`lib/chillsi.ts`, tema «horarios»).
- Stripe: alta de suscripción, cambio de plan con cobro, método de pago, baja y facturas (plan en `docs/STRIPE.md`).
- Eventos con reserva y cobro de la entrada con descuento según plan.
- Panel de Mónica: crear clases y subir vídeos desde la web.
- Marcar asistencia (`asistio` / `no_asistio`) tras cada clase.
- Recordatorios por email antes de cada clase.
- Biblioteca: filtros por duración, nivel y zona del cuerpo (hoy solo filtra por disciplina).
- Galería de eventos: pies de foto de las fotos 6 a 9 (`components/EventosGaleria.tsx`).
- Avisos por WhatsApp: activar cuando haya número (`docs/WHATSAPP.md`).
- Legal en la web: términos de la suscripción, política de cancelación y banner de cookies si hace falta. Los datos de la titular ya están completos (nombre, NIF, domicilio y email protegido).
- Publicar la web: `WEB_PUBLICA = true` en `lib/site.ts`.

## Pendiente fuera del código

- Supabase en plan gratuito: el proyecto se pausa tras unos días sin uso y entonces no funciona el acceso. Pasar a Pro antes de abrir la web.
- Emails de acceso (alta y recuperar contraseña): configurar Resend como SMTP en Supabase y traducir las plantillas al español.

## Hecho desde el 19 de noviembre de 2026

- Aviso legal y privacidad con los datos de la titular (Mónica Muñoz Garduño, NIF, domicilio en Zamora) y contacto por formulario.
- Sistema de diseño (`/design-system`): Fundamentos (color primitivo y semántico, contraste, tipografía, espaciado, rejilla, radios, sombras, movimiento, iconos y accesibilidad), iconos de disciplina descargables en `/iconos/`, estados de hover y foco, y cabecera fija.
- Sistema de diseño: Normas de uso (qué sí y qué no por color, tipografía, logotipo, componentes, textos e imágenes; `app/design-system/normas.ts`) y Voz y contenido (rasgos de la voz, tono según el momento, vocabulario, gramática y formato, textos de interfaz, antes y después y lista de comprobación; `app/design-system/voz.ts`).
- FAQ de lesiones: Mónica también pregunta por ellas en la primera entrevista.
- Foco visible en campos, chips y casillas; hover del chip seleccionado corregido.
- Figma: variables, estilos y librería de componentes con auto layout (página «Componentes»), y el dosier comercial.
