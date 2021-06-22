To build the documentation locally, it is best to do it inside a container. However, there are several steps to ensure it viewable outside the container (i.e., the HTML).

  1. Make sure `docker` is installed properly along with `docker-compose` (on some platforms `docker-compose` needs to be installed separately)
  1. Clone `vt`, then `cd vt`.
  1. Configure the build through variables: `export VT_DOCS=1; export COMPILER_TYPE=gnu; export COMPILER=gcc-8`
  1. Set the cache directory so that generated docs are available on host machine: `export CACHE=/tmp/docs`
  1. `docker-compose pull ubuntu-docs-interactive`
  1. `docker-compose run ubuntu-docs-interactive`
  1. Once the container builds and it is running:
      1. `/vt/ci/build_cpp.sh /vt /build`
      1. After cmake configures, hit `control-c`
      1. `git clone https://github.com/mosra/m.css; pushd m.css; git checkout 6eefd92c2aa3e0a257503d31b1a469867dfff8b6; popd`
      1. `cd /build/vt`
      1. `/m.css/documentation/doxygen.py Doxyfile-mcss`
      1. Wait until all the documentation is generated
  1. Back on host: `open /tmp/docs/amd64-ubuntu-18.04-gcc-8-cache/vt/docs/html/index.html`