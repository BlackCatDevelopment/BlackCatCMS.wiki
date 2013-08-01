BlackCat can handle templates with variants. This means, you may create ONE template which has variants for home (welcome) page, news pages, gallery pages, WYSIWYG pages, and so on.

Note: Don't provide TOO much variants, this might irritate the user.

Every template should have the following directory structure, even if it does not provide variants by default:

    .\templates
               \<templatename>
                              index.php
                              \css
                                        \default     default variant
                              \templates
                                        \default     default variant

