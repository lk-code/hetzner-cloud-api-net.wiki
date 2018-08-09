## GetAsync();
Server.GetAsync() is static method and returns all server.
```
List<lkcode.hetznercloudapi.Api.Server> serverList = await lkcode.hetznercloudapi.Api.Server.GetAsync();
```

## GetAsync(long id);
Server.GetAsync(long id) is static method and returns one server by the given id.
```
long serverId = 9583;
List<lkcode.hetznercloudapi.Api.Server> serverList = await lkcode.hetznercloudapi.Api.Server.GetAsync(serverId);
```

## GetAsync(string name);
Server.GetAsync(string name) is static method and returns all server filtered by the given filter-value.
```
string nameToFilter = "server-name";
List<lkcode.hetznercloudapi.Api.Server> serverList = await lkcode.hetznercloudapi.Api.Server.GetAsync(nameToFilter);
```