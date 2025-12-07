# Implementation Plan: `--since` Parameter for gh2md

## Overview

Add a `--since` parameter to filter issues/PRs that have been updated since a given date. This enables incremental updates to existing exports.

## Requirements Summary

- **Filter logic**: Include issues/PRs where `updatedAt >= since`
- **Date formats**: ISO 8601 (`2024-01-15`, `2024-01-15T10:30:00Z`) and relative (`7d`, `2w`, `1m`)
- **Mode restriction**: `--since` requires `--multiple-files` mode
- **Update behavior**: Full overwrite of individual issue files
- **Comments**: Include ALL comments for fetched issues (complete file refresh)
- **Pagination optimization**: Order by `UPDATED_AT DESC`, use smaller batches, stop early

---

## Implementation Steps

### 1. Add `--since` CLI argument
**File**: `src/gh2md/gh2md.py` (in `parse_args()`, ~line 102)

```python
parser.add_argument(
    "--since",
    help="Only fetch issues/PRs updated since this date. Accepts ISO 8601 (2024-01-15) or relative (7d, 2w, 1m). Requires --multiple-files.",
    type=str,
    action="store",
    dest="since",
    default=None,
)
```

### 2. Create date parsing utility function
**File**: `src/gh2md/gh2md.py` (new function, ~line 175)

```python
def parse_since_argument(since_str: str) -> datetime.datetime:
    """
    Parse a since argument string into a datetime.

    Supports:
    - ISO 8601: "2024-01-15", "2024-01-15T10:30:00Z"
    - Relative: "7d" (days), "2w" (weeks), "1m" (months), "1y" (years)
    """
```

- Use regex to detect relative format (`^\d+[dwmyDWMY]$`)
- For relative: calculate offset from `datetime.now()`
- For ISO 8601: use existing `dateutil_parse()`
- Return timezone-aware datetime (UTC)

### 3. Add `updated_at` field to `GithubIssue` dataclass
**File**: `src/gh2md/gh2md.py` (line ~70)

```python
@dataclass
class GithubIssue:
    ...
    created_at: datetime.datetime
    updated_at: datetime.datetime  # NEW
    url: str
```

### 4. Add `updatedAt` to GraphQL queries
**File**: `src/gh2md/gh2md.py` (in `GithubAPI._REPO_QUERY`)

Add `updatedAt` field to both issues and pullRequests node selections (around lines 217 and 266):

```graphql
nodes {
    id
    number
    url
    title
    body
    state
    createdAt
    updatedAt  # NEW
    author { ... }
    ...
}
```

### 5. Modify `GithubAPI` for `--since` support

#### 5a. Add `since` parameter to `_fetch_repo()`
**File**: `src/gh2md/gh2md.py` (line ~422)

```python
def _fetch_repo(
    self,
    owner: str,
    repo: str,
    include_issues: bool,
    include_closed_issues: bool,
    include_prs: bool,
    include_closed_prs: bool,
    since: Optional[datetime.datetime] = None,  # NEW
) -> Dict[str, Any]:
```

#### 5b. Implement optimized pagination when `since` is set

When `since` is provided:
1. Change `orderBy` to `{ field: UPDATED_AT, direction: DESC }`
2. Use smaller page size (10 instead of 100)
3. After each page, check if ALL items have `updatedAt < since`
4. If so, stop pagination (all remaining items are older)
5. Filter out items with `updatedAt < since` from results

This requires modifying the query to accept dynamic ordering, or having a separate query variant.

**Approach**: Add a variable for the order field:
```graphql
orderBy: { field: $issueOrderField, direction: DESC }
```

Or simpler: do client-side filtering and early termination without changing the query order (less efficient but simpler).

**Recommended**: Modify query to use `UPDATED_AT` ordering when `since` is set.

#### 5c. Add early termination logic

