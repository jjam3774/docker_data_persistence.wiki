# **Welcome to the docker_data_persistence wiki!**

**volumes**
Mount paths as volumes, optionally specifying a path on the host machine (HOST:CONTAINER), or an access mode

    HOST:CONTAINER:ro

    volumes:
     - /var/lib/mysql
     - ./cache:/tmp/cache
     - ~/configs:/etc/configs/:ro
You can mount a relative path on the host, which will expand relative to the directory of the Compose configuration file being used. Relative paths should always begin with . or ...
