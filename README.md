# Transaction Bitcoin via un réseau mesh

**📖 Le tutoriel complet, pas à pas : [profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/)**
**🎬 La conférence en vidéo : [Les réseaux mesh pour Bitcoin (B on Lille)](https://youtu.be/G5K_4mL__Y4?t=630)**

> 🇬🇧 *Send a signed Bitcoin transaction without Internet, over a LoRa / Meshtastic mesh network. The sender splits the raw transaction into small chunks, the receiver reassembles and verifies it, then broadcasts it to the Bitcoin network. Full step-by-step guide (in French): [profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/).*

---

## Ce qui a été réalisé

Le 27 septembre 2025, pendant la conférence « Les réseaux mesh pour Bitcoin » du **B on Lille**, une transaction Bitcoin signée a été envoyée depuis la Belgique et reçue en France, **en direct et sans Internet**, par ondes radio. Une première lors d'une conférence Bitcoin. Une fois reçue, il ne restait plus qu'à la diffuser sur le réseau.

- Le matériel : de **petits appareils LoRa** (cartes Heltec V3), une vingtaine d'euros chacun.
- Le chemin : **trois appareils relais** entre l'émetteur et le récepteur.
- Le terrain : un relief **plutôt vallonné**, peu favorable aux ondes radio.

---

## Les deux programmes

Un réseau mesh ne transporte que de très petits messages (moins d'une centaine de caractères). Or, une transaction Bitcoin signée est bien plus longue : il faut donc la découper, l'envoyer morceau par morceau, puis la reconstituer à l'arrivée.

- **Script n°1 – `Gaulix B.ipynb`, l'émetteur** – pour la personne qui **n'a pas accès à Internet** (coupure du réseau, zone blanche, catastrophe naturelle, censure…). Elle signe sa transaction hors ligne (par exemple avec Sparrow), la colle dans le script, qui la découpe en morceaux de 70 caractères et les envoie sur le réseau Meshtastic.
- **Script n°2 – `Gaulix A.ipynb`, le récepteur** – pour la personne qui **a accès à Internet**, ou l'aura plus tard. Le programme écoute le réseau, rassemble les morceaux (même reçus dans le désordre ou en double), vérifie grâce à une empreinte SHA-256 que la transaction est complète et intacte, puis l'affiche, prête à être diffusée.

Entre les deux, des relais Meshtastic transmettent les messages de proche en proche, ce qui permet de franchir des distances bien plus grandes que la portée d'un seul appareil.

👉 Chaque bloc de code est expliqué ligne par ligne sur **[profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/)**.

---

## Démarrage rapide

1. **Matériel** : deux appareils LoRa, flashés avec le firmware Gaulix (basé sur [Meshtastic](https://github.com/meshtastic/firmware)). Tutoriel : [Gaulix pour les noobs](https://gaulix.fr/gaulix-pour-les-noobs/).
2. **Logiciel** : [Anaconda](https://www.anaconda.com/download), puis Jupyter Notebook.
3. **Bibliothèques** (une seule fois) :

```bash
!pip install ipywidgets
!pip install pyserial
!pip install meshtastic
```

4. Ouvrez `Gaulix B.ipynb` (émetteur) ou `Gaulix A.ipynb` (récepteur), remplacez le port USB (`COM9`…) par celui de votre appareil, puis exécutez les cellules dans l'ordre.

---

## Exemple : sortie de l'émetteur

```
📨 Sent: BTC 382 fe75ebe 1/6 02000000000101fd2bcef118caa1f19079ce8bdf3cbc234cd05e384db07120e6f04324
📨 Sent: BTC 382 fe75ebe 2/6 8ce502ff0000000000fdffffff019185010000000000160014c0ecfb7c6ddf8882754b
📨 Sent: BTC 382 fe75ebe 3/6 023d59771ac05949157b0247304402207a2da7a66eec50f02a32e98ca60d6d4985e48d
📨 Sent: BTC 382 fe75ebe 4/6 884143b9744668072c331f8eb902205210183b15139213a4354d28aa7e9d83b514ce2f
📨 Sent: BTC 382 fe75ebe 5/6 f332cbea8df492911278e943012102b401438d5800f1aafd846195a830d73a32bb856c
📨 Sent: BTC 382 fe75ebe 6/6 efbac5b6d5ce16ddf5bc9a40d1a14600

✅ Every part has been sent
```

Chaque message : `BTC` · longueur totale · empreinte · numéro du morceau / nombre de morceaux · morceau.

## Exemple : sortie du récepteur

```
📡 Listening on COM (115200)
Message found: checksum fe75ebe - part 1/6
Message found: checksum fe75ebe - part 2/6
Message found: checksum fe75ebe - part 3/6
Message found: checksum fe75ebe - part 4/6
Message found: checksum fe75ebe - part 5/6
Message found: checksum fe75ebe - part 6/6

✅ Transaction Bitcoin:
02000000000101fd2bcef118caa1f19079ce8bdf3cbc234cd05e384db07120e6f043248ce502ff0000000000fdffffff019185010000000000160014c0ecfb7c6ddf8882754b023d59771ac05949157b0247304402207a2da7a66eec50f02a32e98ca60d6d4985e48d884143b9744668072c331f8eb902205210183b15139213a4354d28aa7e9d83b514ce2ff332cbea8df492911278e943012102b401438d5800f1aafd846195a830d73a32bb856cefbac5b6d5ce16ddf5bc9a40d1a14600
```

---

## Diffuser la transaction

Dès qu'un accès à Internet est disponible : avec un portefeuille comme **Sparrow**, ou avec l'API de **mempool.space**.

```python
import requests

raw_hex = "02000000000101…"   # votre transaction signée (hexadécimal)

# Réseau de test ; pour le réseau principal : https://mempool.space/api/tx
url = "https://mempool.space/testnet/api/tx"

resp = requests.post(url, data=raw_hex, timeout=20)
if resp.status_code == 200:
    print("TXID:", resp.text.strip())
else:
    print("Erreur:", resp.status_code, resp.text)
```

---

## Pourquoi

Le but n'est pas de remplacer Internet, mais de montrer qu'**une transaction Bitcoin peut passer d'un pays à l'autre sans lui** : si une région était coupée du monde, ses habitants pourraient toujours transmettre leurs transactions à quelqu'un, quelques kilomètres plus loin, capable de les diffuser.

**Résilience.**

Merci à Nicolas Jaume, Synthex, Bitcoinizam, Plan B Network, au réseau Gaulix et à l'association Bitcoin Lille.
