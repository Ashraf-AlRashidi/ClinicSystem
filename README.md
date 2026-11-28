# Alamein Care Clinic — Appointment System

A console-based clinic management system in Java, built for the **CSE111 — Data Structures** course project.

The point of the project is that the data structures are written by hand. Patient and doctor indexes, appointment records, per-patient visit history and per-doctor waiting lists are all built from scratch out of nodes and pointers. The only thing imported from the standard library is `java.util.Scanner`, for reading input.

## What it does

- **Patients** — register with an ID, name and contact number, search by ID and view the full visit history, update contact info, and list every patient sorted by ID.
- **Doctors** — add a doctor with a specialty, view all doctors with their daily hours, and check a doctor's waiting list.
- **Appointments** — book, reschedule, cancel and complete. A booking checks that the time is inside the doctor's working hours and that the slot is still free. If the slot is taken, the patient is placed on that doctor's waiting list instead of being turned away.
- **Automatic slot refill** — when an appointment is canceled or moved, the freed slot is offered to the first patient in that doctor's waiting queue and booked for them automatically.
- **Reports** — all appointments sorted by date and time, appointments for a given date, appointments for a given doctor, appointments by status (Upcoming / Completed / Canceled), and summary counts.

## Data structures

| Structure | Class | Keyed by | Used for | Main operations |
| --- | --- | --- | --- | --- |
| Binary search tree | `PatientBST`, `ClinicianBST` | Patient ID, Doctor ID | Patient and doctor lookup, duplicate-ID rejection, sorted listing | `insert`, `search`, `displayAll` (in-order) — O(log n) average, O(n) worst case |
| Singly linked list | `AppointmentLinkedList` | Appointment ID | Clinic-wide appointment records, plus one list per patient for visit history | `addAppointment` O(n) (walks to the tail), `findById` O(n), `isSlotBooked` O(n), `sortByDate` O(n²), report filters O(n) |
| FIFO queue | `WaitingQueue` | One per doctor | Patients waiting for an open slot with that doctor | `enqueue` O(n) (duplicate check), `dequeue` O(1), `peek` O(1) |

Two BSTs are used instead of one shared tree because patients and doctors are keyed by different ID ranges and carry different data. The in-order traversal doubles as a sorted listing, so no separate sort is needed to print patients or doctors by ID.

The queue is what makes the waiting list fair: whoever joined first gets the freed slot first, and the same patient cannot be queued twice for the same doctor.

## How a booking flows

1. `Main` reads the patient ID, doctor ID, date (`YYYY-MM-DD`) and time.
2. `ClinicSystem.bookAppointment` looks up the patient and the doctor in the two BSTs.
3. The time is checked against the doctor's fixed daily slots (`09:00 AM`, `10:00 AM`, `11:00 AM`, `01:00 PM`, `02:00 PM`).
4. `AppointmentLinkedList.isSlotBooked` scans for an `Upcoming` appointment with the same doctor, date and time.
5. Free slot → a new `Appointment` is created with an auto-generated ID, added to the clinic list, and added to the patient's own history list.
6. Taken slot → the patient is enqueued on that doctor's `WaitingQueue`.

Cancel and reschedule both end with `offerSlotToWaitingPatient`, which dequeues the first waiting patient and books them into the slot that just opened.

## Project layout

```
ClinicSystem/
├── src/
│   ├── Main.java                  Console UI: menus, prompts, safe integer input
│   ├── ClinicSystem.java          Controller: booking, cancel, reschedule, reports
│   ├── Patient.java               Patient record + personal visit history list
│   ├── Clinician.java             Doctor record, daily slots, own waiting queue
│   ├── Appointment.java           One appointment with Upcoming/Completed/Canceled status
│   ├── PatientBST.java            BST of patients, keyed by patient ID
│   ├── ClinicianBST.java          BST of doctors, keyed by doctor ID
│   ├── AppointmentLinkedList.java Clinic-wide appointment list, sorting and report queries
│   └── WaitingQueue.java          FIFO queue of patients waiting for a doctor
├── ClinicSystem.iml               IntelliJ module (src is already the source root)
└── .gitignore
```

## Running it

**Command line** (JDK 8 or newer):

```bash
javac -d out src/*.java
java -cp out Main
```

**IntelliJ IDEA:** open the project folder and run `Main`. The module file already marks `src` as the source root.

No dependencies and no build tool: it is plain Java and it compiles as-is.

## Sample data

`Main` loads sample data on startup so the system is usable immediately.

| Doctors | | |
| --- | --- | --- |
| 201 | Ahmed Hassan | Cardiology |
| 202 | Mona El-Sayed | Pediatrics |
| 203 | Khaled Omar | Dermatology |

| Patients | | |
| --- | --- | --- |
| 101 | Omar Ali | 01012345678 |
| 102 | Sara Mahmoud | 01198765432 |
| 103 | Youssef Adel | 01255544433 |

A quick way to see the interesting part: book patient 101 with doctor 201 on `2025-12-15` at `10:00 AM`, then book patient 102 with the same doctor, date and time. The second booking lands on the waiting list. Now cancel the first appointment — the slot is handed to patient 102 automatically.

## Known limitations

- **In-memory only.** Everything is lost when the program exits; there is no file or database layer.
- **Dates and times are strings.** They are compared lexicographically, which is correct for `YYYY-MM-DD` but not across the AM/PM boundary inside one day (`01:00 PM` sorts before `11:00 AM`). Storing minutes since midnight, or parsing to `LocalDate`/`LocalTime`, would fix the ordering.
- **No date validation.** Malformed dates are accepted as-is and simply never match a report.
- **Refilled slots are booked without asking.** A patient on the waiting list is booked into the freed slot automatically, on the assumption that they still want it.
- **Bubble sort on a linked list** is simple and works, but O(n²). Merging to a sorted list, or keeping appointments in a tree keyed by date, would be the next step.
- **Duplicate contact numbers are not checked.** Only duplicate patient and doctor IDs are rejected.

## Team

CSE111 — Data Structures project.

| # | Name | ID |
| --- | --- | --- |
| 1 | [Name 1] | [ID 1] |
| 2 | [Name 2] | [ID 2] |
| 3 | [Name 3] | [ID 3] |
| 4 | [Name 4] | [ID 4] |
| 5 | [Name 5] | [ID 5] |
