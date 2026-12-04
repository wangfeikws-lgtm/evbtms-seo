# Mining Truck Thermal Management: What to Measure Over a Full Haul Cycle

A loaded haul truck climbs out of the pit, unloads, then comes back ready for another trip. On some routes the loaded leg goes downhill. Either way, a truck can reach the charger with heat still in the battery, motor or inverter from the previous run. To size the cooling system, follow those temperatures from one load to the next. One peak power number leaves out how long the heat builds and how much time the truck has to shed it.

The same approach helps when you compare battery thermal management systems, or BTMS. Give suppliers the route, the temperature limits and a record of what happens between haul cycles. That lets them review the duty your system actually has to handle.

## Split the route into loads the cooling system can see

Start with timestamps for each phase. Record the payload and direction of travel on every grade. A loaded climb, an empty return and a loaded descent give the truck different work to do. Keep the first cycle after a cold start separate from the repeated cycles that follow, then check where each component reaches its highest temperature.

| Phase | What to log | Question to answer |
| --- | --- | --- |
| Loaded haul | Payload, speed, grade, battery power, coolant temperatures and flow | How long does high drive load last, and which temperature keeps rising through the segment? |
| Descent | Grade, speed, battery state of charge and actual regenerative power | When does the vehicle reduce regeneration, and how does that affect the next segment? |
| Queue or unloading | Road speed, ambient temperature near the cooler inlet, fan and pump commands | Does the system remove the heat carried out of the previous segment? |
| Charging and return to work | Charge power, pack temperature before and after charging, and turnaround time | Does the pack return to its permitted operating range before another loaded haul? |

Use the pilot truck's recorded values wherever possible. For an early design with no vehicle log, list the route assumptions and ask the test team which ones it can reproduce. Liebherr used repeated duty cycles on simulated haul roads and gradients when it evaluated the T 264 battery-electric truck. The useful takeaway for a thermal review is to reproduce the route and repeat it enough to see how heat builds between cycles. [Liebherr T 264 project report](https://www.liebherr.com/en-kr/n/liebherr-t-264-battery-electric-truck-enters-operational-deployment-302912-5461608)

## Log battery and drive temperatures on the same clock

The battery management system can show the highest reported cell temperature and the spread between sensors. Log both, along with the pack coolant inlet and outlet temperatures and the measured flow. Also capture the battery power available for charge and discharge. A derating timestamp gives the team a point to compare against the temperatures and power request from that same segment.

Log the motor and inverter temperatures separately. Include pump speed, fan command and valve position if they are available. For vehicles with shared heat rejection, tag the moments when multiple circuits ask for cooling. Those moments tell you whether the radiator or chiller is still meeting the pack's inlet temperature target while other components are rejecting heat.

Coolant temperature rise has to be read together with flow. A small temperature difference can occur when flow is high. A large difference can accompany lower flow. Use the actual coolant mixture and the measured flow for a heat-transfer estimate, and use steady sections of the log to compare similar operating points. The inlet and outlet readings also help you see whether the loop recovered before charging.

## Include the slow parts of the shift

A truck that stops to queue or unload can have less road-speed airflow while it is still carrying heat from the climb. Watch whether the fans and pumps keep operating in that phase and whether the pack temperature continues to rise. Measure the air temperature where it enters the cooler. Check it with the bodywork and guards fitted because the path of the air can change once the truck is assembled.

Allow for the site conditions in the test plan. Dust on a cooler face and a high-elevation site can change the heat rejection you get from the package. Record cooler condition and ambient conditions with the temperature log so the team knows how to compare runs. Confirm where crews can inspect and clean the cooler during scheduled service.

## Send these inputs with a thermal system request

- Gross vehicle and payload weights, direction on each grade, segment duration and trips per shift.
- Cell temperature limits and allowable temperature spread from the pack supplier, including charging limits.
- Coolant type and mix, the required battery inlet temperature range, measured or target flow, and maximum allowed pressure drop.
- When the battery, inverter and motor circuits demand cooling together, along with any charging or parked cooling requirements.
- Site temperatures, elevation, dust exposure, available airflow, installation space and access for maintenance.
- The test traces that show where the system reaches a temperature limit or requests power reduction.

Start by sharing a complete shift trace or a representative route, the pack's temperature limits and the planned turnaround time at the charger. That gives an engineering team enough context to review coolant circuits, heat rejection capacity and control priorities before selecting hardware. [Discuss your mining truck project](https://evbtms.com/contact/)

For system options and interfaces, see EVLINK's [electric mining truck solutions](https://evbtms.com/electric-mining-truck/) and [battery thermal management systems](https://evbtms.com/products/battery-thermal-management-system/).
