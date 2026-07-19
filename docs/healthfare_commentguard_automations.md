# CommentGuard Automation Setup for HealthFare

Built from analysis of 1,774 real comments (Apr 29 to Jul 18). Keywords include the actual misspellings your audience types. Create the automations in the order listed. If CommentGuard processes automations by priority, this order makes sure the specific ones fire before the general ones.

## Global settings for every REPLY automation below
- Reply to: **All comments (both hidden and visible)**. Your team hides many price comments, but the commenter still sees their own comment, and the private message still reaches them. You lose nothing and recover hidden leads.
- Action: **Reply**
- Send as private message: **ON** (this is the comment-to-DM combo, your highest converting move)
- Add mention: **ON** (personalizes the public reply)
- Send with a delay: **ON, random**. Instant identical replies across hundreds of ads is the clearest bot signal there is.
- Auto-archive after replying: **OFF** for all except where noted
- Apply automation to: **Ads and posts (both)**. 99% of your volume is ads but the same questions show up on organic posts.
- Load ALL the reply variations given. The rotation is what keeps the page looking human.

---

## AUTOMATION 1: Negative and spam (Archive, no reply)
- Name: `Archive - negativos y spam`
- Trigger: comment **contains** certain keywords
- Action: **Archive** (no reply)
- Keywords: `estafa`, `scam`, `fake`, `mentira`, `mentiras`, `fraude`, `falso`, `no sirve`, `veneno`, `matando`, `ridículos`, `ridiculos`, `bot`, plus a standard profanity list (puta, pinga, etc.). CommentGuard's Moderation tab should also be set to hide profanity and hate as a second layer.

Why first: if a comment says "esto es una estafa, ¿cuánto cuesta arruinarse?", you want it archived, not caught by the price automation. Do NOT add words like "ejercicio" or "natural" here; they appear in legitimate comments too. Slurs and gore get caught by CommentGuard's Moderation tab instead.

---

## AUTOMATION 2: Medication names
- Name: `Reply - medicamentos y tipo de producto`
- Trigger: comment **contains** certain keywords
- Keywords: `tirzepatide`, `trezepatide`, `tirzepatida`, `semaglutide`, `semaglutida`, `ozempic`, `mounjaro`, `wegovy`, `zepbound`, `retratutide`, `glp`, `pastillas`, `pastilla`, `gotas`, `inyecciones`, `inyección`, `inyeccion`, `injection`, `original`, `cual es mejor`, `cuál es mejor`
- Also covers people asking which form the treatment comes in (pills, drops, injections) and "do you sell the original". The generic doctor-supervised reply fits all of these.
- Reply variations (never repeat the medication name back):
  1. `¡Hola! Tenemos varias opciones de tratamiento y todas pasan por nuestros doctores. Te escribimos por DM para agendarte una cita gratis con un especialista 🙌`
  2. `¡Con gusto te contamos! Nuestros tratamientos se manejan con evaluación médica. Revisa tus mensajes, te enviamos los detalles y podemos agendarte una consulta sin costo.`
  3. `¡Hola! Todo lo que ofrecemos es supervisado por nuestros doctores. Te acabamos de escribir por mensaje para explicarte las opciones 💬`
  4. `¡Buena pregunta! Cada plan se define con nuestro equipo médico según tu caso. Checa tus DMs, te escribimos para agendarte una cita gratis.`

---

