# Trading on clouds: slide design rules

Paste this whole file into your Claude before you ask it for slides. Every new slide must follow these rules exactly, so it matches the existing deck.

## 1. The idea behind the look

* Topic: the "Eye in the sky" paper (Mukherjee, Panayotov and Shon, JFE 2021): satellites, clouds and oil.
* Look: inspired by The Economist's charts, in sky and cloud colours. Calm, flat, lots of space.
* Red is "the eye": it marks the ONE point that matters on a slide. Never decoration.
* The deck must NOT look AI made. See the ban list in section 7.

## 2. Format

* 16:9 slides, 1920 × 1080 px canvas.
* Margins: 128 px on every side. Slides with a source line use 128 px top and sides, 160 px bottom.
* Text left aligned. Never centred body text.

## 3. Colours (use only these)

| Role | Name | Hex |
|---|---|---|
| Main background | Cloud cream | `#F5F2EB` |
| Second background (alternate slides) | Pale sky | `#E6EDF3` |
| Statement / cover background | Night navy | `#14213D` |
| Paper (calendar board, equation box) | Paper | `#FBFAF6` |
| Headings and key text | Night navy | `#14213D` |
| Body text | Slate | `#3F4B5B` |
| Sources, captions, labels | Storm grey | `#5E6875` |
| Main data series, lines, rules | Deep sky | `#1F4E79` |
| Second data series | Day sky | `#6C9BC2` |
| Third data series, light bars | Haze | `#B9D0E3` |
| Gridlines, borders, dividers | Cloud grey | `#C9CFD4` |
| The single accent ("the eye") | Red | `#E3120B` |

Rules:
* Alternate cream and pale sky backgrounds from slide to slide. Navy only for the cover, statement slides and the conclusion.
* On navy: headings `#F5F2EB`, body `#B9D0E3`, small labels `#6C9BC2`.
* Red appears at most once per slide, on the key data point, the key bar, or a key day. No red titles, no red bars at the top, no red lines under headings.
* Never pure white `#FFFFFF` or pure black `#000000`.
* No gradients, no shadows, no glow.

## 4. Fonts and type scale

Three Google Fonts, each with one job:
* **Merriweather** 700: slide titles, cover title, big statements, the regression equation.
* **Fira Sans** 400 / 500 / 600: everything else (body, labels, captions, sources).
* **Caveat** 500 / 700: ONLY handwritten marks on the wall calendar (like "count", "publish"). Never anywhere else.

Sizes (use only these):

| Use | Font | Size |
|---|---|---|
| Cover title | Merriweather 700 | 120 px |
| Statement slide sentence | Merriweather 700 | 88 px |
| Slide title | Merriweather 700 | 56 px, line height 1.22 |
| Lead sentence (key takeaway) | Fira Sans 400, navy | 40 px |
| Small heading above a column | Fira Sans 600, navy | 32 px |
| Body text | Fira Sans 400, slate | 32 px, line height 1.45 |
| Captions under pictures | Fira Sans 500, navy | 28 px |
| Sources, notes | Fira Sans 400, storm grey | 24 px |

Nothing smaller than 24 px.

## 5. How to write a slide

* **The title is a full sentence that states the claim**, not a topic.
  * Good: "In cloudy weeks, the EIA number moves oil five to ten times more"
  * Bad: "Results", "Methodology", "Data overview"
  * Exception: the placeholder slides use "Part A · Data" style titles until they are filled.
* Below the title: ONE piece of evidence (one chart, one picture, one calendar, one table). Then at most 2 or 3 short sentences.
* No bullet lists. Write short separate sentences, or two columns.
* One idea per slide. Too much? Split the slide.
* Every slide with numbers or pictures gets a source line, pinned 64 px above the bottom edge, 24 px, storm grey. Example: "Source: Mukherjee, Panayotov and Shon (2021), Table 2."
* Simulated or schematic pictures say so in the source line ("simulated", "schematic, not data").
* Every slide gets speaker notes: what the presenter says, in plain sentences.
* Never invent numbers. Unknown figures go in brackets: `[__ bp]`.

## 6. Reusable slide patterns (copy these)

**Normal content slide.** Cream or pale sky background. Title at the top margin, evidence below, one lead sentence or two short paragraphs, source line at the bottom.

**Two columns.** Two equal columns, 80 px gap, a thin vertical `#C9CFD4` 3 px line before the second column. Each column: a 32 px Fira Sans 600 heading, then 1 or 2 short sentences. No boxes or cards around them.

**Statement slide.** Navy background. Small label in `#6C9BC2` (for example "The question of the paper"), then one 88 px Merriweather sentence in cream, then one 40 px sentence in `#B9D0E3`. Vertically centred.

**Chart.**
* Horizontal gridlines only, `#C9CFD4`. No vertical gridlines, no 3D, no pie or donut charts.
* Data in `#1F4E79`, then `#6C9BC2`, then `#B9D0E3`. The one bar or point that carries the message is red `#E3120B`.
* Label lines directly at their end, in their own colour. No legend boxes.
* Bars: horizontal, flat, square left edge, 8 px rounded right edge, value written next to each bar.

**Equation.** Merriweather 34 px, navy, on a `#FBFAF6` box with a 6 px `#1F4E79` bar on the left, padding 28 px × 36 px. Greek letters and italics allowed. No LaTeX screenshot.

**Wall calendar** (already used for the hook and the hypothesis). A dry erase week board: paper background `#FBFAF6`, 14 px `#C9CFD4` frame, 20 px rounded corners, 8 columns Wednesday to Wednesday, thin `#C9CFD4` lines between days, day name in small caps (WED, THU…), big date number in Fira Sans 500. Red dots and Caveat red handwriting only on the days that matter. Optional grey marker tray under the board.

