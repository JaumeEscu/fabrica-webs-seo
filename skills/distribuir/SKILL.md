---
name: distribuir
description: Fàbrica de webs SEO — portar el contingut de les pàgines a YouTube i LinkedIn per guanyar visibilitat a Google i a les IA quan la web encara té poca autoritat. Vídeos que acompanyen pàgines (i que es poden incrustar), articles de LinkedIn reescrits i com enllaçar-ho tot. Fes-la servir després de publicar les pàgines prioritàries, o quan la revisió de la fase 5 mostra que les IA citen vídeos o LinkedIn per a les nostres cerques.
---

# Distribuir: YouTube i LinkedIn

Una web nova triga mesos a tenir autoritat. YouTube i LinkedIn ja en tenen, i Google i les IA en citen sovint els continguts. La idea és posar-hi el mateix coneixement de les pàgines, en el format de cada plataforma, i enllaçar-lo de tornada a la web. Tot és gratuït.

Abans de començar, mira a la revisió d'IA (`f5-mesurar`, 2b) o a la SERP quines cerques mostren vídeos o articles de LinkedIn: són les primeres candidates.

## YouTube

**Quins vídeos.** Un per a cada pàgina prioritària on un vídeo ajudi de debò: una demostració de l'eina o del servei, una entrevista de 5–10 minuts amb qui en sap (algú de l'equip fa les preguntes que la gent fa a Google), una comparativa feta provant les opcions. No cal producció: una videotrucada gravada i retallada serveix. Si el projecte té un generador de vídeos propi (com el de Stillpoint), fes-lo servir.

**Checklist de publicació:**
- **Nom del fitxer** amb la paraula clau: `millor-aerotermia-pis-petit.mp4`.
- **Títol** de menys de 60 caràcters, que comenci amb la paraula clau.
- **Descripció**: la primera frase respon la cerca; a continuació, què s'hi aprèn, l'enllaç a la pàgina (amb `?utm_source=youtube&utm_medium=video&utm_campaign=<id>`) i els capítols amb el minut (`0:00 …`).
- **Subtítols**: puja la transcripció revisada. Les IA no miren el vídeo, en llegeixen el text.
- **Miniatura** que completi el títol (no que el repeteixi).
- **Etiquetes**: la paraula clau i 3–5 variants del cluster.
- **Pantalla final**: enllaç a un altre vídeo del canal relacionat.
- **Traduccions**: si la web té més idiomes, afegeix el títol i la descripció traduïts (YouTube Studio → Idiomes) en lloc de fer un canal per idioma.

**A la web**: incrusta el vídeo a la seva pàgina amb `::: video` i el camp `video:` de la capçalera, que genera el schema VideoObject (vegeu `format-contingut.md`). No es carrega res de YouTube fins que el visitant hi fa clic.

## LinkedIn

Per a cerques comercials difícils (comparatives, «millor X per a Y») on la web encara no pot competir, un article de LinkedIn de vegades sí que pot.
1. **Reescriu, no copiïs**, la pàgina de la web: un altre enfocament, una altra introducció i un altre exemple. Si fos igual, competiria amb la nostra pròpia pàgina.
2. Publica'l a la **pàgina de l'empresa** (no al perfil personal), perquè l'associació que ha de quedar és «cerca → marca».
3. Les persones de l'equip el **comparteixen** des dels seus perfils.
4. Posa **l'enllaç a la pàgina de la web al primer comentari** i un altre al final de l'article.
5. Anota l'URL de l'article a `projecte.yaml → pagines[].distribucio` per seguir-lo a la revisió mensual.

## Tancar

A `projecte.yaml`, per a cada pàgina distribuïda, afegeix:

```yaml
distribucio: { youtube: "https://youtu.be/...", linkedin: "https://www.linkedin.com/pulse/...", data: 2026-12-01 }
```

Torna-ho a mirar a la revisió mensual: si un vídeo o un article surt citat a les IA o a Google, val la pena fer-ne més del mateix tipus.
