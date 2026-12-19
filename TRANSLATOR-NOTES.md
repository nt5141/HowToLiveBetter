# Translator's notes

How the original Chinese text is adapted for Australian readers. Follow these rules for each new chapter so the chapters stay consistent.

- Original: <https://github.com/eternity4719/HowToLiveBetter>. Chapters 1 to 14 translated from commit `2e42ee1` (9 December 2026); Australian details checked in December 2026.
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
- **Statistics replaced**: Queensland lotteries rules (60% prize pool) replace China's lottery figures; Sydney Water's 2026–27 price replaces Beijing's water price. China's game-spending figures and stock-market studies are kept and labelled as China's.

## Items in chapter 6 where the Australian picture differs most

- **Supplements and nutrient standards (items 3, 10, 21, 30)**: China's dietary reference intakes are replaced by Australia's Nutrient Reference Values (vitamin D adequate intake 5, 10 and 15 micrograms by age, upper level 80 micrograms; calcium 1,000 mg, 1,300 mg for women from 51 and men from 71, upper level 2,500 mg); Medicare's targeted vitamin D testing (since November 2014) is added. China's compulsory "not a medicine" warning on health foods is replaced by the TGA's listed medicines (AUST L), which aren't evaluated for efficacy before sale, with a Note.
- **Blood donation (item 17)**: China's donor fee exemptions and 6-month interval move to a Note; the main text uses Lifeblood's rules (whole blood every 12 weeks, age 18 to 75, ferritin testing) and the fact that blood is free to all patients in Australia.
- **Health checks (item 18)**: China's free blood pressure check from 35 and yearly check-up from 65 are replaced by the Heart Foundation's advice (blood pressure at least every two years from 18) and Medicare's targeted health assessments (45 to 49 at risk, yearly from 75, Aboriginal and Torres Strait Islander people), with the October 2026 review of these assessments.
- **Conversion practices (item 28)**: Australian state and territory bans are added (Queensland 2020 for health services, ACT 2021, Victoria 2022, South Australia and NSW 2025, Tasmania passed November 2026; none in WA and NT), with QLife; China's Mental Health Law and court cases are kept, the Chongqing case in a Note.
- **Workplace lifting (item 29)**: SafeWork NSW's position that "how to lift" training alone isn't effective is added beside the UK HSE guidance.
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
- **Homelessness and ID (items 4, 11, 21)**: China's relief stations become state homelessness lines (Link2home, Queensland Homeless Hotline and others) and Ask Izzy, with a Note that there's no general right to a bed or a ticket home. Australia has no national ID card (Note); Centrelink's alternative identity arrangements are added.
- **Housing, food and super (items 16, 17, 18)**: AIHW waiting list figures replace China's public rental rules; the national minimum wage is added beside China's spending shares (kept and labelled); Payday Super and the residence-based Age Pension replace China's 15-year contribution rule, with a Note on China's contribution-linked residence rights.
- **Records, bankruptcy and debt (items 19, 23)**: Commonwealth and state spent convictions schemes and national bankruptcy (AFSA) replace China's juvenile record sealing and Shenzhen's personal bankruptcy rules; China's "dishonest judgment debtor" list moves to a Note. Lender hardship arrangements, credit report retention periods and debt management firm licensing replace China's credit card instalment rules.

## Items in chapter 8 where the Australian picture differs most

Like chapter 7, almost every item rests on a Chinese law, court interpretation or police procedure, so the main text was rewritten around the Australian equivalent, with New South Wales as the example state for criminal, traffic, family violence and civil procedure rules. The Chinese rules moved to the Benefit field (as a comparison) and the Sources; the Chinese cases (the Wuxi and Zhuhai attacks, Guo Li, Yu Haiming and others) are kept and labelled as China's.

