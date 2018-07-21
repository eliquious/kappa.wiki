NOTE: This is a **DRAFT** and is a work in progress.

This document outlines the *SKL* or *Simple Kappa Language*.

## USE

`USE` sets the session namespace so that the namespace does not need to be explicitly declared in more complex queries.

#### Example

```
// Root namespace
USE acme

// Sub-namespace
USE acme.example
```

## CREATE NAMESPACE

`CREATE NAMESPACE` creates a namespace... Namespaces resemble a directory structure which encapsulates `LOG`s and `VIEW`s but also sub-namespaces.

There are a few caveats for creating namespaces:

1. Only the admin account can create *root* namespaces.
  1. Root namespaces are top-level containers (ie. they don't have periods in their names).
2. The admin user can also create sub-namespaces for any existing namespace.
3. Non-admin users can create namespaces underneath a root if they have the permission 'create.namespace' for the parent namespace.
4. Permissions are transferred to sub-namespaces by default. If this behavior is undesired, the user needs to be explicitly restricted.

#### Example

```
// Must be admin user to execute this command successfully
CREATE NAMESPACE acme

// Admin not required to create sub-namespaces
CREATE NAMESPACE acme.example
```

## CREATE ROLE

```
CREATE ROLE guest FOR NAMESPACE acme;
```

## REMOVE ROLE

```
REMOVE ROLE guest FOR NAMESPACE acme;
```

## ADD PERMISSION

```
ADD PERMISSIONS log.insert, log.create, log.drop TO ROLE guest ON NAMESPACE acme;
```

## REMOVE PERMISSION

```
REMOVE PERMISSION log.drop FROM ROLE guest ON NAMESPACE acme;
```

## ADD USER

```
ADD USER max.franks TO NAMESPACE acme.example WITH ROLE guest;
```

## REMOVE USER

```
REMOVE USER marvin.martian;
```

## SET <> FOR USER <> TO <>;

```
SET PASSWORD FOR USER marvin.martian TO "not password";
```

## ADD PUBLIC KEY

```
ADD PUBLIC KEY "..." FOR USER marvin.martian;
```

## REMOVE PUBLIC KEY

```
REMOVE PUBLIC KEY "..." FOR USER marvin.martian;
```

## ADD ROLE

```
ADD ROLE guest FOR USER max.franks ON NAMESPACE acme;
```

## REMOVE ROLE

```
REMOVE ROLE guest FOR USER max.franks ON NAMESPACE acme;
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


