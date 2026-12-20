# Créer les utilisateurs

## Créer des utilisateurs dans Wordpress
**Menu Wordpress > Comptes > Ajouter un Compte** <br>
Par privilège décroissant : 

* administrateurs (tous les droits), 
* auteurs, 
* contributeurs.

## Les récupérer dans CiviCRM
**Administration > utilisateurs et permissions > synchroniser**. <br>
Crée un utilisateur CiviCRM par utilisateur Wordpress. 
> Dans les versions récentes de CiviCRM, cette étape n'est pas obligatoire et la migration depuis Wordpress se fait seule.

## Régler les permissions
Les permissions dans CiviCRM sont gérées par le statut dans Wordpress :

* admin : ont tous les droits
* auteurs : gestionnaires dans CiviCRM
* contributeurs : visu sans modification dans CiviCRM

Les permissions sont réglées finement dans : <br>
**Administrer > Utilisateurs et permissions > Accéder aux listes de controle > Autorisations Wordpress**.
> Elles sont normalement correctement réglées à l'installation de l'extension Don du Corps et vous n'avez pas besoin de les modifier.


Si vous voulez les mettre à jour vous pouvez le faire à la main ou bien en bloc à partir du fichier :
```bash
/var/www/html/ddctest/wp-content/uploads/civicrm/ext/don_corps/mgd/00_Civicrm_WP_perm.txt
```
Pour prendre en compre les modifications de ce fichier : 
```bash
cd /var/www/html/ddctest
cv ev 'Civi\DonCorps\WPUsers\WPPriviledges::ModifyCaps("00_Civicrm_WP_perm.txt");'
```

Les permissions type sont :
![permissions type](../../img/Reglage_ACL_Civicrm.png)

## Limiter les répertoires lisibles
Si les permissions d'accès aux fichiers de /var/www sont trop larges, vous aurez un avertissement de sécurité.

Pour éviter ce problème, activez [.htaccess]( https://civicrm.org/advisory/civi-sa-2014-001-risk-information-disclosure)

```bash
nano /etc/apache2/apache2.conf
```

* Naviguez jusqu'aux lignes suivantes <br>
```bash
<Directory /var/www/>
Options Indexes FollowSymLinks
AllowOverride None
Require all granted
</Directory>
```

* Changez : <br>
```bash
AllowOverride None 
par AllowOverride All
```

* Relancez Apache2 <br>
```bash
systemctl restart apache2
```