**Pictures.** Our own images only (notebook outputs, our satellite crops). Rounded corners 12 px. A 28 px navy caption under each. Side by side pictures: equal size, 48 px gap.

**Placeholder slide.** Title plus a dashed `#C9CFD4` 3 px box filling the rest, with grey 32 px text in brackets: `[To fill: …]`.

## 7. Banned (these make slides look AI made)

* Small all caps "eyebrow" labels above titles (except the one statement label).
* Coloured accent bars next to text boxes, or a red bar at the top of slides.
* Rows of 3 or 4 equal cards or boxes.
* Dashboard style "big number" stat tiles.
* Icons that decorate but mean nothing.
* Italic serif flourishes inside titles.
* Gradients, drop shadows, glow, rounded "card" containers.
* Emojis.
* Centred body text and bullet lists.
* Topic titles ("Overview", "Results") on finished slides.

## 8. For Claude Slides (the shared CSS)

If you build in Claude Slides, use this exact stylesheet as the deck CSS, and the fonts link below. If you build in PowerPoint or Google Slides, use the same hex codes, fonts and sizes by hand.

Fonts link:
`https://fonts.googleapis.com/css2?family=Merriweather:wght@400;700&family=Fira+Sans:wght@400;500;600&family=Caveat:wght@500;700&display=swap`

```css
section { padding: 128px; background: #F5F2EB; color: #14213D; display: flex; flex-direction: column; box-sizing: border-box; font-family: 'Fira Sans', Arial, sans-serif; }
section.sky { background: #E6EDF3; }
section.night { background: #14213D; color: #F5F2EB; }
section.has-source { padding: 128px 128px 160px; }

h1 { font-family: 'Merriweather', Georgia, serif; font-size: 120px; font-weight: 700; line-height: 1.1; margin: 0; }
h2 { font-family: 'Merriweather', Georgia, serif; font-size: 56px; font-weight: 700; line-height: 1.22; margin: 0; max-width: 1560px; color: #14213D; }
h3 { font-family: 'Fira Sans', Arial, sans-serif; font-size: 32px; font-weight: 600; line-height: 1.3; margin: 0; color: #14213D; }
p { font-size: 32px; line-height: 1.45; color: #3F4B5B; margin: 0; }

.lead { font-size: 40px; line-height: 1.35; color: #14213D; }
.small { font-size: 24px; line-height: 1.4; color: #5E6875; }
.source { position: absolute; left: 128px; bottom: 64px; width: 1664px; font-size: 24px; color: #5E6875; }

.cols { display: flex; flex-direction: row; gap: 80px; margin-top: 64px; }
.col { display: flex; flex-direction: column; gap: 20px; width: 50%; }
.col.rule { border-left: 3px solid #C9CFD4; padding-left: 80px; }

.pic-row { display: flex; flex-direction: row; gap: 48px; margin-top: 48px; }
.pic { display: flex; flex-direction: column; gap: 16px; }
.cap { font-size: 28px; color: #14213D; font-weight: 500; }

.bars { display: flex; flex-direction: column; gap: 36px; margin-top: 48px; }
.bar-row { display: flex; flex-direction: row; align-items: center; gap: 32px; }
.bar-label { width: 330px; font-size: 32px; font-weight: 600; color: #14213D; }
.bar { height: 72px; border-radius: 0 8px 8px 0; background: #B9D0E3; }
.bar.key { background: #E3120B; }
.bar-val { font-size: 32px; color: #14213D; }

.equation { font-family: 'Merriweather', Georgia, serif; font-size: 34px; color: #14213D; background: #FBFAF6; border-left: 6px solid #1F4E79; border-radius: 0; padding: 28px 36px; margin-top: 48px; }

.label { font-size: 32px; font-weight: 600; color: #6C9BC2; letter-spacing: 1px; }
.statement { font-family: 'Merriweather', Georgia, serif; font-size: 88px; font-weight: 700; line-height: 1.18; color: #F5F2EB; margin-top: 32px; max-width: 1500px; }
.statement-sub { font-size: 40px; line-height: 1.4; color: #B9D0E3; margin-top: 56px; max-width: 1300px; }

.todo-box { flex: 1; margin-top: 48px; border: 3px dashed #C9CFD4; border-radius: 16px; display: flex; align-items: center; justify-content: center; padding: 48px; }
.todo-box p { font-size: 32px; color: #5E6875; text-align: center; }
```

Example content slide:

```html
<section id="results-a" class="sky has-source">
<h2>Our replication finds the same gap between cloudy and clear weeks</h2>
<div class="bars">
<div class="bar-row"><p class="bar-label">Clear weeks</p><div class="bar" style="width:[__]px"></div><p class="bar-val">[__] bp</p></div>
<div class="bar-row"><p class="bar-label">Cloudy weeks</p><div class="bar key" style="width:[__]px"></div><p class="bar-val">[__] bp</p></div>
</div>
<p class="lead" style="margin-top:48px">[One sentence: what this means.]</p>
<p class="source">Source: our replication, [data, years].</p>
<aside>[What the presenter says.]</aside>
</section>
```

## 9. Checklist before you hand over a slide

1. Title is a full sentence with the claim?
2. Only colours from section 3, and red used at most once?
3. Only Merriweather, Fira Sans (and Caveat on the calendar), at the listed sizes?
4. One piece of evidence, no bullets, no cards, no stat tiles?
5. Source line and speaker notes present?
6. Background alternates with the slide before it?
