
# SQL Performance Engineering

**SQL SERVER · T-SQL · QUERY OPTIMIZATION · PERFORMANCE VALIDATION**

> Performance optimization is not just about making queries faster. It is about improving efficiency without compromising correctness.

## 01 / Overview

SQL performance engineering involves identifying bottlenecks, understanding execution plans, improving query structures, and validating that optimized implementations produce equivalent results.

My approach focuses on three priorities:

- **Correctness:** Preserve the expected output.
- **Efficiency:** Reduce unnecessary database work.
- **Reproducibility:** Make improvements measurable and verifiable.

## 02 / Optimization Workflow

1. **Understand the requirement** — Identify expected results, filters, keys, and business rules.
2. **Establish a baseline** — Record execution time, logical reads, and execution plans.
3. **Identify bottlenecks** — Examine scans, joins, sorting operations, repeated calculations, and cardinality estimates.
4. **Form an optimization hypothesis** — Choose one measurable improvement.
5. **Implement and validate** — Compare complete result sets, including duplicate rows.
6. **Benchmark** — Execute repeated tests under comparable conditions.
7. **Document** — Record results, limitations, trade-offs, and rollback considerations.

## 03 / Query Optimization Example

### Baseline: Non-SARGable Predicate

```sql
DECLARE @TargetDate DATE = '2026-01-15';

SELECT
    order_id,
    customer_id,
    order_date
FROM dbo.synthetic_orders
WHERE CONVERT(DATE, order_date) = @TargetDate;
```

Applying a conversion to an indexed column can limit the optimizer's ability to use an efficient range seek.

### Optimized: Range Predicate

```sql
DECLARE @TargetDate DATE = '2026-01-15';

SELECT
    order_id,
    customer_id,
    order_date
FROM dbo.synthetic_orders
WHERE order_date >= @TargetDate
  AND order_date < DATEADD(DAY, 1, @TargetDate);
```

The second implementation uses a half-open date range that can support more efficient index access.

**Important:** Actual performance depends on indexes, data distribution, statistics, and execution plans. The rewritten query must be tested rather than assumed to be faster.

## 04 / Performance Measurement

SQL Server provides useful diagnostic commands:

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

-- Execute the query being evaluated.

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

Key observations include:

- Logical and physical reads.
- CPU and elapsed time.
- Estimated versus actual row counts.
- Index seeks and scans.
- Sorts, spills, and expensive operators.
- Execution variability across repeated runs.

## 05 / Data Integrity Validation

Matching row counts or aggregate totals does not prove complete result equivalence.

Reliable validation should compare:

- Column values and data types.
- NULL handling.
- Duplicate-row multiplicity.
- Missing and unexpected records.
- Date boundaries.
- Ordering where explicitly required.

Results should be compared as multisets when duplicate rows are meaningful.

## 06 / Engineering Checklist

- [ ] Expected results documented.
- [ ] Baseline established.
- [ ] Execution plan reviewed.
- [ ] Optimization hypothesis recorded.
- [ ] Full result equivalence verified.
- [ ] Repeated performance measurements captured.
- [ ] Environmental limitations documented.
- [ ] Rollback approach identified.

## 07 / Practical Laboratory

### SQL Performance Lab

[Explore the complete project on GitHub →](https://github.com/Dicureck/sql-performance-lab)

The repository includes:

- Original synthetic datasets.
- Baseline and optimized T-SQL queries.
- Python-based result validation.
- Reproducible benchmark tooling.
- Automated tests.
- Architecture and methodology documentation.

**Validation status:** Offline checks are documented. Real SQL Server runtime benchmarks and integration validation must be performed before reporting measured improvements.

---

## Engineering Notes

A faster query is not necessarily a better query if it changes the expected result.

**Correctness comes first. Performance follows evidence.**

All examples are independent technical demonstrations using fictional data.

---

[← Wiki Home](Home) · [Engineering Portfolio](https://dicureck.github.io/) · [SQL Performance Lab](https://github.com/Dicureck/sql-performance-lab)

*Melissa Castro · Engineering Knowledge Base*
