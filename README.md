# TP 2 : Câblage réseau (Cisco Packet Tracer)

- **Module :** Travaux Pratiques de Réseaux et Protocoles
- **Établissement :** IFAG Higher Institute (2ème année LMI)
- **Outil :** Cisco Packet Tracer 8.2.2
- **Fichier de simulation :** [`TP2.pkt`](TP2.pkt)

---

## Objectifs

Mettre en œuvre le câblage physique d'un site composé de deux bâtiments (`Corporate Office` et `Office Building`) sous Cisco Packet Tracer :
- Réaliser le **câblage horizontal** (prises murales RJ45 `Copper Wall Mount` vers panneaux de brassage) dans chaque bâtiment.
- Réaliser le **câblage vertical / inter-bâtiments** en **fibre optique** entre les armoires de brassage (`Rack`).
- Raccorder et brasser les équipements actifs (switchs `2960`, switchs modulaires `PT-EMPTY` équipés de modules cuivre/fibre et serveur).
- Valider la connectivité réseau (`ping`) et l'accès applicatif (`HTTPS`) entre les postes des deux bâtiments, puis analyser les couches OSI en mode simulation.

---

## Plan d'adressage

| Équipement | Bâtiment / Emplacement | Interface | Adresse IP | Masque |
| :--- | :--- | :--- | :--- | :--- |
| **PC0** | Corporate Office | `FastEthernet0` | `10.10.10.1` | `255.0.0.0` |
| **PC8** | Office Building | `FastEthernet0` | `10.10.10.2` | `255.0.0.0` |
| **Server0** | Corporate Office (Rack) | `GigabitEthernet1` (optique) | `10.10.10.254` | `255.0.0.0` |

---

## Déroulement des manipulations

### 1. Préparation de l'environnement physique (Manipulation 0)

Création du site dans la vue **Physical** (`Home City`) avec deux bâtiments distincts (`Corporate Office` et `Office Building`), chacun équipé d'un local technique (`Wiring Closet`) contenant une armoire de brassage (`Rack`).

![Site avec deux bâtiments](images/01-site-deux-batiments.png)

![Rack dans le Wiring Closet](images/02-rack-wiring-closet.png)

---

### 2. Câblage horizontal et liaison fibre inter-bâtiments (Manipulation 1)

- Installation des prises murales RJ45 (`Copper Wall Mount`) dans les bureaux et raccordement aux postes de travail via câbles droits (`Copper Straight-Through`).
- Montage d'un panneau de brassage cuivre (`Patch Panel0`) et d'un tiroir optique (`Patch Panel1`) dans chaque rack, puis tirage des câbles horizontaux côté arrière (`Punch Down`).

![Panneaux de brassage cuivre et optique dans le rack](images/03-brassage-rack-panels.png)

- Interconnexion des deux bâtiments en **fibre optique** entre les tiroirs optiques de leurs racks respectifs.

![Liaison fibre optique entre les deux bâtiments](images/04-liaison-fibre-batiments.png)

---

### 3. Exploitation du câblage, raccordement actif et tests (Manipulation 2)

- Ajout dans chaque rack d'un commutateur **Catalyst 2960** et d'un commutateur modulaire **PT-EMPTY** (doté des modules `PT-SWITCH-NM-1CGE` et `PT-SWITCH-NM-1FGE`), puis brassage en façade vers les panneaux RJ45 et optiques.

![Brassage complet dans le rack](images/05-brassage-complet-rack.png)

- Attribution des adresses IP statiques (`10.10.10.1/8` et `10.10.10.2/8`) et vérification de la connectivité de bout en bout entre les deux bâtiments via `ping`.

![Test ping entre les deux bâtiments](images/06-test-ping-inter-batiments.png)

- Ajout d'un serveur (`Server0`, IP `10.10.10.254/8`) raccordé en fibre optique (`PT-HOST-NM-1FGE`) au switch `PT-EMPTY`, activation du service **HTTPS** et consultation de la page `https://10.10.10.254/index.html` depuis un poste client.

![Accès web HTTPS vers le serveur](images/07-acces-web-https.png)

- Observation de l'encapsulation des couches du modèle OSI (Couche 7 HTTPS, Couche 4 TCP port 443, Couche 3 IP, Couche 2 Ethernet) dans le **Simulation Panel**.

![Analyse PDU HTTPS en mode simulation](images/08-simulation-pdu-https.png)

---

## Arborescence du dépôt

```text
TP2/
├── images/
│   ├── 01-site-deux-batiments.png
│   ├── 02-rack-wiring-closet.png
│   ├── 03-brassage-rack-panels.png
│   ├── 04-liaison-fibre-batiments.png
│   ├── 05-brassage-complet-rack.png
│   ├── 06-test-ping-inter-batiments.png
│   ├── 07-acces-web-https.png
│   └── 08-simulation-pdu-https.png
├── .gitignore
├── README.md
└── TP2.pkt