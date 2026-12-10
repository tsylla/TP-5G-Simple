# TP : Prise en main d'un réseau 5G SA simulé avec OpenAirInterface (RFsimulator)

> **Durée :** 2 h · **Public :** T2 G1 & G2 · **Travail :** en binôme
> **Prérequis :** bases de Linux et de Docker / Docker Compose, notions d'architecture 5G (cours)

## Objectifs

À la fin de ce TP, vous serez capables de :

1. identifier les paramètres clés d'un cœur de réseau 5G (identité du réseau, tranche, DNN, abonnés) et vérifier leur cohérence avec le gNB et les UE ;
2. déployer un réseau 5G SA complet (5GC, gNB, 2 UE) avec Docker Compose et vérifier l'enregistrement des UE ;
3. mesurer le débit de bout en bout depuis les UE ;
4. dégrader le canal radio d'un UE avec l'émulateur de canal du RFsimulator et observer l'adaptation de lien (MCS, BLER) ;
5. comparer et interpréter les performances avant et après dégradation.

## Sommaire

- [Glossaire](#glossaire)
- [Préparation de l'environnement](#préparation-de-lenvironnement)
- [Partie 0 : Contexte et architecture](#partie-0--contexte-et-architecture-10-min)
- [Partie 1 : Vérification de la configuration du cœur](#partie-1--vérification-de-la-configuration-du-cœur-15-min)
- [Partie 2 : Déploiement du réseau](#partie-2--déploiement-du-réseau-20-min)
- [Partie 3 : Mesures de référence](#partie-3--mesures-de-référence-20-min)
- [Partie 4 : Dégradation du canal](#partie-4--dégradation-du-canal-25-min)
- [Partie 5 : Nouvelles mesures et comparaison](#partie-5--nouvelles-mesures-et-comparaison-10-min)
- [Partie 6 : Synthèse](#partie-6--synthèse-10-min)
- [Fin de séance](#fin-de-séance)

---

## Glossaire

| Abréviation | Signification | Rôle dans ce TP |
|---|---|---|
| 5G SA | 5G *Standalone* | Mode où le gNB se raccorde directement à un cœur 5G, sans réseau 4G |
| 5GC | *5G Core* | Cœur de réseau 5G |
| NR | *New Radio* | Interface radio de la 5G |
| OAI | OpenAirInterface | Implémentation open source du RAN et du cœur 5G |
| RAN | *Radio Access Network* | Réseau d'accès radio (ici : le gNB) |
| gNB | *next generation NodeB* | Station de base 5G |
| UE | *User Equipment* | Terminal utilisateur |
| RFsim | *RF simulator* | Remplace la carte radio : les échantillons IQ circulent en TCP entre gNB et UE |
| IQ | *In-phase / Quadrature* | Échantillons complexes du signal radio en bande de base |
| AMF | *Access and Mobility Management Function* | Gère l'enregistrement et la mobilité des UE |
| SMF | *Session Management Function* | Gère les sessions PDU et l'allocation d'adresse IP aux UE |
| UPF | *User Plane Function* | Achemine le trafic utilisateur entre le gNB et le réseau de données |
| DN | *Data Network* | Réseau de données externe (ici : le conteneur `ext-dn`) |
| PLMN | *Public Land Mobile Network* | Identifiant de l'opérateur, formé du MCC et du MNC |
| MCC | *Mobile Country Code* | Indicatif pays (3 chiffres) |
| MNC | *Mobile Network Code* | Indicatif opérateur (2 ou 3 chiffres) |
| TAC | *Tracking Area Code* | Code de la zone de suivi à laquelle appartient la cellule |
| S-NSSAI | *Single Network Slice Selection Assistance Information* | Identifiant d'une tranche de réseau, formé du SST et du SD |
| SST | *Slice/Service Type* | Type de tranche (1 = eMBB) |
| SD | *Slice Differentiator* | Différencie plusieurs tranches de même SST |
| eMBB | *enhanced Mobile Broadband* | Usage haut débit mobile |
| DNN | *Data Network Name* | Nom du réseau de données demandé par l'UE (équivalent 5G de l'APN 4G) |
| PDU | *Protocol Data Unit* | Une session PDU relie l'UE au DN à travers l'UPF |
| IMSI | *International Mobile Subscriber Identity* | Identité permanente de l'abonné (MCC + MNC + numéro) |
| K | Clé secrète de l'abonné | Partagée entre la carte SIM et le cœur, sert à l'authentification |
| OPc | Clé opérateur dérivée | Utilisée avec K par l'algorithme d'authentification (MILENAGE) |
| UICC | *Universal Integrated Circuit Card* | Carte SIM ; ici simulée par un fichier de configuration |
| NGAP | *NG Application Protocol* | Signalisation entre gNB et AMF (interface N2) |
| GTP-U | *GPRS Tunnelling Protocol, User plane* | Tunnel du trafic utilisateur entre gNB et UPF (interface N3) |
| TUN | Interface tunnel | Interface réseau virtuelle de l'UE (`oaitun_ue1`) qui porte le trafic de la session PDU |
| DL / UL | *Downlink / Uplink* | Sens descendant (vers l'UE) / montant (vers le réseau) |
| PRB | *Physical Resource Block* | Bloc de ressources radio (12 sous-porteuses) |

| UDP | *User Datagram Protocol* | Protocole de transport sans contrôle de congestion : l'émetteur envoie à débit fixe, les pertes sont visibles |
| RNTI | *Radio Network Temporary Identifier* | Identifiant temporaire d'un UE dans la cellule, utilisé dans les logs MAC du gNB |
| MCS | *Modulation and Coding Scheme* | Couple modulation / taux de codage choisi par le gNB pour chaque transmission |
| BLER | *Block Error Rate* | Taux de blocs de transport reçus en erreur |
| HARQ | *Hybrid Automatic Repeat reQuest* | Mécanisme de retransmission rapide de la couche MAC |
| SNR | *Signal-to-Noise Ratio* | Rapport signal sur bruit, en dB |

| CQI | *Channel Quality Indicator* | Indicateur de qualité du canal DL remonté par l'UE au gNB |
| AWGN | *Additive White Gaussian Noise* | Bruit blanc gaussien additif, ajouté au signal par l'émulateur de canal |
| T310 | Temporisateur RRC | Déclenché quand l'UE perd la qualité radio ; à son expiration, l'UE perd le lien (*Radio Link Failure*) |

---

## Préparation de l'environnement

### Vérification des prérequis

```bash
docker --version
docker compose version      # v2.36 ou plus récent requis
git --version
```

Votre utilisateur doit pouvoir lancer Docker sans `sudo` (`docker ps` ne doit pas renvoyer d'erreur de permission).

### Récupération des fichiers

Le scénario est repris du dépôt officiel d'OpenAirInterface (`ci-scripts/yaml_files/5g_rfsimulator`). Ce dépôt étant très volumineux, les seuls fichiers nécessaires au TP ont été regroupés dans le dépôt du TP :

```bash
cd ~
git clone https://github.com/tsylla/TP-5G-Simple.git tp-5g-rfsim
```

### Placement dans le dossier du scénario

**Toutes les commandes du TP se lancent depuis ce dossier**, car le compose référence les fichiers de configuration par des chemins relatifs.

```bash
cd ~/tp-5g-rfsim
ls -R
```

Vous devez obtenir l'arborescence suivante :

```
tp-5g-rfsim/
├── README.md                  # ce guide
├── docker-compose.yaml        # compose OAI adapté : cœur, gNB, 2 UE avec émulateur de canal
├── mini_nonrf_config.yaml     # configuration du cœur (AMF, SMF, UPF)
├── oai_db.sql                 # base des abonnés
├── mysql-healthcheck.sh       # test de bon démarrage de la base
└── conf/
    ├── gnb.sa.band78.106prb.rfsim.yaml   # configuration du gNB
    └── nrue.uicc.yaml                    # configuration des UE (carte SIM, modèle de canal)
```

Les deux UE partagent le même fichier `nrue.uicc.yaml`. Les paramètres propres à chaque UE (IMSI, adresse du gNB, options) sont passés en ligne de commande dans le compose.

### Téléchargement des images

Le téléchargement des images peut prendre plusieurs minutes : lancez-le dès maintenant, il se poursuivra pendant la partie 0.

```bash
docker compose pull
docker images | grep -E "oai|mysql"
```

---

## Partie 0 : Contexte et architecture (10 min)

Dans ce TP, tout le réseau 5G tourne dans des conteneurs Docker sur une seule machine. Le lien radio n'est pas réel : le **RFsimulator** transporte les échantillons IQ entre le gNB et les UE par TCP. Toute la pile protocolaire (couche physique, MAC, RLC, PDCP, RRC, NAS) est en revanche exécutée normalement.

```
                       réseau "public" 192.168.71.128/26
   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
   │  MySQL   │  │   AMF    │  │   SMF    │  │   UPF    │──── réseau "traffic" ────┐
   │ (abonnés)│  │          │  │          │  │          │      192.168.72.128/26   │
   └──────────┘  └────┬─────┘  └──────────┘  └────┬─────┘                    ┌─────┴────┐
                      │ N2 (NGAP)                 │ N3 (GTP-U)               │  ext-dn  │
                 ┌────┴───────────────────────────┴───-┐                     │ (DN, N6) │
                 │              gNB (rfsim)            │                     └──────────┘
                 └──────────┬──────────────┬───────────┘
                     IQ/TCP │              │ IQ/TCP
                     ┌──────┴─────┐  ┌─────┴──────┐
                     │   UE 1     │  │   UE 2     │
                     │ oaitun_ue1 │  │ oaitun_ue1 │
                     └────────────┘  └────────────┘
```

Les adresses IP utiles :

| Conteneur | Rôle | Adresse IP |
|---|---|---|
| `rfsim5g-mysql` | Base des abonnés | 192.168.71.131 |
| `rfsim5g-oai-amf` | AMF | 192.168.71.132 |
| `rfsim5g-oai-smf` | SMF | 192.168.71.133 |
| `rfsim5g-oai-upf` | UPF | 192.168.71.134 / 192.168.72.134 |
| `rfsim5g-oai-ext-dn` | Réseau de données | 192.168.72.135 |
| `rfsim5g-oai-gnb` | gNB | 192.168.71.140 |
| `rfsim5g-oai-nr-ue` | UE 1 | 192.168.71.150 |
| `rfsim5g-oai-nr-ue2` | UE 2 | 192.168.71.151 |

**Q0.1.** Sur le schéma, repérez le chemin suivi par un paquet IP envoyé par l'UE 1 vers `ext-dn`. Quelles fonctions du cœur traverse-t-il ? Lesquelles n'interviennent que dans la signalisation ?

---

## Partie 1 : Vérification de la configuration du cœur (15 min)

Depuis le dossier du TP (`~/tp-5g-rfsim`), les fichiers suivants nous intéressent :

| Fichier | Contenu |
|---|---|
| `docker-compose.yaml` | Description des conteneurs, des réseaux et des fichiers montés |
| `mini_nonrf_config.yaml` | Configuration commune des fonctions du cœur (AMF, SMF, UPF) |
| `oai_db.sql` | Base de données des abonnés, chargée au démarrage de MySQL |
| `conf/gnb.sa.band78.106prb.rfsim.yaml` | Configuration du gNB (PLMN, TAC, tranche, adresse de l'AMF, paramètres radio) |
| `conf/nrue.uicc.yaml` | Configuration des UE : carte SIM simulée (IMSI, K, OPc, DNN, tranche) et modèle de canal |

### 1.1 Identité du réseau et tranche

Ouvrez `mini_nonrf_config.yaml` et relevez les paramètres suivants :

```bash
grep -n -i -E "mcc|mnc|tac|sst|sd:|dnn|ipv4_subnet" mini_nonrf_config.yaml
```

| Paramètre | Valeur relevée |
|---|---|
| MCC | |
| MNC | |
| TAC | |
| SST | |
| SD | |
| DNN | |
| Plage d'adresses IP des UE | |

### 1.2 Abonnés

Les abonnés autorisés sont déclarés dans la table `users`. La base en contient plusieurs ; affichez uniquement les deux utilisés dans ce TP :

```bash
grep -E "INSERT INTO \`users\` VALUES \('20899010000110[01]'" oai_db.sql
```

Dans chaque ligne, le premier champ est l'IMSI, le premier champ en `0x...` est la clé K (colonne `key`) et le dernier champ en `0x...` est l'OPc (colonne `OPc`). La liste complète des colonnes est donnée par :

```bash
sed -n '/CREATE TABLE `users`/,/;/p' oai_db.sql
```

Relevez l'IMSI, la clé K et l'OPc des deux abonnés : ils servent au tableau de cohérence ci-dessous.

### 1.3 Cohérence avec le gNB et les UE

Listez les services du compose, puis repérez les fichiers montés dans les conteneurs `oai-gnb`, `oai-nr-ue` et `oai-nr-ue2` ainsi que les options passées en ligne de commande (`USE_ADDITIONAL_OPTIONS`) :

```bash
docker compose config --services
grep -n -A15 "oai-gnb:" docker-compose.yaml
grep -n -A15 "oai-nr-ue:" docker-compose.yaml
grep -n -A15 "oai-nr-ue2:" docker-compose.yaml
```

Affichez ensuite les fichiers de configuration du gNB et des UE :

```bash
grep -n -i -E "mcc|mnc|tac|sst|sd:|amf_ip|ipv4" conf/gnb.sa.band78.106prb.rfsim.yaml
grep -n -A8 "uicc0" conf/nrue.uicc.yaml
```

Puis complétez le tableau de cohérence :

| Paramètre | Cœur (`mini_nonrf_config.yaml` / `oai_db.sql`) | gNB | UE 1 | UE 2 |
|---|---|---|---|---|
| IMSI | | – | | |
| MCC / MNC | | | *(déduits de l'IMSI)* | *(déduits de l'IMSI)* |
| TAC | | | – | – |
| SST / SD | | | | |
| DNN | | – | | |
| K / OPc | | – | | |

**Remarque.** Le fichier `nrue.uicc.yaml` contient un IMSI, mais l'option `--uicc0.imsi` du compose est prioritaire sur la valeur du fichier. C'est ce qui permet aux deux UE de partager le même fichier tout en ayant des identités différentes.

**Q1.1.** Que se passerait-il si l'OPc d'un UE différait de celui enregistré dans la base ? À quelle étape l'erreur apparaîtrait-elle ?

---

## Partie 2 : Déploiement du réseau (20 min)

Le déploiement se fait **par étapes**, dans l'ordre suivant : cœur, puis gNB, puis UE. Attendez que chaque étape soit stable avant de passer à la suivante.

### 2.1 Cœur de réseau

```bash
docker compose up -d mysql oai-amf oai-smf oai-upf oai-ext-dn
watch docker compose ps -a
```

Attendez que tous les conteneurs soient à l'état `Up (healthy)` (Ctrl+C pour quitter `watch`).

### 2.2 gNB

```bash
docker compose up -d oai-gnb
docker logs rfsim5g-oai-amf 2>&1 | grep -A6 "gNBs' Information"
```

### 2.3 UE

Démarrez le premier UE et suivez ses logs :

```bash
docker compose up -d oai-nr-ue
docker logs -f rfsim5g-oai-nr-ue
```

Observez les logs jusqu'à l'obtention d'une adresse IP, puis quittez avec Ctrl+C. Démarrez ensuite le second UE :

```bash
docker compose up -d oai-nr-ue2
docker compose ps -a
```

### 2.4 Vérifications

Enregistrement des UE vus par l'AMF :

```bash
docker logs rfsim5g-oai-amf 2>&1 | grep -A6 "UEs' Information" | tail -8
```

Interface tunnel et adresse IP de chaque UE :

```bash
docker exec rfsim5g-oai-nr-ue  ip -4 addr show oaitun_ue1
docker exec rfsim5g-oai-nr-ue2 ip -4 addr show oaitun_ue1
```

Connectivité de bout en bout vers le réseau de données :

```bash
docker exec rfsim5g-oai-nr-ue  ping -I oaitun_ue1 -c 5 192.168.72.135
docker exec rfsim5g-oai-nr-ue2 ping -I oaitun_ue1 -c 5 192.168.72.135
```

| | UE 1 | UE 2 |
|---|---|---|
| gNB connecté à l'AMF (oui / non) | | |
| État dans l'AMF | | |
| Adresse IP (`oaitun_ue1`) | | |
| RTT moyen du ping (ms) | | |

---

## Partie 3 : Mesures de référence (20 min)

On mesure ici les performances des deux UE **avant toute dégradation du canal**. Ces valeurs serviront de référence en partie 5.

Les mesures se font avec `iperf` en **UDP** : l'émetteur envoie à un débit fixé, et le récepteur indique le débit reçu, la gigue et le taux de pertes.

### 3.1 Préparation

Vérifiez que `iperf` est disponible dans les conteneurs :

```bash
docker exec rfsim5g-oai-nr-ue    which iperf
docker exec rfsim5g-oai-ext-dn   which iperf
```

Récupérez les adresses IP des UE dans des variables du shell :

```bash
UE1_IP=$(docker exec rfsim5g-oai-nr-ue  ip -4 -o addr show oaitun_ue1 | awk '{print $4}' | cut -d/ -f1)
UE2_IP=$(docker exec rfsim5g-oai-nr-ue2 ip -4 -o addr show oaitun_ue1 | awk '{print $4}' | cut -d/ -f1)
DN_IP=192.168.72.135
echo "UE1=$UE1_IP  UE2=$UE2_IP  DN=$DN_IP"
```

Dans un **second terminal**, suivez les statistiques MAC du gNB pendant toute la partie :

```bash
docker logs -f --since 1s rfsim5g-oai-gnb 2>&1 | grep -E "RNTI|dlsch_rounds|ulsch_rounds"
```

Le gNB affiche périodiquement, pour chaque UE identifié par son RNTI, le nombre de transmissions HARQ, le BLER et le MCS utilisé en DL (`dlsch_...`) et en UL (`ulsch_...`).

### 3.2 Recherche de la capacité DL de l'UE 1

Lancez un serveur `iperf` UDP dans l'UE 1, lié à son adresse tunnel :

```bash
docker exec -d rfsim5g-oai-nr-ue iperf -s -u -i 1 -B $UE1_IP
```

Depuis le réseau de données, envoyez du trafic vers l'UE 1 à débit croissant (20 s par essai) :

```bash
docker exec rfsim5g-oai-ext-dn iperf -c $UE1_IP -u -b 1M  -t 20 -i 1
docker exec rfsim5g-oai-ext-dn iperf -c $UE1_IP -u -b 5M  -t 20 -i 1
docker exec rfsim5g-oai-ext-dn iperf -c $UE1_IP -u -b 10M -t 20 -i 1
```

Le rapport du serveur (débit reçu, gigue, pertes) s'affiche à la fin de la sortie du client.

| Débit demandé | Débit reçu | Gigue (ms) | Pertes (%) |
|---|---|---|---|
| 1 Mb/s | | | |
| 5 Mb/s | | | |
| 10 Mb/s | | | |

Choisissez un **débit de référence** nettement inférieur à la saturation (sans pertes). Notez-le : il sera réutilisé pour toutes les mesures suivantes.

Enregistrez-le dans une variable du shell (exemple pour 3 Mb/s) :

```bash
D=3M
```

### 3.3 Mesures de référence DL et UL

Pour chaque UE, lancez **un seul test à la fois**, au débit de référence `$D`, et relevez en parallèle le MCS et le BLER affichés par le gNB.

Downlink, UE 1 puis UE 2 :

```bash
docker exec rfsim5g-oai-ext-dn iperf -c $UE1_IP -u -b $D -t 20 -i 1

docker exec -d rfsim5g-oai-nr-ue2 iperf -s -u -i 1 -B $UE2_IP
docker exec rfsim5g-oai-ext-dn iperf -c $UE2_IP -u -b $D -t 20 -i 1
```

Uplink : le serveur tourne cette fois dans le réseau de données, et le client dans l'UE.

```bash
docker exec -d rfsim5g-oai-ext-dn iperf -s -u -i 1 -B $DN_IP

docker exec rfsim5g-oai-nr-ue  iperf -c $DN_IP -u -b $D -t 20 -i 1 -B $UE1_IP
docker exec rfsim5g-oai-nr-ue2 iperf -c $DN_IP -u -b $D -t 20 -i 1 -B $UE2_IP
```

Pour savoir quel RNTI correspond à quel UE, observez dans le second terminal **l'UE dont les compteurs augmentent** pendant le test.

| | UE 1 DL | UE 1 UL | UE 2 DL | UE 2 UL |
|---|---|---|---|---|
| RNTI | | | | |
| Débit reçu (Mb/s) | | | | |
| Pertes (%) | | | | |
| MCS | | | | |
| BLER | | | | |
| SNR UL (dB) | – | | – | |

**Q3.1.** Le MCS est-il choisi par l'UE ou par le gNB ? Sur quelles informations s'appuie ce choix en DL, et en UL ?

---

## Partie 4 : Dégradation du canal (25 min)

L'émulateur de canal du RFsimulator (option `chanmod`) applique un modèle de canal aux échantillons IQ **reçus** par chaque conteneur. On va ajouter du bruit sur le canal reçu par l'UE 1, ce qui dégrade uniquement **son lien DL**. L'UE 2 n'est pas modifié et sert de **témoin**.

Le modèle se pilote à chaud par une console telnet ouverte par chaque UE sur le port 9090 (option `--telnetsrv`), sans redémarrage.

### 4.1 Connexion à la console de l'UE 1

Depuis la machine hôte, dans un **troisième terminal** :

```bash
telnet 192.168.71.150 9090
```

Affichez le modèle de canal en cours :

```
channelmod show current
```

La commande affiche deux modèles. Seul le modèle d'indice `0` (`rfsimu_channel_enB0`, `model owner: rfsimulator`) est utilisé par l'UE : il s'applique au signal qu'il reçoit du gNB, donc au DL. Le modèle `1` (`model owner: not set`) n'est pas utilisé.

Sur la ligne `max Doppler: ... path loss: ... noise: ...` du modèle 0, relevez :

| Champ | Valeur initiale |
|---|---|
| Type de modèle | |
| `path loss` (dB) | |
| `noise` (dB) | |

Le champ `noise` correspond au paramètre `noise_power_dB` que vous allez modifier. Sa valeur initiale est fixée dans la section `channelmod` de `conf/nrue.uicc.yaml`.

### 4.2 Trafic de fond

Pour que le gNB adapte le MCS, il faut du trafic DL vers l'UE 1. Depuis le premier terminal, lancez un flux UDP au débit de référence `$D` pendant 10 minutes, en arrière-plan :

```bash
docker exec -d rfsim5g-oai-ext-dn iperf -c $UE1_IP -u -b $D -t 600
```

Gardez le second terminal (statistiques MAC du gNB) visible.

### 4.3 Dégradation progressive

Dans la console telnet, augmentez le bruit palier par palier. **Attendez environ 10 s** après chaque modification avant de relever le MCS et le BLER DL des deux UE dans les logs du gNB.

```
channelmod modify 0 noise_power_dB <valeur>
channelmod show current
```

Vérifiez à chaque fois que le champ `noise` du modèle 0 a bien pris la nouvelle valeur.

| `noise_power_dB` | MCS DL UE 1 | BLER DL UE 1 | MCS DL UE 2 (témoin) |
|---|---|---|---|
| valeur initiale (-19) | | | |
| -15 | | | |
| -10 | | | |
| -5 | | | |
| 0 | | | |
| 5 | | | |

> ⚠️ **Ne dépassez pas les paliers proposés.** Avec un bruit trop fort, l'UE perd la synchronisation : le temporisateur T310 expire et le lien radio tombe. Si les logs de l'UE 1 signalent une perte de synchronisation, revenez immédiatement au palier précédent.

### 4.4 Choix du point de fonctionnement dégradé

Choisissez le palier où le MCS de l'UE 1 a **nettement baissé** sans perte de lien. **Laissez le canal sur cette valeur** : la partie 5 se fait dans ces conditions. Notez la valeur retenue : `noise_power_dB = ______`.

Arrêtez le trafic de fond :

```bash
docker exec rfsim5g-oai-ext-dn pkill iperf
```

Pour revenir plus tard au canal de départ, remettez la valeur initiale relevée en 4.1 :

```
channelmod modify 0 noise_power_dB -19
```

**Q4.1.** Comment le MCS et le BLER de l'UE 1 évoluent-ils quand le bruit augmente ? Par quels retours de l'UE (CQI, acquittements HARQ) le gNB détecte-t-il la dégradation ? Pourquoi l'UE 2 n'est-il pas affecté ?

---

## Partie 5 : Nouvelles mesures et comparaison (10 min)

Le canal de l'UE 1 est toujours sur le point dégradé choisi en 4.4. Refaites les mesures DL de la partie 3, au même débit de référence `$D`, en relevant le MCS et le BLER dans les logs du gNB :

```bash
docker exec rfsim5g-oai-ext-dn iperf -c $UE1_IP -u -b $D -t 20 -i 1
docker exec rfsim5g-oai-ext-dn iperf -c $UE2_IP -u -b $D -t 20 -i 1
```

Reportez les valeurs de référence (partie 3) et les nouvelles valeurs :

| | UE 1 référence | UE 1 dégradé | UE 2 référence | UE 2 (témoin) |
|---|---|---|---|---|
| MCS DL | | | | |
| BLER DL | | | | |
| Débit reçu (Mb/s) | | | | |
| Pertes (%) | | | | |

**Q5.1.** Comparez les résultats de l'UE 1 avant et après dégradation. À débit demandé identique, comment la baisse du MCS se traduit-elle sur le débit reçu et les pertes ? Que se passerait-il si le débit demandé dépassait la capacité du lien dégradé ?

---

## Partie 6 : Synthèse (10 min)

**Q6.1.** Schématisez la boucle d'adaptation de lien observée dans ce TP : qui mesure quoi, qui décide du MCS, et quel est l'effet sur le débit.

**Q6.2.** Dans un réseau réel, quelles situations produiraient la même dégradation que celle simulée en partie 4 ?

**Q6.3.** Citez deux limites du RFsimulator par rapport à un déploiement avec une vraie radio.

---

## Fin de séance

Arrêtez et supprimez les conteneurs et les réseaux créés :

```bash
docker compose down
docker ps -a | grep rfsim5g
```

La seconde commande ne doit plus rien renvoyer.