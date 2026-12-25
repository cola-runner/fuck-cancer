# FUCK CANCER

An open cancer knowledge base in plain language, for patients and families everywhere.

[简体中文](README.zh-Hans.md)

When someone in the family is told they have cancer, the first question is almost always the same:
**How long can I live? Can it be cured?** Good answers exist, written by trusted institutions. But they
are hard to read, mostly in English, and written for one country's health system.

This project rewrites that material so an ordinary family can understand it. Every page says where each
fact comes from, so anyone can check it.

> **Not medical advice.** These pages help you understand information and prepare questions for your own
> doctor. They do not replace your care team.

> **Status: early draft.** There are nine pages so far. None of them has been reviewed by a doctor
> or pharmacist yet. Please do not rely on them for decisions. We are looking for reviewers. See
> [How to help](#how-to-help).

## The six questions

The knowledge base follows the questions families actually ask, in the order they ask them:

1. **How long can I live? Can it be cured?**
2. **How is it treated, so I can live longer and better?**
3. **How hard is treatment, and how do I get through it?**
4. **How much will it cost?**
5. **What should the family do?**
6. **What happens next?**

Under these questions sit topic pages, plus pages for each cancer, medicine, symptom and test.

## What is here now

| Page | English | 简体中文 | Countries and regions |
|---|---|---|---|
| How long can I live? (overview) | [en](content/questions/survival/en.md) | [zh-Hans](content/questions/survival/zh-Hans.md) | [SG](content/questions/survival/regions/SG.md) |
| What a 5-year survival rate means | [en](content/topics/five-year-survival/en.md) | [zh-Hans](content/topics/five-year-survival/zh-Hans.md) | [SG](content/topics/five-year-survival/regions/SG.md) |
| Colorectal cancer | [en](content/cancers/colorectal/en.md) | [zh-Hans](content/cancers/colorectal/zh-Hans.md) | [SG](content/cancers/colorectal/regions/SG.md) · [HK](content/cancers/colorectal/regions/HK.md) · [JP](content/cancers/colorectal/regions/JP.md) · [KR](content/cancers/colorectal/regions/KR.md) · [US](content/cancers/colorectal/regions/US.md) · [GB-ENG](content/cancers/colorectal/regions/GB-ENG.md) · [DE](content/cancers/colorectal/regions/DE.md) · [NL](content/cancers/colorectal/regions/NL.md) · [NO](content/cancers/colorectal/regions/NO.md) |
| Lung cancer | [en](content/cancers/lung/en.md) | [zh-Hans](content/cancers/lung/zh-Hans.md) | [SG](content/cancers/lung/regions/SG.md) · [US](content/cancers/lung/regions/US.md) |
| Breast cancer | [en](content/cancers/breast/en.md) | [zh-Hans](content/cancers/breast/zh-Hans.md) | [SG](content/cancers/breast/regions/SG.md) · [US](content/cancers/breast/regions/US.md) |
| Prostate cancer | [en](content/cancers/prostate/en.md) | [zh-Hans](content/cancers/prostate/zh-Hans.md) | [SG](content/cancers/prostate/regions/SG.md) · [US](content/cancers/prostate/regions/US.md) |
| Stomach cancer | [en](content/cancers/stomach/en.md) | [zh-Hans](content/cancers/stomach/zh-Hans.md) | [SG](content/cancers/stomach/regions/SG.md) · [US](content/cancers/stomach/regions/US.md) |
| Liver cancer | [en](content/cancers/liver/en.md) | [zh-Hans](content/cancers/liver/zh-Hans.md) | [SG](content/cancers/liver/regions/SG.md) · [US](content/cancers/liver/regions/US.md) |
| Capecitabine | [en](content/drugs/capecitabine/en.md) | [zh-Hans](content/drugs/capecitabine/zh-Hans.md) | [SG](content/drugs/capecitabine/regions/SG.md) |

All nine are drafts. Region codes: SG Singapore, HK Hong Kong, JP Japan, KR South Korea, US United States, GB-ENG England, DE Germany, NL Netherlands, NO Norway.

## How a page is built

Each page lives in its own folder:

```
content/drugs/capecitabine/
├── en.md              # main version, in English
├── zh-Hans.md         # Simplified Chinese translation
├── review-notes.md    # what each claim is based on, and questions for the reviewer
└── regions/
    ├── SG.md          # what is different in Singapore: names, coverage, where to get help
    └── SG.zh-Hans.md
```

- **Content** is the medical knowledge that is the same everywhere. It is written once, in English.
- **Languages** are translations of that main version.
- **Regions** add what differs by place: local survival figures, medicine names, what is covered, and
  emergency numbers. Singapore is the first region.

## How we write

- Start from how the patient and family feel, and say the hard things honestly and kindly.
- Use everyday words. Explain any medical term the first time it appears.
- Give the direction first, then the numbers. Every number comes with its source and years.
- Never predict what will happen to one person. Statistics describe groups.
- Every section names its source. Key claims are checked against a second trusted source.

Main sources include the U.S. National Cancer Institute, SEER, openFDA drug labels, MedlinePlus, and
national cancer registries. The full list, and what may or may not be reused, is in the
[plan](docs/knowledge-base-plan.md) (in Chinese).

## How to help

- **Doctors, pharmacists and nurses:** review a page. Each page has a `review-notes.md` file listing
  what we need checked. This is the help we need most.
- **Translators:** translate a reviewed page into your language.
- **People in other countries:** add a region supplement for where you live.
- **Patients and caregivers:** tell us what was unclear, and what you wished someone had told you.

Open an issue to start.

## Project documents

- [Framework](docs/knowledge-framework.md): what the knowledge base covers and in what order (in Chinese)
- [Plan](docs/knowledge-base-plan.md): how pages are written, reviewed and published (in Chinese)

## License

- Content in `content/`: [CC BY 4.0](content/LICENSE.md). Use it, translate it and adapt it freely, with
  credit.
- Code: [MIT](LICENSE).
