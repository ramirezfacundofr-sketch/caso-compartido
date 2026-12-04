---
source: secondary
method: web
date: 2026-12-03
question: ¿Qué ofrece el mercado (y Teams) para co-trabajar en vivo dentro de reuniones, cuánto se cobra por eso, si la consolidación de SaaS es motivo de compra en empresas tecnológicas grandes, y si el dolor está en la cantidad de reuniones o en lo que pasa dentro?
opportunity: colaboracion-en-vivo
---

# Research: colaboración en vivo en sesiones de trabajo — mercado

Método: búsqueda web en 4 líneas paralelas (competidores, alternativas, precios, tendencias y posicionamiento). Cada afirmación lleva `[verificado: URL — fecha de consulta]` o `[conocimiento del modelo — verificar]`. Varias fuentes son del propio vendedor y se marcan así. Este research describe el **mercado**: no verifica creencias sobre los usuarios del segmento.

**Resumen.** Tres hallazgos cambian decisiones:

1. **El gasto en herramientas externas por usuario cubierto está muy por debajo de USD 8.** Miro y Mural no cobran a invitados; el contrato mediano de Miro ronda USD 17k/año (≈ USD 1,4 por usuario cubierto en una cuenta de 1.000 empleados); FigJam cuesta USD 3–5 por asiento. Consolidar ese gasto no financia el upgrade: habría que venderlo como reemplazo de capacidades, no como ahorro.
2. **La barrera para co-trabajar dentro de Teams no es técnica sino de identidad y licencia por participante.** Teams ya permite apps interactivas en el escenario de la reunión; lo que frena es la cuenta propia que exige cada herramienta, la doble aprobación de administradores y los huecos con invitados. Whiteboard no tiene ese problema y aun así pierde, por profundidad y por falta de persistencia para externos.
3. **Microsoft está consolidando hacia Copilot, no invirtiendo en pizarra.** Retiro de la app de Whiteboard, recorte de Loop, suba de precios justificada con IA. El espacio que parece vacío es la manipulación nativa del contenido por todos los participantes, sin cuenta extra. Zoom eligió pizarra nativa sin login; Google delegó en socios. Nadie mostró cuál retiene mejor.

**Desajustes entre el caso y el mercado real:** "Business Max" no existe como SKU; el análogo más cercano es Teams Premium (USD 10, sin herramientas de co-edición). La diferencia real entre Business Standard y Business Premium es exactamente USD 8. Los planes Business tendrían tope de 300 usuarios [conocimiento del modelo — verificar], por lo que en el mercado real cuentas como las del segmento suelen estar en E3/E5. Se trabaja con los datos del caso; solo se marca la diferencia.

## Competidores directos y lo que ya existe en Teams

