##### **MCRS — Multi-Scale Continous Recurrent System**



MCRS adalah alur Utama pemrosesan AC. Bukan organ tunggal, melainkan aliran informasi yang melibatkan banyak level.



Multi-Scale	— Banyak lapisan Waktu dinamis (tergantung kondisi internal dan external).

Continous	— Berjalan terus tanpa henti, bahkan tanpa stimulus.

Recurrent	— Hasil dari satu siklus menjadi input siklus berikutnya.

System		— Bukan satu modul, tetapi alur yang terhubung antar level.



**while**(AC is running){

&#x20;   // Deskripsi tambahan:

&#x20;

&#x20;   **# 1. Perception**

&#x20;   stimulus = get\_input()

&#x20;

&#x20;   **# 2. Reflex Check** (bisa memotong siklus)

&#x20;   if threat > 0.8:

&#x20;       execute\_reflex()

&#x20;       continue  # skip siklus penuh

&#x20;

&#x20;   **# 3. Prediction Matching**

&#x20;   prediction = predict(stimulus, memory)

&#x20;

&#x20;   **# 4. Appraisal**

&#x20;   appraisal = appraise(stimulus, internal\_state)

&#x20;

&#x20;   **# 5. Internal State Update**

&#x20;   update\_internal\_state(appraisal)

&#x20;

&#x20;   **# 6. Memory Interaction**

&#x20;   memories = recall\_similar(stimulus)

&#x20;

&#x20;   **# 7. Decision**

&#x20;   decision = decide(internal\_state, memories, identity)

&#x20;

&#x20;   **# 8. Action**

&#x20;   execute(decision)

&#x20;

&#x20;   **# 9. Prediction Error**

&#x20;   error = compare(prediction, outcome)

&#x20;

&#x20;   **# 10. Learning**

&#x20;   if error > threshold:

&#x20;       learn(error)

&#x20;

&#x20;   **# 11. State Persistence**

&#x20;   save\_state()

&#x20;

&#x20;   **# 12. Delay** (tergantung mode)

&#x20;   wait\_for\_next\_cycle(mode)

}

