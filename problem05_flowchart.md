flowchart TD
  A([Start]) --> B[/Input item 1 price/]
  B --> C[/Input item 1 quantity/]
  C --> D[/Input item 2 price/]
  D --> E[/Input item 2 quantity/]
  E --> F[/Input item 3 price/]
  F --> G[/Input item 3 quantity/]
  G --> H[Compute total bill = (price1 × qty1) + (price2 × qty2) + (price3 × qty3)]
  H --> I[/Display total bill/]
  I --> J([End])
