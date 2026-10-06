# lane-procs

Aplicación para [LaneTK](https://github.com/Ansmoun/lanetk). Forma parte del
ecosistema del entorno [Lane](https://github.com/Ansmoun/lane) pero es
autónoma: puede instalarse sin el entorno completo, siempre que LaneTK
esté presente.

## Requisitos

- LuaJIT
- LaneTK en `/opt/lanetk` o clonado en `~/proyectos/lanetk`
- Servidor X en ejecución

## Instalación

```sh
git clone https://github.com/Ansmoun/lane-procs.git
cd lane-procs
sudo tools/install.sh
```

## Uso

```sh
/opt/lane-procs/run app.lua
```

## Licencia

GPL-3.0. Ver [LICENSE](LICENSE).
