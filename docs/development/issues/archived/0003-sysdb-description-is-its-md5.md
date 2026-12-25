# 0003 — sysdb: an apt package's description is its MD5 sum, not its text

- **Status:** **CLOSED — fixed in nous 1.7.6** (`Description-md5` is skipped)
- **Filed:** 2026-12-25 · **Closed:** 2026-12-25 (nous 1.7.6)
- **Since:** nous 1.5.3, which began to read `Description-<lang>`
- **Severity:** Low. Only the description is wrong: version, size, dependencies and
  checksum come from lines of their own.
- **Component:** `src/sysdb.cyr`, `_sysdb_parse_info`

## Summary

`sysdb_info` and `sysdb_info_many` return a `ResolvedPkg` whose `rp_desc` is a hash, or
empty, instead of the text. For `bash`, written with `resolved_to_json`:

```
"description":"3522aa7b4374048d6450e348a5bb45d9"
```

## Reproduction

`apt-cache show --no-all-versions bash` prints the text and then a `Description-md5`
line. `sysdb_info` for the same package, measured in the Docker images of both releases:

| | Ubuntu 26.04 (apt 3.2.1) | Debian 12 (apt 2.6.1) |
|---|---|---|
| package lists, `Description:` (the images turn translations off) | the MD5 sum | the MD5 sum |
| package lists, `Description-en:` (`Acquire::Languages=en`) | the MD5 sum | the MD5 sum |
| no package lists, only dpkg's status file | empty: `Description-md5:` has no value | the MD5 sum |

## Cause

The parser takes any line that starts with `Description-` as a description in some
language, and the last one it sees wins. `Description-md5` is not a language: it is the
MD5 sum of the English description, and it comes after the text.

## Fix

`_sysdb_parse_info` skips `Description-md5:`. `test_sysdb_parsers` in `tests/nous.tcyr`
had only a `Description-en` line, so it passed with the fault. It now has stanzas with
`Description:` and with `Description-en:`, each followed by a `Description-md5` line, one
of them without a value, and a stanza with nothing but the MD5 sum.
