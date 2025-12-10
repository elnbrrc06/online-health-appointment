SCHEMA VERSION 1 — schema_v1.sql
Tables Added:
- Patient
- Doctor
- Admin
- Appointment
- Notification
- Feedback

Constraints Added:
- CHECK constraint: Patient.patient_age ≥ 0
- All tables have PRIMARY KEY
- Foreign Keys:
  - Appointment.patient_id → Patient.patient_id
  - Appointment.doctor_id → Doctor.doctor_id
  - Appointment.admin_id → Admin.admin_id
  - Feedback.patient_id → Patient.patient_id

Relationships Established:
- 1 Patient → Many Appointments 
- 1 Doctor → Many Appointments 
- 1 Admin → Many Appointments 
- 1 Patient → 1 Feedback 

No tables removed or modified in version 1.




 SCHEMA VERSION 2 — schema_v2.sql
Columns Added:
- Patient: `patient_gender VARCHAR(10)`
- Doctor: `doctor_experience INT`
- Appointment: `appointment_reason VARCHAR(255)`
- Notification: `notification_date DATETIME DEFAULT CURRENT_TIMESTAMP`

No tables removed.
No constraints removed.
No relationship changes in this version.

Seeds (seeds.sql)
Contains:
- Insert statements for Patient, Doctor, Admin, Appointment, Notification, Feedback
- All IDs are unique
- All foreign keys reference valid existing rows
