# CommentGuard Setup Instructions for HealthFare (v3, final)
## Execution guide for Claude browser extension

READ THIS ENTIRE FILE BEFORE CLICKING ANYTHING.

## CONFIRMED PLATFORM FACTS (from CommentGuard and Meta documentation, do not re-test)
- Each automation sends to ONE channel: public comment (checkbox off) or private message (checkbox on). To send both, CommentGuard's official method is TWO automations with identical triggers.
- Two public-comment automations matching the same comment will NOT both post; only one comment sends. Which one wins is not documented, so keyword overlap between public automations must be minimized.
- Meta allows exactly ONE private message per comment, ever. A second attempt is rejected by Meta silently, it does not spam the user. This makes a broad DM catch-all safe.
- Private messages must be sent within 7 days of the comment and are text only, no images.
- If the person answers the DM, a 24-hour conversation window opens. This is why every DM is a single message that ends with a question inviting them to talk to us.

## DM FORMULA (every version B, all 3 variations)
Each DM is ONE single message and follows this shape, with the wording rotated between variations:
1. Greeting + thanks: `¡Hola! Gracias por contactar a HealthFare`
2. Value line: we would like to give you more information to help improve your wellbeing/health (doctor-supervised).
3. Closing question that invites them to talk: ask which category they are interested in, worded as `¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?` (rotate the phrasing: "¿tu objetivo va más por...", "¿qué te gustaría trabajar...").
Do NOT ask for a specific weight number and do NOT comment on the person's body. The category question qualifies the lead without either.
- Delays can be fixed (X minutes) or random (up to 10 minutes). We use FIXED delays to control the sequence.
- The variation editor has a "Rewrite" AI button. Do not use it; enter our exact texts.
- Automations can be copied between pages (Automation tab, copy function). Copying OVERWRITES the target page's automations.

## ARCHITECTURE
23 automations total:
- 1 archive automation (hostile comments, no reply)
- 11 intents, each as a PAIR: version A = public comment reply, version B = private message
The public reply arrives first and feels like the page answering. The DM arrives one minute later and reads like a team member personally reaching out about their comment.

## TIMING (fixed delays, this exact sequence)
- All version A (public comment): fixed delay **3 minutes**
- All version B (private message): fixed delay **4 minutes** (lands about 1 minute after the public reply)
- Catch-all pair only (Automation 12): version A fixed **7 minutes**, version B fixed **8 minutes**. The gap lets every specific automation win first; the catch-all only effectively fires where nothing else did (Meta rejects its DM wherever a specific DM already sent).

## GLOBAL SETTINGS
- Reply to: **All comments (both hidden and visible)** (change from the default "All visible comments")
- Version A (public): Add mention **ON**
- Version B (DM): Add mention **OFF** (mentions are meaningless inside a DM)
- Send with a delay: **ON, FIXED**, minutes per the timing section above
- Apply automation to: **ON, Both** (posts and ads)
- Auto-archive: **OFF** everywhere
- Every automation gets exactly **3 variations** (use "+ Add variation"; type our texts, do not use Rewrite). Exception: Automation 3A has **4 variations** (a fourth was operator-approved 2026-08-03).
- Keywords: type each, press Enter after each
- Naming: version A = `[intent] (comentario)`, version B = `[intent] (DM)`
- Build order: Automation 1, then pairs 2 through 11, catch-all pair 12 LAST.

