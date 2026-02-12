# System Usage Scenarios

---

## Scenario 1: Doctor Sends Prescription

1. Dr. Smith logs into the system.
2. He selects a pharmacy from the available pharmacy list.
3. He enters patient details:

   * **Name:** John Doe
   * **Email:** [[johndoe@email.com](mailto:johndoe@email.com)](mailto:johndoe@email.com)
   * **Phone:** 123-456-7890
4. He submits the prescription.
5. The system stores the prescription in the database.
6. The selected pharmacy receives the prescription instantly in their dashboard.
7. The prescription status is marked as **"New"**.

---

## Scenario 2: Pharmacy Processes Prescription

1. The pharmacy logs into their dashboard.

2. They view the new incoming prescription from Dr. Smith.

3. They review medication availability.

4. The pharmacy updates the status to **"Processing"**.

5. The system sends an automatic email to the patient:

   > "Your prescription is being processed."

6. Once the prescription is prepared:

   * Status updated to **"Ready for Pickup"**
   * The system sends another email:

     > "Your prescription is ready for pickup at XYZ Pharmacy."

---

## Scenario 3: Prescription Rejection

1. The pharmacy finds the medication unavailable.
2. The pharmacy updates the status to **"Rejected"**.
3. The system automatically emails the patient explaining:

   * Prescription rejected
   * Reason (optional note)

---