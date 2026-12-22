# Télémaque — notes de travail

Client BitTorrent GTK4 / libadwaita en Python sur libtorrent (python3-libtorrent 2.0, le moteur de
qBittorrent et Deluge), dans la famille d'Odysseus, Nausicaa et Calypso (même ossature : i18n, réglages,
fonctionnalités, vrais dialogues, tests). Idée de Tof : qBittorrent et Varia sont en Flatpak (ou Qt) ;
ici du torrent de base, en .deb, au look GNOME. Nom : le fils d'Ulysse, et « télé-charger ».

## Règles

- Répondre à Tof en français, tutoiement, avis francs. Messages de commit en français.
- Dossiers des dépôts chez Tof (la casse compte, dans les commandes à lui donner) : ~/argos, ~/Calypso,
  ~/Ithaca, ~/Nausicaa, ~/Odysseus, ~/Sirene, ~/Telemaque. Toujours donner les commandes complètes, `git pull` compris.
- Cible : Zorin OS 18.1 (Ubuntu 24.04, GNOME 46, X11, GTK 4.14, libadwaita 1.5, python3-libtorrent
  2.0.10, Python 3.12). Pas d'API plus récente (pas d'Adw.Dialog, Adw.AlertDialog…). Paquets apt seulement.
- PÉRIMÈTRE (choix de Tof) : du torrent de base, rien d'autre — pas de yt-dlp, pas de HTTP, pas de RSS, pas
  de moteur de recherche, pas de planificateur. Proposer un ajout seulement s'il sert ce périmètre.
- Thème GTK du système : `data/base.css` ne fait que de la mise en page (couleurs du thème : @success_color,
  @error_color).
- Dialogues : de vraies fenêtres (`common.AlertDialog`, `common.DialogWindow`, `Adw.PreferencesWindow`,
  `Adw.AboutWindow`).
- Chaque fonctionnalité facultative est dans `telemaque/features.py` (tray, public_ip, part_suffix, delete_torrent, notify, inhibit) et se consulte au
  moment de l'usage.
- Tout texte visible passe par `tr()` / `ntr()`. Après modification : `python3.12 tools/update-pot.py`,
  compléter `data/locale/en.po` et `de.po`, puis `msgfmt -c --statistics` et `msgcmp`.
- Toute fonction passée à `idle_add` / `timeout_add` renvoie False (sauf répétition voulue).
- Travail directement sur main (accord de Tof).

## Architecture

- `backend/engine.py` (sans GTK) : `Engine` = une `lt.session` + ses téléchargements.
  - Identité = empreinte v1 (`_tid_of` : `info_hashes().v1`). PIÈGE : libtorrent 2 fabrique des torrents
    hybrides v1 + v2 ; `info_hash()` d'un torrent_info et l'empreinte d'un lien magnet ne concordaient pas.
  - Rien en « auto_managed » : pas de file de libtorrent, une pause reste une pause.
  - `poll()` (une fois par seconde, par l'application) : alertes (données de reprise, fin, métadonnées,
    erreurs), règle de partage, données de reprise toutes les 60 s pour ceux qui ont changé. Renvoie des
    `Transfer` (instantanés : état metadata / checking / downloading / seeding / paused / done / error,
    progression sur les fichiers VOULUS, vitesses, temps restant, ratio).
  - Vitesses : moyennes glissantes de libtorrent → mises à 0 pour un téléchargement complet ou en pause.
  - Partage (`seed_policy`) : ratio (envoyé ÷ voulu ≥ `seed_ratio`), always, never ; arrêt = pause +
    `seed_stopped`. Relancé à la main après coup → `seed_forever`.
  - Reprise après redémarrage : `<id>.resume` (`write_resume_data_buf`, avec le dictionnaire d'infos :
    un lien magnet n'a pas à retrouver ses métadonnées) + `state.json` (ordre d'ajout, fin signalée, partage
    arrêté). `shutdown()` attend les données de reprise (5 s au plus). Fichiers abîmés : ignorés (`errors`).
  - Fichiers : `files()`, `set_wanted` (priorité 0 / 4). Recoché après la fin : la fin est signalée de
    nouveau. Coché ou repris : `_find_sources` (force_reannounce + DHT) — un torrent « fini » laisse partir
    les sources complètes (deux complets n'ont rien à s'échanger).
  - Noms piégés (« ../ », absolus) : libtorrent les ramène dans le dossier (`piege/evade.txt`), testé.
  - Limites de vitesse générales : NE S'APPLIQUENT PAS au réseau local (classe de pairs locale de
    libtorrent, voulu). Tests et captures : `handle.set_download_limit` (limite propre au téléchargement).
  - `local_only` (tests) : 127.0.0.1, ni DHT / LSD / UPnP, `min_reconnect_time` 1, TCP seulement — en uTP
    sur la boucle locale, une source quittée n'était jamais recontactée.
