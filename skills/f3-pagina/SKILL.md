---
name: f3-pagina
description: Fase 3 de la Fàbrica de webs SEO (passos 5–11 del playbook). Crea una pàgina de principi a fi: anàlisi del top de Google, jerarquia d'encapçalaments, maquetació amb components, text SEO, versió en l'altre idioma, FAQ, schema, E-E-A-T, enllaçat intern i optimització per a cercadors amb IA. Fes-la servir per a cada pàgina del mapa paraula→URL, per ordre de prioritat.
---

# Fase 3 — Una pàgina, de l'anàlisi al text final

Treball a `pagines/<clau>/`. Resultat publicable a `contingut/<idioma>/<clau>.md` (format a `../fabrica-seo/referencies/format-contingut.md`).
Cada pas es valida amb el propietari. Per a pàgines secundàries (ciutats, variants), es poden condensar 5–7 en un sol document i 8–10 en un altre.
Actualitza `pagines[].estat` a `projecte.yaml` a cada pas: competencia → estructura → text → revisio.

## Pas 5 — Anàlisi del top de Google (`05_competencia.md`)
- Demana al propietari una **captura de Google** de la paraula principal des de la seva ubicació (la cerca des d'aquí no és la de l'usuari). Mentrestant, fes la cerca i avisa que l'ordre pot canviar.
- Llegeix els 5 primers resultats orgànics. Per a cadascun: tipus de web, H2 principals, longitud, què fan bé, què els falta.
- Anota els **elements de la SERP**: fragment destacat, «Altres preguntes», mapa, vídeos, IA Overview. Defineixen el format (taula, llista, pas a pas, vídeo).
- **Podem guanyar? (sense eines de pagament).** Mira els 10 primers resultats:
  - **Quin tipus de web** surt: grans marques, mitjans i plataformes (difícil), webs petites, blogs i fòrums (es pot guanyar), o una barreja.
  - **Quin tipus de pàgina premia Google**: articles, pàgines de servei, eines, llistats o vídeos. La nostra pàgina ha de ser del mateix tipus.
  - **Senyals de forat**: resultats que no responen exactament la cerca, contingut antic, fòrums a dalt (la gent no troba una resposta bona) o vídeos de poca qualitat.
  - Si tot el top són grans marques i no tenim res diferent, canvia la paraula per una variant més concreta.
- Conclusió: **l'oportunitat** — què podem fer millor o diferent (dades pròpies, resposta directa, eina, qui contractar).

### Pàgines comparatives («millor X», «X vs Y», «alternatives a X»)
Tenen una estructura que funciona tant a Google com a les IA:
1. `resum` amb la recomanació directa (quina opció per a qui).
2. **Com ho hem comparat**: criteris i mètode en 3–5 punts. Si és possible, haver provat les opcions de debò.
3. Una `opcio` per a cada alternativa: «ideal per a», a favor, en contra, preu si n'hi ha, i captura o prova pròpia.
4. **Taula comparativa** amb xifres (preu, durada, mida, condicions) i una fila «ideal per a».
5. **Com triar** segons el cas (per tipus de client, de pressupost o de zona).
6. FAQ i crida a l'acció coherent («t'ajudem a triar», no «compra ara»).
Sigues just amb els competidors: digues on són millors. És el que fa creïble la pàgina i el que les IA reprodueixen.

## Pas 6 — Jerarquia d'encapçalaments (`06_encapcalaments.md`)
- H1 amb la paraula clau exacta (o gairebé). Cada H2/H3 amb una variant real del cluster (de `keywords/keywords.csv`), sense repetir la principal.
- Ordre = el recorregut de l'usuari: primer la pregunta que porta a Google, després les objeccions, després a qui contractar / com fer el pas.
- Cap encapçalament genèric sense cerca («Introducció», «Conclusió»), excepte els de conversió.
- Llista d'encapçalaments descartats i per què.
- Si hi ha dos idiomes: encapçalaments en l'idioma amb més volum i, a sota, la versió de l'altre.

## Pas 7 — Maquetació (`07_disseny.md`)
Taula bloc a bloc: bloc, què conté, **component del sistema de disseny** (fase 2b), per què aquí. No dissenyis de nou: reutilitza. Si cal un component nou, afegeix-lo al sistema. Hi ha d'haver:
- un `resum` amb la resposta directa al principi;
- una taula o llista que Google pugui extreure, si la consulta ho demana;
- l'acció principal al primer pantallàs i al final;
- un bloc de confiança (dades pròpies, com verifiquem, autor/revisor);
- un `video` si n'hi ha un de propi que aporti alguna cosa (demostració, entrevista curta amb qui en sap). Vegeu la skill `distribuir`.

## Pas 8 — Text SEO (`08_text_<idioma>.md`)
- Text complet bloc a bloc, en l'idioma amb més volum.
- **Primera frase de cada secció = resposta directa** (40–60 paraules autònomes que una IA pugui citar sense context).
- Xifres amb font i data al costat. Si falta: `[VERIFICAR]`. Cap dada inventada.
- **Informació pròpia** (information gain): almenys un element que no tinguin els competidors. Tria'l del menú de `regles.md` i passa-hi la «prova de treure».
- Enllaços interns segons el pla de la fase 1: 2–4 cap a germanes, 1 cap al hub, text descriptiu.
- Checklist final de paraules del cluster incloses (✓) i no incloses (per què).

## Pas 9 — Text final i altres idiomes (`09_copy_<idioma>.md`)
- Repassa to i claredat: frases curtes, sense farciment, com parlaria el públic.
- Adapta (no tradueixis) a l'altre idioma: paraules que diria una persona d'aquí, slugs propis, mateixes xifres.

## Pas 10 — FAQ
8–10 preguntes reals (de «Altres preguntes», autocompletat i preguntes a les IA del pas 2). Respostes de 40–100 paraules, autònomes, en to de conversa, amb la zona si és local, i amb les mateixes xifres que la pàgina. Van a la capçalera `faq:` del Markdown (el generador les mostra i en fa el schema).

## Pas 11 — Schema
El generador ja crea Organization, WebSite, WebPage, BreadcrumbList, Article (guies amb autor), FAQPage, ItemList/LocalBusiness (directori). Revisa només si cal un tipus extra (Service, Product, HowTo, Event, Person per a una marca personal…) i posa'l a `schema:` de la capçalera. No marquis valoracions que no siguin pròpies.

## Muntar la pàgina
1. Escriu `contingut/<idioma>/<clau>.md` per a cada idioma: capçalera (titol 30–60, descripcio 70–160, clau, slug, tipus, pare, autor, revisor, actualitzat, relacionades, faq) + cos amb components.
2. Construeix i comprova:
   ```bash
   python3 "${CLAUDE_PLUGIN_ROOT}/scripts/construir.py" <carpeta-projecte>
   python3 "${CLAUDE_PLUGIN_ROOT}/scripts/comprovar.py" <carpeta-projecte>
   ```
3. Fes una captura (mòbil i escriptori) de la pàgina i ensenya-la al propietari.
4. `estat: revisio` a `projecte.yaml`; quan el propietari dona l'ok i no queden `[VERIFICAR]` a la pàgina, està llesta per publicar.
