# minio migration guide

minio did some anti community things (removing features, stopping publishing images, etc)

the community made a fork https://silo.pgsty.com/ (see also https://github.com/CampusPulse/access-directory/issues/32)


this is mostly (tired human) vibes


## Copy your S3 docker volume from minio
this preserves your image data, a backup and restore does almost the same thing (you may keep some creature comfort settings)

Access tokens will likely be reset

```bash
docker volume export accessdirectory_minio-data > miniodata.tar
docker volume create accessdirectory_silo-data
docker volume import accessdirectory_silo-data ./miniodata.tar
rm miniodata.tar
```



## you should migrate your `mc` cli to `mcli` from the silo page

there are dotfiles (on linux at least) at `~/.mc` that you should move to `~/.mcli`

