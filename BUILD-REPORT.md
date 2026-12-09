# Lucky Gnome Raffle — Build + Deploy Report

Tanggal: 9 Des 2026 ~15:00–15:30 WIB. Status: **REALM LIVE + RONDE PENUH TERVERIFIKASI ON-CHAIN + REPO PUBLIK. Submit DoraHacks BELUM (menunggu cek parent).**

## 1. Ide — kenapa raffle

Cek testnet sebelum pilih (9 Des 2026, daftar realm Onyx):
- Quest board: `tavernboard`, `questboard` (2x)
- Bounty board + escrow: `gnomeboard` (g1fxtj…, ~500 baris, 19/19 tes)
- Split-bill escrow: `splittab` (+v1)
- Arisan/bidding savings: `tavernpot`
- Vesting stream: `streamledger`; SocialFi: `arena`; fishing game: `fishbay`; habit streaks: `komit`; status pages: `beacon`

**Tidak ada raffle/lottery.** Satu aturan, uang beneran bergerak on-chain, satu ronde penuh bisa diverifikasi dalam satu demo. Nama entri: **Lucky Gnome Raffle** (tanpa prefix "Gno").

## 2. Realm — `gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle`

- `BuyTicket`: tepat 1 GNOT (`-send 1000000ugnot`), maks 1 tiket/alamat/ronde. Tiket ke-10 mengunci `drawSeed = ChainHeight()` saat itu.
- `Draw`: siapa saja boleh, hanya saat ronde penuh. Pemenang = `tickets[seed % 10]`, pot 10 GNOT penuh dibayar ke pemenang.
- `Refund`: sebelum ronde penuh, pemegang tiket dapat 1 GNOT kembali, tiket dihapus — dana tidak pernah nyangkut.
- Getters untuk UI: `GetRound`, `TicketsSold`, `PotSize`, `IsFull`, `GetDrawSeed`, `TicketHolder(i)`, `TotalSold`, `WinnersCount`, `WinnerAt(i)`.
- Keamanan (sesuai AGENTS.md repo Gno + effective-gno.md): `BuyTicket`/`Refund` pakai pasangan `cur.Previous().IsUserCall()` + cek `OriginSend` persis (bukan `IsUser()` — menerima `maketx run` ephemeral realm, bisa bypass). Payout baca saldo via `banker.GetCoin(addr, "ugnot")`, bukan `GetCoins`. `Render` tidak pernah echo input user.
- Kejujuran randomness: seed = tinggi blok saat ronde penuh — deterministik, terkunci sebelum `Draw` dipanggil (drawer tidak bisa pilih momen), tapi block producer secara teori bisa memengaruhi height. Tertulis di README + komentar kode; mainnet butuh VRF/commit-reveal.

## 3. Tes — `gno test .` OK, 0 error

- 3 unit test (`raffle_test.gno`): `winnerIndex` (termasuk height besar 1730317 → 7), `findTicket`, `Render`.
- 2 filetest (`filetests/`): z_0 buy + refund (saldo realm 1 GNOT → refund → holder kembali 1 GNOT, realm 0); z_1 ronde penuh 10 buyer → Draw → pemenang dapat 10 GNOT, realm 0. Seed test = 123 (height test machine).
- Caveat: `gno test ./...` juga mencoba mengunduh realm dari RPC **mainnet** ke module cache untuk import filetest — gagal karena realm ini hidup di testnet Onyx, bukan mainnet. Bukan kegagalan kode. `gno test .` lokal hijau. `gno test` tidak punya flag `--remote`.
- Tooling: `~/.gno/bin/gno-patched` (build baru dari source + patch proxy yang sama seperti `gnokey-patched`, agar `gno` bisa mencapai RPC lewat proxy VM).

## 4. Deploy — BERHASIL

- Percobaan 1: gas-wanted 5.000.000 → out of gas (butuh 17.991.954).
- Percobaan 2: gas-wanted 20.000.000 + fee 5.000ugnot → insufficient fee (aturan: 1 ugnot/1000 gas).
- Percobaan 3: gas-wanted 20.000.000 + fee 20.000ugnot → **OK**.
- **TX HASH: `QzP9lYgTIGZZnnjoVtdM5tmYs03Xm00QErKtWJgBOe8=`**, height 1730463, gas used 17.991.954.
- Live: https://latest.testnets.gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle
- qrender terverifikasi (setelah delay propagasi ~60 dtk, sama seperti hello).

## 5. Verifikasi on-chain end-to-end (9 Des 2026, semua TX OK)

