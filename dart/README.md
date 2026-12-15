# National Debt API - Dart/Flutter Client

National Debt provides the US national debt (Debt to the Penny), updated daily from the Treasury. It returns the total public debt, debt held by the public, intragovernmental holdings, per-capita debt calculations, the previous record's total, and on paid plans how much the debt grew over a day, 30 days and a year.

[![pub package](https://img.shields.io/pub/v/apiverve_nationaldebt.svg)](https://pub.dev/packages/apiverve_nationaldebt)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [National Debt API](https://apiverve.com/marketplace/nationaldebt?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_nationaldebt: ^1.2.8
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_nationaldebt/apiverve_nationaldebt.dart';

void main() async {
  final client = NationaldebtClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'date': '2023-06-15',
      'changes': true
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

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

## API Reference

- **API Home:** [National Debt API](https://apiverve.com/marketplace/nationaldebt?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/nationaldebt](https://docs.apiverve.com/ref/nationaldebt?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
