# HashPulse

**Mineur Xelis, DragonX, Parano1d, Blocknet, Firo, Kerrigan et Zecnero — CPU & GPU (OpenCL)**

![version](https://img.shields.io/badge/version-2.0.0-00c89b)
![support](https://img.shields.io/badge/CPU%20%2B%20GPU-00d4ff)
![dev tax](https://img.shields.io/badge/Dev%20Tax-1%25-ffa500)

HashPulse est un mineur performant supportant à la fois le **CPU** et le **GPU (OpenCL)**, le minage **solo** (daemon) et le minage en **pool** (Stratum ; protocole JSON-lines pour Blocknet).

| Coin | Algorithme | Format d'adresse | Moteur de hash |
|------|------------|------------------|----------------|
| Xelis (`--coin xelis`) | XelisHash V3 | `xel:...` ou adresse brute | disponible |
| DragonX (`--coin dragonx`, `drgx`) | RandomX, configuration Hush | `zs1...` (78 caractères) | disponible (CPU) |
| Parano1d (`--coin parano1d`, `noid`) | Poseidon2b | `o1...` (60 caractères) | disponible (CPU) |
| Blocknet (`--coin blocknet`, `bnt`) | Argon2id (2 GiB) | base58, 64 ou 68 octets décodés | disponible (CPU & GPU) |
| Firo (`--coin firo`, `xpm`) | FiroPoW (ProgPoW 0.9.4, programmes d'un bloc) | base58check `a…` (mainnet) ou `t…` (testnet), 34 caractères | disponible (CPU) |
| Kerrigan (`--coin kerrigan`, `krgn`) | Equihash 192,7 (BLAKE2b personnalisé « kerrigan ») | base58check `K…`, 34 caractères | disponible (CPU & GPU hybride) |
| Zecnero (`--coin zecnero`, `zmr`) | RandomX `rx/zecnero2` (v2.0.1) et `rx/zecnero`, sel Argon2d `ZecneroRX\x01` | adresse unifiée bech32m `nu1…` | disponible (CPU) |

Sans `--coin`, le coin est déduit du format de l'adresse. Quand le moteur de hash d'un coin n'est pas
intégré, HashPulse refuse de démarrer au lieu de soumettre des parts invalides à un pool.

---

## Sommaire

1. [Informations générales](#1-informations-générales)
2. [Commandes de démarrage rapide](#2-commandes-de-démarrage-rapide)
3. [Toutes les options](#3-toutes-les-options)
4. [Pools supportés](#4-pools-supportés)
5. [Dev Tax](#5-dev-tax-taxe-de-développement)
6. [Configuration d'environnement](#6-configuration-denvironnement)
7. [Guide GPU OpenCL](#7-guide-gpu-opencl)
8. [Fonctionnement sous Linux](#8-fonctionnement-sous-linux)

---

## 1. Informations générales

### Fichier exécutable

| | |
|---|---|
| **Nom (Windows)** | `HashPulse.exe` |
| **Taille** | ~5,2 MB |
| **Support GPU** | OpenCL inclus dans le binaire |
| **Nom (Linux)** | `HashPulse-linux-x86_64` (CPU, statique musl) et `HashPulse-linux-x86_64-gpu` (CPU+GPU, glibc ≥ 2.17) |

---

## 2. Commandes de démarrage rapide

> Remplacez `xel:VOTRE_ADRESSE` par votre adresse wallet Xelis.

### Solo Mining — Daemon local

```powershell
HashPulse.exe --daemon ws://127.0.0.1:8080 --address xel:VOTRE_ADRESSE
```

Minage solo via un daemon Xelis tournant localement sur le port 8080.

### Solo Mining — Daemon distant (TLS)

```powershell
HashPulse.exe --daemon wss://node.xelis.io/json_rpc --address xel:VOTRE_ADRESSE
```

Minage solo via un daemon Xelis distant avec chiffrement TLS.

### Solo Mining — Blocknet (core local)

```powershell
HashPulse.exe --daemon http://127.0.0.1:8332 --address VOTRE_ADRESSE_BLOCKNET
```

Blocknet se mine contre son propre core : l'API HTTP remplace le daemon Xelis. Le jeton
est lu dans `api.cookie` du répertoire du nœud (override avec `--api-token`, ou
`--api-cookie <fichier>` si le core n'est pas installé à l'endroit par défaut).
Voir [Blocknet](#blocknet-argon2id) pour le drapeau `-api` du core.

### Solo Mining — Firo (nœud firod local)

```powershell
HashPulse.exe --coin firo --daemon http://127.0.0.1:8382 --rpc-user VOTRE_RPCUSER --rpc-pass VOTRE_RPCPASSWORD --address VOTRE_ADRESSE_FIRO
```

Firo se mine soit contre un pool, soit contre son propre nœud : `--daemon` prend l'adresse
RPC de `firod` (port 8382 en mainnet), et les identifiants sont ceux de `firo.conf`
(`rpcuser` / `rpcpassword`). Ils peuvent aussi être écrits dans l'URL :
`--daemon http://rpcuser:rpcpass@127.0.0.1:8382`.
Voir `HashPulse-Guide.html` (livré dans l'archive) pour les prérequis de mémoire de FiroPoW.

### Pool Mining — Firo (WoolyPooly)

```powershell
HashPulse.exe --coin firo --pool stratum+tcp://pool.woolypooly.com:3104 --address VOTRE_ADRESSE_FIRO --threads 12
```

Le protocole est le Stratum « mode 0 » de Firo : la cible de part arrive dans chaque
`mining.notify`, et une part demande le `mix_hash` en plus du nonce — ce que seul un
moteur FiroPoW correct peut fournir.

### Pool Mining — DragonX (RandomX, configuration Hush)

```powershell
HashPulse.exe --coin dragonx --pool stratum+tcp://pool.dragonx.is:3433 --address VOTRE_ADRESSE_DRAGONX --threads 4
```

`--coin` est facultatif : une adresse `zs1…` désigne DragonX à elle seule. `:3433` pour les
petites rigs, `:3434` au-delà de 10 kH/s. En mode léger (par défaut), un thread rend ~18 H/s et
seize threads ~170 H/s sur un Ryzen 7 5700X ; la RAM reste sous 300 Mo quel que soit le nombre de
threads (un seul cache d'époque de 256 MiB, partagé, ~2 MiB par thread). HashPulse réduit
`--threads` si la RAM libre ne couvre pas le cache.

`--randomx-mode fast` ajoute un dataset de 2,3 GiB par époque et rend environ six fois plus
(~800 H/s à 8 threads, ~1 000 H/s à 16 sur le même CPU) pour 2,6 GiB de RAM ; le mineur reste
en mode léger si la RAM libre ne suffit pas.

```powershell
HashPulse.exe --coin dragonx --pool stratum+tcp://pool.dragonx.is:3433 --address VOTRE_ADRESSE_DRAGONX --randomx-mode fast --threads 8
```

### Pool Mining — Blocknet (BNTPool)

```powershell
HashPulse.exe --coin blocknet --pool stratum+tcp://bntpool.com:3333 --address VOTRE_ADRESSE_BLOCKNET --worker rig_01
```

### Pool Mining — Kerrigan (Equihash 192,7)

```powershell
HashPulse.exe --coin kerrigan --pool stratum+tcp://mine.kerriganpool.com:7203 --address VOTRE_ADRESSE_KERRIGAN --worker rig_01
```

Le solveur Equihash 192,7 tourne en CPU par défaut ; `--gpu` active le chemin hybride
(arbre de Wagner sur le GPU, recréation des indices sur un petit pool CPU). Le mot de passe
est libre sur les pools listés en [section 4](#kerrigan-equihash-1927).

### Pool Mining — Zecnero (RandomX, sel Zecnero)

```powershell
HashPulse.exe --coin zecnero --pool stratum+ssl://stratum.zecnero.org:3334 --address VOTRE_ADRESSE_ZECNERO --worker rig_01
```

Zecnero est un RandomX v1 d'amont dont le seul écart est le sel Argon2d qui initialise le
cache : la géométrie mémoire est donc celle de DragonX — 256 MiB de cache partagé par époque
et ~2 MiB par thread en mode léger, plus le dataset de 2,3 GiB du mode fast, **qui est le
défaut ici** : mesuré sur la machine de référence (8 cœurs / 16 threads, JIT, grandes pages) et **sur
l'exécutable livré lui-même**, 4 threads passent de ~300 H/s en léger à ~2 900 H/s en fast et le défaut de
16 threads rend **~5 820 H/s** en fast ; `--threads 8` seul retombe à ~4 490, `--threads 8 --pin-cores`
remonte à **~5 120** en rendant huit processeurs logiques au bureau. `--randomx-mode light` revient au cache seul, et le repli en mode léger reste automatique si la
RAM libre ne couvre pas 2,6 GiB. Le port TLS 3334 sert un
certificat auto-signé dont le DER publié est intégré au mineur et comparé octet à octet au certificat
présenté, donc la vérification
reste active et `--no-ssl-verify` n'est pas nécessaire. Le même pool en clair sur
`stratum+tcp://stratum.zecnero.org:3333` ; en solo, `zecnero-bridge` — le pont du projet, tenu à
côté de `zecnerod` — parle le même dialecte stratum sur `127.0.0.1:3333`.

`--coin` est facultatif : une adresse unifiée bech32m `nu1…` désigne Zecnero à elle seule. Une
clé transparente `N1…` et une adresse testnet `nutest1…` sont refusées avant toute connexion.

### Pool Mining — Vipor (France)

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE
```

Connexion au pool Vipor en France pour le minage en équipe.

### Pool Mining — K1Pool (Europe)

```powershell
HashPulse.exe --pool stratum+tcp://eu.xel.k1pool.com:9351 --address xel:VOTRE_ADRESSE
```

### Pool Mining — HeroMiners (Global)

```powershell
HashPulse.exe --pool stratum+tcp://xelis.herominers.com:1225 --address xel:VOTRE_ADRESSE
```

Serveurs régionaux disponibles : `eu`, `us`, `ru`, `hk`.

### Pool Mining — Kryptex (Europe)

```powershell
HashPulse.exe --pool stratum+tcp://xel-eu.kryptex.network:7019 --address xel:VOTRE_ADRESSE
```

8 serveurs régionaux : Global, EU, US, BR, SG, HK, RU, AE.

### Pool Mining — GrandPool (France)

```powershell
HashPulse.exe --pool stratum+tcp://fr.grandpool.io:2025 --address xel:VOTRE_ADRESSE --user-agent "rigel/1.4.5"
```

⚠️ GrandPool nécessite un user-agent whitelisté. Utilisez `--user-agent "rigel/1.4.5"` pour contourner la restriction. Serveurs : FR, KZ, US.

### GPU Mining — hybride CPU + GPU (défaut)

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --gpu
```

`--gpu` ajoute le GPU OpenCL. Sur Xelis et Blocknet, le CPU continue de tourner sur tous les cœurs (hybride) ; `--no-cpu` y mine au GPU seul. Kerrigan emploie un pool CPU réduit pour recréer les indices (voir [section 4](#kerrigan-equihash-1927)).

### GPU seul (CPU inactif)

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --gpu --no-cpu
```

`--no-cpu` éteint le CPU : seul le GPU OpenCL mine (<2 % d'overhead réseau). `--gpu --threads N` dimensionne l'hybride (N threads CPU + GPU).

### GPU avec intensité personnalisée

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --gpu --gpu-intensity 2048
```

Fixe le nombre de work-items GPU (chaque work-item utilise ~531 KB de VRAM). Le mode `auto`
est recommandé : il vise le plafond d'allocation unique de la carte, moins un work-group —
2880 work-items (1 493 Mo) sur la GTX 1060 6 Go mesurée, voir [section 7](#7-guide-gpu-opencl).

### GPU multiples

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --gpu --gpu-ids 0,1
```

Utilise les GPU 0 et 1 simultanément.

### Worker personnalisé

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --worker rig_01
```

Définit un nom de worker personnalisé pour identifier votre rig sur le pool.

---

## 3. Toutes les options

| Option | Description | Défaut |
|--------|-------------|--------|
| `--daemon <URL>` | URL du daemon/nœud pour le solo mining : WebSocket (`ws://`/`wss://`) pour Xelis, API HTTP du core pour Blocknet, RPC HTTP de `firod` pour Firo | **Requis (solo)** |
| `--pool <URL>` | URL du pool pour le pool mining : Stratum pour Xelis/DragonX/Parano1d/Firo/Kerrigan/Zecnero, lignes JSON pour Blocknet | **Requis (pool)** |
| `--address <ADDR>` | Adresse wallet du coin miné, pour recevoir les récompenses | **Obligatoire** |
| `--coin <NOM>` | Coin à miner : `xelis`, `dragonx`, `parano1d`, `blocknet`, `firo`, `kerrigan`, `zecnero` | déduit de l'adresse |
| `--worker <NAME>` | Nom du worker visible sur le pool | `worker1` |
| `--threads <N>` | Nombre de threads CPU pour le minage | auto (nb cœurs logiques, en priorité arrière-plan pour Xelis ; Blocknet : cœurs physiques +1 SMT, borné par la RAM ; Kerrigan CPU-seul : cœurs physiques, 4 GiB réservés à l'OS ; Kerrigan `--gpu` : ~1/8 des cœurs) |
| `--gpu` | Ajoute le GPU OpenCL au CPU (hybride) ; le CPU continue par défaut | désactivé |
| `--no-cpu` | Éteint le minage CPU (seul mode « GPU seul ») | CPU actif |
| `--pin-cores` | Zecnero : un cœur physique par worker, frères SMT en dernier. **+14,1 % mesurés à `--threads 8` sur l'exécutable livré** (la sonde sur le binaire candidat donnait +12,7 %, chiffre que porte encore l'aide `--help`), sans effet au défaut de 16 threads | désactivé |
| `--foreground` | Ne baisse pas les threads de minage en priorité arrière-plan : le mineur passe devant le bureau, et rapporte 1,4 % à 4,6 % de débit selon le nombre de threads | priorité arrière-plan |
| `--gpu-ids <IDS>` | IDs des GPU à utiliser (séparés par virgule) | `0` |
| `--gpu-intensity <N>` | Work-items par GPU (~531 KB VRAM chacun). Plus = plus de hashrate | auto : plafond d'allocation unique − 1 work-group (2880 sur GTX 1060 6 Go) |
| `--dev-fee <PERCENT>` | Pourcentage de la dev tax (minage pour le développeur) | `1.0` |
| `--user-agent <NAME>` | User-agent du mineur (certains pools exigent un nom whitelisté, ex : `rigel/1.4.5` pour GrandPool) | `HashPulse/2.0.0` |
| `--password <PASS>` | Mot de passe Stratum, transmis tel quel (utilisé par les multipools) ; les pools Kerrigan listés acceptent n'importe lequel | `x` |
| `--randomx-mode <M>` | DragonX et Zecnero : `light` (cache de 256 MiB) ou `fast` (dataset de 2,3 GiB, 6x à 10x le débit ; repli en `light` si la RAM libre ne suffit pas) | `fast` pour Zecnero, `light` pour DragonX |
| `--no-ssl-verify` | Accepte n'importe quel certificat TLS (pools Parano1d auto-signés, ex : LPRoute) | vérification activée |
| `--api-token <HEX>` | Jeton de l'API HTTP du core Blocknet | lu dans `api.cookie` |
| `--api-cookie <CHEMIN>` | Fichier `api.cookie` du core, si le nœud n'est pas à l'emplacement par défaut | répertoire du nœud |
| `--rpc-user <NOM>` | `rpcuser` du démon Firo (ou à écrire dans `--daemon` en `user:pass@hôte`) | lu dans l'URL |
| `--rpc-pass <MOT>` | `rpcpassword` du démon Firo | lu dans l'URL |
| `-h, --help` | Affiche l'aide en ligne de commande | — |

---

## 4. Pools supportés

### Xelis (XelisHash V3)

| Pool | Région | URL Stratum |
|------|--------|-------------|
| Vipor | France | `stratum+tcp://fr.vipor.net:5077` |
| K1Pool | Europe | `stratum+tcp://eu.xel.k1pool.com:9351` |
| HeroMiners | Global | `stratum+tcp://xelis.herominers.com:1225` |
| HeroMiners | Europe | `stratum+tcp://eu.xelis.herominers.com:1225` |
| HeroMiners | Amérique du Nord | `stratum+tcp://us.xelis.herominers.com:1225` |
| HeroMiners | Russie | `stratum+tcp://ru.xelis.herominers.com:1225` |
| HeroMiners | Asie (HK) | `stratum+tcp://hk.xelis.herominers.com:1225` |
| Kryptex | Global | `stratum+tcp://xel.kryptex.network:7019` |
| Kryptex | Europe | `stratum+tcp://xel-eu.kryptex.network:7019` |
| Kryptex | Amérique du Nord | `stratum+tcp://xel-us.kryptex.network:7019` |
| Kryptex | Amérique du Sud | `stratum+tcp://xel-br.kryptex.network:7019` |
| Kryptex | Singapour | `stratum+tcp://xel-sg.kryptex.network:7019` |
| Kryptex | Chine (HK) | `stratum+tcp://xel-hk.kryptex.network:7019` |
| Kryptex | Russie | `stratum+tcp://xel-ru.kryptex.network:7019` |
| Kryptex | Moyen-Orient | `stratum+tcp://xel-ae.kryptex.network:7019` |
| BaikalMine | Europe | `stratum+tcp://xel-eu.baikalmine.com:9030` |
| Suprnova | Global | `stratum+tcp://xel.suprnova.cc:3333` |
| 1Miner | Europe | `stratum+tcp://eu1.1miner.net:4073` |
| GrandPool | France (Paris) | `stratum+tcp://fr.grandpool.io:2025` |
| GrandPool | Kazakhstan (Almaty) | `stratum+tcp://kz.grandpool.io:2025` |
| GrandPool | USA (New York) | `stratum+tcp://us.grandpool.io:2025` |

### DragonX (RandomX, configuration Hush)

Le réseau DragonX se mine en CPU (RandomX est volontairement réfractaire aux GPU).

| Pool | Usage | URL Stratum |
|------|-------|-------------|
| DragonX officiel | petites rigs (<10 kH/s) | `stratum+tcp://pool.dragonx.is:3433` |
| DragonX officiel | grosses rigs | `stratum+tcp://pool.dragonx.is:3434` |
| DragonX officiel | solo | `stratum+tcp://pool.dragonx.is:3435` |
| BTC3Forge | global | `stratum+tcp://btc3forge.com:3335` |

Le minage solo DragonX n'est pas implémenté : un nœud DRGX ne fournit rien à interroger
pour un mineur CPU, il faut passer par `--pool`. Les threads RandomX tournent en priorité
arrière-plan et utilisent les grandes pages quand le système les permet ; `--randomx-mode fast`
échange 2,3 GiB de RAM contre six fois le débit (voir Pool Mining ci-dessus).

### Parano1d (Poseidon2b)

| Pool | Usage | URL Stratum |
|------|-------|-------------|
| InnovLab | Europe, TLS (testé) | `stratum+ssl://eu2.innovlab.cc:19601` |
| InnovLab | global, sans TLS | `stratum+tcp://noid.innovlab.cc:9600` |
| Suprnova | global, TLS | `stratum+ssl://noid.suprnova.cc:3341` |
| Suprnova | global, sans TLS | `stratum+tcp://noid.suprnova.cc:3337` |
| LPRoute | Russie, TLS (certificat auto-signé) | `stratum+ssl://ru.lproute.com:3338` |

### Firo (FiroPoW)

| Pool | Usage | URL Stratum |
|------|-------|-------------|
| WoolyPooly | Europe, TCP | `stratum+tcp://pool.woolypooly.com:3104` |
| WoolyPooly | Europe, TLS | `stratum+ssl://pool.woolypooly.com:3105` |
| Cedric-Crispin | Asie, TCP | `stratum+tcp://firo.cedric-crispin.com:4064` |
| Cedric-Crispin | Asie, TLS | `stratum+ssl://firo.cedric-crispin.com:4065` |

```powershell
HashPulse.exe --coin firo --pool stratum+tcp://pool.woolypooly.com:3104 --address VOTRE_ADRESSE_FIRO --worker rig_01
```

### Blocknet (Argon2id)

Blocknet se mine en pool ou en solo. En solo, le minage passe par l'API HTTP du core, que le
core n'ouvre que si on le lui demande : c'est `-api <adresse>` (ex. `127.0.0.1:8332`) qui
l'allume, et `--daemon` doit reprendre exactement cette adresse.

```powershell
HashPulse.exe --coin blocknet --pool stratum+tcp://bntpool.com:3333 --address VOTRE_ADRESSE_BLOCKNET --worker rig_01
HashPulse.exe --coin blocknet --daemon http://127.0.0.1:8332 --address VOTRE_ADRESSE_BLOCKNET
```

### Kerrigan (Equihash 192,7)

Kerrigan se mine en pool (Stratum). Le solveur Equihash 192,7 est intégré et validé
contre le consensus de la chaîne ; une part soumise porte la solution de 400 octets
(préambule `fd9001` + 128 indices de 25 bits). Le minage solo n'est pas implémenté.

Le solveur CPU a été accéléré : 14,9 s par en-tête sur un cœur (contre 41,9 s avec la
version précédente) et 0,308 Sol/s à 4 solveurs contre 0,037 au même harnais A/B — largeurs
compactes de la phase 2, tri radix 12 bits, préchargement de l'arbre, BLAKE2b 4-way AVX2
(repli scalaire bit-exact sur un CPU sans AVX2). L'ensemble des solutions reste identique
(gates KAT 9/9).

`--gpu` active un solveur hybride : l'arbre de Wagner (phase 1, memory-hard) tourne sur le
GPU OpenCL (~4,7 GiB de VRAM) et un petit pool CPU recrée les indices (phase 2, ~1/8 des
cœurs). Le solveur GPU est bit-exact avec le consensus (même ensemble de solutions partielles,
chaque solution recréée vérifie). La recréation emploie la même cascade compacte que le
solveur CPU accéléré : 1,6 s par partielle mesurés contre 16,0 s avant (même ensemble de
solutions, solution réseau reproduite), si bien que l'hybride est désormais borné par l'arbre
GPU (~0,25–0,43 partielle/s mesurés sur GTX 1060). Le « ~3× » publié auparavant se mesurait
contre l'ancien solveur CPU ; sur une carte 6 GiB, le gate VRAM ci-dessous écarte de toute
façon l'hybride et le CPU-seul accéléré mine seul.
Si le GPU est absent ou la VRAM insuffisante, HashPulse retombe sur le CPU-seul et continue
de miner.

Sans `--threads`, le pool de recréation est calibré à 1/8 des cœurs logiques. Avec la
recréation compacte (1,6 s par partielle), c'est la phase 1 GPU (0,25–0,43 partielle/s
mesurés sur GTX 1060) qui borne l'hybride, plus la bande passante de la phase 2 ; un pool
de deux threads garde la marge. `--threads N` fixe explicitement N threads de recréation.
L'attente des kernels GPU se fait par sonde d'événement + pause de 1 ms plutôt que par
`clFinish` (qui occupait un cœur à tourner à vide), et l'histogramme de tri est remis à zéro
côté device plutôt que téléversé depuis l'hôte.

**Stabilité du bureau (anti-gel).** L'arbre de Wagner est borné par le consensus à ~4,7 GiB
de VRAM et ne peut pas rétrécir ; sur une carte 6 GiB il ne restait que ~400 MiB au
compositeur Windows, et le GPU tournait à ~100 % en continu — la session gelait. Trois
garde-fous : (1) une pause bureau de 5 ms après chaque kernel GPU rend régulièrement la main
à DWM (util GPU moyenne mesurée 86 % → 79 % sur GTX 1060, fenêtre de 70 s) ; (2) l'hybride
ne démarre que si la carte laisse **≥1 GiB de VRAM au desktop** une fois l'arbre résident —
sinon HashPulse retombe sur le CPU-seul au lieu de sur-allouer la VRAM et de faire paginer
Windows ; (3) sur le chemin CPU-seul, 4 GiB de RAM sont réservés à l'OS (au lieu de 2), les
solveurs auto sont bornés à la **moitié des cœurs physiques** (la DDR4 sature avant les cœurs :
mesuré 1→2→4 threads = 1,0→1,90→2,55× le débit, soit 0,121→0,229→0,308 Sol/s sur l'en-tête
KAT, la seconde moitié achète peu de hashrate tout
en doublant la RAM) et tournent en **priorité background** (Windows `THREAD_MODE_BACKGROUND_BEGIN`,
Unix nice +10) : le bureau gagne sous contention sans perte de hashrate au repos (+2 % mesuré).
Le repli CPU passe ainsi de ~23,5 à ~9,4 GiB et de 10 à 4 solveurs (la moitié des 8 cœurs
physiques), sans geler la session. Le gate consensus GPU bit-exact est rejoué à chaque changement : la
pause et les réserves ne modifient aucune solution.

```powershell
HashPulse.exe --coin kerrigan --pool stratum+tcp://mine.kerriganpool.com:7203 --address VOTRE_ADRESSE_KERRIGAN --worker rig_01 --gpu
```

| Pool | Usage | URL Stratum |
|------|-------|-------------|
| KerriganPool | PPLNS | `stratum+tcp://mine.kerriganpool.com:7203` |
| KerriganPool | SOLO | `stratum+tcp://mine.kerriganpool.com:7213` |
| VeinPool (FR) | PPLNS | `stratum+tcp://veinpool.fr:3280` |
| VeinPool (FR) | SOLO | `stratum+tcp://veinpool.fr:3282` |
| VeinPool (FR) | PPLNS, TLS | `stratum+ssl://veinpool.fr:13280` |
| Pooly | PPLNS, TCP | `stratum+tcp://pooly.ca:3202` |
| Rplant (Europe) | TLS | `stratum+ssl://eu.rplant.xyz:17040` |
| Rplant (Europe) | TCP | `stratum+tcp://eu.rplant.xyz:7040` |
| Nitopool | PPLNSBF, TCP | `stratum+tcp://pool.nitopool.online:3057` |

```powershell
HashPulse.exe --coin kerrigan --pool stratum+tcp://mine.kerriganpool.com:7203 --address VOTRE_ADRESSE_KERRIGAN --worker rig_01
```

`--coin` est facultatif : une adresse `K…` (34 caractères) désigne Kerrigan à elle seule.
Le mot de passe est libre (`x`) sur chacun de ces pools. Le client accepte le
`mining.notify` standard à 8 champs (veinpool.fr) comme la forme Miningcore à 10 champs
qui ajoute les tags algo/personalisation (kerriganpool.com, pooly.ca, rplant, nitopool) :
l'algorithme est épinglé sur Equihash 192,7 / « kerrigan » par `--coin`, et un tag présent
qui nommerait une autre variante d'Equihash est refusé plutôt que miné en solutions que la
chaîne rejetterait.

**zpool est retiré de la liste.** Son endpoint `equihash192…zpool.ca` répond bien en
`useCoinbasetxn`, mais son `mining.notify` porte la version `04000000`, un `hashReserved`
non nul et le tag de personnalisation `ZcashPoW` : c'est une autre pièce que
kerrigan.network (`00060020`, reserved nul, `kerrigan`). HashPulse refuse donc ce notify au
lieu de produire des parts que Kerrigan rejetterait.

Chaque pool impose sa propre difficulté de départ, et c'est le facteur de temps réel :
mesuré le 2026-11-22 sur une GTX 1060 en mode hybride (31 solutions en 560 s, soit
~0,05 solution/s), VeinPool descend à 0,25 et
Nitopool à 0,1 en quelques minutes (parts acceptées) ; Pooly démarre à 16 puis 6 ; Rplant
maintient 332 pour un worker neuf, ce qui le réserve à un hashrate bien plus élevé. Le client ne
peut pas imposer sa difficulté : `mining.suggest_difficulty` est refusé par Pooly et Nitopool
(« Unsupported request ») et silencieusement ignoré par Rplant, qui répond 332 dans les deux sens
de l'échange (sondes jouées le 2026-11-22).

### Zecnero (RandomX, sel Zecnero)

| Pool | Usage | URL Stratum |
|------|-------|-------------|
| Zecnero officiel | TLS, certificat auto-signé épinglé | `stratum+ssl://stratum.zecnero.org:3334` |
| Zecnero officiel | sans TLS | `stratum+tcp://stratum.zecnero.org:3333` |
| `zecnero-bridge` local | solo, tenu à côté de `zecnerod` | `stratum+tcp://127.0.0.1:3333` |

```powershell
HashPulse.exe --coin zecnero --pool stratum+ssl://stratum.zecnero.org:3334 --address VOTRE_ADRESSE_ZECNERO --worker rig_01
```

**Un seul écart avec RandomX d'amont : le sel.** Zecnero garde les cinq macros de configuration
de Monero (`PROGRAM_SIZE` 256, 3 itérations Argon2, 8 programmes chaînés de 2048 itérations) et ne
change que la chaîne Argon2d qui initialise le cache : `ZecneroRX\x01` au lieu de `RandomX\x03`.
C'est trop peu pour un fork et trop pour un argument de runtime : une `randomx_cache` portant le sel
d'un autre coin produit des hashs cohérents, un hashrate mesurable et des parts qu'aucun nœud
n'accepte. HashPulse compile donc l'arbre C trois fois dans le même exécutable — archive DragonX,
archive `zcrx_` (168 symboles renommés, sel imposé à la compilation) pour `rx/zecnero`, archive
`zcrx2_` (RandomX 2.0.1, 254 symboles) pour `rx/zecnero2` — et la porte est bit-exact des deux côtés :
17/17 vecteurs `randomx-vectors` de `rx/zecnero` (`randomx-sys/tests/zecnero_vectors.rs`) et 19/19 cas
publés de `vectors-v2.json`, digests et engagements (`randomx-sys/tests/zecnero_v2_vectors.rs`), modes
JIT et interprété. La géométrie mémoire en découle, identique à DragonX :
256 MiB de cache partagés par époque, ~2 MiB de scratchpad par thread, et le dataset de 2,3 GiB du
mode fast, défaut de Zecnero, dont le repli en mode léger si la RAM libre ne couvre pas 2,6 GiB.
Les threads tournent en **priorité arrière-plan**, et ce qu'elle coûte dépend du nombre de threads et
du brochage, mesuré sur le pool officiel en rondes de 150 s (`proofs/zecnero/RECERT.md`, treize rondes
sur le binaire candidat) : −4,6 % à 8 threads non brochés (4 857 → 4 632 H/s), −1,4 % à 16 (5 727 → 5 649),
et rien de reproductible une fois les workers brochés par cœur (5 218 → 5 223). Le « ~6 % » écrit ici
auparavant venait du banc et n'a jamais été reproduit en session.

**`--pin-cores` colle chaque worker Zecnero sur un cœur physique distinct**, les frères SMT venant en
dernier : Windows numérote les frères côte à côte, donc brocher les threads 0..7 remplit quatre cœurs et
laisse les quatre autres vides, et **coûte 27 %**. Un worker par cœur au lieu de quatre rapporte
**+14,1 %** à 8 threads en priorité arrière-plan sur l'exécutable livré (4 487 → 5 121 H/s, deux rondes
chacune, écarts internes 0,09 % et 0,28 %), et **+7,4 %** au premier plan. À 16 threads le drapeau ne
change rien (−1,9 %, dans le bruit des rondes) : il n'y a plus de cœur libre à récupérer. D'où la
combinaison qui garde la machine utilisable : **`--threads 8 --pin-cores` = 5 121 H/s pour 8 threads,
contre 5 824 H/s au défaut de 16** mesurés sur les mêmes octets — 12 % de débit en moins, huit
processeurs logiques rendus au bureau. `--foreground` inverse la priorité. Mesures sur un Ryzen 7 5700X
(8 cœurs / 16 threads, DDR4 double canal) ; le brochage n'est pas éprouvé sur les CPU à cœurs hybrides
(P + E), où l'ordre que rend l'OS peut coller des workers sur les petits cœurs. `RANDOMX_FLAG_V2` ne change que le programme exécuté par la VM, pas
l'Argon2 qui construit le cache : **une seule table de clés sert les deux algorithmes**, et offrir les
deux au pool ne coûte ni mémoire ni temps d'époque.

**Le contrat stratum est celui du pont de référence** (`zecnero-bridge`, MIT) :
`login{login,pass,agent,rigid,algo}` répond `{id,job,status,extensions}`, puis
`job{job_id,algo,blob,target,seed_hash,height}` et
`submit{id,job_id,nonce,result,[commitment],algo}`. Le blob fait exactement 140 octets — le POW input du bloc,
pas l'en-tête de 141 — et se partage entre le pool, qui tient les 108 premiers dont les 28
d'`extraNonce`, et le mineur, qui tient les 4 du nonce : un `submit` portant 32 octets de nonce
comme sur Monero et DragonX est une `Malformed share`. Le `result` est le digest dans son ordre
naturel, non inversé, sous `rx/zecnero` ; sous `rx/zecnero2` c'est l'engagement (voir plus bas).

La `target` d'un job n'est pas une cible 256 bits : ce sont les 8 octets de poids fort écrits en
little-endian. Le pont juge la part sur les 256 bits complets, inclusivement
(`U256::from_little_endian(digest) <= share_target`) ; HashPulse filtre sur la forme tronquée,
strictement. Le filtre est conservateur — aucune part hors cible n'est soumise, la seule perte
possible est un digest exactement égal à la cible, soit ~1 chance sur 2⁶⁴ — et le pont recompare le
digest complet de toute façon.

Le pont ferme une connexion dont le mineur n'a rien envoyé pendant 300 s, et les jobs qu'il pousse
ne comptent pas : une chaîne à ~75 s par bloc peut laisser la liaison muette des minutes entières.
Le mineur envoie donc un keepalive identifié au bout de 60 s de silence, la pool n'y répondant que
si la requête porte un `id` numérique.

`stratum.zecnero.org:3334` sert un certificat auto-signé **marqué `CA:TRUE`** (ECDSA P-256, sans
chaîne d'AC) : webpki interdit à une CA de jouer le leaf, et l'ajouter au magasin de racines n'y
change rien — c'est `CaUsedAsEndEntity`. L'empreinte SHA-256 publiée par le projet (`7b900823…`) sert
donc à comparer le **leaf** : le DER intégré est vérifié octet à octet contre le certificat présenté,
et la signature du handshake contre la clé épinglée — le certificat étant public, c'est elle qui prouve
qui est en face. C'est le contrat de `xmrig --tls-fingerprint`, et il laisse la vérification active au
lieu de basculer sur `--no-ssl-verify`, qui serait du TLS sans authentification. Une rotation du
certificat échoue bruyamment, en nommant les deux empreintes, plutôt que de dé-authentifier la
session en silence.

**`rx/zecnero2` est l'algorithme du pool depuis NU2.** Le bridge 0.2.0 est passé à RandomX v2 — 384
instructions, tweaks AES/PREFETCH, et un `commitment` BLAKE2b par part — et `stratum.zecnero.org:3334`
répond `error -1` (« your miner does not list it ») à un login qui n'énumère que `rx/zecnero` : la
session meurt à la poignée de main, sans hashrate ni part. HashPulse propose donc
`["rx/zecnero2", "rx/zecnero"]` — le v1 reste utile à un bridge pré-NU2 et au `zecnero-bridge` local —
et hache selon le programme que le job nomme. Une part v2 est jugée sur l'engagement, BLAKE2b-256 du
blob avec le digest en clé (~0,01 % du coût d'un hash, donc calculé sur le blob encore en vol de la
boucle pipelinée, jamais sur le suivant) ; `submit` porte `result` = cet engagement et `commitment` =
le digest brut. Les deux noms se lisent à l'envers du sens — c'est ce que fait `xmrig-zecnero`
(`CpuWorker.cpp:357`, `zecnero_v2_test.cpp:1223`) — et les échanger ne rapporte que des
`Invalid share`. Constaté live : `proofs/zecnero/pool_probe_v2.log`, login accepté sur 3334 **et**
3333, job `algo=rx/zecnero2`, hauteur 11118.

L'adresse est une adresse unifiée bech32m (ZIP-350, HRP `nu`) : HashPulse contrôle l'alphabet, le
séparateur et le polymod, et refuse par leur nom les deux formes qu'un opérateur colle par erreur —
`N1…`, la clé transparente de minage que le pool ne paie pas, et `nutest1…`, dont les coins n'ont
aucune valeur ici. Une erreur de recopie d'un caractère est attrapée au checksum avant la
connexion. Le mot de passe est ignoré par le pont (`x`).

---

## 5. Dev Tax (taxe de développement)

Une dev tax de **1 %** est appliquée par défaut. Elle est configurable entre **0.5 %** et **5 %**.

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --dev-fee 2.0
```

Définit la dev tax à 2 %. Le minimum est 0.5 % et le maximum 5 %.

---

## 6. Configuration d'environnement

### Niveau de log (PowerShell)

```powershell
$env:RUST_LOG="info"; HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --gpu
```

Niveaux disponibles : `error`, `warn`, `info` (recommandé), `debug`, `trace`.

### Voir l'aide complète

```powershell
HashPulse.exe --help
```

Affiche toutes les options et exemples directement dans le terminal.

---

## 7. Guide GPU OpenCL

### Prérequis GPU

- Drivers GPU à jour (NVIDIA, AMD, ou Intel)
- Runtime OpenCL installé sur le système
- VRAM suffisante : ~531 KB par work-item (intensity)
- L'exécutable `HashPulse.exe` inclut déjà le support GPU

### Calcul de la VRAM nécessaire

| Intensité | VRAM |
|-----------|------|
| `--gpu-intensity 256` | ~133 MB |
| `--gpu-intensity 512` | ~266 MB |
| `--gpu-intensity 1024` | ~531 MB |
| `--gpu-intensity 2048` | ~1.06 GB |
| `--gpu-intensity 2880` (défaut auto sur GTX 1060 6 Go) | ~1.46 GB |
| Par défaut (auto) | plafond d'allocation unique du GPU, moins un work-group, écrêté à 2944 |

### Intensité optimale (retour terrain — GTX 1060 6 Go)

Le balayage `gpu_bench` (chaque point validé par un digest de contrôle avant la mesure) donne
la courbe débit / occupation du kernel actuel :

| Work-items | Débit réel | Évolution |
|------------|------------|-----------|
| 512 | ~386 H/s | référence |
| 1024 | ~684 H/s | +77 % |
| 1536 | ~853 H/s | +25 % |
| 2048 | ~940 H/s | +10 % |
| 2560 | ~1048 H/s | +11 % |
| 2944 | ~1077 H/s | +3 % (plafond d'allocation de la carte) |

### Stabilité du bureau (anti-gel)

- **Threads CPU** : sous Xelis ils tournent en **priorité arrière-plan** (Windows `THREAD_MODE_BACKGROUND_BEGIN`, repli priorité inférieure ; Linux nice +10). Au repos le hashrate est le même ; dès qu'un programme du bureau demande du CPU, il passe devant. Chaque thread garde quand même son cœur logique : pour laisser plus de marge, `--threads 12` (ou `--eco`, un quart des cœurs) rend des cœurs au bureau au prix du hashrate correspondant.
- **GPU** : en `--gpu`, la carte reste occupée en continu et le pilote Windows la partage à peu près moitié/moitié avec tout autre programme qui en a besoin (le hashrate GPU tombe alors d'autant). `--gpu-intensity` réduit la VRAM utilisée (tableau ci-dessus), pas cette occupation.

### Tester la détection GPU

```powershell
HashPulse.exe --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --gpu
```

Au démarrage, HashPulse détecte et liste tous les GPU OpenCL disponibles avec leur VRAM.

---

## 8. Fonctionnement sous Linux

### Les deux binaires, tels qu'ils sont ici

| Binaire | Identité | `file` | `ldd` | `grep -ac OpenCL` |
|---|---|---|---|---|
| `HashPulse-linux-x86_64` | 5 262 552 o, sha256 `fb30bb88d0a2…` | ELF 64-bit LSB executable, **statically linked**, stripped | `not a dynamic executable` | 2 |
| `HashPulse-linux-x86_64-gpu` | 5 943 968 o, sha256 `752da699fa98…` | ELF 64-bit LSB **pie** executable, dynamically linked, interpreter `/lib64/ld-linux-x86-64.so.2`, for GNU/Linux 2.0.0, GLIBC max **2.17** | `libOpenCL.so.1`, `libm.so.6`, `libc.so.6`, `libpthread.so.0`, `libdl.so.2` | 22 |

Les deux portent le moteur Zecnero des deux algorithmes : `grep -ac 'rx/zecnero'` = 3 dont
`rx/zecnero2` = 2, `stratum.zecnero.org` = 4, `zcrx2_randomx` = 1 sur chacun, la cible musl étant
statique donc sans aucune dépendance nouvelle. Le lien ELF exige que la
copie Zecnero de RandomX renomme aussi `cpuid` — sous MSVC c'est une macro, sous Linux une fonction
définie par les deux archives (voir `randomx-sys/build.rs`).

Ces deux identités datent de la passe NU2 : le pool officiel ne mine plus que `rx/zecnero2` et
refusait le login des builds précédents, qui ne listaient que `rx/zecnero` (session morte à la
poignée de main, `error -1`). La paire d'avant, `3e043cfd77c7…` et `f7dc6a1a9884…`, porte la correction
de l'épinglage TLS — le DER publié comparé octet à octet au certificat présenté, au lieu d'être ajouté
comme une racine de plus — mais pas l'archive `zcrx2_`. La paire encore avant, `a021498d679c…` et
`9d955dc67d2a…`, ne pouvait pas ouvrir de session sur `stratum.zecnero.org:3334` du tout.

`grep -ac OpenCL` compte des lignes, pas des occurrences : les 2 du binaire CPU sont les littéraux
de la bannière hybride Blocknet (« OpenCL lanes »), pas du code GPU — `ldd` n'y liste aucune
`libOpenCL`. Seul le binaire GPU la lie.

### Lequel prendre

Le binaire CPU est lié à musl et ne dépend d'aucun paquet : il se lance tel quel sur Ubuntu,
Debian, Arch, Fedora, CentOS/RHEL — et c'est aussi le seul des deux qu'Alpine (musl) et NixOS
(pas de `/lib64/ld-linux-x86-64.so.2`) peuvent exécuter, deux exclusions écrites dans le script
de build. Le binaire GPU est lié dynamiquement contre glibc 2.17 (CentOS 7, Ubuntu 14.04,
Debian 8 et tout ce qui est plus récent) et réclame une `libOpenCL.so.1` présente sur le système :

```bash
sudo apt install libopencl1        # ou ocl-icd-libopencl1, selon les versions
sudo pacman -S opencl-icd-loader
sudo dnf install ocl-icd
```

### Premier lancement

```bash
chmod +x HashPulse-linux-x86_64
./HashPulse-linux-x86_64 --pool stratum+tcp://fr.vipor.net:5077 --address xel:VOTRE_ADRESSE --threads 8
```

Les options sont exactement les mêmes que sous Windows (`--help` se lit dans le terminal, voir
section 3), y compris `--user-agent "rigel/1.4.5"` pour GrandPool, dont la liste blanche
s'applique aussi à Linux. Les journaux sortent en INFO par défaut ; `RUST_LOG=warn` pour ne
garder que l'essentiel, `RUST_LOG=debug` pour les trames Stratum.

Le Ctrl+C est un SIGINT géré : le mineur écrit `Received Ctrl+C, shutting down...`, boucle
proprement les threads et rend la main. C'est ce que font les harnais de preuve avec
`timeout -s INT 305 ./HashPulse-linux-x86_64 …`.

### Ce que font les deux binaires face à l'option `--gpu` (mesuré)

- `--gpu` sur le binaire statique : `GPU mining requested but not compiled with GPU support!`,
  puis `Recompile with: cargo build --release --features gpu`, et le CPU hache quand même.
- `--gpu` sur le binaire GPU quand l'ICD ne voit aucune carte — le cas de cette machine WSL2 :
  `Detecting OpenCL devices...` → `No OpenCL GPU devices detected` → `No GPUs detected.
  Continuing with CPU only.` et le minage démarre en CPU.

---

<div align="center">

**HashPulse v2.0.0** — Mineur Xelis, DragonX, Parano1d, Blocknet, Firo, Kerrigan et Zecnero avec support CPU & GPU OpenCL

XelisHash V3 · Dev Tax configurable · Solo & Pool Mining

</div>
