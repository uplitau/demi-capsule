# Check a file, fingerprint, record or timestamp

1. **Which check?** A registry code alone is enough for a public record/status/anchor lookup. Call `get_record`, reporting visibility and environment and the anchor as of the source. A file-identity check requires the exact file or a supplied SHA-256 and a record. Without a code, use `lookup_record` with the SHA-256 (or public transaction hash when asked); show all matching records, and let the person choose if ambiguous.
2. **Compute the SHA-256** from the exact bytes, not extracted text, when available. Otherwise ask the person to compute it:
   - Windows (PowerShell): `Get-FileHash "file name" -Algorithm SHA256`
   - Mac: `shasum -a 256 "file name"`
   - Linux: `sha256sum "file name"`
   A supplied hash is not an independently computed fingerprint of a file. A valid SHA-256 is exactly 64 hexadecimal characters.
3. **Compare** using `verify_fingerprint` with code and hash only. Report all 64 characters (case-insensitive); distinguish `matched_as` main file from other fingerprinted file, and name the other file only if public. Without tools, open the exact public JSON at https://demicapsule.com/registry/<UPL>.json or ask for shareable record text/certificate, and compare the main hash and available manifest hashes. If a record or exact hash is unavailable, report NOT VERIFIED, not mismatch.
4. **Say what was checked.** A match of independently hashed bytes supports identity with the matching registered file; a supplied hash match is only a hash match. Other-file matches do not verify the main file. A mismatch may be another version. Never invent or shorten hashes. A test record is not a real registration.
5. **Time.** Distinguish registration time from anchor time. If confirmed, report the recorded anchor's link and block time; if pending or absent, say so. The anchor commits the Registry state; a link alone is not independent verification of inclusion. For a requested independent timestamp check, consult the public anchor link if available and distinguish what was actually checked, otherwise say it remains unchecked.

A match does not show who made the file or who owns it. Never ask for the original file when the person only asks for record information or timestamp.
