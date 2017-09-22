# content of the MySQL database

The MySQL database contains CHASM, and Ensembl.

# running the mysql database

## on Hal
We use a docker image, and it runs on one particular node: cpu-6-2 (this can be changed in `config.inc`).

```bash
qsub -I -l walltime=999:99:99 -l nodes=1:docker -l host=cpu-6-2
docker run -d -v /cbio/ski/reis-filho/home/limr/share/usr/ensembl-hs-core-85-37-db/:/var/lib/mysql -p 9992:3306 limr/ensembl-hs-core-85-37-db
docker run -d -v /cbio/ski/reis-filho/home/limr/share/usr/chasm3-db:/var/lib/mysql -p 9991:3306 limr/chasm-db
```

As you can see, the server may go down occasionally as the wall time on the job is only 999:99:99 (the maximum).

## on Lilac

mysqld runs on the head node (since we can't access ika from the compute nodes; maybe this can be changed).

```bash
mysqld --defaults-file=~limr/share/usr/mysql/lilac.cnf
```

## on saba cluster

mysqld is run from `ika`

```bash
mysqld --defaults-file=~limr/share/usr/mysql/ika.cnf
```

