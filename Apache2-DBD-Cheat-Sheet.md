Welcome to the shahedhossain.github.io wiki!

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
    code VARCHAR(4) NOT NULL,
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
    code VARCHAR(4) NOT NULL,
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
    code VARCHAR(6) NOT NULL,
    user_code VARCHAR(4) NOT NULL,
    group_code VARCHAR(4) NOT NULL
) ENGINE = InnoDB COMMENT = 'Apache User Group';
```
