

## CREATE VIEW

```
CREATE CountMinSketch VIEW channel.trends 
    FROM LOG news.subsilent:posts p
        WHERE p.url STARTSWITH "twitter"
    WITH OPTIONS {
        replication_factor: 3
        size: 30
};
```

## USE

```
USE synapse.lighting;
```

## CREATE ROLE

```
CREATE ROLE guest FOR NAMESPACE synapse.*;
```

## REMOVE ROLE

```
REMOVE ROLE guest FOR NAMESPACE synapse.*;
```

## ADD PERMISSION

```
ADD PERMISSIONS log.insert, log.create, log.drop TO ROLE guest ON NAMESPACE synapse.*;
```

## REMOVE PERMISSION

```
REMOVE PERMISSION log.drop FROM ROLE guest ON NAMESPACE synapse.*;
```

## ADD USER

```
ADD USER max.franks TO NAMESPACE synapse.lighting WITH ROLE guest;
```

## REMOVE USER

```
REMOVE USER max.franks;
```

## SET <> FOR USER <> TO <>;

```
SET PASSWORD FOR USER max.franks TO "synapse";
```

## ADD PUBLIC KEY

```
ADD PUBLIC KEY "..." FOR USER max.franks;
```

## REMOVE PUBLIC KEY

```
REMOVE PUBLIC KEY "..." FOR USER max.franks;
```

## ADD ROLE

```
ADD ROLE guest FOR USER max.franks ON NAMESPACE synapse.*;
```

## REMOVE ROLE

```
REMOVE ROLE guest FOR USER max.franks ON NAMESPACE synapse.*;
```

## ADD API SECRET

```
ADD API SECRET <hex> FOR ROLE news;
```

## REMOVE API SECRET

```
REMOVE API SECRET <hex> FOR ROLE news;
```

### Permission List

```
logs.insert
logs.select
logs.create
logs.drop
logs.show

users.add
users.remove
users.update
users.grant
users.assign
users.show

roles.create
roles.delete
roles.update
roles.show

views.create
views.drop
views.select
views.update
views.show

namespaces.create
namespaces.show
namespaces.drop
namespaces.use
```

## GENERATE TOKEN

```
GENERATE TOKEN FOR ROLE news USING SALT '...';
```

### Request Header

```
Authentication: K <salt>:<role>:<secret>;
```

## SUBSCRIBE

```
SUBSCRIBE TO subsilent.news:channels.trending
    WHERE channel = 'Volcanoes' LIMIT 30;

SUBSCRIBE TO {...}
    FROM subsilent.news:channels.trending
    WHERE channel = 'Volcanoes';
```

## UNSUBSCRIBE

```
UNSUBSCRIBE TO LOG subsilent.news:channels.trending;
```


