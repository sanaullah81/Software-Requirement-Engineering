
# UniRide – Project Scope

**Lab:** 4 – Context Diagram and Scope Definition  
**Project:** UniRide Transport Management System

## 1. Project Overview

UniRide is a university transport management system designed to make university transportation easier, safer, and more organized. It helps students and staff manage bus bookings, check transport information, and receive updates. It also supports transport staff in managing routes, buses, passengers, and fee records.

## 2. In-Scope Features

The following six capabilities are included in the UniRide project:

1. **Student and Staff Registration:** The system will allow students and staff to register and access transport services.
2. **Seat Booking:** Users will be able to request a seat on an available university bus.
3. **Booking Cancellation:** Users will be able to cancel their existing bookings.
4. **Route and Bus Management:** The transport in-charge will manage bus details, routes, and transport schedules.
5. **Fee Management:** The system will maintain transport fee records and allow users to check their fee status.
6. **Notifications and Bus Tracking:** Users and parents will receive important transport notifications, while bus location information will be received through GPS.

## 3. Out-of-Scope Features

The following four features are not included in the current project:

1. Online payment through banks or third-party payment services.
2. Management of university academic records and examination results.
3. Public transport booking for people outside the university.
4. Management of bus repairs, fuel purchasing, and vehicle maintenance.

## 4. Assumptions

The project is based on these three assumptions:

1. Students and staff will have access to a smartphone or internet-connected device.
2. The university will provide accurate information about buses, routes, schedules, and transport fees.
3. GPS devices and the SMS gateway will be available for providing location information and notifications.

## 5. Constraints

The project has the following two constraints:

1. **Budget Constraint:** The system must be developed within the budget and resources provided by the university.
2. **Time Constraint:** Development and implementation must be completed within the time allocated for the project.

## 6. External System Interfaces

UniRide will communicate with the following external parties and systems:

- SMS Gateway: Sends notifications and returns delivery status.
- Bus GPS Device: Provides bus location readings.
- Students and Staff: Submit booking requests and receive transport information.
- Drivers: Submit trip reports and receive passenger lists.
- Parents: Receive boarding and delay notifications.
- Gate Security: Receives passenger lists for bus verification.

## 7. Conclusion

The scope defines what the UniRide system will and will not provide. It helps prevent unnecessary features from being added and keeps the project focused on university transportation needs.

## 8. Context Diagram

The following diagram shows UniRide and its external entities, including the information exchanged between them.

![UniRide Context Diagram](context.svg)
