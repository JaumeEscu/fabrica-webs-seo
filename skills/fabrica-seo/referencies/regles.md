# Regles de la casa

Aprenentatges de Bona Tria que s'apliquen a tots els projectes.

## Dades i veracitat
- Cap xifra sense font. Cita la font i la data al costat («Font: Selectra, juliol 2026»).
- Si una dada falta o és dubtosa: `[VERIFICAR]`, `[VERIFICAR amb <qui>]`, `[DATA]` o `[PENDENT]`. Mai no l'omplis amb una estimació sense dir-ho.
- Les FAQ, les taules i el schema han de dir exactament el mateix (una xifra, un lloc).
- Valoracions i estrelles: no les marquis al schema si no són pròpies (Google no ho permet si vénen d'una altra plataforma).

## Treball amb el propietari
- El propietari valida cada pas. Presenta la sortida curta i clara i demana «ok» o canvis.
- El propietari exporta les dades que només ell pot treure (Keyword Planner, Search Console, captures de Google des de la seva ubicació). Dona-li instruccions pas a pas (veure `f2-keywords`).
- Si el model de negoci canvia, torna a la fase 1 i revisa què queda afectat. Anota la decisió amb data a `brief/decisions.md`.

## SEO
- Una paraula clau principal = una URL. Si dues pàgines volen la mateixa, se'n fusiona una o es canvia l'enfocament (canibalització).
- L'H1 porta la paraula clau principal; cada H2/H3 fa servir una variant real del cluster. Cap encapçalament sense cerca al darrere (excepte els de conversió).
- Cada secció important comença amb una resposta directa de 1–2 frases (bona per a fragments destacats i per a les IA).
- Cada pàgina indexable: title 30–60 caràcters, description 70–160, 1 H1, canonical, hreflang si hi ha idiomes, schema, i almenys 300 paraules útils.
- Enllaços interns: cada pàgina rep enllaços del seu hub i enllaça cap a 2–4 pàgines germanes amb text descriptiu (mai «clica aquí»).
- Pàgines programàtiques (ciutat, servei×ciutat): només s'indexen si tenen dades pròpies suficients (mínim de fitxes a `lloc.yaml`).
- E-E-A-T: autor real, revisor quan hi ha dades tècniques, data d'actualització, pàgina «com treballem / com verifiquem».

## Contingut que les IA i Google volen citar
- **Informació pròpia (information gain)** a cada pàgina important. Menú d'opcions fàcils: captures fent servir l'eina o el servei; una mini prova de 30 minuts amb el mètode explicat; dades pròpies agregades i anònimes; ressenyes reals enllaçades a la font; un abans i després d'un projecte; una cita d'un client; una taula comparativa feta provant les opcions; una cronologia d'experiència pròpia («vam canviar de X a Y el març; això va anar bé i això no»); un vídeo curt amb qui en sap; una eina o calculadora.
- **Prova de treure:** si traiem la informació pròpia de la pàgina, el que queda diu el mateix que els 5 primers resultats? Si és així, la pàgina no aporta res: cal més informació pròpia, no més text.
- Taules amb xifres concretes (preus, durades, mides) i «ideal per a» a cada opció: és el format que les IA reprodueixen en comparar.
- **Data d'actualització només quan hi ha un canvi real.** No es «refresca» la data per refrescar-la. Les pàgines amb preus o comparatives es revisen cada mes; la resta, cada trimestre.
- Crides a l'acció coherents amb el que busca qui arriba (qui cerca «millor X per a Y» vol ajuda per decidir, no un «compra ara»). Una de principal a dalt, una al mig i una al final.

## Eines (només gratuïtes)
- **Search Console** és la font de veritat: consultes, impressions, clics, posició i indexació. No cal GA4: si algun projecte necessita comptar conversions, es fa amb el registre del servidor o amb una analítica oberta i allotjada al mateix servidor (Umami, Plausible), i només si el projecte no ha promès «sense analítica».
- **Bing Webmaster Tools**: s'hi importa la web des de Search Console en un clic. Bing alimenta Copilot i altres assistents.
- **Keyword Planner** per al volum; autocompletat, «Altres preguntes» i la SERP per a la resta.
- Per saber si es pot guanyar una paraula clau no cal Ahrefs: n'hi ha prou de mirar qui surt a la SERP (vegeu `f3-pagina`, pas 5).
- Mesura a les IA: una revisió manual mensual i el registre del servidor (vegeu `f5-mesurar`). Cap eina de pagament.

## Ritme de publicació (per tandes)
- **Llançament de cada idioma: el nucli de cop.** Portada, pàgines legals, «sobre» i les 2–3 pàgines amb més demanda en aquell idioma. Un idioma a mitges deixa el menú i les molles apuntant a pàgines que no existeixen o que són en un altre idioma.
- **Després, tandes de 3–5 pàgines cada 2–3 setmanes**, triades amb dades (volum del Keyword Planner i Search Console de les tandes anteriors). Cada tanda: construir, comprovar, desplegar i tornar a enviar el sitemap.
- **Plantilles repetides** (durades, ciutats, serveis × zona): primer una prova de 2–3 pàgines. Si s'indexen i reben impressions, la resta en una tanda; si no, cal canviar l'enfocament abans de multiplicar-les.
- **Un idioma nou no comença** fins que l'anterior està indexat i sense incidències a Search Console (normalment 3–4 setmanes en un domini nou).
- Res de publicar 40 pàgines semblants el mateix dia en un domini nou: es mesura pitjor, els errors es multipliquen i és més fàcil que Google en deixi moltes sense indexar.

## Idiomes
- Si el públic cerca en dos idiomes, fes les dues versions. Escriu primer en l'idioma amb més volum i adapta (no tradueixis literalment) a l'altre.
- Slugs en l'idioma de cada versió. La mateixa `clau` a les dues versions per enllaçar-les (hreflang).

## Disseny
- Primer el sistema de disseny (fase 2b), després les pàgines. Cada pàgina combina components existents; si en cal un de nou, s'afegeix al sistema.
- Mòbil primer. Contrast AA. La web ha de funcionar sense JavaScript.
- Una crida a l'acció principal per pàgina, a dalt, al mig i al final, amb el text adaptat a cada moment.
