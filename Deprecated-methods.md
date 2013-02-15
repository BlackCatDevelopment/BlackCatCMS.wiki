* register_frontend_modfiles()  
    Use [get_page_headers()](https://github.com/webbird/LEPTON_2_BlackCat/wiki/get_page_headers) without any params to replace all calls with only one
* register_frontend_modfiles_body()  
    Use [get_page_footers()](https://github.com/webbird/LEPTON_2_BlackCat/wiki/get_page_footers) without any params to replace all calls with only one
* file_list()  
    Only used by captcha, so moved there
* get_home_folders()  
    Never used (it was used only by admins/media/index.php, but this was completely rewritten)
* remove_path()  
    Never used
* media_dirs_ro()  
    Not used anymore (rewritten media management)
* media_dirs_rw()  
    Not used anymore (was used by admins/media/index.php)