In the pagination loop (~line 463):
```python
# After fetching a page, check for early termination
if since:
    issues_nodes = data["data"]["repository"]["issues"]["nodes"]
    pr_nodes = data["data"]["repository"]["pullRequests"]["nodes"]

    # Filter out items older than since
    # Check if we can stop (all items in page are older than since)
    all_issues_old = all(
        dateutil_parse(i["updatedAt"]) < since for i in issues_nodes
    ) if issues_nodes else True
    all_prs_old = all(
        dateutil_parse(p["updatedAt"]) < since for p in pr_nodes
    ) if pr_nodes else True

    if all_issues_old:
        has_issue_page = False
    if all_prs_old:
        has_pr_page = False
```

### 6. Update `_parse_issue_or_pull_request()`
**File**: `src/gh2md/gh2md.py` (line ~627)

Parse the new `updatedAt` field:
```python
return GithubIssue(
    ...
    created_at=dateutil_parse(i["createdAt"]),
    updated_at=dateutil_parse(i["updatedAt"]),  # NEW
    ...
)
```

### 7. Update `fetch_and_decode_repository()`
**File**: `src/gh2md/gh2md.py` (line ~569)

- Add `since` parameter to method signature
- Pass `since` to `_fetch_repo()`
- Filter results: only include issues where `updated_at >= since`

```python
def fetch_and_decode_repository(
    self,
    repo_name: str,
    include_issues: bool,
    include_prs: bool,
    include_closed_issues: bool,
    include_closed_prs: bool,
    since: Optional[datetime.datetime] = None,  # NEW
) -> GithubRepo:
```

### 8. Update `main()` function
**File**: `src/gh2md/gh2md.py` (line ~861)

#### 8a. Validate `--since` requires `--multiple-files`
```python
if args.since and not args.use_multiple_files:
    print("Error: --since requires --multiple-files mode")
    sys.exit(1)
```

#### 8b. Parse the since argument
```python
since_dt = None
if args.since:
    since_dt = parse_since_argument(args.since)
    logger.info(f"Filtering for items updated since: {since_dt.isoformat()}")
```

#### 8c. Modify directory check for `--since`
Currently (lines 866-870), it errors if directory has files. When using `--since`, allow existing files:

```python
if args.use_multiple_files:
    if os.path.exists(args.output_path):
        if len(os.listdir(args.output_path)) and not args.since:
            raise RuntimeError(
                f"Output directory already exists and has files in it: {args.output_path}"
            )
    else:
        logger.info(f"Creating output directory: {args.output_path}")
        os.makedirs(args.output_path, exist_ok=True)
```

#### 8d. Pass `since` to fetch method
```python
repo = gh.fetch_and_decode_repository(
    args.repo,
    include_closed_prs=args.include_closed_prs,
    include_closed_issues=args.include_closed_issues,
    include_prs=args.include_prs,
    include_issues=args.include_issues,
    since=since_dt,  # NEW
)
```

---

## Files Modified

| File | Changes |
|------|---------|
| `src/gh2md/gh2md.py` | All changes listed above |

---

## Testing Plan

1. **Unit test for `parse_since_argument()`**:
   - ISO 8601 dates
   - Relative dates (d, w, m, y)
   - Invalid formats (should raise error)

2. **Integration tests**:
   - `--since` without `--multiple-files` should error
   - `--since` with existing output directory should work
   - Verify only updated issues are fetched
   - Verify early pagination termination works

3. **Manual testing**:
   - Run against a real repo with `--since=7d`
   - Verify correct issues are exported
   - Run again to confirm files are overwritten correctly

---

## Edge Cases to Handle

1. **No issues match `--since`**: Should complete without error, log message
2. **Timezone handling**: Ensure consistent UTC comparison
3. **Invalid date format**: Clear error message
4. **Empty relative value**: e.g., "d" without number - error

---

## Future Considerations (Out of Scope)

- Single-file mode support (would require markdown parsing)
- Automatic state tracking (`--since=last`)
- Incremental comment appending
