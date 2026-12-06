# Compound Interest Calculator | చక్రవడ్డీ లెక్కింపు

[English](#english) | [తెలుగు](#తెలుగు)

Live site / వెబ్‌సైట్: `[https://<your-username>.github.io/compound-interest-calculator/](https://sivanandareddychinta.github.io/compound-interest-calculator/)`

---

<a id="english"></a>

## English

A simple web calculator for yearly compound interest, using the 30-day month and 360-day year method common in local lending. The page is available in **English** and **Telugu**.

### How to use

Fill in all four fields:

| Field | Meaning |
|---|---|
| Principal amount | The amount lent, in ₹ |
| Interest | Rupees of interest per ₹100 per month (for example, `2` means 2% a month) |
| From date | Start date of the loan |
| To date | End date, when the amount is paid back |

The page shows the total payable and a breakup of each period. Use the buttons at the top to switch between English and Telugu.

### Calculation rules

1. A month is 30 days and a year is 360 days.
2. The period is split into full years, then leftover months and days.
3. Each full year adds **5 pending days** (**6** if that year includes 29 February). These are added to the leftover days.
4. Every 30 leftover days count as 1 month.
5. Interest compounds **once a year**. For each full year:
   `interest = principal × rate × 12 / 100`, which is then added to the principal.
6. After the last full year:
   - Monthly interest = new principal × rate / 100
   - Daily interest = monthly interest / 30
   - This part is simple interest and isn't compounded again.
7. Total payable = final principal + this remaining interest.

### Worked example

₹1,50,000 at ₹2 per ₹100 per month, from 27/09/2025 to 08/11/2026:

| Period | Principal | Interest | Amount |
|---|---|---|---|
| Year 1 (360 days) | ₹1,50,000 | ₹36,000 | ₹1,86,000 |
| 1 month (30 days) | ₹1,86,000 | ₹3,720 | ₹1,89,720 |
| 17 days (12 + 5 pending) | ₹1,86,000 | ₹2,108 | ₹1,91,828 |

**Total payable: ₹1,91,828**

### Edge cases

- A period of exactly one year is charged as 1 year and 5 pending days (6 if it includes 29 February).
- Month-end dates are clamped. For example, 31 January to 28 February counts as 1 month.
- Pending days apply only to full years. A 29 February in the unfinished period after the last full year doesn't add an extra day.

### Run it locally

No build step or dependencies. Open `index.html` in any modern browser.

### Publish with GitHub Pages

1. Put `index.html` in the root of this repo.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and `/ (root)`.
4. After a minute or two, the site is live at the link above.

### Notes

- The page works fully in your browser. It sends no data anywhere.
- The selected language is remembered in your browser.
- This is a calculation aid. Check the result against your loan agreement, since terms such as compounding and day counting can differ.

---

<a id="తెలుగు"></a>

## తెలుగు

ఇది సంవత్సరానికి ఒకసారి అసలులో వడ్డీ కలిపే చక్రవడ్డీని లెక్కించే సులభమైన వెబ్ కాలిక్యులేటర్. స్థానిక వడ్డీ వ్యాపారంలో వాడే 30 రోజుల నెల, 360 రోజుల సంవత్సరం పద్ధతిని ఇది ఉపయోగిస్తుంది. పేజీ **ఇంగ్లీష్** మరియు **తెలుగు** భాషల్లో అందుబాటులో ఉంది.

### ఎలా వాడాలి

నాలుగు వివరాలూ నమోదు చేయండి:

| వివరం | అర్థం |
|---|---|
| అసలు మొత్తం | ఇచ్చిన అప్పు మొత్తం, ₹లో |
| వడ్డీ | నెలకు ₹100కి ఎన్ని రూపాయల వడ్డీ (ఉదా: `2` అంటే నెలకు 2%) |
| ప్రారంభ తేదీ | అప్పు ఇచ్చిన తేదీ |
| ముగింపు తేదీ | డబ్బు తిరిగి చెల్లించే తేదీ |

పేజీ చెల్లించవలసిన మొత్తాన్ని, ప్రతి కాలానికి లెక్క వివరాలను చూపిస్తుంది. పైన ఉన్న బటన్లతో ఇంగ్లీష్, తెలుగు భాషల మధ్య మారవచ్చు.

### లెక్కింపు నియమాలు

1. ఒక నెల 30 రోజులు, ఒక సంవత్సరం 360 రోజులు.
2. మొత్తం కాలాన్ని పూర్తి సంవత్సరాలు, మిగిలిన నెలలు, రోజులుగా విడగొడతారు.
3. ప్రతి పూర్తి సంవత్సరానికి **5 మిగులు రోజులు** కలుస్తాయి (ఆ సంవత్సరంలో ఫిబ్రవరి 29 ఉంటే **6**). ఇవి మిగిలిన రోజులకు కలుస్తాయి.
4. మిగిలిన ప్రతి 30 రోజులు 1 నెలగా లెక్కిస్తారు.
5. వడ్డీ **సంవత్సరానికి ఒకసారి** అసలులో కలుస్తుంది. ప్రతి పూర్తి సంవత్సరానికి:
   `వడ్డీ = అసలు × రేటు × 12 / 100`, దీనిని అసలులో కలుపుతారు.
6. చివరి పూర్తి సంవత్సరం తర్వాత:
   - నెల వడ్డీ = కొత్త అసలు × రేటు / 100
   - రోజు వడ్డీ = నెల వడ్డీ / 30
   - ఈ భాగం సాధారణ వడ్డీ. దీనిపై మళ్లీ చక్రవడ్డీ వేయరు.
7. చెల్లించవలసిన మొత్తం = చివరి అసలు + మిగిలిన వడ్డీ.

### ఉదాహరణ

₹1,50,000, నెలకు ₹100కి ₹2 వడ్డీ, 27/09/2025 నుండి 08/11/2026 వరకు:

| కాలం | అసలు | వడ్డీ | మొత్తం |
|---|---|---|---|
| 1వ సంవత్సరం (360 రోజులు) | ₹1,50,000 | ₹36,000 | ₹1,86,000 |
| 1 నెల (30 రోజులు) | ₹1,86,000 | ₹3,720 | ₹1,89,720 |
| 17 రోజులు (12 + 5 మిగులు) | ₹1,86,000 | ₹2,108 | ₹1,91,828 |

**చెల్లించవలసిన మొత్తం: ₹1,91,828**

### ప్రత్యేక సందర్భాలు

- సరిగ్గా ఒక సంవత్సరం కాలానికి 1 సంవత్సరం మరియు 5 మిగులు రోజులు లెక్కిస్తారు (ఫిబ్రవరి 29 ఉంటే 6).
- నెలాఖరు తేదీలు సర్దుబాటు అవుతాయి. ఉదాహరణకు జనవరి 31 నుండి ఫిబ్రవరి 28 వరకు 1 నెలగా లెక్కిస్తారు.
- మిగులు రోజులు పూర్తి సంవత్సరాలకు మాత్రమే వర్తిస్తాయి. చివరి పూర్తి సంవత్సరం తర్వాతి కాలంలో ఫిబ్రవరి 29 ఉన్నా అదనపు రోజు కలవదు.

### మీ కంప్యూటర్‌లో తెరవడం

ప్రత్యేక సాఫ్ట్‌వేర్ అవసరం లేదు. `index.html` ఫైల్‌ను ఏదైనా ఆధునిక బ్రౌజర్‌లో తెరవండి.

### GitHub Pagesలో ప్రచురించడం

1. `index.html` ఫైల్‌ను ఈ రిపోజిటరీ మూలంలో (root) ఉంచండి.
2. **Settings → Pages** కి వెళ్లండి.
3. **Build and deployment** కింద **Deploy from a branch** ఎంచుకుని, `main` మరియు `/ (root)` ఎంచుకోండి.
4. ఒకటి రెండు నిమిషాల తర్వాత పై లింక్‌లో సైట్ అందుబాటులోకి వస్తుంది.

### గమనికలు

- పేజీ పూర్తిగా మీ బ్రౌజర్‌లోనే పని చేస్తుంది. ఎలాంటి సమాచారం ఎక్కడికీ పంపదు.
- మీరు ఎంచుకున్న భాష మీ బ్రౌజర్‌లో గుర్తుంటుంది.
- ఇది లెక్కించడానికి సహాయపడే సాధనం మాత్రమే. చక్రవడ్డీ, రోజుల లెక్క వంటి నిబంధనలు మారవచ్చు కాబట్టి ఫలితాన్ని మీ ఒప్పందంతో సరిచూసుకోండి.
