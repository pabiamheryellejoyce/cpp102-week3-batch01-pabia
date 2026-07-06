flowchart TD
  A([Start]) --> B[/Input hourly rate/]
  B --> C[/Input regular hours worked/]
  C --> D[/Input overtime hours worked/]
  D --> E[Compute gross pay = (hourly rate × regular hours worked) + (hourly rate × 1.5 × overtime hours worked)]
  E --> F[/Display gross pay/]
  F --> G([End])
