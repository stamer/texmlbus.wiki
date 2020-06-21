### Issues

- __When I queue files, my browser window is not updated.__
  
  Please use a browser that is capable to use SSE. Windows IE is not among these browsers.

- __I cannot access the pages from other machines than the docker host.__

  The system is supposed to be accessed only from localhost. Please do not change the default configuration and expose the system publicly without further access control, as others will then be able to upload files to your machine.

### Typical issues using docker ###

#### docker-composer fails to build

- `docker-compose up` fails with something like 
    ```
    Step 8/15 : ADD bin/            /opt/latexml/bin
    ERROR: Service 'latexml' failed to build: ADD failed: stat /var/lib/docker/tmp/docker-builder406273412/bin: 
    no such file or directory
    ```
    You have not used the `--recursive` option, when you cloned the repository. Please run
    `git submodule update --init --recursive` and start `docker-compose up` again. 
    

#### Windows
- On Windows try to use wsl2. It is faster and provides all the memory of the host machine. 
  If you use wsl2 and receive an error message like this 
  ```
  docker.credentials.errors.InitializationError: docker-credential-desktop.exe not installed or 
  not available in PATH [399] Failed to execute script docker-compose
  ```
  when using `docker-compose up`, do
  ```bash
    echo 'export PATH=$PATH:"/mnt/c/Program Files/Docker/Docker/resources/bin"' >> $HOME/.bashrc 
  ```
  inside the wsl console. Exit wsl and enter the wsl console again.

- __Avoid share drive questions__
  
  `Docker → Settings → Resources → File Sharing`
  
  Add the folder `texmlbus`.
  
- __Unable to share drive__
  On windows you will be asked to share a drive. Please click ”Share it”. Also the windows firewall might ask you to allow a     connection.

  If you still receive error messages like unable to share drive, then a problem might be, that SMB is not enabled on your  machine.
  To enable SMB2 on Windows 10, you need to press the Windows Key + S and start typing and click on Turn Windows features on or off. You can also search the same phrase in Start, Settings. Scroll down to SMB 1.0/CIFS File Sharing Support and check that top box.
- __Need more memory__
  
  If you are not using wsl2 enabled Docker on Windows, you need to assign memory via 

  `Docker → Settings → Resources` 

  Increase Memory on the right side. It is worth it. If possible switch to wsl2 on Windows.

  

Further documentation can be found via the menu once the project is started. 
