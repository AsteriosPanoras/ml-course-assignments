# Εργασίες Μηχανικής Μάθησης

Εδώ βρίσκονται οι εργασίες του μαθήματος. Κάθε εργασία έχει τον δικό της φάκελο με το notebook και τα δεδομένα της.

| Εργασία | Φάκελος | Θέμα |
|---|---|---|
| 1 | [project1](project1/) | Επιβλεπόμενη μάθηση: πρόβλεψη διαβήτη (Logistic Regression) και πρόβλεψη γλυκόζης (Linear Regression) |
| 2 | [project2](project2/) | KNN: πρόβλεψη ικανοποίησης επιβατών αεροπορικής εταιρίας, και πρόβλεψη χρονοσειρών (δείκτης δολαρίου) με Linear Regression |
| 3 | [project3](project3/) | Αξιολόγηση μοντέλων KNN: πρόβλεψη κατηγορίας έλλειψης ύπνου και σκορ κούρασης με Extended Holdout, Cross-Validation και Nested Cross-Validation |
| 4 | [project4](project4/) | Naive Bayes: αναγνώριση αναρτήσεων πραγματικών φυσικών καταστροφών με TF-IDF και GaussianNB |
| 5 | [project5](project5/) | Δέντρα Απόφασης: πρόβλεψη πόσιμου νερού με Decision Tree, επιλογή υπερπαραμέτρων με cross-validation, dtreeviz και σημαντικότητα χαρακτηριστικών |
| 6 | [project6](project6/) | Συνδυασμός μοντέλων: πρόβλεψη πόσιμου νερού με Decision Tree, Random Forest, Bagging, Stacking και XGBoost, με επιλογή υπερπαραμέτρων και στρατηγικής συμπλήρωσης τιμών με Stratified Cross-Validation |

## Εργασία 1
- Notebook: [project1/project1.ipynb](project1/project1.ipynb)
- Δεδομένα: [project1/diabetes.csv](project1/diabetes.csv)

Για να τρέξει στο Google Colab, ανεβάζεις και το `diabetes.csv` στο ίδιο περιβάλλον πριν το τρέξεις.

## Εργασία 2
- Notebook: [project2/project2.ipynb](project2/project2.ipynb)
- Δεδομένα: [project2/airline_passenger_satisfaction.csv](project2/airline_passenger_satisfaction.csv)

Για να τρέξει στο Google Colab, ανεβάζεις και το `airline_passenger_satisfaction.csv` στο ίδιο περιβάλλον πριν το τρέξεις. Τα δεδομένα του δολαρίου κατεβαίνουν αυτόματα με το yfinance.

## Εργασία 3
- Notebook: [project3/project3.ipynb](project3/project3.ipynb)
- Δεδομένα: [project3/sleep.csv](project3/sleep.csv)

Για να τρέξει στο Google Colab, ανεβάζεις και το `sleep.csv` στο ίδιο περιβάλλον πριν το τρέξεις.

## Εργασία 4
- Notebook: [project4/project4.ipynb](project4/project4.ipynb)
- Δεδομένα: [project4/train.csv](project4/train.csv)

Για να τρέξει στο Google Colab, ανεβάζεις και το `train.csv` στο ίδιο περιβάλλον πριν το τρέξεις. Αν το αρχείο δεν υπάρχει, το notebook το κατεβάζει αυτόματα από δημόσιο αντίγραφο του dataset.

## Εργασία 5
- Notebook: [project5/project5.ipynb](project5/project5.ipynb)
- Δεδομένα: [project5/water_potability.csv](project5/water_potability.csv)

Για να τρέξει στο Google Colab, ανεβάζεις και το `water_potability.csv` στο ίδιο περιβάλλον πριν το τρέξεις. Αν το αρχείο δεν υπάρχει, το notebook το κατεβάζει αυτόματα από δημόσιο αντίγραφο του dataset. Το dtreeviz εγκαθίσταται μέσα από το notebook.

## Εργασία 6
- Notebook: [project6/project6.ipynb](project6/project6.ipynb)
- Δεδομένα: [project6/water_potability.csv](project6/water_potability.csv)

Το notebook είναι αποθηκευμένο με τα αποτελέσματα μέσα, οπότε φαίνονται χωρίς να τρέξει. Για να τρέξει στο Google Colab, ανεβάζεις και το `water_potability.csv` στο ίδιο περιβάλλον πριν το τρέξεις. Αν το αρχείο δεν υπάρχει, το notebook το κατεβάζει αυτόματα από δημόσιο αντίγραφο του dataset. Ολόκληρη η εκτέλεση (αναζήτηση υπερπαραμέτρων για πέντε μοντέλα) χρειάζεται μερικά λεπτά σε πολλούς πυρήνες και αρκετά περισσότερο στο Colab.