- `app.py` : `TelemaqueApp` garde le moteur et la boucle (`_poll`, protégée : une exception ne doit pas
  figer la liste pour de bon), une seule fenêtre (`show_window`), arrière-plan (`hide_to_background` :
  `hold()`, fenêtre cachée, toujours à jour), notifications (Gio.Notification ; actions DÉTAILLÉES
  « app.show-transfer::<id> » — PyGObject n'a pas `set_default_action_and_target_value`), inhibition de la
  veille pendant un téléchargement, HANDLES_OPEN (fichiers .torrent, URI magnet:), `--version` répondu
  avant GTK. Moteur injectable (`TelemaqueApp(engine=…)`) pour les tests.
- Icône de la barre du haut (`telemaque/tray.py`, fonctionnalité `tray`, demande de Tof ; REPRISE D'ITHACA,
  `backend/tray.py`) : StatusNotifierItem + com.canonical.dbusmenu écrits à la main (libayatana-appindicator
  est en GTK 3), enregistrés auprès de org.kde.StatusNotifierWatcher (extension AppIndicator de Zorin /
  Ubuntu ; sans elle, rien ne s'affiche, rien ne casse). Montrée en arrière-plan (`hide_to_background`),
  retirée quand la fenêtre revient ou qu'on quitte. Menu : état (« 2 téléchargements en cours — ↓ … »),
  Afficher Télémaque, Tout mettre en pause / Tout reprendre (`Engine.pause_all` / `resume_all` : marque
  `paused_all`, « reprendre » relance ceux-là et les téléchargements en pause, pas les partages arrêtés par
  la règle), Quitter ; clic sur l'icône = fenêtre. Republié seulement si le menu change (relecture chaque
  seconde). Pièges d'Ithaca gardés : `hicolor/index.theme` dans data/icons (sinon « ••• »), `menu_label`
  (l'extension avale le premier « _ »). Testé : `test_tray.py` (fausse barre, sous dbus-run-session).
- Supprimer le fichier .torrent après l'ajout (fonctionnalité `delete_torrent`, COUPÉE par défaut, demande de
  Tof) : `add_torrent_file(delete_source=True)` → noté dans `state.json`, fichier effacé seulement une fois
  les données de reprise ÉCRITES et contenant le torrent (`_delete_source`) : un plantage juste après l'ajout
  ne perd rien. Jamais un lien, jamais dans le dossier d'état. Testé : `ExtrasTest`, ui_smoke.
- Barre latérale (idée de Tof) : Adw.OverlaySplitView, vues Tous / En cours (pas complets, pause comprise) /
  Terminés (complets) avec leur nombre (`FILTERS`, `matches`), filtre du Gtk.ListBox relancé à chaque relecture
  (un téléchargement fini change de vue), page vide propre à la vue (`none`), titre du contenu = la vue,
  F9 / bouton = masquer (`sidebar_visible`, retenu seulement hors repli), vue retenue (`filter`). Fenêtre
  < 560 sp : barre repliée par-dessus la liste (Adw.Breakpoint), refermée après un choix.
- Ligne d'un téléchargement (demande de Tof) : à gauche l'état (`status_text`, sans ratio), à droite sous la
  barre « N sources · N pairs · ratio » (`peers_text` : sources = seeds reliés, pairs = les autres ; ratio
  seul en pause / terminé, rien que les sources pendant la recherche des infos). En anglais : seeds / peers.
- Barre d'état en bas (demande de Tof) : IP publiques IPv4 ET IPv6 (`external_ip_alert`, annoncée famille par
  famille → `note_external_ip` garde les deux ; avant, l'IPv6 remplaçait l'IPv4 ; celles du VPN s'il y en a un ;
  pas d'IP locale, choix de Tof). Réseau changé (VPN coupé / remis — retour de Tof : l'adresse du VPN restait,
  libtorrent ne l'apprend qu'aux annonces suivantes, jusqu'à 30 min) : Gio.NetworkMonitor « network-changed »
  (rafale → une réaction 2 s après) → `Engine.network_changed` : adresses oubliées (« vérification… »),
  `reopen_network_sockets(reopen_map_ports)` (drapeau OBLIGATOIRE en Python, sinon ArgumentError de Boost),
  trackers + DHT relancés. Ça NE SUFFIT PAS (retour de Tof : VPN activé APRÈS le lancement → bloqué sur
  « vérification… » : la nouvelle interface n'a pas de « votes », les anciennes votent toujours pour l'ancienne
  adresse, libtorrent ne signale rien, et son API Python ne donne pas l'adresse autrement). D'où la fonctionnalité
  `public_ip` (active par défaut, choix de Tof) : `backend/publicip.py` demande l'adresse à ipify.org
  (api.ipify.org / api6.ipify.org, HTTPS, dans un fil, réponse vérifiée : adresse globale de la bonne famille)
  au démarrage et 2 s après chaque changement de réseau ; la plus récente gagne (`_ip_seq`) ;
  `Engine.set_public_ips` fait foi (`looked_up` : famille vide = « aucune », pas d'IPv6 par ex.). Port + « joignable » (compteur `net.has_incoming_connections`), DHT
  désactivé / connexion… / actif avec N nœuds (compteur `dht.dht_nodes`) ; compteurs par
  `post_session_stats` à chaque relecture (`session.status()` est dépréciée). `Engine.network()` → `NetInfo`.
- `ui/window.py` : liste (Gtk.ListBox boxed-list dans un Adw.Clamp, `TransferRow` : nom, barre, état,
  pause / reprise, menu Ouvrir / Afficher dans le dossier / Fichiers… / Supprimer…), accueil
  (Adw.StatusPage), Ctrl+O / Ctrl+V / glisser, question de fermeture (« Continuer en arrière-plan ? », case
  « Ne plus demander » → réglage `on_close`), `status_text`.
- Sélection multiple et déplacement (demande de Tof, « comme qBittorrent ») : case ronde à droite de chaque
  ligne (`Gtk.CheckButton` classe « selection-mode »), `MainWindow.selected` ; barre du bas dans un Gtk.Revealer
  (« N sélectionnés », Tout désélectionner = Échap, Tout sélectionner = Ctrl+A sur la VUE courante, Reprendre,
  Pause, Déplacer…, Supprimer… = Suppr ; une seule question pour N). « Arrêter » de qBittorrent 5 = notre pause.
  Déplacer (aussi dans le menu de la ligne) : `Engine.move` → `move_storage(fail_if_exist)` — rien n'est écrasé
  (refus, fichiers laissés en place, alerte), pendant ou après le téléchargement ; état « moving » (pause et
  « Déplacer » grisés) jusqu'à `storage_moved(_failed)_alert` → `on_moved` ; nouvel emplacement retenu par les
  données de reprise (testé après redémarrage). Testé : `MoveTest`, `selection_multiple` d'ui_smoke.
- Fichiers incomplets en « .part » (fonctionnalité `part_suffix`, active par défaut, demande de Tof ; comme le
  « .!qB » de qBittorrent) : `Engine(part_ext=…)` / `set_part_ext` (coupée → vrais noms tout de suite),
  `_sync_names` : `rename_file` vers `orig_files()` + ext tant que `file_progress` < taille ; appelé à l'ajout,
  aux métadonnées, `file_completed_alert` (catégorie file_progress du masque), `torrent_checked_alert`, fin,
  `set_wanted`, fin de déplacement ; jamais pendant une vérification ni un déplacement. Noms gardés par les
  données de reprise. `files()` montre les vrais noms, `content_path` d'un fichier seul = son nom du moment.
  Testé : `PartExtTest` (pause + redémarrage, coupure, fichier seul, fichier décoché), `extension_part` d'ui_smoke.
- Renommer (demande de Tof, comme qBittorrent) : seuls les noms SUR LE DISQUE changent — le torrent reste le même
  pour le tracker et les pairs (empreinte, numéros de fichiers). Noms voulus = `meta["names"]` ({indice: chemin},
  sans « .part ») par-dessus `orig_files()` (`_base`), appliqués par `_sync_names` (`rename_file`, « .part »
  compris), retenus au redémarrage. `engine.renamed(paths, index, name, root)` (pur : `valid_component`, deux
  fichiers au même chemin refusés) sert au dialogue d'ajout et au moteur ; `Engine.rename` : fichier (son nom, il
  reste dans son dossier) ou dossier du torrent (premier élément de tous les chemins ; torrent d'un seul fichier :
  ce fichier) ; jamais par-dessus ce qui existe sur le disque, refusé pendant un déplacement / une vérification /
  sans informations (`RenameError.code`, messages : `dialogs.rename_error`). Ancien dossier vidé retiré
  (`_cleanup`, sur `file_renamed_alert`, jamais un fichier). Ajout : `add_torrent_file(names=)` →
  `params.renamed_files`. Nom de la ligne / `content_path` = noms choisis (`_shown_name`). Interface :
  `common.RenameDialog` (nom sélectionné sans l'extension comme Nautilus, erreur sous le champ, la fenêtre reste) ;
  crayon du titre et de chaque fichier dans le dialogue d'ajout, « Renommer… » du menu de la ligne (dossier ou
  fichier seul), crayon de chaque fichier dans « Fichiers… ». Testé : `RenameTest`, `renommer` d'ui_smoke.
- Fichiers dépliés sous la ligne (demande de Tof : une saison complète, voir chaque épisode) : flèche à gauche
  du nom (`TransferRow.expander`, place gardée même sans fichiers à déplier : noms alignés), active si
  `Transfer.file_count` > 1 (`Engine._file_count`, retenu). Dépliée : `FileLine` par fichier (icône fini / en cours
  / décoché, chemin sous le dossier du torrent, petite barre, « 45 % » ou la taille une fois fini), relue à chaque
  relecture SEULEMENT si dépliée (file_progress coûte), 200 lignes au plus (puis « … et N autres »). État déplié
  retenu le temps de la session (`MainWindow.expanded`). Testé : `fichiers_deplies` d'ui_smoke ; capture
  `tools/screenshot.py --expand`. PIÈGE de test : ne pas lancer deux ui_smoke en même temps (ports fixes 47811 /
  47812 : le premier téléchargement n'aboutit plus).
  Sur chaque fichier déplié (demande de Tof) : ⏸ / ▶ « Arrêter / Reprendre ce fichier » (= la case de
  « Fichiers… », `MainWindow.set_file_wanted` ; caché sur un fichier fini) et 🗑 « Supprimer ce fichier… »
  (confirmation, `Engine.delete_file`). PIÈGE libtorrent : mettre un fichier à la priorité 0 RECOPIE ses morceaux
  dans le fichier caché « .<empreinte>.parts » ; effacer puis revérifier les y retrouvait (place pas libérée,
  avancement resté à 100 %). Ordre : effacer (« .part » compris), `force_recheck`, PUIS priorité 0. Les morceaux à
  cheval sur les voisins sont retéléchargés (un ou deux). Refusé pour un torrent d'un seul fichier (« Supprimer »
  du torrent) et pendant une vérification / un déplacement. Après une revérification, les fichiers de
  remplissage (torrents hybrides) comptaient dans total_wanted mais plus dans total_wanted_done : fini resté à 97 %
  → `_complete` regarde aussi `is_finished`. Testé : `DeleteFileTest`, `fichiers_deplies` d'ui_smoke.
- PIÈGE libtorrent : une alerte ne vit que jusqu'au `pop_alerts()` suivant. Un rappel (`on_moved` → la fenêtre
  → `refresh()` → `poll()`) qui relançait la lecture des alertes PENDANT la boucle libérait les suivantes →
  segfault (`polymorphic_id_generator<alert>`, vu sous gdb). `_handle_alerts` refuse la réentrée (`_in_alerts`) ;
  testé par `test_callback_polling_again_is_safe`.
- `ui/dialogs.py` : `AddDialog` (dossier, « Ajouter en pause », fichiers à cocher ; lien magnet : pas
  encore de fichiers), `MagnetEntryDialog` (prérempli depuis le presse-papiers), `FilesDialog` (cocher en
  cours de route, avancement par fichier). `ui/preferences.py` : Général (dossier, fermeture, partage,
  vitesse, apparence), Réseau (port, DHT), Fonctionnalités.
- Application par défaut (Préférences → Général, demande de Tof, comme l'interrupteur d'Odysseus) : `defaultapp.py`
  (même module dans Calypso, Nausicaa et Télémaque, seuls `TYPES` changent) — activé : `set_default_app` sur
  chaque type (alias de mimeapps.list compris, lignes de « <bureau>-mimeapps.list » retirées, repris
  d'Odysseus), application d'avant notée par type (`previous_defaults`) ; coupé : elle revient, sinon
  `reset_type_associations` + nos lignes retirées. État = celui du système (`MAIN`). Grisé sans lanceur
  installé (lancé depuis les sources). Testé : `test_defaultapp` (vrais mimeapps.list, processus à part : GIO
  garde les dossiers XDG du premier usage ; lanceur copié avec Exec=true, GIO ignore un Exec introuvable).
  Types : magnet + .torrent.

## Chasse de décembre 2026 (tests `HuntTest`, ils échouent sur la 1.0.8)

- Dossier ou fichiers absents au démarrage (clé, disque pas monté, point de montage vide) : libtorrent oubliait tout
  l'avancement et l'enregistrait — 0 % même le disque revenu. `Engine.absent` (pas confiés à libtorrent, état « error »,
  `Transfer.absent`), repris tout seuls au retour (`_check_absent`, toutes les 5 s) ; « Reprendre » = recommencer exprès.
  Doublons : `Engine.known(tid)`, pas `handles`.
- Quitter pendant un déplacement : libtorrent le finit en se fermant sans le noter → `meta["moving_to"]`, relu par `_load`.
- Disque plein : `_write_state` note l'erreur au lieu de la lever (toutes les alertes suivantes étaient perdues, fin
  jamais annoncée).
- Icône de la barre sur SA connexion D-Bus (repris de Sirène, comme Ithaca).

## Audit de novembre 2026 (tests `AuditTest` de test_engine, ils échouent sur l'ancien code)

- Noms non UTF-8 (vieille clé, archive de Windows) : l'interface Python de libtorrent passe TOUT chemin en UTF-8
  (ni « \udcXX » ni octets acceptés). .torrent lu par ses OCTETS (`engine._torrent_info`, 64 Mo au plus ; avant :
  « No such file or directory » → « pas un torrent valide ») ; dossier d'enregistrement / de déplacement non
  UTF-8 → `engine.PathError`, refusé avec un message par `common.folder_usable` (ajout, déplacement, Préférences ;
  avant : UnicodeEncodeError sans message). state.json et settings.json en `ensure_ascii` (un chemin non UTF-8,
  « supprimer le .torrent » par exemple, bloquait TOUT enregistrement). `settings.download_dir()` : « ~ » compris,
  absolu, UTF-8, sinon Téléchargements.
- Fichier recoché (case, ⏸ / ▶) sur un torrent dont le partage a été arrêté par la règle : il restait en pause pour
  toujours ; relancé à la main, il partageait ensuite sans fin. Maintenant `set_wanted` le relance sans
  `seed_forever` (décidé d'après l'avancement du FICHIER : l'état du torrent est en retard juste après).
- Petits : dossier tapé à la main relatif (« Films ») → dans le dossier personnel, pas le dossier courant du
  processus ; plusieurs liens magnet déposés : tous ajoutés ; « Ouvrir » part du dossier Téléchargements de
  xdg-user-dirs (pas « ~/Téléchargements » écrit en dur).
- Mise en veille (fonctionnalité `inhibit`, choix de Tof) : empêchée seulement pendant une VRAIE activité
  (`app.keeps_awake` : données qui arrivent, vérification, déplacement), puis `INHIBIT_GRACE` (5 min) de marge ;
  avant, tout téléchargement inachevé la bloquait — un lien magnet mort gardait le PC éveillé pour toujours.
  Testé : `test_inhibit`.

## Tests

```sh
python3.12 -m unittest discover -s tests            # moteur : vrais échanges entre deux moteurs locaux
dbus-run-session -- python3.12 -m unittest discover -s tests -p "test_tray.py"   # icône de la barre
xvfb-run -a -s "-screen 0 1280x900x24" python3.12 tests/ui_smoke.py   # doit finir par « Aucune erreur. »
LANGUAGE=en … ; LANGUAGE=de …
python3 -m pyflakes telemaque tests tools
```

Une fois (sur une dizaine de passages), 5 échecs du moteur non reproduits ensuite : à surveiller (ports ?).
`tests/samples.py` : contenus aléatoires, `make_torrent` (sans tracker), `make_evil_torrent` (bencode à la
main). ui_smoke : un moteur « partageur » dans le même processus, reliés par `connect_peer` ; notifications
interceptées (`app.send_notification`). PIÈGE de test : juste après `set_wanted`, l'état de libtorrent est
en retard (« complete » encore vrai) — attendre la taille des fichiers.
Captures : `LANGUAGE=fr xvfb-run -a -s "-screen 0 1400x1000x24" python3.12 tools/screenshot.py SORTIE.png
[--dark] [--empty] [--add] [--files] [--prefs=PAGE] [--close]` (faux contenus partagés en local, états
mis en scène). README : `docs/captures/` en français.

## Publication (comme Calypso)

Paquet, commande et module : `telemaque` (nom libre : Ubuntu toutes versions et Debian vérifiés avant la
1.0.0). PPA `ppa:nourpon/telemaque` (créé par Tof) : `tools/ppa.sh` chez Tof (noble puis resolute, garde-fou
« à » en fin de ligne du changelog, puis le site par `tools/site.sh`, dossier Telemaque des pages perso Free).
Nouvelle version : version dans `telemaque/__init__.py`, `debian/telemaque.1`, `<release>` de la fiche
AppStream, entrée de `debian/changelog` (« X~noble1 », date RÉELLE — `date -R`), commit « Version X » sur main :
`.github/workflows/release-deb.yml` publie le .deb dans les Releases (seulement pour un commit « Version… »).
Site : `site/index.html` (anglais, tons verts ; Odysseus bleu, Ithaca violet, Nausicaa orange, Calypso
turquoise), captures de `site/img/` en anglais et en sombre sauf light.png (`LANGUAGE=en … tools/screenshot.py
site/img/dark.png --dark`, add `--dark --add`, files `--dark --files`, light) ; version dans la pastille et
l'accroche, à tenir à jour. Paquet vérifié ici : dpkg-buildpackage, lintian (aucune remarque), appstreamcli.
Dans le bac à sable, /usr/bin/python3 n'a pas `gi` : vérifier le paquet installé avec python3.12.

## Feuille de route

1. FAIT et publié en 1.0.0 : moteur, liste, ajout (.torrent / magnet), fichiers, pause / reprise /
   suppression, partage au ratio, limites, notifications, arrière-plan + icône, barre latérale, barre d'état,
   sources / pairs, suppression du .torrent, reprise au redémarrage, traductions, paquet, PPA, site.
