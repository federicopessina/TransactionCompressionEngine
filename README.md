# Transaction Compression Engine

## Overview

This project processes internal portfolio-to-portfolio transfers and converts them into optimized bank account-to-bank account transfers.

In trading environments, multiple portfolios may map to the same bank account. This creates redundancy when converting internal transfers into external bank transfers. Since each bank transfer incurs a fee, the goal is to **minimize the number of resulting bank transfers while preserving correctness of final positions**.

---

## Problem Context

Traders generate daily transfers between portfolios. These portfolios are mapped to bank accounts via a separate configuration file.

However:
- Internal transfers are portfolio-based
- Bank systems require account-based transfers
- Multiple portfolios may map to the same bank account
- Bank transfers are costly

Therefore, we must:
- Convert portfolio transfers → account transfers
- Net all possible positions
- Reduce the number of final transfers as much as possible

---

## Input

The program receives two input files:

### 1. Portfolio Transfers (XML)

```xml
<Trsfs>
    <Trsf>
        <PrdId>DGKCFII</PrdId>
        <PrtflNm>DGH_Neutral_Flux</PrtflNm>
        <Qty>8.0</Qty>
        <Side>SELL</Side>
        <TrsfId>9e3ec9ef-8907-d119-a131-97cf5265d327</TrsfId>
    </Trsf>
</Trsfs>
```

### 2. Portfolio → Account Mapping (JSON)

```json
{
  "DGH_Neutral_Flux": "ACC-DGH-001",
  "DGH_Flux_Caution": "ACC-DGH-001",
  "DGH": "ACC-DGH-003"
}
```

---

## Output

```xml
<Trsfs>
    <Trsf>
        <PrdId>DGKCFII</PrdId>
        <AccFrom>ACC-DGH-001</AccFrom>
        <AccTo>ACC-DGH-003</AccTo>
        <Qty>17.0</Qty>
        <TrsfId>b31bd402-4962-4476-bcd2-ee76f2fb91be</TrsfId>
    </Trsf>
</Trsfs>
```

---

## Goal

Minimize number of bank transfers while preserving net exposure per account.

---

## Run

```bash
docker run --rm -v ~/Documents/input:/input -v ~/Documents/output:/output assignment /input/accounts.json /input/trsfs.xml /output/output_firstname.xml
```

---

## Structure

- parser.py
- optimizer.py
- exporter.py
- models.py
- main.py

---

## Key Idea

Net all portfolio flows at account level and collapse redundant transfers.