- **Scams (items 2, 3, 4, 8, 9, 22, 45)**: China's police stop-payment power and 96110 warning line become calling your bank, ReportCyber, Scamwatch and IDCARE (Note); National Anti-Scam Centre 2025 figures ($2.18 billion; top five types by loss) replace China's case shares (kept). Free credit reports every 3 months and 30-day corrections replace China's two free reports a year. AFP money mule warnings replace China's account-lending fines. AB loans: co-borrower liability and the Banking Code's substantial benefit checks are added.
- **Police and courts (items 5, 6, 10, 11, 33, 34, 35, 39, 40)**: NSW detention after arrest (6 hours plus up to 6), guilty plea discounts (25%, 10%, 5% under s 25D; 10% to 25% guideline), no limitation period for most serious offences, self-defence (s 418 to 419, excessive self-defence), false accusation (s 314, 7 years) and public mischief (s 547B, 12 months), Evidence Act ss 84 and 138, and Commonwealth bribery (s 141.1, 10 years). China's per-day state compensation for wrongful custody has no equivalent outside the ACT's narrow wrongful conviction right (Note). China's formal case receipt and two-step appeal against refusal to open a case have no equivalent (Note); event numbers, victims' charters and LECC are used instead.
- **Driving (items 1, 7)**: NSW failing to stop after a fatal or serious-injury crash (s 52AB, 10 and 7 years) and NSW drink driving penalty ranges replace China's rules.
- **Threats and mental health (items 13, 14, 15)**: China's 12356 line becomes Lifeline and the Suicide Call Back Service (Note); NSW Mental Health Act ss 22 and 26 (police, and requests by a relative, friend or carer) replace China's family referral rules.
- **Online (items 16, 37)**: s 474.17 (carriage service harassment), defamation serious harm and 1-year limit, eSafety removal schemes, the 2024 doxxing offences and the statutory privacy tort (from 10 June 2025) replace China's online violence rules.
- **Contracts, debts and limitation (items 17 to 21)**: NSW Limitation Act (6 years, personal injury 3/12 years, extinguishment, written acknowledgment), Bankruptcy Act clawback (ss 120, 121) and bankruptcy consequences (3 years and 1 day, permanent NPII listing) replace China's 3-year limitation and enforcement crimes. China's crime of refusing to execute judgments, its dishonest judgment debtor list and high spending restrictions have no equivalent (Notes). China's default "general guarantee" has a Note.
- **Relationships (items 23 to 26, 43, 44)**: family law property settlement (12 months after divorce, 2 years for de facto couples), binding financial agreements, bigamy (Marriage Act s 94, 5 years), dowry abuse; China's bride price rules and fixed pre-marital property rule have no equivalent (Notes). Family violence uses NSW ADVOs, coercive control (from 1 July 2024), 10 days' paid family and domestic violence leave and the Leaving Violence Program. Gambling: the online wagering credit card ban (11 June 2024) and the Kowaliw add-back principle; China's refusal to enforce gambling debts has a Note.
- **Other (items 27 to 32, 38, 41, 46)**: NSW home building contract rules ($5,000 written contract, 10% deposit), ATO director penalties and ASIC resignation (China's "legal representative" role has a Note), commercial-quantity drug importation, NSW dog laws (Australia is rabies-free; bat lyssavirus Note), NSW affirmative consent (s 61HJ), blackmail (s 249K, 10 and 14 years) and ACCCE sextortion advice, the forfeiture rule (Note on consent for life insurance), and state recording laws (participants may record in Victoria, Queensland and the NT; elsewhere generally not without consent, with a Note).

## Items in chapter 9 where the Australian picture differs most

Every item in this chapter rests on a Chinese administrative penalty or crime, so the main text was rewritten around the Australian equivalent, with New South Wales as the example state for criminal, weapons, fire, fishing, wildlife and identity rules. The Chinese rules and cases moved to the Benefit field (as a comparison) and the Sources.

- **Online posts (items 1 to 4)**: China's offences of spreading false disaster reports, insulting heroes and martyrs, the flag and the anthem, and inciting subversion become NSW s 93Q (false information that a person or property is in danger), Commonwealth hoax threat and 000 misuse offences, the February 2025 hate crime laws (Nazi and terrorist symbols up to 5 years with a 12-month minimum; NSW incitement of racial hatred), the "Anzac" word permission rule, and the 2024 violent extremist material offences (ss 474.45B and 474.45C). China's martyr, flag and anthem offences and its subversion-related risks have Notes. Porn sharing becomes child abuse material (ss 474.22, 474.22A) and non-consensual sexual material including deepfakes (s 474.17A).
- **Money (items 5 to 8, 16, 21)**: NSW money laundering (ss 193B, 193C), fraud (s 192E), identity crime (ss 192J to 192L), larceny by finding (s 117), driver licence and liquor ID offences, ACMA prepaid SIM ID checks, an ASIC home loan fraud case, and Insurance Contracts Act s 56. China's ID card law has a Note.
- **Daily life (items 9 to 11, 13, 14, 27, 28)**: Australia has no throwing-from-height offence (Note), so general injury law is used; NSW firearms law treats air guns as firearms and most gel blasters as imitation firearms; CASA drone rules; ACT private gambling as the state example and the Interactive Gambling Act; NSW wildlife and orchid licensing; NSW recreational fishing fee and banned methods; NSW total fire ban and lit cigarette penalties. China's 12119 forest fire line becomes 000 (Note).
- **Conflict and police (items 15, 17, 19, 26)**: ACCC/ASIC debt collection limits, NSW assault and assaulting police maximums, assault causing death, the Victims Support Scheme, NSW prohibited weapons (batons, tasers, pepper spray) and knife custody (up to 4 years from 9 December 2024, self-defence not a reasonable excuse).
- **Sex, children and the body (items 12, 18, 20, 22, 23)**: NSW voyeurism (ss 91K, 91M), age of consent 16 (17 in SA and Tasmania) and s 66C with the CTM mistake-of-age defence, NSW adoption (consent from 30 days, no private placements; Note that Australia has no safe haven law), Commonwealth organ trafficking, state sex work laws (decriminalised in NSW, Victoria and the NT; Note) and the NSW STI precautions duty.
- **Copyright and exams (items 24, 25, 29)**: Copyright Act s 132AC and narrow fair dealing (Note on fan fiction, passing off and ACL s 18), and the TEQSA commercial cheating services offence (Note).

## Items in chapter 10 where the Australian picture differs most

The research items (1, 3 to 6, 8, 17, 20) are kept as in the original. The legal and administrative items rest on China's Civil Code, Marriage Registration Regulations and Supreme People's Court interpretations, so the main text was rewritten around the Marriage Act 1961, the Family Law Act 1975 and the child support scheme, with New South Wales as the example state for stalking, inheritance, guardianship and registry fees. The Chinese rules moved to the Benefit field (as a comparison) and the Sources.

- **Statistics (items 7, 9)**: ABS Marriages and Divorces 2025 (118,804 marriages, crude rate 5.3; 49,158 divorces, crude rate 2.2; median 13.4 years to divorce) and the ABS 2024 Time Use Survey replace China's 2024 civil affairs bulletin and time use surveys (kept and labelled). The divorce-to-marriage ratio becomes about 41% in Australia.
- **Stalking (item 2)**: NSW stalking or intimidation (s 13, 5 years) and AVO breach penalties replace China's 2026 administrative pestering offence and police no-contact orders.
- **Getting married and health checks (items 13, 14, 21)**: the one-month Notice of Intended Marriage, authorised celebrant, two adult witnesses and NSW registry fees replace China's same-day free registration (Note). Australia has no premarital check and no duty to disclose illness; Medicare reproductive carrier testing (from 1 November 2023) is added and annulment grounds are listed (Note). An unregistered wedding becomes a de facto relationship with most rights, rather than China's mere cohabitation (Note).
- **Property and debt (items 10, 11, 12, 22)**: the Family Law Act steps from 10 June 2025, binding financial agreements, the presumption that parents' money is a gift, liability only for debts you sign, Kowaliw add-back, s 106B and Stanford v Stanford replace China's default joint and personal property rules, its parental home funding rule (Note), its joint debt rules and its 2025 rules on streamer tipping and gifts to affair partners (Note).
- **Divorce and children (items 15, 23)**: no-fault divorce after 12 months' separation, the 2-year counselling certificate, court fees from 1 July 2026, family dispute resolution, the 6 May 2024 parenting changes and the Services Australia child support formula replace China's 30-day cooling-off period (Note), fault grounds and its 20% to 30% child support guideline (Note).
- **Same-sex couples and orientation (items 18, 19)**: Australia allows same-sex marriage and recognises de facto partners, so item 18 becomes "marry or register, and make wills, enduring guardianship and a power of attorney" (NSW intestacy and Person Responsible), with a Note on China's lack of recognition. Item 19 uses annulment grounds and no-fault divorce; China's "serious fault" damages have a Note.
- **Couple therapy (item 20)**: Relationships Australia SA fees and the Family Relationship Advice Line replace China's Mental Health Law rule on where therapy may be given (Note).

## Items in chapter 11 where the Australian picture differs most

Every item in this chapter rests on a Chinese criminal, administrative or civil rule, so the main text was rewritten around the Australian equivalent: the computer offences in Part 10.7 of the Commonwealth Criminal Code, the Copyright Act 1968, the Privacy Act 1988, the Corporations Act 2001 and the Interactive Gambling Act 2001, with New South Wales as the example state for computer offences, police powers and ticket resale. The Chinese rules and cases moved to the Benefit field (as a comparison) and the Sources. Penalty units are converted at the Commonwealth rate of $364 (from 1 July 2026).

- **Police and unlocking devices (item 1)**: China's 37-day path to arrest approval becomes NSW detention after arrest (6 hours plus up to 6) and the Crimes Act 1914 s 3LA order to give access to devices (5 years or 300 penalty units; 10 years or 600 for serious offences).
- **Computer offences (items 3, 4, 6, 8, 9, 10, 21)**: Criminal Code ss 477.2 (10 years), 477.3 (10 years, used for DDoS), 478.1 (2 years), 478.3 and 478.4 (3 years), and NSW Crimes Act ss 308C, 308D, 308E, 308H replace China's art. 285 to 287 and their numeric thresholds (kept as China's). None has a good-faith or reported-afterwards defence; Copyright Act security testing exceptions need the owner's permission. ASD's vulnerability reporting replaces China's four official platforms.
- **Cheats, cracks and bots (items 2, 3, 20)**: Copyright Act anti-circumvention rules (s 116AN civil; s 132APC 60 penalty units; s 132APE 5 years or 550 penalty units) replace China's technical measures offence; NSW and SA ticket bot bans (NSW $22,000 individual, $110,000 corporation) and NSW fraud replace China's ticket bot cases.
- **Scraping and privacy (items 4, 15, 16)**: OAIC's Clearview AI determination (3 November 2021) and 2023 scraping statement, the $3 million small business exemption, the s 13G civil penalties ($50 million, 3x benefit or 30% of turnover), the Children's Online Privacy Code (registered 10 December 2026, applies from 10 December 2027, parental consent under 15), the Notifiable Data Breaches scheme and ransomware payment reporting (72 hours, turnover over $3 million) replace China's personal information crime thresholds, PIPL and ICP/MLPS rules (Note).
- **Gambling and payments (item 5)**: the ACMA online poker case ($24.24 million, including $240,000 against an aider) and AUSTRAC unregistered remittance penalties (7 years) replace China's gambling den and "helping" offences.
- **Leaving a job (items 6, 7, 12, 13)**: Corporations Act s 184(3) (15 years) for dishonest use of information, Copyright Act s 35(6), UWA v Gray for inventions, the reasonableness test and NSW Restraints of Trade Act, and the 2026 non-competes Bill (exposure draft, threshold $190,100 for 2026–27, not law when checked) replace China's trade secret, work-for-hire and non-compete rules; China's paid non-compete compensation has no equivalent (Note).
- **No Australian equivalent (items 8, 10, 11, 16, 17, 18, 19)**: China's lifetime network security job ban, vulnerability publishing rules, VPN ban, ICP filing and log retention, generative AI filing (Australia's December 2025 National AI Plan relies on existing laws), unfair competition claims against ad blockers, and the AI relay station case are kept with Notes.

