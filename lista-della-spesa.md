# Fare la spesa seguendo una lista

<em>Fatti mandare dalla mamma a prendere il latte</em>

Nel frigo si inizia a sentire l’eco, perciò è ora di fare rifornimenti!
Visto che dimentico sempre qualcosa, decido di appuntarmi tutto ciò che manca in una lista, così una volta al supermercato, girando tra gli scaffali, posso verificare di aver preso tutto e Ricky non rimane senza crocchette come l’ultima volta, povero! Devo ricordarmi di usare il coupon che scade a fine mese, per il resto dovrebbero bastarmi i contanti che ho in portafogli, sempre se non mi faccio prendere la mano con gli snack extra!

## Ho a disposizione

- Soldi
- Carta di Credito
- Cupon
- Lista della spesa

## Soluzione

- PER OGNI cosa da comprare
  - Appunto nella lista
- SE mancano le crocchette
  - Appunto nella lista

- SE la lista NON è vuota
  - Controllo di avere il necessario
  - Esco di casa
- ALTRIMENTI
  - Non esco

- Entro nel supermercato
- Prendo il carrello
- FINCHE' (ho item nella lista della spesa) AND (ho soldi da spendere)
  - SE NON ho preso le croccette per ricky
    - Li prendo

  - Cerco lo scaffale corrispondente al prodotto
  - SE trovo il prodotto
    - Lo prendo
    - Lo metto nel carrello
    - Lo spunto nella lista
    - Appunto quanti soldi ho da spendere
  - Passo a quello successivo

- SE (vedo snack extra che mi tentano) AND (ho i soldi)
  - Li metto nel carrello
  - Appunto quanti soldi ho da spendere
- ALTRIMENTI
  - Non prendo snack extra

- Vado alla cassa
- SE cupon è valido:
  - Usa il cupon
- SE ho abbastanza contanti
  - Pago in contanti
- ALTRIMENTI
  - Pago con la carta

- Torno a casa
- Do da mangiare a Ricky
- Metto a posto la spesa