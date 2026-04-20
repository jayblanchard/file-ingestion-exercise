# File Ingestion Exercise

## Context

Sometimes you’re handed a file and told, “we need something useful out of this.”

That’s the exercise.

You’ll be given a CSV representing activity over time. The goal is to read it in, make sense of it, and produce a couple of outputs that someone else could actually use.

One note up front: the data may not be perfect. Assume there are a few rough edges. Handle that in a way that makes sense to you, and document any assumptions you make along the way.

---

## The Input

You’ll receive a CSV with the following fields:

- `timestamp` (usually in the format `YYYY-MM-DD HH:mm`)
- `customer_id`
- `amount_cents`
- `service_category`

You’ll see categories like:

- utilities  
- dining  
- transit  
- subscriptions  

…but don’t assume that’s a fixed list.

---

## What to Produce

From that single input file, generate two separate CSV files.

### 1. Prime Amount Transactions

Pull out any row where `amount_cents` is a prime number.

The output should include:

- `timestamp` formatted as `YYYYMMDDHHmm`
- `customer_id`
- `amount_cents`

---

### 2. Daily Totals by Category

For each day, calculate the total `amount_cents` per `service_category`.

The output should include:

- `service_category`
- `date` formatted as `MM/DD/YYYY`
- total `amount_cents` for that category on that date

---

## How to Run It

Your solution should be runnable from the command line.

For example:

`[your runner] process_activity INPUT_FILE --prime-output=FILENAME --category-output=FILENAME`

Replace `[your runner]` with whatever makes sense for the language or approach you choose.

---

## Verification

Please make it straightforward to verify both the implementation and the generated outputs.

Include:

- automated tests for the core logic
- instructions for running those tests
- instructions for running the program
- enough detail to confirm the output files are correct for the provided sample input

Please also document any assumptions you make, especially around malformed or invalid records.

---

## What We Care About

A few things we’ll be looking for:

- Does it work?
- Is it easy to follow?
- How did you approach testing?
- Can the outputs be validated easily?
- Would you feel comfortable putting something like this into production?

Include:
- instructions for running your code
- instructions for running tests
- anything you think helps explain your approach

---

## Sample Data

A sample input file is included.

---

## If You Try This

If you work through this exercise, I’d be interested in how you approached it.

A few things I’m curious about:

- Where did you start?
- What tools or languages did you choose, and why?
- How did you handle imperfect or invalid data?
- What tradeoffs did you make?

There’s no “right” answer here. I’m more interested in your thinking than the final solution. 