## Items in chapter 12 where the Australian picture differs most

Almost every item rests on a Chinese law (the Civil Code, the 2023 Company Law, the Food Safety Law, the tax collection laws, the Labour Contract Law and the Criminal Law), so the main text was rewritten around the Corporations Act, the Australian Consumer Law, the Franchising Code, the Banking Code of Practice, the Food Standards Code, ATO tax and super rules, the Fair Work Act, the Trade Marks Act and the Copyright Act, with New South Wales as the example state for food businesses, partnerships, retail leases, planning approval, workers compensation and good Samaritans. The Chinese rules and cases moved to the Benefit field (as a comparison) and the Sources. ASIC fees are the 1 July 2026 figures.

- **Liability and structure (items 1 to 4)**: sole trader and partner liability, member liability limited to the agreed share price, insolvent trading (s 588G), ATO director penalty notices and ASIC disqualification (s 206F) replace China's household business, subscribed capital and veil-piercing rules. China's family-property liability for household businesses and its one-shareholder burden of proof have Notes. Guarantees use the Banking Code (capped liability, documents, third-day wait, thinner protection for director guarantors) in place of China's general versus joint guarantee split.
- **Franchises and registration (items 5, 6, 7)**: the Franchising Code (disclosure 14 days ahead, Franchise Disclosure Register, 14-day cooling-off) replaces China's MOFCOM filing; China's two-stores-for-a-year rule has a Note. ABN, business name ($47 / $108), company ($636), GST at $75,000 and ABLIS replace China's free same-day registration.
- **Food (items 8 to 11)**: NSW council notification versus Food Authority licences, Standard 3.2.2A, PEAL allergen labelling, Standard 1.2.7 (no therapeutic claims) and ACL penalties, and NSW Food Act ss 13 to 16 (knowing offences up to 2 years; figures from the Act as passed, flagged in the Notes) replace China's permit tiers, GB 7718 and Criminal Law arts 143 and 144. China's tenfold compensation has a Note.
- **Tax and annual review (items 12, 13, 14, 25)**: nil BAS, failure to lodge penalties ($364 per 28 days, up to 5 units), director penalty notices, the GST threshold, Criminal Code s 134.2, ATO scam guidance (1800 008 540) and s 148.1, the ASIC annual review, late fees and lookalike renewal notices replace China's zero returns, abnormal taxpayer status, VAT threshold, 12366 and annual reports. Australia has no annual report for sole traders or public abnormal list (Note).
- **Contracts and staff (items 15, 16, 17)**: the 10% deposit convention (Workers Trust), unfair contract terms for small business and PPSR retention of title replace China's double-return earnest money (Note). The Fair Work Information Statement, pay slips, Payday Super and the new SG charge (from 1 July 2026), NSW workers compensation and pay deduction rules replace China's double wages for unsigned contracts (Note) and social insurance registration.
- **Products and IP (items 18 to 21)**: ACL s 36 (wrongly accepting payment) is added to the pre-sales research item; mandatory safety standards replace China's CCC; Trade Marks Act offences (5 years/550 PU indictable, 12 months/60 PU summary, corporate liability) and Copyright Act s 132AC replace China's counterfeit and copyright crime thresholds. Australia has no "named my supplier" defence to trade mark damages (Note).
- **Work, exit, fundraising and premises (items 22, 23, 24, 26, 27, 28)**: WHS worker duties and NSW Civil Liability Act s 57; voluntary deregistration ($52), small business restructuring (debts up to $1 million), safe harbour and national personal bankruptcy; Scamwatch task scams and ACCC fake review rules beside China's e-commerce scam cases; Chapter 6D small scale personal offers (fewer than 20 people, $2 million, no advertising) and crowd-sourced funding replace China's illegal fundraising crime (Note); NSW planning (complying development or DA, AS 4674) and the Retail Leases Act disclosure statement replace China's unanimous owner consent and cooking fume ban (Note); and NSW Partnership Act defaults (equal shares regardless of capital, no salary) replace China's contribution-based defaults.

