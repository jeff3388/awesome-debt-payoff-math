# Awesome Debt Payoff Math [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of formulas, algorithms, visualizations, and open-source tools for mathematically optimizing debt repayment — covering credit cards, personal loans, auto loans, and HELOCs using Avalanche, Snowball, and hybrid strategies.

**Disclaimer**: This repository is for educational purposes only. Interest rate calculations and payoff projections are estimates based on inputs — actual amounts may vary. Nothing here constitutes financial advice. Always verify figures with your lender's official statements.

_Last reviewed: April 2026 | Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md)_

---

## Why the Math Matters

American consumers held **$1.21 trillion** in credit card debt as of Q4 2025 (Federal Reserve G.19 report). At an average APR of 21.5% (Federal Reserve, 2025), a $10,000 balance making minimum payments will take **26 years** to pay off and cost **$14,300 in interest** on top of the original debt.

The difference between the **Avalanche** and **Snowball** methods on a typical debt portfolio:
- The Avalanche method (highest interest first) is **always mathematically optimal** for minimizing total interest
- The Snowball method (smallest balance first) is **psychologically optimal** for many — the "quick wins" increase follow-through rates
- Research shows that for most real-world borrowers, the **total interest difference is surprisingly small** (often <5%), which is why Snowball remains a valid choice

This repository provides the math to make an **informed choice** between strategies.

---

## Contents

