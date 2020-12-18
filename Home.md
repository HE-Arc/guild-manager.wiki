Welcome to the guild-manager wiki!

The website is available on the following url: https://guildmanager.srvz-webapp.he-arc.ch/

- [Maquettes](guild-manager_sketches.pdf)
- [Schéma de la base de données](db_diagram/db.png) 
- [Versions](Milestones)

## Features manquantes
Technologies:
- Vrai système de token
- Hash des mots de passes dans la base de donnée
- Utilisation de middlewares (notamment pour l'authentification)
- Réutilisation de composants
- Ajouter la possibilité de modifier les mots de passes (`user`, `guild`, `event`)
- Utilisation de StyleCI

Logique de l'application:
- Test de compatibilité entre les guildes et les personnages (même serveur? même faction?)
- Test de compatibilité pour les classes, rôles et factions (ex: Un Guerrier ne peut pas être un healer, Il n'y a pas de paladin dans la horde)
- Confirmation d'un master/admin pour rejoindre une guilde
- Confirmation avant suppression
- Gérer le cas ou l'unique maître d'une guilde quitte la guilde
- Possibilité de rejoindre une guilde ou un événement en donnant un code/mot de passe
- Gestion des système de loot (chacun son tour, aléatoire, décision du leader(seul système implémenté))

## Presentation (WIP)
- https://docs.google.com/presentation/d/1kr2YlLYd0JPuTCiJ9jr-7F076W5GHxWzrQ-B16v-VY4/edit#slide=id.gb1a601350a_0_44

## Launch
- `npm install` and `npm run watch` in one terminal
- then `php artisan migrate:refresh --seed` and finally `php artisan serve` in another

## Deployment
- open *git bash*
- `ssh poweruser@guildmanager.srvz-webapp.he-arc.ch –p1427` (be sure to have a registered ssh key in your `.ssh/id_rsa.pub` file)
- `ssh -p1427 poweruser@srvz-webapp.he-arc.ch`

Database:
- `mysql -u $GROUPNAME -h mysql -p$PASSWORD`
- https://www.liquidweb.com/kb/show-list-mysql-databases-on-linux-via-command-line/
- https://www.siteground.com/kb/how_can_i_empty_out_an_sql_database/

## Links
- Vue:
   - https://stackoverflow.com/questions/43292810/how-to-call-a-method-in-vue-app-from-the-vue-component
- Vuetify:
   - https://vuetifyjs.com/en/getting-started/wireframes/
- Vuex:
   - https://www.digitalocean.com/community/tutorials/handling-authentication-in-vue-using-vuex
   - ❗ ❗ ATTENTION MUTATIONS MULTIPLE PARAMS: https://stackoverflow.com/questions/46097687/vuex-passing-multiple-parameters-to-mutation ❗ ❗ 
- Vue-router:
   - https://www.digitalocean.com/community/tutorials/how-to-set-up-vue-js-authentication-and-route-handling-using-vue-router
   - https://router.vuejs.org/guide/advanced/meta.html
   - https://router.vuejs.org/guide/advanced/navigation-guards.html#global-before-guards
- Eloquent:
   - https://laravel.com/docs/8.x/eloquent
   - https://stackoverflow.com/questions/30560485/create-models-from-database-in-laravel-5
- Laravel:
   - https://laravel.com/docs/8.x/requests
   - https://www.studentstutorial.com/laravel/crud_example
   - https://laravel.com/docs/8.x/eloquent
   - https://stackoverflow.com/questions/36812476/how-to-change-value-of-a-request-parameter-in-laravel
- Axios:
   - https://github.com/axios/axios
   - https://medium.com/javascript-in-plain-english/implement-movie-app-with-vue-vuetify-axios-open-movie-database-api-d12290318cf9
- Icons:
   - https://materialdesignicons.com/



