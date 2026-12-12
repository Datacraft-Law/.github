# Datacraft Law

**Africa's legal resources, in git.** Legislation and case law for 53 African countries, one repository per country, with the history of each law kept as commits.

> **Most repositories here are forks.** This organization gathers African legal material that other people and projects publish on GitHub, from [Lexifina](https://github.com/lexifina), [LawCodex](https://github.com/LawCodex) and individual contributors. Each fork page links back to its upstream repository, and the credit and the licensing terms stay with the original authors. Forks are copies as of when they were made, so check the upstream repository for newer work.

## What this is

Datacraft Law collects African legal material in a form that people and software can both work with. Each country gets a legislation repository (`<country>-law`) and, where the source publishes decisions, a case law repository (`<country>-law-caselaw`).

- **Legislation:** 53 repositories. In a dated history, each commit is one law taking effect, so `git log` shows how a provision changed and which law changed it. Where a publisher only keeps today's text, the repository says so in its `manifest.json`.
- **Case law:** 49 repositories. Each commit is one court decision, dated on the day it was decided.
- **Global index:** [`global-law`](https://github.com/Datacraft-Law/global-law) ties the country repositories together by jurisdiction and ships the command line tools and an MCP server for querying them.

Most repositories in this organization are forks of work published elsewhere on GitHub. The country legislation and case law repositories are forks of the open corpora built by [Lexifina](https://github.com/lexifina). Others come from [LawCodex](https://github.com/LawCodex) and from individual authors, as listed under [Other sources](#other-sources). The upstream work and tooling belong to their authors. This organization gathers the African material in one place and adds African legal projects of our own over time.

## Who it is for

- Lawyers and researchers who need the text of a law as it stood on a given date.
- Developers building legal search, retrieval-augmented generation or compliance tools for African markets.
- Civil society, journalists and students who want primary sources without a paywall.

## Quick start

Each corpus is an ordinary git repository, so any git client works:

```sh
git clone https://github.com/Datacraft-Law/kenya-law
git -C kenya-law log --oneline | head
```

For date-aware queries across countries, use the tools in `global-law`:

```sh
git clone --depth 1 https://github.com/Datacraft-Law/global-law && cd global-law
python3 tools/countries.py add kenya
```

`tools/law.py` then answers questions such as which law wrote a line, or what a provision said on a given date. [FEATURES.md](https://github.com/Datacraft-Law/global-law/blob/main/FEATURES.md) lists every command.

`global-law` references its country repositories as submodules. Those submodules still point at the upstream `lexifina` repositories, not at the copies here. To read from the copies in this organization, clone them directly as shown above.

## North Africa

| Country | Legislation | Case law |
| --- | --- | --- |
| Algeria | [`algeria-law`](https://github.com/Datacraft-Law/algeria-law) | [`algeria-law-caselaw`](https://github.com/Datacraft-Law/algeria-law-caselaw) |
| Egypt | [`egypt-law`](https://github.com/Datacraft-Law/egypt-law) | not yet available |
| Libya | [`libya-law`](https://github.com/Datacraft-Law/libya-law) | [`libya-law-caselaw`](https://github.com/Datacraft-Law/libya-law-caselaw) |
| Morocco | [`morocco-law`](https://github.com/Datacraft-Law/morocco-law) | [`morocco-law-caselaw`](https://github.com/Datacraft-Law/morocco-law-caselaw) |
| Sudan | [`sudan-law`](https://github.com/Datacraft-Law/sudan-law) | [`sudan-law-caselaw`](https://github.com/Datacraft-Law/sudan-law-caselaw) |
| Tunisia | [`tunisia-law`](https://github.com/Datacraft-Law/tunisia-law) | [`tunisia-law-caselaw`](https://github.com/Datacraft-Law/tunisia-law-caselaw) |

## West Africa

| Country | Legislation | Case law |
| --- | --- | --- |
| Benin | [`benin-law`](https://github.com/Datacraft-Law/benin-law) | [`benin-law-caselaw`](https://github.com/Datacraft-Law/benin-law-caselaw) |
| Burkina Faso | [`burkina-faso-law`](https://github.com/Datacraft-Law/burkina-faso-law) | [`burkina-faso-law-caselaw`](https://github.com/Datacraft-Law/burkina-faso-law-caselaw) |
| Cabo Verde | [`cabo-verde-law`](https://github.com/Datacraft-Law/cabo-verde-law) | [`cabo-verde-law-caselaw`](https://github.com/Datacraft-Law/cabo-verde-law-caselaw) |
| The Gambia | [`gambia-law`](https://github.com/Datacraft-Law/gambia-law) | [`gambia-law-caselaw`](https://github.com/Datacraft-Law/gambia-law-caselaw) |
| Ghana | [`ghana-law`](https://github.com/Datacraft-Law/ghana-law) | [`ghana-law-caselaw`](https://github.com/Datacraft-Law/ghana-law-caselaw) |
| Guinea | [`guinea-law`](https://github.com/Datacraft-Law/guinea-law) | [`guinea-law-caselaw`](https://github.com/Datacraft-Law/guinea-law-caselaw) |
| Guinea Bissau | [`guinea-bissau-law`](https://github.com/Datacraft-Law/guinea-bissau-law) | [`guinea-bissau-law-caselaw`](https://github.com/Datacraft-Law/guinea-bissau-law-caselaw) |
| Liberia | [`liberia-law`](https://github.com/Datacraft-Law/liberia-law) | [`liberia-law-caselaw`](https://github.com/Datacraft-Law/liberia-law-caselaw) |
| Mali | [`mali-law`](https://github.com/Datacraft-Law/mali-law) | [`mali-law-caselaw`](https://github.com/Datacraft-Law/mali-law-caselaw) |
| Mauritania | [`mauritania-law`](https://github.com/Datacraft-Law/mauritania-law) | [`mauritania-law-caselaw`](https://github.com/Datacraft-Law/mauritania-law-caselaw) |
| Niger | [`niger-law`](https://github.com/Datacraft-Law/niger-law) | [`niger-law-caselaw`](https://github.com/Datacraft-Law/niger-law-caselaw) |
| Nigeria | [`nigeria-law`](https://github.com/Datacraft-Law/nigeria-law) | [`nigeria-law-caselaw`](https://github.com/Datacraft-Law/nigeria-law-caselaw) |
| Senegal | [`senegal-law`](https://github.com/Datacraft-Law/senegal-law) | [`senegal-caselaw`](https://github.com/Datacraft-Law/senegal-caselaw) |
| Sierra Leone | [`sierra-leone-law`](https://github.com/Datacraft-Law/sierra-leone-law) | [`sierra-leone-law-caselaw`](https://github.com/Datacraft-Law/sierra-leone-law-caselaw) |
| Togo | [`togo-law`](https://github.com/Datacraft-Law/togo-law) | [`togo-law-caselaw`](https://github.com/Datacraft-Law/togo-law-caselaw) |

## East Africa

| Country | Legislation | Case law |
| --- | --- | --- |
| Burundi | [`burundi-law`](https://github.com/Datacraft-Law/burundi-law) | [`burundi-law-caselaw`](https://github.com/Datacraft-Law/burundi-law-caselaw) |
| Comoros | [`comoros-law`](https://github.com/Datacraft-Law/comoros-law) | [`comoros-law-caselaw`](https://github.com/Datacraft-Law/comoros-law-caselaw) |
| Djibouti | [`djibouti-law`](https://github.com/Datacraft-Law/djibouti-law) | [`djibouti-law-caselaw`](https://github.com/Datacraft-Law/djibouti-law-caselaw) |
| Eritrea | [`eritrea-law`](https://github.com/Datacraft-Law/eritrea-law) | not yet available |
| Ethiopia | [`ethiopia-law`](https://github.com/Datacraft-Law/ethiopia-law) | [`ethiopia-law-caselaw`](https://github.com/Datacraft-Law/ethiopia-law-caselaw) |
| Kenya | [`kenya-law`](https://github.com/Datacraft-Law/kenya-law) | [`kenya-law-caselaw`](https://github.com/Datacraft-Law/kenya-law-caselaw) |
| Madagascar | [`madagascar-law`](https://github.com/Datacraft-Law/madagascar-law) | [`madagascar-law-caselaw`](https://github.com/Datacraft-Law/madagascar-law-caselaw) |
| Malawi | [`malawi-law`](https://github.com/Datacraft-Law/malawi-law) | [`malawi-law-caselaw`](https://github.com/Datacraft-Law/malawi-law-caselaw) |
| Mauritius | [`mauritius-law`](https://github.com/Datacraft-Law/mauritius-law) | [`mauritius-law-caselaw`](https://github.com/Datacraft-Law/mauritius-law-caselaw) |
| Mozambique | [`mozambique-law`](https://github.com/Datacraft-Law/mozambique-law) | [`mozambique-law-caselaw`](https://github.com/Datacraft-Law/mozambique-law-caselaw) |
| Rwanda | [`rwanda-law`](https://github.com/Datacraft-Law/rwanda-law) | [`rwanda-law-caselaw`](https://github.com/Datacraft-Law/rwanda-law-caselaw) |
| Seychelles | [`seychelles-law`](https://github.com/Datacraft-Law/seychelles-law) | [`seychelles-law-caselaw`](https://github.com/Datacraft-Law/seychelles-law-caselaw) |
| Somalia | [`somalia-law`](https://github.com/Datacraft-Law/somalia-law) | not yet available |
| South Sudan | [`south-sudan-law`](https://github.com/Datacraft-Law/south-sudan-law) | not yet available |
| Tanzania | [`tanzania-law`](https://github.com/Datacraft-Law/tanzania-law) | [`tanzania-law-caselaw`](https://github.com/Datacraft-Law/tanzania-law-caselaw) |
| Uganda | [`uganda-law`](https://github.com/Datacraft-Law/uganda-law) | [`uganda-law-caselaw`](https://github.com/Datacraft-Law/uganda-law-caselaw) |
| Zambia | [`zambia-law`](https://github.com/Datacraft-Law/zambia-law) | [`zambia-law-caselaw`](https://github.com/Datacraft-Law/zambia-law-caselaw) |
| Zimbabwe | [`zimbabwe-law`](https://github.com/Datacraft-Law/zimbabwe-law) | [`zimbabwe-law-caselaw`](https://github.com/Datacraft-Law/zimbabwe-law-caselaw) |

## Central Africa

| Country | Legislation | Case law |
| --- | --- | --- |
| Angola | [`angola-law`](https://github.com/Datacraft-Law/angola-law) | [`angola-law-caselaw`](https://github.com/Datacraft-Law/angola-law-caselaw) |
| Cameroon | [`cameroon-law`](https://github.com/Datacraft-Law/cameroon-law) | [`cameroon-law-caselaw`](https://github.com/Datacraft-Law/cameroon-law-caselaw) |
| Central African Republic | [`central-african-republic-law`](https://github.com/Datacraft-Law/central-african-republic-law) | [`central-african-republic-law-caselaw`](https://github.com/Datacraft-Law/central-african-republic-law-caselaw) |
| Chad | [`chad-law`](https://github.com/Datacraft-Law/chad-law) | [`chad-law-caselaw`](https://github.com/Datacraft-Law/chad-law-caselaw) |
| Republic of the Congo | [`republic-of-congo-law`](https://github.com/Datacraft-Law/republic-of-congo-law) | [`republic-of-congo-law-caselaw`](https://github.com/Datacraft-Law/republic-of-congo-law-caselaw) |
| DR Congo | [`dr-congo-law`](https://github.com/Datacraft-Law/dr-congo-law) | [`dr-congo-law-caselaw`](https://github.com/Datacraft-Law/dr-congo-law-caselaw) |
| Equatorial Guinea | [`equatorial-guinea-law`](https://github.com/Datacraft-Law/equatorial-guinea-law) | [`equatorial-guinea-law-caselaw`](https://github.com/Datacraft-Law/equatorial-guinea-law-caselaw) |
| Gabon | [`gabon-law`](https://github.com/Datacraft-Law/gabon-law) | [`gabon-law-caselaw`](https://github.com/Datacraft-Law/gabon-law-caselaw) |
| São Tomé and Príncipe | [`sao-tome-and-principe-law`](https://github.com/Datacraft-Law/sao-tome-and-principe-law) | [`sao-tome-and-principe-law-caselaw`](https://github.com/Datacraft-Law/sao-tome-and-principe-law-caselaw) |

## Southern Africa

| Country | Legislation | Case law |
| --- | --- | --- |
| Botswana | [`botswana-law`](https://github.com/Datacraft-Law/botswana-law) | [`botswana-law-caselaw`](https://github.com/Datacraft-Law/botswana-law-caselaw) |
| Eswatini | [`eswatini-law`](https://github.com/Datacraft-Law/eswatini-law) | [`eswatini-law-caselaw`](https://github.com/Datacraft-Law/eswatini-law-caselaw) |
| Lesotho | [`lesotho-law`](https://github.com/Datacraft-Law/lesotho-law) | [`lesotho-law-caselaw`](https://github.com/Datacraft-Law/lesotho-law-caselaw) |
| Namibia | [`namibia-law`](https://github.com/Datacraft-Law/namibia-law) | [`namibia-law-caselaw`](https://github.com/Datacraft-Law/namibia-law-caselaw) |
| South Africa | [`south-africa-law`](https://github.com/Datacraft-Law/south-africa-law) | [`south-africa-law-caselaw`](https://github.com/Datacraft-Law/south-africa-law-caselaw) |

## Other projects

| Repository | What it is |
| --- | --- |
| [`nigerian-laws`](https://github.com/Datacraft-Law/nigerian-laws) | A compilation of the laws, enactments and subsidiary legislation of Nigeria. |
| [`kenya_gazette`](https://github.com/Datacraft-Law/kenya_gazette) | Extraction of public land details from the Kenya Gazette. |
| [`courtlistener`](https://github.com/Datacraft-Law/courtlistener) | A fork of CourtListener, a research system for US case law. A reference for building court decision search. |
| [`legalcase`](https://github.com/Datacraft-Law/legalcase) | A fork of a discontinued legal case management project. |
| [`legalmd`](https://github.com/Datacraft-Law/legalmd) | A JavaScript port of Legal Markdown, for writing contracts and legal documents in plain text. |
| [`blacks-law-dictionary`](https://github.com/Datacraft-Law/blacks-law-dictionary) | Not a fork. The public domain 1891 and 1910 editions of *Black's Law Dictionary*: OCR text from several scans, page-image PDFs, and entries as JSON and Markdown. Later editions are still under copyright and are not included. |
| [`world-constitutions-markdown`](https://github.com/Datacraft-Law/world-constitutions-markdown) | A fork of a 2013 collection of national constitutions in Markdown. It has no license, so check the upstream before reuse. |

## Other sources

Beyond the Lexifina corpora, this organization forks African legal text from other GitHub authors. Upstream credit and licensing stay with them.

**[LawCodex](https://github.com/LawCodex) legislation, 54 countries.** One repository per country, named `lawcodex-<code>` here, holding legislation as Markdown with one file per act. The texts mostly come from official government sites and are often as enacted, not consolidated, so an act may not reflect later amendments. LawCodex declares no license on these repositories. It also covers Côte d'Ivoire, which the Lexifina set does not.

[Algeria](https://github.com/Datacraft-Law/lawcodex-dz) · [Angola](https://github.com/Datacraft-Law/lawcodex-ao) · [Benin](https://github.com/Datacraft-Law/lawcodex-bj) · [Botswana](https://github.com/Datacraft-Law/lawcodex-bw) · [Burkina Faso](https://github.com/Datacraft-Law/lawcodex-bf) · [Burundi](https://github.com/Datacraft-Law/lawcodex-bi) · [Cabo Verde](https://github.com/Datacraft-Law/lawcodex-cv) · [Cameroon](https://github.com/Datacraft-Law/lawcodex-cm) · [Central African Republic](https://github.com/Datacraft-Law/lawcodex-cf) · [Chad](https://github.com/Datacraft-Law/lawcodex-td) · [Comoros](https://github.com/Datacraft-Law/lawcodex-km) · [Republic of the Congo](https://github.com/Datacraft-Law/lawcodex-cg) · [DR Congo](https://github.com/Datacraft-Law/lawcodex-cd) · [Côte d'Ivoire](https://github.com/Datacraft-Law/lawcodex-ci) · [Djibouti](https://github.com/Datacraft-Law/lawcodex-dj) · [Egypt](https://github.com/Datacraft-Law/lawcodex-eg) · [Equatorial Guinea](https://github.com/Datacraft-Law/lawcodex-gq) · [Eritrea](https://github.com/Datacraft-Law/lawcodex-er) · [Eswatini](https://github.com/Datacraft-Law/lawcodex-sz) · [Ethiopia](https://github.com/Datacraft-Law/lawcodex-et) · [Gabon](https://github.com/Datacraft-Law/lawcodex-ga) · [The Gambia](https://github.com/Datacraft-Law/lawcodex-gm) · [Ghana](https://github.com/Datacraft-Law/lawcodex-gh) · [Guinea](https://github.com/Datacraft-Law/lawcodex-gn) · [Guinea-Bissau](https://github.com/Datacraft-Law/lawcodex-gw) · [Kenya](https://github.com/Datacraft-Law/lawcodex-ke) · [Lesotho](https://github.com/Datacraft-Law/lawcodex-ls) · [Liberia](https://github.com/Datacraft-Law/lawcodex-lr) · [Libya](https://github.com/Datacraft-Law/lawcodex-ly) · [Madagascar](https://github.com/Datacraft-Law/lawcodex-mg) · [Malawi](https://github.com/Datacraft-Law/lawcodex-mw) · [Mali](https://github.com/Datacraft-Law/lawcodex-ml) · [Mauritania](https://github.com/Datacraft-Law/lawcodex-mr) · [Mauritius](https://github.com/Datacraft-Law/lawcodex-mu) · [Morocco](https://github.com/Datacraft-Law/lawcodex-ma) · [Mozambique](https://github.com/Datacraft-Law/lawcodex-mz) · [Namibia](https://github.com/Datacraft-Law/lawcodex-na) · [Niger](https://github.com/Datacraft-Law/lawcodex-ne) · [Nigeria](https://github.com/Datacraft-Law/lawcodex-ng) · [Rwanda](https://github.com/Datacraft-Law/lawcodex-rw) · [São Tomé and Príncipe](https://github.com/Datacraft-Law/lawcodex-st) · [Senegal](https://github.com/Datacraft-Law/lawcodex-sn) · [Seychelles](https://github.com/Datacraft-Law/lawcodex-sc) · [Sierra Leone](https://github.com/Datacraft-Law/lawcodex-sl) · [Somalia](https://github.com/Datacraft-Law/lawcodex-so) · [South Africa](https://github.com/Datacraft-Law/lawcodex-za) · [South Sudan](https://github.com/Datacraft-Law/lawcodex-ss) · [Sudan](https://github.com/Datacraft-Law/lawcodex-sd) · [Tanzania](https://github.com/Datacraft-Law/lawcodex-tz) · [Togo](https://github.com/Datacraft-Law/lawcodex-tg) · [Tunisia](https://github.com/Datacraft-Law/lawcodex-tn) · [Uganda](https://github.com/Datacraft-Law/lawcodex-ug) · [Zambia](https://github.com/Datacraft-Law/lawcodex-zm) · [Zimbabwe](https://github.com/Datacraft-Law/lawcodex-zw)

**Constitutions and single-country corpora**

| Repository | Upstream | Content |
| --- | --- | --- |
| [`nigerian-constitution`](https://github.com/Datacraft-Law/nigerian-constitution) | [mykeels](https://github.com/mykeels/nigerian-constitution) | Constitution and laws of the Federal Republic of Nigeria. |
| [`nigeria-constitution`](https://github.com/Datacraft-Law/nigeria-constitution) | [habibthadev](https://github.com/habibthadev/nigeria-constitution) | The 1999 Nigerian Constitution, as amended. |
| [`Nigerian_Laws`](https://github.com/Datacraft-Law/Nigerian_Laws) | [sphinx010](https://github.com/sphinx010/Nigerian_Laws) | A collection of Nigerian laws. |
| [`openacts`](https://github.com/Datacraft-Law/openacts) | [openacts](https://github.com/openacts/openacts) | Open, structured Nigerian legislation. |
| [`south-africa-constitution`](https://github.com/Datacraft-Law/south-africa-constitution) | [electricbookworks](https://github.com/electricbookworks/constitution) | The South African Constitution. |
| [`moroccan-law`](https://github.com/Datacraft-Law/moroccan-law) | [adaaif](https://github.com/adaaif/moroccan-law) | Moroccan law, article by article. |
| [`Algerian-Laws`](https://github.com/Datacraft-Law/Algerian-Laws) | [quicksoftdz](https://github.com/quicksoftdz/Algerian-Laws) | Algerian laws portal data. |
| [`all_tunisian_laws_progressive`](https://github.com/Datacraft-Law/all_tunisian_laws_progressive) | [henihaddad](https://github.com/henihaddad/all_tunisian_laws_progressive) | Tunisian laws, organized and maintained with AI agents. |
| [`Cameroon_laws`](https://github.com/Datacraft-Law/Cameroon_laws) | [JuniorNyemeck](https://github.com/JuniorNyemeck/Cameroon_laws) | Cameroonian laws. |
| [`Katiba`](https://github.com/Datacraft-Law/Katiba), [`kenya-constitution`](https://github.com/Datacraft-Law/kenya-constitution), [`KenyaConstitution`](https://github.com/Datacraft-Law/KenyaConstitution) | [Appsmata](https://github.com/Appsmata/Katiba), [kamweti](https://github.com/kamweti/kenya-constitution), [rkjefwa](https://github.com/rkjefwa/KenyaConstitution) | Three copies of the Kenyan Constitution. |
| [`uganda-constitution`](https://github.com/Datacraft-Law/uganda-constitution), [`ugandaconstitution.com`](https://github.com/Datacraft-Law/ugandaconstitution.com) | [jmpango](https://github.com/jmpango/uganda-constitution), [luigimorel](https://github.com/luigimorel/ugandaconstitution.com) | The Constitution of Uganda. |
| [`Ethiopian_constitution`](https://github.com/Datacraft-Law/Ethiopian_constitution), [`Ethiopian_Constitution_649_2009`](https://github.com/Datacraft-Law/Ethiopian_Constitution_649_2009) | [mintesnotseman](https://github.com/mintesnotseman/Ethiopian_constitution), [Han-nahh](https://github.com/Han-nahh/Ethiopian_Constitution_649_2009) | The Constitution of Ethiopia and Proclamation 649/2009. |
| [`Somalia-constitution`](https://github.com/Datacraft-Law/Somalia-constitution) | [HassanAbukar](https://github.com/HassanAbukar/Somalia-constitution-) | The Constitution of Somalia. |
| [`zimbabwe-constitution`](https://github.com/Datacraft-Law/zimbabwe-constitution) | [Avail-Technologies-Pvt-Ltd](https://github.com/Avail-Technologies-Pvt-Ltd/zimbabwe-constitution) | The Constitution of Zimbabwe. |

## Coverage and gaps

- Case law is not yet available for Egypt, Eritrea, Somalia and South Sudan.
- Coverage varies by country. Some have a full dated history of legislation, and others only the current consolidated text. Read each repository's `manifest.json` for its start date, history type and source.
- Western Sahara is not in the collection. Côte d'Ivoire is covered only by the LawCodex legislation fork, with no case law.
- The material is a compilation of public sources. It is not legal advice and not an official publication. Check the official gazette before relying on a text in a filing or a contract.

## Licensing

The `global-law` tooling is released under CC0. The legal texts sit in each country's repository under that repository's own terms, which follow the publisher's rules on reuse. Check the repository before you redistribute its contents.

## Contributing

Corrections, new sources and missing countries are welcome. Open an issue or a pull request on the repository concerned. For a missing country, open an issue on [`global-law`](https://github.com/Datacraft-Law/global-law) with the address of the official publication site.

---

Maintained by Datacraft. Upstream corpora and tooling by [Lexifina](https://github.com/lexifina).
