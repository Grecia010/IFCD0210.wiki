# Inicio examen
![inicio](https://user-images.githubusercontent.com/82201214/128342560-38578be2-12b2-4fe2-a674-13c3bc896b93.PNG)

## Maquina virtual
![maquina](https://user-images.githubusercontent.com/82201214/128345016-d1a2873e-6bee-4c56-8374-016ec1842f50.PNG)

## Docker
Para crear esta imagen [Adminer] simplemente copiamos esto en la terminal de nuestra maquina virtual: **docker pull adminer**

![logs](https://user-images.githubusercontent.com/82201214/128344648-f35476f3-90dc-47fb-83fb-86c5070de8b8.PNG)

![stats](https://user-images.githubusercontent.com/82201214/128344661-3bf1342d-0c78-475a-aa5e-5770841320e0.PNG)

## Docker compose
En el terminal instalamos Docker Compose y luego creamos un archivo denominado **docker-compose.yml**

![compose](https://user-images.githubusercontent.com/82201214/128345016-d1a2873e-6bee-4c56-8374-016ec1842f50.PNG)

## Prestashop
Para instalar Prestashop en nuestra maquina virtual necesitamos seguir los siguientes pasos:

**1. docker pull prestashop/prestashop**
**2. docker run -ti --name my-docker-name -e PS_DEV_MODE=false -e PS_INSTALL_AUTO=0 -p 8888:80 -d prestashop/prestashop:1.7-7.0**

![presta](https://user-images.githubusercontent.com/82201214/128345386-298d41cb-50ad-4f1c-a52c-f82a39245620.PNG)

## Fin de examen
![fin de](https://user-images.githubusercontent.com/82201214/128345845-4386f4e6-f84f-46b7-bf36-526654b7971f.PNG)

Fin Examen