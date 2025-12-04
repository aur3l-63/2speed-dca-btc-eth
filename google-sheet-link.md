# Google Sheet Template

## Lien du template

Faire une copie de ce modèle Google Sheet :

🔗 **https://docs.google.com/spreadsheets/d/1AAAAAAyourTemplateID**

_(Remplacer par votre propre lien après création)_

---

## Structure du Google Sheet

Le template doit contenir les colonnes suivantes :

### Onglet 1 : "Historique Achats"
| Date | Heure | Actif | Type Signal | Prix | Montant | Frais | RSI | Fear Index | Notes |
|------|-------|-------|-------------|------|---------|-------|-----|------------|-------|

### Onglet 2 : "Budget"
| Actif | Budget Initial | Budget Utilisé | Budget Restant | Montant DCA Standard |
|-------|----------------|----------------|----------------|----------------------|
| BTC   | 10000 €        | 0 €            | 10000 €        | 100 €                |
| ETH   | 5000 €         | 0 €            | 5000 €         | 50 €                 |

### Onglet 3 : "Statistiques"
- Nombre total d'achats
- Prix moyen d'achat BTC
- Prix moyen d'achat ETH
- Performance globale

---

## Configuration

1. **Faire une copie** : Fichier → Créer une copie
2. **Renommer** : "2-Speed DCA - Mon Suivi"
3. **Confidentialité** : Garder le document **privé**
4. **Accès mobile** : Télécharger l'app Google Sheets pour les alertes en déplacement

---

## Formules utiles

### Prix moyen d'achat BTC :
```
=SUMIF(C:C,"BTC",E:E*F:F) / SUMIF(C:C,"BTC",F:F)
```

### Budget restant BTC :
```
=Budget_Initial_BTC - SUMIF(C:C,"BTC",E:E*F:F)
```

---

## 📱 Tips

- Activer les notifications Google Sheets sur mobile
- Ajouter un raccourci sur l'écran d'accueil
- Faire des backups réguliers (Fichier → Télécharger)

---

**Note** : Ce document est **personnel et confidentiel**. Ne jamais le partager publiquement.