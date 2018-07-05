Whenever we make changes in the repository that need to display text we add or edit new locales in [config/locales/en.yml](https://github.com/coopdevs/timeoverflow/blob/develop/config/locales/en.yml). Other languages will be updated through https://www.localeapp.com/projects/10031.

When we have changes merged in develop branch: 

`git checkout develop`

`git pull`

`git checkout -b "translations/20180704"`

in our local machine execute

`bundle exec localeapp push config/locales/en.yml`

This will send all news locales (english) to localeapp.com

Now english translations are in [https://www.localeapp.com/projects/10031](https://www.localeapp.com/projects/10031) ready for translations

When translations are completed: 

`bundle exec localeapp pull`

**Add to commit only languages that are in ```config/application.rb``` (```config.i18n.available_locales```) except ```en.yml```**, other languages are in localeapp.com because some people have shown interest in making translations into these languages but are not ready to production.

`git add config/locales/ca.yml config/locales/es.yml config/locales/eu.yml config/locales/pt-BR.yml`

`git commit -m "New translations"`

`git push`

## And Pull Request :wink: 