# National Debt API - Ruby Gem

National Debt provides the US national debt (Debt to the Penny), updated daily from the Treasury. It returns the total public debt, debt held by the public, intragovernmental holdings, per-capita debt calculations, the previous record's total, and on paid plans how much the debt grew over a day, 30 days and a year.

## Installation

Add this line to your application's Gemfile:

```ruby
gem 'apiverve_nationaldebt'
```

And then execute:

```bash
$ bundle install
```

Or install it yourself as:

```bash
$ gem install apiverve_nationaldebt
```

## Getting Started

Get your API key at [APIVerve](https://apiverve.com)

### Basic Usage

```ruby
require 'apiverve_nationaldebt'

# Initialize the client
client = APIVerve::Nationaldebt::Client.new(api_key: "YOUR_API_KEY")

# Make a request
response = client.execute({
  date: "2023-06-15",
  changes: true
})

# Print the response
puts response
```


### Error Handling

```ruby
begin
  response = client.execute({ date: "2023-06-15", changes: true })
  puts response["data"]
rescue APIVerve::Nationaldebt::ValidationError => e
  puts "Validation error: #{e.errors.join(', ')}"
rescue APIVerve::Nationaldebt::APIError => e
  puts "API error: #{e.message}"
  puts "Status code: #{e.status_code}"
end
```

### Debug Mode

```ruby
# Enable debug logging
client = APIVerve::Nationaldebt::Client.new(
  api_key: "YOUR_API_KEY",
  debug: true
)
```

## Example Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "date": "2026-12-07",
    "recordDate": "2026-12-07",
    "totalDebt": 40826839250853.76,
    "totalDebtFormatted": "$40.83 trillion",
    "publicDebt": 33054156790911.22,
    "publicDebtFormatted": "$33.05 trillion",
    "intragovernmentalDebt": 7772682459942.54,
    "intragovernmentalDebtFormatted": "$7.77 trillion",
    "perCapita": 119452,
    "perCapitaFormatted": "$119,452",
    "population": 341784857,
    "populationYear": 2025,
    "publicDebtRatio": 80.96,
    "perHousehold": 298629.67,
    "perHouseholdFormatted": "$298,630",
    "previousDebt": 40807695225550.5,
    "previousDate": "2026-12-04",
    "change1d": 19144025303.26,
    "change30d": 274088231761.15,
    "change1y": 2436306417242.05,
    "changePercent1y": 6.3461,
    "averageDailyChange30d": 8841555863.26
  }
}
```

## Documentation

For more information, visit the [API Documentation](https://docs.apiverve.com/ref/nationaldebt?utm_source=rubygems&utm_medium=referral&utm_content=readme).

## Support

- Website: [https://apiverve.com/marketplace/nationaldebt?utm_source=ruby&utm_medium=referral&utm_content=readme](https://apiverve.com/marketplace/nationaldebt?utm_source=ruby&utm_medium=referral&utm_content=readme)
- Email: hello@apiverve.com

## License

This gem is available under the [MIT License](LICENSE).
