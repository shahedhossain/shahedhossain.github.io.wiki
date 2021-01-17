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

```apache
<VirtualHost *:80>
    # The ServerName directive sets the request scheme, hostname and port that
    # the server uses to identify itself. This is used when creating
    # redirection URLs. In the context of virtual hosts, the ServerName
    # specifies what hostname must appear in the request's Host: header to
    # match this virtual host. For the default virtual host (this file) this
    # value is not decisive as it is used as a last resort host regardless.
    # However, you must set it for any further virtual host explicitly.
    ServerName pi4.dev.shahed.biz

    ServerAdmin admin@dev.shahed.biz
    DocumentRoot /var/www/html


    WSGIDaemonProcess pgadmin processes=1 threads=25 python-home=/home/pi/environments/pgadmin4
    WSGIScriptAlias /pgadmin4 "/home/pi/environments/pgadmin4/lib/python3.7/site-packages/pgadmin4/pgAdmin4.wsgi"
    <Directory "/home/pi/environments/pgadmin4/lib/python3.7/site-packages/pgadmin4/">
        WSGIProcessGroup pgadmin
        WSGIApplicationGroup %{GLOBAL}
        Require all granted
    </Directory>

    DBDMin  4
    DBDKeep 8
    DBDMax  20
    DBDExptime 300
    DBDriver mysql
    DBDParams "host=10.19.83.105,user=apache,pass=password,dbname=apache"

    Alias /docs "/var/www/docs/"
    <Directory "/var/www/docs">
        Options Indexes MultiViews FollowSymLinks
        AllowOverride All
        Require all granted
        Order Allow,Deny
        Allow from all
    </Directory>

    Alias /soft "/var/www/soft/"
    <Directory "/var/www/soft">
        AuthType Basic
        AuthName Academia
        AuthBasicProvider dbd
        Options Indexes MultiViews FollowSymLinks

        AuthDBDUserPWQuery \
            "SELECT u.password FROM m00te00x00 u WHERE u.username = %s AND u.deleted_at IS NULL and u.deleted_by IS NULL AND IFNULL(u.is_signed_in, 0) = 0 AND IFNULL(u.is_activated, 0) = 1 AND IFNULL(u.is_unlocked, 0) = 1 AND IFNULL(u.user_e$

        Require dbd-group System

        AuthzDBDQuery \
            "SELECT g.name FROM m00te00x00 u LEFT JOIN m00tj00x00 j ON u.id = j.user_id LEFT JOIN m00ts00x00 g ON j.group_id = g.id WHERE u.username = %s AND j.deleted_at IS NULL and j.deleted_by IS NULL AND g.deleted_at IS NULL and g.delete$


        # when a user fails to be authenticated or authorized,
        # invite them to login; this page should provide a link
        # to /soft/login.html
        ErrorDocument 401 "/login-info.html"

        <Files "login.html">
        AuthDBDUserPWQuery \
            "SELECT u.password FROM m00te00x00 u WHERE u.username = %s AND u.deleted_at IS NULL and u.deleted_by IS NULL AND IFNULL(u.is_signed_in, 0) = 0 AND IFNULL(u.is_activated, 0) = 1 AND IFNULL(u.is_unlocked, 0) = 1 AND IFNULL(u.user_e$

        Require dbd-login
        AuthzDBDQuery \
            "UPDATE m00te00x00 SET is_signed_in = 1 WHERE username = %s"
        AuthzDBDLoginToReferer On
        </Files>

        <Files "logout.html">
        Require dbd-logout
        AuthzDBDQuery \
            "UPDATE m00te00x00 SET is_signed_in = 0 WHERE username = %s"
        </Files>
    </Directory>


    # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
    # error, crit, alert, emerg.
    # It is also possible to configure the loglevel for particular
    # modules, e.g.
    #LogLevel info ssl:warn

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    # For most configuration files from conf-available/, which are
    # enabled or disabled at a global level, it is possible to
    # include a line for only one particular virtual host. For example the
    # following line enables the CGI configuration for this host only
    # after it has been globally disabled with "a2disconf".
    #Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```