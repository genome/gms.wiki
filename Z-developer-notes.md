## How do I create a metadata export.
To create a new export of the metadata from inside TGI:

```
cd /gscuser/mgriffit/
genome model export metadata id=18177dd5eca44514a47f367d9804e17a --output-path=/gscuser/mgriffit/18177dd5eca44514a47f367d9804e17a-2014.1.3.dat
mv /gscuser/mgriffit/18177dd5eca44514a47f367d9804e17a-2014.1.3.dat $STAGING_DIR/gms/testdata/GMS1/export/
```

## How do I run the make target `db-drop`
This can be useful when testing different schema dumps.
```
cd gms/
sudo /etc/init.d/postgresql restart
make db-drop
make db-rebuild
```