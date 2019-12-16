#   Process for Importing Custom Post Type(s), Template Files in TagDiv Newspaper Child Theme:

    1.      Export ACF Fields, CPT Groups 
            (Export is available via Tools under CPT UI, Custom Fields)

    2.      Make a copy of the Taxonomy/Taxonomy register code that is in the functions.php file

    3.      Import ACF Fields, CPT Groups 
            (Import is available via Tools under CPT UI, Custom Fields)

    4.      Add the Imported Custom taxonomy to the functions.php file 
            in the root of the Newspaper Child theme
            ( The above can be found with-in functions.php of existing theme )

    5.      If this is a form, upload it to the includes folder inside of the Parent Theme
            If this is a single post, upload it to the root of the child theme(Newspaper-Child)
            If this is an archive, upload it to the root of the child theme(Newspaper-Child)
            

    6.      Update the template(s) to use the loop, 
            header and footer syntax from the TagDiv Newspaper theme: 
            ex. https://www.diffchecker.com/aFZTnsZ2

    7.      If you need a url to easily view and you’re importing a form template, 
            you will need to create a new  Wordpress page for the template to exist 
            with-in 

    8.      The above can be done by creating a new page inside of Wordpress. 
            Once that's done, simply assign the new page to the 
            imported form template via the page attributes

    9.      If an archive is needed for the imported Custom Taxonomy : Go into CPT UI and 
            set the Custom Taxonomy setting for Has Archive to True

    10.     While still inside of CPT UI, set with front to False inside of the settings 
            for the imported Custom Taxonomy 
            (Otherwise due to the TagDiv routing, you will run into a 404 error when trying 
            to load the rewritten url.)