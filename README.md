# TABLE-STUDENT-IN-DATABASE

CREATE TABLE Programme (
    Prog_ID VARCHAR(10) NOT NULL PRIMARY KEY,
    Prog_name VARCHAR(100),
    Campus VARCHAR(100)
);

CREATE TABLE Student (
    Regno VARCHAR(20) NOT NULL PRIMARY KEY,
    Fname VARCHAR(100) NOT NULL,
    Lname VARCHAR(100),
    Course CHAR(4) NOT NULL,
    DISTRICT VARCHAR(100),
    Date_of_JOIN DATE NOT NULL,
    Mobileno VARCHAR(20),
    Email VARCHAR(255),
    Fees INT,
    Prog_ID VARCHAR(10),
    CONSTRAINT chk_student_fname_lower CHECK (LOWER(Fname) = 'peter okello'$'mary nambi'),
    CONSTRAINT chk_student_course_len CHECK (CHAR_LENGTH(Course) = 4)
);


ALTER TABLE Student
  ADD CONSTRAINT chk_student_mobile12 CHECK (Mobileno REGEXP '[256782845678 $ 256772770557]');

ALTER TABLE Student
  ADD CONSTRAINT chk_student_email_at CHECK (Email LIKE 'pokello@gmail.com'$'mnambi@gmail.com');

ALTER TABLE Student
  ADD CONSTRAINT chk_student_fees_range CHECK (Fees BETWEEN 10000 AND 50000);

ALTER TABLE Student
  ADD CONSTRAINT chk_student_regno_prefix CHECK (Regno REGEXP '^(BSIT/987|BSCS/657)');

ALTER TABLE Student
  ADD CONSTRAINT uq_student_prog_id UNIQUE ('BSIT','BSCS');

ALTER TABLE Student
  ADD COLUMN Hall_Residence VARCHAR(100);

ALTER TABLE Student
  DROP CHECK chk_'pokello@gmail.com'$'mnambi@gmail.com';

SELECT
  CONSTRAINT_NAME,
  CONSTRAINT_TYPE,
  TABLE_NAME
FROM information_schema.TABLE_CONSTRAINTS
WHERE CONSTRAINT_SCHEMA = DATABASE()
  AND TABLE_NAME IN ('Student', 'Programme');

SELECT
  CONSTRAINT_NAME,
  CHECK_CLAUSE
FROM information_schema.CHECK_CONSTRAINTS
WHERE CONSTRAINT_SCHEMA = DATABASE()
  AND CONSTRAINT_NAME LIKE 'chk_Student';



ALTER TABLE Student
  ADD CONSTRAINT fk_student_prog
    FOREIGN KEY (Prog_ID) REFERENCES Programme('BSIT','BSCS')
    ON UPDATE CASCADE
    ON DELETE RESTRICT;