## TASK 0: CHECK FOR THE AI AGENT FEATURE
Before building, navigate to Account settings and look for an "Agents" menu (documented location: app.commentguard.io/account-settings#agents). Report in the final report: does the Agents section exist on this account, yes or no? If yes, do NOT configure it, just report it exists (it may be hidden by plan level; the user could not find it). Do not let this block the automation build.

## PRE-FLIGHT TEST (one, quick)
Create a temporary automation, keyword `zzqx`, Reply action, one variation `test`, no delay. Comment `azzqxb` on a test post. Fires = SUBSTRING matching. Doesn't fire = try `zzqx` alone; fires = WHOLE WORD matching. Record the result, delete the temp automation and test comments. This determines the catch-all keywords in Automation 12.

---

# AUTOMATION 1 (no pair)
- Name: `Archive - negativos y spam`
- Trigger: Comment contains certain keywords
- Keywords: `estafa`, `scam`, `fake`, `mentira`, `mentiras`, `fraude`, `falso`, `no sirve`, `veneno`, `matando`, `ridículos`, `ridiculos`, `bot`, `puta`, `pinga`, `no recomiendo`, `no lo recomiendo`, `no la recomiendo`, `no los recomiendo`
- Action: **Archive**. No reply text. Mention OFF, delay OFF.

# AUTOMATION 2: Medicamentos y tipo de producto
- Trigger (both versions): Comment contains certain keywords
- Keywords (both versions): `tirzepatide`, `trezepatide`, `tirzepatida`, `semaglutide`, `semaglutida`, `ozempic`, `mounjaro`, `wegovy`, `zepbound`, `retratutide`, `glp`, `pastillas`, `pastilla`, `gotas`, `inyecciones`, `inyección`, `inyeccion`, `injection`, `original`, `cual es mejor`, `cuál es mejor`
### 2A `Medicamentos (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Hola! Tenemos varias opciones de tratamiento y todas pasan por nuestros doctores. Te escribimos por DM para agendarte una cita gratis con un especialista 🙌`
2. `¡Con gusto te contamos! Nuestros tratamientos se manejan con evaluación médica. Revisa tus mensajes, te enviamos los detalles.`
3. `¡Buena pregunta! Cada plan se define con nuestro equipo médico según tu caso. Checa tus DMs, te escribimos para agendarte una cita gratis.`
### 2B `Medicamentos (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Todas nuestras opciones se definen con nuestros doctores para dar con el plan correcto para ti. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para ayudarte a mejorar tu salud, y todo lo que ofrecemos pasa por nuestro equipo médico. Para guiarte mejor, ¿tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos gustaría contarte más sobre cómo ayudarte a sentirte mejor, siempre con el respaldo de nuestros doctores. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 3: Preguntas médicas
- Keywords (both): `efecto`, `efectos`, `secundarios`, `diabetes`, `diabetica`, `diabética`, `tiroides`, `thyroid`, `ipotiroidismo`, `hipotiroidismo`, `embarazo`, `embarazada`, `lactancia`, `contraindicaciones`, `contradicciones`, `candidata`, `candidato`, `presión alta`, `presion alta`, `reaccion`, `reacción`, `rebote`, `anticoagulante`, `anticuabulante`, `aspirina`, `cáncer`, `cancer`, `daño`, `consecuencias`, `edades`, `apetito`, `metabolismo`, `cabello`
### 3A `Preguntas médicas (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Muy buena pregunta! Justo para eso es la evaluación con nuestros doctores, ahí revisan tu caso y te responden todo. Te escribimos por DM 🙌`
2. `¡Hola! Eso lo revisa nuestro equipo médico en tu evaluación, cada caso es diferente. Te enviamos un mensaje con los detalles.`
3. `Todo pasa por nuestros doctores antes de empezar, y esa es exactamente la clase de pregunta que responden contigo. Revisa tus mensajes 💬`
4. `¡Nos encanta la pregunta! Miles de pacientes confían en nosotros, y nuestros doctores y especialistas te acompañan durante todo el proceso. Tu plan se diseña según tus objetivos, y en la evaluación gratis te explican todo. Te escribimos por DM 🙌` (added 2026-08-03, operator-approved; states facts and goal-based planning, no effect claims)
### 3B `Preguntas médicas (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Ese tipo de dudas las revisa nuestro equipo médico en tu evaluación, porque cada caso es diferente. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud, y esas preguntas las responde nuestro equipo médico en la consulta, pensada para tu caso. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos darte la información correcta para ayudarte a sentirte mejor, y por eso todo pasa por nuestros doctores. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 4: Seguro y pagos
- Keywords (both): `aseguranza`, `seguro`, `insurance`, `medicaid`, `medicare`, `pagos`, `financiamiento`
### 4A `Seguro y pagos (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Buena pregunta! Los detalles de pago y cobertura te los explicamos por mensaje directo. Ya te escribimos 💬`
2. `¡Hola! Eso te lo aclara un especialista en la consulta gratis, sin compromiso. Revisa tus DMs.`
3. `¡Con gusto! Te escribimos por mensaje para explicarte las opciones y cómo funciona todo 🙌`
### 4B `Seguro y pagos (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Los detalles de pago y cobertura dependen de tu plan y te los explica un especialista en la consulta gratis. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información y te aclaramos las opciones de pago según tu caso, sin compromiso. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor y explicarte cómo funciona todo, incluidos los pagos, en una consulta gratis. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 5: Precio
- Keywords (both): `precio`, `precios`, `presio`, `presios`, `prección`, `cuanto`, `cuánto`, `cuesta`, `cuestan`, `costo`, `valor`, `vale`, `cost`, `price`, `caro`, `gratis`, `dólares`, `dolares`, `dollars`
### 5A `Precio (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Hola! El costo depende del plan que se adapte a ti. Por eso la primera cita con un especialista es gratis, ahí te explican todo sin compromiso. Revisa tus DMs 💬`
2. `¡Con gusto! Cada plan es personalizado, así que el precio varía. Te escribimos por mensaje con los detalles 🙌`
3. `¡Gracias por preguntar! Te enviamos los detalles por mensaje privado. La primera consulta no tiene costo 🙌`
### 5B `Precio (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Como cada plan lo diseñan nuestros doctores para ti, el detalle te lo dan en la consulta gratis, sin compromiso. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud. El costo depende de tu plan y te lo explican completo en la consulta, que es gratis. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor, y el especialista te da todos los detalles de tu plan en la primera consulta, que no cuesta nada. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 6: Ubicación
- Keywords (both): `ubicados`, `ubicado`, `ubicada`, `ubican`, `ubicación`, `ubicacion`, `dirección`, `direccion`, `donde`, `dónde`, `ciudad`, `encuentran`, `encuentra`, `cuemtran`, `situado`, `qué lugar`, `que lugar`, `qué parte`, `que parte`, `q parte`, `located`, `location`, `estados unidos`, `ecuador`, `honduras`, `guatemala`, `colombia`, `méxico`, `mexico`, `puerto rico`, `california`
### 6A `Ubicación (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `Somos una clínica en Estados Unidos con más de 15 años de experiencia y atendemos pacientes en todo el país, todo desde tu casa. Te enviamos un DM con más info 🙌`
2. `¡Hola! Atendemos a nivel nacional en Estados Unidos, no necesitas venir a ninguna oficina. Revisa tus mensajes 💬`
3. `Trabajamos con pacientes en todo Estados Unidos, el proceso completo se hace desde donde estés. Te acabamos de escribir por DM 🙌`
### 6B `Ubicación (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Somos una clínica con más de 15 años y atendemos en todo Estados Unidos, todo en línea desde tu casa. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud. Atendemos a nivel nacional en USA, no necesitas ir a ninguna oficina. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor, y todo el proceso es en línea, supervisado por nuestros doctores, en todo el país. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 7: Interés e información
- Keywords (both): `informacion`, `información`, `information`, `formacion`, `informes`, `info`, `inf`, `interesa`, `interesada`, `interesado`, `enteresada`, `quiero`, `quisiera`, `kiero`, `quiro`, `quier`, `necesito`, `consigo`, `me apunto`, `gustaría`, `gustaria`, `me gusta`, `de que se trata`, `de qué se trata`, `de que trata`, `interested`, `send me`, `sand me`, `más detalles`, `mas detalles`, `detalles`, `teléfono`, `telefono`, `contacto`, `contactarlos`, `número`, `numero`, `como funciona`, `cómo funciona`, `como es`, `cómo es`, `como lo hago`
### 7A `Interés (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Hola! 🙌 Con gusto. Podemos agendarte una cita gratis con uno de nuestros especialistas para resolver todas tus dudas, sin compromiso. Te escribimos por DM.`
2. `¡Qué bueno que preguntas! Te acabamos de enviar un mensaje con toda la información. Revisa tus DMs 💬`
3. `¡Con gusto! Ya te enviamos los detalles por DM. La primera cita con el especialista no tiene costo 🙌`
### 7B `Interés (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Somos una clínica con más de 15 años, con programas personalizados y supervisados por nuestros doctores. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud. Nuestros programas se diseñan para cada persona y todo pasa por nuestros doctores. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor: evaluación con nuestros doctores, plan personalizado y seguimiento, todo desde tu casa. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 8: Comentarios cortos
- Trigger (both): Comment contains ONLY certain keywords (CRITICAL: "contains only", never "contains", or the keyword `yo` fires inside almost every Spanish sentence)
- Keywords (both): `hola`, `ola`, `hello`, `hi`, `buenas`, `buenos días`, `buenos dias`, `ok`, `oki`, `si`, `sí`, `yo`, `yooo`, `gracias`, `x`, `w`, `como`, `cómo`, `ya`, `bien`, `claro`, `saludos`
### 8A `Cortos (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Hola! 🙌 Te escribimos por DM para contarte cómo funciona todo y agendarte una cita gratis con un especialista si te interesa.`
2. `¡Hola! Gracias por escribirnos. Revisa tus mensajes, te enviamos la información 💬`
3. `¡Buenas! Te acabamos de mandar un DM con los detalles 🙌`
### 8B `Cortos (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Somos una clínica con más de 15 años y todo es supervisado por nuestros doctores. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud, y la primera consulta con un especialista no tiene costo. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor, todo supervisado por doctores y la consulta inicial es gratis. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 9: Solo emoji
- Trigger (both): Comment contains just an emoji
### 9A `Solo emoji (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Hola! 🙌 Si quieres más información, revisa tus DMs, te acabamos de escribir.`
2. `¡Gracias por tu reacción! Te enviamos un mensaje por si quieres saber más 💬`
3. `¡Hola! Te escribimos por DM con los detalles, sin compromiso 🙌`
### 9B `Solo emoji (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar, todo supervisado por nuestros doctores. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud, y la primera consulta es gratis y sin compromiso. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor, y la cita con nuestro especialista no tiene costo. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 10: Etiquetas
- Trigger (both): Comment contains just a mention
### 10A `Etiquetas (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Hola! 🙌 Si a alguna de las dos le interesa saber más, con gusto les escribimos por DM. La consulta con el especialista es gratis.`
2. `¡Gracias por compartir! Si quieren info, revisen sus mensajes, les escribimos con gusto 💬`
3. `¡Hola! Cualquier duda que tengan, la primera consulta es gratis y sin compromiso. Les enviamos un DM 🙌`
### 10B `Etiquetas (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar, a ti o a quien quieras acompañar. Todo es supervisado por nuestros doctores. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por compartir HealthFare con alguien más. Con gusto te damos más información para cuidar tu salud, y la primera consulta no tiene costo. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor, todo en línea y supervisado por doctores, con una consulta inicial gratis. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`

# AUTOMATION 11: Autenticidad
- Keywords (both): `es ia`, `es de ia`, `inteligencia artificial`, `misma persona`, `otra persona`, `su hija`, `la hija`, `madre e hija`, `photoshop`, `filtro`, `montaje`, `actriz`, `no es real`, `no lo creo`, `no creo`, `sera verdad`, `será verdad`, `confiables`, `confiable`, `de fiar`, `es real`
- WARNING: only these multi-word keywords. Never a bare `ia`, in substring mode it fires on "gracias".
### 11A `Autenticidad (comentario)`, checkbox OFF, mention ON, fixed 3 min
1. `¡Entendemos la duda, en internet hay que verificar todo! 🙌 Llevamos más de 15 años como clínica y miles de pacientes en todo Estados Unidos. Compruébalo tú misma, la primera consulta es gratis.`
2. `¡Buena pregunta! Tenemos más fotos, testimonios e información en nuestro perfil. Y si prefieres verlo de primera mano, te agendamos una consulta gratis con un especialista 💬`
3. `¡Es válido dudar! Nuestra mejor prueba son los miles de pacientes que atendemos en todo el país. La primera cita es gratis y ahí verificas todo tú misma 🙌`
### 11B `Autenticidad (DM)`, checkbox ON, mention OFF, fixed 4 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Entendemos la duda, en internet hay que verificar todo. Somos una clínica real con más de 15 años y miles de pacientes en todo Estados Unidos, supervisada por nuestros doctores, y con gusto te damos más información. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Es bueno que preguntes antes de confiar: en nuestro perfil tienes más fotos, testimonios e información, y con gusto te damos más detalles para cuidar tu salud. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Es válido dudar, y nuestra mejor prueba son los miles de pacientes que atendemos en todo el país desde hace más de 15 años. Queremos ayudarte a sentirte mejor. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
- COMPLIANCE NOTE: never add a variation claiming a specific photo or video is unedited or that no AI was used. A provably false authenticity claim in public is an FTC and Meta liability. These replies win with verifiable facts instead.

# AUTOMATION 12 (catch-all pair, MUST BE LAST)
- Keywords (both versions), if pre-flight showed SUBSTRING mode: every letter `a` to `z` and digit `0` to `9`
- If WHOLE WORD mode: `de`, `la`, `el`, `y`, `que`, `en`, `no`, `me`, `es`, `se`, `un`, `una`, `lo`, `mi`, `tu`, `por`, `con`, `para`, `las`, `los`, `the`, `i`, `you`, `it`, `is`, `to`, `and`, `my` (and note in the report that whole-word mode leaves gaps needing a redesign)
### 12A `Catch-all (comentario)`, checkbox OFF, mention ON, fixed 7 min
1. `¡Hola! Gracias por escribirnos 🙌 Te enviamos un DM con la información, y si quieres, agendamos una consulta gratis con un especialista.`
2. `¡Gracias por tu comentario! Revisa tus mensajes, te acabamos de escribir 💬`
3. `¡Hola! Con gusto te ayudamos. Checa tus DMs, la primera consulta no tiene costo 🙌`
### 12B `Catch-all (DM)`, checkbox ON, mention OFF, fixed 8 min
1. `¡Hola! Gracias por contactar a HealthFare 🙌 Nos encantaría darte más información para ayudarte a mejorar tu bienestar. Somos una clínica con más de 15 años atendiendo en todo Estados Unidos, todo supervisado por nuestros doctores. Para orientarte mejor, ¿qué te interesa más: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
2. `¡Hola! Gracias por escribir a HealthFare. Con gusto te damos más información para cuidar tu salud, y si te interesa, la primera consulta con un especialista es gratis. ¿Tu objetivo va más por pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
3. `¡Hola! Gracias por contactar a HealthFare 🙌 Queremos ayudarte a sentirte mejor, todo en línea y supervisado por doctores, con una primera consulta sin costo. ¿Qué te gustaría trabajar: pérdida de peso, masa muscular, piel, bienestar o anti-edad?`
- KNOWN BEHAVIOR: where a specific pair already fired, Meta rejects this DM (only one DM per comment, first wins because of the delay gap) and CommentGuard sends at most one public comment. The 7/8 minute delays make the specific automations always win. Verify in the live tests.

---

## PHASE 4: LIVE VERIFICATION (on a real ad, from a personal account)
1. Comment `hola` -> expect: public reply at ~3 min with mention, DM at ~4 min (intro style). Nothing duplicated.
2. Comment `cuánto cuesta y dónde están` -> expect: ONE public reply (price or location, note which won) and ONE DM. Never two comments or two DMs.
3. Comment `asdfghjkl` (nonsense) -> expect: catch-all public at ~7 min, catch-all DM at ~8 min. THIS TEST ALSO VERIFIES DMs DELIVER ON ADS, which one vendor claims Meta does not support for Facebook ads. If the DM never arrives on the ad but works on an organic post, report it immediately: it changes the strategy.
4. Confirm 23 automations exist, catch-all pair last, settings per spot-check: checkbox OFF+mention ON+3min on A versions, checkbox ON+mention OFF+4min on B versions.
5. After Facebook is verified, use the copy-automations function to replicate to the Instagram page, then repeat live test 1 there. WARNING: copying overwrites the target page's automations.

## PHASE 5: FINAL REPORT (mandatory, the session's deliverable)
The extension has no memory between sessions. Before ending, output a complete report the user will save:

```
# CommentGuard Setup Report, HealthFare
Date and time:
## Environment findings
- Matching mode: [substring / whole word]
- AI Agents section in account settings: [exists / not found / plan-locked]
## Automations created
For each of the 23: exact name, trigger, full keywords as entered, action,
checkbox state, mention state, delay minutes, apply-to, variations entered.
## Deviations from plan
Fields that did not exist, renamed options, keyword or variation limits hit,
rejected keywords, truncated texts.
## Live test results
Test 1 (hola): [timings, what arrived]
Test 2 (overlap): [which intent won, one or two replies]
Test 3 (nonsense on ad): [did catch-all fire, DID THE DM ARRIVE ON THE AD]
Instagram copy: [done / issues]
## Open items
## Instructions for the next session
One paragraph telling a future Claude session what exists and where.
```
