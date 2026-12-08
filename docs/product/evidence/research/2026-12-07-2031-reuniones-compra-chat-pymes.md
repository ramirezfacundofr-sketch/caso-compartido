---
source: secondary
method: web
date: 2026-12-07
question: ¿El dolor está en la cantidad de reuniones o en lo que pasa dentro? ¿Quién compra los add-ons de reunión y por qué no se venden? ¿Qué usan las pymes que bajan de plan? ¿Los equipos con Slack o Google Chat usan el chat de Teams solo por obligación?
---

# Research: reuniones, compra de add-ons, pymes y chat

Método: búsqueda web en 4 líneas paralelas, una por pregunta. Cada afirmación lleva `[verificado: URL — fecha de consulta]` o `[conocimiento del modelo — verificar]`. Cuando solo se vio el resumen del buscador y no la página, se marca "(snippet)". Los datos de vendedores y los de foros se marcan como tales. Este research describe el **mercado**: no verifica creencias sobre los usuarios de Teams. Complementa al research del 2026-12-03 (`2026-12-03-2216-colaboracion-en-vivo-mercado.md`), que cubrió competidores, precios y consolidación para la oportunidad colaboracion-en-vivo.

**Resumen.** Tres hallazgos cambian decisiones:

1. **El dinero del mercado fue a lo que pasa dentro de la reunión, no a reducir reuniones.** La investigación académica (Rogelberg 2006 y 2010) muestra que la calidad dentro de la reunión predice la satisfacción, y que la cantidad amplifica ese efecto en vez de reemplazarlo. Entre 2024 y 2026 el capital fue a herramientas de reunión (Otter > USD 100M de ARR, Granola valuada en USD 1.500M), Fellow pivoteó de "menos reuniones" a notas con IA, y las herramientas puras de reducción cerraron (Clockwise, mar-2026) o fueron absorbidas (Reclaim → Dropbox). Matiz: lo que se paga es captura pasiva (notas, resúmenes), no co-edición en vivo.
2. **El canal "los usuarios empujan" ya existe, y lo que se documenta es que IT lo bloquea.** Teams Premium permite trial y compra self-service iniciados por cualquier usuario; hay administradores buscando cómo desactivar el botón "Unlock Premium". Premium tenía 3M de seats en jul-2024 (chico frente a la base) y un consultor de licencias reporta que, con datos de uso, solo se justifica en el 10–20% de los seats. En los análogos (Slack Enterprise Grid, Miro), el upgrade enterprise lo cierran ventas e IT consolidando, no la presión de usuarios. El valor de las funciones premium de reunión aparece **concentrado en pocos roles**, más que invisible.
3. **El valor de Teams está en las reuniones, no en el chat.** Productiv (2021): 14% de los usuarios de Teams manda mensajes a diario contra 37% en Slack; en reuniones, 62% contra 12%. Okta: 40% de sus clientes con Microsoft 365 usa también Slack (cerca del 37% del caso). Las migraciones forzadas muestran adaptación "mixta" y Slack que persiste por costumbre o integraciones de nicho, no un abandono masivo de Teams.

## Cantidad de reuniones vs lo que pasa dentro (creencia 5)

