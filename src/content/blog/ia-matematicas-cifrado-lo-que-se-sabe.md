---
title: 'La IA está resolviendo problemas matemáticos históricos. ¿Debe preocuparte tu contraseña?'
draft: true
description: 'Hay rumores de una bomba sobre criptografía en los laboratorios de IA. Lo que está comprobado, lo que está pendiente y lo que, de momento, es solo rumor.'
pubDate: 2026-11-30
updatedDate: ''
heroImage: ../../assets/og-ia-matematicas-cifrado.png
fuente: Scott Aaronson (Shtetl-Optimized)
urlFuente: https://scottaaronson.blog/?p=10387
---

En agosto contaba que [Astra, de OpenAI, había resuelto o avanzado problemas matemáticos abiertos durante décadas](/blog/openai-astra-matematicas). Noviembre ha subido la apuesta, y The Guardian ya se pregunta si la IA podría romper el cifrado, las matemáticas que protegen tu banco, tus mensajes y los secretos de los gobiernos.

Antes de asustarse, conviene separar tres cajones. Y aviso: esta historia se mueve deprisa y puede haber cambiado cuando leas esto.

**1. Lo anunciado y comprobado por máquina**

- **La hipótesis de Riemann.** El matemático Levent Alpöge anunció el 20 de noviembre una demostración hallada con Claude. Según las fuentes consultadas, los responsables de **Lean** (un lenguaje que revisa demostraciones paso a paso) la han certificado en su versión clásica. No he encontrado todavía una valoración de consenso de la comunidad matemática.
- **VP≠VNP.** Anthropic y OpenAI publicaron el 23 de noviembre sendas demostraciones de esta conjetura, planteada en los años 70, con certificado en Lean. El informático teórico Scott Aaronson les da mucha credibilidad. Otras fuentes recuerdan que falta que matemáticos independientes confirmen que prueban exactamente la conjetura tal como se formuló.

Y lo importante: ninguna de las dos rompe tu cifrado. El propio Aaronson escribió que probablemente ni Riemann ni VP≠VNP tengan **implicaciones directas en tu vida diaria**.

**2. Lo que es rumor (o casi)**

Aquí entra la "bomba". El 25 de noviembre, Aaronson escribió que estaba "prácticamente seguro, por múltiples fuentes fiables", de que los laboratorios guardan uno o más bombazos en este terreno, aunque mucho menos seguro de en qué consisten, y que no quería difundir rumores sin verificar. También escribió que, en ese terreno, algunos algoritmos acabarán rompiendo sistemas de cifrado hoy en uso.

Dos días después precisó: tiene información concreta de que pronto se publicará un avance importante en **criptoanálisis teórico** que **no supondrá un peligro inminente para ningún sistema de cifrado en uso**. Circulan rumores de hallazgos que sí lo serían, pero dice no tener información concreta sobre ellos. Él no ha visto los detalles, y **ningún laboratorio ha publicado nada que rompa el cifrado**.

**3. Lo que dicen las instituciones**

El gobernador del Banco de Inglaterra, Andrew Bailey, dijo al Financial Times, según recogen varios medios, que los desarrolladores hacen bien en ser cautos antes de publicar sus últimos modelos, y no contestó ni sí ni no a si alguno puede romper el cifrado. Ojo con algunos titulares: en los pasajes comprobados del informe oficial del banco (26 de noviembre), la amenaza a la criptografía se atribuye a la **computación cuántica**, no a la IA. Es un informe enorme y no se ha podido revisar entero, pero ahí no aparece que ninguna IA haya roto nada.

**No es lo mismo encontrar fallos que romper el cifrado**

Que modelos como [Mythos encuentren agujeros en el código](/blog/glasswing-ia-ciberseguridad) es, según explica The Guardian, como cazar faltas de ortografía en el idioma de los ordenadores. Romper el cifrado es otra liga: requiere un descubrimiento matemático nuevo. El cifrado se basa en problemas que, según creemos, ningún ordenador puede resolver en un tiempo razonable. Demostrar que de verdad son difíciles es otra cosa: Aaronson recuerda que P≠NP, todavía sin probar, sería necesario para la criptografía basada en problemas difíciles, pero no suficiente.

El escenario extremo que plantea el periódico es que alguien lea de golpe transferencias bancarias o mensajes oficiales, incluidos antiguos que se hubieran guardado cifrados. Pero depende de qué se descubra, de si los nuevos métodos aguantan y de si el algoritmo es siquiera practicable.

**¿Y tu contraseña?**

Con lo publicado hoy, no hay motivo demostrado para cambiar nada por esta noticia. Lo sensato sigue siendo lo de siempre: contraseñas distintas, un gestor y verificación en dos pasos. Y atentos a lo que salga: un grupo de 21 expertos en criptografía ha anunciado un comunicado aún sin publicar, sin decir si va de IA. Cuando alguien enseñe la demostración, hablamos. Hasta entonces, nadie ha demostrado que el cifrado haya caído. Lo único que se ha disparado, de momento, es el volumen de los rumores.

Fuentes:

- [Scott Aaronson, "Every call" (27 nov.)](https://scottaaronson.blog/?p=10387)
- [Scott Aaronson, sobre los bombazos (25 nov.)](https://scottaaronson.blog/?p=10379)
- [Informe de Estabilidad Financiera, Banco de Inglaterra (nov. 2026)](https://www.bankofengland.co.uk/financial-stability-report/2026/november-2026)
- [Sobre el panel de 21 criptógrafos (The Decoder)](https://the-decoder.com/a-21-member-cryptography-panel-is-preparing-a-statement-as-signs-mount-that-ai-labs-cracked-a-theoretical-barrier)
