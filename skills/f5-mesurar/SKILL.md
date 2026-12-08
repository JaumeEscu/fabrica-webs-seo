---
name: f5-mesurar
description: Fase 5 de la Fàbrica de webs SEO (nova respecte del playbook). Revisió mensual d'una web publicada amb dades de Search Console - què puja, què cau, oportunitats ràpides, pàgines a refrescar i noves pàgines - i actualització de les mètriques del dashboard. Fes-la servir cada mes o quan el trànsit canvia.
---

# Fase 5 — Mesurar i refrescar (cada mes)

## 1. Dades
Totes gratuïtes; no cal GA4.
- **Search Console**: export (Rendiment → últims 3 mesos comparats amb els 3 anteriors → Exportar → pestanyes Consultes i Pàgines) a `informes/gsc/AAAA-MM/`. Si hi ha un connector de Search Console disponible, fes-lo servir.
- **Bing Webmaster Tools**: el mateix informe, si la web hi és (s'importa des de Search Console).
- **Registre d'accés del servidor** (opcional, a partir de l'arxiu que es pot baixar del panell del VPS). Mostra el que Search Console no veu: visites que arriben des de les IA i visites dels seus robots.
  ```bash
  # Visites que arriben des d'assistents d'IA (per la procedència o per utm_source)
  grep -Ei 'chatgpt\.com|perplexity\.ai|gemini\.google|copilot\.microsoft|claude\.ai' access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20
  # Robots de les IA que llegeixen la web, i quines pàgines
  grep -Ei 'GPTBot|OAI-SearchBot|ChatGPT-User|ClaudeBot|Claude-User|PerplexityBot|Perplexity-User' access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -20
  # Visites des de vídeos i xarxes (enllaços amb utm_source)
  grep -o 'utm_source=[a-z.]*&[^ ]*utm_campaign=[a-z0-9-]*' access.log | sort | uniq -c | sort -rn
  ```

## 2. Anàlisi (`informes/AAAA-MM.md`)
- **Resum**: clics, impressions, CTR i posició mitjana vs el període anterior.
- **Guanyadores i perdedores**: les 5 pàgines que més pugen i les 5 que més cauen, amb una hipòtesi per a cada caiguda (estacionalitat, competidor nou, canvi d'algoritme, canibalització, problema tècnic).
- **Oportunitats ràpides**: consultes en posició 5–20 amb moltes impressions → millorar title/description, afegir una secció o FAQ que respongui exactament la consulta, reforçar enllaços interns.
- **CTR baix** (posició < 5 i CTR inferior al normal): reescriure el title i la description.
- **Canibalització**: consultes per a les quals surten dues URL → decidir quina mana i ajustar.
- **Consultes noves sense pàgina** → candidates a pàgina nova (tornen a la fase 2 → 3).
- **Indexació**: pàgines «Descoberta: actualment sense indexar» o «Rastrejada, no indexada». Les primeres 2–4 setmanes d'una web nova és normal: s'espera i es demana la indexació només de les 4–5 pàgines clau, un cop. Si passat un mes continuen igual, cal donar-los informació pròpia que les diferenciï, fusionar-les o desindexar-les.
- **Fusionar** dues pàgines que competeixen per les mateixes consultes: el contingut útil passa a la pàgina que mana, l'altra s'esborra i s'afegeix a `lloc.yaml → redireccions` (301). Després cal incloure `informes/redireccions.*.conf` al servidor.

## 2b. Visibilitat a les IA (`informes/ia/AAAA-MM.md`)
Sense eines de pagament: una revisió manual de 15 minuts cada mes.
1. Agafa 10–15 preguntes fixes de les buyer personas (fase 1, «què pregunta a una IA») i les cerques comercials principals. Han de ser sempre les mateixes, per poder comparar mes a mes.
2. Fes-les a ChatGPT, Gemini, Perplexity, Claude i a Google (resum d'IA), sense haver iniciat sessió o en una finestra privada.
3. Apunta en una taula: pregunta, assistent, **ens cita?** (sí, no, o se'ns menciona sense enllaç), **qui cita** (les 2–3 fonts) i **de quin tipus** (web, vídeo de YouTube, fòrum, LinkedIn).
4. Conclusió: per a cada pregunta on no sortim, quina pàgina hauria de sortir i què li falta comparada amb la que es cita (taula, dades, «ideal per a», FAQ, vídeo). Si les fonts citades són vídeos o articles de LinkedIn, és una oportunitat per a la skill `distribuir`.

## 3. Refrescar
- Revisa les dades amb data (preus, ajudes, normativa) un cop cada trimestre i abans de la temporada alta. Actualitza `actualitzat:` a la capçalera només quan el canvi és real.
- Treu les marques `[VERIFICAR]` que s'hagin confirmat.
- Torna a construir i comprovar (fase 4).

## 4. Dashboard
Actualitza `projecte.yaml`:
```yaml
metriques:
  gsc: { periode: "2027-03", clics: 1234, impressions: 56789, ctr: 2.2, posicio: 14.3 }
```
i `pendents` / `seguent` amb les accions del mes. Després regenera el dashboard (skill `dashboard`).
