# STAR Method Examples

## Example 1: Handling Disagreement / Conflict (English, ~90 Seconds)

- **Situation:** Last year, our product and engineering teams clashed over a major dashboard redesign two weeks before a key client demo.
- **Task:** As tech lead, I needed to align both sides on a shippable scope without burning out the team or missing the demo.
- **Action:** First, I mapped every requested feature against the client's actual demo checklist. Second, I proposed a two-phase split: ship the core 3 workflows with real data for the demo, and mock only the secondary admin settings for phase two. Third, I paired directly with the PM for 30 minutes daily to clear blockers fast.
- **Result:** We hit the demo deadline with zero critical bugs, closed the $120k renewal, and adopted that scope-triage checklist for all future launches.

## Example 2: Debugging Under Pressure (Bahasa Indonesia, ~90 Seconds)

- **Situation:** Saat flash sale kuartal lalu, latency API checkout tiba-tiba melonjak 5x lipat dan *error rate* menyentuh 12%.
- **Task:** Sebagai PIC backend on-call, saya bertanggung jawab memulihkan layanan secepat mungkin dan mencegah insiden berulang.
- **Action:** Saya langsung mengisolasi bottleneck lewat trace monitoring dan menemukan N+1 query di endpoint promo. Alih-alih rollback penuh yang berisiko membatalkan fitur lain, saya merilis hotfix caching Redis ber-TTL pendek dalam 20 menit, lalu esoknya menambahkan automated query-budget test di CI.
- **Result:** Latency kembali normal di bawah 150ms dalam 25 menit, transaksi terselamatkan, dan sejak itu tidak ada lagi insiden N+1 di produksi.
