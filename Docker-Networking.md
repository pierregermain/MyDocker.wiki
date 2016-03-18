http://www.slashroot.in/docker-network-configuration-tutorial

Imáginate que tienes un contenedor en la IP 172.17.0.6 donde estás dando servicio en el puerto 8080. Si quires que otros contenedores puedan usar dicho puerto ejecuta el siguiente comando:

```
iptables -t nat -A  DOCKER -p tcp --dport 8080 -j DNAT --to-destination 172.17.0.6:8080
```

Se supone que no hace falta hacer eso si estamos en la misma máquina local, porque es transparente para los contenedores hablar entre si.