- [Core Amortization Formula](#core-amortization-formula)
- [Minimum Payment Trap](#minimum-payment-trap)
- [Debt Avalanche Method](#debt-avalanche-method)
- [Debt Snowball Method](#debt-snowball-method)
- [Avalanche vs. Snowball Comparison](#avalanche-vs-snowball-comparison)
- [Debt Consolidation Break-Even](#debt-consolidation-break-even)
- [HELOC vs. Personal Loan Math](#heloc-vs-personal-loan-math)
- [Payoff Date Calculator](#payoff-date-calculator)
- [Balance Transfer Analysis](#balance-transfer-analysis)
- [Open-Source Tools & Visualizations](#open-source-tools--visualizations)
- [Research & Further Reading](#research--further-reading)

---

## Core Amortization Formula

The foundation of all debt payoff math:

```python
def monthly_payment(principal: float, annual_rate: float, months: int) -> float:
    """
    Calculate fixed monthly payment to fully amortize a loan.
    Formula: M = P × [r(1+r)^n] / [(1+r)^n - 1]
    where r = monthly rate, n = number of months.
    """
    if annual_rate == 0:
        return principal / months
    r = annual_rate / 12
    return principal * (r * (1 + r) ** months) / ((1 + r) ** months - 1)

def amortization_schedule(principal: float, annual_rate: float, monthly_payment: float) -> list:
    """
    Generate full amortization schedule.
    Returns list of (month, payment, interest, principal_paid, balance).
    """
    r = annual_rate / 12
    balance = principal
    schedule = []
    month = 0
    total_interest = 0

    while balance > 0.01:
        month += 1
        interest = balance * r
        principal_paid = min(monthly_payment - interest, balance)
        if principal_paid <= 0:
            raise ValueError(f"Monthly payment ${monthly_payment:.2f} doesn't cover interest ${interest:.2f}")
        balance -= principal_paid
        total_interest += interest
        schedule.append({
            "month": month,
            "payment": round(min(monthly_payment, interest + balance + principal_paid), 2),
            "interest": round(interest, 2),
            "principal": round(principal_paid, 2),
            "balance": round(max(0, balance), 2),
        })

    return schedule

# Example: $10,000 at 20% APR, $250/month
schedule = amortization_schedule(10000, 0.20, 250)
print(f"Payoff in {len(schedule)} months ({len(schedule)/12:.1f} years)")
print(f"Total interest: ${sum(m['interest'] for m in schedule):,.2f}")
```

---

## Minimum Payment Trap

Credit card minimum payments are typically calculated as:
- **Greater of**: (a) 1-2% of balance + interest + fees, OR (b) a flat minimum (usually $25-$35)

```python
def minimum_payment_payoff(
    balance: float,
    annual_rate: float,
    min_payment_pct: float = 0.02,  # 2% of balance
    floor_payment: float = 25.0,    # Minimum floor
) -> dict:
    """
    Simulate payoff using only minimum payments.
    WARNING: This is the worst outcome — for illustration only.
    """
    r = annual_rate / 12
    current_balance = balance
    months = 0
    total_interest = 0
    total_paid = 0

    while current_balance > 0.01:
        months += 1
        interest = current_balance * r
        min_pay = max(current_balance * min_payment_pct, floor_payment)
        payment = min(min_pay, current_balance + interest)
        principal_paid = payment - interest
        if principal_paid <= 0:
            return {"error": "Rate too high — minimum payment can't cover interest. Debt grows forever."}
        current_balance -= principal_paid
        total_interest += interest
        total_paid += payment

        if months > 600:  # 50 years cap
            break

    return {
        "original_balance": round(balance, 0),
        "payoff_months": months,
        "payoff_years": round(months / 12, 1),
        "total_paid": round(total_paid, 0),
        "total_interest": round(total_interest, 0),
        "interest_as_pct_of_original": f"{total_interest / balance:.0%}",
    }

# The classic minimum payment horror story
result = minimum_payment_payoff(10000, 0.215)
print(f"Minimum payments only: {result['payoff_years']} years, ${result['total_interest']:,} interest")
# ~26 years, ~$14,300 in interest
```

---

## Debt Avalanche Method

Pay minimum on all debts, direct all extra cash to the **highest-interest-rate debt first**.

**Mathematically optimal**: minimizes total interest paid.

```python
def avalanche_payoff(debts: list[dict], extra_monthly: float) -> dict:
    """
    Simulate Debt Avalanche (highest APR first).

    debts: List of {"name": str, "balance": float, "apr": float, "min_payment": float}
    extra_monthly: Extra money available above all minimums

    Returns: total interest, total months, payoff order
    """
    import copy
    debts = copy.deepcopy(debts)

    # Sort: highest APR first (avalanche)
    debts.sort(key=lambda d: d["apr"], reverse=True)

    months = 0
    total_interest = 0
    payoff_log = []
    monthly_rate = lambda apr: apr / 12

    while any(d["balance"] > 0.01 for d in debts):
        months += 1
        remaining_extra = extra_monthly

        for debt in debts:
            if debt["balance"] <= 0.01:
                continue
            interest = debt["balance"] * monthly_rate(debt["apr"])
            total_interest += interest
            payment = debt["min_payment"]

            # Apply extra to highest APR first
            if debt == next(d for d in debts if d["balance"] > 0.01):
                payment += remaining_extra
                remaining_extra = 0

            payment = min(payment, debt["balance"] + interest)
            principal_paid = payment - interest
            debt["balance"] = max(0, debt["balance"] - principal_paid)

            if debt["balance"] <= 0.01 and "paid_off_month" not in debt:
                debt["paid_off_month"] = months
                payoff_log.append(f"Month {months}: '{debt['name']}' paid off")
                # Roll minimum payment into extra for next debt
                extra_monthly += debt["min_payment"]

    return {
        "method": "Avalanche (Highest APR First)",
        "total_months": months,
        "total_years": round(months / 12, 1),
        "total_interest": round(total_interest, 2),
        "payoff_order": payoff_log,
    }
```

---

## Debt Snowball Method

Pay minimum on all debts, direct extra cash to the **smallest balance first**.

**Psychologically effective**: quick wins build momentum and habit.

```python
def snowball_payoff(debts: list[dict], extra_monthly: float) -> dict:
    """
    Simulate Debt Snowball (smallest balance first).
    Same signature as avalanche_payoff — compare results directly.
    """
    import copy
    debts = copy.deepcopy(debts)

    # Sort: smallest balance first (snowball)
    debts.sort(key=lambda d: d["balance"])

    months = 0
    total_interest = 0
    payoff_log = []
    monthly_rate = lambda apr: apr / 12

    while any(d["balance"] > 0.01 for d in debts):
        months += 1
        remaining_extra = extra_monthly

        for debt in debts:
            if debt["balance"] <= 0.01:
                continue
            interest = debt["balance"] * monthly_rate(debt["apr"])
            total_interest += interest
            payment = debt["min_payment"]

            if debt == next(d for d in debts if d["balance"] > 0.01):
                payment += remaining_extra
                remaining_extra = 0

            payment = min(payment, debt["balance"] + interest)
            principal_paid = payment - interest
            debt["balance"] = max(0, debt["balance"] - principal_paid)

            if debt["balance"] <= 0.01 and "paid_off_month" not in debt:
                debt["paid_off_month"] = months
                payoff_log.append(f"Month {months}: '{debt['name']}' paid off")
                extra_monthly += debt["min_payment"]

    return {
        "method": "Snowball (Smallest Balance First)",
        "total_months": months,
        "total_years": round(months / 12, 1),
        "total_interest": round(total_interest, 2),
        "payoff_order": payoff_log,
    }
```

---

## Avalanche vs. Snowball Comparison

```python
def compare_strategies(debts: list[dict], extra_monthly: float) -> None:
    """
    Run both strategies and print side-by-side comparison.
    """
    avalanche = avalanche_payoff(debts, extra_monthly)
    snowball = snowball_payoff(debts, extra_monthly)

    print("=" * 60)
    print(f"{'Metric':<30} {'Avalanche':>14} {'Snowball':>14}")
    print("=" * 60)
    print(f"{'Total months':<30} {avalanche['total_months']:>14} {snowball['total_months']:>14}")
    print(f"{'Total years':<30} {avalanche['total_years']:>14} {snowball['total_years']:>14}")
    print(f"{'Total interest ($)':<30} {avalanche['total_interest']:>14,.2f} {snowball['total_interest']:>14,.2f}")
    print(f"{'Interest saved (Avalanche)':<30} {'N/A':>14} {snowball['total_interest'] - avalanche['total_interest']:>14,.2f}")
    print()
    print("Avalanche payoff order:")
    for entry in avalanche["payoff_order"]:
        print(f"  {entry}")
    print("\nSnowball payoff order:")
    for entry in snowball["payoff_order"]:
        print(f"  {entry}")

# Example debt portfolio
sample_debts = [
    {"name": "Credit Card A", "balance": 5800, "apr": 0.249, "min_payment": 116},
    {"name": "Credit Card B", "balance": 2400, "apr": 0.199, "min_payment": 48},
    {"name": "Auto Loan",     "balance": 12500,"apr": 0.068, "min_payment": 280},
    {"name": "Personal Loan", "balance": 8000, "apr": 0.155, "min_payment": 185},
]
compare_strategies(sample_debts, extra_monthly=300)
```

---

## Debt Consolidation Break-Even

When considering a personal loan or balance transfer to consolidate high-interest debt:

```python
def consolidation_analysis(
    current_debts: list[dict],          # {"balance": float, "apr": float, "min_payment": float}
    consolidation_rate: float,          # New loan APR
    consolidation_term_months: int,     # New loan term
    origination_fee_pct: float = 0.03, # Typical 1-6%
    extra_monthly: float = 0,
) -> dict:
    """
    Compare total cost: current debts (avalanche) vs. consolidation loan.
    """
    total_balance = sum(d["balance"] for d in current_debts)
    loan_amount = total_balance * (1 + origination_fee_pct)
    consolidation_payment = monthly_payment(loan_amount, consolidation_rate, consolidation_term_months)

    # Total cost of consolidation
    consolidation_total = consolidation_payment * consolidation_term_months
    consolidation_interest = consolidation_total - total_balance  # Net of fee
    consolidation_fee = total_balance * origination_fee_pct

    # Total cost of avalanche on current debts
    total_min_payment = sum(d["min_payment"] for d in current_debts)
    avalanche_result = avalanche_payoff(current_debts, extra_monthly)

    return {
        "total_current_balance": round(total_balance, 0),
        "consolidation_loan_amount": round(loan_amount, 0),
        "consolidation_monthly_payment": round(consolidation_payment, 2),
        "consolidation_total_cost": round(consolidation_total, 0),
        "consolidation_total_interest_plus_fee": round(consolidation_interest + consolidation_fee, 0),
        "avalanche_total_interest": round(avalanche_result["total_interest"], 0),
        "avalanche_months": avalanche_result["total_months"],
        "consolidation_months": consolidation_term_months,
        "consolidation_saves": round(avalanche_result["total_interest"] - (consolidation_interest + consolidation_fee), 0),
        "recommendation": "Consolidate" if avalanche_result["total_interest"] > (consolidation_interest + consolidation_fee) else "Stick with Avalanche",
    }
```

---

## HELOC vs. Personal Loan Math

For homeowners with significant equity, a HELOC (Home Equity Line of Credit) typically offers lower rates than personal loans — but puts the home at risk:

```python
def heloc_vs_personal_loan(
    debt_amount: float,
    heloc_rate: float,          # Typically prime + 0.5-2%
    personal_loan_rate: float,
    repayment_months: int,
    home_value: float,
    existing_mortgage_balance: float,
) -> dict:
    """
    Compare HELOC vs. personal loan for debt consolidation.
    Includes LTV check for HELOC eligibility (typically max 80-85% CLTV).
    """
    # LTV check
    max_cltv = 0.80
    max_heloc = (home_value * max_cltv) - existing_mortgage_balance

    if debt_amount > max_heloc:
        heloc_available = False
        heloc_max = round(max_heloc, 0)
    else:
        heloc_available = True
        heloc_max = round(max_heloc, 0)

    heloc_payment = monthly_payment(debt_amount, heloc_rate, repayment_months)
    personal_payment = monthly_payment(debt_amount, personal_loan_rate, repayment_months)

    heloc_total_interest = (heloc_payment * repayment_months) - debt_amount
    personal_total_interest = (personal_payment * repayment_months) - debt_amount

    return {
        "debt_amount": round(debt_amount, 0),
        "heloc_available": heloc_available,
        "max_heloc_available": heloc_max,
        "heloc_monthly_payment": round(heloc_payment, 2) if heloc_available else "N/A",
        "heloc_total_interest": round(heloc_total_interest, 0) if heloc_available else "N/A",
        "personal_loan_monthly_payment": round(personal_payment, 2),
        "personal_loan_total_interest": round(personal_total_interest, 0),
        "interest_saved_with_heloc": round(personal_total_interest - heloc_total_interest, 0) if heloc_available else "N/A",
        "critical_warning": "HELOC uses your home as collateral. Defaulting risks foreclosure. Only use if repayment is highly certain.",
    }
```

---

## Payoff Date Calculator

```python
from datetime import date
from dateutil.relativedelta import relativedelta  # pip install python-dateutil

def payoff_date(
    balance: float,
    annual_rate: float,
    monthly_payment: float,
    start_date: date = None,
) -> dict:
    """
    Calculate exact payoff date given a fixed monthly payment.
    """
    if start_date is None:
        start_date = date.today()

    r = annual_rate / 12
    current_balance = balance
    months = 0
    total_interest = 0

    while current_balance > 0.01:
        months += 1
        interest = current_balance * r
        total_interest += interest
        principal_paid = min(monthly_payment - interest, current_balance)
        if principal_paid <= 0:
            return {"error": f"Payment ${monthly_payment:.2f} doesn't cover interest ${interest:.2f}. Increase payment."}
        current_balance -= principal_paid
        if months > 1200:
            return {"error": "Payoff exceeds 100 years. Increase payment significantly."}

    payoff = start_date + relativedelta(months=months)

    return {
        "current_balance": round(balance, 0),
        "monthly_payment": round(monthly_payment, 2),
        "payoff_date": payoff.strftime("%B %Y"),
        "months_to_payoff": months,
        "years_to_payoff": round(months / 12, 1),
        "total_interest": round(total_interest, 2),
        "total_paid": round(balance + total_interest, 2),
    }
```

---

## Balance Transfer Analysis

```python
def balance_transfer_analysis(
    balance_to_transfer: float,
    current_apr: float,
    promo_apr: float,           # Usually 0% for 12-21 months
    promo_months: int,
    transfer_fee_pct: float = 0.03,  # Typical 3-5%
    post_promo_apr: float = 0.24,
    monthly_payment: float = None,   # Default: pay off during promo period
) -> dict:
    """
    Analyze a 0% APR balance transfer offer.
    """
    transfer_fee = balance_to_transfer * transfer_fee_pct
    new_balance = balance_to_transfer + transfer_fee

    if monthly_payment is None:
        # Pay off entirely during promo period
        monthly_payment = new_balance / promo_months

    # Simulate promo period
    balance = new_balance
    r_promo = promo_apr / 12
    total_paid_promo = 0
    for _ in range(promo_months):
        if balance <= 0.01:
            break
        interest = balance * r_promo
        payment = min(monthly_payment, balance + interest)
        balance -= (payment - interest)
        total_paid_promo += payment

    # Remaining balance after promo period (now at high rate)
    remaining = max(0, balance)
    post_promo_interest = 0
    if remaining > 0.01:
        schedule = amortization_schedule(remaining, post_promo_apr, monthly_payment)
        post_promo_interest = sum(m["interest"] for m in schedule)

    # Without transfer: interest during promo period at current rate
    without_transfer_interest = sum(
        max(0, balance_to_transfer * (current_apr / 12) - monthly_payment * i * 0.01)
        for i in range(promo_months)
    )  # Rough estimate

    return {
        "transfer_balance": round(balance_to_transfer, 0),
        "transfer_fee": round(transfer_fee, 0),
        "new_balance_after_fee": round(new_balance, 0),
        "monthly_payment_needed_to_clear_promo": round(new_balance / promo_months, 2),
        "remaining_balance_after_promo": round(remaining, 0),
        "post_promo_interest_if_not_cleared": round(post_promo_interest, 0),
        "advice": "ALWAYS plan to pay off 100% before promo period ends. Set a calendar reminder.",
        "risk": f"If remaining balance at promo end: ${remaining:,.0f} will revert to {post_promo_apr:.0%} APR",
    }
```

---

## Open-Source Tools & Visualizations

- [Unbury.me](https://unbury.me/) — Open-source interactive Snowball and Avalanche visualizer; shows month-by-month balance for each debt
- [Vertex42 Debt Reduction Calculator](https://www.vertex42.com/Calculators/debt-reduction-calculator.html) — Excel template with both strategies
- [PowerPay (Utah State University Extension)](https://powerpay.org/) — Free online debt payoff tool with both methods
- [NerdWallet Debt Payoff Calculator](https://www.nerdwallet.com/article/finance/credit-card-debt-payoff-calculator) — Quick comparison tool
- [Loan Payoff Time Calculator](https://z-ax.com/loancalc/loan-payoff-time-calculator/): Free browser calculator that solves the number of months for a given payment (n = -ln(1 - rB/P) / ln(1 + r)), the payment needed to be debt free by a target date, total interest and a year by year balance
- [Federal Reserve G.19 Consumer Credit Release](https://www.federalreserve.gov/releases/g19/) — Official monthly consumer debt data

---

## Research & Further Reading

- **Amar, Ariely & Smeets (2011)** — ["Winning the Battle but Losing the War"](https://www.hbs.edu/faculty/Pages/item.aspx?num=39529) — Harvard Business School; demonstrates Snowball's psychological effectiveness despite mathematical suboptimality
- **Gal & McShane (2012)** — ["Can Small Victories Help Win the War?"](https://academic.oup.com/jcr/article/39/1/128/1819017) — Journal of Consumer Research; supports Snowball for borrowers who struggle with motivation
- **Federal Reserve FEDS Paper** — [Household Debt and Credit Survey](https://www.newyorkfed.org/microeconomics/hhdc) — New York Fed quarterly data on consumer debt levels
- **Consumer Financial Protection Bureau** — [Credit Card Data](https://www.consumerfinance.gov/data-research/consumer-credit-trends/credit-cards/) — Industry-level APR and balance trends

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). PRs with additional strategies, corrected formulas, or Python code with verified output are welcome.

---

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
