# Translator's notes

How the original Chinese text is adapted for Australian readers. Follow these rules for each new chapter so the chapters stay consistent.

- Original: <https://github.com/eternity4719/HowToLiveBetter>. Chapter 1 translated from commit `2e42ee1` (9 December 2026); Australian details checked in December 2026.
- Licence: book text CC BY 4.0, which allows translation and adaptation with credit and a statement of changes. The code in the original (`tools/`, `skills/`, `index.html`) is MIT licensed and isn't used here.

## Source and files

- Source: [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter), `book/NN-<Chinese title>.md`.
- Target: `book/NN-<english-slug>.md`, same chapter number (for example `book/01-dont-die-early.md`).
- One chapter per pull request. Update the chapter's row in the README contents table to link it and mark it "Translated".
- Note at the top of each chapter which source chapter it was translated from and when the Australian details were checked.

## Language

- Australian English spelling: organise, colour, centre, metre, litre, licence (noun) / license (verb), practise (verb), program (not programme, except official names), oesophagus, haemoglobin, faecal, paediatric, anaemia, tyre, mum.
- Australian terms: GP, emergency department, chemist or pharmacy, bulk-billed, Medicare, PBS, script, triple zero (000), ute, footpath, unit or apartment, strata.
- Plain language an adult without specialist training can read in one pass, as in the original. Keep sentences short.
- Keep effect-size wording consistent: "odds ratio OR x", "hazard ratio HR x", "relative risk RR x", with the original value and confidence interval kept.

## Australian adaptation

- Replace Chinese laws, agencies, administrative processes, insurance, tax, labour, land and property matters, and emergency and public service contact numbers with current Australian equivalents. Check anything that may have changed against an official source (Commonwealth or state government, regulator, or peak clinical body) and cite it in the Sources field.
- Replace Chinese population statistics with Australian ones where a reliable official figure exists. Where none exists or it can't be verified, either keep the Chinese figure and label it as China's, or drop it if it adds nothing for an Australian reader.
- Convert prices to rough Australian-dollar estimates. Mention Medicare, bulk billing, the PBS co-payment ($25 general / $7.70 concession from 1 January 2026) and the National Immunisation Program where they apply.
- Where rules differ between states, say so and give one state as an example, or point readers to their state agency.
- Where Australia has no equivalent, keep the original meaning and add a highlighted note after the item:

  ```markdown
  > **Note (Australia):** ...
  ```

- Research evidence (trials, reviews, effect sizes) stays as in the original. Never invent or reconstruct a citation: copy sources from the original, and verify any new Australian source before citing it.
- Chinese-language sources that are kept are given an English description followed by "(in Chinese)".

## Item format

Keep the original structure:

```markdown
### N. Title
<!-- cost-tags: money=0|low|high time=low|med|high willpower=no|some|yes benefit=large|medium|small measure=mortality|money|time|freedom group=... -->
- Cost: ...
- In plain words: ...
- Benefit: ...
- Evidence grade: A|B|C
- Sources: ...
- Notes: ...
```

The `cost-tags` comment is a direct translation of the original `成本标签` comment:

| Original | Translation |
|---|---|
| 钱 0 / 少 / 多 | money 0 / low / high |
| 时间 少 / 中 / 多 | time low / med / high |
| 毅力 否 / 些 / 是 | willpower no / some / yes |
| 收益 大 / 中 / 小 | benefit large / medium / small |
| 口径 死亡率 / 金钱 / 时间 / 自由 | measure mortality / money / time / freedom |
| 人群 怀孕 / 婴幼儿 / 孩子 / 老人 / 35岁 / 60岁 / 女性 | group pregnancy / infants / children / older-relatives / 35plus / 60plus / women |

In `group=`, a comma means "or" and a plus means "and", as in the original.

Cross-references keep the original numbering: "see Section 13, item 12 (short title)".

## Items in chapter 1 where the Australian picture differs most

- **Vaccines (items 14, 15, 16, 20, 21, 22)**: many are free under the National Immunisation Program (for example Shingrix from 65, the pneumococcal vaccine from 65, HPV catch-up to 26), so the cost argument in the original mostly falls away.
- **Screening (items 17, 18, 19, 24, 39)**: Australia's national programs (BreastScreen, cervical screening with self-collection, the bowel screening kit from 45, the lung cancer screening program from July 2025, Medicare DXA scans from 70) replace the Chinese programs.
- **Crisis lines (items 25, 32, 37, 43)**: China's single 12356 hotline has no single Australian equivalent; Lifeline, the Suicide Call Back Service, Beyond Blue, 13YARN, Kids Helpline and Gambling Help are used instead, with a note.
- **Laws and regulators (items 4, 6, 10, 11, 31, 33, 35, 36, 46)**: Chinese regulations are replaced with Australian ones (licensed gasfitters and the 10-day cooling-off for door-to-door sales, NSW e-bike battery standards, child restraint rules, NSW strata window locks, the Disability Discrimination Act, the APVMA paraquat decision, organ trade offences, radiation regulators and ARPANSA, Safe Work Australia's confined spaces code).
- **No Australian equivalent (items 23, 41, 47, 48)**: *H. pylori* and gastroscopy screening, natural ice and bongkrekic acid are kept with highlighted notes, as they mainly matter for people from high-risk regions, travellers, and people buying from Asian grocers.
- **Item 48 first aid**: the original says to make yourself vomit. This edition leaves that out and says to get to hospital and call 000 or the Poisons Information Centre, in line with Australian advice.

## Open decisions for later chapters

1. **National or state focus**: notes are national, with one state as an example where rules differ. A state-first edition is possible.
2. **Listing this edition**: the original repository has a page listing translations (`其他语言.md`); this edition could be added there by opening an issue with the author.
