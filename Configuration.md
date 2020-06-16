EVO is able to parse yml files as config. By default EVO tries to reach config.yml at working directory of the executable app. If EVO was not be able to find config.yml then it tries:

For Linux:
```bash
/home/username
/var
/etc
/
```

And for Windows:
```bash
%USERNAME%
%LOCALAPPDATA%
%HOMEPATH%
%APPDATA%
%ALLUSERSPROFILE%
```

You may pass different path or file name for config.yml by passig `-c` arg to executable app.

## Configuration structure
```yaml
# App configurations
app:
  name: "Sample App" #Application Name 
  language: en-GB    #Application Lang
  static: ./httpdocs #Static files path
  session-age: 60    #Login session age

  #0 to 4
  strong-pass-level: 0 #Password difficulty

jwt:
  secret: "a.random.public.key"  #JWT Secret
  issuer: "evo"                  #JWT Issuer
  audience: ["*"]                #JWT Audience
  age: 24h                       #JWT Expiration Period
  subject: "Evo App"             #JWT Subject

# Server configurations
server:
  host: "0.0.0.0"               #Host
  port:  "80"                   #Port
  https: false                  #Use https?
  cert:  cert.pem               #https cert
  key:   key.pem                #https key
  name:  "evo"                  #Server name exposed in header
  strict-routing: false         #Care about slashes at the end of urls?
  case-sensitive: false         #Care about uppercase/lowercase urls?
  max-upload-size: 5M           #Max Upload Size
  request-id: true              #Set uinque id for each request in header
  debug: true                   #Show debug data
  recover: false                #Recover on panics

# Database credentials
database:
  enabled: true
  type: "sqlite"
  server: ""
  database: "database.sqlite3"
  user: "admin"
  pass: "super-pedro-1980"
  cache: true
  cache-size: 1000
  debug: false
  ssl-mode: "disable"
  max-open-connections: 100
  max-idle-connections: 10
  connection-max-lifetime: 1h

#Log to file
log:
  writefile: true
  size: 5
  age: 7
  level: debug
  path: ./logs

#Tweaks
tweaks:
  ballast: true
  ballast-size: 100mb
  processors: 0
  prefork: false

#Cross Origin Resource Sharing
cors:
  enabled: true
  allowed-origins: ["*"]
  allowed-methods: ["GET","POST","HEAD","OPTION","PUT","PATCH","DELETE"]
  allowed-credentials: true
  allowed-headers: ["*"]
  max-age: 0

#Rate Limiter
ratelimit:
  enabled: false
  duration: 10
  requests: 10
```

## Custom configuration for apps
