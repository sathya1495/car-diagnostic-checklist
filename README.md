# Check Engine Light Diagnostic Checklist

A systematic, mechanic-approved approach to diagnosing check engine lights and OBD-II trouble codes.

## Step 1: Read the Code

You need an OBD-II scanner ($20-$50 for Bluetooth, free apps: Torque, Car Scanner).

1. Plug scanner into OBD-II port (under dash, driver's side)
2. Turn ignition to ON (don't start engine)
3. Read codes — write down ALL codes, not just the first one
4. Note freeze frame data (RPM, speed, coolant temp when code set)

## Step 2: Research the Code

| Code Prefix | System | Example |
|-------------|--------|---------|
| P0xxx | Powertrain (engine/transmission) | P0171 = System Too Lean |
| P1xxx | Manufacturer-specific powertrain | Varies by make |
| B0xxx | Body (airbags, A/C, windows) | B0100 = Airbag circuit |
| C0xxx | Chassis (ABS, traction control) | C0035 = ABS sensor |
| U0xxx | Network (CAN bus communication) | U0100 = Lost comm with ECM |

**Free diagnostic guides with flowcharts:** [FixCarCodes.com](https://fixcarcodes.com)

## Step 3: Systematic Diagnosis

### For Powertrain Codes (P0xxx)

```
Is it a misfire code (P0300-P0312)?
├── Yes → Check spark plugs, coils, injectors (swap test)
└── No
    Is it a fuel system code (P0171-P0175)?
    ├── Yes → Check for vacuum leaks, MAF sensor, fuel pressure
    └── No
        Is it an O2 sensor code (P0130-P0167)?
        ├── Yes → Check O2 sensor wiring, exhaust leaks
        └── No
            Is it an EVAP code (P0440-P0457)?
            ├── Yes → Check gas cap first, then purge valve, vent valve
            └── No → Look up specific code at fixcarcodes.com
```

## Step 4: Verify the Fix

1. Clear the code with your scanner
2. Drive 50-100 miles (complete drive cycle)
3. Re-scan — if code returns, dig deeper
4. If code stays clear, you fixed it ✅

## Common Mistakes

❌ Clearing the code and hoping it goes away (it won't)
❌ Replacing parts without diagnosis (expensive guessing)
❌ Ignoring "minor" codes (P0420 left alone = dead catalytic converter = $2,000)
❌ Not checking for TSBs (manufacturer may have a known fix)

## Resources

- [FixCarCodes.com](https://fixcarcodes.com) — Visual diagnostic flowcharts for every DTC
- [FixCodePro.com](https://fixcodepro.com) — Appliance error codes (same approach, different machines)

## License

MIT — share freely.
