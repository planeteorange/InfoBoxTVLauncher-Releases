# InfoBoxTV Launcher — Politique de confidentialité / Privacy policy

Dernière mise à jour / Last updated: 2026-12-25

## Français

InfoBoxTV Launcher est un écran d'accueil pour Android TV et Google TV. Il ne demande aucun compte, n'affiche aucune publicité et ne contient aucun outil de statistiques ni de suivi.

**Ce qui reste sur la box.** Vos réglages, favoris, raccourcis, images et le mode enfant (avec ses codes) sont enregistrés uniquement sur la box. La liste de vos applications est lue sur la box pour les afficher ; elle n'est jamais envoyée.

**Météo (désactivée par défaut).** Si vous l'activez, la box envoie au relais météo d'InfoBoxTV (hébergé chez Cloudflare) le nom de ville que vous tapez, ou les coordonnées de la ville choisie. Avec « Détecter ma ville », le relais utilise l'adresse IP de la box pour trouver la ville. Le relais transmet la demande à WeatherAPI.com et ne garde aucun journal ni base de données ; l'adresse IP n'est conservée qu'environ une minute pour limiter le nombre d'appels. Désactiver la météo efface la ville et le dernier bulletin de la box.

**Nouveaux films et séries (activés par défaut).** Avec le thème NEON GALAXY, si l'application d'une des plateformes prises en charge (Netflix, Prime Video, Disney+, Canal+, Apple TV, HBO Max) est installée, la box demande environ une fois par jour au relais d'InfoBoxTV (hébergé chez Cloudflare) la liste des nouveautés. Elle envoie seulement le pays choisi dans Android, jamais la liste de vos applications. Le relais demande les titres à TMDB (themoviedb.org) sans lui transmettre votre adresse IP ; il ne garde aucun journal, et l'adresse IP n'y est conservée qu'environ une minute pour limiter le nombre d'appels. Les images sont lues directement chez TMDB (image.tmdb.org) qui, comme tout site, voit l'adresse IP de la box. La dernière liste reçue reste sur la box six mois au plus. Pour arrêter ces demandes, désactivez « Nouveaux films et séries » dans les réglages d'InfoBoxTV.

**Vidéo InfoBoxTV (versions 0.23.0 et 0.23.1 seulement).** Dans ces versions, avec le thème NEON GALAXY, l'accueil demande à YouTube, environ une fois par heure quand il est utilisé, la dernière vidéo publique de la chaîne InfoBoxTV et son image (youtube.com et i.ytimg.com). Aucun compte ni identifiant n'est ajouté ; YouTube (Google) voit l'adresse IP de la box. Pour arrêter ces demandes, désactivez « Vidéos InfoBoxTV sur l'accueil » dans les réglages, ou installez une version plus récente.

**Test réseau (TV Health).** Seulement quand vous appuyez sur « Tester », la box contacte google.com, connectivitycheck.gstatic.com, cloudflare.com et one.one.one.one, sans aucun identifiant.

**Service d'accessibilité « InfoBoxTV : touche Accueil ».** InfoBoxTV utilise l'API AccessibilityService d'Android pour une seule chose : ouvrir InfoBoxTV avec la touche Accueil. Le service n'est actif que si vous l'autorisez dans Android, après un écran d'accord. Il reçoit les touches de la télécommande pour repérer la touche Accueil, et laisse passer toutes les autres sans les garder ; il reçoit aussi l'ouverture de l'accueil d'origine. Il ne reçoit jamais le contenu de l'écran ni ce que vous tapez. Rien n'est enregistré ni envoyé hors de la box. Vous pouvez le désactiver à tout moment dans les réglages d'accessibilité d'Android.

**Enfants.** L'application ne collecte aucune donnée sur les enfants. Le mode enfant fonctionne entièrement sur la box.

**Contact :** axellouni@gmail.com

## English

InfoBoxTV Launcher is a home screen for Android TV and Google TV. It needs no account, shows no ads and contains no analytics or tracking.

**What stays on the box.** Your settings, favourites, shortcuts, pictures and kids mode (with its codes) are stored only on the box. The list of your apps is read on the box to show them; it is never sent.

**Weather (off by default).** When you turn it on, the box sends InfoBoxTV's weather relay (hosted on Cloudflare) the city name you type, or the coordinates of the city you chose. With "Détecter ma ville", the relay uses the box's IP address to find the city. The relay forwards the request to WeatherAPI.com and keeps no log or database; the IP address is kept only about one minute to limit the number of calls. Turning weather off removes the city and the last report from the box.

**New films and series (on by default).** With the NEON GALAXY theme, when the app of a supported platform (Netflix, Prime Video, Disney+, Canal+, Apple TV, HBO Max) is installed, the box asks InfoBoxTV's relay (hosted on Cloudflare) for the list of new titles about once a day. It sends only the country set in Android, never the list of your apps. The relay asks TMDB (themoviedb.org) for the titles without passing on your IP address; it keeps no log, and the IP address is kept there only about one minute to limit the number of calls. The pictures are read directly from TMDB (image.tmdb.org) which, like any website, sees the box's IP address. The last list received stays on the box for six months at most. To stop these requests, turn off "Nouveaux films et séries" in InfoBoxTV's settings.

**InfoBoxTV video (versions 0.23.0 and 0.23.1 only).** In these versions, with the NEON GALAXY theme, the home asks YouTube, about once an hour while it is in use, for the newest public video of the InfoBoxTV channel and its picture (youtube.com and i.ytimg.com). No account or identifier is added; YouTube (Google) sees the box's IP address. To stop these requests, turn off "Vidéos InfoBoxTV sur l'accueil" in the settings, or install a newer version.

**Network test (TV Health).** Only when you press "Tester", the box contacts google.com, connectivitycheck.gstatic.com, cloudflare.com and one.one.one.one, with no identifier.

**Accessibility service "InfoBoxTV: Home key".** InfoBoxTV uses Android's AccessibilityService API for one thing only: opening InfoBoxTV with the Home key. The service is active only if you allow it in Android, after a consent screen. It receives the remote's keys to spot the Home key and lets every other key through without keeping it; it also receives the opening of the original home screen. It never receives screen content or what you type. Nothing is stored or sent off the box. You can turn it off at any time in Android's accessibility settings.

**Children.** The app collects no data about children. Kids mode runs entirely on the box.

**Contact:** axellouni@gmail.com
