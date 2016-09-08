Welcome to the Redis wiki!
Install Redis Sever:

  1.Download redis sever from this link http://download-server/2015/Feb/20150216135715-redis-2.8.19.tar.gz
  2.Unzip it. Goto redis-2.8.19 and type make.
  3.Run server using this command src/redis-server.
  4.Access client by using src/redis-cli command.And can view the list of segments by using keys * command. 

Master Slave Architecture.

Follow below mentioned steps.

    Extract redis servers in machines.
    Copy iplist.txt , setEnv.sh startredis.sh, redisshutdown.sh redis.conf sentinel.conf to redis-home directory.
    Mention the path of the redis-home directory in setEnv.sh.
    Mention all server ip's in iplist.txt with master ip as first ip.
    Mention Username, password of system and Redis Home directory in setEnv.sh

Configure following in redis.conf.

     slaveof <master-ip> <master-port>  (only in slave servers)
     bind <system-ip>

PS : redis.conf is set with both the persistence available and also logfile,dir params are set with values, team need to change the values before use. 

Use startredis.sh to start the master(current system) and all the slave servers specified in the iplist.txt
Redis FailOver

Redis Sentinel

Redis Sentinel is a system designed to perform tasks to execute automatic failover and monitoring if there is a fail over on Redis master instance.
A stable release of Redis Sentinel is shipped with Redis 2.8 and 3.0.

Running Sentinel

src/redis-sentinel /path/to/sentinel.conf

OR

src/redis-server /path/to/sentinel.conf --sentinel

Both ways work the same.

Configure following params in sentinel.conf

    sentinel monitor <master-name> <ip> <redis-port> <quorum>
    sentinel notification-script <master-name> /path/to/redisfailover.sh

PS: sentinel.conf is set with params logfile team needs to change the values before use.

Sentinel notification script take care of restarting the failed servers.