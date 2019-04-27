# Logos
The icons and logos are stored in `src/main/resources/static/img`.

# Colours and Theme (CSS)
The Sass files need to be manually updated to modify the colour scheme and/or theme of the website; they are stored in the `src/main/sass` directory. To learn how to compile the Sass files, please visit the [Building & Testing Sherlock](https://github.com/DCS-Sherlock/Sherlock/wiki/Building-&-Testing-Sherlock) page.

# Messages/Text Displayed
Text displayed to the user on the website is stored in the `messages.properties` file. Changes to this file will be reloaded when Sherlock restarts.

# Help Centre
All questions and answers displayed to the user on the Help Centre are stored in the `help.properties` file. For each question there needs to be two values in the file:
* The first property can have any name, as long as it does not end with `_answer`. This value will store the question.
* The second property must have the name of the previous property appended with `_answer`. This value will store the answer to the question.

For example:
![](https://i.imgur.com/2tGuJMB.png)

# Localisation
To add an additional language, new `messages.properties` and `help.properties` files need to be created. For example, if you want to add support for French you need to create both a `messages_fr.properties` file and a `help_fr.properties` file. All the keys must match the original `messages.properties` and `help.properties` files, with the value for each being the translation.

# Terms and Conditions
The terms and conditions are stored in the `src/main/resources/templates/help/terms.html`. A knowledge of HTML is required to update this file.

# Privacy Policy
The privacy policy is stored in the `src/main/resources/templates/help/privacy.html`. A knowledge of HTML is required to update this file.