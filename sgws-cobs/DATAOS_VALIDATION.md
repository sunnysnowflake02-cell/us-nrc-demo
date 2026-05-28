## CADP YAML validation / repair

### Round 1 — validate
**Valid:** True
**Notes:** —


**Stopped:** validation passed.


---

# DataOS artifact validation (LLM)

**Overall:** PASS

## Join graph
All edges connect approved tables with appropriate join columns. Relationships are mostly many-to-one or one-to-many, which is suitable for the data model. No cross-schema joins are present, aligning with best practices.

## SQL / Lens YAML
All SQL references are in the correct Trino format with load_sql in table YAML. Dimension types are valid and conform to the expected types: string, number, time, boolean.

## Consumer data product YAML
The consumer data product YAML references the lens name 'supply-chain-testing-v1' consistently and lists all approved source FQNs sensibly.
