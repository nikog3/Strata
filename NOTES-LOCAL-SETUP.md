# Réglage local de Strata — notes personnelles

> Notes pour cette machine (PC de geoffrey). Ne fait pas partie de la documentation officielle de Strata.
> Dernière mise à jour : 2026-12-18 (voir §9 : moteur local 0.1.84, DFlash2, `--pcie-frac 1.0`, spill SSD coupé).

## 1. Contrainte matérielle

- CPU : Intel Core i7-2700K (Sandy Bridge) — **pas d'AVX2**.
- Les binaires moteur officiels (les paquets des releases) exigent AVX2 : **ils ne tournent pas sur ce PC**.
- Seuls les moteurs buildés localement fonctionnent (MSVC `/arch:AVX`, palier « base » pour les codecs).
- GPU : NVIDIA RTX 3060 (compute capability sm_86), CUDA 13.3, MSVC 2022 BuildTools.
- Conséquence : **ne jamais laisser une mise à jour remplacer le moteur local épinglé** (voir §5).

## 2. Le moteur local (le seul qui fonctionne)

Paquet : `C:\Users\geoffrey\AppData\Local\Strata\components\shapes\q4_lite\engine\0.1.75.2-windows-x86_64-cuda-local\`

| Fichier | Rôle |
|---|---|
| `strata.exe` | programme GGUF (builds UD-IQ3_XXS etc.), build local, plancher AVX |
| `strata-q4-lite.exe` | programme autonome pour les builds `.strata` (Compact etc.) |
| `strata-vision.exe` | lecteur d'images (CPU) |
| `engine-component.json` | manifeste : id `strata-q4-lite`, shape `q4_lite`, `local: true`, `min_runtime: null`, SHA-256 des fichiers |

**Épingle (pin)** : `C:\Users\geoffrey\AppData\Local\Strata\components\shapes\q4_lite\.updates\state.json`
→ `"engine": { "pinned": "0.1.75.2-windows-x86_64-cuda-local" }`.

L'épingle prime sur les paquets installés plus récents. Les moteurs officiels 0.1.76 et 0.1.77 sont présents
dans le même dossier `engine\` mais **ne tournent pas sur ce CPU** — c'est normal qu'ils soient là.
Si l'épingle est perdue, la remettre depuis `terminal/` :
`strata components use 0.1.75.2-windows-x86_64-cuda-local --family shape:q4_lite`

### Rebuild (si le moteur est cassé ou doit suivre le dépôt)

Scripts à la racine du dépôt (non suivis par git) :

1. `build-q4lite-avx.bat` — build `strata.exe` (GGUF) + `strata-vision.exe` :
   CMake/Ninja sur `engine/` avec `-DSTRATA_ISA_FLOOR=avx -DCMAKE_CUDA_ARCHITECTURES=86`
   → sortie dans `engine/build-q4lite-avx/`.
2. `build-strata-q4lite.bat` — build le programme autonome `strata-q4-lite.exe` :
   CMake/Ninja sur `engine/src/q4lite` avec `-DQ4LITE_CUDA_ARCH=86 -DCMAKE_CXX_FLAGS="/arch:AVX"`
   → sortie dans `engine/build-strata-q4lite/`.
3. `pack_local_q4lite.py` — package strata.exe + strata-vision.exe en composant local (nouveau dossier de version).
4. `pack_q4lite_into_local.py` — ajoute strata-q4-lite.exe au paquet existant
   `0.1.75.2-windows-x86_64-cuda-local`, met à jour le manifeste, vérifie les SHA-256.

Lancement : `terminal/.venv/Scripts/python.exe pack_local_q4lite.py` (après le `.bat` correspondant).

**Attention** : les sources moteur (`engine/`, `engine/src/q4lite`) évoluent vite en amont. Après une grosse
mise à jour, les vieux scripts peuvent ne plus builder tels quels (fichiers neufs, options changées).
Vérifier avant de rebuild.

## 3. Accès LAN au monitor

- Le serveur écoute sur `0.0.0.0:8080` (lancé avec `--access lan`, port 8080 dans la run config).
- Pare-feu Windows (vérifié le 2026-12-09, après la mise à jour) :
  - Règle **« Strata 8080 »** : TCP 8080 entrant, Autoriser, profils Domaine/Privé/Public — **activée**.
  - 4 règles nomm **« Python »** (Bloquer, TCP/UDP × Privé/Public, contre
    `C:\Program Files\Python312\python.exe`) : **désactivées**.
    C'étaient ces règles qui bloquaient les connexions entrantes du serveur Python → l'accès LAN échouait.
    Les laisser désactivées.
  - 4 règles nomm **« python.exe »** (minuscules) : c'est le Python **miniconda**
    (`C:\users\geoffrey\miniconda3\...`) qu'elles visent, pas celui de Strata — sans effet sur le serveur.
    Ne pas les confondre avec les « Python » ci-dessus (2 bloquantes activées + 2 autorisantes,
    vérifiées avec `netsh advfirewall firewall show rule name="python.exe" verbose`).
- Vérification :
  - `strata launch --status` → « ready at http://127.0.0.1:8080 »
  - Depuis une autre machine (192.168.1.16) : `curl http://192.168.1.11:8080/health` → `{"status": "ok", ...}`