## AUTOMATION 3: Medical questions
- Name: `Reply - preguntas médicas`
- Trigger: comment **contains** certain keywords
- Keywords: `efectos`, `secundarios`, `diabetes`, `diabetica`, `diabética`, `tiroides`, `thyroid`, `ipotiroidismo`, `hipotiroidismo`, `embarazo`, `embarazada`, `lactancia`, `contraindicaciones`, `contradicciones`, `candidata`, `candidato`, `presión alta`, `presion alta`, `reaccion`, `reacción`, `rebote`, `anticoagulante`, `anticuabulante`, `aspirina`, `cáncer`, `cancer`, `daño`, `consecuencias`, `edades`, `apetito`, `metabolismo`, `cabello`
- Reply variations (never answer the medical question itself):
  1. `¡Muy buena pregunta! Justo para eso es la evaluación con nuestros doctores, ahí revisan tu caso y te responden todo. Te escribimos por DM para agendarte una cita gratis 🙌`
  2. `¡Hola! Eso lo revisa nuestro equipo médico en tu evaluación, cada caso es diferente. Te enviamos un mensaje para agendarte una consulta sin costo y sin compromiso.`
  3. `Todo pasa por nuestros doctores antes de empezar, y esa es exactamente la clase de pregunta que responden contigo. Revisa tus mensajes 💬`
  4. `¡Gracias por preguntar! Nuestros especialistas revisan tu historial y resuelven esas dudas en la consulta gratis. Te acabamos de escribir por DM.`

---

## AUTOMATION 4: Insurance and payment
- Name: `Reply - seguro y pagos`
- Trigger: comment **contains** certain keywords
- Keywords: `aseguranza`, `seguro`, `insurance`, `medicaid`, `medicare`, `pagos`, `financiamiento`
- Reply variations:
  1. `¡Buena pregunta! Los detalles de pago y cobertura te los explicamos por mensaje directo. Ya te escribimos 💬`
  2. `¡Hola! Eso te lo aclara un especialista en la consulta gratis, sin compromiso. Revisa tus DMs, te enviamos la info.`
  3. `¡Con gusto! Te escribimos por mensaje para explicarte las opciones de pago y cómo funciona todo 🙌`

Note: "seguro" also means "safe" in Spanish. Both meanings end up in the same safe place (specialist + DM), so the overlap is harmless.

---

## AUTOMATION 5: Price
- Name: `Reply - precio`
- Trigger: comment **contains** certain keywords
- Keywords: `precio`, `precios`, `presio`, `presios`, `prección`, `cuanto`, `cuánto`, `cuesta`, `cuestan`, `costo`, `valor`, `vale`, `cost`, `price`, `cuánto sale`, `cuanto sale`, `caro`, `gratis`
- Reply variations (NEVER include a number):
  1. `¡Hola! El costo depende del plan que se adapte a ti. Por eso la primera cita con un especialista es gratis, ahí te explican todo sin compromiso. Revisa tus DMs 💬`
  2. `¡Con gusto! Cada plan es personalizado, así que el precio varía. Te escribimos por mensaje para darte los detalles y agendarte una consulta sin costo 🙌`
  3. `¡Hola! Te acabamos de enviar un DM con la información. La consulta con el especialista es gratis y ahí resuelves todas tus dudas.`
  4. `El costo depende de tu plan y eso lo define el doctor contigo. Checa tus mensajes, te escribimos para agendarte una cita gratis.`
  5. `¡Gracias por preguntar! Te enviamos los detalles por mensaje privado. La primera consulta no tiene costo y es sin compromiso 🙌`

---

## AUTOMATION 6: Location
- Name: `Reply - ubicación`
- Trigger: comment **contains** certain keywords
- Keywords: `ubicados`, `ubicado`, `ubicada`, `ubican`, `ubicación`, `ubicacion`, `dirección`, `direccion`, `donde`, `dónde`, `ciudad`, `encuentran`, `encuentra`, `cuemtran`, `situado`, `qué lugar`, `que lugar`, `qué parte`, `que parte`, `q parte`, `located`, `location`, `estados unidos`, `ecuador`, `honduras`, `guatemala`, `colombia`, `méxico`, `mexico`, `puerto rico`, `california`
- Note: country names route "do you serve my country" questions here. Add a variation for them: `¡Hola! Por ahora nuestros servicios están disponibles para pacientes dentro de Estados Unidos. ¡Gracias por tu interés! 🙌` If CommentGuard allows it, make a separate automation for country names only, so US-location questions and out-of-country questions get different replies.
- Reply variations:
  1. `Somos una clínica en Estados Unidos con más de 15 años de experiencia y atendemos pacientes en todo el país, todo desde tu casa. Te enviamos un DM con más info 🙌`
  2. `¡Hola! Atendemos a nivel nacional en Estados Unidos, no necesitas venir a ninguna oficina. Revisa tus mensajes, te escribimos los detalles.`
  3. `Trabajamos con pacientes en todo Estados Unidos, el proceso completo se hace desde donde estés. Te acabamos de escribir por DM 💬`
  4. `¡Buena pregunta! Somos una clínica nacional en USA y todo se maneja en línea con nuestros doctores. Checa tus DMs, te enviamos la info.`

