# Fityourbike — prototype v0.8.0

Site de test : https://routhiautom.github.io/fityourbike/

La version 0.8.0 ajoute les études de test liées à un profil et un vélo : compteur de cinq vidéos valides, reprise et PDF. Cette fonction apparaîtra après la mise à jour du service Supabase existant ; aucun paiement n’est activé.

Le site propose un parcours plus visuel : accueil illustré et action suivante, cinq étapes, préparation séparant profil et vélo, choix de pratique par cartes et guides de capture. Les résultats présentent l’image annotée et une courbe adaptée à l’écran ; le bilan met le PDF en évidence.

Les ajustements, transferts, exports et contrôles détaillés sont accessibles à la demande. Les sauvegardes existantes restent compatibles.

Le compte est disponible dans « Mon compte » pour les premiers essais personnels avec Supabase. La connexion utilise un lien email à usage unique et les modèles par défaut, sans modification de leur contenu. Utiliser d’abord l’adresse du compte Supabase propriétaire : le service email par défaut est réservé aux adresses de l’équipe. Les tests automatisés simulent Auth sans envoyer d’email ; le propriétaire a confirmé en 0.6.1 la connexion réelle, la sauvegarde de l’étude, la conservation d’un rapport et le téléchargement de son PDF. [Restrictions SMTP Supabase](https://supabase.com/docs/guides/auth/auth-smtp).

Ouvrir « Mon compte », demander le lien puis l’ouvrir dans la messagerie. Les paramètres de connexion sont immédiatement retirés de l’URL. La session reste en mémoire et prend fin au rechargement. Sauvegarder volontairement le brouillon avant de quitter la page : le lien peut ouvrir un nouvel onglet.

La gestion des vélos permet de modifier la fiche d’un vélo et de le retirer de l’étude après confirmation, avec ses seules observations de pédalage. Une correction des mesures de départ après analyse demande confirmation ; les ajustements physiques suivants restent à renseigner dans « Vos mesures après ajustement ». Mettre à jour volontairement les sauvegardes pour y répercuter les changements.

La copie privée présente désormais un aperçu de son contenu avant la reprise. Après confirmation, « Mon étude » s’ouvre directement avec le vélo sélectionné.

La copie privée du compte regroupe profil, vélos, résumés et images du rapport. Son envoi est volontaire, avec confirmation avant remplacement ou suppression. « Mes rapports datés » conserve une copie indépendante par vélo, permettant de télécharger son PDF même après modification ou effacement du brouillon. Une nouvelle copie remplace la précédente pour ce vélo ; aucun historique de versions n’est conservé. Aucun email avec rapport en pièce jointe n’est encore envoyé.

« Rapport PDF » indique les éléments renseignés, partiels, manquants ou non réalisés, avec accès au bon écran, à la bonne vue et au bon exercice. Ce suivi décrit le contenu du rapport sans valider une position ; un PDF reste téléchargeable avec ses limites explicites.

Le transfert entre appareils est disponible dans « Mon étude » : exporter le JSON puis l’importer sur l’autre appareil. Le contenu est vérifié et son remplacement demande confirmation. La copie locale précédente est conservée ; les vidéos doivent être sélectionnées à nouveau pour poursuivre les analyses.

Le prototype comprend profil, vélos, guides de prise de vue, observation du pédalage et de mouvements de mobilité, repères sous les chaussures, comparaison des réglages déclarés et PDF. Une prise inexploitable ne remplace pas les observations précédentes. Les parcours MP4, la reprise, le transfert et le PDF sont vérifiés sur Chrome et WebKit avec un profil iPhone ; aucun essai sur iPhone physique n’est revendiqué.

Cette distribution contient uniquement les fichiers compilés. Les vidéos et photos choisies sont traitées dans le navigateur, sans envoi à GitHub ou Supabase. Les vidéos et trajectoires complètes ne sont pas sauvegardées. La clé Supabase intégrée est publique ; les accès aux données exigent une session vérifiée. Aucun secret serveur n’est publié.

« Sauvegarder sur cet appareil » conserve volontairement profil, vélos, résumés et images annotées dans ce navigateur. La sauvegarde est manuelle et indépendante du compte : les changements suivants doivent être sauvegardés à nouveau. Après rechargement, choisir « Reprendre le brouillon ». La copie locale peut être supprimée ; le PDF peut être téléchargé sur l’appareil.

Le fichier d’étude exporté contient profil, douleurs déclarées, vélos, résumés et images du rapport. Il n’est pas chiffré : le conserver dans un emplacement personnel. L’import ne sauvegarde rien automatiquement.

Les mesures restent expérimentales et aucune plage de réglage n’est prescrite. Le paiement, le quota commercial et l’envoi du rapport par email restent à développer. Les licences des composants sont conservées dans le dossier licenses.
