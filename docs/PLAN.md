# Plan: Sensotrend in WARIFA mini-site

Status, 28 December 2026: the page is approved and being published. Next: link to it from the company website.

## Goal

A one-page site at https://warifa.sensotrend.com/ that explains, in about a minute of reading, what WARIFA was, what Sensotrend did in it, and what came out of it.

- **Readers:** people who meet Sensotrend through the company website, such as possible partners, customers and funders.
- **Main message:** the timing. WARIFA started in 2021, before the big AI breakthroughs, and ran until 2025. The project worked on AI for health while AI itself was changing.
- **Difference from the i2X site:** WARIFA has ended. The page is written in the past tense and shouldn't need updates.
- **Not included:** our own work with AI, app screenshots, trial results, news, links to our other project sites, a contact form, analytics or cookies.

## Decisions

| Question | Decision |
|---|---|
| Our role in the app | We contributed strongly to its development. We don't claim responsibility for the app or its publishing |
| Original and final role | Not a theme of the page |
| Screenshots | None available |
| Trial | Mentioned at most as a fact. We have no results to share |
| Our work with AI | Left out. The page describes how AI changed during the project, and credits the language model study to the project's researchers |
| WARIFA logo | The vector version from the project's website, unmodified. We found no logo guidelines |
| Technology, language, repository | As on the i2X site: plain HTML and CSS, English only, public at launch |

## Facts so far

| Fact | Value | Source |
|---|---|---|
| Full name | Watching the risk factors: Artificial intelligence and the prevention of chronic conditions | [CORDIS](https://cordis.europa.eu/project/id/101017385) |
| Duration | 1 January 2021 – 30 June 2025, 54 months | CORDIS |
| Programme | Horizon 2020, grant agreement No 101017385 | CORDIS |
| EU contribution | €6 million of a total €6.9 million | CORDIS |
| Coordinator | Norwegian Centre for E-health Research, part of the University Hospital of North Norway | [WARIFA](https://www.warifa.eu/partners/) |
| Partners | 12 in 6 countries: Norway 4, Spain 3, Italy 2, Finland, Ireland and Romania 1 each | WARIFA, matches CORDIS (see below) |
| Maturity at the end | Technology readiness level 7 | [Final report summary](https://cordis.europa.eu/project/id/101017385/reporting) |
| Trial | Randomised and controlled, 12 weeks of use, in Spain, Norway and Romania | [Newsletter 9](https://www.warifa.eu/wp-content/uploads/2025/10/WARIFA-Newsletter-9.pdf), [NCT06918444](https://clinicaltrials.gov/study/NCT06918444) |
| AI at the start | The plan from 2020 was to predict personal risk with machine learning | CORDIS |
| AI breakthrough | ChatGPT was released on 30 November 2022, almost two years into the project | [OpenAI](https://openai.com/index/chatgpt/) |
| AI at the end | Project researchers used large language models to forecast glucose levels in type 1 diabetes. Published in 2025 | [Paper](https://doi.org/10.1016/j.cmpb.2025.108737) |
| Our original role | Making data available from medical devices and wellness apps | WARIFA |
| Our tools in the project | Sensotrend Uploader, as "WARIFA Uploader", and our server | [Report D2.7](https://www.warifa.eu/wp-content/uploads/2025/09/D2.7_WARIFA_Blueprint_final-for-submission.pdf) |

CORDIS lists 16 organisations. Besides the 12 partners, these are two linked third parties and two whose participation ended early: Carol Davila University in Bucharest, and NetSun Software, which NetSun Services appears to have replaced. The page uses the project's own list of 12.

The final report summary says the project "demonstrated" that the app helps people adopt healthier habits. We leave that claim out unless trial results support it.

## Page content

The page itself holds the current text. Its sections:

1. **Header:** WARIFA logo, linked to warifa.eu, and Sensotrend wordmark, linked to sensotrend.com.
2. **Hero:** what WARIFA studied, and that it began before the big AI breakthroughs.
3. **One app for several health risks:** what the project built, with key figures.
4. **AI changed while we worked:** a timeline of 2021, 2022 and 2025.
5. **We helped build the app:** our contribution to the app and its backend, and the diabetes device data.
6. **12 partners in 6 countries**, with a link to the project's results on CORDIS.
7. **Footer:** the EU emblem, funding statement and disclaimer together, and a line saying that Sensotrend Oy publishes the site.

The footer uses the plain EU flag with Horizon 2020's own funding sentence. The "Co-funded by the European Union" version belongs to newer programmes. The emblem must be at least as prominent as the other logos.

The page must stay clear on three points: the app was a research prototype, not a medical device or a Sensotrend product; the language model study was done by other partners; and we claim no health effects.

## Look

WARIFA's own look is a light page, dark grey text, and one strong idea: a gauge that runs from green through yellow to red.

- **Colours:** green `#73BB6C`, light green `#A0CB7B`, yellow `#FCD040`, orange `#F08151`, red `#EA5564`, dark grey `#343434`. The app adds a pale blue-green background, `#EFF5F5`, and dark green headings.
- **Typeface:** Roboto, hosted with the site.
- **Four-colour strip** in green, yellow, orange and red across the top, as on the project's website and in the app.
- **Hero:** the gauge's coloured arc, large and always fully visible, around Sensotrend's blue circle. The arc is our own drawing in WARIFA's style, not an altered logo.
- **Timeline:** the three years as large figures on one line. In neutral colours, because green to red would suggest growing danger.
- **App style:** rounded, lightly tinted panels like the app's recommendation boxes.
- **Contrast:** WARIFA's greens are too light for text on white, so text uses dark grey or a darker green.

## Build

As on the i2X site: only `site/` is published, through GitHub Actions. No JavaScript, no build step and no requests to other servers. Accessibility target is WCAG 2.2 AA.

## Steps

1. **Agree** on the content. Done.
2. **Build** the page and the hero drawing. Done.
3. **Check** facts, links, accessibility, phone and desktop layouts, and the share image. Done.
4. **Approve** the finished page. Done.
5. **Publish:** make the repository public, turn on GitHub Pages and enforce HTTPS. The DNS record is in place. Approved on 28 December 2026.
6. **Link** to the site from the company website, in English and Finnish. Correct the dates there at the same time: it says 2020–2024.