---

## AUTOMATION 7: Interest and info requests (the big one, ~40% of volume)
- Name: `Reply - interés e información`
- Trigger: comment **contains** certain keywords
- Keywords: `informacion`, `información`, `information`, `formacion`, `informes`, `info`, `inf`, `interesa`, `interesada`, `interesado`, `enteresada`, `quiero`, `quisiera`, `kiero`, `quiro`, `quier`, `necesito`, `consigo`, `me apunto`, `gustaría`, `gustaria`, `me gusta`, `de que se trata`, `de qué se trata`, `de que trata`, `interested`, `send me`, `sand me`, `más detalles`, `mas detalles`, `detalles`, `teléfono`, `telefono`, `contacto`, `contactarlos`, `número`, `numero`, `como funciona`, `cómo funciona`, `como es`, `cómo es`, `como lo hago`
- Note: `info` and `inf` moved here as "contains" so that "info please" and "mas info" also fire.
- Reply variations:
  1. `¡Hola! 🙌 Con gusto. Podemos agendarte una cita gratis con uno de nuestros especialistas para resolver todas tus dudas, sin compromiso. Te escribimos por DM.`
  2. `¡Qué bueno que preguntas! Te acabamos de enviar un mensaje con toda la información. Revisa tus DMs 💬`
  3. `¡Claro! Nuestros programas son supervisados por doctores y personalizados para ti. Te escribimos por mensaje para contarte más y agendarte una consulta gratis.`
  4. `¡Con gusto! Ya te enviamos los detalles por DM. La primera cita con el especialista no tiene costo 🙌`
  5. `¡Hola! Te escribimos por mensaje privado con la info completa. Cualquier duda la resuelves gratis con un especialista, sin compromiso.`
  6. `¡Perfecto! Checa tu bandeja de mensajes, te acabamos de escribir con los detalles 🙌`

---

## AUTOMATION 8: Short one-word comments
- Name: `Reply - comentarios cortos`
- Trigger: comment **contains ONLY** certain keywords (this is critical, see note)
- Keywords: `hola`, `ola`, `hello`, `hi`, `buenas`, `buenos días`, `buenos dias`, `ok`, `oki`, `si`, `sí`, `yo`, `yooo`, `gracias`, `x`, `w`, `como`, `cómo`, `ya`, `bien`, `claro`, `saludos`
- Reply variations:
  1. `¡Hola! 🙌 Te escribimos por DM para contarte cómo funciona todo y agendarte una cita gratis con un especialista si te interesa.`
  2. `¡Hola! Gracias por escribirnos. Revisa tus mensajes, te enviamos la información 💬`
  3. `¡Buenas! Te acabamos de mandar un DM con los detalles. Cualquier pregunta la resuelves gratis con nuestro especialista.`
  4. `¡Hola! Checa tu bandeja de mensajes, ya te escribimos 🙌`

CRITICAL: this automation must use "contains ONLY", never "contains". With "contains", the keyword `yo` would fire on nearly every Spanish sentence and `si` on half of them. "Contains only" makes it fire exclusively when the whole comment is just that word.

---

## AUTOMATION 9: Emoji only
- Name: `Reply - solo emoji`
- Trigger: comment **is just an emoji**
- Reply variations:
  1. `¡Hola! 🙌 Si quieres más información, revisa tus DMs, te acabamos de escribir.`
  2. `¡Gracias por tu reacción! Te enviamos un mensaje por si quieres saber más 💬`
  3. `¡Hola! Te escribimos por DM con los detalles, sin compromiso 🙌`

