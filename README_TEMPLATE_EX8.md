# Smart Campus Parking - Exercise 8 Submission

## Team Details
* **Student 1:** Bar Nahman | 207851213
* **Student 2:** [Full Name] | [ID]
* **GitHub Repository:** [https://github.com/your-username/smart-campus-parking-ex8]
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## Build & Verify (No MySQL Needed for Domain Tests)
1. Open `ex8/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25) and run **Sync All Maven Projects** (`Ctrl + Shift + O`).
2. Run `ParkingDomainPatternsTest` directly from IntelliJ (or `mvn test -pl parking-server -Dtest=ParkingDomainPatternsTest`) -> **6/6 GREEN** in-memory.
3. Verify existing suites remain GREEN (`OcsfPlusFrameworkTest`, `ParkingClientServiceTest`, `ParkingBoardControllerTest`).

## Verification Checklist
- [v ] `AvailableState` & `ReservedState` (`test01`) - PASSED
- [v ] `StandardZoneStrategy` & `PeakHoursPricingStrategy` (`test02`) - PASSED
- [v ] `AuditLogReservationDecorator` (`test03`) - PASSED
- [v ] `QuotaValidationDecorator` (`test04`) - PASSED
- [v ] AI-assisted `test05_maintenanceSpotAndQuotaReleaseRecovery` - PASSED
- [v ] `SpotEventPublisher` & `AuditSpotObserver` (`test06`) - PASSED
