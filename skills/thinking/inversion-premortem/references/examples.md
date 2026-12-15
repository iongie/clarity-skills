# Inversion & Pre-Mortem Examples

## Example 1: Production Database Migration Pre-Mortem (Tech)

- **Premise:** *It's Monday morning after our Postgres migration, and checkout is down for 4 hours.*
- **Top Failure Modes:**
  1. **Dual-write drift:** Old and new DBs go out of sync under peak load.
  2. **Missing index on prod data:** Queries pass on 10k staging rows, time out on 50M prod rows.
  3. **Broken rollback:** Schema changes aren't backward-compatible with old app code.
- **Safeguards:**
  - Run read-only shadow traffic + row-checksum verification 48h before cutover.
  - Keep schema additive-only until 7 days after cutover so instant rollback stays intact.

## Example 2: New SaaS Feature Launch Pre-Mortem (Bahasa Indonesia)

- **Premise:** *3 bulan setelah rilis besar-besaran, fitur baru hanya dipakai 3% user aktif.*
- **Failure Modes:**
  1. **Tersembunyi di menu:** User tidak tahu fitur itu ada atau tidak paham kapan harus memakainya.
  2. **Empty-state kosong:** Saat dibuka pertama kali, tampilannya kosong dan membingungkan tanpa contoh data.
- **Fix Today:** Tambahkan *1-click sample template* di empty state + trigger kontekstual tepat saat user mengalami masalah terkait.
