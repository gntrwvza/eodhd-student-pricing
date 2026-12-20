# EODHD Student Pricing: How the 50% Discount Works, Which Plan Your Thesis Needs, and What the First 12 Months Cost

Enrolled students can get 50% off EODHD for 12 months, but it doesn't show up as a half-price first month. You pay month one in full, month two costs nothing, and months three through twelve bill at half price, which adds up to exactly six months of list price across the year. The other snag is at checkout: the payment has to be a credit card, not PayPal, and support has to switch the discount on by hand after you email proof of enrolment.

Below you'll find who qualifies, the exact order of steps, the full plan table with monthly and annual prices, what each plan's daily quota means for a dissertation-sized dataset, and the bill waiting for you in month 13.

> Most students only need **EOD Historical Data at $19.99/mo**: 30+ years of end-of-day prices and 100,000 API calls a day. Add Fundamentals only if you're writing on financial statements, and combine the two at $79.98/mo instead of paying $99.99 for All-In-One.
> 👉 [See the current plan prices on EODHD](https://eodhd.com/pricing)

## The five personal plans, with monthly and annual prices

| Plan | What you get | Monthly | Annual | Start |
| --- | --- | --- | --- | --- |
| Free (Sandbox) | 20 API calls/day, 20 requests/min, 500 welcome calls, 1 year of EOD history, 15-minute delayed live data, news and sentiment | $0 | — | [Create a free account](https://eodhd.com/register?source=pricing) |
| EOD Historical Data, All World | 100,000 calls/day, 30+ years of end-of-day data for stocks, ETFs, funds, indices, forex and crypto, splits and dividends, Bulk API. No intraday, no fundamentals | $19.99 | $199.90 | [Sign up for EOD Historical](https://eodhd.com/pricing) |
| EOD + Intraday, All World Extended | Everything above plus intraday history, real-time WebSocket (50 tickers, can be raised on request), Technical Indicators API, Screener, Trading Hours and Holidays API | $29.99 | $299.90 | [Sign up for EOD + Intraday](https://eodhd.com/pricing) |
| Fundamentals Data Feed | Company fundamentals, financial statements, earnings and IPO calendars, insider transactions, historical market cap, macro data. **No end-of-day prices** | $59.99 | $599.90 | [Sign up for Fundamentals](https://eodhd.com/pricing) |
| ALL-IN-ONE | All of the above, plus Congressional trades, SEC filings and sanctions data | $99.99 | $999.90 | [Sign up for All-In-One](https://eodhd.com/pricing) |

Two notes on the numbers. Annual billing saves roughly the equivalent of two months, which is how $239.88 a year becomes $199.90. Prices on the official page are shown in US dollars; depending on where you're browsing from, the site may display the same figures in euros instead, so treat the checkout page as the final word.

Taxes are not an add-on. EODHD states that listed prices include VAT and that personal plans carry no exchange fees or non-display fees.

## Who actually qualifies for the student discount

The discount is 50% for 12 months on subscriptions used for educational purposes, and it is limited to people who are currently enrolled. Recent graduates do not qualify, even if the thesis was submitted a few weeks ago. If you're finishing in the spring, apply while your enrolment is still active.

The proof is flexible. A current student card, an enrolment certificate, or something similar is enough. A school email address is not mandatory, so a personal inbox with a scanned enrolment letter attached is fine.

What the discount is not: automatic. It doesn't apply when you register, and it doesn't apply when you pay. Support adds it to your account manually after reviewing your documents.

## The order of steps matters

1. Create your own EODHD account.
2. Subscribe on the pricing page with a credit card. PayPal payments don't work for this, because the discount is applied as an adjustment rather than a coupon at checkout.
3. Email support@eodhistoricaldata.com with your student card or enrolment certificate attached.
4. Wait for confirmation that the discount is live on your account.

Do step 3 the same day you pay. The 12-month window starts from your first payment, and the standard offer runs on a minimum of two months. It is not a one-month half-price trial, so cancelling after four weeks doesn't get you a 50% month.

## What the 12 months actually cost

| Plan | Month 1 | Month 2 | Months 3–12 | Total, first 12 months | Same year at full price |
| --- | --- | --- | --- | --- | --- |
| EOD Historical $19.99 | $19.99 | $0 | half price | $119.94 | $239.88 |
| EOD + Intraday $29.99 | $29.99 | $0 | half price | $179.94 | $359.88 |
| Fundamentals $59.99 | $59.99 | $0 | half price | $359.94 | $719.88 |
| ALL-IN-ONE $99.99 | $99.99 | $0 | half price | $599.94 | $1,199.88 |

The structure is worth reading twice. Paying one month in full, skipping the second, then paying half for ten months comes to exactly six months of list price, so the headline "50% for 12 months" is accurate in total even though no single invoice shows a clean half-price first month.

Month 13 is where the arithmetic changes. The regular price returns automatically, and if you're still writing you should move to annual billing at that point: $199.90 for a year of EOD Historical against $239.88 paying monthly.

If your project needs both price history and financial statements, EODHD lets you stack EOD Historical and Fundamentals on one account for $79.98/mo, or $799.80/yr, which is $20.01/mo cheaper than All-In-One. The two share a single API key and a single daily call limit. On the same 50% arithmetic, that combination runs about $479.88 across the discounted year. Ask support to confirm the student rate applies to both subscriptions in a combined purchase before you commit.

## Which plan your project needs

Closing prices only, for any market: EOD Historical at $19.99. Coverage runs to 150,000+ tickers, with US end-of-day data going back to Ford Motors in June 1972, and splits and dividends included. For most undergraduate and master's theses, this is the whole purchase.

Minute bars, a backtest that needs intraday entries, or a live dashboard: $29.99. That tier adds intraday history, WebSocket streaming for 50 tickers, technical indicators and the screener.

Financial statements only: $59.99, with a catch. The Fundamentals plan has no end-of-day prices at all. A valuation study needs both, so the $79.98 combination beats All-In-One at $99.99 unless you also want Congressional trades, SEC filings and sanctions data.

Everything: $99.99.

The daily quota decides whether a plan is big enough, and it isn't a flat call count. Each request spends units: 1 for end-of-day or live data, 5 for intraday and news, 10 for fundamentals, 100+ for bulk requests. Paid personal plans get 100,000 units a day, resetting at midnight GMT. Pulling daily closes for 100 tickers costs 100 units. Adding fundamentals for the same 100 companies costs 1,000. Together that's 1,100 of 100,000, so a 500-stock panel with fundamentals still sits comfortably inside one day's allowance. Combining two plans doesn't raise that ceiling.

The free plan's 20 units a day is a different scale. Ten stocks with one year of closing prices is one run, and then you wait for the reset.

## What $0 gets you before you pay

EODHD doesn't offer a trial on paid personal plans. It offers two free ways to look at the data first, and both are worth twenty minutes before you spend anything.

The free plan gives you 20 API calls a day, one year of end-of-day history with splits and dividends, 15-minute delayed live quotes and a 500-call welcome bonus. One year of history is the constraint that matters, since a ten-year backtest can't be built on it.

The demo key, literally `demo`, returns full history for AAPL.US, MSFT.US, TSLA.US, VTI.US, SWPPX.US, EURUSD.FOREX and BTC-USD.CC across the relevant APIs. Drop it into a URL like `https://eodhd.com/api/eod/AAPL.US?api_token=demo&fmt=json` and you can see the exact JSON shape your code will parse, without registering. If your project uses Apple or an S&P 500 index fund as a test case, you can validate the whole pipeline for free and only pay when you swap in your real ticker list.

## Five things that trip people up

**The free plan's one-year history limit.** It's fine for a homework exercise and useless for anything longitudinal.

**A subscription doesn't guarantee complete data.** EODHD says plainly that a subscription grants permission to use the included APIs, not a promise that any particular ticker, field, date range or interval will be available or complete. Gaps happen, and a stated maximum history depth doesn't mean every security has every observation from that date. Check the documentation and sample responses for your specific instruments before you pay.

**Personal plans don't cover commercial use.** If your project turns into a paid product or an internship deliverable for a company, you need a business plan starting at $499/mo, and personal plans don't come with signed licence letters either.

**The student discount doesn't stack.** If you apply another promotional code first, the student rate can no longer be applied to that purchase. Pick one.

**Currency display varies by region.** The dollar figures above come from the official pricing page; some visitors see the same tiers in euros. No currency conversion is applied by EODHD, so check the checkout total.

## If your department is buying instead

There are two separate mechanisms here, and mixing them up wastes time.

Individual students and educators get the 50% academic discount described above. Universities get tailored pricing, and the exact offer depends on the type of data, the contract duration and the number of students, so there's no public rate card. What the university package adds is administrative: a CRM dashboard for managing student access and monitoring usage and engagement, bulk upload of a student database, and a single invoice for hundreds of students with one-click payment. Departments can also request a trial period to evaluate the data before signing.

Enquiries go to anna@eodhistoricaldata.com with a note about the university package.

## Marketplace add-ons and business tiers

Separate from the five personal plans, EODHD sells specialist datasets and commercial licences:

- Tick Data API for US stocks: $19.99/mo, $9.99/mo for the first three months, millisecond timestamps from January 2008.
- US Stock Options Data API: $39.99/mo, $29.99/mo for the first three months, with implied volatility and five Greeks.
- Indices Historical Constituents Data API: $50/mo, $29.99/mo for the first three months.
- InvestVerte ESG Data API: $50/mo, $29.99/mo for the first three months.
- Internal Use (B2B): $499/mo, All-In-One data for internal commercial work, one seat, 24/7 email support.
- Enterprise: $2,499/mo, unlimited daily calls at up to 1,000 requests per minute, five seats, data agreement and a dedicated manager.
- Custom: contact sales.

Options and tick history are not part of any personal plan, so a derivatives thesis needs its own line item.

## Before you subscribe

Pick by what your data needs are, not by which tier sounds serious:

- Daily closes for a price-based study: EOD Historical, $19.99/mo, about $119.94 across the discounted year.
- Intraday bars, a live feed, or technical indicators: EOD + Intraday, $29.99/mo.
- Financial statements alongside prices: the $79.98/mo combination, not All-In-One.
- Congressional trades, SEC filings or sanctions: All-In-One, $99.99/mo.
- A whole cohort or a course: the university package, priced per contract.

Two things to settle before you enter card details. First, confirm your card will go through rather than PayPal, and have your student card or enrolment certificate scanned and ready to attach, because the discount only starts after a human reads it. Second, note the month-13 price now so the renewal doesn't surprise you: $19.99, $29.99, $59.99 or $99.99 a month, or the annual rate if you switch.

If the free plan and the demo key already answer your questions about data shape and coverage, you can be subscribed and verified the same afternoon.

👉 [Compare EODHD's plans and start your student subscription](https://eodhd.com/pricing)
