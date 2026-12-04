# Predicción de ictus (accidente cerebrovascular)

Proyecto de Machine Learning con la base `PublicHospitalDataset.csv` (hospital público, 5 110 pacientes, ~5 % con ictus).

- **Modelo nuevo:** Stacking (Regresión Logística + SVM + Random Forest, meta-modelo Regresión Logística)
- **Métrica nueva:** Razón de verosimilitud positiva (LR+)
- Algoritmos: Regresión Logística, SVM (RBF), Árbol de Decisión, Stacking
- Optimización de hiperparámetros: Optuna (TPE), objetivo PR-AUC en validación cruzada
- Desbalanceo: comparación de estrategias con prueba de Friedman + Wilcoxon (Holm); gana `class_weight`

## Archivos
- `Proyecto_Prediccion_ICTUS.ipynb`: notebook con todo el trabajo (ya ejecutado)
- `PublicHospitalDataset.csv`: base de datos
- `Informe_Ictus.docx`: informe rápido
- `Presentacion_Ictus.pdf`: presentación (10 min)

## Cómo ejecutar
1. `pip install -r requirements.txt`
2. Colocar `PublicHospitalDataset.csv` junto al notebook.
3. Abrir y ejecutar `Proyecto_Prediccion_ICTUS.ipynb` (Run All, ~7 min).
