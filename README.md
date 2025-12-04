# 2-Speed DCA - Email Only (BTC & ETH)

## Objectif
Acheter BTC/ETH **uniquement** quand :
- le marché est en phase haussière (prix > 200-WMA depuis 14 j)
- **ET** que la peur est extrême (RSI < 35, Fear ≤ 20, etc.)

**Zero API, zero code, 5 min par signal.**

## Architecture
Ce repository contient 2 versions de l'indicateur :
- `2speed-dca-btc.pine` : pour Bitcoin
- `2speed-dca-eth.pine` : pour Ethereum

## Fichiers
- `2speed-dca-btc.pine` : indicateur TradingView pour Bitcoin
- `2speed-dca-eth.pine` : indicateur TradingView pour Ethereum
- `CHECKLIST-5MIN.md` : la procédure à imprimer
- `google-sheet-link.md` : lien vers le template de suivi
- `LICENSE` : MIT License

## Installation en 3 étapes

### 1. TradingView - Bitcoin
1. Ouvrir TradingView sur la paire **BTCUSDT** (ou BTCUSD)
2. Copier le contenu de `2speed-dca-btc.pine`
3. Pine Editor → Nouveau → Coller le code → Sauvegarder
4. Créer 2 alertes email :
   - **Alerte 1** : condition "DCA PERFECT" → email vers `a.lgn.63500@gmail.com`
   - **Alerte 2** : condition "DCA QUICK" → email vers `a.lgn.63500@gmail.com`

### 2. TradingView - Ethereum
1. Ouvrir TradingView sur la paire **ETHUSDT** (ou ETHUSD)
2. Copier le contenu de `2speed-dca-eth.pine`
3. Pine Editor → Nouveau → Coller le code → Sauvegarder
4. Créer 2 alertes email :
   - **Alerte 1** : condition "DCA PERFECT" → email vers `a.lgn.63500@gmail.com`
   - **Alerte 2** : condition "DCA QUICK" → email vers `a.lgn.63500@gmail.com`

### 3. Google Sheet
1. Créer une copie du Google Sheet (voir `google-sheet-link.md`)
2. Garder le lien privé
3. Suivre la CHECKLIST à chaque email reçu

## Workflow
```
Email reçu [DCA-ALERT]
     ↓
Checklist 5 min
     ↓
Validation manuelle
     ↓
Ordre sur exchange
     ↓
Log dans Google Sheet
```

## Sécurité
- ✅ Aucune clé API
- ✅ Ordres manuels uniquement
- ✅ 2FA obligatoire sur l'exchange
- ✅ Validation humaine systématique

## Support
Pour toute question : ouvrir une issue GitHub

---

**Licence MIT** – feel free to fork.

**Créé par** : [@aur3l-63](https://github.com/aur3l-63)