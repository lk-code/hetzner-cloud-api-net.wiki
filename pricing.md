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
#### [FloatingIpPricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/floatingip-pricing) FloatingIp
#### [TrafficPricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/traffic-pricing) Traffic
#### [ServerBackupPricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/serverbackup-pricing) ServerBackup
#### List&lt;[ServerTypePricing](https://github.com/lk-code/hetzner-cloud-api-net/wiki/servertype-pricing)&gt; ServerTypes