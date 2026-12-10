# Transaction Bitcoin via un réseau mesh

**📖 Le tutoriel complet, pas à pas : [profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/)**
**🎬 La conférence en vidéo : [Les réseaux mesh pour Bitcoin (B on Lille)](https://youtu.be/G5K_4mL__Y4?t=630)**

> 🇬🇧 *Send a signed Bitcoin transaction without Internet, over a LoRa / Meshtastic mesh network. The sender splits the raw transaction into small chunks, the receiver reassembles and verifies it, then broadcasts it to the Bitcoin network. Full step-by-step guide (in French): [profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/).*

---

## Ce qui a été réalisé

Le 27 septembre 2025, pendant la conférence « Les réseaux mesh pour Bitcoin » du **B on Lille**, une transaction Bitcoin signée a été envoyée depuis la Belgique et reçue en France, **en direct et sans Internet**, par ondes radio. Une première lors d'une conférence Bitcoin.

- **Le trajet** : partie de Belgique, la transaction a traversé la frontière et a été reçue **à 1,7 km de là, à Bailleul**.
- **Le matériel** : de **petits appareils LoRa** (cartes Heltec V3), une vingtaine d'euros chacun.
- **Le chemin** : **trois appareils relais** entre l'émetteur et le récepteur.
- **Le terrain** : un relief **plutôt vallonné**, peu favorable aux ondes radio.

Malgré cela, la transaction est arrivée complète en quelques secondes, a été vérifiée, puis diffusée sur le réseau Bitcoin.

---

## Les deux programmes

Un réseau mesh ne transporte que de très petits messages (moins d'une centaine de caractères). Or, une transaction Bitcoin signée est bien plus longue : il faut donc la découper, l'envoyer morceau par morceau, puis la reconstituer à l'arrivée.

| Fichier | Rôle | Pour qui |
|---|---|---|
| `Gaulix B.ipynb` | **Émetteur** : découpe la transaction et l'envoie | La personne **sans accès à Internet** (coupure, zone blanche, catastrophe naturelle, censure…) |
| `Gaulix A.ipynb` | **Récepteur** : écoute, rassemble, vérifie, affiche | La personne **qui a accès à Internet**, ou l'aura plus tard |

Entre les deux, des relais Meshtastic transmettent les messages de proche en proche : chacun répète ce qu'il entend. Cela permet de franchir des distances bien plus grandes que la portée d'un seul appareil (environ 150 m en pleine ville à hauteur habituelle, jusqu'à plusieurs kilomètres avec des relais en hauteur).

👉 Chaque bloc de code est expliqué ligne par ligne sur **[profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/)**.

---

## Démarrage rapide

### 1. Le matériel

Deux appareils LoRa (un pour envoyer, un pour recevoir), flashés avec le firmware **Gaulix**, un « sous-réseau » français de [Meshtastic](https://github.com/meshtastic/firmware).

- Tutoriel pas à pas : [Gaulix pour les noobs](https://gaulix.fr/gaulix-pour-les-noobs/)
- Flasher depuis le navigateur : [flasher.meshtastic.org](https://flasher.meshtastic.org/)
- Appareil non reconnu en USB ? Installez le [pilote CP210x de Silicon Labs](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads).

### 2. Le logiciel

Installez [Anaconda](https://www.anaconda.com/download), puis lancez **Jupyter Notebook**. Ouvrez `Gaulix B.ipynb` sur l'ordinateur émetteur et `Gaulix A.ipynb` sur l'ordinateur récepteur. Chaque cellule s'exécute avec **Maj + Entrée**, de haut en bas ; le bouton **■ (Stop)** arrête une cellule qui tourne en boucle.

### 3. Les premières cellules (communes aux deux fichiers)

```python
# Bibliothèques (une seule fois)
!pip install ipywidgets
!pip install pyserial
!pip install meshtastic
```

```python
# Trouver le port USB de l'appareil : lancez sans l'appareil, puis avec
import serial.tools.list_ports
for port in serial.tools.list_ports.comports():
    print(port.device)
```

```python
# Première utilisation seulement : autorise l'envoi des messages sur le port USB, puis redémarre
!python -m meshtastic --port COM9 --set device.serialEnabled true --reboot

# Facultatif : vérifie que l'ordinateur dialogue bien avec l'appareil
!python -m meshtastic --port COM9 --info
```

⚠️ Remplacez `COM9` (ou `COM6` dans le récepteur) par le port de **votre** appareil, dans toutes les cellules du script.

### 4. Envoyer (Gaulix B)

```python
value = 1   # 0 = simple message texte (test), 1 = transaction Bitcoin

btc_message = "votre transaction Bitcoin signée (hexadécimal)"
```

### 5. Recevoir (Gaulix A)

Lancez les cellules : le programme écoute sans fin jusqu'à ce que vous l'arrêtiez avec **■ (Stop)**, ce qui libère proprement le port USB.

---

## Comment ça marche

**Côté émetteur**

1. Le script calcule une **empreinte** de la transaction : les 7 premiers caractères de son SHA-256. Elle sert à vérifier l'intégrité à l'arrivée, et d'étiquette pour ne pas mélanger deux transactions envoyées en même temps.
2. Un message ne doit pas dépasser **94 caractères**, dont **24 réservés à l'en-tête** : la transaction est donc découpée en morceaux de **70 caractères** (un compromis entre taux d'erreurs et nombre de morceaux ; ces valeurs sont modifiables).
3. Chaque morceau part avec son en-tête, avec **5 secondes de pause** entre deux envois pour éviter que les messages se télescopent :

```
BTC <longueur totale> <empreinte> <n° du morceau>/<nombre de morceaux> <morceau>
```

**Côté récepteur**

1. Le script lit le journal de l'appareil et **recolle les lignes coupées** (chaque vraie ligne commence par `DEBUG`, `INFO` ou `WARN`).
2. Il ne garde que les messages texte commençant par `BTC` et lit leur en-tête.
3. Il **contrôle la longueur** de chaque morceau (70 caractères, sauf le dernier) et écarte les morceaux incomplets ; chaque morceau valide est confirmé par un `ACK`.
4. Il **supprime les doublons** et range les morceaux par empreinte : ils peuvent arriver **dans le désordre**.
5. Quand tous les morceaux sont là, il les recolle, **recalcule l'empreinte** et la compare à celle envoyée. Si elles sont identiques, la transaction s'affiche ; sinon, une empreinte invalide est signalée.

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

Ici : une transaction de **382 caractères**, d'empreinte **`fe75ebe`**, découpée en **6 morceaux** (5 × 70 + 32).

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

Les 6 morceaux ont été reçus, recollés, et l'empreinte recalculée correspond : la transaction est intacte, prête à être diffusée.

---

## Diffuser la transaction

Dès qu'un accès à Internet est disponible : avec un portefeuille comme **Sparrow**, ou avec l'API de **[mempool.space](https://mempool.space/)** (le script complet se trouve à la fin de `Gaulix A.ipynb`).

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

Si tout va bien, mempool.space renvoie l'identifiant de la transaction (TXID).

---

## Difficultés rencontrées

- **La taille des messages est très limitée** → découpage en morceaux.
- **L'appareil est parfois surchargé** → un redémarrage est alors nécessaire.
- **Le journal de l'appareil est difficile à lire** (lignes coupées) → fonction qui recolle les lignes.
- **La communication entre appareils n'est pas toujours fiable** → empreinte SHA-256 qui garantit que la transaction reçue est exactement celle envoyée.

---

## Pourquoi

Le but n'est pas de remplacer Internet, mais de montrer qu'**une transaction Bitcoin peut passer d'un pays à l'autre sans lui** : si le Nord-Pas-de-Calais était coupé du monde, ses habitants pourraient toujours transmettre leurs transactions aux bitcoiners belges, quelques kilomètres plus loin, capables de les diffuser.

**Résilience.** *Don't trust, verify.*

---

Merci à Nicolas Jaume, [Synthex](https://x.com/synthex21) (concepteur des modules utilisés), Bitcoinizam, Plan B Network, au réseau Gaulix et à l'association [Bitcoin Lille](https://www.bitcoinlille.fr/).

**📖 [profedustream.com/reseau-mesh](https://profedustream.com/reseau-mesh/)** · **🎬 [La conférence en vidéo](https://youtu.be/G5K_4mL__Y4?t=630)**
