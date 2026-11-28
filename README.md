# root_cause_driver_tree.md
Root Cause Driver Tree – Logistics Performance

1. Main Problem

Decline in on-time delivery performance between Q1 and Q2.

- Q1: 89.0%
- Q2: 78.8%
- Difference: -10.2 percentage points

2. Driver Tree

Decline in On-Time Delivery
           |
     Operational Factors
           |
    +------+-------+
    |      |       |
 Route  Vehicle  Warehouse
 Delays Breakdowns Delays
    |      |       |
 Late   Vehicle  Loading &
 Arrivals Failure Dispatch
    |      |       |
    +------+-------+
           |
    Lower On-Time Delivery

3. Evidence from Demonstration Analysis

Factor| Observation
Route delays| Significant difference between quarters
Vehicle breakdowns| Significant association with on-time delivery
Warehouse delays| Significant difference between quarters
Hub performance| No significant difference detected
Service types| No significant difference detected
Festive season| No significant difference detected

4. Recommended Investigation

1. Compare route-level delivery times.
2. Examine vehicle maintenance records.
3. Measure warehouse loading and dispatch delays.
4. Check scan-event timestamps and missing records.
5. Compare customer and service-level performance.

5. Quantifying the Drivers

For real company data, calculate the contribution of each factor to the change in on-time delivery using a validated statistical model.

The combined contribution must be measured against the observed 10.2 percentage-point decline.

The 80% explanation target is not yet established by this demonstration.

6. Conclusion

Route delays, vehicle breakdowns and warehouse delays are priority areas for further investigation. Real operational data and a validated driver-attribution model are required to confirm their actual contribution.
