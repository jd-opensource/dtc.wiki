# AGENT
```
<? xml version="1.0" encoding="utf-8" ?>
<ALL>
  <VERSION value="2"/>
  <AGENT_CONFIG AgentId="1"/>
  <BUSINESS_MODULE>
    <MODULE Mid="1000" Name="ss_log.enrs" AccessToken="000013192869b7fcc3f362a97f72c0908a92cb6d" ListenOn="0.0.0.0:12001" Backlog="500" Client_Connections="900"
        Preconnect="true" Server_Connections="1" Hash="chash" Timeout="3000" ReplicaEnable="true" ModuleIDC="LF" MainReport="false" InstanceReport="false" AutoRemoveReplica="true" TopPercentileEnable="false" TopPercentileDomain="127.0.0.1" TopPercentilePort="20020">
      <CACHESHARDING  Sid="293" ShardingReplicaEnable="true" ShardingName="test">
        <INSTANCE idc="LF" Role="master" Enable="true" Addr="127.0.0.1:20015:1"/>
      </CACHESHARDING>
    </MODULE>
    <MODULE Mid="999" Name="shardingsphere" AccessToken="000013192869b7fcc3f362a97f72c0908a92cb6d" ListenOn="0.0.0.0:12999" Backlog="500" Client_Connections="900"
        Preconnect="true" Server_Connections="1" Hash="chash" Timeout="3000" ReplicaEnable="true" ModuleIDC="LF" MainReport="false" InstanceReport="false" AutoRemoveReplica="true" TopPercentileEnable="false" TopPercentileDomain="127.0.0.1" TopPercentilePort="20020">
      <CACHESHARDING  Sid="999" ShardingReplicaEnable="true" ShardingName="complex">
        <INSTANCE idc="LF" Role="master" Enable="true" Addr="127.0.0.1:3307:1"/>
      </CACHESHARDING>
    </MODULE>
  </BUSINESS_MODULE>
<VERSION value="2" />
    <LOG_MODULE LogSwitch="0" RemoteLogSwitch="1" RemoteLogIP="127.0.0.1" RemoteLogPort="9997" />
</ALL>
```
# DTC
## SINGLE DB & SINGLE TABLE
For One Db Server with 1 databases, and 1 table in this database.
```
  table: &table opensource
  hot:
    logic:
      {db: ss_log, table: *table, connection: *connection}
    real:
      - {addr: '11.50.77.97:3306', user: root, pwd: root, db: test}
```
## SINGLE DB & SHARDING TABLE
For One Db Server with 1 databases, 4 tables in this database.
```
  hot:
    logic:
      {db: ss_log, table: *table, connection: *connection}
    real:
      - {addr: '11.50.77.97:3306', user: root, pwd: root, db: test}
    sharding:
      key: *key
      table: {prefix: [*table, _], start: 0, last: 4}
```
## SHARDING DB & SHARDING TABLE
For One Db Server with 2 databases, 4 tables per database.
```
  hot:
    logic:
      {db: ss_log, table: *table, connection: *connection}
    real:
      - {addr: '11.50.77.97:3306', user: root, pwd: root, db: {prefix: [test, _], start: 0, last: 1}}
    sharding:
      key: *key
      table: {prefix: [*table, _], start: 0, last: 4}
```
For 2 Db Servers, 2 databases per Db server, 4 tables per database.
```
  hot:
    logic:
      {db: ss_log, table: *table, connection: *connection}
    real:
      - {addr: '11.50.77.97:3306', user: root, pwd: root, db: {prefix: [test, _], start: 0, last: 1}}
      - {addr: '11.50.77.97:3306', user: root, pwd: root, db: {prefix: [test, _], start: 2, last: 3}}
    sharding:
      key: *key
      table: {prefix: [*table, _], start: 0, last: 4}
```