---

## AUTOMATION 10: Mention only (friend tags)
- Name: `Reply - etiquetas`
- Trigger: comment **is just a mention**
- Reply variations (extra soft, these are friends recommending us to each other):
  1. `¡Hola! 🙌 Si a alguna de las dos le interesa saber más, con gusto les escribimos por DM. La consulta con el especialista es gratis.`
  2. `¡Gracias por compartir! Si quieren info, revisen sus mensajes, les escribimos con gusto 💬`
  3. `¡Hola! Cualquier duda que tengan, la primera consulta es gratis y sin compromiso. Les enviamos un DM 🙌`

A friend tagging a friend on your ad is a warm referral, the single cheapest lead you have. A soft reply here converts; a pushy one kills it. If you prefer total silence on tags, just skip this automation.

---

## AUTOMATION 11: Ad authenticity skeptics ("es IA", "no es la misma persona", "es su hija")
People questioning the ad creative are not trolls, they are interested people looking for a reason to trust you. Winning them over publicly also wins over every lurker reading the thread.
- Name: `Reply - autenticidad`
- Trigger: comment **contains** certain keywords
- Keywords: `es ia`, `es de ia`, `inteligencia artificial`, `misma persona`, `otra persona`, `su hija`, `la hija`, `madre e hija`, `photoshop`, `filtro`, `montaje`, `actriz`, `no es real`, `no lo creo`, `no creo`, `sera verdad`, `será verdad`, `confiables`, `confiable`, `de fiar`, `es real`
- IMPORTANT: test whether CommentGuard matches whole words or substrings before enabling. If it matches substrings, the keyword `es ia` is safe but a bare `ia` would fire on "gracias". Use only the multi-word keywords listed here.
- Reply variations (confident, warm, never defensive, always one credibility fact + free consult):
  1. `¡Entendemos la duda, en internet hay que verificar todo! 🙌 Llevamos más de 15 años como clínica y miles de pacientes en todo Estados Unidos. Compruébalo tú misma, la primera consulta es gratis y sin compromiso.`
  2. `¡Buena pregunta! Tenemos más fotos, testimonios e información en nuestro perfil. Y si prefieres verlo de primera mano, te agendamos una consulta gratis con un especialista 💬`
  3. `Te entendemos 🙌 Por eso todo pasa por doctores reales y atendemos pacientes en todo el país desde hace más de 15 años. Escríbenos y con gusto resolvemos cualquier duda, sin compromiso.`
  4. `¡Gracias por comentar! Somos una clínica establecida con miles de pacientes en USA. Te enviamos más información por DM, y la consulta con el especialista no cuesta nada 🙌`
  5. `¡Es válido dudar! Nuestra mejor prueba son los miles de pacientes que atendemos en todo el país. Si quieres, la primera cita es gratis y ahí verificas todo tú misma 💬`

One legal guardrail: these replies build trust with real, verifiable facts (years in business, doctors, patient base, free consult). Do NOT add a variation that flatly asserts a specific photo or video is unedited or that no AI was used unless you can prove it, because a provably false authenticity claim in a public comment is an FTC deceptive-advertising problem and a Meta policy violation, and a screenshot of it circulates forever. Redirecting to verifiable proof wins the argument without that risk.

---

