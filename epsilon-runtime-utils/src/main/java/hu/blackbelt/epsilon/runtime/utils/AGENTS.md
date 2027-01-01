# AGENTS.md — `epsilon-runtime-utils/src/main/java/hu/blackbelt/epsilon/runtime/utils`

Small static helpers of epsilon-runtime: name abbreviation, MD5 hex digest and UUID generation.

| File | Purpose |
| --- | --- |
| `AbbreviateUtils.java` | `abbreviate(String, Integer)` shortens a name to `maxLength` by dropping vowels, then lowercasing or dropping characters. Uppercase letters are lowercased, removed on a later pass; a digit makes the character before it drop. Characters outside a-z, A-Z, 0-9 are only lowercased, so a string of them never shrinks: endless loop. |
| `MD5Utils.java` | `md5(String)`: lowercase hex MD5 of `getBytes()`, platform charset. Swallows `NoSuchAlgorithmException` and returns `null`. |
| `UUIDUtils.java` | `uuid3(namespace, name)`: name-based UUID from the namespace UUID bytes plus `name.getBytes()`, via `nameUUIDFromBytes`. `randomUUID()`. `uuid3` declares `IOException`: required by `OutputStream.write(byte[])`, never thrown at runtime. |
