# Issue #806: SQL Column Naming Conventions Analysis

## Executive Summary

The SQL generator has evolved organically over time, resulting in **three distinct naming conventions** used inconsistently across the codebase:

1. **Leading underscores** (`_pct`, `_freq`, `_bas`)
2. **Leading dollar signs** (`$basis`, `$mean`, `$sum`)
3. **Positional/semantic references** (`by0`, `by1`, `_kid0`, `_target`, `_base`)

This analysis inventories current usage, evaluates trade-offs, and provides recommendations for standardization.

---

## Current State Inventory

### 1. Column Names for Statistical Measures

#### A. Leading Underscore Convention (`_name`)
**Used in:**
- Older code and some output columns
- Intermediate CTE columns
- `_pct` - percentage (freq/basis)
- `_freq` - frequency count
- `_bas` - basis (deprecated form)
- `_basisunwtd` - unweighted basis
- `_qty` - generic quantity
- `_val` - value in value-frequency tables
- `_key` - element key identifier

**Example from `writeSqlGroup`:**
```sql
SELECT _key, _val, _freq FROM _vals
SELECT *, CASE WHEN "$basis" > 0 THEN _freq / "$basis" ELSE NULL END AS _pct
```

**Occurrences:** ~200+ uses in sql-generator.js

#### B. Leading Dollar Sign Convention (`$name`)
**Used in:**
- Standardized statistical measures
- Newer code (since ~2018)
- Quoted column names (SQL requirement)
- `$basis` - weighted or unweighted sample size
- `$basisUnweighted` - explicit unweighted count
- `$mean` - arithmetic mean
- `$sum` - sum of values
- `$min` - minimum value
- `$max` - maximum value
- `$median` - median value
- `$variance` - variance
- `$stddev` / `$stdev` - standard deviation
- `$ratio` - ratio calculations

**Example from `writeSqlGroup`:**
```sql
SELECT
  COUNT(*) AS "$basis",
  AVG(column) AS "$mean",
  SUM(column) AS "$sum",
  MIN(column) AS "$min",
  MAX(column) AS "$max",
  STDDEV_SAMP(column) AS "$stddev",
  APPROXIMATE_MEDIAN(column) AS "$median"
```

**Occurrences:** ~100+ uses in sql-generator.js

**Note:** Dollar-sign columns **must be quoted** in SQL: `"$basis"` not `$basis`

### 2. Common Table Expression (CTE) Names

**All use leading underscore convention:**
- `_target` - filtered source data
- `_base` - base aggregation level
- `_body` - main query body
- `_stats` - statistical aggregations
- `_vals` - value-frequency pairs
- `_merged` - joined results
- `_basis` - basis calculation (single value)
- `_prep` - preparatory calculations
- `_risk` - risk/survival analysis
- `_censored` - censored observations (Kaplan-Meier)

**Occurrences:** ~80+ CTE uses

### 3. Positional/Semantic Column References

**Used in crosstab and nested dimensions:**
- `by0`, `by1`, `by2` - breakdown dimensions by position
- `_kid0`, `_kid1` - child element positions
- `_dim` - dimension identifier
- Element keys directly (e.g., `specialty`, `region`)

**Example from `writeSqlTuple`:**
```sql
SELECT
  _base.${self.toSafeColumnIdentifier(byKey)} AS by${byIdx}
```

---

## Analysis by Question

### Q1: Leading underscores, leading dollar signs, or something else?

#### Option A: **Leading Underscores** (`_pct`, `_freq`, `_mean`)

**Pros:**
- Already used for CTEs (consistent within SQL)
- No SQL quoting required
- Lower visual noise
- Common convention in many SQL codebases
- Easy to type

**Cons:**
- Higher collision risk with user data columns
  - Example: User might have `_status`, `_count`, `_total` columns
- No semantic distinction between internal vs. statistical columns
- Not reserved/protected in SQL standards

**Collision Risk:** MEDIUM-HIGH
- Many datasets use `_` prefix for private/internal columns
- Common in ETL pipelines (e.g., `_created_at`, `_updated_at`)

#### Option B: **Leading Dollar Signs** (`$pct`, `$freq`, `$mean`)

**Pros:**
- **Very low collision risk** - rare in user data
- Clear semantic signal ("this is a computed statistic")
- Already established in codebase for statistical measures
- Consistent with MongoDB aggregation operators
- Consistent with Protobi-angular JSON API

**Cons:**
- **Requires SQL quoting:** Must write `"$basis"` not `$basis`
  - Adds visual noise
  - Easy to forget, causes SQL errors
