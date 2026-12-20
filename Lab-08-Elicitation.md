# Lab 08: Elicitation Plan and Requirements

**Project:** UniRide Night Shuttle  
**Course:** Software Requirements Engineering  
**Student:** Sanaullah

---

## 1. Project Overview

UniRide is a proposed night shuttle service for students attending evening classes. According to the lecture scenario, classes run between 6:00 pm and 9:00 pm. One vehicle is available, and there is no extra budget for the current term.

The purpose of this elicitation exercise is to identify possible requirements, understand stakeholder needs, and record information that still needs confirmation.

**Evidence limitation:** Only the Lab 7–8 lecture PDF was available. The class timetable, fuel cost sheet, and safety incident note were not provided. No actual stakeholder interviews, observations, or document reviews were conducted. Therefore, this submission presents an elicitation plan and preliminary candidate requirements, not verified stakeholder findings.

## 2. Elicitation Plan

The plan follows the 90-minute structure given in the lecture PDF.

| Time | Activity | Technique and purpose |
|---|---|---|
| 0–10 min | Briefing | Understand the scenario, objectives, and ground rules. |
| 10–25 min | Planning | Select techniques, prepare questions, identify stakeholders, and request documents. |
| 25–40 min | Document analysis | Review the timetable, fuel cost sheet, and safety incident note if provided. |
| 40–50 min | Stakeholder interview | Ask the transport in-charge about vehicle availability, routes, and budget. |
| 50–60 min | Stakeholder interview | Ask an evening-class student about travel needs and safety concerns. |
| 60–70 min | Evidence review | Organize available information and identify missing or conflicting details. |
| 70–85 min | Requirements and log | Prepare at least 10 candidate requirements, complete the elicitation log, and record unknowns and assumptions. |
| 85–90 min | Final submission | Check the work, commit the files, and submit. |

**Reasons for selecting these techniques:**

- Document analysis can provide information about class timings, operating costs, and previous safety concerns.
- Interviewing the transport in-charge can help identify operational restrictions and available resources.
- Interviewing an evening-class student can help identify actual travel difficulties and safety concerns.
- A separate prototype sketch or workshop was not selected because the available evidence was insufficient for meaningful validation.

**Important:** These activities describe the proposed plan. They were not actually conducted because the supporting documents and stakeholders were unavailable.

## 3. Elicitation Log

| Technique | Information expected | Information still missing |
|---|---|---|
| Timetable analysis | Class ending times and days when students may need transport. | Actual timetable entries and student numbers. |
| Fuel cost sheet analysis | Estimated operating costs and possible trip limits. | Actual fuel costs and available operating budget. |
| Safety incident note analysis | Previous safety concerns and relevant locations. | Verified incident details and current safety conditions. |
| Transport in-charge interview | Vehicle availability, driver arrangements, route restrictions, and budget. | Actual responses and operational approval. |
| Student interview | Travel difficulties, preferred pickup points, and safety concerns. | Actual student responses and wider student needs. |

**Current log status:** The table records the information each technique is intended to collect and the gaps that remain. It does not claim that any interview or document analysis produced actual findings.

## 4. Candidate Requirements

The following 10 requirements are preliminary. They are based on the scenario and illustrative examples in the lecture PDF. They require confirmation before approval.

| ID | Candidate requirement | Source | Status |
|---|---|---|---|
| UR-01 | The shuttle service shall operate on days when evening classes are scheduled. | PDF scenario: Evening classes | Draft |
| UR-02 | The service schedule shall cover the evening class period between 6:00 pm and 9:00 pm. | PDF scenario: Class hours | Draft |
| UR-03 | The service plan shall use the one vehicle available in the scenario. | PDF scenario: Vehicle availability | Draft |
| UR-04 | The proposed service shall operate within the available budget for the current term. | PDF scenario: No extra budget | Draft |
| UR-05 | Shuttle departure times shall be determined using the confirmed class timetable. | PDF scenario: Timetable reference | Draft |
| UR-06 | The number of passengers on each trip shall not exceed the vehicle's verified seating capacity. | PDF lecture example: Vehicle record | Draft |
| UR-07 | The pickup point shall be inside the campus and adequately lit. | PDF lecture example: Student and safety concern | Draft |
| UR-08 | The shuttle route shall receive security office approval before the service begins. | PDF lecture example: Transport in-charge | Draft |
| UR-09 | The service plan shall identify a responsible driver and confirm driver availability before operation. | PDF scenario: Vehicle operation; confirmation required | Draft |
| UR-10 | The service schedule shall identify the approved pickup point and departure time for each planned trip. | PDF scenario: Evening service planning | Draft |

**Source clarification:**

- `PDF scenario` identifies information explicitly stated in the lecture scenario.
- `PDF lecture example` identifies illustrative examples provided in the lecture.
- These sources are not actual stakeholder interviews or independently verified university records.

## 5. Open Unknowns

1. **Student demand and drop-off locations:** Which locations are most commonly needed by evening-class students, and how many students require transport?
2. **Night operation approval:** Does the university's insurance and security policy allow the vehicle to operate at night?
3. **Operating cost and driver arrangements:** Can the service operate within the available budget, and is a driver available for the required schedule?

These questions must be answered before finalizing the service requirements.

## 6. Assumptions

1. The one available vehicle may be considered for the proposed service, subject to confirmation from the transport department.
2. The evening class timings in the lecture scenario will be used as the starting point for planning.
3. The university will identify the relevant transport and security authorities for approval.

These assumptions are not confirmed facts and must be checked before implementation.

## 7. Conclusion

The elicitation plan identifies document analysis and stakeholder interviews as suitable techniques for understanding the needs and limitations of the UniRide night shuttle service.

Ten preliminary requirements have been prepared, along with an elicitation log, three open unknowns, and three assumptions. However, the requirements are not yet validated because the supporting documents and actual stakeholder responses were unavailable.

The next stage should involve reviewing the real documents, conducting the planned interviews, and updating the requirements using verified evidence.