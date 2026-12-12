# Progress Report Pra-UTS SIMUTEH | Arbinda Rizki Muhammad (2330511018)

1. Masalah dan pengguna: penilaian mutu daun teh oleh petugas sortir kelompok tani; keluaran kelas mutu, persen bercak, dan jumlah bercak.
2. Data citra dan izinnya: 60 citra sintetis (SEED 1018), 3 kelas x 5 kondisi cahaya; rencana akuisisi foto nyata dan izin: ....
3. Rangkaian praproses: {"lebar": 640, "gamma": "auto", "clahe_clip": 1.0, "clahe_tile": 4, "clahe_otomatis": true, "batas_tidak_rata": 0.65, "penapis": "median", "kernel": 3, "sigma": 1.0, "tajam_k": 0.0}
4. Hasil segmentasi: metode mask daun terbaik = Otsu S + dirapikan (rerata IoU 0.994,
   kondisi terburuk kontras_rendah = 0.987);
   rangkaian P7: akurasi kelas 0.933, galat persen bercak 0.207,
   galat jumlah bercak 0.27, IoU bercak 0.772.
5. Umpan balik mitra atas overlay (hasil/p7_overlay_panel.png): ....
6. Risiko dan rencana sesudah UTS: ....
