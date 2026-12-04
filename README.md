# PADI
Padi – Daily Wage Book

Every day counted. Every rupee paid.

Padi is a pocket wage book for South Asia's daily-wage workers. Workers log each day they work and every payment they receive, see exactly what they are still owed, and get their employer to confirm the record, in their own language.

Demo: Padi presentation
Live app: https://it25103480.github.io/PADI/
Hackathon: Women Innovate Across Borders (WTM Sri Lanka × WTM Lahore × GDG on Campus COMSATS Lahore)
Track: Inclusive South Asian Communities
Team: InCtrl – Perera M.O.N, A V Adassuriya
The problem

Nearly 9 in 10 workers in Southern Asia are in informal employment (ILO). Construction labourers, estate workers, domestic helpers and casual workers are usually paid in cash, with no contract and no written record. When days go missing from the count or wages are held back, the worker has no proof.

Existing payroll apps don't help them: they are in English, text-heavy, and assume a personal smartphone with good internet.

Our solution

Padi gives every worker their own wage book, on the phone already in their pocket:

Tap the day: full day, half day or no work, with one picture button.
Add payments: amount and date when the employer pays.
See what's owed: Padi works it out and reads it aloud.
Employer confirms: the worker sends a monthly summary on WhatsApp, and the employer confirms or disputes it.

The result is a shared, dated record the worker can show a union, an NGO or a labour office.

Features
Area	What it does
Sign up / Log in	Local account with name, phone, 4-digit PIN, employer and daily wage
Home	Amount still owed, "Hear amount", log today (or earlier days), month at a glance
Calendar	Month view; tap a day to cycle full → half → none; days-worked total
Payments	Monthly total received, payment history with delete, add payment
Statement	Monthly summary, Pending / Confirmed / Disputed badge, Send on WhatsApp, Copy summary, employer reply (demo)
Account	Personal details, work details, full-day and half-day wages, settings, sample data, delete data, log out
Voice	Reads choices and amounts aloud; picks the best installed voice, adjustable speed, optional recorded clips
Inclusive design	11 languages, right-to-left layouts, picture buttons, large text, dark mode
Languages and currencies
Language	Currency
English, Sinhala (සිංහල), Tamil (தமிழ்)	Sri Lankan rupee (Rs.)
Hindi (हिन्दी)	Indian rupee (₹)
Bengali (বাংলা)	Bangladeshi taka (৳)
Nepali (नेपाली)	Nepalese rupee (रू)
Urdu (اردو)	Pakistani rupee (Rs)
Dzongkha (རྫོང་ཁ)	Bhutanese ngultrum (Nu.)
Dhivehi (ދިވެހި)	Maldivian rufiyaa (Rf)
Pashto (پښتو), Dari (دری)	Afghan afghani (؋)

Urdu, Dhivehi, Pashto and Dari use a right-to-left layout. The currency can also be changed in Account › Settings.

How to run

No installation or build step is needed. Padi is a single file.

Download index.html.
Open it in Chrome (phone or laptop).
Tap Try with sample data to see a filled-in example.

Demo account (created by "Try with sample data"):

Phone: 0771234567
PIN: 1234
Tech
One self-contained index.html: HTML, CSS and vanilla JavaScript. No frameworks, no server.
Data saved in the browser's localStorage (key padi-v3).
Voice: the Web Speech API (speechSynthesis), with optional MP3 clips.
WhatsApp sharing through wa.me links.
Fonts: Inter and Noto fonts for each script (Google Fonts).
Data model
Record	Fields
User	name, phone, town, work type, employer, employer phone, full-day wage, half-day wage, PIN hash
Work day	date, status (full / half / absent), amount earned that day
Payment	id, date, amount
Confirmation	month, confirmed or disputed, date answered

Earned = sum of each day's amount. Still owed = Earned − Paid. Each day keeps the wage it was logged at, so changing the wage later doesn't change past days.

Recorded audio (optional)

For languages without a phone voice (for example Dzongkha and Dhivehi), add MP3 files as audio/<language>/<phrase>.mp3 (for example audio/dz/full.mp3) and list the phrases in CLIPS near the top of the script.

Limitations (prototype)
Data and accounts stay on one device; there is no backup or sync yet.
The PIN is lightly scrambled, not securely encrypted.
Employer confirmation is simulated on the worker's phone. The full version will send a unique link the employer opens on their own phone.
The voice depends on which voices the phone has installed.
Fonts load from the internet on first use.
Translations should be reviewed by native speakers.
Roadmap
Pilot in Sri Lanka with a partner union or NGO (Sinhala, Tamil, English).
India: Tamil Nadu first, then Hindi-speaking states.
Bangladesh, Pakistan and Nepal: Bengali, Urdu and Nepali language packs with recorded audio.

Next technical steps: a backend for backup and real employer confirmation links, offline support with a service worker, PDF statements, and recorded audio for every language.

Business model

Workers never pay. Revenue would come from those who gain from fair records:

Contractors: digital attendance and payroll for crews (monthly fee).
Banks and microfinance: verified income history, with the worker's consent (fee per record).
Unions, NGOs and labour departments: anonymised dashboard of wage delays and disputes (annual licence).
Donors and CSR programmes: funding for each new country.

These are proposals, not yet tested with customers.

Made by team InCtrl for the Inclusive South Asian Communities track.