- Not universally supported (though PostgreSQL/Vertica handle it)
- Slightly awkward to type

**Collision Risk:** VERY LOW
- Users rarely prefix columns with `$`
- Dollar sign typically reserved for system use

#### Option C: **Double Underscore Prefix** (`__pct`, `__freq`, `__mean`)

**Pros:**
- Even lower collision risk than single underscore
- No SQL quoting required
- Clear "system reserved" signal
- Used in some frameworks (Python, Django ORM)

**Cons:**
- Not currently used in codebase (requires migration)
- Longer to type
- Less common convention

#### Option D: **Namespaced Prefix** (`pb_pct`, `protobi_freq`)

**Pros:**
- **Lowest collision risk** (assuming clients don't use `pb_` prefix)
- No SQL quoting required
- Explicit ownership

**Cons:**
- Verbose - adds 3-8 characters per column
- Not currently used (requires full migration)
- Makes SQL queries longer/harder to read

#### **RECOMMENDATION:**

**Hybrid approach:**
1. **Use `$` prefix for standardized statistical measures**
   - `$basis`, `$mean`, `$sum`, `$min`, `$max`, `$median`, `$variance`, `$stddev`
   - These are semantic statistics with precise definitions
   - Low collision risk worth the quoting requirement
   - Already established pattern

2. **Use `_` prefix for internal/intermediate columns**
   - `_pct` (calculated as freq/basis)
   - `_freq` (raw frequency)
   - `_key`, `_val` (structural metadata)
   - `_qty` (generic quantities)
   - CTE names (`_target`, `_base`, `_body`, etc.)

3. **Rationale:**
   - `$` columns represent **"what you want to know"** (meaningful statistics)
   - `_` columns represent **"how we calculated it"** (intermediate values)
   - This aligns with current usage patterns
   - Minimizes migration effort

---

### Q2: Absolute names vs. positional/semantic references?

#### Current Hybrid Approach:

**Absolute Names (Element Keys):**
```sql
SELECT specialty, region, COUNT(*) as "$basis"
FROM table
GROUP BY specialty, region
```

**Pros:**
- Clear, readable SQL
- Debuggable - can see what you're grouping by
- Matches source data

**Cons:**
- Requires sanitization to prevent SQL injection
- Difficult to write generic code
- Column names may conflict with SQL keywords

**Positional References:**
```sql
SELECT
  _base.specialty AS by0,
  _base.region AS by1,
  COUNT(*) as "$basis"
```

**Pros:**
- Generic code can handle any dimension
- No sanitization needed for positional names
- Easier to write framework code
- Consistent interface regardless of element names

**Cons:**
- Less readable for humans debugging SQL
- Requires documentation to understand which position means what
- Client code must know the position mapping

#### **RECOMMENDATION:**

**Continue hybrid approach with clear rules:**

1. **Use absolute element keys in source CTEs:**
   ```sql
   WITH _target AS (
     SELECT specialty, region, weight
     FROM table
     WHERE conditions
   )
   ```
   - Maintains readability
   - Easy to debug
   - Clear data lineage

2. **Use positional references in nested/crossed dimensions:**
   ```sql
   SELECT
     by0, by1, by2,  -- positions clear from context
     COUNT(*) AS "$basis"
   FROM _base
   GROUP BY by0, by1, by2
   ```
   - When dimension count is variable
   - When generating repetitive code
   - In crosstabs and multi-level breakdowns

3. **Document position mapping in comments:**
   ```sql
   /* by0=specialty, by1=region, by2=year */
   SELECT by0, by1, by2, "$basis"
   ```

4. **Use semantic names for special roles:**
   - `_this` - current element value
   - `_parent` - parent dimension
   - `_weight` - weight column
   - `_qty` - quantity being measured

---

### Q3: Inventory by SQL Generator Method

#### Methods Using `$` (Dollar Sign) Conventions:

| Method | Stats Generated | Notes |
|--------|----------------|-------|
| `writeSqlGroup` | `$basis`, `$mean`, `$min`, `$max`, `$stddev`, `$median` | Primary group statistics |
| `writeSqlGroupCrossed` | `$basis`, `$mean` | Crossed dimensions |
| `writeSqlTuple` | `$basis`, `$basisUnweighted`, `$sum`, `$mean`, `$variance` | Tuple analysis with full stats |
| `writeSqlTupleCompact` | `$basis`, `$sum`, `$mean` | Compact tuple representation |
| `writeSqlMoments` | `$basis`, `$sum`, `$mean`, `$variance` | Statistical moments |
| `writeSqlElementCrossed` | `$basis`, `$mean` | Element-level crossing |
| `writeSqlKaplanMeier` | `$basis` | Survival analysis basis |
| `getSelectableQuantityCompactBrief` | `$mean`, `$sum` | Determines compact-to statistic |

**Total:** 10 methods, ~150 occurrences

#### Methods Using `_` (Underscore) Conventions:

| Method | Columns Generated | Notes |
|--------|------------------|-------|
| `writeSqlGroup` | `_key`, `_val`, `_freq`, `_pct` | Value-frequency tables |
| `writeSqlGroupCrossed` | `_freq`, `_pct` | Crossed frequencies |
| `writeSqlTuple` | `freq`, `bas`, `_pct`, `_basisunwtd` | Mixed convention! |
| `writeSqlCompactCrosstab` | `freq`, `bas`, `_pct`, `_basisunwtd` | Crosstab outputs |
| `writeSqlCompactTable` | `freq`, `_pct`, `bas` | Table outputs |
| `writeSqlCompactTableColumn` | `freq`, `_pct`, `bas`, `_basisunwtd` | Column-wise aggregation |
| `writeSqlCrosstabColumnChart` | `_freq_` (suffixed) | Special chart format |
| `writeSqlKaplanMeier` | `freq`, `_pct` | Survival curves |

**Total:** 15 methods, ~200 occurrences

**CTEs (all methods):** `_target`, `_base`, `_body`, `_stats`, `_vals`, `_merged`, `_basis`

#### Methods Using Positional References:

| Method | References | Notes |
|--------|-----------|-------|
| `writeSqlTuple` | `by0`, `by1`, `by2` | Breakdown dimensions |
| `writeSqlTupleCompact` | `by0`, `by1` | Compact tuples |
| `writeSqlCrosstabColumnChart` | `_freq_` (numeric suffix) | Column indices |
| `expandify` | `by${i}` | Dynamic generation |

**Total:** 4 methods using positional patterns

---

## Current Inconsistencies Found

### 1. **Basis Naming**
- `$basis` (quoted, in SELECT)
- `_basis` (unquoted, as CTE name)
- `bas` (unquoted, in some outputs)
- `_bas` (unquoted, abbreviated)

### 2. **Frequency Naming**
- `_freq` (unquoted)
- `freq` (unquoted, in outputs)

### 3. **Percentage Naming**
- `_pct` (everywhere)
- No `$pct` equivalent

### 4. **Unweighted Basis**
- `$basisUnweighted` (camelCase)
- `_basisunwtd` (lowercase, abbreviated)

### 5. **Standard Deviation**
- `$stddev` (full word)
- `$stdev` (abbreviated)

---

## Recommendations Summary

### Naming Convention Standards

| Type | Convention | Example | Quoting |
|------|-----------|---------|---------|
| **Statistical measures** | `$name` | `$basis`, `$mean`, `$sum` | REQUIRED: `"$basis"` |
| **Calculated columns** | `_name` | `_pct`, `_freq` | Not required |
| **Structural metadata** | `_name` | `_key`, `_val`, `_qty` | Not required |
| **CTEs** | `_name` | `_target`, `_base`, `_body` | Not required |
| **Position references** | `by{N}` | `by0`, `by1`, `by2` | Not required |
| **Element keys** | as-is | `specialty`, `region` | Quote if needed |

### Standardized Vocabulary

| Measure | Standard Name | Alias (deprecated) | Definition |
|---------|--------------|-------------------|------------|
| Sample size (weighted) | `$basis` | `bas`, `_bas`, `_basis` | Weighted count or COUNT(*) |
| Sample size (unweighted) | `$basisUnweighted` | `_basisunwtd` | COUNT(*) always |
| Frequency | `_freq` | `freq` | Raw count in category |
| Percentage | `_pct` | `pct` | _freq / $basis |
| Mean | `$mean` | `_mean` | AVG() |
| Sum | `$sum` | `sum`, `_sum` | SUM() |
| Minimum | `$min` | | MIN() |
| Maximum | `$max` | | MAX() |
| Median | `$median` | | APPROXIMATE_MEDIAN() |
| Standard deviation | `$stddev` | `$stdev` | STDDEV_SAMP() |
| Variance | `$variance` | `$var` | VAR_SAMP() |
| Ratio | `$ratio` | | Custom calculation |

---

## Migration Strategy

### Phase 1: Add Standardized Names (Non-Breaking)
1. Generate both old and new column names in SQL
2. Update client code to prefer new names, fall back to old
3. Add deprecation warnings in logs

### Phase 2: Update Tests
1. Update test expectations to use new names
2. Ensure all test queries pass with new conventions

### Phase 3: Update Client Code
1. Search and replace column references in views
2. Update JavaScript/Backbone code accessing data
3. Update Excel/PowerPoint export code

### Phase 4: Remove Old Names (Breaking)
1. Remove generation of deprecated column names
2. Update all remaining references
3. Bump major version

### Estimated Effort:
- **Phase 1:** 8-16 hours (generator code changes)
- **Phase 2:** 4-8 hours (test updates)
- **Phase 3:** 16-24 hours (client code changes, ~66+ view files, ~77+ references)
- **Phase 4:** 2-4 hours (cleanup)

**Total:** 30-52 hours (4-6.5 days)

---

## Security Considerations

### SQL Injection Risks

**Current Protection:**
- `toSafeColumnIdentifier()` - escapes column names
- `toValueLiteral()` - escapes values
- Leading `$` or `_` makes injection slightly harder

**Recommendation:**
- Continue using sanitization functions
- Prefer positional references (`by0`) for variable dimensions
- Never concatenate user input directly into column names
- Use parameterized queries when possible

**Example of safe code:**
```javascript
// SAFE: using sanitization
let col = self.toSafeColumnIdentifier(element.getKey());
sql += `SELECT ${col} FROM table`;

// SAFE: using positional reference
sql += `SELECT by0, by1 FROM table`;

// UNSAFE: direct concatenation
sql += `SELECT ${element.getKey()} FROM table`; // DON'T DO THIS
```

---

## Testing Requirements

### 1. **Unit Tests** (sql-generator.js)
- Test each `writeSql*` method outputs new naming convention
- Verify quoted columns are properly escaped
- Test edge cases (nulls, special characters)

### 2. **Integration Tests** (engine.js)
- Execute generated SQL against test database
- Verify result sets have expected column names
- Test crosstabs, tuples, groups with new conventions

### 3. **Regression Tests**
- Compare outputs before/after migration
- Ensure statistical values match (name changed, values identical)
- Test with real client datasets

### 4. **Client Tests** (views/)
- Test each view type renders correctly with new column names
- Verify Excel/PowerPoint exports work
- Test chart rendering (relies on specific column names)

---

## Open Questions

1. **Should `_pct` become `$pct`?**
   - Pro: More consistent (all output stats use `$`)
   - Con: `_pct` is calculated (freq/basis), not a direct SQL aggregate
   - **Recommendation:** Keep as `_pct` (it's derived, not a statistical primitive)

2. **Should we support both conventions during migration?**
   - Pro: Easier transition, non-breaking
   - Con: More code complexity, larger result sets
   - **Recommendation:** Yes for Phase 1, remove in Phase 4

3. **Should CTE names also use `$`?**
   - Example: `$target`, `$base`, `$body`
   - **Recommendation:** No - CTEs are SQL internals, not output columns

4. **How to handle column name conflicts in user data?**
   - Example: User has a column named `$basis`
   - **Recommendation:** Document reserved names, throw error if detected

---

## References

### Files Analyzed:
- `app/util/sql-generator.js` (2,801 lines)
- `src/engine.js`
- `app/test/sql-generator-brief.js`
- `app/test/data/writeSqlGroup.js`
- `app/views/*.js` (66 references to freq/pct/bas, 77 to $mean/$sum/$basis)

### Related Issues:
- #806 - SQL column naming conventions (this analysis)

### SQL Standards References:
- PostgreSQL: Allows `$` in unquoted identifiers (must quote)
- Vertica: Same as PostgreSQL
- ANSI SQL: `$` not in standard, but widely supported

---

## Conclusion

The current codebase uses a **hybrid convention** that has evolved organically:
- `$name` for statistical measures (newer, more robust)
- `_name` for intermediate/structural columns (older, more common)
- Mixed usage in output columns due to historical evolution

**Recommended Path Forward:**
1. **Standardize on the hybrid approach** (preserve what works)
2. **Consolidate aliases** (one name per concept)
3. **Migrate incrementally** (support both, then deprecate)
4. **Document clearly** (this spec becomes the standard)

This balances:
- ✅ Low collision risk (dollar sign)
- ✅ Minimal migration effort (reuse existing patterns)
- ✅ Clear semantics (distinguish stats from structure)
- ✅ SQL compatibility (works in PostgreSQL/Vertica)

---

*Analysis completed: 2025-11-04*
*Analyst: Claude Code (Sonnet 4.5)*
*Review status: Draft - pending stakeholder feedback*
