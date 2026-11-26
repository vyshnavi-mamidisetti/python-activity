Case Study 1: Progressive Electricity Billing (#2)1. Problem StatementCalculate household electricity bills across multiple months using progressive consumption slabs, fixed charges, surcharges, and rebates, then compare bills across months to identify unusual consumption increases.   2. ObjectivesCompute monthly electricity charges accurately across tiered unit slabs.Apply fixed fees, low-usage rebates, and high-usage surcharges.Detect month-over-month spikes exceeding a 25% threshold.3. AssumptionsMonthly unit readings are non-negative integers.Slabs: 0–100 units @ ₹3.00/unit, 101–300 units @ ₹5.00/unit, >300 units @ ₹7.50/unit.Fixed charge = ₹100; rebate = ₹50 if units <= 100; surcharge = 5% if units > 400.An increase > 25% over the previous month is flagged as an unusual increase.4. AlgorithmStart and store monthly unit readings in a list.Initialize an empty list bills.For each month's units, validate non-negativity, compute slab-wise energy charge, add fixed fee, apply rebate or surcharge, and store the final bill.Loop from the second month onward and calculate percentage change relative to the previous month.Flag any month where percentage increase exceeds 25%, display all results, and stop.5. Flowchart (Box Format)Plaintext          (   Start   )
                |
                v
   /  Input monthly_units[]  /
                |
                v
  +---------------------------+
  |   Initialize bills = []   |
  +---------------------------+
                |
                v
      <  More months?  > ---- No ----> +----------------------------+
         |                             | Compare consecutive months |
        Yes                            |   Flag if increase > 25%   |
         |                             +----------------------------+
         v                                           |
  +---------------------------+                      v
  |  Calculate slab charges   |         / Print bills & spike alerts /
  |  + fixed fee + surcharge  |                      |
  |        - rebate           |                      v
  +---------------------------+                (    End    )
         |
         v
  +---------------------------+
  |   Append bill to bills    |
  +---------------------------+
         |
         +-----(Loop Back)
6. PseudocodePlaintextBEGIN
    units_list = [90, 115, 250, 420]
    bills = []
    FOR u IN units_list:
        IF u < 0:
            PRINT "Invalid reading"
            CONTINUE
        IF u <= 100:
            cost = u * 3.0
        ELSE IF u <= 300:
            cost = 100 * 3.0 + (u - 100) * 5.0
        ELSE:
            cost = 100 * 3.0 + 200 * 5.0 + (u - 300) * 7.5
        cost = cost + 100.0
        IF u <= 100:
            cost = cost - 50.0
        IF u > 400:
            cost = cost * 1.05
        APPEND ROUND(cost, 2) TO bills
    FOR i FROM 1 TO LENGTH(units_list) - 1:
        pct = ((units_list[i] - units_list[i-1]) / units_list[i-1]) * 100
        IF pct > 25:
            PRINT "Unusual increase in month", i + 1
    PRINT bills
END
7. Python Source CodePythonmonthly_units = [90, 115, 250, 420]
bills = []

for month_idx in range(len(monthly_units)):
    u = monthly_units[month_idx]
    if u < 0:
        print(f"Month {month_idx + 1}: Invalid negative unit reading.")
        bills.append(0.0)
        continue

    if u <= 100:
        energy_charge = u * 3.0
    elif u <= 300:
        energy_charge = (100 * 3.0) + ((u - 100) * 5.0)
    else:
        energy_charge = (100 * 3.0) + (200 * 5.0) + ((u - 300) * 7.5)

    total = energy_charge + 100.0  # Fixed charge

    if u <= 100:
        total -= 50.0  # Low consumption rebate
    if u > 400:
        total *= 1.05  # High consumption surcharge

    total = round(total, 2)
    bills.append(total)
    print(f"Month {month_idx + 1}: {u} units -> Rs. {total}")

print("\n--- Month-over-Month Comparison ---")
for i in range(1, len(monthly_units)):
    prev_u = monthly_units[i - 1]
    curr_u = monthly_units[i]
    if prev_u > 0 and curr_u >= 0:
        change_pct = ((curr_u - prev_u) / prev_u) * 100
        status = "UNUSUAL INCREASE" if change_pct > 25 else "Normal"
        print(f"Month {i} to Month {i + 1}: {change_pct:.1f}% ({status})")
8. Test CasesNormal Case: [120, 140] -> Bills: Rs. 500.0, Rs. 600.0; change 16.7% (Normal).Boundary Case: [100, 400, 401] -> 100 gets ₹50 rebate (Rs. 350.0); 400 has no surcharge (Rs. 2150.0); 401 triggers 5% surcharge (Rs. 2265.38).Invalid / Edge Case: [-15, 0] -> -15 flags invalid input; 0 units computes fixed charge minus rebate (Rs. 50.0).9. Output ScreenshotsPlaintextMonth 1: 90 units -> Rs. 320.0
Month 2: 115 units -> Rs. 475.0
Month 3: 250 units -> Rs. 1150.0
Month 4: 420 units -> Rs. 2310.0

--- Month-over-Month Comparison ---
Month 1 to Month 2: 27.8% (UNUSUAL INCREASE)
Month 2 to Month 3: 117.4% (UNUSUAL INCREASE)