## Items in chapter 13 where the Australian picture differs most

Most items are first aid, so the research and international guidelines are kept as in the original, and China's 120 and 110 are replaced by 000 throughout. Where Australian first aid advice (ANZCOR, as published by healthdirect, state health departments and poisons centres) differs from the original, the main text follows the Australian advice and the Notes explain the difference. New South Wales is the example state for criminal law, victims support and sexual assault services.

- **Different first aid (items 7, 26, 29, 34, 43, 44)**: choking in adults and children over 1 is up to 5 back blows then up to 5 chest thrusts, with abdominal thrusts advised against (the original teaches back blows plus abdominal thrusts); snakebite uses a pressure immobilisation bandage for all Australian snakes (the original says "don't tie it tight"); ticks are frozen with an ether spray, not pulled with tweezers ("freeze it, don't squeeze it"); infant chest compressions and thrusts use 2 fingers, as healthdirect teaches, with the 2025 US change to the heel of the hand explained; the chest pain headline uses the Heart Foundation's 10 minutes rather than NICE's 15.
- **Rescuers and the law (items 1, 2, 16, 39)**: China's Civil Code art. 184 is replaced by good Samaritan laws (NSW Civil Liability Act s 57), with Queensland's lack of protection for lay bystanders; the NT's s 155 duty to rescue (7 years) is added. China's national "acting bravely" benefits become the NSW Victims Support Scheme (people injured stopping a crime, rescuing a victim or arresting an offender), Medicare and workers' compensation, with a Note on the Australian Bravery Decorations.
- **Crime (items 36, 37)**: NSW robbery (ss 94, 95, 97: 14, 20 and 25 years), self-defence (ss 418, 420), affray (s 93C, 10 years) and concealing a serious indictable offence (s 316, 2 years and up) replace China's robbery, group fight and witness rules (kept as China's).
- **Services and numbers**: Poisons Information Centre 13 11 26 (item 20, giving no milk or water unless told, following the Red Cross); NSW PEP hotline 1800 737 669 and NSW Health PEP costs (item 38); NSW Health Sexual Assault Services and over-the-counter emergency contraception (72 and 120 hours) (item 42); adrenaline autoinjectors on the PBS by authority or over the counter (item 15); Ausgrid's 8-metre rule for fallen powerlines (item 18); WA Police and AMSA outback advice (3 litres per person per day, stay with the vehicle, registered PLB) (item 27).
- **Statistics added**: Royal Life Saving's 357 drowning deaths in 2024–25 (item 25); the Australian Snakebite Project (median 87 envenomings and 2 deaths a year) (item 29); ACCC's five children a week to emergency with button battery injuries and the small magnet ban (item 45); the 1989 Newcastle earthquake (item 30). China's carbon monoxide, snakebite, tick disease and GI bleeding figures are kept and labelled as China's.
- **Smoke alarms (item 24)**: NSW alarms on every level and Queensland's interconnected photoelectric alarms by 1 January 2027.
- **No Australian equivalent (items 13, 31, 33, 39)**: rabies in dogs and cats (Australia has only bat lyssavirus; NSW Health bat bite advice is added), bears (dingo advice from K'gari and cassowaries are added), high altitude (Kosciuszko is 2,228 m) and China's bravery benefits are kept with Notes.

## Items in chapter 14 where the Australian picture differs most

From chapter 14 on, Victoria replaces New South Wales as the example state where state law matters. The research (Google's login challenge study, the AI relay measurement study) and the overseas government guidance (CISA, FCC, UK NCSC, US FTC) are kept as in the original.

- **Passwords and MFA (items 1, 2)**: the Australian Cyber Security Centre's advice (turn on MFA first; passphrases of 4 or more random words, at least 15 characters, unique per account) is added beside CISA's.
- **Phones and SIMs (items 3, 4, 12)**: ACMA's Customer Identity Authentication Determination 2022 (MFA before SIM swaps and other high-risk transactions, from 30 June 2022), Optus and Vodafone default SIM PIN 0000, AMTA's IMEI blocking across all Australian networks and provider numbers, Victoria Police online reporting and 131 444, and ACMA's 6-month number recycling period replace China's carrier numbers, the MIIT case (kept as China's) and the 90-day freeze.
- **Card fraud (item 5)**: the ePayments Code (no liability after reporting or where you clearly didn't contribute; the bank must prove contribution; $150 cap; 21 and 45 day investigation limits), the June 2026 HSBC penalty and the Scams Prevention Framework (mostly from 31 March 2027) replace the Supreme People's Court's bank card rules (kept as a comparison, with a Note on credit card repayment and credit records).
- **Privacy rights (items 7, 8)**: APP 3.2 (reasonably necessary), APP 3.3, the OAIC's guidance on bundled and withdrawn consent, APP 11.2, 12 and 13, the 30-day response expectation and OAIC complaints replace China's Personal Information Protection Law (kept as a comparison). Notes explain that Australia has no rule that an app must serve you if you refuse non-essential data, a small business exemption, no general right to deletion, and no right to sue directly under the APPs (only the statutory privacy tort since 10 June 2025).
- **Facial recognition (item 9)**: biometric information as sensitive information, the Bunnings determination (29 October 2024) and Administrative Review Tribunal decision (4 February 2026), the Kmart determination (September 2025), OAIC retail guidance (July 2026) and Victoria's ban on surveillance devices in workplace toilets, washrooms, change rooms and lactation rooms replace China's 2025 facial recognition measures (kept as a comparison, with a Note).
- **No Australian equivalent (items 10, 11)**: the AI relay warning from China's Ministry of State Security is kept with a Note. China's "one ID check" for phone cards and linked accounts and UnionPay's card check have no equivalent; the main text uses free credit reports, free credit bans (21 days, extendable without limit), IDCARE and the Commonwealth victims' certificate.

## Open decisions for later chapters

1. **National or state focus**: notes are national, with one state as an example where rules differ (New South Wales for chapters 8 to 13, Victoria from chapter 14). A state-first edition is possible.
2. **Listing this edition**: the original repository has a page listing translations (`其他语言.md`); this edition could be added there by opening an issue with the author.
