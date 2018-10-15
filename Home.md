Welcome to the translation-service wiki!

Translation service service helps you to maintain translation key-value pair per culture. Cultures are added from the standard culture list from here: http://docwiki.embarcadero.com/RADStudio/Tokyo/en/Language_Culture_Names,_Codes,_and_ISO_Values. Almost all cultures are added. You just need to seed the data and maintain the translations. You can export/ import this data in excel and json formats.

To start with:

1. Clone the repository.
2. Rebuild the project for the first time.
3. Create a database with name : [TranslationServiceDB].
4. Go to PersistenceLayer -> GenerateDbTables.txt and run the script on above database. It should add database tables and seed the culture table data.
5. Go to Web -> Web.config and change the database connection string to point it to your local database.
6. Start the web project.