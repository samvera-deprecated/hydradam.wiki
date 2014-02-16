In addition to the common operations outlined below, this documentation includes pages on finding the [[logs|Finding-the-logs]], administering [[solr|Administering-Solr]], administering [[fedora|Administering-Fedora]], and administering [[resque-pool|Administering-resque-pool]].

1. [[Page Template|Operations Guide:-Page-Template]]  
1. [[Restarting the System|Operations Guide:-Restarting-the-System]]  
1. [[Deploying New Code|Operations Guide:-Deploying-New-Code]]  


# Finding an object in the file system:
1. Check your /opt/$HYDRA_NAME/config/application.rb - the config.storage_manager settings determines where/how hydraDAM is saving your files. If it is set to 'NullStorageManager', you are using the local filesystem.
1. View the object in a web browser using hydraDAM - the last section of the show page URL is the object's PID.
1. The object will be stored in /opt/storage/##/##/##/#/filename.ext where the #s are the numbers and letters of the object's PID.  

# Deleting an object from fedora and solr:
1. View the object in a web browser using hydraDAM - the last section of the show page URL is the object's PID.
1. Open a shell session (ssh or directly on the server)
1. Open a rails console: `rails console production` you will see your ruby version and environment loaded, then you will get a rails prompt:  
`Loading production environment (Rails 4.0.2)
2.0.0-p353 :001 >`
1. Search for the object and assign it a variable - the default file type is GenericFile and the default namespace is sufia - if the PID is p5547s23c and you used the default setup, search with:  
`f = GenericFile.find("sufia:p5547s23c")`
1. Delete the file from fedora and solr: `f.destroy`
1. Close the rails console and return to your shell prompt: `exit`
