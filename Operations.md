Placeholder file for operations information - to be turned into the Operations Guide.

Finding an object in the file system:  
1. Check your /opt/$HYDRA_NAME/config/application.rb - the config.storage_manager settings determines where/how hydraDAM is saving your files. If it is set to 'NullStorageManager', you are using the local filesystem.  
1. View the object in a web browser using hydraDAM - the last section of the show page URL is the object's PID.  
1. The object will be stored in /opt/storage/##/##/##/#/filename.ext where the #s are the numbers and letters of the object's PID.  