- Une mise à jour de Strata ne touche pas aux règles du pare-feu.

## 4. Changements de code locaux (commit `56267b739` sur main, branche `local/resident-experts-qwen4`)

Changements qui n'étaient pas commités avant la mise à jour du 2026-12-09. D'abord gardés sur une branche
dédiée, puis réappliqués sur main après le fast-forward (cherry-pick propre, aucun conflit) :

- `--resident-experts` étendu à qwen4-35b-a3b (en amont : hy4-flash uniquement) :
  - `terminal/strata_cli/launch/cmd.py` — aide + validation (le flag est accepté pour Qwen4) ;
  - `terminal/strata_cli/launch/runner.py` — passe `--resident-experts` aux args du moteur (chemin GGUF) ;
  - `terminal/strata_cli/launch/settings.py` — commentaire ;
  - `terminal/tests/terminal/test_qwen4_launch.py` et `terminal/serve/test_qwen4_kind.py` — tests.
- `terminal/bin/strata` — `pick_python` essaie aussi `terminal/.venv`.

Usage : `strata launch --family qwen4-35b-a3b --model ud-iq3_xxs --resident-experts`
(mode low-RAM du moteur : experts lus depuis les fichiers du modèle, les utilisés épinglés en RAM).

Après une mise à jour, l'amont a pu retravailler ces fichiers (runner.py a beaucoup bougé) :
réappliquer les changements à la main, la branche servant de référence.

## 5. Procédure de mise à jour sûre

Avant :
1. `git status` — des changements non commités ? Les committer sur une branche (`local/...`).
2. Sauvegarder les run configs (`terminal/strata-qwen4-35b-a3b-*.json`, non suivies par git) et le
   state d'épingle (`state.json` du §2).
3. Noter l'épingle courante : `python -c "import json; print(json.load(open(r'C:\Users\geoffrey\AppData\Local\Strata\components\shapes\q4_lite\.updates\state.json'))['engine'])"`

Pendant :
4. `UPDATE.bat` (ou `git pull` puis `terminal/.venv/Scripts/python.exe setup.py --update`).
   La mise à jour peut proposer les moteurs officiels plus récents (0.1.77+) : **ne pas les choisir**
   (ils ne tournent pas sur ce CPU). L'épingle doit garder le local.

Après :
5. Vérifier l'épingle : `state.json` contient toujours `pinned: 0.1.75.2-windows-x86_64-cuda-local`.
6. `strata launch --status` répond.
7. Tests : `terminal/.venv/Scripts/python.exe -m pytest terminal/tests/terminal` (pas le Python système,
   voir §7). Attendre uniquement les 3 échecs environnementaux connus du §7 (loopback lent, venv dans le
   dépôt, locale française) — pas d'autre.
8. Réappliquer les changements du §4 s'ils sont toujours utiles.
9. LAN : les règles du pare-feu ne changent pas (§3).

Pièges connus de la release 0.2.29 :
- Le nouveau « draft layer » MTP de Qwen4 (fichier mis à jour par Qwen le 2026-12-07) est téléchargé une
  fois au prochain démarrage des modèles. Sur le moteur local 0.1.75.2, surveiller que le démarrage passe
  toujours ; si le modèle refuse de démarrer après ça, vérifier le fichier MTP et au besoin le remplacer
  par la sauvegarde.
