
# Process for Creating New Custom Post Type(s), Template Files in TagDiv Newspaper Child theme:

    1.      Create ACF Fields, CPT Groups

    2.      Create, Register Taxonomy code in functions.php in the root of the Newspaper 
            Child theme

    3.      Create a new template file that uses the loop, header and footer 
            syntax from the Newspaper Child theme in addition to the newly created ACF fields
            ex. https://www.diffchecker.com/aFZTnsZ2

    4.      Upload the newly created template to the root of the Newspaper Child theme

    5.      If everything is working then the new post type will appear in the sidebar of any 
            admin account once the admin user is logged into Wordpress

    6.      If you’re creating a form template and you need a url to easily share, you will need to 
            create a page with-in Wordpress for the front end form to live in. 

    7.      The above can be done by creating a new page with-in Wordpress. Afterwards you simply 
            assign the new page to the new form template.

    8.      If an archive is needed for the new Custom Taxonomy : Go into CPT UI and set the Custom 
            Taxonomy setting for Has Archive to True. A custom archive template can be uploaded to 
            the root of the child theme if a new template is needed.

    9.      While still inside of CPT UI, set with front to False for the newly created Custom Taxonomy
            ( Otherwise you will run into a 404 error due to the way TagDiv rewrites the URLS in 
            combination with the rewrite that ACF is attempting )