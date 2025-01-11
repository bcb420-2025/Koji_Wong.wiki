# Docker setup

Dockerfile, docker commands, and Rstudio file located in https://github.com/bcb420-2025/Koji_Wong/tree/main/docker_setup

- installed docker for M chip macbook


- Pulled docker image using command
`docker pull risserlin/bcb420-base-image:winter2025-arm64`

- Ran the container
```
$ docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025-arm64    

[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] 01_set_env: executing... 
skipping /var/run/s6/container_environment/HOME
skipping /var/run/s6/container_environment/PASSWORD
skipping /var/run/s6/container_environment/RSTUDIO_VERSION
[cont-init.d] 01_set_env: exited 0.
[cont-init.d] 02_userconf: executing... 
[cont-init.d] 02_userconf: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
```

# locally hosted RStudio
- go to `localhost:8787` in browser, sign in with username `rstudio` and password `changeit`, which can be changed as parameter in docker run command
<img width="1469" alt="image" src="https://github.com/user-attachments/assets/aa23d00b-92f1-40be-b0ad-ba1a278438f0" />

- create the 5 by 10 matrix with given column names and row names, displayed below
<img width="777" alt="image" src="https://github.com/user-attachments/assets/4e7e728b-27d8-4b09-a255-536731363a73" />

- to calculate fold change, divide mutant value by control value
```
> fold_change <- rowMeans(mat[, 1:5]) / rowMeans(mat[, 6:10])
> fold_change
    gene1     gene2     gene3     gene4 
1.2714932 1.0727273 1.2680851 0.8194946 
    gene5 
1.0857143 
```