- 9 key test `test-raffle-01..09` dibuat lokal (mnemonic di `raffle/test-keys.txt`, chmod 600 — **JANGAN di-upload**), masing-masing didanai 2 GNOT dari gnome-poc (satu send pertama tampil error tapi ternyata masuk; key 01 akhirnya pegang 4 GNOT — tidak masalah).
- **10× BuyTicket** (gnome-poc + 9 key), masing-masing `-send 1000000ugnot` — semua OK. Render: 10/10, pot 10 GNOT, status FULL.
- **Draw** TX `H6B0FU1FP3h4hvY7v6vgQ4VBFO8/wZnRCE63NdTKP30=` → pemenang Round 0: `g1a043wyxp8gj82apngv35fqh409q22hqweh40p6` (test-raffle-05) won 10 GNOT.
- Saldo pemenang sesudah Draw: **10.983.900 ugnot** = 2 GNOT − 1 tiket − gas + 10 GNOT pot. **Eksak.**
- **Refund** Round 1 (test-raffle-01): beli → saldo 1.936.900 → refund TX `SUtPIYvO/APBggWJG7qynBqZTsvWSnxln4ldDL6bn7Y=` → saldo 2.931.700 (+1.000.000 − gas). Tiket kembali 0/10, riwayat pemenang utuh.
- Saldo gnome-poc sesudah semua: 77.056.900 ugnot (dari 100 GNOT: deploy hello + deploy raffle + dana 18 GNOT + tiket + gas).

## 6. Web UI — `web/index.html`

- Statis, tanpa build. Baca state live via POST JSON-RPC `abci_query` ke `https://rpc.latest.testnets.gno.land:443` (CORS `*`).
- Format yang akhirnya jalan (setelah 4 percobaan gagal): `path: "vm/qrender"` (tanpa slash depan juga dicoba — yang jalan: POST JSON-RPC, `data` = base64 string `"<pkgpath>:<args>"`, `height: "0"`, `prove: false`); jawaban di `result.response.ResponseBase.Data` (bukan `Value`!), base64-decode → markdown/typed repr.
- qeval terverifikasi: `GetRound()` → `(1 int)`, `TicketsSold()` → `(0 int)`.
- Logika UI diuji dengan Node terhadap testnet asli (`/tmp/ui-test.mjs`): round/sold/winners ter-parse benar, em-dash UTF-8 aman (TextDecoder).
- Catatan: screenshot UI via headless Chromium gagal fetch RPC (shell tidak memakai proxy) — slide video memakai snapshot state live yang dibake dari hasil query asli (Round 1, 0/10, pemenang Round 0). UI aslinya tetap dinamis di browser normal.

## 7. Video demo — `video/demo.mp4` (56 dtk, tanpa suara)

- 5 slide 12 dtk + fade 1 dtk: title → UI (live state) → Render on-chain → bukti TX on-chain → closing.
- Dibuat dari screenshot Playwright headless shell (`~/.cache/ms-playwright/chromium_headless_shell-1255/.../chrome-headless-shell`); `/opt/meta-chromium/chrome` menolak jalan ("Hatch WebGL domain policy is required").
- Slide sources: `video/slide-*.html`. Dirakit ffmpeg (zoompan + xfade, libx264, 1280×720).

## 8. Repo publik — `bangfadli121-arch/lucky-gnome-raffle`

- Dibuat via `github_api.py create-repo` (publik). File di-upload via `put-file`:
  `README.md`, `gnomod.toml`, `raffle.gno`, `raffle_test.gno`,
  `filetests/z_0_filetest.gno`, `filetests/z_1_filetest.gno`, `web/index.html`,
  `video/demo.mp4` (+ slide sources bila sudah naik).
- Deskripsi repo: "Lucky Gnome Raffle — a tavern raffle realm on Gno.land (Onyx testnet). 1 GNOT a ticket, 10 tickets a round, winner takes the pot. Gnome Tavern Hackathon."
- Verifikasi repo: `git clone` + diff IDENTICAL (setelah semua file naik, termasuk slide sources); sha256 `video/demo.mp4` sama persis (`02f56558…`). HEAD final: `44bd0fb692a33921015eacc447c04b8dfd2512be` (14 commit).

## 9. Yang BELUM / butuh parent

- **JANGAN submit DoraHacks dulu** — paket di bawah ini untuk dicek parent.
- Verifikasi clone repo (diff identical) — setelah video naik.
- Rules resmi DoraHacks wajib dibaca ulang via browser live sebelum submit (VERIFY.md: detail page gagal dibaca langsung 9 Des, rules dari 2 sumber sekunder).
- Video YouTube (bila DoraHacks minta link video, bukan file): upload dari HP fadli seperti biasa.
- Saldo gnome-poc tersisa ~77 GNOT — cukup untuk demo lanjutan / ronde baru bila juri mau coba.

## 10. Paket submit (untuk dicek)

| Item | Link |
|---|---|
| Repo publik | https://github.com/bangfadli121-arch/lucky-gnome-raffle |
| Deploy live | https://latest.testnets.gno.land/r/g17l9srpekuwd9qr9lju75wdl53at59320gxen7r/raffle |
| README | https://github.com/bangfadli121-arch/lucky-gnome-raffle/blob/main/README.md |
| Video demo | `video/demo.mp4` di repo (56 dtk, tanpa suara) |
| Deskripsi singkat | "Lucky Gnome Raffle — a tavern raffle on Gno.land. One ticket costs 1 GNOT, ten tickets fill a round, and anyone can draw the winner, who takes the whole 10 GNOT pot. Fully on-chain: the realm holds the money, pays the winner, and renders its own status page. Verified live on the Onyx testnet with a complete round (10 buyers, exact 10 GNOT payout, refund tested)." |
| Nama proyek | Lucky Gnome Raffle (tanpa prefix "Gno") |
