POST: **/api/bus/amperage**   

Request:   

`{   
  Voltage: 220,   
  PowerCoef: 0.6,   
  Power: 0.38,   
  Elements: [   
    {   
      UsingCoefficient: 0.6,
      Count: 1,
      Cos: 0.8,
      ActivePower: 180
    }
  ]
`