# ஆசிரியர் சிம்முலேட்டர் தளம் — Python with CSV

தமிழ்நாடு பள்ளிக் கல்வி ஆசிரியர்கள் உருவாக்கும் ஊடாடும் (Interactive) **Python with CSV** சிம்முலேட்டர்களைப் பதிவேற்றவும், நேரடியாக உலாவியில் இயக்கி மதிப்பிடவும் உருவாக்கப்பட்ட திறந்த மூலத் தளம்.

- **நேரலைத் தொகுப்பு (GitHub Pages):** https://tn-teacher-simulators.github.io/python-with-csv/
- **ஒருங்கிணைப்பு:** P.MuthuKumar, GGHSS, Pochampalli, Krishnagiri
- **இந்த Repository-இன் தலைப்பு:** Python with CSV (பைத்தான் & CSV கோப்புகள்)
- **ஏனைய தலைப்புகள்:** [OOPs](https://github.com/tn-teacher-simulators/oops) · [Database](https://github.com/tn-teacher-simulators/database) · [SQL Lesson 12](https://github.com/tn-teacher-simulators/sql-lesson-12) · [Python with C++](https://github.com/tn-teacher-simulators/python-with-cpp)
- **பங்களிப்பு விதிகள்:** [CONTRIBUTING.md](CONTRIBUTING.md) · **மதிப்பீடு & பரிசு:** [EVALUATION.md](EVALUATION.md) · **உரிமம்:** [LICENSE](LICENSE)

---

## பரிந்துரைக்கப்படும் துணைத் தலைப்புகள் (Subtopics)

- **CSV என்றால் என்ன?** — rows, columns, header, comma-separated values
- **csv.reader** — CSV கோப்பை list-ஆகப் படித்தல்
- **csv.DictReader** — header-ஐ key-ஆகக் கொண்டு dictionary-ஆகப் படித்தல்
- **csv.writer** — பட்டியல்/வரிசைகளை CSV கோப்பில் எழுதுதல்
- **File Handling** — `open()`, `with`, file modes (`r`, `w`, `a`), `newline=""`, `encoding="utf-8"`
- **Filter & Sort** — CSV தரவை வடிகட்டி, வரிசைப்படுத்தி முடிவை எழுதுதல்
- **Quoted CSV** — காற்புள்ளி/மேற்கோள் உள்ள மதிப்புகளைக் கையாளுதல்

> மாதிரி: `submissions/python-with-csv/muthukumar-python-csv/` — CSV-ஐப் படித்து, அட்டவணையாகக் காட்டி, marks அடிப்படையில் வடிகட்டி/வரிசைப்படுத்தி, `csv.writer` வெளியீட்டைக் காட்டும் offline சிம்முலேட்டர்.

---

## சமர்ப்பிக்கும் வழிமுறை (5 எளிய படிகள்)

1. இந்த Repository-ஐ உங்கள் GitHub கணக்கில் **Fork** செய்யவும்.
2. `submissions/python-with-csv/` கோப்புறைக்குள் உங்கள் தயாரிப்புக்காகத் தனி folder உருவாக்கவும்:
   - வடிவம்: `<ஆசிரியர்-பெயர்>-<தலைப்பு>/` — ஆங்கில lowercase, hyphen மட்டும் (எ.கா., `kala-csv-reader`)
3. உங்கள் folder-க்குள் இரண்டு கோப்புகளைச் சேர்க்கவும்:
   - `info.json` — root-ல் உள்ள [`info.sample.json`](info.sample.json) மாதிரியின்படி உங்கள் விவரங்கள்.
   - `index.html` — ஒற்றை HTML/CSS/JS சிம்முலேட்டர் (offline-ல் இயங்கும்படி; வெளிப்புற CDN/API கூடாது).
   - தேவைப்பட்டால் சிறிய `assets/` கோப்புகள்.
4. **Commit** செய்து → **Contribute** → **Open pull request**; PR template-ஐ நிரப்பவும்.
5. GitHub Actions தானாகச் சரிபார்க்கும் (Validate submission). பிழை இருந்தால் PR-ல் தெரியும்; சரியானதும் ஒருங்கிணைப்பாளர் merge செய்வார்.

---

## சமர்ப்பிப்பு விதிகள் (சுருக்கம்)

- `index.html` **5 MB-க்குள்**; folder மொத்தம் **15 MB-க்குள்**; ஒரு கோப்பு **8 MB-க்குள்**.
- **Offline Ready:** வெளிப்புற CDN, Google Fonts, script/font/API link **கூடாது**. Internet இல்லாமல் `index.html` நேரடியாகத் திறந்து இயங்க வேண்டும்.
- `info.json`-ல் `original_work: true`, `license_agreed: true` கட்டாயம். பிறர் code/படம்/AI உதவி என்றால் `credits`-ல் குறிப்பிடவும்.
- மாணவர் தனிப்பட்ட தகவல் / புகைப்படம் / உங்கள் தொடர்பு எண் அல்லது மின்னஞ்சல் வேண்டாம்.
- Folder பெயர்: ஆங்கில lowercase எழுத்துகள், எண்கள், hyphen மட்டும் (`a-z0-9-`).
- முழு விதிகள்: [CONTRIBUTING.md](CONTRIBUTING.md)

---

## மதிப்பீட்டு அளவுகோல்கள் (மொத்தம்: 100 மதிப்பெண்கள்)

| அளவுகோல் | மதிப்பெண் | கவனிக்கப்படும் அம்சங்கள் |
|---|---|---|
| **கல்வித் தெளிவு** | 30 | CSV கருத்து மற்றும் Python code மாணவர்களுக்கு எளிதாகப் புரிகிறதா? |
| **இயங்குதன்மை** | 25 | CSV உள்ளீடு, அட்டவணை, வடிகட்டல், code காட்சி பிழையின்றி இயங்குகிறதா? |
| **வடிவமைப்பு & மொழி** | 20 | தெளிவான UI, தமிழ்/ஆங்கிலச் சொற்கள் சரியாக உள்ளதா? |
| **புதுமை** | 15 | நடைமுறை உதாரணங்கள் மற்றும் புதிய கற்பித்தல் அணுகுமுறை உள்ளதா? |
| **இணையச் சார்பின்மை** | 10 | வெளிப்புற CDN இன்றி offline-ல் இயங்குகிறதா? |

- **நடுவர்கள்:** 2 நடுவர்கள் + ஒருங்கிணைப்பாளர் (blind review; சராசரி மதிப்பெண்).
- **தரவரிசை:** gallery-யின் **🏆 மதிப்பீடு & தரவரிசை** tab-ல் தானாகத் தோன்றும்.
- **வெற்றியாளர்கள்:** ஒவ்வொரு தலைப்பிலும் 1வது, 2வது, 3வது இடங்கள்; அனைவருக்கும் பங்கேற்புச் சான்றிதழ்.
- **Deadline & பரிசு விவரம்:** Repository Announcement / இந்த README-ல் அறிவிக்கப்படும். Deadline-க்கு முன் merge ஆன PR மட்டுமே தகுதி.
- முழு விதிகள், மதிப்பெண் பதிவு முறை: [EVALUATION.md](EVALUATION.md)

---

## Merge ஆன பிறகு தானாக web page ஆகும் முறை

1. உங்கள் PR merge ஆனதும் `Deploy gallery to Pages` GitHub Action இயங்கும்.
2. `scripts/build-manifest.mjs` → `submissions/*/*/info.json`-இலிருந்து `submissions-manifest.json`-ஐ தானாக உருவாக்கும்.
3. Gallery புதுப்பிக்கப்பட்டு, உங்கள் சிம்முலேட்டர் card ஆக ~1–2 நிமிடத்தில் தோன்றும்.
4. நேரடி URL: `https://tn-teacher-simulators.github.io/python-with-csv/submissions/python-with-csv/<folder>/`

---

## கோப்புறை அமைப்பு

```text
python-with-csv/
├── README.md
├── CONTRIBUTING.md
├── EVALUATION.md
├── LICENSE
├── info.sample.json
├── info.schema.json
├── index.html                       # Gallery
├── submissions-manifest.json        # Action-ஆல் auto-generate
├── leaderboard.json                 # Action-ஆல் auto-generate
├── scripts/
│   ├── build-manifest.mjs
│   └── validate-submission.mjs
├── evaluations/
│   ├── README.md
│   └── evaluation.sample.json
├── .github/
│   ├── PULL_REQUEST_TEMPLATE.md
│   └── workflows/
│       ├── validate-submission.yml
│       └── deploy-pages.yml
└── submissions/
    └── python-with-csv/
        ├── README.md
        └── muthukumar-python-csv/  # மாதிரி சமர்ப்பிப்பு
            ├── index.html
            └── info.json
```