**¿Hay un mercado que paga por reducir reuniones?**
- Clockwise (asistente de calendario): levantó ~USD 76M hasta su Serie C de 2022. El equipo pasó a Salesforce y el servicio cerró el 27-mar-2026, con alrededor de una semana de aviso. Usuarios y ARR: desconocido. [verificado: https://techcrunch.com/2022/01/18/smart-calendar-tool-clockwise-raises-45m-to-use-ai-to-help-remote-teams-avoid-burnout — 2026-12-07] [verificado: https://www.thestack.technology/clockwises-team-joins-salesforce-sunsetting-platform-as-they-go/ — 2026-12-07]
- Reclaim.ai: Dropbox lo compró en ago-2024 por un monto no revelado; había levantado más de USD 13M y tenía 22–25 personas. Precio USD 10–22 por usuario por mes (anual); "thousands of companies" (vendedor). [verificado: https://techcrunch.com/2024/08/22/dropbox-acquires-index-ventures-backed-ai-scheduling-tool-reclaim-ai — 2026-12-07] [verificado: https://reclaim.ai/pricing — 2026-12-07]
- Motion: nació como calendario y tareas con IA; en sep-2025 levantó USD 60M a una valuación de USD 550M, con el crecimiento atribuido a "AI Employees" (ARR de 8 cifras, vendedor). [verificado: https://www.businesswire.com/news/home/20250905188051/en — 2026-12-07]
- Fellow: nació en 2017 con agendas para preparar reuniones; hizo un "hard reboot" hacia un asistente de IA que toma notas dentro de la reunión, perdiendo muchos clientes en la transición. Hoy más de 5.000 clientes y ~USD 10M de revenue del producto de IA en dos años (vendedor, jun-2026). [verificado: https://betakit.com/?p=406760 — 2026-12-07]
- Viva Insights: USD 4–6 por usuario por mes, incluye encuestas de efectividad de reuniones. Adopción: desconocido. [verificado: https://www.microsoft.com/en-us/microsoft-viva/pricing — 2026-12-07]
- Loom (video asíncrono): Atlassian lo compró por ~USD 975M en oct-2023, con más de 25M de usuarios y 200.000 clientes (vendedor). [verificado: https://techcrunch.com/2023/10/12/atlassian-to-acquire-former-unicorn-loom-for-975m/ — 2026-12-07]
- Shopify canceló ~12.000 series de reuniones a principios de 2023 e instaló una calculadora de costo de reuniones. Los resultados publicados no coinciden entre fuentes (8% o 14% menos tiempo) y no tienen auditoría. [verificado: https://fortune.com/2023/07/14/shopify-cfo-meeting-cost-calculator/ — 2026-12-07] [verificado: https://qz.com/if-you-want-fewer-meetings-measure-them-in-cash-1850632407 — 2026-12-07]

Qué prueba y qué no:
- Clockwise y Reclaim prueban demanda individual; no prueban un mercado independiente sostenible.
- Motion y Fellow crecieron alejándose de "menos reuniones"; Fellow fue hacia lo que pasa dentro de la reunión. Señal en contra de la creencia, débil (un caso cada uno).
- Loom prueba que se paga por reemplazar reuniones síncronas; no prueba que ese sea el dolor principal.
- Shopify prueba que algunas empresas actúan sobre la cantidad; no que alguien pague por eso.

**El mercado que paga por lo que pasa dentro**
- Otter.ai: más de USD 100M de ARR en mar-2025; en oct-2026 levantó USD 320M y reporta 40M de usuarios acumulados (vendedor). [verificado: https://www.businesswire.com/news/home/20250325249430/en — 2026-12-07] [verificado: https://techcrunch.com/2026/10/20/otter.ai-raises-320-million-from-general-catalysts-growth-fund-for-its-meeting-tool/ — 2026-12-07]
- Granola: valuación de USD 1.500M en mar-2026, desde USD 250M en may-2025. [verificado: https://techcrunch.com/2026/03/25/granola-raises-125m-hits-1-5b-valuation-as-it-expands-from-meeting-notetaker-to-enterprise-ai-app/ — 2026-12-07]
- Lectura: el capital 2024–2026 se concentra en la reunión y lo que queda de ella (notas, acciones). Es captura pasiva; no hay evidencia de que se priorice la co-edición en vivo.

**Estudios que comparan cantidad y calidad**
- Rogelberg et al. 2006 (Journal of Applied Psychology, 980 empleados): el tiempo en reuniones no tiene relación general con el bienestar; el efecto negativo se concentra en personas muy orientadas a logros. La efectividad percibida de las reuniones se relaciona fuerte y directamente con actitudes laborales y bienestar (visto en el abstract). [verificado: https://www.sciencedaily.com/releases/2006/02/060224192947.htm — 2026-12-07] [verificado (snippet): https://www.interruptions.net/literature/Rogelberg-JAP06-2006-00819-008.pdf — 2026-12-07]
- Rogelberg et al. 2010 (Human Resource Management, n = 201 y n = 785): la satisfacción con las reuniones predice la satisfacción laboral aun controlando por pago y supervisión, y el vínculo es más fuerte cuantas más reuniones tiene la persona: la cantidad amplifica el peso de la calidad. [verificado: https://digitalcommons.unomaha.edu/psychfacpub/71 — 2026-12-07]
- Kauffeld y Lehmann-Willenbrock 2012 (92 reuniones grabadas): la interacción funcional (resolver problemas, planificar acciones) se asocia con más productividad del equipo y éxito organizacional 2,5 años después; la disfuncional pesa más. [verificado: https://journals.sagepub.com/doi/abs/10.1177/1046496411429599 — 2026-12-07]
- Calendly 2024 (1.244 trabajadores de EE.UU. y Reino Unido, vendedor): 81% dice que más reuniones productivas lo ayudarían; ~40% no recibe notas ni acciones de seguimiento; 55% califica como productivas las sesiones internas para resolver problemas. [verificado: https://calendly.com/newsroom/press-release/report-state-of-meetings-2024 — 2026-12-07]
- No hay ningún estudio controlado reciente que aísle cantidad contra calidad en reuniones virtuales: desconocido.

**Pizarras nativas vs externas**
- Microsoft Whiteboard: apps standalone retiradas el 16-oct-2026; sigue en Teams y web. Usuarios activos: desconocido. [verificado: https://support.microsoft.com/en-us/whiteboard/retirement-standalone-microsoft-whiteboard-apps — 2026-12-07]
- Zoom Whiteboard: sin cifras de uso; solo material del vendedor y un "Customers' Choice" de Gartner Peer Insights 2024. [verificado: https://www.zoom.com/es/compare/zoom-whiteboard-vs-miro-mural-lucid/ — 2026-12-07]
- Miro: Bending Spoons lo compra por ~USD 1.360M, ~92% por debajo de la valuación de 2021 (USD 17.500M); ~USD 600M de ARR, 4M+ usuarios pagos. TechCrunch lo atribuye a que las empresas consolidan en suites (sep-2026). [verificado: https://techcrunch.com/?p=3162593 — 2026-12-07]
- FigJam: sin métricas propias; dos tercios de los 13M+ MAU de Figma no son diseñadores (dato de toda la empresa, Q1 2025). [verificado: https://www.sec.gov/Archives/edgar/data/1579878/000162828025037014/figma424b4.htm — 2026-12-07]
- Retención de pizarras nativas vs externas: desconocido.

## Quién compra los add-ons de reunión (creencia 3)

**Adopción**
- Teams Premium: más de 3M de seats con ~400% de crecimiento interanual (Nadella, resultados de jul-2024); 10.000 clientes pagos en oct-2023. Es el último dato público. [verificado: https://www.uctoday.com/unified-communications/microsoft-teams-premium-surpasses-3-million-seats/ — 2026-12-07]
- Office365ITPros describe esos ingresos como chicos frente a la base de usuarios de Teams. [verificado: https://office365itpros.com/2023/08/29/teams-premium-trial-self-service/ — 2026-12-07]
- En los resultados de FY26 Microsoft no da cifras de Premium y destaca Copilot (30M+ seats pagos en Q4 FY26). [verificado: https://news.microsoft.com/source/2026/07/29/microsoft-cloud-and-ai-strength-fuels-fourth-quarter-results-4 — 2026-12-07]
- Attach rate: Redress Compliance (30–40 renovaciones asesoradas, 2024–2026) dice que Microsoft proponía Premium para el 30–50% de los seats, pero con datos de uso solo se justificaba el 10–20%. Consultor comercial, muestra no representativa. [verificado: https://redresscompliance.com/microsoft-teams-enterprise-negotiation — 2026-12-07]
- Zoom: MAU pagos de AI Companion +184% interanual en Q1 FY27 (may-2026, vendedor vía prensa). Business Plus: desconocido. [verificado: https://www.uctoday.com/unified-communications/zoom-reports-1-24bn-q1-revenue-as-ai-companion-users-surge-184/ — 2026-12-07]
- Google Workspace: en ene-2025 discontinuó los add-ons de Gemini (USD 20) y de "AI Meetings & Messaging", los incluyó en los planes y subió Business Standard de USD 12 a 14. [verificado: https://www.pcworld.com/article/2578255/google-couldnt-sell-ai-for-workspace-so-it-upped-the-price-and-bundled.html — 2026-12-07]
- Webex: desconocido.

**Quién impulsa la compra**
- Desde sep-2023 cualquier usuario puede iniciar un trial de Teams Premium de 60 días sin medio de pago; la compra self-service viene habilitada por defecto y el admin puede bloquearla. [verificado: https://office365itpros.com/2023/08/29/teams-premium-trial-self-service/ — 2026-12-07] [verificado: https://learn.microsoft.com/en-us/microsoft-365/commerce/subscriptions/manage-self-service-purchases-admins — 2026-12-07]
- En un foro de Jamf (sep-2025 a mar-2026), admins tratan el botón "Unlock Premium" como publicidad y buscan cómo desactivarlo (foro, muestra mínima). [verificado: https://community.jamf.com/general-discussions-2/microsoft-teams-disable-unlock-premium-56234 — 2026-12-07]
- Directions on Microsoft (abr-2026) recomienda licenciar Premium por escenario (organizadores de eventos, ejecutivos, reuniones sensibles) y desaconseja la compra masiva. Quien asigna es IT o procurement. [verificado: https://www.directionsonmicrosoft.com/reports/teams-premium-goes-beyond-meetings-and-webinars/ — 2026-12-07]
- Evidencia directa de Team Leads presionando a IT por funciones de reunión: desconocido (Reddit no fue accesible).

**Por qué se declina**
- Encuesta específica de motivos de rechazo: desconocido.
- Indirecto: el valor se concentra en pocos roles (Directions, Redress, ya citados).
- Indirecto: se superpone con Copilot (las recaps inteligentes están en ambos); Gartner (jun-2025) sugiere Premium como alternativa barata a Copilot cuando solo se necesitan recaps. [verificado: https://www.techtarget.com/enterprise-software/tip/Comparing-Microsoft-Teams-Premium-vs-Copilot-in-Teams — 2026-12-07] [verificado: https://www.techpartner.news/news/gartner-microsoft-copilot-hype-offset-by-roi-and-readiness-realities-618118 — 2026-12-07]
- Indirecto: en abr-2026 Microsoft pasó a la base los eventos avanzados que antes eran de Premium (Directions, ya citado).

**Análogos**
- Slack (S-1 de 2019): solo el 8% de los ingresos venía de conversión directa de free a pago; el crecimiento estaba en las 575+ cuentas de más de USD 100k, con ciclos de venta de Enterprise Grid de varios meses. [verificado: https://www.saastr.com/5-interesting-learnings-from-slack-as-it-gets-ready-to-ipo — 2026-12-07] Slack nunca publicó la adopción de Grid. [verificado: https://www.techtarget.com/enterprise-software/news/252440815/Number-of-Slack-users-soars-but-Enterprise-Grid-adoption-unclear — 2026-12-07]
- Miro: entra por un individuo y se expande con un vendedor enterprise; un cliente atribuye el rollout a toda la empresa al SSO y el provisioning (vendedor). [verificado: https://miro.com/blog/scale-ups-program/ — 2026-12-07]
- Zylo 2026: las apps pagadas por gastos son el 45% de las aplicaciones pero solo el 3,7% del gasto (vendedor; otra página de Zylo da cifras distintas). [verificado: https://zylo.com/blog/top-expensed-saas-applications — 2026-12-07]
- Mecanismo típico: uso disperso → un vendedor detecta la señal → IT consolida por seguridad o SSO. La presión directa del usuario sobre IT no aparece documentada. [conocimiento del modelo — verificar]

## Pymes que bajan de plan (creencia 6)

**Uso de las suites en pymes**
- No hay estudio independiente sobre qué módulos de Microsoft 365 usan las empresas de menos de 100 empleados. Lo que circula viene de vendedores de optimización de licencias sin método explícito ("las pymes usan menos del 40% de las funciones"). [verificado (snippet): https://blog.licenseiq.app/post/m365-cost-savings-for-smbs-the-2026-strategy-to-reclaim-35-of-your-budget — 2026-12-07] [verificado (snippet): https://www.argentumit.com/blog/microsoft-365-for-small-business-features-youre-probably-paying-for-but-not-using — 2026-12-07]
- Okta "SMBs at Work 2025": entre sus clientes chicos, Google Workspace desplazó a Microsoft 365 como app más popular (vendedor, muestra de clientes de Okta). [verificado: https://www.okta.com/resources/research/smb-businesses-at-work/ — 2026-12-07] Que Okta defina "SMB" como menos de 2.000 empleados: [conocimiento del modelo — verificar]
- Cledara (mar-2026, transacciones de sus clientes): Microsoft 57,5%, Google Workspace 55,7%, Slack 54,5%, Zoom 37,3%. Sugiere herramientas superpuestas (vendedor). [verificado: https://cledara.com/blog/50-most-popular-saas-tools-2026 — 2026-12-07]
- Ramp: Teams aparece como compra directa en el 9% de las pymes que compran comunicación, contra 21–22% en mid-market y enterprise. No cuenta a quien tiene Teams dentro del bundle. [verificado: https://ramp.com/vendors/microsoft-teams — 2026-12-07]
- Vodafone vía UC Today (sep-2024): WhatsApp es la app de comunicación más usada por pymes (47%), Teams segunda (22%). Sin muestra ni país informados. [verificado: https://www.uctoday.com/unified-communications/is-whatsapp-quietly-the-most-popular-enterprise-comms-platform/ — 2026-12-07]

**Bajas y migraciones**
- Suba de Microsoft 365 desde el 1-jul-2026: Business Basic USD 6 → 7, Standard 12,50 → 14, Premium sin cambio en 22. Teams standalone queda fuera de la suba, así que la distancia entre Basic y Teams Essentials crece. [verificado: https://www.theregister.com/2025/12/05/microsoft_365_prices_up_2026 — 2026-12-07] [verificado: https://www.microsoft.com/licensing/news/2026-M365-Packaging-Pricing-Updates-FAQ — 2026-12-07]
- Suites sin Teams disponibles en todo el mundo desde el 1-nov-2025, entre USD 1,60 (Basic) y 8,55 (E3/E5) más baratas. [verificado: https://www.microsoft.com/en-us/microsoft-365/blog/2025/09/12/evolving-our-productivity-offerings-to-resolve-european-competition-concerns-about-teams/ — 2026-12-07]
- Un analista de Gartner (sep-2026) dice que quienes dejan Microsoft 365 por Google lo hacen "por despecho" y que Google sale ~USD 2 más caro sumando telefonía y seguridad; sin encuesta detrás. [verificado: https://theregister.com/saas/2026/09/15/most-people-who-quit-m365-for-google-do-it-out-of-spite-but-theres-no-roi-in-that/5296460 — 2026-12-07]
- Google tiene una encuesta encargada (Hypothesis Group, 2025, incluye empresas de 5–99 empleados), no revisada por dentro (vendedor). [verificado (snippet): https://services.google.com/fh/files/misc/google_workspace_v_microsoft_365_final_report_101525.pdf — 2026-12-07]
- Bajas de Premium o Standard a Basic o Essentials, o pases a Zoho, Slack o WhatsApp: desconocido.

**Precios de las opciones livianas** (USD por usuario por mes, lista, consultados 2026-12-07)

| Opción | Anual | Mensual | Etiqueta |
|---|---|---|---|
| Teams Essentials | 4,00 (sin suba en 2026) | desconocido | [verificado (snippet): microsoft.com/microsoft-teams/compare-microsoft-teams-options — 2026-12-07] |
| Microsoft 365 Business Basic | 7,00 (desde 1-jul-2026) | desconocido | [verificado: theregister.com, ya citado] |
| Business Basic sin Teams | ~5,40 | desconocido | Cálculo propio (7 − 1,60), verificar |
| Google Workspace Business Starter | 7,00 | 8,40 | [verificado: https://knowledge.workspace.google.com/admin/billing/ai-features-and-pricing-updates-for-google-workspace-business-editions — 2026-12-07] |
| Zoho Workplace Standard | desconocido (terceros: 3–4) | desconocido | [conocimiento del modelo — verificar] |
| Slack Pro | 7,25 | 8,75 | [verificado (snippet): slack.com/pricing/pro — 2026-12-07] |

**Suite vs herramientas sueltas**
- LSA (jun-2019, muestra no informada): 79% de las pymes dice preferir un único proveedor, pero solo 7% consolidó. [verificado: https://www.localogy.com/?p=28568 — 2026-12-07]
- BCG 2025 (300+ ejecutivos, no solo pymes): con poco soporte de IT se tiende a la suite; con operación compleja, a herramientas especializadas. El costo es la preocupación #1 en ambos grupos. [verificado (snippet): https://www.bcg.com/publications/2025/seven-questions-smarter-applications-strategy — 2026-12-07]
- Encuestas de Capterra, TechAisle o Spiceworks sobre suite vs herramientas sueltas en pymes: desconocido.

## Chat de Teams vs Slack y Google Chat (creencia 7)

**Coexistencia**
- Okta Businesses at Work 2025: entre sus clientes con Microsoft 365, el 40% usa también Slack (38% el año anterior) y el 48% Google Workspace (datos nov-2023 a oct-2024, vendedor, muestra de clientes de Okta). [verificado: https://www.okta.com/ja-jp/newsroom/press-releases/okta-releases-results-of-businesses-at-work-2025/ — 2026-12-07]
- 48% de esas empresas usa Zoom aunque tenga Teams (SC World). [conocimiento del modelo — verificar; página con 403]
- Stack Overflow, desarrolladores, herramientas síncronas: Teams pasó de 25,6% (2020) a 53,1% (2024); Slack bajó de 53,0% a 43,9%. [verificado: https://stackoverflow.blog/2026/10/01/a-look-back-before-we-look-forward-a-developer-survey-retrospective/ — 2026-12-07] Cifras de 2025: desconocido.
- Porcentaje de solapamiento Slack/Teams de Zylo, Productiv o Gartner: desconocido.

**Preferencia y satisfacción**
- G2: Slack 4,5/5 (~39k reseñas), Teams 4,4/5 (~19k); facilidad de uso 9,2 vs 8,8; Teams mejor en búsqueda con IA. Capterra, facilidad de uso: 4,6 vs 4,4. [conocimiento del modelo — verificar; páginas con 403, visto en snippets]
- Productiv (2021, ~175k usuarios de Slack y ~70k de Teams): mandan al menos un mensaje en el día 37% en Slack vs 14% en Teams; mensajería grupal en 30 días 92% vs 11%; reuniones en 30 días 62% en Teams vs 12% en Slack. [verificado: https://techradar.com/news/workers-are-actually-far-more-obsessed-with-slack-than-microsoft-teams — 2026-12-07]
- Quejas recurrentes sobre el chat de Teams: lentitud, búsqueda, notificaciones, integraciones (foro, anecdótico). [verificado: https://techcommunity.microsoft.com/discussions/communityquestions/anyone-else-feel-like-teams-is-turning-into-slack-but-slower/4450761/replies/4451677 — 2026-12-07]
- Preferencia de ingeniería por Slack: solo anécdotas; dato cuantitativo por segmento desconocido.

**Migraciones**
- Disney (2024), Slack → Teams tras una brecha de seguridad; malestar de empleados según Blind vía Business Insider (anónimo). [verificado: https://www.uctoday.com/collaboration/disney-says-let-it-go-to-slack-will-go-the-distance-with-microsoft-teams/ — 2026-12-07]
- University of Arizona (abr-2026), Slack → Teams para unificar (80% ya usaba Teams); adaptación "mixta"; las integraciones quedaron para después. [verificado: https://it.arizona.edu/news/evolving-together-journey-slack-teams — 2026-12-07]
- Domino's UK (2019): estandarizó en Teams; Slack siguió en nichos, "dying out" según el CISO, por costumbre más que por rechazo. [verificado: https://www.itpro.com/agile-working/33528/it-pro-panel-why-collaboration-platforms-are-so-hard-to-deploy — 2026-12-07]
- Datos sistemáticos de satisfacción o uso tras una consolidación forzada: desconocido.
- Caso antimonopolio UE: la Comisión aceptó los compromisos de Microsoft el 12-sep-2025, sin multa (suites sin Teams, interoperabilidad, portabilidad; 7 y 10 años). [verificado: https://www.theregister.com/2025/09/12/eu_regulators_let_microsoft_off/ — 2026-12-07]
- Slack subió Business+ de USD 12,50 a 15 (anual) el 17-jun-2025 y restringió la API para apps fuera del Marketplace (29-may-2025). Suben el costo de mantener Slack en paralelo; no hay evidencia de que hayan causado migraciones. [verificado: https://slack.com/blog/news/june-2025-pricing-and-packaging-announcement — 2026-12-07] [verificado: https://docs.slack.dev/changelog/2025/05/29/rate-limit-changes-for-non-marketplace-apps — 2026-12-07]

**Tamaño**
- Teams: 320M de MAU (FY24 Q1, oct-2023), último dato oficial. [verificado: https://office365itpros.com/2023/10/26/teams-number-of-users-320-million/ — 2026-12-07]
- Slack: DAU/MAU recientes desconocidos; se posiciona como "agentic OS" desde Dreamforce 2025. [conocimiento del modelo — verificar]
- Google Chat: desconocido.

## Impacto en creencias

| Creencia (de overview.md) | Veredicto | Evidencia |
|---|---|---|
| [product] [value] El dolor principal es la cantidad y la duración de las reuniones, no lo que pasa dentro. (Rival de colaboracion-en-vivo.) | contradice (parcial) | Rogelberg 2006/2010: la calidad dentro de la reunión predice la satisfacción y la cantidad la amplifica [verificado: digitalcommons.unomaha.edu/psychfacpub/71 — 2026-12-07]. El capital fue a herramientas dentro de la reunión (Otter, Granola, pivot de Fellow) y las de reducción cerraron o fueron absorbidas (Clockwise, Reclaim) [verificado: techcrunch.com, thestack.technology, betakit.com — 2026-12-07]. No dice nada sobre co-edición en vivo: lo que se paga es captura pasiva. |
| [product] [viability] Si las funciones avanzadas resolvieran la colaboración en vivo, los Team Leads presionarían a IT para pagar Max — mitad "los Team Leads presionan a IT" | contradice (parcial) | El canal bottom-up existe (trial y compra self-service de Teams Premium) y IT lo bloquea [verificado: learn.microsoft.com, community.jamf.com — 2026-12-07]. En los análogos el upgrade enterprise lo cierran ventas e IT consolidando [verificado: saastr.com, miro.com — 2026-12-07]. No aparece presión directa documentada. |
| …misma creencia — mitad "no se vende porque el valor no se ve, no por el precio" | apoya (parcial), con matiz | El valor de las funciones premium de reunión se concentra en el 10–20% de los seats [verificado: redresscompliance.com — 2026-12-07], se superpone con Copilot y parte se pasó a la base. Es valor focalizado más que invisible, y el precio pesa cuando se aplica a toda la cuenta; Google eliminó su add-on y lo metió en el plan [verificado: pcworld.com — 2026-12-07]. |
| [product] [viability] Las cuentas de menos de 100 licencias que bajan de plan solo usan chat y reuniones básicas | no dice nada (indicios laterales a favor) | No hay datos de uso por módulo. El mercado ya ofrece "solo chat y reuniones" (Teams Essentials USD 4, suites sin Teams) [verificado: microsoft.com — 2026-12-07]. Queda abierta otra explicación: costo u otras herramientas (WhatsApp, Slack, Zoom), no funciones de más. |
| [product] [value] Con Slack o Google Chat activo, el chat de Teams se usa solo porque es obligatorio | contradice (débil); el centro no se puede responder | Diferencias de rating chicas (0,1–0,4) [conocimiento del modelo — verificar]; migraciones forzadas con adaptación "mixta" y Slack que persiste por costumbre o integraciones [verificado: it.arizona.edu, itpro.com — 2026-12-07]. A favor, débil: Slack tiene mucho más engagement de chat (Productiv 2021) [verificado: techradar.com — 2026-12-07]. |
| [product] [value] Los Team Leads se van a herramientas externas porque las de Teams no sirven, no porque no las conozcan | no dice nada en esta corrida | Cubierta en el research del 2026-12-03. |
| [opportunity: colaboracion-en-vivo] [value] Co-edición externa en ≥30% de las sesiones y ≥15 minutos perdidos | no dice nada en esta corrida | Cubierta en el research del 2026-12-03. Calendly 2024: ~40% no recibe notas ni acciones de seguimiento (vendedor), indirecto. |
| [opportunity: colaboracion-en-vivo] [viability] Gasto externo ≥ USD 8 por usuario cubierto en ≥25% de las cuentas | no dice nada en esta corrida | Cubierta (y contradicha) en el research del 2026-12-03. |

Este cuadro no modifica `overview.md`: si alguna creencia pasa a `weakened`, lo decide `/review-evidence` con este archivo como evidencia.

## Qué sigue necesitando research primario

**Datos propios** (telemetría que ya existe):
- Uso por módulo en las cuentas de menos de 100 licencias que bajaron de plan, contra las que renovaron (creencia 6).
- Uso del chat de Teams en el 37% de organizaciones con Slack o Google Chat, contra el resto, y qué tipo de conversación queda en cada herramienta (creencia 7).
- Cuántas cuentas bloquean hoy la compra self-service, y cuántos trials iniciados por usuarios terminan en compra (creencia 3).

**Encuesta** (`/design-survey` — cuántos, cada cuánto, cuánto):
- A Team Leads: qué duele más, la cantidad de reuniones o lo que pasa adentro, y en qué tipo de reunión (creencia 5; ya está en la agenda del brief de colaboracion-en-vivo).
- A compradores de IT: qué parte de los usuarios usaría funciones avanzadas de reunión; si licenciarían por rol o por cuenta (creencia 3b).
- A cuentas chicas que bajaron de plan: qué usan y a qué se fueron (creencia 6).

**Entrevistas** (`/design-interview` — por qué, qué hacen hoy):
- A compradores de IT: quién les pidió funciones de reunión en el último año y qué hicieron con el pedido (creencia 3a).
- A Team Leads de equipos con Slack: qué harían si IT permitiera elegir, y por qué (creencia 7).
- A cuentas chicas que bajaron: si fue por funciones de más, por costo o porque ya usaban otras herramientas (creencia 6).
