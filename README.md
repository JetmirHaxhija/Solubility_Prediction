# Solubility Prediction Project (LogS_300K)

Dieses Projekt untersucht verschiedene Machine-Learning-Methoden zur
Vorhersage der Löslichkeit (`LogS_300K`) von Molekülen basierend auf
strukturbezogenen und physikochemischen Features.

Der Fokus liegt auf:

- Datenaufbereitung und Feature Engineering
- Modellierung mit XGBoost und CatBoost
- Hyperparameter-Optimierung mittels Optuna

---

# Daten

Die Eingabedaten enthalten:

- originale Daten: https://github.com/levakrasnovs/BigSolDBv2.0/tree/main
- numerische Solute- und Solvent-Features  
- Zielvariable: `LogS_300K`
- Feature-Auswahl erfolgt ausschließlich über numerische Spalten:

