Welcome to the ansible-freeton wiki!

### validator or full node for TON network

* -v|--verbosity<arg>     set verbosity level
* -h|--help       prints_help
* -C|--global-config<arg> file to read global config
* -c|--local-config<arg>  file to read local config
* -I|--ip<arg>    ip:port of instance
* -D|--db<arg>    root for dbs
* -f|--fift-dir<arg>      directory with fift scripts
* -d|--daemonize  set SIGHUP
* -l|--logname<arg>       log to file
* -s|--state-ttl<arg>     state will be gc'd after this time (in seconds) default=3600
* -b|--block-ttl<arg>     blocks will be gc'd after this time (in seconds) default=7*86400
* -A|--archive-ttl<arg>   archived blocks will be deleted after this time (in seconds) default=365*86400
* -K|--key-proof-ttl<arg> key blocks will be deleted after this time (in seconds) default=365*86400*10
* -S|--sync-before<arg>   in initial sync download all blocks for last given seconds default=3600
* -T|--truncate-db<arg>   truncate db (with specified seqno as new top masterchain block seqno)
* -U|--unsafe-catchain-restore<arg>       use SLOW and DANGEROUS catchain recover method
* -t|--threads<arg>       number of threads (default=7)
* -u|--user<arg>  change user

example: 
`/srv/net.ton.dev.git/ton/build/validator-engine/validator-engine  -t "8" -C /var/ton-work/etc/ton-global.config.json --db /var/ton-work/db -l /var/log/ton/node.log -A 172800 -d`
