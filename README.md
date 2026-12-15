# Masraf: a personal money tracker (case study)

**A web app that answers one question first: how much can I still spend this month, after card bills, instalments and subscriptions?**

![Three screens of the Masraf app: overview, assistant and yearly payments](img/banner-v2.png)

**Read the full case study:** https://mkemalkahraman.github.io/masraf-case-study/

## At a glance

- Single-user web app that installs from the browser and runs from a phone home screen
- Next.js 16, React 19, TypeScript (strict), Supabase (Postgres, Auth, Storage), Claude API
- All money logic runs in Postgres functions, in one transaction per change
- Row-level security, email one-time-code sign-in, hashed on-device PIN, encrypted weekly backups
- 2,400+ unit tests and 400+ database tests, 35 database migrations
- 113 releases in about 16 weeks
- An in-app assistant that answers from server-calculated figures; the language model only classifies the question

## What it does

- **Overview:** one number for what is left to spend this month, with upcoming card payments and subscriptions right under it
- **Accounts:** cards, overdrafts, a loan and savings in one list, each behaving the way its bank does
- **Analysis:** a month's spending sorted by size, compared with the previous month, by purchase month or by payment month
- **Add:** type an amount, scan a receipt, record a payment between accounts or log a fuel stop
- **Subscriptions:** monthly and yearly items, plus a twelve-month list of the large yearly payments
- **Assistant:** ask in plain language; every figure is calculated on the server and the assistant never writes data

## Lessons

- **A comma that silently changed the amount:** a number field dropped the Turkish decimal comma; amount fields are now text inputs with their own parser
- **Matching the bank to the kuruş:** savings interest was reproduced from a formula and checked against real statements
- **Pop-ups that had no background:** an undefined style class gave no CSS and no error; the build now fails on it
- **Twelve requests where one was needed:** the notes card fired a dozen parallel AI requests
- **A damaged row that looked like zero:** database answers are now checked, and a broken row shows a warning instead of a quiet zero
- **An error report that could not be trusted to stay clean:** error messages are built only from fixed phrases, never copied from the error

Details are on the [case study page](https://mkemalkahraman.github.io/masraf-case-study/#lessons).

## About this repository

- **No source code is published here.** This is a case study only.
- **All screenshots use invented data.**
- The app's interface is in Turkish because it was built for a Turkish household and Turkish banks.

## Credit

Product decisions, real-world money rules and testing on a real phone are mine. The code was written together with Claude.

## Other case studies

[Sevkiyat Defteri](https://mkemalkahraman.github.io/sevkiyatdefteri-case-study/) · [FişAsistan](https://mkemalkahraman.github.io/fisasistan-case-study/) · [Ayİzi](https://mkemalkahraman.github.io/ayizi-case-study/)
