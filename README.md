# Data Science · Praktikum · Hochschule Ruhr West

Notebooks und Daten für das Praktikum *Data Science* (B.Sc. Wirtschaftsinformatik, WiSe 2026/27).
Die Musterlösungen stehen nach jeder Sitzung in Moodle.

## Notebook öffnen

| Woche | Praktikum | Vorlesung |
|---|---|---|
| 1 | [W1 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W1/W1_Praktikum_Starter.ipynb) | [W1 Vorlesung in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W1/Vorlesung/W1-Vorlesung.ipynb) |
| 2 | [W2 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W2/W2_Praktikum_Starter.ipynb) | [W2 Vorlesung in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W2/Vorlesung/W2-Vorlesung.ipynb) |
| 3 | [W3 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W3/W3_Praktikum_Starter.ipynb) | – |
| 4 | [W4 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W4/W4_Praktikum_Starter.ipynb) | – |
| 5 | [W5 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W5/W5_Praktikum_Starter.ipynb) | – |
| 6 | [W6 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W6/W6_Praktikum_Starter.ipynb) | – |
| 7 | [W7 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W7/W7_Praktikum_Starter.ipynb) | – |
| 8 | [W8 Praktikum in Colab öffnen](https://colab.research.google.com/github/ZhuosHub/Data_Science_HRW_Praktikum/blob/main/W8/W8_Praktikum_Spielplatz.ipynb) | – |

1. Link anklicken: Das Notebook öffnet sich in Google Colab.
2. Oben rechts mit Ihrem Google-Konto anmelden.
3. **Datei → Kopie in Drive speichern** (engl. *File → Save a copy in Drive*). Ab jetzt arbeiten Sie in Ihrer eigenen
   Kopie; sie liegt in Ihrem Google Drive im Ordner *Colab Notebooks*.
4. Erste Zelle ausführen: `Shift + Enter`. Die Daten lädt das Notebook selbst aus diesem Repository.

**Ohne Google-Konto:** *Code → Download ZIP*, entpacken und das Notebook lokal in Jupyter öffnen (z. B. mit Anaconda).
Die Daten liegen dann schon in `data/olist/`.

## Daten

`data/olist/`: sieben der neun Dateien des *Brazilian E-Commerce Public Dataset by Olist*, unverändert übernommen, dazu
`olist.db` (ab Woche 6): die Tabellen `orders`, `order_items` und `order_reviews` (ohne die Freitexte der Bewertungen)
als SQLite-Datenbank.
Quelle: Olist, [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) ·
Lizenz [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/): Weitergabe nur nicht-kommerziell,
mit Quellenangabe und unter derselben Lizenz.

`W7/app_daten/projekt.db` (ab Woche 7): die Tabelle `bestellungen` – eine Zeile je gelieferter Olist-Bestellung,
so wie eine `projekt.db` aus Woche 6. Gebaut aus den Olist-Dateien oben, gleiche Lizenz.

`data/bcb/euro_real_2016_2018.json`: Euro-Kurs in Real je Bankarbeitstag, 01.09.2016–31.10.2018, Reihe 21619
des Zeitreihensystems SGS der Banco Central do Brasil ([API](https://api.bcb.gov.br/dados/serie/bcdata.sgs.21619/dados?formato=json)), abgerufen am
10.11.2026 – Sicherungskopie für Woche 6, falls die API nicht antwortet.

Woche 8: Die Daten stehen im Notebook selbst. Titanic: 1 046 Passagiere mit Altersangabe aus `titanic3`
(Vanderbilt University, Department of Biostatistics). Temperatur: Tagesmittel der Station Essen-Bredeney (01303)
ab 2000, Quelle: Deutscher Wetterdienst (Open Data). Die Ziffern lädt scikit-learn selbst (`load_digits`).
