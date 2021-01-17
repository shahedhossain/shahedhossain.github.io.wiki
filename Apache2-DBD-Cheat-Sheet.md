### MySQL or MariaDB

```sql
-- Apache User
CREATE TABLE apache_user(
    created_at DATETIME,
    created_by VARCHAR(4),
    updated_at DATETIME,
    updated_by VARCHAR(4),
    deleted_at DATETIME,
    deleted_by VARCHAR(4),
    version_no INT NOT NULL,
    id VARCHAR(4) NOT NULL,
    username VARCHAR(32) NOT NULL,
    password VARCHAR(64) NOT NULL,
    is_unlocked INT(1) NOT NULL,
    is_signed_in INT(1),
    is_activated INT(1) NOT NULL,
    user_expired_at DATETIME,
    pass_expired_at DATETIME
) ENGINE = InnoDB COMMENT = 'Apache User';
```

```sql
-- Apache User Group
CREATE TABLE apache_group(
    created_at DATETIME,
    created_by VARCHAR(4),
    updated_at DATETIME,
    updated_by VARCHAR(4),
    deleted_at DATETIME,
    deleted_by VARCHAR(4),
    version_no INT NOT NULL,
    id VARCHAR(4) NOT NULL,
    name VARCHAR(64) NOT NULL,
    is_activated INT(1) NOT NULL,
    expired_at DATETIME
) ENGINE = InnoDB COMMENT = 'Apache Group';
```

```sql
-- Apache User Group Relation
CREATE TABLE apache_user_group(
    created_at DATETIME,
    created_by VARCHAR(4),
    updated_at DATETIME,
    updated_by VARCHAR(4),
    deleted_at DATETIME,
    deleted_by VARCHAR(4),
    version_no INT NOT NULL,
    id VARCHAR(6) NOT NULL,
    user_id VARCHAR(4) NOT NULL,
    group_id VARCHAR(4) NOT NULL
) ENGINE = InnoDB COMMENT = 'Apache User Group';
```

```sql
-- apache user password by username
SELECT
    u.password
FROM
    m00te00x00 u
WHERE
    u.username = 'system' AND 
    u.deleted_at IS NULL  AND
    u.deleted_by IS NULL  AND
    IFNULL(u.is_signed_in, 0) = 0 AND
    IFNULL(u.is_activated, 0) = 1 AND
    IFNULL(u.is_unlocked , 0) = 1 AND
    IFNULL(u.user_expired_at, SYSDATE() + INTERVAL 1 DAY) > SYSDATE() AND
    IFNULL(u.pass_expired_at, SYSDATE() + INTERVAL 1 DAY) > SYSDATE()
```

```sql
-- apache user role by username
SELECT
    g.name
FROM
    m00te00x00 u
LEFT JOIN m00tj00x00 j ON u.id       = j.user_id
LEFT JOIN m00ts00x00 g ON j.group_id = g.id
WHERE
    u.username = 'system' AND
    j.deleted_at IS NULL  AND
    j.deleted_by IS NULL  AND
    g.deleted_at IS NULL  AND
    g.deleted_by IS NULL  AND
    IFNULL(g.is_activated, 0) = 1 AND 
    IFNULL( g.expired_at, SYSDATE() + INTERVAL 1 DAY) > SYSDATE()
```