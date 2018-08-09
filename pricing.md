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