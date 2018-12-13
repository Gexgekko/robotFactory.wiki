# Starting point

### This is a list of files that work together to make the engine

#### Legend
  * **[FILE]** means it's a file.
  * **[VAR]** means it's a variable. Can be accessed as "variableName".
  * **[OBJ]** means it's an object. Can be accessed as "objectName".
  * **[PROP]** means it's an object property. Can be accessed as objectName.property, objectName["property"] or objectName[_expression_]
  * **[FOLDER]** means it's a folder.


&nbsp;

## /


**[FILE]** [index.html](index)

    The index where the game is displayed.

**[FOLDER]** webfonts

    This folder contains all the fonts that Font-Awesome uses when it can't use the CDN. Right now it contains only the needed files for robotFactory.

&nbsp;

## js/

**[FILE]** [base.js](base)

    The main JS file for the game.

**[FILE]** [jquery.min.js](https://api.jquery.com/)

    The JQuery JS file. Can't be deleted as engine runs on it.

**[FILE]** [bootstrap.min.js](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

    Bootstrap JS file. It can be deleted if you dont use Bootstrap.

    **Warning: Theme engine uses Bootstrap for interface and themes!**

&nbsp;

## css/

**[FILE]** [bootstrap.min.css](https://getbootstrap.com/docs/4.1/getting-started/introduction/)

    Bootstrap CSS file. It can be deleted if you dont use Bootstrap.

    **Warning: Theme engine uses Bootstrap for interface and themes!**

**[FILE]** [all.min.css](https://fontawesome.com/how-to-use/on-the-web/referencing-icons/basic-use)

    The Font-Awesome CSS file.

    It can be deleted but **unit Icon uses it**