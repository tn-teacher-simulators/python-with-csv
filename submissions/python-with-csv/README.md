# Python with CSV — சமர்ப்பிப்புகள்

இந்த folder-இல் ஆசிரியர்கள் தாங்கள் உருவாக்கிய Python with CSV சிம்முலேட்டர்களைச் சமர்ப்பிக்கலாம்.

## கோப்புறை அமைப்பு

`submissions/python-with-csv/<ஆசிரியர்-பெயர்>-<தலைப்பு>/`

எடுத்துக்காட்டு:
- `submissions/python-with-csv/anand-csv-reader/`
- `submissions/python-with-csv/kala-csv-filter-sort/`

## ஒவ்வொரு சமர்ப்பிப்பிலும் இருக்க வேண்டியவை

1. `index.html` — சிம்முலேட்டர் (offline-ல் இயங்கும்படி; வெளிப்புற CDN/API கூடாது).
2. `info.json` — சமர்ப்பிப்பு விவரங்கள் (root-ல் உள்ள `info.sample.json` மாதிரியின்படி).

## சமர்ப்பிக்கும் வழிமுறை

1. `python-with-csv` repository-ஐ **Fork** செய்யவும்.
2. உங்கள் fork-ல் `submissions/python-with-csv/<ஆசிரியர்-பெயர்>-<தலைப்பு>/` folder-ஐ உருவாக்கி `info.json`, `index.html` (மற்றும் தேவையான `assets/`) சேர்க்கவும்.
3. **Commit** செய்து → **Contribute** → **Open pull request**.
4. PR template-ஐ நிரப்பவும்; GitHub Actions தானாகச் சரிபார்க்கும்.

> மாதிரி: [`muthukumar-python-csv/`](muthukumar-python-csv/) — CSV-ஐப் படித்து, அட்டவணையாகக் காட்டி, marks அடிப்படையில் வடிகட்டி/வரிசைப்படுத்தி, `csv.writer` வெளியீட்டைக் காட்டும் offline சிம்முலேட்டர்.

## ஒரே ஆசிரியர் பல சிம்முலேட்டர்கள்

- ஒரே ஆசிரியர் இந்தப் பாடத்தில் **எத்தனை சிம்முலேட்டர்கள் வேண்டுமானாலும்** தனித்தனி folder-களாகச் சமர்ப்பிக்கலாம்.
- ஒவ்வொரு folder-க்கும் தனி `index.html` + `info.json` (சரியான `github_username` உடன்) இருக்க வேண்டும்.
- Merge ஆன பிறகு gallery card-ல் உள்ள **⭐ மதிப்பிடு** மூலம் மற்ற ஆசிரியர்கள் 1–5 மதிப்பெண் கொடுப்பார்கள்; மதிப்பெண் அடிப்படையில் தரவரிசை & பரிசு. விதிகள்: [EVALUATION.md](../../EVALUATION.md).
