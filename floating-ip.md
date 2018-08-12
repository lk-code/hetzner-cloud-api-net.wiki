# informations
the server-object contains FloatingIp-Objects in the Network part. this objects contains only the FloatingIp-id (from the server response). to load the rest of the data, access a property like floatingIp.Description. the FloatingIp will load the complete data of the FloatingIp in the background.

if you load a single FloatingIp via a id, the GetAsync()-Method returns the complete data.

# methods
## GetAsync(long id);
#### public static async Task&lt;FloatingIp&gt; GetAsync(long id);
Returns a floating-id by the given id.
```
long floatingIpId= 15975;
lkcode.hetznercloudapi.Api.FloatingIp floatingIp = await lkcode.hetznercloudapi.Api.FloatingIp.GetAsync(floatingIpId);
```

## DeleteAsync();
#### public async Task DeleteAsync();
Deletes the current floating-ip.
```
long floatingIpId= 15975;
lkcode.hetznercloudapi.Api.FloatingIp floatingIp = await lkcode.hetznercloudapi.Api.FloatingIp.GetAsync(floatingIpId);

await floatingIp.DeleteAsync();
```

# data

#### bool IsInitialized
If false, this floating-ip is not loaded (only the object from the server). access a field like floatingIp.Description and the object will load the data in the background.
#### int Id
ID of the Floating IP.
#### string Description
Description of the Floating IP.
#### string Ip
IP address of the Floating IP.
#### string Type
Type of the Floating IP.
#### long? ServerId
Id of the Server the Floating IP is assigned to, null if it is not assigned at all.
#### bool Blocked
Whether the IP is blocked.
#### [FloatingIpProtection](https://github.com/lk-code/hetzner-cloud-api-net/wiki/floating-ip-protection) Protection
Protection configuration for the Floating IP.
#### [FloatingIpHomeLocation](https://github.com/lk-code/hetzner-cloud-api-net/wiki/floating-ip-home-location) HomeLocation
Location the Floating IP was created in. Routing is optimized for this location.
#### [FloatingIpDnsPointer](https://github.com/lk-code/hetzner-cloud-api-net/wiki/floating-ip-dns-pointer) DnsPointer