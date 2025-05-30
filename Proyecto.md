# Metodología
## Solución propuesta


Lorem Ipsum; cómo se va a diseñar la solución propuesta

## Entradas y salidas
Lorem Ipsum; cuáles son las entradas y las salidas

## Condiciones
Lorem Ipsum;  las condiciones de operación del experimento

# Proceso de desarrollo

Para desarrollar el código se tomó como base el código del profesor, siendo que primeramente se modificaron las funciones sobre als

Para desarrollar el proyecto se tomó como referencia el siguiente tutorial para la creación de clusters mediante MPICH:

https://help.ubuntu.com/community/MpichCluster

## Máquina virtual maestra
Para crear la máquina virtual de la computadora maestra se utilizó Ubuntu Desktop 24.04. Se le brindó un total de 6 núcleos, 10240 MB de RAM y un espacio de disco virtual de 120 Gb. Tras haber creado la máquina virtual se ejecutaron los siguientes comandos:

```
sudo apt-get update
sudo apt-get install openssh-server nfs-server build-essential mpich build-essential
```

Una vez hecho esto se estableció la configuración de las máquinas virtuales como Red Puenteada con enps03, es decir, la interfaz Ethernet. 
Como siguiente paso, se modificó el archivo de red con la siguiente configuración.

```
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

Aplicándole el siguiente contenido:
```
network:
    version:2
    ethernets:
        enp0s3:
            dhcp4: false
            addresses:
                - 192.168.133.102/24
            nameservers:
                addresses:
                  - 8.8.8.8
                  - 1.1.1.1
            routes:
                - to: 0.0.0.0/0
                  via: 192.168.133.1
```


Tras ello, dentro de la computadora se modificó el archivo /etc/hosts con el siguiente contenido:
```
127.0.0.1     localhost
192.168.133.100 ub0
192.168.133.101 ub1
192.168.133.102 ub2
192.168.133.103 ub3
```

Tras ello, es necesario crear la carpeta correspondiente que será sincronizada.
`sudo mkdir /mirror`

## Máquinas virtuales esclavas
Para crear la máquina virtual de las computadoras esclavas se utilizó Debian. Se les brindó un total de 6 núcleos, 10240 MB de RAM y un espacio de disco virtual de 50 Gb. Tras haber creado la máquina virtual se ejecutaron los siguientes comandos:

```
sudo apt-get update
sudo apt-get-install nfs-client openssh-server mpich build-essential
```

Una vez hecho esto se estableció la configuración de las máquinas virtuales como Red Puenteada con enps03, es decir, la interfaz Ethernet. 
Como siguiente paso, se modificó el archivo de red con la siguiente configuración.
```
sudo nano /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

Aplicándole el siguiente contenido:

```
network:
    version:2
    ethernets:
        enp0s3:
            dhcp4: false
            addresses:
                - 192.168.133.102/24
            nameservers:
                addresses:
                  - 8.8.8.8
                  - 1.1.1.1
            routes:
                - to: 0.0.0.0/0
                  via: 192.168.133.1
```

Tras ello, dentro de la computadora se modificó el archivo /etc/hosts con el siguiente contenido:
```
127.0.0.1     localhost
192.168.133.100 ub0
192.168.133.101 ub1
192.168.133.102 ub2
192.168.133.103 ub3
```

Tras ello, es necesario crear la carpeta correspondiente que será sincronizada.
`sudo mkdir /mirror`


# Resultados

Lorem Ipsum; comparación de los resultados esperados con los que se obtienen

## Definición de errores

Lorem Ipsum. definición de errores en la medición y su calibración, condiciones del experimento) y conclusiones (qué elementos considera importantes para la obtención de los resultados de la práctica, que se puede hacer para modificar la respuesta de acuerdo a los datos del experimento)
