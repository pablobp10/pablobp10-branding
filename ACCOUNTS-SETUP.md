# Account Setup Guide — GitHub Sponsors, Ko-fi & Open Collective

Detailed guide to create and manage all funding accounts. Goal: **minimize fees** and **receive everything via PayPal** (no bank account).

> 🌍 Languages: [English](ACCOUNTS-SETUP.md) · [Español](es/ACCOUNTS-SETUP.md)

---

## Table of contents

1. [Strategy overview](#strategy-overview)
2. [GitHub Sponsors](#1-github-sponsors)
3. [Ko-fi](#2-ko-fi)
4. [Open Collective](#3-open-collective)
5. [Fee comparison summary](#fee-comparison-summary)
6. [Recommended setup order](#recommended-setup-order)

---

## Strategy overview

### Your constraints
- ✅ Receive all funds via **PayPal** (no bank account).
- ✅ Pay the **fewest fees possible**.
- ✅ No additional services offered (donations/sponsorship only).

### Key facts (as of Dec 2026)
- **GitHub Sponsors does NOT support PayPal** for payouts (since Feb 23, 2023). Payouts go via Stripe Connect to a **bank account**. To receive via PayPal, you must use a **fiscal host** (e.g. Open Source Collective) that pays you via PayPal.
- **Ko-fi supports PayPal directly** — funds go instantly to your PayPal account. Fees: 0-5% Ko-fi + PayPal processor fees (~3.49% + $0.49). No minimum balance.
- **Open Collective** — if you are a **payee** (receiving expenses), you can receive via PayPal. If you are a **Collective** raising funds, payouts go through your fiscal host. Host fees 4-10% + processor fees.

### Recommended strategy for PayPal-only + minimal fees

| Priority | Platform | How to receive via PayPal | Fees |
|---|---|---|---|
| 1 | **Ko-fi** (Free, tips only) | Direct to PayPal | 0% Ko-fi + PayPal ~3.49%+$0.49 |
| 2 | **GitHub Sponsors** (via fiscal host Open Source Collective) | OSC pays you via PayPal | 0% GitHub + OSC 10% host fee + processor |
| 3 | **Open Collective** (as Collective via OSC) | OSC pays you via PayPal | OSC 10% host fee + processor |

> 💡 **Best combo for minimal fees + PayPal**: Use **Ko-fi** as primary (0% on tips, direct PayPal). Use **GitHub Sponsors via Open Source Collective** as secondary (0% GitHub fee, 10% host fee). Skip Open Collective as a separate platform unless you need transparency/invoices.

---

## 1. GitHub Sponsors

### What it is
GitHub's native sponsorship program. Sponsors can support you monthly or one-time. Payouts via Stripe Connect (bank account) or via a fiscal host.

### Requirements (as of Dec 2026)
- Verified GitHub account (email confirmed).
- Live in a **supported region** (see [supported regions](https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/about-github-sponsors)).
- Complete tax identity (W-8/W-9 or equivalent).
- Choose payout method at signup: **Stripe Connect (bank account)** or **fiscal host**. You can only choose at signup; switching later requires GitHub Support.

### To receive via PayPal (no bank account)
You **cannot** receive directly via PayPal. You must use a **fiscal host**:
1. Sign up for GitHub Sponsors → choose "Use a fiscal host".
2. Select **Open Source Collective** (or another supported host).
3. Provide your OSC profile URL.
4. OSC receives funds from GitHub Sponsors and pays you via PayPal.

### Fees
- **Personal accounts**: 0% GitHub fee (100% of sponsorship goes to you).
- **Organization accounts**: up to 6% (3% card processing + 3% GitHub service). Save 3% by using invoiced billing (min $5,000 invoice).
- **Fiscal host fee**: OSC charges 10% host fee on incoming funds.
- **Payment processor fees**: Stripe/PayPal fees apply on top.

### Payout timing
- First payout: **60 days** after first sponsorship (probation period).
- Then: within **30 days** after month close.
- Stripe Connect: payouts on the **22nd** of the month (regardless of balance, though cross-border may have minimum).
- ACH/wire: third Thursday, minimum **$100** balance (rolls over if below).
- Cross-border payouts may have a minimum amount.

### Step-by-step setup

1. **Create GitHub Sponsors profile**
   - Go to your GitHub profile → **Sponsors** → "Set up GitHub Sponsors".
   - Choose account type: personal or organization.
   - Fill in profile details (bio, goals, tiers).

2. **Choose payout method**
   - Select "Use a fiscal host" (for PayPal).
   - Choose **Open Source Collective** from dropdown.
   - Enter your OSC profile URL.

3. **Complete tax information**
   - Fill W-8 (non-US) or W-9 (US) form.
   - Provide complete and accurate financial info (Section 3.7 of Additional Terms — failure to provide can result in withheld payments or termination).

4. **Create tiers**
   - Use `github-sponsors/tiers.md` as base.
   - Set amounts, perks, and thank-you messages.

5. **Publish profile**
   - Review and publish.

6. **Add FUNDING.yml to your repo**
   - Copy `github-sponsors/FUNDING.yml` to `.github/FUNDING.yml`.
   - Replace `{{GITHUB_USER}}`.

7. **Add README snippet**
   - Add `github-sponsors/README-snippet.md` to your project README.

8. **Verify**
   - Confirm "Sponsor" button appears on repo.
   - Test with a small sponsorship from a friend (optional).

### Managing payouts
- View: Profile → Your sponsors → Dashboard → Payouts.
- Edit bank/fiscal host info: only via GitHub Support if using fiscal host.
- Export payout receipts as PDF (Stripe Connect only).

### Important notes
- ⚠️ **Cannot switch from Stripe Connect to fiscal host** after signup (contact GitHub Support).
- ⚠️ Tax info must be complete and accurate; incorrect info can delay or forfeit payments.
- ⚠️ First payout has 60-day probation.
- ⚠️ Cross-border payouts may have minimum thresholds.

### Account links
- Setup: https://github.com/sponsors
- Docs: https://docs.github.com/en/sponsors
- Supported regions: https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/about-github-sponsors
- Fiscal hosts: https://docs.github.com/en/sponsors/receiving-sponsorships-through-github-sponsors/using-a-fiscal-host-to-receive-github-sponsors-payouts

---

## 2. Ko-fi

### What it is
Simple donation/membership platform. Funds go **directly and instantly** to your PayPal or Stripe account. No minimum balance, no payout schedule.

### Requirements (as of Dec 2026)
- Ko-fi account (free to create).
- PayPal or Stripe account (can create during setup).
- No tax verification required to start (depending on country).

### To receive via PayPal
1. Create Ko-fi account.
2. Go to **Payment Settings** → connect **PayPal**.
3. You can also connect Stripe (optional, for card payments).
4. Funds arrive instantly in your PayPal account.

### Fees
- **Ko-fi Free (opted out of Standard)**: 0% on one-time tips; 5% on memberships, shop, commissions.
- **Standard (default for new creators)**: 5% on everything.
- **Ko-fi Gold ($12/month)**: 0% on everything.
- **Payment processor fees**: PayPal ~3.49% + $0.49 (US); Stripe ~2.9% + $0.30.
- **No payout fees, no minimum, no holding period** (Ko-fi never holds your money).

### Fee optimization for PayPal-only
- For **one-time tips**: opt out of Standard mode → 0% Ko-fi fee. Only PayPal fee (~3.49% + $0.49).
- For **memberships/shop**: 5% Ko-fi + PayPal fee. Consider Ko-fi Gold ($12/mo) if volume justifies it.
- Set Ko-fi currency to match your PayPal currency to avoid conversion fees.

### Step-by-step setup

1. **Create Ko-fi page**
   - Go to https://ko-fi.com → "Start a Page" or claim your free page.
   - Add name, bio, profile photo.

2. **Connect PayPal**
   - Go to **Payment Settings** → "Connect PayPal".
   - Log in to PayPal and authorize.
   - Optionally connect Stripe too.

3. **Configure page**
   - Set currency (match PayPal currency).
   - Set "coffee" metaphor or change it.
   - Configure thank-you messages.

4. **Define tiers/donations**
   - One-time tips: set suggested amounts ($3, $5, $10).
   - Memberships (optional): set monthly tiers.
   - Shop/commissions (optional).

5. **Opt out of Standard (for 0% tips)**
   - Settings → Payment → toggle off "Get all of Ko-fi".
   - This removes 5% fee on tips but loses extra features (supporter-only content, scheduled posts, etc.).

6. **Add to your repo**
   - Copy `kofi/README-snippet.md` to project README.
   - Replace `{{KOFI_URL}}`.
   - Add Ko-fi badge from `assets/badges/README.md`.

7. **Promote**
   - Share Ko-fi link on social media, README, etc.

### Managing payments
- Payments arrive instantly in PayPal — no payout to request.
- View transaction history in PayPal dashboard.
- Ko-fi dashboard shows supporters and messages.
- Refunds handled via PayPal.

### Important notes
- ⚠️ PayPal may place funds on hold for up to 21 days for new accounts or unusual activity.
- ⚠️ PayPal funds on hold still allow receiving payments; just delayed access.
- ⚠️ Consider adding Stripe as backup for faster access while PayPal funds are on hold.
- ⚠️ PayPal Checkout fees (3.49% + $0.49) are higher than Stripe (2.9% + $0.30) — but you prefer PayPal, so accept this tradeoff.
- ⚠️ International payments add 1.5% on both processors.

### Account links
- Create page: https://ko-fi.com
- Payment settings: https://ko-fi.com/manage/payments (after login)
- Fees: https://ko-fi.com/pricing
- Help: https://help.ko-fi.com

---

## 3. Open Collective

### What it is
Transparent funding platform. Funds are managed publicly. You can be a **Collective** (raising funds) or a **payee** (receiving expenses). Payouts via fiscal host.

### Requirements (as of Dec 2026)
- Open Collective account (free).
- If raising funds as a Collective: need a **fiscal host** (e.g. Open Source Collective) or your own legal entity.
- If receiving as payee: PayPal account (verified) for PayPal payouts.

### To receive via PayPal
Open Collective supports PayPal in two ways:

**A) As a payee receiving expenses:**
- Connect your PayPal account via OAuth authorization flow.
- Receive verified identity info from PayPal.
- Get paid via PayPal Payouts (batched, hourly).

**B) As a Collective receiving contributions:**
- Donors can pay via PayPal (if fiscal host enables it).
- Funds go to fiscal host's PayPal account.
- Fiscal host pays you (as payee) via PayPal.

### Fees
- **Host fee**: fiscal host charges 4-10% (OSC: 10%).
- **Platform fees**: Open Collective now uses subscription plans for Organizations (March 2026+):
  - Discover: $0/month (up to 1 active Collective, 10 expenses/month).
  - Basic: $60/month (payout processor integrations including PayPal).
  - Pro: $320/month (legal docs, bank sync, etc.).
- **Payment processor fees**: PayPal/Stripe/Wise fees (vary by method/currency).
- **Platform tips**: optional, voluntary tips from contributors (can replace platform fee).

### Fee optimization for PayPal-only
- Use **Discover tier ($0)** if you have ≤1 Collective and ≤10 expenses/month.
- If you need PayPal payouts, you need **Basic tier ($60/month)** — this adds PayPal payout integration.
- Alternatively, stay on Discover and use manual PayPal payouts (contact host).
- OSC host fee is fixed 10% — no way around it if using OSC.
- To minimize: use Ko-fi/GitHub Sponsors as primary (lower fees), Open Collective only if you need transparency/invoices.

### Step-by-step setup (as Collective via Open Source Collective)

1. **Create Open Collective account**
   - Go to https://opencollective.com → sign up.

2. **Create a Collective**
   - Click "Create Collective" → fill name, description, logo, links.

3. **Choose fiscal host**
   - Search for "Open Source Collective" → apply to join.
   - OSC reviews and approves (may take a few days).
   - OSC charges 10% host fee on incoming funds.

4. **Configure PayPal (for receiving contributions)**
   - Fiscal host must enable PayPal payouts (contact OSC).
   - As payee, connect PayPal via OAuth flow (Settings → Payout Methods → PayPal).

5. **Set up tiers**
   - Backers: $5, $15, $50/month.
   - Sponsors: $100, $250, $500+/month.
   - One-time donations: any amount.

6. **Add to your repo**
   - Copy `open-collective/README-snippet.md` to project README.
   - Replace `{{OC_URL}}`.
   - Add Open Collective badge.

7. **Manage expenses/payouts**
   - Submit expenses (as payee) with PayPal as payout method.
   - Fiscal host approves and pays via PayPal Payouts (batched hourly).
   - Track via PayPal Payouts dashboard (batch ID in expense timeline).

### Managing PayPal payouts
- Payee connects PayPal via OAuth (verified badge shown).
- Legacy (unverified) payout methods still work but may require reconnection.
- PayPal Payouts: batched, hourly processing.
- Fees: paid by the collective (deducted from balance).
- Limit: up to $20,000 per expense (with PayPal Payouts).
- Recipient has 30 days to accept payment if no PayPal account.

### Important notes
- ⚠️ **Independent collectives** (not using fiscal host) should use Wise for payouts, not PayPal.
- ⚠️ PayPal Payouts requires a PayPal Business account with Payouts access.
- ⚠️ Fiscal host must have sufficient PayPal balance to pay expenses.
- ⚠️ PayPal fees vary by country and currency — check PayPal's fee page for your region.
- ⚠️ Platform subscription (Basic tier $60/mo) needed for PayPal payout integration.
- ⚠️ Discover tier ($0) does not include payout processor integrations.

### Account links
- Create account: https://opencollective.com
- Docs: https://documentation.opencollective.com
- Pricing: https://documentation.opencollective.com/why-open-collective/pricing
- Open Source Collective (fiscal host): https://opencollective.com/opensource
- OSC fees: https://docs.oscollective.org/welcome-and-introduction-to-osc/fees
- PayPal payout docs: https://documentation.opencollective.com/fiscal-hosts/expense-payment/paying-expenses-with-paypal

---

## Fee comparison summary

### Scenario: $10/month donation, receiving via PayPal

| Platform | Ko-fi fee | Host fee | Processor fee (PayPal) | Total fee | You receive |
|---|---|---|---|---|---|
| **Ko-fi (Free, tips)** | 0% | — | ~3.49%+$0.49 | ~$0.84 | ~$9.16 |
| **Ko-fi (Standard)** | 5% | — | ~3.49%+$0.49 | ~$1.34 | ~$8.66 |
| **GitHub Sponsors (personal, via OSC)** | 0% | 10% | ~3.49%+$0.49 | ~$1.84 | ~$8.16 |
| **GitHub Sponsors (org, via OSC)** | 6% | 10% | ~3.49%+$0.49 | ~$2.44 | ~$7.56 |
| **Open Collective (Discover, via OSC)** | 0%* | 10% | ~3.49%+$0.49 | ~$1.84 | ~$8.16 |
| **Open Collective (Basic $60/mo, via OSC)** | $60/mo | 10% | ~3.49%+$0.49 | $60+$1.84 | varies |

*Discover tier has 0% platform fee but no PayPal payout integration (manual only).

### Fee optimization recommendations

1. **Primary**: Ko-fi (Free, tips opted out) → 0% Ko-fi + PayPal fee. Lowest fees, direct PayPal.
2. **Secondary**: GitHub Sponsors (personal, via OSC) → 0% GitHub + 10% host fee. Good for GitHub-native sponsors.
3. **Tertiary**: Open Collective (only if you need transparency/invoices) → 10% host fee + platform subscription.
4. **Avoid**: GitHub Sponsors org accounts (6% fee) unless you need org-level features.
5. **Avoid**: Open Collective Basic tier ($60/mo) unless you need PayPal payout integration and have enough volume.

### Minimizing PayPal fees
- Set Ko-fi/Open Collective currency to match your PayPal currency → avoid 1.5% conversion fee.
- For small amounts, PayPal's fixed fee ($0.49) is proportionally high — consider encouraging larger donations.
- Stripe has lower processor fees (2.9%+$0.30) but you prefer PayPal — accept the tradeoff.

---

## Open Collective — Detailed configuration to receive payments

### As a payee (receiving expenses via PayPal)

1. **Create Open Collective account**
   - Go to https://opencollective.com → sign up with email or GitHub.

2. **Connect PayPal via OAuth**
   - Go to your profile → **Settings** → **Payout Methods**.
   - Click **Add Payout Method** → select **PayPal**.
   - Click **Connect with PayPal** → authorize Open Collective.
   - Your PayPal account must be **verified** (confirmed identity, email, bank account linked to PayPal).
   - After connection, a **Verified** badge appears on your payout method.

3. **Complete identity verification**
   - Open Collective receives your name, email, and country from PayPal.
   - Country may show "unknown" temporarily (PayPal scope pending) — will be resolved later.

4. **Submit expenses**
   - Go to your Collective → **Expenses** → **New Expense**.
   - Select **PayPal** as payout method.
   - Enter amount and description.
   - Submit for approval.

5. **Fiscal host approves and pays**
   - Fiscal host reviews and approves the expense.
   - Payment is processed via **PayPal Payouts** (batched, hourly).
   - Batch ID appears in expense timeline for reconciliation.
   - Recipient has **30 days** to accept payment if no PayPal account exists.

6. **Track payments**
   - Check expense status: Processing → Paid (or Error if failed).
   - View PayPal Payouts dashboard for batch details.
   - Reconcile using batch ID.

### As a Collective (raising funds via Open Source Collective)

1. **Create Collective** (see section 3 above).
2. **Apply to Open Source Collective** (fiscal host).
3. **Enable PayPal for contributions** (contact OSC to enable PayPal as payment method).
4. **Configure tiers** (Backers and Sponsors).
5. **Add README snippet** and promote.

### PayPal payout requirements
- PayPal **Business account** with **Payouts access** (request via PayPal Developer portal).
- Fiscal host must have sufficient PayPal balance to pay expenses.
- Payee must have verified PayPal account (identity, email, bank/card linked).
- Legacy (unverified) payout methods still work but may require reconnection.

### Open Collective platform subscription (March 2026+)
- **Discover**: $0/month — up to 1 active Collective, 10 paid expenses/month. No payout processor integrations.
- **Basic**: $60/month — includes PayPal/Wise payout integrations.
- **Pro**: $320/month — legal docs, bank sync, managed funds.
- If you need PayPal payouts, you need **Basic** tier ($60/month) OR use manual payouts via fiscal host.

---

## Configuration for Spain (España)

### GitHub Sponsors — Stripe Connect (bank account)

Since you are in Spain and want to use a **bank account** (cuenta bancaria) instead of PayPal:

1. **Sign up for GitHub Sponsors** → choose **Stripe Connect** (not fiscal host).
2. **Stripe Connect onboarding** (Spain):
   - Stripe supports Spain. You'll need:
     - **IBAN** (Spanish bank account number, starting with ES).
     - **Tax ID (NIF/NIE)** — your Spanish tax identification number.
     - **Personal identification** (DNI/NIE/passport).
     - **Address** in Spain.
   - Stripe Connect Express onboarding takes ~2 minutes.
   - Ensure all info is correct before submitting (difficult to update later).

3. **Tax information (W-8/W-9)**
   - As a Spanish resident (non-US), you'll submit **Form W-8BEN** (Certificate of Foreign Status of Beneficial Owner).
   - GitHub/Stripe will prompt you during setup.
   - You may need your **NIF** and possibly a **US TIN** (not always required for W-8BEN).
   - Consult a Spanish tax advisor (asesor fiscal) for proper declaration of foreign income.

4. **Payouts**
   - First payout: 60 days after first sponsorship.
   - Then: 22nd of each month (Stripe Connect) regardless of balance (cross-border may have minimum).
   - Payouts go to your Spanish bank account via SEPA transfer (free, 1-2 business days).
   - Currency: USD converted to EUR at Stripe's exchange rate (small fee may apply).

5. **VAT / IVA considerations**
   - GitHub Sponsors payments are B2B services. As a Spanish resident, you may need to:
     - Register as **autónomo** (self-employed) or have a company.
     - Issue invoices for services (GitHub acts as platform, not your client).
     - Declare income in your **IRPF** (personal income tax) or **IS** (corporate tax).
     - VAT (IVA): GitHub Sponsors is a US service; reverse charge may apply. Consult your tax advisor.
   - Keep records of all payouts for tax declaration.

6. **Stripe Connect settings**
   - Log in to Stripe Dashboard → Settings → Payouts.
   - Set payout schedule (daily/weekly/monthly) — default is automatic.
   - Verify bank account (micro-deposits or instant verification).
   - Enable SEPA payouts (automatic for EU bank accounts).

### Ko-fi — PayPal (Spain)

1. **Create Ko-fi account** → connect **PayPal**.
2. **PayPal Spain account**:
   - Personal or Business PayPal account (both work).
   - Link a Spanish bank account or card to PayPal for withdrawals.
   - PayPal fees for Spain: ~3.49% + €0.35 for domestic; international +1.5%.
3. **Withdrawals**: Transfer from PayPal to your Spanish bank account (free, 1-3 business days; instant for fee).
4. **Tax**: Same as above — declare income, issue invoices if autónomo.

### Open Collective — PayPal (Spain)

1. **Create Open Collective account** → apply to Open Source Collective.
2. **Connect PayPal** via OAuth (verified PayPal account required).
3. **PayPal Spain**: same requirements as above.
4. **Payouts**: via PayPal Payouts (batched, hourly) to your PayPal account.
5. **Tax**: Same considerations as above.

### Spanish tax checklist (autónomo / freelance)

- [ ] Register as **autónomo** (RETA) if not already.
- [ ] Obtain **NIF** (or NIE for foreigners).
- [ ] Register with **Hacienda** (AEAT) for economic activity.
- [ ] Issue **invoices** (facturas) for all income (even from platforms).
- [ ] Declare income in **quarterly IRPF** (Modelo 130) and **annual IRPF** (Modelo 100).
- [ ] VAT (IVA): if applicable, file **Modelo 303** (quarterly) and **Modelo 390** (annual).
- [ ] Keep all payout receipts and platform statements.
- [ ] Consult a **gestor/asesor fiscal** for proper setup.

### Recommended: gestor fiscal
For a small open source project with donations, a gestor (tax advisor) typically charges €30-60/month and handles all filings. This is highly recommended to avoid errors.

---

## Recommended setup order

1. **Ko-fi** (easiest, lowest fees, direct PayPal) — set up first.
2. **GitHub Sponsors** (via Open Source Collective) — set up second for GitHub-native sponsors.
3. **Open Collective** (only if needed for transparency/invoices) — set up third.
4. **Licenses** — choose per project before publishing.
5. **README + badges + charts** — apply templates to each repo.

### Checklist

- [ ] Create Ko-fi account and connect PayPal.
- [ ] Opt out of Standard mode for 0% tips.
- [ ] Set Ko-fi currency to match PayPal.
- [ ] Create GitHub Sponsors profile with fiscal host (Open Source Collective).
- [ ] Complete tax info for GitHub Sponsors.
- [ ] Apply to Open Source Collective.
- [ ] Connect PayPal via OAuth in Open Collective (if using).
- [ ] Add FUNDING.yml, README snippets, badges to repos.
- [ ] Test with small donation from a friend.
- [ ] Promote on social media/community.

---

## Account links summary

| Platform | Create account | Docs | Fees |
|---|---|---|---|
| GitHub Sponsors | https://github.com/sponsors | https://docs.github.com/en/sponsors | https://docs.github.com/en/sponsors/sponsoring-open-source-contributors/about-sponsorships-fees-and-taxes |
| Ko-fi | https://ko-fi.com | https://help.ko-fi.com | https://ko-fi.com/pricing |
| Open Collective | https://opencollective.com | https://documentation.opencollective.com | https://documentation.opencollective.com/why-open-collective/pricing |
| Open Source Collective (fiscal host) | https://opencollective.com/opensource | https://docs.oscollective.org | https://docs.oscollective.org/welcome-and-introduction-to-osc/fees |
| PayPal | https://paypal.com | https://www.paypal.com/us/business/paypal-business-fees | Varies by country |