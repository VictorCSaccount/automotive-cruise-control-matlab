# Simulare Sistem de Cruise Control (Tempomat)

O implementare completă MATLAB a unui sistem de control al vitezei longitudinale a autovehiculului, modelată și simulată folosind principiile din lucrarea clasică Åström & Murray - "Feedback Systems".

## Arhitectură și Prezentare Generală

Acest proiect analizează modul în care un computer de bord menține viteza constantă, compensând perturbațiile din mediu (ex: pante). Sistemul este structurat în jurul unei bucle de feedback negativ pentru a minimiza eroarea de viteză.

![Arhitectura Buclă de Control](images/image_1.png)

## Modelul Matematic

Simularea non-liniară se bazează pe echilibrul forțelor fizice care acționează asupra vehiculului aflat pe un drum cu o înclinație ($\theta$). Accelerația netă este calculată prin scăderea forțelor de rezistență din forța de tracțiune a motorului:

$$m \frac{dv}{dt} = F_{motor} - (F_{aerodinamica} + F_{frecare} + F_{gravitatie})$$

Unde forța gravitațională dependentă de pantă este $F_{gravitatie} = m \cdot g \cdot \sin(\theta)$.

![Forțele pe Fizica Vehiculului](images/image_2.png)

*Dinamica fizică este implementată în funcția centrală `vehicle_update`.*

## Ce conține simularea:

1.  **Performanța Motorului:** Grafice ale cuplului în funcție de turație pentru 5 trepte de viteză.
2.  **Comportament Open Loop:** Analiza accelerării naturale a mașinii cu o accelerație fixată la 30%.
3.  **Controllere Avansate:**
    * **State Feedback cu Integrator:** Control prin feedback de stare liniarizat.
    * **PI cu Anti-Windup:** O demonstrație clară a necesității logicii de anti-windup pentru a preveni depășirea masivă a vitezei de referință după perioade de saturație (ex: urcarea unei pante grele).
4.  **Analiza de Robustețe:** Testarea performanței controller-ului PI în condiții de incertitudine a modelului (masa vehiculului variază între 1200kg și 2000kg).

## Instalare și Rulare

Deschideți fișierul `.m` sau Live Script-ul interactiv `.mlx` în MATLAB și rulați secțiunile pentru a genera graficele de analiză.