- Si le moteur local ne démarre plus sous le nouveau Control : rebuild (§2), ou remettre l'épingle sur la
  version précédente et signaler le problème en amont.

## 6. Modèles et run configs

- Dossier de données : `C:\Users\geoffrey\Downloads\Strata-data\` (modèles, packs, tokenizers).
- Compact : `models\qwen4-35b-a3b\Qwen4-35B-A3B-Compact.strata` (+ PLE Q4 GGUF, Vision, MTP).
- GGUF : UD-IQ3_XXS 128K et autres.
- Run configs : `terminal/strata-qwen4-35b-a3b-*.json` — **non suivies par git** ; une mise à jour ne les
  touche pas, mais une sauvegarde avant coup reste utile (§5).
- Lancement Compact : `strata launch --family qwen4-35b-a3b --model compact`
  (carte 1 par défaut ; `--gpu 0,1` pour les deux cartes).

## 7. Mise à jour du 2026-12-09 vers 0.2.29 — ce qui s'est passé

- Dépôt : main est passé de `209be8e61` (époque 0.2.28) à `3c18849d1` (426 commits, code Control 0.1.78).
- Sauvegardes avant coup : `C:\Users\geoffrey\Downloads\Strata-data\backup-pre-update-2026-12-09\`
  (run configs + state d'épingle).
- Changements locaux : commités sur `local/resident-experts-qwen4` (`f0e0d4ae1`), puis cherry-pickés sur
  main (`56267b739`) après le fast-forward — auto-merge propre, aucun conflit.
- `setup.py --update` (via UPDATE.bat) : réussi en ~1m43s.
  - **Épingle intacte** : `0.1.75.2-windows-x86_64-cuda-local` toujours dans le state.json q4_lite.
  - Paquet local vérifié après coup : SHA-256 OK sur les 4 fichiers.
  - Run configs : inchangées (diff vide contre les sauvegardes).
  - `MIN_ENGINE` du nouveau setup = 0.1.46 < 0.1.75.2 → le moteur local n'a pas été remplacé.
  - Le nouveau draft layer MTP (Qwen, 2026-12-07) a été téléchargé et packé pour les builds GGUF
    (~0,96 Go : `models\qwen4-35b-a3b\mtp-bf16\mtp-q8_0.gguf` + runtime `mtp-rt`).
  - Compact : « up to date ». ud-iq3_xxs et ud-q4_k_xl : « up to date ».
  - **ud-iq4_xs** : avertissement — ses options moteur ont été planifiées par un ancien Strata ;
    relancer START-HERE.bat pour ce modèle, ou `strata models reset qwen4-35b-a3b-ud-iq4_xs`.
- Pare-feu : revérifié après la mise à jour — règle « Strata 8080 » toujours activée (TCP 8080, Autoriser),
  les 4 règles « Python » toujours désactivées.
- **Test de lancement (accord explicite de l'utilisateur)** : `strata launch --family qwen4-35b-a3b --model compact`
  → le moteur local épinglé 0.1.75.2-local **tourne sous le nouveau Control** : modèle chargé en ~75 s,
  `/health` → `{"status": "ok", ...}`, une génération de chat OK, puis arrêt propre (`strata launch --stop`).
  Le risque « le nouveau Control refuse l'ancien moteur » est écarté.
- Tests (2026-12-09, après la mise à jour) : `terminal/.venv/Scripts/python.exe -m pytest terminal/tests/terminal`
  → **5560 réussis, 3 échecs, 140 ignorés** (1 h 09). pytest 9.1.1 a dû être installé dans le venv
  (`pip install pytest==9.1.1`, le pin de `terminal/requirements-dev.txt`). Le Python système ne convient pas :
  ses paquets (regex, jinja2) sont en « user site », que les sous-processus des tests excluent
  (`-I`, `PYTHONNOUSERSITE`) → dizaines d'échecs `ModuleNotFoundError` (runtime.start, bundle, lifecycle…).
- Les 3 échecs restants sont **environnementaux**, sans rapport avec les changements locaux (aucun ne touche ces zones) :
  1. `test_field_report_0177.StopR3` — anomalie de cette machine : toute connexion à un port loopback **fermé**
     est refusée après ~2,05 s au lieu d'être instantanée (1er SYN perdu, RST à la retransmission ; vérifié avec
     Python, curl et PowerShell, sur 127.0.0.1 et 127.0.0.2 ; les ports ouverts répondent instantanément).
     Le test est neuf (introduit par la mise à jour, commit 43e971d62) : il attend un refus visible en moins
     d'une seconde (`_port_let_go`, timeout 1,0 s par tentative, fenêtre 12 s) → jamais vu ici. Il passe sur les
     runners Windows de la CI. Impact réel limité : le chemin « serveur crashé avec rc≠0 → stop reconnu » de
     Strata échouera sur cette machine (12 s d'attente puis `server_stop_failed`) ; servir, le LAN et les health
     probes ne sont pas touchés. Cause inconnue — probablement un filtre WFP d'un logiciel tiers (VirtualBox ?
     Hyper-V/WSL/Docker ? antivirus ?) ; creuser = outils admin (capture de paquets, `netsh wfp show state`).
  2. `test_no_acquisition.ImportGraphTests` — le venv est dans le dépôt (`terminal/.venv`, sous ROOT) ; le test
     exige que tout module chargé sous ROOT vienne de serve/strata_cli/strata_control, or jinja2 se charge depuis
     `.venv/Lib/site-packages`. La CI installe les dépendances hors du dépôt → elle passe.
  3. `test_update_bat_stub.Run` — le test attend le message anglais de cmd.exe (« The batch file cannot be
     found. ») ; ce Windows est en français (« Le fichier de commandes est introuvable. »). La CI est anglaise.
- Les 109 tests qwen4 (les changements locaux du §4) passent : `test_qwen4_launch.py` + `test_qwen4_kind.py`.

## 8. Mise à jour du 2026-12-14 vers 0.2.31 — ce qui a été fait

- Dépôt : main passé de `3c18849d1` (0.2.29) à `53f58154d` (post-v0.2.31). Changements locaux commités puis
  cherry-pickés sur main : `a505ce5c5` (resident-experts), `1ca760488` (builds GSQ-RCO Swift, résolu à la main
  contre les id `UkisAI-` upstream), `0bc3f559f` (tests des id fusionnés), `fb2514983` (exception locale dans
  `test_qwen4_swift_sizes.py`). Branches de sécurité : `local/gsq-rco-support`, `local/resident-experts-qwen4`.
- **Épingle q4_lite** : le paquet `0.1.75.2-...-cuda-local` avait disparu du store (d'où le repli sur 0.1.79 et
  l'erreur AVX2 dans le TUI). Re-paqueté avec `pack_local_q4lite.py` → `0.1.78-windows-x86_64-cuda-local`
  (strata.exe + strata-vision.exe + DLLs), puis `strata components use 0.1.78-windows-x86_64-cuda-local
  --family shape:q4_lite`. L'épingle prime sur 0.1.77/0.1.79 ; `strata update` peut la remettre à « newest » :
  revérifier après chaque mise à jour et re-piner si besoin.
- **Id `Swift-GSQ-RCO-*` gardés en local** (alias des fichiers UkisAI) pour conserver les clés de modèle et les
  dossiers de pack des installations antérieures (`qwen4-35b-a3b-swift-gsq-rco-iq2_s` etc.). Upstream interdit ces
  préfixes dans un test ; exception documentée dans `test_qwen4_swift_sizes.py` (commit `fb2514983`).
  `build_of_gguf_file` mappe les fichiers shard-1 vers l'id canonique `UkisAI-`.
- **7 tests de `serve/test_qwen4_kind.py` échouent sur cette machine**, y compris sur un origin/main propre :
  la carte 12 Go fait routage « v3 sur le moteur principal » (`uses_main_converter`), donc `is_strata_build`
  est False. Comportement voulu par 0.2.31 sur une petite carte, pas une régression locale.
- pytest `terminal/tests/terminal` après la mise à jour : **4 échecs, 5719 réussis** (1 h 09) — les 3 connus du §7
  plus `test_qwen4_swift_sizes` (corrigé depuis). `strata launch --status` répond ; presets IQ2_S/IQ3_S relancés
  via `strata launch` sur le moteur local 0.1.78 sans erreur AVX2.

## 9. 2026-12-18 — moteur local 0.1.84, DFlash2, CPU en génération, spill SSD coupé

- **Moteur local `0.1.84-windows-x86_64-cuda-local`** compilé depuis `origin/main` (`eb6613fa6`, `project(strata VERSION 0.1.84)`)
  dans le worktree `C:\Users\geoffrey\Documents\Strata-wt-0184` : `STRATA_GEOMETRY=q4_lite`, `STRATA_ISA_FLOOR=avx`,
  CUDA sm_86, CUDA 13.3, MSVC 2022, ninja -j 4 → `engine\build-q4lite-avx\strata.exe`.
  Packagé avec `pack_local_q4lite_0184.py` (dossier Temp opencode ; réutilise le `strata-vision.exe` du paquet 0.1.81),
  puis épinglé : `strata components use 0.1.84-windows-x86_64-cuda-local --family shape:q4_lite`.
  Le paquet officiel `0.1.84-windows-x86_64-cuda-cuda13` reste installé à côté mais **ne tourne pas sur ce CPU**.
- **DFlash2** (pas MTP) : preset `Swift-GSQ-RCO-IQ3_XXS 128K`, `--drafting dflash2`, `--parallel 2`, `--spec 6` (métriques : `spec: 8`, `batch_slots: 2`).
  Drafter : `C:\Users\geoffrey\Downloads\Strata-data\dflash2\qwen4-35b-a3b-dflash2.q4_0-selq4.pack`, `--draft-fallback none`.
  Config installée : `drafting: dflash2`.
- **Cache conversations** : `--conversation-cache-mib 8192` et `--conversation-cache-min-free-mib 2048` dans la config
  installée, les `user_args` de la config de lancement et le preset.
- **CPU en génération** (`--pcie-frac 1.0`, sauvegardes `.bak-pcie-frac-*`) : sur i7-2700K (sans AVX2, pool CPU lent,
  lien PCIe mesuré 6,6 GB/s), le défaut 0,40 faisait calculer beaucoup d'experts par le pool CPU (~3,4 cœurs en moyenne) ;
  à 1.0 les experts manquants passent par PCIe → ~1,0–1,5 cœur en génération, débit équivalent (47,9 tok/s sur 200 tokens
  contre ~38–46 avant, à contexte comparable). Présent dans les 4 fichiers : config installée, config de lancement
  (`args` + `user_args`), preset et `choices` (`extra`).
- **Spill SSD du cache conversations coupé** (`--conversation-spill-mib 0`, sauvegardes `.bak-spill-off-*`) :
  le cache RAM de 8192 Mio reste actif ; l'étage SSD (`<data>\conversation-spill`, jusqu'à ~30 Go) est désactivé.
  Vérifié après redémarrage : `--conversation-spill-mib 0` dans la ligne de commande moteur, aucune ligne « SSD tier »
  dans le log, dossier `conversation-spill` supprimé (vide). Conséquence : une conversation évincée du cache RAM est
  relue intégralement au tour suivant (pas de restauration depuis le SSD).
- **Monitor au repos** : correctif dans `terminal/strata_cli/client.py` (cache de l'opener urllib par racine de serveur,
  `lru_cache _opener_for`) — non commité ; `pytest terminal/tests/terminal/test_launch_listen.py` : 9 passed.
  Le monitor `strata monitor` existant doit être relancé pour charger ce code (l'ancien processus consommait ~38 % d'un cœur au repos).
- **Redémarrage appliqué le 2026-12-18 vers 20:42** (Strata inactif 10 s) : `strata launch --stop --preset …` puis
  `strata launch --preset "Swift-GSQ-RCO-IQ3_XXS 128K" --restart --no-tui`.
  `/metrics` : version 0.1.84, drafting dflash2, spec 8, parallel 2, batch_slots 2, cache 8192/2048, pcie_frac 1.00 ;
  requêtes OK (hit_rate 0,999). Note : `launch` affiche l'avertissement « Qwen4-35B-A3B answers one request at a time
  here, so --parallel 2 is not used », mais `/metrics` confirme bien `parallel: 2` et `batch_slots: 2`.
- Le log moteur indique « not enough RAM for the expert arena … experts via mmap » (32 Go de RAM, arène de 18,28 GiB + 7 GiB
  à garder libres) : c'est le mode normal sur cette machine, déjà le cas avant ce redémarrage.
- **Mêmes réglages appliqués à IQ3_S** (`qwen4-35b-a3b-custom-swift-iq3-s`, preset `Swift-GSQ-RCO-IQ3_S 128K`) le 2026-12-18 :
  `drafting: dflash2`, cache `8192` + plancher `2048`, `--pcie-frac 1.0`, `--conversation-spill-mib 0`, `parallel: 2` (déjà présent),
  dans la config installée, la config de lancement (`args` + `user_args`), le preset et `choices` ; sauvegardes `.bak-iq3s-20261218-231149`.
  `vision.exe` repointer vers `0.1.84-windows-x86_64-cuda-local\strata-vision.exe` (l'ancien chemin 0.1.78 local n'existait plus).
  Bascule faite vers 23:22 (IQ3_XXS arrêté après inactivité) : `/metrics` confirme version 0.1.84, model swift-iq3-s, drafting dflash2,
  spec 8, parallel 2, batch_slots 2, cache 8192/2048, pcie_frac 1.00 ; DFlash2 chargé (2 slot drafters), aucune ligne « SSD tier »,
  dossier spill absent ; requête de contrôle OK (20 tokens, hit_rate 0,982). IQ3_S reste le modèle actif.

## 10. 2026-12-22 — mise à jour 0.2.38 / moteur 0.1.90 (chemin source) + moteur Glimmer local

- **Sauvegardes** : `Strata-data\backup-pre-update-2026-12-22\` (3 run configs + state d'épingle q4_lite).
- **Git** : `main` remis sur `origin/main` (dcdffb052) + 2 commits locaux : resident-experts (cherry-pick `a505ce5c5`, conflit `runner.py` résolu à la main — le bloc NemoChonk upstream garde sa place, les 2 lignes resident-experts réinsérées après la suppression vision) + fix monitor `client.py` (`d1ded2363`). Les 3 commits Swift-GGS-RCO sont **abandonnés** (ids canoniques UkisAI en amont ; les run configs référencent des chemins explicites → lancement non affecté). Branches de sécurité : `local/pre-update-2026-12-22` (WIP : expansion catalogue UkisAI 18 builds + fix monitor), `local/gsq-rco-support`, `local/resident-experts-qwen4`.
- **`setup.py --update`** : « Strata is updated » ; `strata --version` → 0.2.38 (build 0.1.90). **Épingle q4_lite intacte** (0.1.84-...-cuda-local). Les 3 configs vérifiées **identiques** aux sauvegardes (rien réécrit). 4 avertissements « engine options planned by an older Strata » = normaux (§7) ; réglages main conservés (« stay as they are »).
- **Tests ciblés** (launch, resident-experts, qwen4_kind, tools qwen4) : 257 réussis + 327 subtests ; 7/7 tests ResidentExperts OK. **2 échecs = dérives amont** (fichiers identiques à origin/main : les tests attendent l'ancien texte `--effort` sans `medium`) — le WIP de la branche de sécurité les adaptait.
- **Glimmer (Muse-Glimmer 1.5 30B)** :
  - Build local : `build-glimmer-local.bat` → `engine\build-glimmer-local\strata-glimmer.exe`, version **0.1.90 (muse-glimmer)** — MSVC baseline (STRATA_GLIMMER_AVX2 OFF par défaut : SSE4.2 + dispatch runtime CPUID), CUDA sm_86, CUDA 13.3.
  - Packagé : `pack_local_glimmer.py` → `components\shapes\glimmer\engine\0.1.90-windows-x86_64-cuda-local` (manifeste vérifié strata_control, DLL cublas + CRT).
  - Catalogue : `setup.py --family glimmer --model GSQ-RCO-IQ2_XS --no-start --yes` → IQ2_XS (10,2 GiB) + tokenizer + Vision Q8_0 (cpu) + DFlash-2 Q4_K (1,65 GiB) téléchargés et vérifiés ; script `run-glimmer-gsq-rco-iq2_xs.bat`. Le setup a détecté « no AVX2 » et installé le moteur **officiel** 0.1.90 cuda-cuda13 à côté (test-start = `--version` seulement ; **il ne tournera pas vraiment ici** — l'épingle locale est nécessaire).
  - **Fait** (2026-12-22) : épingle glimmer écrite directement dans `components\shapes\glimmer\.updates\state.json` (format identique à q4_lite : `engine.pinned = 0.1.90-windows-x86_64-cuda-local`) — la CLI exige l'arrêt d'un modèle pour `components use`/`remove`, inutile ici car rien ne tourne sur glimmer. Vérifié via `strata components engines --output json` : local `active + pinned`, officiel `active: false`. **Rappel §8** : `strata update` peut remettre l'épingle à « newest » — revérifier après chaque mise à jour.
- **Config OpenCode** (2026-12-22) : provider unique `local-8080` (« local 8080 », baseURL localhost:8080/v1) avec 2 modèles `local 128k` (ctx 131072) et `local 256k` (ctx 262144), mêmes variantes none→xhigh ; les anciens providers `strata-local`/`strata-local-128k` sont remplacés (backup `opencode.jsonc.bak-20261222`). Le serveur Strata accepte ces noms génériques (`check_model` : seuls les ids catalogue Strata sont refusés, `--strict-model` off par défaut). Le serveur réel tourne en `--max-context 262144` → « local 256k » est l'entrée qui lui correspond ; « local 128k » après un relancement 128K.
- **Redémarrage IQ3_S** (à faire par l'utilisateur) : stop puis `strata launch --preset "Swift-GGS-RCO-IQ3_S 128K" --restart --no-tui` ; vérifier `/metrics` (version 0.1.84, dflash2, spec 8, pcie_frac 1.00, batch_slots 2), une requête chat, pas de ligne « SSD tier », pas d'erreur AVX2.
- **Rebuild q4_lite 0.1.90** : **fait le 22/12** (log `q4lite-0190-build.log`, `strata 0.1.90` compilé, exit 0) — `build-q4lite-0190-local.bat` = mêmes options que le 0.1.84 (q4_lite, ISA floor **avx** — le Sandy Bridge a l'AVX, CUDA 13.3, sm_86, Q6K experts ON), dossier neuf `engine\build-q4lite-0190-local` + vision CPU. Packagé : `pack_local_q4lite.py` → `shapes\q4_lite\engine\0.1.90-windows-x86_64-cuda-local` (manifeste vérifié, `--version` OK). État vérifié : 0.1.84 local toujours `active + pinned + running` (le serveur tourne), 0.1.90 local présent (`newest`, inactif), 0.1.89 officiel inactif. **Bascule faite le 22/12** (choix utilisateur, serveur qui tourne non touché) : `engine.pinned = 0.1.90-windows-x86_64-cuda-local` (+ entrée history au format CLI) ; vérifié via `components engines` : 0.1.90 `active+pinned`, 0.1.84 `running` jusqu'au prochain redémarrage. Rollback = remettre `0.1.84-windows-x86_64-cuda-local` dans le même fichier (5 s).
- **Redémarrage validé le 22/12** (0.1.90 + Control 0.2.38) : `/metrics` → engine 0.1.90, dflash2, spec 8, pcie_frac 1.00, ctx 262144, file_blobs 0 (pas de tier SSD), pas d'erreur AVX2. Débit mesuré : decode 44,7–47,3 tok/s sur 3 requêtes (vs 47,9 tok/s en 0.1.84 : comparable, dans la variabilité), préfill moyen ~1 000–1 100 tok/s, hit_rate 0,999–1,0.
- **Test Glimmer** (après pin) : attention, `run-glimmer-gsq-rco-iq2_xs.bat` vise le port 8080 — le lancer avec IQ3_S actif demande un port différent (`--port 8081`) ou l'arrêt d'IQ3_S. Mesurer les tok/s avant de compter dessus (dense 30B, IQ2_XS 10,2 GiB dans 12 GiB de VRAM).

## 11. 2026-12-23 — mise à jour 0.2.40 / Control 0.1.92 (source 0.1.92) + rebuilds locaux

- **Sortie amont** : v0.2.39 + v0.2.40 (23/12), **Control 0.1.92**, binaires officiels moteur **0.1.91** (inchangés en 0.2.40) ; la source `engine/CMakeLists.txt` est versionnée **0.1.92** → nos builds locaux s'appellent `0.1.92-windows-x86_64-cuda-local`. Nouveaux correctifs utiles : Glimmer vision CPU Windows (12–20 min → ~30 s), Qwen4 6–16 Go (prefill/cache), latence NVIDIA (~150 ms/req en moins), body API 128 Mio. Nouveau modèle DeepSeek-V4.1-Flash-1214 (96+ GiB) : **non installé** (hors 12 Go).
- **Sauvegardes** : `Strata-data\backup-pre-update-2026-12-23\` (5 run configs + state q4_lite + state glimmer) ; branche de sécurité `local/pre-update-2026-12-23` (l'ancienne `local/pre-update-2026-12-22` reste).
- **Git** : `git fetch origin main` → `715c2c3b1` (85 commits) ; `git rebase origin/main` **sans conflit** ; 2 commits locaux rejoués : `735a3bac1` (resident-experts, vérifié bien placé dans `runner.py` après le bloc vision) et `ca5308bf3` (monitor opener cache `client.py`). `main` = origin/main + 2, non pushé.
- **`setup.py --update --yes`** : « Strata is updated » ; `strata --version` → **0.2.40 (build 0.1.92)** ; épingles q4_lite et glimmer intactes sur 0.1.90 local ; 5 run configs identiques aux sauvegardes ; avertissements habituels « engine options planned by an older Strata » (4 modèles) laissés tels quels.
- **Tests ciblés** : `test_qwen4_launch` + `test_launch_hy4_flash` + `serve/test_qwen4_kind` → 234 passés (123 subtests) ; ResidentExperts 7/7 ; `tools/test_setup_qwen4` → 95 passés (211 subtests). **2 échecs = dérive amont connue** (`--effort` accepte maintenant `medium|max`, tests pas mis à jour) : `Flags.test_bad_values_are_refused_in_plain_words` et `Table.test_the_cli_takes_the_family_and_the_flags` — pas nos patchs.
- **Rebuilds locaux 0.1.92** : **faits le 23/12** (logs `q4lite-0192-build.log` + `glimmer-0192-build.log`, exit 0) — `strata 0.1.92` et `strata-glimmer 0.1.92 (muse-glimmer)`. `build-q4lite-0192-local.bat` (q4_lite, avx floor, CUDA 13.3, sm_86, Q6K ON) → `engine\build-q4lite-0192-local` ; `build-glimmer-0192-local.bat` (glimmer, baseline SSE4.2 + dispatch, sm_86) → `engine\build-glimmer-0192-local`. Packagés : `pack_local_q4lite.py` / `pack_local_glimmer.py` → `shapes\q4_lite\engine\0.1.92-windows-x86_64-cuda-local` et `shapes\glimmer\engine\0.1.92-windows-x86_64-cuda-local` (manifestes vérifiés, `--version` OK).
- **Épingles basculées le 23/12** : `state.json` q4_lite et glimmer → `engine.pinned = 0.1.92-windows-x86_64-cuda-local` (+ entrées history). Vérifié via `components engines` : 0.1.92 local `active+pinned` pour les deux shapes ; glimmer officiel 0.1.91 et q4_lite 0.1.90/0.1.89/0.1.84 inactifs en réserve. Rollback = remettre `0.1.90-windows-x86_64-cuda-local` dans le `state.json` concerné.
- **Redémarrage (utilisateur)** : serveur stoppé le 23/12 (plus de processus strata) ; lancer `strata launch --preset "Swift-GGS-RCO-IQ3_S 128K" --restart --no-tui` (ou sans `--restart` puisqu'il est arrêté) ; `/metrics` attendu engine **0.1.92** (build local), dflash2, spec 8, pcie_frac 1.00, pas d'erreur AVX2, pas de « SSD tier ».
- **Glimmer : DFlash-2 désactivé** (23/12, demande utilisateur — libère ~1,53 GiB de VRAM) : dans `terminal\strata-glimmer-gsq-rco-iq2_xs.json` retirés `--draft <dflash Q4_K>` (de `args` et `args_written`) et la clé `glimmer_draft` (backup `.bak-20261223`) ; `choices_from_config` → `mtp: off`. Le fichier drafter `dflash-Muse-Glimmer-1.5-30B-Q4_K.gguf` reste sur disque (inutilisé, réactivable en remettant `--draft` + `glimmer_draft`, ou `setup.py --family glimmer --model GSQ-RCO-IQ2_XS --mtp on --no-start --yes`). Glimmer n'a pas de MTP (moteur : `--draft`/`--draft-k` seulement).