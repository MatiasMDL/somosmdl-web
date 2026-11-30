---
title: "Google une su etiqueta con Tag Manager: qué revisar antes de enero de 2027 para seguir midiendo tus anuncios"
description: "Google convierte cada etiqueta de Google en un contenedor de Tag Manager y en enero de 2027 actualiza las instalaciones no admitidas. Cómo revisar tu web."
date: 2026-11-30
category: Publicidad digital
service: /servicios/google-ads/
tldr: "Google está unificando su etiqueta (la que mide las conversiones de Google Ads y las visitas de Analytics) con Google Tag Manager. Para la mayoría de las webs no cambia nada en la práctica, pero las instalaciones que Google considera no admitidas reciben una actualización automática en enero de 2027 y pueden cambiar su comportamiento. Conviene revisar ahora cómo está instalada la etiqueta en tu web para no tener sorpresas en la medición de tus anuncios."
portada:
  frase: "Si no medís bien, invertís a ciegas"
  escena: "¿Mis conversiones de Google Ads se cuentan bien?"
  motivo: buscador
figuras:
  - tipo: dato
    dato: "Enero 2027"
    texto: "es cuando Google actualiza en forma automática las instalaciones de su etiqueta que considera no admitidas. Recomienda corregirlas antes."
    fuente: "Notas de versión de Google Tag Manager, 17 de noviembre de 2026"
  - tipo: comparacion
    titulo: "Cómo saber si tu instalación está bien"
    columnas: ["Instalación correcta", "Instalación no admitida"]
    filas:
      - ["Código gtag.js con un ID que empieza con G- o AW-", "Código de Tag Manager (gtm.js) con un ID G-, AW- o DC"]
      - ["O código de Tag Manager con un ID GTM-", "Comandos gtag config sueltos junto al código de Tag Manager"]
      - ["Las solicitudes van a googletagmanager.com/gtag/js", "Las solicitudes van a gtm.js con un ID que no es GTM-"]
      - ["No hace falta tocar nada", "Corregir antes de enero de 2027"]
  - tipo: pasos
    titulo: "Cómo revisar la etiqueta de Google en tu web"
    pasos:
      - "Entrá a tagassistant.google.com y agregá tu dominio"
      - "Mirá qué etiquetas de Google encuentra y con qué ID"
      - "Revisá si te llegó un mail de Google sobre instalación no admitida"
      - "Si es no admitida, reemplazá el código por el estándar"
      - "Probá que las conversiones se sigan registrando"
sources:
  - title: "Notas de versión de Google Tag Manager (Ayuda de Google Tag Manager)"
    url: https://support.google.com/tagmanager/answer/4620708?hl=en
  - title: "Unificación de la etiqueta de Google y Tag Manager (Ayuda de Google Tag Manager)"
    url: https://support.google.com/tagmanager/answer/17079602?hl=en
  - title: "Set up your Google tag installation correctly for gtag.js (Google)"
    url: https://support.google.com/tagmanager/answer/17231523?hl=en
  - title: "Optimize your Google Tag Manager container (Google)"
    url: https://support.google.com/analytics/answer/16659369
  - title: "Google Tag Manager unification (Search Engine Roundtable)"
    url: https://www.seroundtable.com/google-tag-manager-unification-42562.html
---

Sí, Google está cambiando cómo funciona la etiqueta que mide tus anuncios. Cada etiqueta de Google, la que registra las conversiones de Google Ads y las visitas de Google Analytics, pasa a ser un contenedor de Google Tag Manager. Para la mayoría de las webs no cambia nada en la práctica. Pero según las notas de versión que Google publicó el 17 de noviembre de 2026, las instalaciones que considera no admitidas van a recibir una actualización automática en enero de 2027, y Google recomienda corregirlas antes. Si invertís en Google Ads, vale la pena revisar ahora cómo está instalada la etiqueta en tu web.

## ¿Qué es la etiqueta de Google?

Es un pedazo de código que va en todas las páginas de tu web. Le avisa a Google cuando alguien entra, cuando completa un formulario, cuando hace clic en WhatsApp o cuando compra. Con esos datos, Google Ads sabe qué anuncios traen resultados y optimiza las campañas. Sin una medición correcta, la campaña aprende mal y el presupuesto se va a donde no conviene.

Hasta ahora había dos caminos para instalarla: la etiqueta de Google sola (gtag.js) o Google Tag Manager, una herramienta para manejar varias etiquetas desde un panel. Google las está unificando.

## ¿Qué cambia?

