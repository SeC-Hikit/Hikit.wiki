The properties are contained within the file `application.properties`.

As for v1.0, the following application specific properties are available for customization:

| Property name                      | Description                                                                                                 | Allowed values | E.g                        |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------- | -------------- | -------------------------- |
| service.altitude.port              | Open altitude port                                                                                          | integer        | 8080                       |
| service.altitude.host              | Open altitude host                                                                                          | string         | http://myhost              |
| db.name                            | database name                                                                                               | string         | sec                        |
| db.uri                             | database uri                                                                                                | string         | mongodb://localhost:27017  |
| instance.id                        | instance unique identifier                                                                                  | string         | cai_bologna_i_1            |
| instance.realm                     | realm identifier                                                                                            | string         | cai_bologna                |
| instance.hostname                  | self identifying ip address                                                                                 | string         | 123.456.789.012            |
| instance.report.validation.address | address at which the user client can validate a sent report                                                 | string         | http://127.0.0.1/validate/ |
| storage.path                       | local system path to create the filesystem structure to store files                                         | string         | /opt/my-path               |
| temp.storage.path                  | local system path to create the temporary files                                                             | string         | /tmp/                      |
| security.enabled                   | whether the security rules should be enabled. A keycloak instance is required to work with enabled security | boolean        | false                      |
| security.disabled.user-roles       | user mapping to run application test with disabled security. The format must be [user]/realm=[realm]        | string         | mario/realm=S&C            |
