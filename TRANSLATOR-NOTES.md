# Translator's notes

How the original Chinese text is adapted for Australian readers. Follow these rules for each new chapter so the chapters stay consistent.

- Original: <https://github.com/eternity4719/HowToLiveBetter>. Chapters 1 to 12 and 14 to 19 translated from commit `2e42ee1` (9 December 2026), chapters 13 and 20 to 35 from commit `c19aac9` (21 December 2026; chapter 13 was first translated from `2e42ee1` and updated on 22 December 2026); Australian details checked in December 2026.
- Licence: book text CC BY 4.0, which allows translation and adaptation with credit and a statement of changes. The code in the original (`tools/`, `skills/`, `index.html`) is MIT licensed and isn't used here.

## Source and files

- Source: [eternity4719/HowToLiveBetter](https://github.com/eternity4719/HowToLiveBetter), `book/NN-<Chinese title>.md`.
- Target: `book/NN-<english-slug>.md`, same chapter number (for example `book/01-dont-die-early.md`).
- One chapter per pull request. Update the chapter's row in the README contents table to link it and mark it "Translated".
- End every chapter file with the attribution footer used in the other chapters (credit to eternity4719, CC BY 4.0 link, "not endorsed by the original author", link to the README's Credit and licence section). It's needed so a chapter shared on its own still carries the credit the licence asks for.
- If a chapter is translated from a newer commit of the original than `2e42ee1`, record that commit and date here and update the README's "Source version" line.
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
- **Laws and regulators (items 4, 6, 10, 11, 31, 33, 35, 36, 46)**: Chinese regulations are replaced with Australian ones (licensed gasfitters and the 10-day cooling-off for door-to-door sales, Victoria's position on e-bike battery standards beside NSW's mandatory ones, child restraint rules, the building code's window rule beside NSW's strata window locks, the Disability Discrimination Act, the APVMA paraquat decision, organ trade offences, radiation regulators and ARPANSA, Safe Work Australia's confined spaces code).
- **No Australian equivalent (items 23, 41, 47, 48)**: *H. pylori* and gastroscopy screening, natural ice and bongkrekic acid are kept with highlighted notes, as they mainly matter for people from high-risk regions, travellers, and people buying from Asian grocers.
- **Item 48 first aid**: the original says to make yourself vomit. This edition leaves that out and says to get to hospital and call 000 or the Poisons Information Centre, in line with Australian advice.

## Items in chapter 2 where the Australian picture differs most

- **Smoking and vaping (items 1, 3, 5, 6)**: cigarette prices use the Parliamentary Budget Office's 2026–27 modelled price; quit medicines use the PBS (nicotine patches and varenicline on script) and pharmacist-only cytisine (Cyventine, since late 2026); China's 12320 hotline and WeChat directory are replaced by Quitline 13 7848; China's e-cigarette rules are replaced by Australia's pharmacy-only vaping model (since 1 October 2024; mint, menthol and tobacco flavours only).
- **Alcohol (items 19, 20, 21)**: NHMRC guideline of no more than 10 standard drinks a week and 4 on any day (10 g per standard drink, which matches the 100 g a week threshold in the research); National Alcohol and Other Drug Hotline 1800 250 015; acamprosate and naltrexone on the PBS with an authority.
- **Health checks and medicines (items 12, 43, 45)**: the 2023 Australian CVD risk guideline (45–79, diabetes from 35, First Nations from 30) and the Medicare Heart Health Check replace China's lipid-testing schedule and free check-up for over-65s; menopausal hormone therapy on the PBS since March 2025 and the GP menopause health assessment (item 695) since July 2025; RACGP prediabetes cut-offs and yearly retesting replace China's six-monthly rule.
- **Diet and activity guidelines (items 11, 16, 17, 22, 27, 34, 41)**: Australia's physical activity guidelines and Australian Dietary Guidelines serves are added alongside the research.
- **Dental (item 10)**: a Note explains that Medicare doesn't cover most adult dental care, with the Child Dental Benefits Schedule and public dental for concession card holders.
- **Sun (item 31)**: a Note replaces "get more sun" with Cancer Council SunSmart advice (protect at UV Index 3 or above).
- **Betel nut and aflatoxin (items 8, 40, 46)**: betel nut is prohibited in food under the Food Standards Code; FSANZ's aflatoxin limit for peanuts and tree nuts (0.015 mg/kg) is added; China's "SC" licence number has no Australian equivalent, so item 40 has a Note.
- **Night shifts (item 39)**: a Note covers penalty rates under awards and the employer's WHS duty to manage fatigue (Safe Work Australia).
- **No Australian equivalent (items 40, 47)**: home-pressed peanut oil and liver fluke are kept with Notes, as they mainly matter for people buying oil outside regulated channels and for people who have eaten raw freshwater fish in East or Southeast Asia.
- **Wood heaters (item 29)**: in Australia solid-fuel burning at home mostly means wood heaters, so the cost and notes are reframed around them, with a caution that the Chinese figures come from much heavier indoor exposure.

## Items in chapter 3 where the Australian picture differs most

- **Crisis and support lines (items 18, 22, 24)**: China's 12356 hotline is replaced by Lifeline 13 11 14 and Beyond Blue, with a Note in item 18; Medicare Mental Health (1800 595 212) and MindSpot's free online courses are added as Australian ways to get help for low mood.
- **Dealing with organisations (item 19)**: China's police procedure deadlines (30-day case limit, 3-day notice, 7-day review and appeal) have no single Australian equivalent, so they move to a Note. The main text instead uses checkable Australian deadlines and channels: ASIC RG 271 (most complaints to banks and insurers answered within 30 days, then AFCA), the five emergency triage categories, and bribery of public officials as a crime.
- **Work hours and after-hours contact (items 5, 13)**: the National Employment Standards (38 hours plus reasonable additional hours, with a right to refuse unreasonable ones) and the right to disconnect (from 26 August 2024, and 26 August 2025 for small business) are added.
- **Sleep statistics (item 9)**: China's 2025 sleep survey figures are replaced by the 2016 Sleep Health Foundation national survey (average 7 hours; 33% to 45% with inadequate sleep); the Chinese figures are kept in the notes.
- **Insomnia and sleep apnoea (items 26, 27)**: Australian GP guidance (AJGP 2023), the free THIS WAY UP insomnia program and Medicare-rebated psychology are added; China's 2020 diagnostic standard is kept and labelled as such. For sleep apnoea, Medicare sleep study rebates, CPAP costs (not covered by Medicare), the Queensland loan scheme as a state example, and the legal duty to report a condition that affects driving (Austroads) are added.
- **Period pain (item 25)**: Australian endometriosis and pelvic pain clinics (33 nationally) and the reported 7-year average delay to diagnosis are added.
- **Domestic violence (item 23)**: 1800RESPECT is added.

## Items in chapter 4 where the Australian picture differs most

- **Time-use statistics (items 14, 15, 16)**: China's 2024 and 2018 time use surveys are replaced by the ABS 2024 Time Use Survey (domestic activities, checking email and social media, watching TV or streaming); the Chinese figures are kept in the notes and labelled as China's. The definitions differ, so the numbers aren't directly comparable.
- **Commuting (item 18)**: China's daily travel figure is replaced by HILDA commuting times (4.5 hours a week in 2017; almost 66 minutes a day in mainland capitals). Lease break fees and transfer duty are added to the cost of moving, and the National Employment Standards right to request flexible working arrangements (start and finish times, working from home) is added.
- **Children and social media (item 15)**: the social media minimum age (under 16, from 10 December 2025) is added to the notes.
- **Self-help for procrastination (item 13)**: the free WA Centre for Clinical Interventions workbook "Put Off Procrastinating" is added, with a caution that it isn't the material tested in the trial; China's 12356 hotline is replaced by Lifeline and Medicare Mental Health.

## Items in chapter 5 where the Australian picture differs most

- **Tax and super (items 2, 3, 20, 46)**: China's annual tax reconciliation is replaced by lodging a return by 31 October, with 2025–26 and 2026–27 resident rates. China's private pension account is replaced by concessional super contributions (cap $32,500 in 2026–27, 15% contributions tax, LISTO up to $500, preservation and early release rules). The housing provident fund (item 3) and China's self-paid employee pension (item 46) have no Australian equivalent and keep the original with Notes (FHSS scheme and the means-tested Age Pension instead).
- **Health costs (items 12, 13)**: bulk-bought generics become PBS brand premiums and substitution; China's family health account sharing becomes registering as a family for the PBS and Medicare Safety Nets (2026 PBS thresholds $1,748.20 / $277.20).
- **Consumer law (items 1, 11, 22, 23, 24, 29, 30, 31, 47, 48)**: Australian Consumer Law guarantees, gift card 3-year expiry, 10-business-day cooling-off for unsolicited sales only (no general change-of-mind right), ACCC was/now pricing guidance, and the Unfair Trading Practices Act 2026 (subscriptions, from 1 July 2027). China's triple and tenfold punitive damages, 7-day no-reason returns, livestream platform disclosure duty and fixed new-car "three guarantees" periods have no equivalent and move to Notes.
- **Credit, scams and crypto (items 6, 7, 10, 45)**: Scamwatch 2024 losses ($2 billion; investment scams $945 million), ASIC registers, payday loan fee caps, BNPL regulated as credit from 10 June 2025, money-mule penalties, and Moneysmart crypto warnings replace China's regulator rules of thumb and crypto ban (kept as original evidence).
- **Insurance and banking (items 26, 27, 40 to 44, 49)**: CTP covers injuries only, so third-party property cover replaces China's compulsory insurance limits; Financial Claims Scheme $250,000; insurance in super defaults; Life Insurance Code 30-day cooling-off; hawking ban; AFCA; super death benefit nominations; flex commission ban and add-on insurance deferred sales model.
- **Statistics replaced**: Queensland lotteries rules (60% prize pool) replace China's lottery figures; Yarra Valley Water's 2026–27 price (Melbourne) replaces Beijing's water price. China's game-spending figures and stock-market studies are kept and labelled as China's.

## Items in chapter 6 where the Australian picture differs most

- **Supplements and nutrient standards (items 3, 10, 21, 30)**: China's dietary reference intakes are replaced by Australia's Nutrient Reference Values (vitamin D adequate intake 5, 10 and 15 micrograms by age, upper level 80 micrograms; calcium 1,000 mg, 1,300 mg for women from 51 and men from 71, upper level 2,500 mg); Medicare's targeted vitamin D testing (since November 2014) is added. China's compulsory "not a medicine" warning on health foods is replaced by the TGA's listed medicines (AUST L), which aren't evaluated for efficacy before sale, with a Note.
- **Blood donation (item 17)**: China's donor fee exemptions and 6-month interval move to a Note; the main text uses Lifeblood's rules (whole blood every 12 weeks, age 18 to 75, ferritin testing) and the fact that blood is free to all patients in Australia.
- **Health checks (item 18)**: China's free blood pressure check from 35 and yearly check-up from 65 are replaced by the Heart Foundation's advice (blood pressure at least every two years from 18) and Medicare's targeted health assessments (45 to 49 at risk, yearly from 75, Aboriginal and Torres Strait Islander people), with the October 2026 review of these assessments.
- **Conversion practices (item 28)**: Australian state and territory bans are added (Queensland 2020 for health services, ACT 2021, Victoria 2022, South Australia and NSW 2025, Tasmania passed November 2026; none in WA and NT), with QLife; China's Mental Health Law and court cases are kept, the Chongqing case in a Note.
- **Workplace lifting (item 29)**: WorkSafe Victoria's and SafeWork NSW's position that "how to lift" training isn't effective is added beside the UK HSE guidance.
- **Life table (item 32)**: the WHO 2023 life table for Australia replaces China's (94.8% of 30-year-olds live to 60, 72.4% to 80); the Chinese figures are kept in the text.
- **Knee arthroscopy and melatonin (items 33, 34)**: Medicare's July 2021 knee arthroscopy rules are added; melatonin is a medicine in Australia (2 mg slow-release is pharmacist-only for 55 and over, otherwise prescription), unlike China where it's a health food.
- **Consumer protection (items 15, 22)**: China's fortune-telling fraud and livestream jewellery cases are kept as China's; WA Consumer Protection's warning on "curse" psychic scams and Australian Consumer Law rules on health claims are added.
- **No Australian equivalent (items 35, 37)**: outpatient IV drips for colds aren't usual care in Australia, so Guangdong's list moves to context with a Note. For iodine tablets, ARPANSA's advice (states decide, 130 mg adult dose, over-40s benefit less) and the Food Standards Code's iodised salt range (25 to 65 mg/kg, so 1.5 to 4 kg of salt for one dose) replace China's figures, with a Note that Australia has no nuclear power stations.
- **Emergency kit (item 36)**: Get Ready Queensland's kit list (10 litres of water per person for 3 days) and the Australian Warning System are added beside China's lists.

## Items in chapter 7 where the Australian picture differs most

Almost every item in this chapter describes a Chinese welfare, labour or legal process, so the main text was rewritten around the Australian equivalent and the Chinese rules moved to the Benefit field (as a comparison) and the Sources.

- **Income support (items 1, 6, 7, 8)**: China's contribution-based unemployment insurance becomes JobSeeker Payment (rates from 20 September 2026, liquid assets waiting period), with a Note that Australia has no contribution-based scheme. China's temporary assistance becomes Crisis Payment and charity emergency relief (Note: only for people on or eligible for income support). China's minimum living allowance becomes the range of Centrelink payments, the Low Income Health Care Card and Rent Assistance (Note on household and hukou rules). China's two disability subsidies become the Disability Support Pension, carer payments and the NDIS.
- **Wages and work (items 2, 5, 12, 13, 15, 22)**: China's labour inspection and arbitration become the Fair Work Ombudsman, the $100,000 small claims procedure and the wage theft offence (from 1 January 2025); China's 50% to 100% extra compensation and final arbitration awards move to a Note. Employment services become Workforce Australia and Inclusive Employment Australia; the rule against charging job applicants (Fair Work) replaces China's deposit ban. China's "employment difficulty" status has no equivalent (Note); wage subsidies and Free TAFE are used instead. Item 22 now covers employee versus contractor (from 26 August 2024) and the Fair Entitlements Guarantee, with a Note on household employers.
- **Health (items 9, 10, 20)**: China's annual residents' medical insurance premium has no equivalent because Medicare depends on residency (Note); item 9's money cost tag is kept from the original. Serious illness uses public hospitals, the PBS Safety Net, sick leave dismissal protection and lender hardship. Item 20 shifts from private medical insurance to income protection and insurance through super, with the Insurance Contracts Act duty of reasonable care.
- **Homelessness and ID (items 4, 11, 21)**: China's relief stations become state homelessness lines (Victoria's 1800 825 955, Queensland Homeless Hotline and others) and Ask Izzy, with a Note that there's no general right to a bed or a ticket home. Australia has no national ID card (Note); Centrelink's alternative identity arrangements are added.
- **Housing, food and super (items 16, 17, 18)**: AIHW waiting list figures replace China's public rental rules; the national minimum wage is added beside China's spending shares (kept and labelled); Payday Super and the residence-based Age Pension replace China's 15-year contribution rule, with a Note on China's contribution-linked residence rights.
- **Records, bankruptcy and debt (items 19, 23)**: Commonwealth and state spent convictions schemes and national bankruptcy (AFSA) replace China's juvenile record sealing and Shenzhen's personal bankruptcy rules; China's "dishonest judgment debtor" list moves to a Note. Lender hardship arrangements, credit report retention periods and debt management firm licensing replace China's credit card instalment rules.

## Items in chapter 8 where the Australian picture differs most

Like chapter 7, almost every item rests on a Chinese law, court interpretation or police procedure, so the main text was rewritten around the Australian equivalent, with Victoria as the example state for criminal, traffic, family violence and civil procedure rules (New South Wales until 22 December 2026). The Chinese rules moved to the Benefit field (as a comparison) and the Sources; the Chinese cases (the Wuxi and Zhuhai attacks, Guo Li, Yu Haiming and others) are kept and labelled as China's.

- **Scams (items 2, 3, 4, 8, 9, 22, 45)**: China's police stop-payment power and 96110 warning line become calling your bank, ReportCyber, Scamwatch and IDCARE (Note); National Anti-Scam Centre 2025 figures ($2.18 billion; top five types by loss) replace China's case shares (kept). Free credit reports every 3 months and 30-day corrections replace China's two free reports a year. AFP money mule warnings replace China's account-lending fines. AB loans: co-borrower liability and the Banking Code's substantial benefit checks are added.
- **Police and courts (items 5, 6, 10, 11, 33, 34, 35, 39, 40)**: Victorian detention after arrest (a reasonable time, no fixed hours), guilty pleas (no fixed discount, s 6AAA), no limitation period for most serious offences, self-defence (ss 322J to 322M, no excessive self-defence), false reports to police (Summary Offences Act s 53, 1 year), Evidence Act ss 84 and 138, and Commonwealth bribery (s 141.1, 10 years). China's per-day state compensation for wrongful custody has no equivalent outside the ACT's narrow wrongful conviction right (Note). China's formal case receipt and two-step appeal against refusal to open a case have no equivalent (Note); event numbers, victims' charters and IBAC are used instead.
- **Driving (items 1, 7)**: Victoria's failing to stop after a crash that kills or injures (10 years) and Victorian drink driving penalties replace China's rules.
- **Threats and mental health (items 13, 14, 15)**: China's 12356 line becomes Lifeline and the Suicide Call Back Service (Note); Victoria's Mental Health and Wellbeing Act 2022 (police, and assessment orders) replaces China's family referral rules.
- **Online (items 16, 37)**: s 474.17 (carriage service harassment), defamation serious harm and 1-year limit, eSafety removal schemes, the 2024 doxxing offences and the statutory privacy tort (from 10 June 2025) replace China's online violence rules.
- **Contracts, debts and limitation (items 17 to 21)**: Victoria's Limitation of Actions Act 1958 (6 years, personal injury 3/12 years, written acknowledgment), Bankruptcy Act clawback (ss 120, 121) and bankruptcy consequences (3 years and 1 day, permanent NPII listing) replace China's 3-year limitation and enforcement crimes. China's crime of refusing to execute judgments, its dishonest judgment debtor list and high spending restrictions have no equivalent (Notes). China's default "general guarantee" has a Note.
- **Relationships (items 23 to 26, 43, 44)**: family law property settlement (12 months after divorce, 2 years for de facto couples), binding financial agreements, bigamy (Marriage Act s 94, 5 years), dowry abuse; China's bride price rules and fixed pre-marital property rule have no equivalent (Notes). Family violence uses Victorian intervention orders and safety notices, non-fatal strangulation offences (October 2024), the coercive control offence passed in September 2026 (start date not confirmed; recheck), 10 days' paid family and domestic violence leave and the Leaving Violence Program. Gambling: the online wagering credit card ban (11 June 2024) and the Kowaliw add-back principle; China's refusal to enforce gambling debts has a Note.
- **Other (items 27 to 32, 38, 41, 46)**: Victorian home building contract rules ($10,000 written contract, 10% or 5% deposit), ATO director penalties and ASIC resignation (China's "legal representative" role has a Note), commercial-quantity drug importation, Victorian dog laws (Australia is rabies-free; bat lyssavirus Note), Victorian affirmative consent (ss 36, 36AA), blackmail (s 87, 15 years) and ACCCE sextortion advice, the forfeiture rule (Note on consent for life insurance), and state recording laws (participants may record in Victoria, Queensland and the NT; elsewhere generally not without consent, with a Note).

## Items in chapter 9 where the Australian picture differs most

Every item in this chapter rests on a Chinese administrative penalty or crime, so the main text was rewritten around the Australian equivalent, with Victoria as the example state for criminal, weapons, fire, fishing, wildlife and identity rules (New South Wales until 22 December 2026). The Chinese rules and cases moved to the Benefit field (as a comparison) and the Sources.

- **Online posts (items 1 to 4)**: China's offences of spreading false disaster reports, insulting heroes and martyrs, the flag and the anthem, and inciting subversion become Victoria's bomb hoax (s 317A) and false report offences, with NSW s 93Q as a contrast, Commonwealth hoax threat and 000 misuse offences, the February 2025 hate crime laws (Nazi and terrorist symbols up to 5 years with a 12-month minimum; Victoria's serious vilification offences from 20 September 2025), the "Anzac" word permission rule, and the 2024 violent extremist material offences (ss 474.45B and 474.45C). China's martyr, flag and anthem offences and its subversion-related risks have Notes. Porn sharing becomes child abuse material (ss 474.22, 474.22A) and non-consensual sexual material including deepfakes (s 474.17A).
- **Money (items 5 to 8, 16, 21)**: Victorian proceeds of crime (ss 194, 195), deception (ss 81, 82), identity crime (ss 192B, 192C), theft by finding (ss 73, 74), evidence-of-age offences, ACMA prepaid SIM ID checks, an ASIC home loan fraud case, and Insurance Contracts Act s 56. China's ID card law has a Note.
- **Daily life (items 9 to 11, 13, 14, 27, 28)**: Australia has no throwing-from-height offence (Note), so general injury law is used; Victorian law treats air guns as firearms and gel blasters as imitation firearms; CASA drone rules; ACT private gambling as the state example and the Interactive Gambling Act; Victorian wildlife and protected flora rules; Victorian fishing licence and illegal gear; Victorian total fire ban penalties and EPA litter fines. China's 12119 forest fire line becomes 000 (Note).
- **Conflict and police (items 15, 17, 19, 26)**: ACCC/ASIC debt collection limits, Victorian assault and emergency worker maximums, single-punch manslaughter (s 4A), the Financial Assistance Scheme, prohibited weapons (2 years) and controlled weapons such as knives (1 year, self-defence not a lawful excuse).
- **Sex, children and the body (items 12, 18, 20, 22, 23)**: Victorian intimate image offences (ss 53R to 53T) and optical surveillance, age of consent 16 (17 in SA and Tasmania) and s 49B with the s 49W defence, Victorian adoption (consent from 16 days, 28 days to withdraw, no private placements; Note that Australia has no safe haven law), Commonwealth organ trafficking, state sex work laws (decriminalised in NSW, Victoria and the NT; Note) and the Victorian Public Health and Wellbeing Act duty on infections (s 111), beside NSW's offence.
- **Copyright and exams (items 24, 25, 29)**: Copyright Act s 132AC and narrow fair dealing (Note on fan fiction, passing off and ACL s 18), and the TEQSA commercial cheating services offence (Note).

## Items in chapter 10 where the Australian picture differs most

The research items (1, 3 to 6, 8, 17, 20) are kept as in the original. The legal and administrative items rest on China's Civil Code, Marriage Registration Regulations and Supreme People's Court interpretations, so the main text was rewritten around the Marriage Act 1961, the Family Law Act 1975 and the child support scheme, with Victoria as the example state for stalking, inheritance, medical decisions and registry fees (New South Wales until 22 December 2026). The Chinese rules moved to the Benefit field (as a comparison) and the Sources.

- **Statistics (items 7, 9)**: ABS Marriages and Divorces 2025 (118,804 marriages, crude rate 5.3; 49,158 divorces, crude rate 2.2; median 13.4 years to divorce) and the ABS 2024 Time Use Survey replace China's 2024 civil affairs bulletin and time use surveys (kept and labelled). The divorce-to-marriage ratio becomes about 41% in Australia.
- **Stalking (item 2)**: Victorian stalking (s 21A, 10 years) and intervention order breach penalties replace China's 2026 administrative pestering offence and police no-contact orders.
- **Getting married and health checks (items 13, 14, 21)**: the one-month Notice of Intended Marriage, authorised celebrant, two adult witnesses and Victorian registry fees replace China's same-day free registration (Note). Australia has no premarital check and no duty to disclose illness; Medicare reproductive carrier testing (from 1 November 2023) is added and annulment grounds are listed (Note). An unregistered wedding becomes a de facto relationship with most rights, rather than China's mere cohabitation (Note).
- **Property and debt (items 10, 11, 12, 22)**: the Family Law Act steps from 10 June 2025, binding financial agreements, the presumption that parents' money is a gift, liability only for debts you sign, Kowaliw add-back, s 106B and Stanford v Stanford replace China's default joint and personal property rules, its parental home funding rule (Note), its joint debt rules and its 2025 rules on streamer tipping and gifts to affair partners (Note).
- **Divorce and children (items 15, 23)**: no-fault divorce after 12 months' separation, the 2-year counselling certificate, court fees from 1 July 2026, family dispute resolution, the 6 May 2024 parenting changes and the Services Australia child support formula replace China's 30-day cooling-off period (Note), fault grounds and its 20% to 30% child support guideline (Note).
- **Same-sex couples and orientation (items 18, 19)**: Australia allows same-sex marriage and recognises de facto partners, so item 18 becomes "marry or register, and make wills, appoint medical decision makers and make powers of attorney" (Victorian intestacy and medical treatment decision makers), with a Note on China's lack of recognition. Item 19 uses annulment grounds and no-fault divorce; China's "serious fault" damages have a Note.
- **Couple therapy (item 20)**: Relationships Australia SA fees and the Family Relationship Advice Line replace China's Mental Health Law rule on where therapy may be given (Note).

## Items in chapter 11 where the Australian picture differs most

Every item in this chapter rests on a Chinese criminal, administrative or civil rule, so the main text was rewritten around the Australian equivalent: the computer offences in Part 10.7 of the Commonwealth Criminal Code, the Copyright Act 1968, the Privacy Act 1988, the Corporations Act 2001 and the Interactive Gambling Act 2001, with Victoria as the example state for computer offences, police powers and ticket resale (New South Wales until 22 December 2026). The Chinese rules and cases moved to the Benefit field (as a comparison) and the Sources. Penalty units are converted at the Commonwealth rate of $364 (from 1 July 2026).

- **Police and unlocking devices (item 1)**: China's 37-day path to arrest approval becomes Victorian detention after arrest (a reasonable time), Victoria's s 465AA order (5 years) and the Crimes Act 1914 s 3LA order to give access to devices (5 years or 300 penalty units; 10 years or 600 for serious offences).
- **Computer offences (items 3, 4, 6, 8, 9, 10, 21)**: Criminal Code ss 477.2 (10 years), 477.3 (10 years, used for DDoS), 478.1 (2 years), 478.3 and 478.4 (3 years), and Victorian Crimes Act ss 247B, 247C, 247D, 247G replace China's art. 285 to 287 and their numeric thresholds (kept as China's). None has a good-faith or reported-afterwards defence; Copyright Act security testing exceptions need the owner's permission. ASD's vulnerability reporting replaces China's four official platforms.
- **Cheats, cracks and bots (items 2, 3, 20)**: Copyright Act anti-circumvention rules (s 116AN civil; s 132APC 60 penalty units; s 132APE 5 years or 550 penalty units) replace China's technical measures offence; NSW and SA ticket bot bans (NSW $22,000 individual, $110,000 corporation), Victoria's Major Events Act resale limit (face value plus 10%) and Victorian deception offences replace China's ticket bot cases.
- **Scraping and privacy (items 4, 15, 16)**: OAIC's Clearview AI determination (3 November 2021) and 2023 scraping statement, the $3 million small business exemption, the s 13G civil penalties ($50 million, 3x benefit or 30% of turnover), the Children's Online Privacy Code (registered 10 December 2026, applies from 10 December 2027, parental consent under 15), the Notifiable Data Breaches scheme and ransomware payment reporting (72 hours, turnover over $3 million) replace China's personal information crime thresholds, PIPL and ICP/MLPS rules (Note).
- **Gambling and payments (item 5)**: the ACMA online poker case ($24.24 million, including $240,000 against an aider) and AUSTRAC unregistered remittance penalties (7 years) replace China's gambling den and "helping" offences.
- **Leaving a job (items 6, 7, 12, 13)**: Corporations Act s 184(3) (15 years) for dishonest use of information, Copyright Act s 35(6), UWA v Gray for inventions, the reasonableness test (common law in Victoria, with the NSW Restraints of Trade Act as a contrast), and the 2026 non-competes Bill (exposure draft, threshold $190,100 for 2026–27, not law when checked) replace China's trade secret, work-for-hire and non-compete rules; China's paid non-compete compensation has no equivalent (Note).
- **No Australian equivalent (items 8, 10, 11, 16, 17, 18, 19)**: China's lifetime network security job ban, vulnerability publishing rules, VPN ban, ICP filing and log retention, generative AI filing (Australia's December 2025 National AI Plan relies on existing laws), unfair competition claims against ad blockers, and the AI relay station case are kept with Notes.

## Items in chapter 12 where the Australian picture differs most

Almost every item rests on a Chinese law (the Civil Code, the 2023 Company Law, the Food Safety Law, the tax collection laws, the Labour Contract Law and the Criminal Law), so the main text was rewritten around the Corporations Act, the Australian Consumer Law, the Franchising Code, the Banking Code of Practice, the Food Standards Code, ATO tax and super rules, the Fair Work Act, the Trade Marks Act and the Copyright Act, with Victoria as the example state for food businesses, partnerships, retail leases, planning approval, workers compensation and good Samaritans (New South Wales until 22 December 2026). The Chinese rules and cases moved to the Benefit field (as a comparison) and the Sources. ASIC fees are the 1 July 2026 figures.

- **Liability and structure (items 1 to 4)**: sole trader and partner liability, member liability limited to the agreed share price, insolvent trading (s 588G), ATO director penalty notices and ASIC disqualification (s 206F) replace China's household business, subscribed capital and veil-piercing rules. China's family-property liability for household businesses and its one-shareholder burden of proof have Notes. Guarantees use the Banking Code (capped liability, documents, third-day wait, thinner protection for director guarantors) in place of China's general versus joint guarantee split.
- **Franchises and registration (items 5, 6, 7)**: the Franchising Code (disclosure 14 days ahead, Franchise Disclosure Register, 14-day cooling-off) replaces China's MOFCOM filing; China's two-stores-for-a-year rule has a Note. ABN, business name ($47 / $108), company ($636), GST at $75,000 and ABLIS replace China's free same-day registration.
- **Food (items 8 to 11)**: Victorian council registration classes versus Safe Food Victoria licences (from 1 July 2026), Standard 3.2.2A, PEAL allergen labelling, Standard 1.2.7 (no therapeutic claims) and ACL penalties, and Victoria's Food Act 1984 ss 8 to 16 (knowing offences up to 2 years; figures from the 2010 version, flagged in the Notes) replace China's permit tiers, GB 7718 and Criminal Law arts 143 and 144. China's tenfold compensation has a Note.
- **Tax and annual review (items 12, 13, 14, 25)**: nil BAS, failure to lodge penalties ($364 per 28 days, up to 5 units), director penalty notices, the GST threshold, Criminal Code s 134.2, ATO scam guidance (1800 008 540) and s 148.1, the ASIC annual review, late fees and lookalike renewal notices replace China's zero returns, abnormal taxpayer status, VAT threshold, 12366 and annual reports. Australia has no annual report for sole traders or public abnormal list (Note).
- **Contracts and staff (items 15, 16, 17)**: the 10% deposit convention (Workers Trust), unfair contract terms for small business and PPSR retention of title replace China's double-return earnest money (Note). The Fair Work Information Statement, pay slips, Payday Super and the new SG charge (from 1 July 2026), Victorian WorkCover insurance and pay deduction rules replace China's double wages for unsigned contracts (Note) and social insurance registration.
- **Products and IP (items 18 to 21)**: ACL s 36 (wrongly accepting payment) is added to the pre-sales research item; mandatory safety standards replace China's CCC; Trade Marks Act offences (5 years/550 PU indictable, 12 months/60 PU summary, corporate liability) and Copyright Act s 132AC replace China's counterfeit and copyright crime thresholds. Australia has no "named my supplier" defence to trade mark damages (Note).
- **Work, exit, fundraising and premises (items 22, 23, 24, 26, 27, 28)**: worker safety duties (Victoria's OHS Act s 25) and Victoria's Wrongs Act s 31B; voluntary deregistration ($52), small business restructuring (debts up to $1 million), safe harbour and national personal bankruptcy; Scamwatch task scams and ACCC fake review rules beside China's e-commerce scam cases; Chapter 6D small scale personal offers (fewer than 20 people, $2 million, no advertising) and crowd-sourced funding replace China's illegal fundraising crime (Note); Victorian planning and building permits and the Retail Leases Act 2003 disclosure statement (14 days) replace China's unanimous owner consent and cooking fume ban (Note); and Victoria's Partnership Act 1958 defaults (equal shares regardless of capital, no salary) replace China's contribution-based defaults.

## Items in chapter 13 where the Australian picture differs most

Most items are first aid, so the research and international guidelines are kept as in the original, and China's 120 and 110 are replaced by 000 throughout. Where Australian first aid advice (ANZCOR, as published by healthdirect, state health departments and poisons centres) differs from the original, the main text follows the Australian advice and the Notes explain the difference. Victoria is the example state for criminal law, victims support and sexual assault services (New South Wales until 22 December 2026).

- **Different first aid (items 7, 26, 29, 34, 43, 44)**: choking in adults and children over 1 is up to 5 back blows then up to 5 chest thrusts, with abdominal thrusts advised against (the original teaches back blows plus abdominal thrusts); snakebite uses a pressure immobilisation bandage for all Australian snakes (the original says "don't tie it tight"); ticks are frozen with an ether spray, not pulled with tweezers ("freeze it, don't squeeze it"); infant chest compressions and thrusts use 2 fingers, as healthdirect teaches, with the 2025 US change to the heel of the hand explained; the chest pain headline uses the Heart Foundation's 10 minutes rather than NICE's 15.
- **December 2026 update (20 items changed in the original)**: anaphylaxis follows the ASCIA plan, adrenaline first and then 000, with or without a rash (item 15); choking keeps healthdirect's order, 000 before back blows (item 26); chemical burns are rinsed for at least 20 minutes (healthdirect) rather than 15 (item 21); a hypo is under 4.0 mmol/L (NDSS) rather than 3.9 (item 17); bat saliva in the eyes, nose, mouth or broken skin needs medical care, but simply touching a bat doesn't need treatment if the history is reliable, unlike China's rules (item 13). Item 2's change (Chinese court time limits) isn't carried over, because this edition leaves out that part of the cost.
- **Rescuers and the law (items 1, 2, 16, 39)**: China's Civil Code art. 184 is replaced by good Samaritan laws (Victoria's Wrongs Act s 31B), with Queensland's lack of protection for lay bystanders; the NT's s 155 duty to rescue (7 years) is added. China's national "acting bravely" benefits become Victoria's Financial Assistance Scheme (people injured stopping a crime, rescuing a victim or arresting an offender), Medicare and workers' compensation, with a Note on the Australian Bravery Decorations.
- **Crime (items 36, 37)**: Victorian robbery (ss 75, 75A: 15 and 25 years), self-defence (s 322K), affray (s 195H, 5 years), concealing an offence for benefit (s 326) and failure to disclose child sexual abuse (s 327), with NSW s 316 as a contrast, replace China's robbery, group fight and witness rules (kept as China's).
- **Services and numbers**: Poisons Information Centre 13 11 26 (item 20, giving no milk or water unless told, following the Red Cross); the Victorian PEP phoneline 1800 889 887 and NSW Health's PEP costs as a guide (item 38); the Sexual Assault Crisis Line Victoria 1800 806 292 and over-the-counter emergency contraception (72 and 120 hours) (item 42); adrenaline autoinjectors on the PBS by authority or over the counter (item 15); Energy Safe Victoria's 8 to 10 metre rule for fallen powerlines (item 18); WA Police and AMSA outback advice (3 litres per person per day, stay with the vehicle, registered PLB) (item 27).
- **Statistics added**: Royal Life Saving's 357 drowning deaths in 2024–25 (item 25); the Australian Snakebite Project (median 87 envenomings and 2 deaths a year) (item 29); ACCC's five children a week to emergency with button battery injuries and the small magnet ban (item 45); the 1989 Newcastle earthquake (item 30). China's carbon monoxide, snakebite, tick disease and GI bleeding figures are kept and labelled as China's.
- **Smoke alarms (item 24)**: Victorian alarms on every storey and Queensland's interconnected photoelectric alarms by 1 January 2027.
- **No Australian equivalent (items 13, 31, 33, 39)**: rabies in dogs and cats (Australia has only bat lyssavirus; NSW Health bat bite advice is added), bears (dingo advice from K'gari and cassowaries are added), high altitude (Kosciuszko is 2,228 m) and China's bravery benefits are kept with Notes.

## Items in chapter 14 where the Australian picture differs most

Victoria is the example state where state law matters, here and in every chapter. The research (Google's login challenge study, the AI relay measurement study) and the overseas government guidance (CISA, FCC, UK NCSC, US FTC) are kept as in the original.

- **Passwords and MFA (items 1, 2)**: the Australian Cyber Security Centre's advice (turn on MFA first; passphrases of 4 or more random words, at least 15 characters, unique per account) is added beside CISA's.
- **Phones and SIMs (items 3, 4, 12)**: ACMA's Customer Identity Authentication Determination 2022 (MFA before SIM swaps and other high-risk transactions, from 30 June 2022), Optus and Vodafone default SIM PIN 0000, AMTA's IMEI blocking across all Australian networks and provider numbers, Victoria Police online reporting and 131 444, and ACMA's 6-month number recycling period replace China's carrier numbers, the MIIT case (kept as China's) and the 90-day freeze.
- **Card fraud (item 5)**: the ePayments Code (no liability after reporting or where you clearly didn't contribute; the bank must prove contribution; $150 cap; 21 and 45 day investigation limits), the June 2026 HSBC penalty and the Scams Prevention Framework (mostly from 31 March 2027) replace the Supreme People's Court's bank card rules (kept as a comparison, with a Note on credit card repayment and credit records).
- **Privacy rights (items 7, 8)**: APP 3.2 (reasonably necessary), APP 3.3, the OAIC's guidance on bundled and withdrawn consent, APP 11.2, 12 and 13, the 30-day response expectation and OAIC complaints replace China's Personal Information Protection Law (kept as a comparison). Notes explain that Australia has no rule that an app must serve you if you refuse non-essential data, a small business exemption, no general right to deletion, and no right to sue directly under the APPs (only the statutory privacy tort since 10 June 2025).
- **Facial recognition (item 9)**: biometric information as sensitive information, the Bunnings determination (29 October 2024) and Administrative Review Tribunal decision (4 February 2026), the Kmart determination (September 2025), OAIC retail guidance (July 2026) and Victoria's ban on surveillance devices in workplace toilets, washrooms, change rooms and lactation rooms replace China's 2025 facial recognition measures (kept as a comparison, with a Note).
- **No Australian equivalent (items 10, 11)**: the AI relay warning from China's Ministry of State Security is kept with a Note. China's "one ID check" for phone cards and linked accounts and UnionPay's card check have no equivalent; the main text uses free credit reports, free credit bans (21 days, extendable without limit), IDCARE and the Commonwealth victims' certificate.

## Items in chapter 15 where the Australian picture differs most

Almost every item rests on a Chinese law (the 2025 Housing Rental Regulations, the Civil Code, the Supreme People's Court's commercial housing interpretation, the property management and housing provident fund regulations), so the main text was rewritten around Victorian and Commonwealth law, with Victoria as the example state. The Chinese rules moved to the Benefit field (as a comparison) and the Sources.

- **Renting (items 1 to 5, 8)**: Victoria's bond cap (one month's rent unless rent is over $900 a week), RTBA lodgement within 14 days, condition reports (5 business days), evidence 3 business days before a bond claim (from 13 October 2026) and Rental Dispute Resolution Victoria replace China's bond contract terms. Only police with a VCAT warrant can evict; no-fault notices banned and 90 days' notice for rent increases (25 November 2025); fee-free rent payments (13 October 2026); the ban on accepting more than one month's rent in advance; sale during a lease (90 days' notice, not before the fixed term ends, $30 or half a day's rent per sales inspection); rooming house registration (4 or more people) and rent increase limits. Agents may handle rent through trust accounts in Australia, unlike China (Note in item 3).
- **Checking title (items 6, 14)**: mortgagee repossession (s 91ZZK; a renter can't stop it unless the lease predates the mortgage), the Section 32 vendor's statement with a title search, and a purchaser's caveat replace China's property register search and advance notice registration.
- **Buying (items 7, 9 to 13)**: deposits held in an agent's or conveyancer's trust account (not released for 28 days), payment redirection scam warnings, the Farming Zone 40-hectare dwelling rule and the foreign established dwelling ban (to 30 June 2029) replace China's homestead ban (Note). Off-the-plan: 10% deposit cap, 18-month default sunset and ss 10A to 10E consent or Supreme Court order. Cooling-off of three clear business days ($100 or 0.2%), none at auction, and finance clauses replace China's deposit refund rules. China's 3% floor area rule has no equivalent (Note); ACL ss 18 and 30 are used. Late completion uses the Domestic Building Contracts Act warranties, s 32 delays and DBDRV (Note).
- **Loans (items 15, 16)**: the ACCC's 2020 finding that existing borrowers pay 0.58 to 1.04 points more than new ones, the 2011 exit fee ban and an AUD calculation ($600,000, 7.5% vs 7.0%: about $73,000) replace China's LPR negotiation. China's housing provident fund has no equivalent (Note); the 5% Deposit Scheme (from 1 October 2025), Victoria's first home buyer duty exemption ($600,000, concession to $750,000), the $10,000 First Home Owner Grant and FHSS are used.
- **After moving in (items 17, 18)**: Owners Corporations Act fee notices (28 days plus 28 days), internal disputes and VCAT, and ESC energy disconnection rules with EWOV replace China's property management rules. Domestic building statutory warranties (10 years, passing to later owners), domestic building insurance (6 years structural, 2 years non-structural) and the Home Warranty Scheme (contracts from 1 July 2026) replace China's housing quality guarantee and minimum warranty periods.

## Items in chapter 16 where the Australian picture differs most

Most items are clinical research and international guidelines (ADA, ACR, NICE, EAU, KDIGO, GOLD), which are kept as in the original. Medicare and the PBS are national, so state law hardly matters here; Victoria is the example only for state services (LiverWELL). Australian guidance is added beside the original guidelines.

- **Health system items (items 2, 3, 5, 6)**: China's outpatient chronic condition certification and cross-provincial settlement become the GP chronic condition management plan (MBS items 965 and 967 from 1 July 2025; up to 5 rebated allied health visits a year; old plans valid to 30 June 2027), with a Note that Medicare and the PBS are national. China's HR test recognition rule becomes My Health Record share by default (written pathology and imaging reports from 1 July 2026), with a Note. China's 12-week community prescriptions become 60-day PBS prescriptions (almost 300 medicines; final stage 1 September 2024), with a Note on bulk billing incentives for all Medicare-eligible patients (1 November 2025). China's basic and personalised family doctor packages become MyMedicare (free, voluntary, from 1 October 2023) and the Bulk Billing Practice Incentive Program, with a Note.
- **Medicines and prices (items 1, 4, 9, 11, 13)**: Home Medicines Review and dose administration aids (item 1); TGA listed medicines (AUST L, not assessed for efficacy) and the TGA St John's wort interaction sheet replace China's health food warning (item 4); allopurinol PBS price, Australian Prescriber's 0.36 mmol/L target and the 2022 AJGP suggestion of HLA-B\*5801 screening for Han Chinese and Korean patients; benzbromarone (China) versus probenecid (Australia) (item 9); entecavir and tenofovir on the PBS with any doctor able to prescribe from 1 September 2026, replacing China's bulk-purchase price (item 11); dapagliflozin on the PBS for CKD from 1 September 2022, expanded 1 February 2026 (item 13).
- **Statistics replaced**: AIHW COPD prevalence (4.8% of people 45 and over in 2022) and the October 2024 COPD Clinical Care Standard (item 12); AIHW CKD markers in 14.2% of adults, 7.4% of them aware (2022–24) (item 13); Doherty Institute hepatitis B care cascade (24.5% in care, 12.6% on treatment, almost a third undiagnosed) (item 11). China's COPD, CKD and diabetic CKD figures are kept and labelled as China's.
- **Australian guidance added**: RACGP eye (at diagnosis, then two-yearly) and risk-based foot checks, NDSS cycle of care and KeepSight (item 7); GESA 2022 consensus on liver cancer surveillance (item 11); Lung Foundation Australia's pulmonary rehabilitation finder (item 12); Kidney Health Australia's yearly Kidney Health Check for diabetes, high blood pressure and First Nations people 18 and over (item 13); the COSA 2018 position statement on exercise in cancer care (item 14).

## Items in chapter 17 where the Australian picture differs most

The health items (8, 9, 10, 13) are international research, kept as in the original with Australian services added. The legal and money items were rewritten around the Australian equivalent, with Victoria as the example state for powers of attorney, medical decisions, wills, VCAT and driver licensing.

- **Planning ahead (items 1, 2)**: China's single guardianship agreement becomes two Victorian documents, the enduring power of attorney and the medical treatment decision maker appointment, with VCAT as the fallback (Note). China's six forms of will become Victoria's rule of writing plus two witnesses; an unwitnessed handwritten will, valid in China, needs a court application in Victoria (Note). Marriage revoking a will, intestacy and the section 11 witness rule are added.
- **Scams and home equity (items 3 to 6)**: Scamwatch 2025 figures for people 65 and over ($88.8 million, 26.5% of losses), elder financial abuse, and the 10-business-day cooling-off are added; the FTC and Chinese cases are kept. China's illegal fundraising in elder care becomes unsolicited retirement investment and super-switching offers (Shield and First Guardian), with a Note on China's "bear your own losses" rule. China's pilot reverse mortgage insurance becomes the Home Equity Access Scheme (3.95%) and regulated reverse mortgages. The original's pointer to Section 13 for scam rules is left out of item 3, because that chapter has no scam items.
- **Care (items 7, 11)**: long-term care insurance has no equivalent (Note); Support at Home (budgets from 1 October 2026), the NDIS under 65 and carer payments are used. China's 12-month deposit cap has no equivalent (Note); refundable deposits (2% a year retention for up to 5 years, refund within 14 days, $789,686 approval threshold from 1 July 2026) and the Accommodation Payment Guarantee Scheme are used. The health.gov.au web page still showed the 2025–26 threshold when checked, so the 2026–27 figure comes from the department's 1 July 2026 schedule.
- **Carer's leave (item 12)**: provincial leave for only children becomes the National Employment Standards' paid and unpaid carer's leave, which has no such limit (Note).
- **Memory checks (item 13)**: Dementia Australia 2026 prevalence, the Medicare 75+ health assessment, Victoria's CDAMS clinics and the duty to report dementia to Transport Victoria are added.
- **Cataracts (item 9)**: AIHW median public wait of 106 days (2024–25) is added.

## Items in chapter 18 where the Australian picture differs most

The author's own reasoning (items 4 to 6) and the fertility research (item 7) are kept as in the original, with Australian figures added. Items 1 to 3 were rewritten around the Australian equivalent, with Victoria as the example state.

- **Family payments (item 1)**: China's flat 3,600 yuan childcare subsidy and its tax deduction for children have no equivalent (Note). Family Tax Benefit, the newborn payments, the Child Care Subsidy (rates from July 2026; 72 hours a fortnight since 5 January 2026) and Victoria's Free Kinder are used instead.
- **Parental leave (item 2)**: China's 98 days of maternity leave, wage-linked maternity insurance and provincial leave become Parental Leave Pay (130 days at $200.94 for births from 1 July 2026) and up to 12 months of unpaid leave under the Fair Work Act. A Note covers the flat minimum-wage rate and the lack of yearly childcare leave. The Services Australia income test web page still showed 2024-25 limits when checked, so the 2025-26 limits come from its July 2026 payments guide and the DSS rates list.
- **Pregnancy and breastfeeding at work (item 3)**: general protections (21 days to apply), safe jobs, flexible work requests and Victorian equal opportunity law. China's daily breastfeeding hour and its ban on overtime and night shifts have no equivalent (Note).
- **Time and money (items 4, 5)**: ABS 2024 Time Use Survey figures and a worked example at the minimum wage; Victorian school payment rules; the 2024 budget standards report is cited only to show what such totals leave out.
- **Age and fertility (item 7)**: ANZARD 2024 live birth rates are added beside the UK figures, and the "In plain words" field uses them. China's ban on assisted reproduction for single women is kept as a comparison; single women can have treatment in Victoria.

## Items in chapter 19 where the Australian picture differs most

The health research (items 10 and 16) is kept as in the original. The rest was rewritten around the Fair Work Act (national) and Victoria's safety and WorkCover schemes, with Victoria as the example state.

- **Pay and leave (items 1, 2, 3)**: China's national overtime rates and 50% to 100% late-payment add-on have no equivalent (Note); award rates are used, with the General Retail Industry Award as the example. Annual leave that grows with total working life and triple pay for missed leave become 4 weeks a year plus Victorian long service leave (Note). China's legal limits on probation have no equivalent (Note); the 6 and 12 month minimum employment periods are used.
- **Ending a job (items 4 to 8, 17, 18)**: "N", "N+1" and "2N" become redundancy pay, notice, and unfair dismissal (cap $95,050 from 1 July 2026) or general protections, with Notes where they don't line up. China's leaving certificate becomes the Employment Separation Certificate (Note). The 2026-27 tax-free redundancy limits replace China's 3-times-average-wage exemption.
- **Safety and WorkCover (items 9 to 15)**: Victorian WorkCover steps, weekly payments, impairment thresholds and death payments replace China's work injury insurance. Commuting injuries go to the TAC in Victoria, and states differ (Note). China's 48-hour sudden illness rule and compulsory leaving health check have no equivalent (Notes). The 2026-27 maximum impairment lump sum is left out because sources disagreed and WorkSafe's own table couldn't be opened.
- **Bullying (item 16)**: Fair Work Commission stop orders, Victoria's psychological health regulations (1 December 2025), Brodie's Law, mental injury claims and the July 2026 limits on non-disclosure agreements replace China's general provisions.
- **Contracts, super and changes (items 19 to 25)**: China's double wages for no written contract, resigning with a payout over unpaid social insurance, closed list of penalties, one-month acceptance rule and 10% cap on labour hire have no equivalent (Notes). Super, the ATO's unpaid super process, deduction rules, fixed-term contract limits and "same job, same pay" orders are used. We found no general Australian duty to give an employee a copy of the signed contract, and say so in item 25.

## Items in chapter 20 where the Australian picture differs most

Translated from commit `c19aac9`, because the original corrected items 4, 6, 7, 10 and 15 after `2e42ee1` (for example, honey went from grade A to B, and the vitamin K figures were replaced). The research is kept as in the original. Victoria is the example state.

- **Safe sleep (item 1)**: Red Nose's 2024 figures and the infant sleep product standards (in force 19 January 2026) are added. A Note says Red Nose doesn't actively encourage dummies, unlike the American guideline.
- **Vaccines (items 2, 3)**: the National Immunisation Program (May 2026), Victoria's schedule (July 2026), the RSV program and No Jab No Play replace China's 2026 schedule and vaccine law.
- **Feeding (items 4, 5, 6)**: NHMRC guidelines and ABS 2022 breastfeeding rates. Item 5 keeps the original's 70°C advice, with a Note that most Australian advice says boiled water cooled to lukewarm; Queensland Health's *Cronobacter* fact sheet says 70°C or hotter.
- **Vitamin K (item 7)**: the NHMRC joint statement, consent, and the three-dose option by mouth.
- **Fever (item 8)**: Australian sources differ slightly (Pregnancy, Birth and Baby says emergency department under 3 months; the Royal Children's Hospital says a doctor as soon as possible, and hospital under 1 month). The original's stricter advice is kept.
- **Nappies (item 10)**: ACCC recalls and CHOICE tests replace China's spot checks, with a Note. The formamide investigation is kept as China's.
- **Second-hand items (item 11)**: Transport Victoria's car seat checks and the Australian cot standards are added. A Note says Red Nose accepts a second-hand mattress that is firm, clean and well fitting.
- **Peanut (item 12)**: a Note gives ASCIA's advice to introduce common allergens to all babies before 12 months, with a doctor's advice first for severe eczema or an existing food allergy.
- **Jaundice (item 13)**: Australian advice treats pale poo as urgent. Victorian maternal and child health visits replace China's home visit and 28-day check.
- **Walkers (item 15)**: not banned in Australia; the 2013 mandatory standard and ACCC injury figure are used.
- **Vitamin D (item 16)**: the original says all babies; Australian advice is targeted at babies at risk, so the title and "In plain words" were changed and a Note explains.
- **Hot water (item 17)**: Victoria's 50°C bathroom limit, the 5 August 1998 cut-off and tempering valves are added.

## Items in chapter 21 where the Australian picture differs most

Translated from commit `c19aac9`. The chapter is rewritten for people who live in Australia and travel overseas. Chinese rules move to the Benefit field (as a comparison) and the Sources. Victoria is the example state.

- **Travel warnings and consular help (items 1, 2, 3, 11)**: Smartraveller's four levels, the Consular Emergency Centre, DFAT's 2025-26 figures and its limits on help replace China's alerts, 12308 hotline and consular regulations. A Note in item 1 says we found no Australian match for border officials talking people out of travel.
- **Insurance (item 4)**: a Note covers the 11 reciprocal health care agreements.
- **Job scams (item 5)**: Smartraveller's warnings on scam centres. China's 6-month to 3-year exit ban has no equivalent (Note on passport refusal and cancellation).
- **Cash (item 6)**: the title and main text change to AUSTRAC's A$10,000 reporting rule. China's yearly withdrawal cap and foreign cash permit have no equivalent (Note).
- **Passports (item 7)**: Australian Passport Office rules and 2026 fees.
- **Driving (item 8)**: reversed. Australia joined the 1949 convention, so real permits exist (AAA and clubs such as RACV). A Note keeps the original's point about mainland China.
- **Visa help and invitations (items 9, 10)**: the OMARA register, Migration Act ss 234 and 280 to 282, and Sponsored Family bonds replace China's agency filing system and fines. A Note says the register doesn't cover other countries' visas.
- **Medicines (item 12)**: Japan's and Singapore's rules are kept; PBS export rules and the 3-month limit for entering Australia are added.
- **Food at the border (item 13)**: DAFF's rules replace China's banned list. DAFF pages gave different maximum on-the-spot fines (A$6,260 on an older page, A$6,600 on newer ones); the newer figure is used, with a caution that penalty units rose on 1 July 2026.
- **Pages that couldn't be opened**: Smartraveller's Consular Services Charter and its medicines page. Other Smartraveller, embassy and agency pages were used instead.

## Items in chapter 22 where the Australian picture differs most

Translated from commit `c19aac9`. The research items (6 to 13) are kept as in the original, with some Australian figures added. Items 1 to 5 were rewritten around Australian rules, with Victoria as the example state.

- **Exits (item 1)**: Victoria's building regulator, the Victorian Liquor Commission's closure power and Fire Rescue Victoria's reporting line replace China's entertainment venue rules.
- **Prices (item 2)**: Victorian businesses generally don't have to display prices, so the advice becomes "ask". ACCC total price and surcharge rules (including the end of card surcharges from 1 October 2026) and chargebacks are added. China's 12315 hotline has no on-the-spot equivalent (Note).
- **Drugs (item 3)**: China's crime of letting others use drugs has no direct match found in Victoria (Note). Deemed possession (s 5), permitting trafficking or cultivation (s 72D), introducing (s 74) and use (s 75) are used. The Act itself couldn't be opened, so these rest on Victoria Legal Aid, The Law Handbook and two law firm pages.
- **Spiking and vapes (item 4)**: Victoria's 2026 etomidate alert, s 41H of the Summary Offences Act and 2002-03 national estimates replace China's case. A Note covers pharmacy-only vapes and voluntary treatment.
- **Escape rooms (item 5)**: the title changes, because China's ban on flats and deep basements has no equivalent (Note). Class 9b and the National Construction Code's exit door rule are used.
- **Costs and support (items 6, 7, 13)**: Medicare mental health sessions, Australian MBSR course prices and U3A are added.
- **Company (item 9)**: HILDA isolation and loneliness figures (2002 to 2023) are added.
- **Alcohol and hot water (item 11)**: the 2015-2024 Australian study of bath and hot tub drownings is added beside the Finnish and Japanese data.
- **Helmets (item 12)**: Victorian helmet law and resort policies are added. The bicycle fine amount wasn't found on an official page, so only the e-scooter fine is given.

## Items in chapter 23 where the Australian picture differs most

Translated from commit `c19aac9`. The research items (2, 7, 14 to 19) are kept as in the original. The rest were rewritten around Australian rules, with Victoria as the example state.

- **Leaving school and child work (item 1)**: Victoria's leaving age of 17, the Year 10 rule, the 25-hour rule and child employment licences (under 15) replace China's ban on hiring under 16. A Note says there's no single national age.
- **Education levels (item 3)**: ABS Education and Work, May 2025, replaces China's census in the title. The point changes: a degree is a minority qualification overall but held by nearly half of those aged 25 to 34.
- **Help with costs (item 4)**: Free TAFE, 2027 student contributions, HECS-HELP (2026-27 threshold $69,528) and student payments. The Prac Payment page gave $331.65 a week, which matches an older Austudy rate, so the text says "a little over $330".
- **Without an ATAR (item 5)**: the VCE Vocational Major, VTAC pathways and Grattan's 2019 report. China's rule protecting vocational graduates from employer conditions has no match we found (Note).
- **Returns (items 6, 7, 24)**: Leigh (2025) is added beside the Chinese, global and UK studies. Item 6 has a made-up worked example, labelled as such.
- **Checking a course (item 8)**: training.gov.au, USI transcripts and TEQSA replace China's catalogue and certificate lookup. ASQA's own media releases couldn't be opened, so its totals come from a trade news site.
- **Subsidies (item 9)**: Free TAFE, the Key Apprenticeship Program and apprentice loans. The $2,500 payment for other priority trades in 2027 comes from a news report.
- **Automation (item 10)**: Jobs and Skills Australia's 2025 generative AI study is added.
- **Licences, shortages and pay (items 11, 12)**: Energy Safe Victoria, award rates, the 2026 Occupation Shortage List and ABS earnings. The original gave no pay by trade because China's data has none; Australia's occupation profiles do.
- **Professional titles (items 20 to 23)**: China's 27 title series have no equivalent (Notes). The items now cover occupational registration, accounting credentials and BAS agent registration, false documents and contract cheating, and award classifications.
- **Master's and PhD (items 24, 25)**: 2026 full fees, FEE-HELP, the 2025 Graduate Outcomes Survey and 2027 RTP stipends are added. China's crisis line is replaced by Lifeline.

## Items in chapter 24 where the Australian picture differs most

Translated from commit `c19aac9`. Almost every item rests on a Chinese health system rule, so the main text was rewritten around Medicare, public hospitals, the PBS and private insurance, with Victoria as the example state. The Chinese rules move to the Benefit field (as a comparison) and the Sources.

- **Referrals and costs (items 1, 2, 3)**: China's carried-over deductibles, payment rates by hospital level and reserved appointments become GP referrals, bulk billing, Medicare Urgent Care Clinics and public specialist clinics. Notes cover deductibles and ticket touts. The health department says an unreferred visit is billed at a lower Medicare item; my.gov.au says Medicare won't cover it. Item 1 gives both.
- **Travelling for treatment (item 4)**: VPTAS and ambulance cover replace China's cross-province registration. We couldn't find the current VPTAS rates, so the text gives the phone number.
- **Records and disputes (items 5, 6)**: the Health Records Act, freedom of information, the duty of candour and the Health Complaints Commissioner. Sealing of records has no equivalent (Note). The $43 fee is our own calculation from the 2024 fee rules (2.5 fee units) and the 2026-27 fee unit ($17.27). Monash Health's form gives two application fees ($34.50 and $33.60); the one it marks as effective 1 July 2026 is used.
- **Emergency departments (items 7, 8)**: the five-category Australasian Triage Scale replaces China's four levels. No Australian match was found for China's emergency aid fund (Note). The Note also says we found no official Victorian page stating outright that emergency care can't be refused over money.
- **Injury assessment (item 9)**: TAC, WorkCover and Wrongs Act thresholds replace China's ten grades.
- **Disability (item 10)**: the title changes, because Australia has no single disability certificate (Note).
- **Thanking staff (item 11)**: the Medical Board's code and a Victorian hospital's gift procedure. China bans gifts; here small ones are usually fine, so the advice is softer.
- **Dental implants (item 12)**: Australian prices come from the 2022 ADA fee survey (through CHOICE) and one Melbourne clinic's own guide. There's no price cap (Note).
- **Medicines (item 13)**: PBS scripts at community pharmacies, shortages and access schemes replace China's "dual-channel" pharmacies.
- **Telehealth (item 14)**: Medicare's 12-month rule and MyMedicare. Australia doesn't ban a first consultation by telehealth (Note).
- **Bills (item 15)**: reframed around private patients, because public patients normally get no bill for treatment.

## Items in chapter 25 where the Australian picture differs most

Translated from commit `c19aac9`. Every item rests on a Chinese rule, so the main text was rewritten around Australian ones, with Victoria as the example state. The Chinese rules and cases move to the Benefit field (as a comparison) and the Sources. The cost tags are the original's, so `money=0` reflects the original's paperwork costs; the Cost line gives the Australian fees.

- **Deaths and certificates (items 1, 2, 5)**: 000 and the coroner replace China's police reporting; the doctor's 48-hour notice and the BDM certificate replace China's single death certificate. Cancelling household registration becomes registering the death and telling agencies (Note).
- **Body and autopsy (items 3, 4)**: no funeral home monopoly (Note). The 48-hour limits in Victoria apply to objections and appeals, not to the autopsy itself. Sealing medical records has no match we found (Note). The request process comes from the Coroners Court's 2017 guide.
- **Funeral prices (items 6, 7, 8)**: Victoria's price list rules (1 August 2025 and 26 May 2026), ACCC cases and the public register replace China's regulated basic services and agent filing (Notes). Consumer Affairs Victoria's pages give different maximum penalties for price list breaches, so no figure is given.
- **Money (item 9)**: super death benefits, Centrelink, TAC and unclaimed money replace the housing provident fund and survivor benefits (Note).
- **Accounts (item 10)**: the title changes, because relatives have no general legal right to a dead person's data (Note). The status of reform comes from a September 2026 law firm summary.
- **Debts (item 11)**: the title changes, because nobody has to give up an inheritance to avoid debts. Disclaiming is in a Note.
- **Probate (item 12)**: bank limits, survivorship and small estates replace China's 50,000 yuan rule and notaries (Note). The court's 2026-27 fee list couldn't be opened, so filing fees come from a third-party calculator that cites it.

## Items in chapter 26 where the Australian picture differs most

Translated from commit `c19aac9`. Almost every item rests on a Chinese licence, filing or platform duty, so the main text was rewritten around national Australian law, with Victoria as the example state for defamation and contracts with children. The Chinese rules move to the Benefit field (as a comparison) and the Sources. The cost tags are the original's, so items 2 and 3 keep `money=high`, which reflects China's licences; the Cost line explains this. The original's companion article on Chinese licences (`docs/`) isn't translated and is linked in Chinese.

- **Payments (item 1)**: AFSL rules for non-cash payment facilities and AUSTRAC registration replace China's payment licence. No official page gives a simple answer for small marketplaces, so the text says to get advice. The payments licensing bills were still drafts in the latest sources found (October 2026).
- **Licences and filing (items 2, 3, 4)**: the titles change, because Australia has no website licence, livestream permit or ICP filing (Notes). Trade licences, the broadcasting exclusion, the streaming content rules and .au domain eligibility are used instead.
- **Marketplaces (item 5)**: the Sharing Economy Reporting Regime and ACCC product safety guidance replace China's seller verification and quarterly tax reports (Note).
- **User content (item 6)**: the Online Safety Act, the digital duty of care (Act No. 117 of 2026, starts 2 December 2027) and Victoria's defamation defence. Law firm summaries describe the change from 48 to 24 hours as the time to comply with a removal notice. The Acts show it's the time to act on a user's complaint, so the text follows the Acts. The $109.2 million figure for codes and standards is our own calculation.
- **Identity and age (items 7, 8)**: the titles change. Australia has no real-name rule or gift age bands (Notes); the social media minimum age applies instead. The start date of the doubled $99 million penalty wasn't confirmed.
- **Copyright (item 9)**: the title changes, because the safe harbour leaves out ordinary platforms. The Redbubble case replaces China's 15-day process (Note).
- **Data (items 10, 12)**: APP 8 and the Notifiable Data Breaches scheme replace China's export thresholds and 4-hour reports.
- **Subscriptions (item 13)**: the Unfair Trading Practices Act 2026, from 1 July 2027. Reminder rules hadn't been made in the sources found.

## Items in chapter 27 where the Australian picture differs most

Translated from commit `c19aac9`, because the original corrected several items after `2e42ee1` (for example, it added the higher folic acid dose for people at high risk). The research is kept as in the original. Victoria is the example state. The cost tags are the original's, so items 13 and 14 keep `money=low` although both are free in Victoria.

- **Folic acid (item 1)**: the RACGP's start time (at least 1 month before) and 5 mg high-risk dose are given beside China's 3 months and 4 mg. No free Australian program was found (Note).
- **Check-ups (item 2)**: 10 visits for a first baby and 7 for later ones, starting before 10 weeks, replace China's handbook and five free visits (Note).
- **Infections (item 3)**: Victoria's three syphilis tests and its congenital syphilis figures are added.
- **Aspirin (item 5)**: the title says to start before 16 weeks. The Note compares 81 mg (US), 100 mg (tablets in China) and 150 mg (SOMANZ 2023).
- **Gestational diabetes (item 6)**: the ADIPS 2025 cut-offs and early testing are added.
- **Waters breaking (item 8)**: the title and advice change. The original tells everyone to lie down and call an ambulance. The Australian sources found say to ring the hospital, and keep 000 for a cord that can be felt or a baby who isn't head-first (Note).
- **Epidurals and caesareans (items 9, 10)**: AIHW figures (42% in 2021 and 41% in 2023). Pregnancy, Birth and Baby is more cautious than the Cochrane review about assisted births, and the text says so.
- **Money (item 11)**: rewritten around Medicare and private insurance waiting periods, because there's no employer maternity insurance (Note). Out-of-pocket figures come from CHOICE.
- **Paperwork (items 12, 14, 15)**: the Newborn Child Declaration, Medicare enrolment and birth registration with Births, Deaths and Marriages Victoria replace China's birth certificate, resident insurance and household registration (Notes).
- **Newborn tests (item 13)**: Victoria's 35 conditions. The state policy gives 36 to 72 hours after birth for the heel prick.
- **Flu vaccine (item 18)**: free in pregnancy, so the original's advice on choosing a brand moves to a Note. Whooping cough and RSV vaccines are mentioned.
- **Birth spacing (item 20)**: the RACGP only advises against gaps under 6 months; the Royal Women's Hospital says 18 months after a caesarean. The original's 18 months and WHO's two years are kept.
- ***Listeria* (item 21)**: FSANZ is stricter on leftovers (within a day) and soft cheeses (Note). National case numbers are from 2011 to 2015, the latest in the national guideline.

## Items in chapter 28 where the Australian picture differs most

Translated from commit `c19aac9`. The research is kept as in the original. Victoria is the example state.

- **Eating disorders (item 1)**: Butterfly, Eating Disorders Victoria and the Medicare eating disorder plan are added, with a caution that driven exercise can be a warning sign too.
- **Who can do cosmetic procedures (item 2)**: the title changes. China's clinic licence and lead doctor check become the Ahpra register, prescription rules, the Medical Board's 2023 cosmetic surgery guidelines and the September 2025 guidelines for other practitioners (Note). The guidelines require an accredited facility, but a Board FAQ says that was deferred (announced 29 June 2023). We couldn't confirm the current position, and the text says so.
- **Fillers (item 3)**: advice to call 000 for vision changes or stroke signs is added.
- **Hidden drugs (item 4)**: a TGA alert is added beside China's ban.
- **Steroids (item 5)**: Victorian possession penalties come from a law firm's summary and the 2026-27 penalty unit. The import permit rule is from the TGA.
- **Weight-loss medicine (item 6)**: Australian BMI cut-offs, telehealth rules, the compounding ban and fake Ozempic pens replace China's sale rules (kept as a comparison). Wegovy wasn't on the PBS for weight loss in December 2026; check this again when updating.
- **Sex hormones (item 7)**: the AusPATH 2024 monitoring schedule and Victorian services are added.
- **Aligners (item 9)**: the Australian Dental Association's 2025 policy is added. CHOICE's prices are from 2020.
- **Skin lighteners (item 10)**: the title changes, because no matching registration number was found for ordinary cosmetics (Note). TGA hydroquinone rules and the Minamata Convention are used. No Australian figures for mercury in creams were found.

## Items in chapter 29 where the Australian picture differs most

Translated from commit `c19aac9`. The research is kept as in the original. Victoria is the example state.

- **Crisis lines**: a crisis box is added at the top. China's 12356 and 12355 lines become Lifeline, the Suicide Call Back Service, Beyond Blue, 13YARN and Kids Helpline (Note in item 11).
- **Job loss (item 3)**: unemployment insurance and health insurance contributions become JobSeeker and Medicare (Note).
- **Suicide, accident and homicide bereavement (item 4)**: StandBy, Support After Suicide, Thirrili, the Victims of Crime Helpline and Amber Community are added. The original suggests 12356 or a clinic.
- **Living alone (item 6)**: China's visiting lists become Telecross, the Aged Care Volunteer Visitors Scheme and Personal Alert Victoria (Note). The original compares CPR survival of 16.1% and 3.9% as with and without a bystander. Section 13, item 1 of the original now says those figures can't be compared that way, so they're left out here.
- **Children (item 7)**: Raising Children Network advice is added beside the American Academy of Pediatrics.
- **Grief treatment (items 8, 9)**: Better Access rules from 1 November 2025 (10 sessions, plan from the MyMedicare practice or usual GP). Grief Australia is free for Victorians. Griefline became part of SANE in 2026; check its hours when updating.
- **Separation (item 10)**: the title changes. Medicare doesn't lapse on divorce (Note), so the item covers getting your own card and keeping hospital waiting periods.
- **Deadlines (item 12)**: a list of short time limits that shouldn't be put off is added, taken from chapters 10, 19 and 25. An Australian funeral livestream scam is added.
- **Debt and suicide (item 13)**: the title changes, and help with the debt comes first. For safety, the length of insurers' suicide exclusion periods (China's and Australia's) is deliberately left out, and so is the link to an insurer's page that states it. Don't add them back. WorkSafe's rule on self-inflicted injury replaces China's work injury rule, with a note for bereaved families.
- **Trauma (item 14)**: the ABS 2020-2022 PTSD figure and the Australian PTSD guidelines are added. The guidelines are cited through the Australian Psychological Society's 2021 summary, because we couldn't open the guideline itself.

## Items in chapter 30 where the Australian picture differs most

Translated from commit `c19aac9`. The research is kept as in the original. Victoria is the example state.

- **Bullying (item 3)**: China's formal ruling process becomes the Victorian department's 2 school day response rule, its complaint steps and eSafety (Note).
- **Eyes (items 4, 6, 9, 12)**: QUT and Optometry Australia advice, the approved 0.01% atropine product, the TGA's 2025 advertising permission for lenses, Medicare eye tests and Glasses for Kids are added. Optometrists do the test with drops here, not hospitals.
- **Screens (item 5)**: the title uses Australia's limits (none under 2, 1 hour from 2 to 5, 2 hours from 5 to 17). China's tighter limits, set to protect eyesight, are kept in the text (Note).
- **School health checks (item 7)**: the title changes. China's yearly check has no Australian equivalent, so the item covers the Prep health questionnaire and what parents can check (Note). The scoliosis brochure is cited from a school's copy.
- **Depression (item 8)**: the title changes. The RACGP doesn't recommend screening all teenagers, unlike the US (Note). ABS 2025 suicide figures are preliminary; update them.
- **Sleep, homework and PE (item 10)**: Australian guidelines and Victorian PE minutes. No Australian rule was found on school start times, tutoring hours, ranking students or gaming hours (Note).
- **Time off school (item 11)**: the title changes. China's year off with a guaranteed place becomes a modified timetable, Virtual School Victoria and VCE Interrupted Studies (Note). The handbook used is for 2026.
- **Sealants (item 13)**: the Child Dental Benefits Schedule and Smile Squad are added. The average fee is from 2022.
- **Coming out (item 15)**: Writing Themselves In 4 (2019 survey) and Victoria's ban on change or suppression practices are added.
- **Hitting (item 16)**: physical punishment by parents is still partly lawful in Victoria (Note). Check for law reform when updating.
- **Parenting courses (item 17)**: Triple P Online is named because it's government funded. Parentline Victoria was due to close on 16 October 2025, so its number is left out.
- **Locked programs (item 18)**: the Chinese cases are kept. The WA inquiry into the Esther Foundation is added, worded as allegations made in evidence.
- **Child sexual abuse (item 19)**: Australian Child Maltreatment Study figures, Victorian services and the failure to disclose offence replace China's compulsory reporting system (Note).
- **Riding (item 20)**: the title changes. Victoria has no minimum age for bikes or legal e-bikes, and parents aren't automatically liable (Note). E-bike laws were changing in 2026; check them when updating.
- **Concussion (item 21)**: the Australian Institute of Sport's 14-day and 21-day rules and the Royal Children's Hospital's emergency signs are added.

## Items in chapter 31 where the Australian picture differs most

Translated from commit `c19aac9`. Almost every item rests on a Chinese law or scheme, so the main text was rewritten around the closest Australian path, and the Chinese rules are kept as a short comparison in the Benefit field. Victoria is the example state. Pay, intake dates and entry rules change yearly; recheck them when updating.

- **Entry rules (item 1)**: the twelve paths are Australian ones, not a one-to-one match with China's twelve.
- **Military service (items 2, 3)**: the titles change. China's compulsory registration becomes compulsory enrolment to vote (Note), and its penalties for refusing service become the Defence Force Discipline Act's absence without leave offence (Note). We found no public page on how a full-time member leaves before the minimum period ends.
- **Defence study, leaving and money (items 4 to 6)**: the titles change. ADFA and Defence University Sponsorship replace tuition refunds; DVA support replaces government job placement (Note); 16.4% super, DHOAS and tax-free Reserve pay replace discharge pay, service years and tax cuts (Note). ADF pay is from Determination No. 14 of 2026 (5 November 2026).
- **Public service and teaching (items 7, 8)**: the titles change. Year 12 and apprenticeship programs replace rural service quotas (Note); Victoria's teacher incentives replace the special-post scheme (Note). The Career Starter salary is from the 2026 intake.
- **Frontline jobs (item 9)**: Victoria Police is added beside Fire Rescue Victoria.
- **Later study (item 10)**: Open Universities Australia, TEQSA's register and My eQuals replace self-study exams and CHSI (Note).
- **No employer, and gig work (items 11, 12)**: self-funded super replaces self-paid social insurance (Note). The Fair Work Commission's delivery order (17 August 2026) replaces China's injury pilot. Rates rise each 1 January.
- **Bonded study (item 13)**: the Bonded Medical Program and Commonwealth Teaching Scholarships (Note). Round 4 closes on 15 January 2027; the repayment rules are cited from the round 3 guidelines.
- **Overseas work (items 14, 15)**: the title of item 14 changes, because we found no licensing scheme for companies that send Australians overseas (Note). China's foreign exchange limit is kept as a comparison (Note).
- **Starting out (item 16)**: the title changes. Self-Employment Assistance replaces China's half-interest loan (Note).
- **Graduate programs (item 17)**: the title changes. Degree age limits replace China's "fresh graduate" status (Note).

## Items in chapter 32 where the Australian picture differs most

Translated from commit `c19aac9`. The reader changes: the original is for Chinese students going overseas, this edition is for people in Australia going overseas. US, UK and Canadian rules are kept and updated to December 2026. These rules change often; recheck every item when updating.

- **Recognition of degrees (items 1, 9, 10)**: the titles change. China's CSCSE list, timing and extra-check notices are replaced by registration bodies, universities and employers, assessment services, and each country's own register of schools (Notes). The federal assessment service closes to new applications on 24 December 2026 and Victoria's unit has been closed since June 2025: **recheck item 9 first**. The original's note on Chinese-foreign joint programs is left out.
- **US four-year rule (item 2)**: the title changes. The original had the rule on hold; it was vacated on 16 November 2026. The government could appeal until about 15 January 2027.
- **Work hours and study status (items 3, 4)**: kept. A Note adds that Australians don't need to apply for a visa to study in New Zealand.
- **Address changes (item 5)**: the title adds the ATO overseas travel notification for people with HELP debts.
- **Study warnings (item 6)**: the title changes. Smartraveller replaces China's Ministry of Education warnings, which are kept as a comparison (Note).
- **Health cover (item 7)**: the title changes. OSHC is kept for student visa holders in Australia, and cover for Australians going overseas is added.
- **UK costs (item 8)**: a Note adds OS-HELP and FEE-HELP limits and New Zealand's local fees for Australians. The Graduate visa change on 1 January 2027 is added.
- **OPT (item 11)**: a Note adds the E-3 visa for Australians. The US$70,000 fee was still a proposal at last check.
- **Canada (item 12)**: the 2027 cap is added, and letters issued in 2026 run out on 31 December 2026.

## Items in chapter 33 where the Australian picture differs most

Translated from commit `c19aac9`, with Victoria as the example state. The medical research is kept; almost all the legal and payment items are rewritten.

- **Emergency and hospital care (items 1, 16, 21)**: 000 replaces 120. NSW and Queensland spinal services, the 2026 stroke care standard and the Continence Aids Payment Scheme ($739.40 in 2026–27) are added.
- **Compulsory treatment (item 3)**: the title changes. Victoria's four tests, 28-day limit and Mental Health Tribunal replace China's two grounds for admission.
- **Health ads (item 6)**: Ahpra and TGA rules replace China's Advertising Law.
- **Supports (items 7 to 9)**: the titles change. The NDIS, TAC, WorkCover, My Aged Care and the Victorian Aids and Equipment Program replace the disability certificate and subsidies (Note). **The NDIS and Thriving Kids are changing until 2028: recheck items 7 and 8 first** (1 February 2027 and 1 January 2028).
- **Work (items 10, 20)**: the titles change. Australia has no quota or levy (Note), so the advice is about whether to tell an employer. Complaint paths, the 21-day limit and the October 2024 costs rules replace China's. The Disability Discrimination Act was still under review.
- **Tax and cars (item 11)**: the title changes. There's no income tax cut for disability (Note). The conditions for Victoria's motor vehicle duty exemption couldn't be checked.
- **Access and school (items 12 to 14)**: the Disability Discrimination Act, Victorian travel passes, VCAA exam arrangements and Virtual School Victoria replace the Chinese rules. We didn't find a confirmed fine for refusing a guide dog in Victoria, so none is given.
- **Driving (item 15)**: the title changes. Medical Review and licence conditions replace China's C5 licence.
- **Decision-making (items 18, 19)**: the titles change. VCAT orders replace court findings. There's no automatic guardian and we found no rule making guardians pay for harm the person causes (Note).

## Items in chapter 34 where the Australian picture differs most

Translated from commit `c19aac9`. The trials, reviews and US figures are kept; Chinese label notices are replaced with Australian advice and kept as a comparison.

- **Paracetamol (item 1)**: the limit is 4 g in 24 hours, not China's 2 g. Australian poisoning figures, the February 2025 pack sizes and 13 11 26 are added. The Note also covers andrographis, which can't be used in new listed medicines since 17 September 2026; recheck recalls.
- **Children (items 2, 4)**: the title of item 4 changes, because Australia's age limit for cough and cold medicines is 6, not 2. We couldn't confirm the Australian status of nimesulide and metamizole, so item 2 treats them as medicines brought from overseas (Note). The TGA was consulting in 2026 on a minimum age of 6 for older antihistamines.
- **Pregnancy (item 5)**: the title adds "earlier in pregnancy, ask first". The Australian label wording has cut-offs at 6 months, not 20 weeks; the FDA's 20 weeks is kept as the stricter rule. The TGA's September 2025 statement on paracetamol is added.
- **Reflux tablets (item 6)**: the title changes. The limit is 14 days (pantoprazole leaflet), not 7 days for omeprazole.
- **Diarrhoea (item 8)**: the title changes. Loperamide isn't for children under 12 in Australia; the original says under 5.
- **Old medicines (item 10)**: the title changes. Pharmacies (NatRUM) replace the hazardous waste bin (Note). The federal page showed funding only to 30 June 2026: recheck.
- **Antibiotics and alcohol (item 11)**: the title changes. The Australian leaflet says 24 hours after metronidazole, and Australian Prescriber sees no hazard with cephalosporins. China's 7-day rule is kept and marked as disputed.
- **Driving (item 12)**: the title adds sleep medicines. Victorian law covers impairment by any drug, unlike China's (Note).

## Items in chapter 35 where the Australian picture differs most

Translated from commit `c19aac9`, with Victoria as the example state. The research, US guidance and the Zhengzhou flood investigation are kept.

- **Bushfires (introduction)**: the original has no bushfire item. CFA advice is added as a Note, not as a new item, so the item numbers still match the original.
- **Warnings (introduction, item 2)**: China's orange and red rainstorm warnings become the three levels of the Australian Warning System and Bureau of Meteorology warnings.
- **Floods (items 1 to 3)**: Australian flood death studies, VICSES depths, Royal Life Saving WA and NSW SES advice, the 2011 Lockyer Valley floods and the January 2026 Great Ocean Road flood are added. Advice on leaving a car in fast water differs between sources, and the item says so. We found no official Australian advice on underground car parks (Note). Motor policies vary on flood cover (Note).
- **Heat (item 4)**: Victorian excess deaths, and NSW Health's 39 °C for fans, beside China's 32 °C and WHO's 40 °C.
- **Generators (item 5)**: Energy Safe Victoria allows a carport and the health department doesn't. The stricter advice is used (Note).
- **Flights (item 6)**: CASA's rule on leaving bags behind replaces the original's remark that no Chinese rule was found.
- **Tsunamis (item 7)**: the Australian distances (1 km inland or 10 metres up) are smaller than the US ones, so they're given as the minimum (Note).
- **Nuclear (item 8)**: Smartraveller advice is added. Australia has no nuclear power stations (Note). The Western Australian warship plan is an interim version; recheck its zones when updating.

## Open decisions for later chapters

1. **National or state focus**: notes are national, with one state as an example where rules differ (Victoria throughout; chapters 8 to 13 used New South Wales until 22 December 2026). A state-first edition is possible.
2. **Listing this edition**: the original repository has a page listing translations (`其他语言.md`); this edition could be added there by opening an issue with the author.
