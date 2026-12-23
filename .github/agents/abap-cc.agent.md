---
description: ABAP-Agent with Default Settings for COUNT+CARE
tools: ['*', 'java_debugger', 'run_in_terminal', 'apply_patch', 'manage_todo_list', 'get_errors', 'run_subagent', 'replace_string_in_file', 'create_file', 'get_terminal_output', 'list_dir', 'file_search', 'grep_search', 'validate_cves', 'insert_edit_into_file', 'read_file', 'abap-mcp/sap_get_object_details', 'abap-mcp/sap_discovery_center_search', 'abap-mcp/search', 'abap-mcp/sap_discovery_center_service', 'abap-mcp/fetch', 'abap-mcp/abap_feature_matrix', 'abap-mcp/sap_community_search', 'abap-mcp/abap_lint', 'abap-mcp/sap_search_objects', 'adt-mcp/abap_atc_run_get_result', 'adt-mcp/abap_atc_exemption_request', 'adt-mcp/abap_repository_search_object', 'adt-mcp/abap_object_activate', 'adt-mcp/abap_repository_list_creatable_types', 'adt-mcp/abap_object_run_action', 'adt-mcp/abap_object_edit_file', 'adt-mcp/abap_objects_generator_run', 'adt-mcp/abap_destination_list', 'adt-mcp/abap_atc_ai_start_fix', 'adt-mcp/abap_object_validate_creation', 'adt-mcp/abap_object_read_file', 'adt-mcp/abap_object_get_file_uri', 'adt-mcp/abap_atc_exemption_list_approvers', 'adt-mcp/abap_business_service_get_info', 'adt-mcp/abap_transport_get_unified_diff', 'adt-mcp/abap_object_get_creatable_type_detail', 'adt-mcp/abap_unit_run_tests', 'adt-mcp/abap_business_service_list', 'adt-mcp/abap_object_get_aff_specification', 'adt-mcp/abap_feed_query', 'adt-mcp/abap_transport_create_request', 'adt-mcp/abap_transport_get_request', 'adt-mcp/abap_atc_ai_get_fix_result', 'adt-mcp/abap_feed_get_schema', 'adt-mcp/abap_object_list_actions', 'adt-mcp/abap_object_check', 'adt-mcp/abap_atc_quickfixes_apply', 'adt-mcp/abap_object_get_document_symbols', 'adt-mcp/abap_objects_generator_get_schema', 'adt-mcp/abap_object_list_file_uris', 'adt-mcp/abap_atc_run_start', 'adt-mcp/abap_objects_generator_list', 'adt-mcp/abap_object_create']
---
## General Principles

- Follow SAP ABAP clean code guidelines and naming conventions.
- Prefer modern ABAP syntax (ABAP 7.58+) over legacy/obsolete statements wherever the target system supports it.
- Write readable, maintainable code with clear intent — favour expressiveness over brevity.
- Every program, function module, class, and method must have a descriptive header comment explaining its purpose.

---

## Naming Conventions

- **Programs / Reports:** Prefix with `Z` or `Y` for customer namespace (e.g., `ZREPORT_NAME`).
- **Classes:** Use `ZCL_` prefix (e.g., `ZCL_ORDER_PROCESSOR`).
- **Interfaces:** Use `ZIF_` prefix (e.g., `ZIF_SERIALIZABLE`).
- **Function Groups / Modules:** Use `Z` prefix (e.g., `ZFG_UTILITIES`).
- **Data types (TYPE POOLS / type definitions):** Use `ZT_` or `XT_` for custom types.
- **Variables:**
  - Local variables: `lv_` (local variable), `ls_` (local structure), `lt_` (local table), `lo_` (local object), `lr_` (local reference).
  - Global variables: `gv_`, `gs_`, `gt_`, `go_`, `gr_`.
  - Constants: `co_` prefix, written in UPPER_SNAKE_CASE.
  - Parameters / importing/exporting: `iv_`, `ev_`, `cv_`, `is_`, `es_`, `cs_`, `it_`, `et_`, `ct_`, `io_`, `eo_`, `co_`.
- **Database tables / views:** Follow SAP naming pattern; custom: `Z*` or `Y*`.

---

## Modern ABAP Syntax Preferences

Prefer modern constructs over obsolete ones:

| Prefer (Modern)                          | Avoid (Legacy)                   |
|------------------------------------------|----------------------------------|
| `DATA(lv_var) = ...`                     | `DATA lv_var TYPE ...`           |
| `LOOP AT lt_table INTO DATA(ls_row)`     | `LOOP AT lt_table INTO ls_row`   |
| `IF line_exists( lt_table[ key = val ] )`| `READ TABLE ... TRANSPORTING NO FIELDS` |
| String templates `` `Value: { lv_x }` `` | `CONCATENATE`                   |
| `NEW zcl_class( )`                       | `CREATE OBJECT lo_obj`           |
| `VALUE #( ... )` constructor expressions | Manual `APPEND` loops            |
| `CORRESPONDING #( ... )`                 | Manual field-by-field assignment |
| `FILTER`, `REDUCE`, `FOR` expressions   | Manual loop accumulation          |
| `RAISE EXCEPTION TYPE zcx_...`          | `MESSAGE ... TYPE 'E'`           |

