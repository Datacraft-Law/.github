# Datacraft Law

**Africa's legal resources, in git.** Legislation and case law for 53 African countries, one repository per country, with the history of each law kept as commits.

## What this is

Datacraft Law collects African legal material in a form that people and software can both work with. Each country gets a legislation repository (`<country>-law`) and, where the source publishes decisions, a case law repository (`<country>-law-caselaw`).

- **Legislation:** 53 repositories. In a dated history, each commit is one law taking effect, so `git log` shows how a provision changed and which law changed it. Where a publisher only keeps today's text, the repository says so in its `manifest.json`.
- **Case law:** 49 repositories. Each commit is one court decision, dated on the day it was decided.
- **Global index:** [`global-law`](https://github.com/Datacraft-Law/global-law) ties the country repositories together by jurisdiction and ships the command line tools and an MCP server for querying them.

The repositories here are forks of the open corpora built by [Lexifina](https://github.com/lexifina). The upstream work and its tooling are theirs. This organization gathers the African subset in one place and adds African legal projects of our own over time. Each fork page links back to its upstream repository.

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

## Coverage and gaps

- Case law is not yet available for Egypt, Eritrea, Somalia and South Sudan.
- Coverage varies by country. Some have a full dated history of legislation, and others only the current consolidated text. Read each repository's `manifest.json` for its start date, history type and source.
- Côte d'Ivoire and Western Sahara are not in the collection yet.
- The material is a compilation of public sources. It is not legal advice and not an official publication. Check the official gazette before relying on a text in a filing or a contract.

## Licensing

The `global-law` tooling is released under CC0. The legal texts sit in each country's repository under that repository's own terms, which follow the publisher's rules on reuse. Check the repository before you redistribute its contents.

## Contributing

Corrections, new sources and missing countries are welcome. Open an issue or a pull request on the repository concerned. For a missing country, open an issue on [`global-law`](https://github.com/Datacraft-Law/global-law) with the address of the official publication site.

---

Maintained by Datacraft. Upstream corpora and tooling by [Lexifina](https://github.com/lexifina).
