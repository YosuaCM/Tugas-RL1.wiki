# Kelompok 27 Reinforcement Learning
## Anggota
| Nama      | Kelas |
| ----------- | ----------- |
|Dinda Ayu Ningtyas|Persevere|
|Eka Feriyando|Alan Turing|
|Feby Riani|Atlas|
|Happyta Nilam Sari|Visioner|
|Yosua Chrisarga Manuntun Marpaung|Better|

## Soal
1. Cari dan tuliskan satu contoh aplikasi/implementasi RL dibidang anda!
2. Jelaskan secara singkat mengapa aplikasi tersebut merupakan aplikasi berbasis RL, jelaskan berdasarkan kesesuaian dengan karakteristik RL!
3. Dari aplikasi tersebut, tentukan (a) Objective (b) State (c) Action (d) Reward (e) Termination.
4. Berdasarkan 3 contoh diatas, utarakan/jelaskan pemahaman anda tentang RL, terkait karakteristik, derajat kemudahan/kesulitan untuk diaplikasikan menyelesaikan masalah riil dst.

## Jawaban
1. Permainan Tic Tac Toe
Permainan ini merupakan permainan sederhana dimana terdapat 9 kotak yang terdiri dari 3x3 dan untuk memenangkanya pemain harus mengisi 3 (tiga) kotak secara horizontal, vertical, maupun diagonal.
![image](https://user-images.githubusercontent.com/90274542/160291600-72d92f23-db90-4c29-8d6f-1f6640a4571e.png)
2. saya memilih implementasi permainan Tic Tac Toe game karena bot dapat mempelajari permainan ini menggunakan algoritma pada Reinforcement Learning
3. * Objective      : Memenangkan Permainan.
   * State          : Menunggu, mengecek kotak yang telah diisi oleh human.
   * Action         : Mengisi kotak yang kosong secara acak, mengisi kotak human yang telah mengisi dua kotak secara sejajar, mengisi kotak agent secara telah diisi sejajar sebelumnya.
   * Reward         : Mendapatkan point kemenangan.
   * Termination    : Human Win ketika human telah mengisi tiga kotak secara sejajar, agent win ketika agent telah megisi tiga kotak secata sejajar, Seri ketika human maupun agent/tidak satupun yang mengisi tiga kota secara sejajar (Horizontal,Vertikal,Diagonal).
4. 