Según la ayuda de Google, cada etiqueta de Google se convierte en un contenedor de Tag Manager. Las webs que usaban solo la etiqueta ganan las herramientas de Tag Manager para configurar, depurar y volver a versiones anteriores. Google aclara que la actualización "no va a cambiar el comportamiento en la página" de las etiquetas, y que los eventos y activadores configurados se mantienen.

Google también aclara que optimizar un contenedor de Tag Manager existente es opcional: "no se harán cambios automáticamente", y cada uno elige si adopta la nueva configuración.

![Dato: en enero de 2027 Google actualiza las instalaciones no admitidas](/img/blog/google-tag-manager-unificacion-enero-2027-1.jpg "Para el resto de las webs, el cambio no exige acción inmediata.")

La excepción son las instalaciones no admitidas. Para esas, la nota de versión dice que van a recibir la actualización en enero de 2027, y que se aconseja ajustar la configuración antes.

## ¿Qué es una instalación no admitida?

Google la define con precisión: es cuando una web usa el código de Tag Manager (el que carga gtm.js) pero con un ID de la etiqueta de Google, que empieza con G-, AW- o DC, en lugar de un ID de Tag Manager, que empieza con GTM-. Suele aparecer junto con comandos gtag config sueltos.

Según Google, las webs con esta configuración "pueden experimentar cambios inesperados en el comportamiento de sus etiquetas". Google no dice que se pierdan datos, pero tampoco explica qué cambios pueden ocurrir. Por eso conviene revisarlo antes y no después.

![Comparación: instalación correcta e instalación no admitida](/img/blog/google-tag-manager-unificacion-enero-2027-2.jpg "La diferencia está en qué código se usa y con qué ID.")

Este tipo de instalación suele aparecer en webs que pasaron por varias manos: un diseñador pegó un código, una agencia agregó otro, un plugin sumó un tercero. Google avisó por mail a los usuarios con contenedores no admitidos, así que también conviene revisar la casilla de la cuenta de Google con la que se maneja Google Ads o Analytics.

> Una campaña es tan buena como su medición. Si la etiqueta falla, la campaña optimiza a ciegas.

## ¿Cómo reviso mi web?

![Pasos para revisar la etiqueta de Google en tu web](/img/blog/google-tag-manager-unificacion-enero-2027-3.jpg "Una revisión que lleva unos minutos.")

Google propone varias formas. La más simple, sin tocar código:

1. **Usá Tag Assistant.** Entrá a tagassistant.google.com, agregá tu dominio y mirá la sección de etiquetas de Google encontradas. Ahí ves qué ID usa tu web.
2. **Mirá cómo carga.** Si sabés usar las herramientas de desarrollador de Chrome, en la pestaña Red las solicitudes deberían ir a googletagmanager.com/gtag/js. Si van a gtm.js con un ID G- o AW-, es una instalación no admitida.
3. **Revisá tu correo.** Si Google te mandó un aviso sobre instalación no admitida, tenés que corregirla.
4. **Corregí el código.** Según Google, hay dos caminos. Si usás solo la etiqueta, reemplazá todo por el código estándar de gtag.js con tu ID, justo después de la apertura del head, en todas las páginas. Si también usás Tag Manager para otras cosas, mantené su código pero con tu ID GTM-.
5. **Probá las conversiones.** Después del cambio, hacé una prueba real: completá un formulario o tocá el botón de WhatsApp y verificá que la conversión aparezca en Google Ads.

Si tu web la maneja otra persona, pasale esta nota. Es un cambio técnico chico, pero el que lo hace tiene que entender qué está tocando.

## ¿Hay algo más para revisar?

Sí, un detalle que Google publicó en octubre. Los comandos gtag config ahora aparecen como eventos en la capa de datos. Si tu contenedor de Tag Manager tiene activadores que responden a cualquier evento personalizado, algunas etiquetas podrían dispararse de más. Si ves conversiones duplicadas o números raros desde octubre, este puede ser el motivo.

| Si tu web tiene | Qué hacer |
| --- | --- |
| Solo gtag.js con ID G- o AW- | Nada urgente, está bien instalada |
| Tag Manager con ID GTM- | Nada urgente; podés optimizar el contenedor cuando quieras |
| Tag Manager con ID G- o AW- | Corregir antes de enero de 2027 |
| Conversiones duplicadas desde octubre | Revisar los activadores de eventos personalizados |

## En resumen

Google une su etiqueta con Tag Manager, y para la mayoría de las webs no hay que hacer nada. Pero las instalaciones no admitidas cambian en enero de 2027, y si medís tus anuncios con una de ellas, conviene corregirla antes. Una revisión de unos minutos con Tag Assistant te dice dónde estás parado. Si querés que revisemos juntos la medición de tus campañas de Google Ads, escribinos.