## AUTOMATION 12: Catch-all safety net (reply to absolutely everyone)
Every comment is a paid click. This automation, placed LAST, guarantees that anything not caught above still gets a public reply and, critically, the private message that starts the sales conversation.
- Name: `Reply - catch-all (última red)`
- Trigger: comment **contains** certain keywords
- Keywords, option A (if CommentGuard matches substrings): every letter `a` through `z` plus digits `0` through `9`. This fires on any comment containing any Latin letter or number, which in your historical data is 99.9% of everything. (If the keyword field has a limit, the five vowels plus `m`, `l`, `h`, `k`, `p`, `w` alone would have caught every real comment in your export.)
- Keywords, option B (if it matches whole words only): the most common Spanish and English words: `de`, `la`, `el`, `y`, `que`, `en`, `no`, `me`, `es`, `se`, `un`, `una`, `lo`, `mi`, `tu`, `por`, `con`, `para`, `las`, `los`, `the`, `i`, `you`, `it`, `is`, `to`, `and`, `my`, `me`. Note: option B has real gaps (one-word comments like "Mmmm" match nothing), so if your account turns out to be whole-word mode, tell me and we will rethink the net.
- Test with a nonsense comment to confirm which mode your account uses.
- Reply variations (deliberately generic and safe, works for anything):
  1. `¡Hola! Gracias por escribirnos 🙌 Te enviamos un DM con la información, y si quieres, agendamos una consulta gratis con un especialista.`
  2. `¡Gracias por tu comentario! Revisa tus mensajes, te acabamos de escribir 💬`
  3. `¡Hola! Con gusto te ayudamos. Checa tus DMs, te enviamos los detalles y la primera consulta no tiene costo.`
  4. `¡Gracias por escribirnos! Te contactamos por mensaje para responder cualquier duda, sin compromiso 🙌`
  5. `¡Hola! Ya te escribimos por DM. Cualquier pregunta la resuelves gratis con nuestro especialista 🙌`

Trade-off to understand: the catch-all will also send this generic reply to testimonials, personal stories, and odd comments where a specific human reply would be better. That is the price of never missing a lead. To keep it from replying to garbage, the Archive automation (1) and the Moderation tab must stay aggressive, because they fire first. And for the high-value comments that got a generic catch-all reply (testimonials, detailed personal questions), the team can still follow up in the same thread with a better AI-drafted reply; a second, more personal response on top of a fast generic one looks attentive, not robotic.

---

## Coverage: the honest numbers
These automations were simulated against all 1,774 real comments from your export. Result with the keyword lists above: **~72% of comments get an automatic reply or archive.** The other ~28% is a long tail of unique free-text that keywords cannot reliably catch, and most of it should NOT get a template reply anyway. Examples from your own data: testimonials ("yo lo uso y me funciona, pesaba 300 lbs"), personal medical stories ("tengo perimenopausia e insomnio"), skeptic debates ("en las noticias dicen que provoca problemas"), comments about the ad video itself ("no es la misma persona"), competitor price gossip, phone number spam, and messages in other scripts.

With automations 11 and 12 added, the picture changes: **every comment that is not archived or hidden now gets an instant reply and a DM.** No paid click goes unanswered.

## The complete pipeline
1. **Automation tab (now ~90%+):** automations 1 to 11 handle the repetitive volume with relevant replies; automation 12 catches everything else with a safe generic reply + DM, so the sales conversation always starts.
2. **Moderation tab:** AI moderation hides profanity, hate, spam, and competitor promotion. Hidden on purpose, never replied.
3. **Comments tab with the AI draft button (quality upgrade pass, 10 min/day):** scan for high-value comments that got the generic catch-all reply (testimonials, personal stories, detailed skeptics, complaints) and add a second, personal AI-drafted reply in the thread using the prompt file (healthfare_commentguard_prompt.md). Fast generic first, personal follow-up second: the lead never waits, and the thread still gets the human touch that converts lurkers.

## Order and overlap
A comment like "Cuánto cuesta y dónde están ubicados" matches both Price and Location. Check how CommentGuard resolves this: if it fires only the first matching automation, the order above is correct (price beats location, both beat generic interest). If it fires ALL matching automations, tell me and I will make the keyword lists mutually exclusive so nobody ever gets two replies.

## Language limitation to know about
Template automations cannot detect language, so the rotation is blind. Your traffic is ~90% Spanish, so the main automations reply in Spanish. The few English comments ("price?", "interested", "located?") will get a Spanish reply unless you duplicate automations 5, 6, and 7 with English-only keywords (`price`, `cost`, `interested`, `located`, `location`, `send me`) and English variations. If you want, I will write the English versions.
