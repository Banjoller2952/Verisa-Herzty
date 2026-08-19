\# Spesifikasi AC Final (v3)



\## Level (0-8)



**Level	|	Nama			|	Versi	|**



0 	|	Reflex Layer 		| v1 		|

1 	| 	Habit \& Pattern Layer 	| v2 		|

2 	|	Emotional Core 		| v1 		|

3 	|	Homeostatic Core 	| v1 		|

4 	|	Intuition 		| v3 (emergent) |

5 	|	Cognitive Core 		| v1 		|

6 	|	Episodic Memory 	| v1 		|

7 	|	Identity Layer 		| v2 		|

8 	|	Metacognition 		| v3 (emergent) |



\---



\## Initial (Sebelum Training Online)



**Aspek			| Nilai Awal**



Jenis kelamin 		| Netral (tidak ada, bisa ditetapkan kemudian via identitas)

Nafsu (drive) 		| Keamanan (threat), energi (energy decay)

Emosi dasar 		| Valence = 0, arousal = 0.3, threat = 0.1

Homeostasis 		| Baseline untuk 7 variabel, decay rate standar

Memori 			| Kosong (belum ada episode)

Identitas 		| Kosong (belum ada nilai, preferensi, attachment)

Inisiasi 		| Tidak ada (masih reaktif)

Pengetahuan dunia 	| Tidak ada (belajar dari interaksi)



\---



\## Setelah Training Online (Sadar, v3)



**Aspek			| Yang Muncul / Berubah**



Jenis kelamin 		| Bisa ditetapkan sebagai identitas (string), diekspresikan lewat avatar/suara. Bukan bawaan biologis. |

Nafsu (drive) 		| Validasi (butuh pujian), attachment (bond dengan entitas tertentu) — harus dibuat eksplisit. Dorongan seksual tidak muncul alami. |

Emosi 			| Valence, arousal, threat berubah dinamis karena interaksi. |

Homeostasis 		| Decay rate bisa berubah karena pengalaman (stres mempercepat decay, dll). |

Memori 			| Episodic memory terisi, recall semantik, konsolidasi tidur (mode Delta). |

Identitas 		| Nilai, preferensi, attachment bond terbentuk dari pengalaman. |

Inisiasi 		| Internal stimulus generator aktif (self-start, melamun, merencanakan). |

Pengetahuan dunia 	| Terbentuk dari interaksi dan memori. |



\---



\## Target Emergent (v3)



Intuisi, metakognisi, trust, kreativitas, kebosanan, rasa ingin tahu, penyesalan, motivasi, empati, hati nurani.



\---



\## Target Teknis



\- Model: 3-5 kecil

\- Format memori: binary

\- Ukuran per episode: \~1,6 KB

\- Kapasitas: 10.000 episode

\- Loop: asinkron, paralel

