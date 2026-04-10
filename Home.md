## Welcome to TimeOverflow 🎉 

First you can read our 👀 [README](https://github.com/coopdevs/timeoverflow/blob/develop/README.md).

To start contributing, install TimeOverflow development environment [on your machine](https://github.com/coopdevs/timeoverflow/wiki/Build-development-environment-with-docker).

### Translations
You want to contribute with translations? visit https://webtranslateit.com/projects/24871-timeoverflow/project_locales

### User import
It is possible to import a user list using our CSV importer functionality. Here is an example of the CSV structure that the importer expects. This table corresponds to the functionality implemented in [`user_importer.rb`](https://github.com/coopdevs/timeoverflow/blob/develop/app/services/user_importer.rb).

| member_uid | entry_date |  first_name | middle_name  | last_name  | gender | date_of_birth | phone | alt_phone | email
|---|---|---|---|---|---|---|---|---|---|
|   |   | errico |   | malatesta |   | 1853-04-12 00:00:00 | +11223344556 |   | errico@anarchy.org

You **do not** need to include the headers in your CSV file, they are only included in the above markdown table for illustration. Only values which are required are included in this example. You can leave the cell empty in your CSV to have Timeoverflow fill it in with a default value. Please also note, the locale that is chosen by the admin in the web interface who is importing the CSV spreadsheet will be used for **all users that are imported**.