**Microsoft Teams**
- Whiteboard: la app standalone (Windows, iOS, Android) se retira el 16-oct-2026; Whiteboard en reuniones de Teams y en la web sigue. Los pizarrones heredados no migrados se borran. Las fechas difieren entre avisos oficiales. [verificado: https://support.microsoft.com/en-us/whiteboard/retirement-standalone-microsoft-whiteboard-apps — 2026-12-03] [verificado: https://mc.merill.net/message/MC1441775 y https://mc.merill.net/message/MC1469557 — 2026-12-03]
- Control de edición de Whiteboard en reunión: todos editan o solo el organizador (foro Microsoft Q&A, no oficial). [verificado: https://learn.microsoft.com/en-us/answers/questions/4422414/ — 2026-12-03]
- Componentes Loop en notas de reunión: requieren solo OneDrive/SharePoint. Se retiraron de Word web (sep-2025) y se retiran de OneNote web (sep-2026); Loop converge con Copilot Pages. [verificado: https://learn.microsoft.com/en-us/microsoft-365/loop/loop-requirements — 2026-12-03]
- Facilitator (agente de Copilot): notas colaborativas en tiempo real editables por todos, timers, agenda. Requiere licencia Microsoft 365 Copilot; no funciona en reuniones externas. [verificado: https://learn.microsoft.com/en-us/microsoftteams/facilitator-teams — 2026-12-03]
- Excel Live: edición en vivo en reuniones de **25 invitados o menos**; no edita en móvil. [verificado: https://support.microsoft.com/en-us/teams/meetings-events/excel-live-in-microsoft-teams-meetings — 2026-12-03]
- PowerPoint Live: cada asistente navega el deck, pero no co-edita. [conocimiento del modelo — verificar]
- Anotaciones colaborativas sobre pantalla compartida (basadas en Whiteboard) extendiéndose a todos los participantes, con aprobación de quien comparte; disponibilidad general no confirmada. [verificado: https://mc.merill.net/message/MC1019312/compare/2026-05-13T16-22-01-04Z/2025-09-24T19-22-35-297Z — 2026-12-03]
- Apps de terceros en el escenario de la reunión ("share to stage", interactivo): Miro, Mural y Lucidspark fueron socios de lanzamiento en 2021. Live Share es el SDK con cursores compartidos y entintado. [verificado: https://techcommunity.microsoft.com/t5/microsoft-teams-blog/beyond-sharing-your-screen-interactive-collaboration-with-apps/ba-p/2709595 — 2026-12-03] [verificado: https://developer.microsoft.com/en-us/microsoft-teams/liveshare — 2026-12-03]

**Zoom Workplace**
- Zoom Whiteboard se abre desde la barra de la reunión; todos los participantes acceden sin link ni login; el host puede bloquearlo. [verificado: https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0058148 — 2026-12-03]
- Hasta 1.000 editores según Zoom. [verificado: https://explore.zoom.us/media/whiteboard-security-and-privacy-faq.pdf — 2026-12-03]
- Zoom Docs pasó a llamarse Zoom Canvas, incluido en la licencia paga; AI Companion incluido en planes pagos. [verificado: https://www.zoom.com/en/products/collaborative-docs/ — 2026-12-03]
- Lectura: pizarra nativa sin fricción. Prueba que un vendedor grande trata la co-edición en reunión como función básica; no prueba que empresas Microsoft-first cambien por eso.

**Google Workspace**
- Jamboard cerró el 31-dic-2024; Google delegó la pizarra en FigJam, Lucidspark y Miro. [verificado: https://workspaceupdates.googleblog.com/2023/09/the-next-phase-of-digital-whiteboarding-for-google-workspace.html — 2026-12-03]
- SDK de add-ons de Meet para que esas apps ocupen el escenario (GA sep-2024); llega a equipos de sala Android desde may-2026. [verificado: https://workspaceupdates.googleblog.com/2024/09/google-meet-add-ons-sdk-is-now-available.html — 2026-12-03] [verificado: https://workspaceupdates.googleblog.com/2026/05/whiteboarding-add-ons-meet-hardware-android.html — 2026-12-03]
- Gemini en Meet: notas y "Ask Gemini" (Business Standard desde ene-2026); es IA de notas, no co-edición. [verificado: https://workspaceupdates.googleblog.com/2026/01/ask-gemini-google-meet-expansion-business-standard.html — 2026-12-03]
- Lectura: socios en vez de pizarra propia. Prueba que la demanda existe y se cubre con especialistas; no prueba que una pizarra nativa gane.

**Slack**
- Huddles con canvas de notas compartido, hasta 2 personas compartiendo pantalla a la vez y dibujo sobre la pantalla (solo escritorio); 50 participantes en planes pagos. Notas con IA solo en planes pagos y sin externos. [verificado: https://slack.com/help/articles/4402059015315 — 2026-12-03] [verificado: https://slack.com/help/articles/31377193680019 — 2026-12-03]
- Lectura: reunión liviana para equipos tech; no pensada para talleres de más de 5 personas.

## Alternativas y no-consumo

- No hay encuesta independiente que mida qué combinaciones usan las empresas tecnológicas grandes en sesiones en vivo. La evidencia es de vendedores o anecdótica.
- Entre facilitadores, Miro y Mural son las pizarras dominantes (SessionLab, muestra autoseleccionada; en pandemia Mural 39%, Miro 24,6%). [verificado: https://www.sessionlab.com/blog/online-facilitation/ — 2026-12-03]
- Miro declara 100M+ usuarios, 250.000 organizaciones y 99% del Fortune 100 (dato del vendedor). [verificado: https://miro.com/enterprise?year=2026 — 2026-12-03]
- En retrospectivas, Google Docs/Sheets aparece como el default informal; Confluence sirve para documentar, no para discutir en vivo; Jira es el destino de las acciones (blogs y foros, señal). [verificado: https://www.scrum.org/node/36377 — 2026-12-03] [verificado: https://dev.to/christian_heidemeyer_bc79/whiteboard-tools-vs-retrospective-software-whats-better-2ak3 — 2026-12-03]
- Lucid (vendedor): más del 60% sale de las reuniones sin próximos pasos claros (2025). [verificado: https://lucid.co/blog/work-acceleration-survey-2025 — 2026-12-03]
- No-consumo (compartir pantalla y que una persona maneje): **desconocido**, sin cifras.

**Integraciones con Teams y sus límites**
- Solo organizador y presentadores ponen la app en el escenario; los anónimos no la ven. Microsoft recomienda modo colaborativo en reuniones chicas y solo lectura en grandes o cuando solo una persona tiene la licencia premium. [verificado: https://learn.microsoft.com/en-us/microsoftteams/platform/apps-in-teams-meetings/build-apps-for-teams-meeting-stage — 2026-12-03]
- Las apps no funcionan en reuniones instantáneas de canal ni en canales compartidos; no disponibles en GCC High ni DoD. [verificado: https://learn.microsoft.com/en-us/microsoftteams/platform/apps-in-teams-meetings/teams-apps-in-meetings — 2026-12-03]
- Miro: requiere cuenta Miro, puede requerir habilitación del admin, solo lectura en móvil; según Miro, los invitados de Teams no pueden usar apps en reuniones (contradice a Microsoft). Reportes de errores de SSO. [verificado: https://help.miro.com/hc/en-us/articles/4406387211538 — 2026-12-03] [verificado: https://community.miro.com/ask-the-community-45/sso-error-20475 — 2026-12-03]
- Mural: membresía y doble aprobación (admin de Microsoft y admin de Mural). [verificado: https://mural.co/blog/mural-app-for-microsoft-teams — 2026-12-03]
- FigJam: solo planes pagos; "+ Add App" solo en reuniones programadas. [verificado: https://help.figma.com/hc/en-us/articles/7405452518423 — 2026-12-03]
- Lucidspark: pestaña de canal y escenario de reunión; requiere cuenta Lucidspark. [verificado: https://help.lucid.co/hc/en-us/articles/15997078015124 — 2026-12-03]

**Por qué prefieren las especializadas**
- Capterra: Miro 4,7 (1.685 reseñas), Whiteboard 4,4 (158). En G2, "Limited Features" es una queja principal de Whiteboard frente a Miro. Miro también recibe quejas de lentitud con muchos usuarios. [verificado: https://www.capterra.com/compare/128955-203470/Miro-vs-Microsoft-Whiteboard — 2026-12-03] [verificado: https://www.g2.com/compare/microsoft-whiteboard-vs-miro — 2026-12-03]
- "No la encuentran": hilos de Tech Community sobre Whiteboard ausente de la bandeja de compartir, por política del usuario; mayoría de 2020–2023. [verificado: https://techcommunity.microsoft.com/t5/microsoft-teams/whiteboard-not-available-in-meeting-share-tray/m-p/3815555 — 2026-12-03]
- Externos en Whiteboard: solo colaboran durante la reunión, sin acceso posterior; no soportado para invitados en pestañas de canal. [verificado: https://learn.microsoft.com/en-us/microsoft-365/whiteboard/manage-sharing-organizations — 2026-12-03]
- Loop frente a Notion/Confluence: críticas por falta de backup y exportación masiva (comentario de foro); su ventaja es de distribución (incluido en E3/E5). [verificado: https://sacra.com/chat/h/cbeadcca-c338-49d8-be66-4aeeb23b8859/ — 2026-12-03]

**Fricciones en empresas grandes**
- El admin puede bloquear apps de terceros o aprobarlas una a una; se forma cola de aprobación. [verificado: https://learn.microsoft.com/en-us/microsoftteams/teams-app-permission-policies — 2026-12-03]
- Miro vende el control como complemento pago (Enterprise Guard). Atlassian (competidor) empuja a eliminar Miro y Mural consolidando en Confluence. [verificado: https://miro.com/marketplace/category/enterprise-guard — 2026-12-03] [verificado: https://www.atlassian.com/blog/confluence/the-hidden-cost-of-standalone-digital-whiteboards — 2026-12-03]

## Precios y modelos de negocio

Precios de lista en USD por usuario por mes, consultados el 2026-12-03.

| Producto | Plan | USD/usuario/mes | Modelo | Etiqueta |
|---|---|---|---|---|
| Miro | Starter | 8 anual | Por miembro; visitantes con link gratis | [verificado: https://miro.com/pricing/ — 2026-12-03] |
| Miro | Business | 20 anual | Por miembro; invitados ilimitados gratis; SSO | [verificado: https://miro.com/pricing/ — 2026-12-03] |
| Miro | Enterprise | contactar ventas (mín. 30 miembros) | SCIM, auditoría, residencia de datos | [verificado: https://miro.com/pricing/ — 2026-12-03] |
| Mural | Team+ / Business | 9,99 anual (12 mensual) / 17,99 anual | Por miembro; visitantes gratis | [verificado: https://www.mural.co/pricing — 2026-12-03] |
| Mural | Enterprise | contactar ventas | SCIM, BYOK | [verificado: https://www.mural.co/pricing — 2026-12-03] |
| FigJam (asiento Collab) | Professional / Organization / Enterprise | 3 / 5 / 5 | Por tipo de asiento; View gratis | [verificado: https://www.figma.com/pricing/ — 2026-12-03] |
| Lucidspark / Lucidchart | Team | 9–10 anual, mín. 3 usuarios | Por usuario | [verificado (agregadores, no la página oficial): https://www.capterra.com/p/211643/LucidSpark/pricing/ — 2026-12-03] |
| Lucid Suite | Team / Enterprise | desconocido | Bundle a pedido | — |
| Microsoft 365 | Business Basic / Standard / Premium (con Teams, anual, desde 1-jul-2026) | 7 / 14 / 22 | Por usuario | [verificado: https://www.microsoft.com/licensing/news/2026-m365-packaging-pricing-updates — 2026-12-03] |
| Microsoft 365 | E3 / E5 (con Teams) | 39 / 60 | Por usuario | [verificado: misma URL — 2026-12-03] |
| Teams Premium | add-on | 10 anual | Por usuario | [verificado: https://www.microsoft.com/en-us/microsoft-teams/premium — 2026-12-03] |
| Copilot Business | add-on | 21 anual (promo 18 hasta 31-dic-2026) | Por usuario | [verificado: https://www.microsoft.com/en-us/microsoft-365-copilot/pricing-new — 2026-12-03] |
| Zoom Workplace | Pro / Business / Business Plus | 14,16 / 18,33 / 24,50 anual | Por usuario | [verificado (terceros; página oficial dio 404): https://tldv.io/blog/zoom-pricing/ — 2026-12-03] |
| Google Workspace | Starter / Standard / Plus | 7 / 14 / 22 anual | Por usuario; Gemini incluido | [verificado: https://workspace.google.com/pricing — 2026-12-03] |
| Slack | Pro / Business+ | 7,25 / 15 anual | Por usuario | [verificado: https://slack.com/pricing — 2026-12-03] |

- "Business Max" no aparece en ninguna lista de precios de Microsoft; se toma como plan del caso. La diferencia real Standard → Premium (USD 8) compra seguridad (Intune, Defender, Entra), no funciones de reunión. [conocimiento del modelo — verificar]
- Teams Premium: desde abril de 2026 los town halls y webinars avanzados pasaron a la base; quedan en Premium recaps inteligentes, marca de agua, E2EE, branding avanzado. Con descuento EA quedaría en USD 8–9 (estimación de terceros). [verificado (blogs de terceros): https://jesscoburn.com/blog/microsoft-teams-april-2026-licensing-changes.md y https://redresscompliance.com/microsoft-teams-premium-licensing-upgrade-worth-it.html — 2026-12-03]
- Whiteboard, Loop y Copilot Chat vienen en la base. [conocimiento del modelo — verificar]
- Microsoft 365 Copilot enterprise: USD 30. [conocimiento del modelo — verificar]

**Orden de magnitud del mercado**
- Miro: ~USD 600M de ARR (sep-2026, reportado por la empresa), ~4M usuarios pagos, 250k+ organizaciones, 750+ cuentas de más de USD 100k de ARR. Bending Spoons la compró por ~USD 1.355M (cierre 26-oct-2026). Cálculo propio: ~USD 12,5 por usuario pago por mes. [verificado: https://valueaddvc.com/blog/miro-revenue-2026-600m-arr-and-the-1-355b-bending-spoons-acquisition y https://thenextweb.com/news/bending-spoons-completes-miro-deal — 2026-12-03]
- Contrato mediano de Miro: USD 16,5k–17,4k por año, con ~15% de descuento. [verificado: https://vendr.com/buyer-guides/miro — 2026-12-03]
- Mural: ~USD 125M de ARR en 2024 (estimación de Sacra). [verificado: https://sacra.com/research/mural — 2026-12-03]
- Pizarras colaborativas: pocos miles de millones de USD; Gartner la describe como mercado maduro. [verificado: https://www.mordorintelligence.com/industry-reports/collaborative-whiteboard-software-market — 2026-12-03]
- Cálculo propio: con un contrato de ~USD 17k/año, una cuenta de 1.000 empleados gasta ~USD 1,4 por usuario cubierto por mes en Miro.

## Posicionamiento

- Microsoft Teams: apuesta 2025–26 en agentes (Facilitator con agenda y notas en vivo, requiere Copilot). La suba de M365 de julio de 2026 (~9–25% según SKU) se justifica con Copilot Chat, agentes y seguridad, no con colaboración en vivo. [verificado: https://support.microsoft.com/en-US/teams/copilot/facilitator-in-microsoft-teams-meetings — 2026-12-03] [verificado: https://www.theregister.com/2025/12/05/microsoft_365_prices_up_2026 — 2026-12-03]
- Zoom: IA central incluida en planes pagos; capa de agentes cobrada aparte. [verificado: https://www.zoom.com/en/compare/zoom-vs-other-ai-tools/ — 2026-12-03]
- Google: dejó de cobrar Gemini como add-on y subió los planes ~USD 2 (ene-2025). [verificado: https://9to5google.com/2025/01/15/google-workspace-price-increase-2025/ — 2026-12-03]
- Slack: "agentic work OS", con notas de IA en huddles y canvas completados por IA (mensaje del vendedor). [verificado: https://slack.com/blog/news/dreamforce-slack-native-ai — 2026-12-03]
- Miro: "AI Innovation Workspace"; según Miro, Mural apunta a talleres y FigJam a equipos de diseño (comparativa del vendedor). [verificado: https://miro.com/compare/miro-vs-mural — 2026-12-03]
- **Espacio saturado:** resúmenes, transcripción y acciones pendientes con IA, incluidos en la base de casi todas las suites.
- **Espacio que parece vacío:** manipulación nativa del contenido por todos los participantes dentro de la reunión, sin cuenta extra (inferencia a partir de lo anterior).
- Copilot se compra con cautela: en una encuesta de Gartner de 2025, 40% en piloto y solo 5% de quienes terminaron el piloto pasaba a despliegue amplio. [verificado: https://www.techpartner.news/news/gartner-microsoft-copilot-hype-offset-by-roi-and-readiness-realities-618118 — 2026-12-03]

## Tendencias

**Consolidación de SaaS**
- El número de apps se mantiene estable; las empresas grandes suman ~21 apps nuevas por mes; el 81% del gasto SaaS lo controlan las áreas de negocio y el 15% IT; 36% de licencias sin usar (Zylo 2026, vendedor). [verificado: https://zylo.com/news/2026-saas-management-index — 2026-12-03]
- El gasto en apps nativas de IA creció 393% interanual en empresas de más de 10.000 empleados; se reemplazan apps para hacer lugar a la IA (Zylo, vendedor). [verificado: misma URL — 2026-12-03]
- Categorías más canceladas en Q3 2026: CRM (19,8%) y Office Management; colaboración, video y pizarras no aparecen (Vertice, vendedor). [verificado: https://www.vertice.one/insights/most-canceled-saas-tools — 2026-12-03]
- ~40% de las apps no se usa o se superpone; gestión de proyectos y colaboración son fuentes típicas de duplicación (Productiv, vendedor). [verificado: https://productiv.com/?p=20693 — 2026-12-03]
- Gartner (2025) advierte contra reducir el sprawl a costa de la agilidad; solo 23% de los trabajadores digitales está completamente satisfecho con sus apps. [verificado: https://www.gartner.com/en/newsroom/press-releases/2025-03-12-gartner-predicts-over-20-percent-of-workplace-apps-will-use-ai-driven-personalization-algorithms-for-adaptive-worker-experiences-by-2028 — 2026-12-03]
- Miro vende consolidación a su favor, dirigida a IT, CISO y CFO (vendedor, nov-2025). [verificado: https://miro.com/blog/why-2026-is-the-right-time-for-tool-consolidation/ — 2026-12-03]
- La adopción entra por los equipos y luego se negocia por procurement. [conocimiento del modelo — verificar]

**Cantidad de reuniones vs calidad dentro de ellas**
- Microsoft WTI 2023 (31.000 personas, 31 mercados): "reuniones ineficientes" es el obstáculo #1 a la productividad; "demasiadas reuniones" el #3 (vendedor). [verificado: https://www.microsoft.com/en-us/worklab/work-trend-index/will-ai-fix-work — 2026-12-03]
- Microsoft WTI 2025: el 57% de las reuniones son llamadas ad hoc sin invitación (medido en el 20% de usuarios con más reuniones); las reuniones de 65+ personas son las que más crecen; ~un tercio cruza zonas horarias (vendedor). [verificado: https://microsoft.com/en-us/worklab/work-trend-index/breaking-down-infinite-workday — 2026-12-03]
- Atlassian State of Teams 2024 (5.000 personas): reuniones ineficaces el 72% de las veces; 78% asiste a tantas que le cuesta trabajar; 80% cree que podrían durar la mitad (vendedor). [verificado: https://www.atlassian.com/blog/workplace-woes-meetings — 2026-12-03]
- 43% de los remotos no se siente incluido en reuniones (Microsoft, citado en 2022). [verificado: https://hrreview.co.uk/hr-news/43-of-remote-workers-say-they-do-not-feel-included-in-meetings/146713 — 2026-12-03]
- MIT Sloan 2022 (76 empresas, correlacional): 40% menos reuniones se asoció a 71% más productividad, pero eliminar todas empeora la cooperación. [verificado: https://sloanreview.mit.edu/article/the-surprising-impact-of-meeting-free-days — 2026-12-03]
- Lectura: las fuentes acusan cantidad y calidad a la vez; ninguna las pone en competencia directa ni mide la co-edición en vivo.

## Impacto en creencias

| Creencia (de overview.md) | Veredicto | Evidencia |
|---|---|---|
| [opportunity: colaboracion-en-vivo] [viability] En al menos el 25% de las cuentas del segmento hay gasto activo en Miro, Mural, FigJam o Lucid fuera de Microsoft 365, equivalente a USD 8 o más por usuario cubierto | contradice | Invitados gratis en Miro y Mural; contrato mediano de Miro ~USD 17k/año ≈ USD 1,4 por usuario cubierto en una cuenta de 1.000 empleados; FigJam USD 3–5 [verificado: miro.com/pricing, vendr.com/buyer-guides/miro, figma.com/pricing — 2026-12-03]. Dato del mercado general, no del segmento. |
| [opportunity: colaboracion-en-vivo] [value] En al menos el 30% de las sesiones de trabajo de más de 5 personas se co-edita en una herramienta externa y quien conduce pierde 15 minutos o más por sesión | no dice nada | Ninguna fuente mide co-edición ni tiempo perdido. Indirecto: más del 60% sale sin próximos pasos claros (Lucid 2025, vendedor) [verificado: lucid.co/blog/work-acceleration-survey-2025 — 2026-12-03]. |
| [product] [value] Los Team Leads se van a herramientas externas porque las de Teams no sirven para su trabajo, no porque no las conozcan | apoya (débil) | Queja principal de Whiteboard en G2 y Capterra: funciones limitadas frente a Miro [verificado: g2.com, capterra.com — 2026-12-03]. La evidencia de "no la encuentran" es vieja (2020–2023). Matiz: también pesan identidad por participante y persistencia para externos. |
| [product] [viability] Si se resolviera la colaboración en vivo, los Team Leads presionarían a IT para pagar Max | contradice (débil) | Las áreas de negocio controlan el 81% del gasto SaaS y compran directo (Zylo 2026, vendedor); la consolidación la decide IT/finanzas/seguridad, a quienes Miro ya les vende consolidación [verificado: zylo.com, miro.com/blog — 2026-12-03]. |
| [product] [value] El dolor principal es la cantidad y la duración de las reuniones, no lo que pasa dentro de ellas | no dice nada concluyente | WTI 2023: "ineficientes" #1, "demasiadas" #3; Atlassian 2024: 78% asiste a demasiadas y 72% son ineficaces [verificado: microsoft.com/worklab, atlassian.com — 2026-12-03]. Ninguna fuente las enfrenta directamente. |
| [product] [viability] Cuentas de menos de 100 licencias que bajan de plan | no dice nada | Fuera del alcance de este research. |
| [product] [value] Chat de Teams vs Slack/Google Chat | no dice nada | Fuera del alcance de este research. |

Este cuadro no modifica `overview.md`: si alguna creencia pasa a `weakened`, lo decide `/review-evidence` con este archivo como evidencia.

## Qué sigue necesitando research primario

**Encuesta** (`/design-survey` — cuántos, cada cuánto, cuánto):
- Qué parte de las sesiones de trabajo de más de 5 personas co-edita contenido y qué parte solo lo muestra.
- Cuántos minutos se pierden por sesión coordinando quién comparte.
- Qué parte de esas sesiones son ad hoc o en canales compartidos, donde las apps de terceros no funcionan.
- A IT del segmento: asientos pagos de Miro, Mural, FigJam y Lucid, gasto anual y usuarios cubiertos.
- Qué duele más: la cantidad de reuniones o lo que pasa adentro (creencia rival).

**Entrevistas** (`/design-interview` — por qué, qué hacen hoy):
- Por qué abandonan Whiteboard: funciones, persistencia para externos o no encontrarlo.
- Cuánto pesa la fricción de cuentas, licencias e invitados en las herramientas externas.
- Si IT consolidaría en Teams, a cambio de qué, y si la compra de Miro (Bending Spoons) abre una ventana en las renovaciones de 2027.
- Si los Team Leads empujan a IT o compran por su cuenta con presupuesto del área.
