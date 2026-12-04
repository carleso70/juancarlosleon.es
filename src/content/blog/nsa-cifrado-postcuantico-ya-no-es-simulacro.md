---
title: '"Ya no es un simulacro": la NSA y las grandes tecnológicas piden cambiar el cifrado'
draft: true
description: La agencia de seguridad estadounidense avisa de que la IA ha hecho descubrimientos que afectan a parte del cifrado en uso. No dice cuáles ni ve una amenaza inmediata, pero pide darse prisa.
pubDate: 2026-12-04
updatedDate: ''
heroImage: ''
fuente: The Guardian
urlFuente: https://www.theguardian.com/technology/2026/dec/03/microsoft-google-apple-anthropic-open-ai-joint-statement-urge-to-switch-to-advanced-encryption
---

El lunes os contaba [lo que se sabía sobre la IA y el cifrado](/blog/ia-matematicas-cifrado-lo-que-se-sabe): mucho rumor y nada publicado que lo rompiera. Pues la semana no ha esperado.

**Qué ha pasado**

El miércoles 2 de diciembre, la **NSA**, la CISA y la oficina del director nacional de ciberseguridad de la Casa Blanca publicaron un comunicado: las compañías de IA de frontera estadounidenses les han revelado descubrimientos que afectan a la seguridad de **parte de la criptografía que usamos hoy**. La NSA lo acompañó de una guía de siete páginas para acelerar el salto a la **criptografía poscuántica**.

Al día siguiente, **Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI y Oracle** respaldaron la recomendación y pidieron migrar cuanto antes. El director de Cloudflare, Matthew Prince, lo resumió: "No estamos condenados", hay tiempo, pero **esto ya no es un simulacro**.

**Lo que no dicen**

- **Qué se ha descubierto.** El comunicado oficial no nombra ningún algoritmo.
- **Que esté roto ya.** Su valoración es que estos avances **no suponen una amenaza inmediata y generalizada**.
- **Cuáles están en el punto de mira.** El criptógrafo Filippo Valsorda deduce que P-256 y X25519, muy usados en internet, podrían estar rotos o bastante debilitados. Es su lectura entre líneas, según recoge VentureBeat. La NSA no lo ha confirmado.

**Lo que sí se ha enseñado**

El 30 de noviembre, Anthropic publicó resultados de un modelo interno de Claude sobre **retículos**, la base matemática de dos de los nuevos estándares poscuánticos (ML-KEM y ML-DSA). Sí, de los recambios. Es un ataque teórico, que además requiere un ordenador cuántico, y un panel de 21 criptógrafos concluye que **está muy lejos de comprometer esos estándares**. Que nadie salga corriendo, pero tampoco está de más saberlo.

**¿Por qué tanta prisa?**

Porque hay quien guarda hoy datos cifrados para abrirlos mañana. La NSA avisa de que los adversarios ya los están recopilando. Si tu secreto caduca el viernes, tranquilidad. Si tiene que seguir siendo secreto dentro de diez años, el reloj ya corre.

Los plazos, de momento, no se adelantan: el horizonte sigue entre finales de 2030 y 2031. El jefe técnico del centro de ciberseguridad británico (NCSC), Ollie Whitehouse, compara la tarea casi con la del **efecto 2000**: revisar prácticamente todo programa que se comunica por internet.

El bitcoin, que vive de la criptografía, se lo tomó a la tremenda: llegó a caer casi un **14 %**, su peor día en cuatro años según The Guardian.

**¿Y tú qué haces?**

Según Whitehouse, particulares y pequeñas empresas con sistemas estándar pueden confiar en que sus proveedores harán la actualización, y no deberían preocuparse por sus cuentas bancarias. Lo que está en tu mano es poco y aburrido: **actualizar móvil, ordenador y navegador**. Si en tu empresa hay desarrollos a medida o datos que deban protegerse muchos años, toca preguntar ya quién tiene el inventario de lo que se cifra y cómo. Si la respuesta es un silencio incómodo, ya tienes tarea para enero.

El lunes pedíamos que alguien enseñara algo. Lo gordo sigue sin enseñarse, pero quienes lo han visto se están moviendo. Y eso, en seguridad, suele ser motivo suficiente para no quedarse mirando.

Fuentes:

- [Comunicado conjunto sobre los avances criptográficos (CISA)](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- [Declaración de las tecnológicas (CNBC)](https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html)
- [La guía de la NSA y la lectura de Valsorda (VentureBeat)](https://venturebeat.com/security/nsa-cites-ai-discoveries-in-encryption-warning-as-a-cryptographer-says-the-threat-may-not-require-quantum-computers)
- [Resultados sobre retículos (repositorio de Anthropic)](https://github.com/anthropics/formal-math/tree/main/lattices)
- [Valoración del panel de criptógrafos (CIRG)](https://cirg.org/statements/1/)