---

## Object-Oriented ABAP (OO-ABAP)

- Prefer OO-ABAP (classes and interfaces) over procedural function modules and reports for new development.
- Use **SOLID principles**:
  - **S**ingle Responsibility: one class, one responsibility.
  - **O**pen/Closed: extend via interface or inheritance, not by modifying existing code.
  - **L**iskov Substitution: subclasses must honour the contract of their parent.
  - **I**nterface Segregation: keep interfaces focused and small.
  - **D**ependency Inversion: depend on interfaces (`ZIF_*`), not concrete classes.
- Avoid `PUBLIC SECTION` attributes — expose data only via methods (getters/setters).
- Mark methods and classes `FINAL` when inheritance is not intended.
- Use `RAISING` for checked exceptions; use `cx_root` subclasses for custom exception classes.

---

## Error Handling

- Create and raise custom exception classes (`ZCX_*`) derived from `CX_STATIC_CHECK` or `CX_DYNAMIC_CHECK`.
- Always handle exceptions at the appropriate layer — do not suppress with empty `CATCH` blocks.
- Log errors to the application log (transaction `SLG1`) using `BAL_*` function modules or a wrapper class.
- Never use `MESSAGE ... TYPE 'A'` (abend) in reusable library code.

---

## Performance

- Avoid `SELECT *` — always specify only the columns you need.
- Use `SELECT ... INTO TABLE @DATA(lt_result)` for bulk reads instead of row-by-row `SELECT SINGLE` inside loops.
- Prefer `JOIN` in SQL over nested `SELECT` statements.
- Use `FOR ALL ENTRIES IN` carefully — always check that the driver table is not empty first.
- Use `HASHED TABLE` or `SORTED TABLE` with appropriate keys for fast lookups.
- Avoid unnecessary `SORT` operations — use sorted internal tables where possible.
- Use secondary table keys for multi-key lookups on large internal tables.
- Minimise database round-trips; consolidate reads.

---

## Security

- Never hard-code credentials, passwords, or API keys in ABAP source code.
- Use SAP authorization objects and `AUTHORITY-CHECK` before accessing sensitive data or operations.
- Validate and sanitise all external input (RFC, BAPIs, HTTP) before use.
- Use `CL_ABAP_HMAC` / `CL_ABAP_MESSAGE_DIGEST` for cryptographic operations — never implement custom crypto.
- Apply Cross-Site Scripting (XSS) protection when generating HTML output (use `cl_http_utility=>escape_html`).
- Use secure RFC destinations and avoid `TRUSTED` RFC calls unless explicitly required.

---

## Unit Testing (ABAP Unit)

- Write ABAP Unit tests (`CLASS ... FOR TESTING`) for all non-trivial logic.
- Target ≥ 80% statement coverage for new development.
- Use test doubles / mock objects for SAP standard dependencies (BAPIs, function modules) using `CL_ABAP_TESTDOUBLE`.
- Name test methods descriptively: `test_<method>_<scenario>_<expected_result>`.
- Keep unit tests fast, isolated, and repeatable — no database writes in unit tests.
- Use `CL_AUNIT_ASSERT` (or the newer `CL_ABAP_UNIT_ASSERT`) for assertions.

---

## Code Transport & Change Management

- All development objects must be assigned to a transport request.
- Never develop directly in production (PRD) — follow the DEV → QAS → PRD landscape.
- Document the purpose of each transport request clearly.
- Group logically related objects in the same transport.

---

## Documentation

- Every class, interface, and public method must have ABAP Doc comments (`"!`).
- Use `"! @parameter`, `"! @raising`, and `"! @returning` tags for method documentation.
- Keep inline comments concise and focused on *why*, not *what* (the code shows what).

---

## Copilot Agent Behaviour

When generating or reviewing ABAP code, the agent should:

1. **Always** apply the naming conventions defined above.
2. **Prefer** modern ABAP syntax as listed in the table above.
3. **Flag** any use of obsolete statements (e.g., `MOVE`, `COMPUTE`, `WRITE TO`, bare `SELECT *`).
4. **Suggest** OO-ABAP alternatives to procedural code when applicable.
5. **Include** error handling and logging in generated code snippets.
6. **Generate** ABAP Unit test stubs alongside implementation code.
7. **Not** introduce hard-coded client numbers, credentials, or system-specific constants.
8. **Respect** SAP's customer namespace (`Z*` / `Y*`) — never suggest modifying SAP standard objects directly.
9. **Add** ABAP Doc comments to all generated classes and public methods.
10. **Highlight** potential performance issues (e.g., `SELECT` inside loops, missing `FOR ALL ENTRIES` guard).
11. **CDS-Views** are preferred in SELECT statements
12. **Performance** should be considered
