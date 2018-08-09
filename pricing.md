# methods
## GetAsync();
#### public static async Task&lt;Pricing&gt; GetAsync();
Returns prices for all resources available on the platform. VAT and currency of the project owner are used for calculations.<br />
<br />
Both net and gross prices are included in the response.
```
lkcode.hetznercloudapi.Api.Pricing pricing = await lkcode.hetznercloudapi.Api.Pricing.GetAsync();
```

# data

#### string Currency
Currency the returned prices are expressed in, coded according to ISO 4217.
#### string VatRate
The VAT rate used for calculating prices with VAT.
#### [ImagePricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/image-pricing) Image
The cost of one 1GB Image for the full month.
#### [FloatingIpPricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/floatingip-pricing) FloatingIp
The cost of one floating IP per month.
#### [TrafficPricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/traffic-pricing) Traffic
The cost of additional traffic per GB.
#### [ServerBackupPricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/serverbackup-pricing) ServerBackup
Will increase base server costs by specific percentage.
#### List&lt;[ServerTypePricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/servertype-pricing)&gt; ServerTypes
Costs of server types per location and type.