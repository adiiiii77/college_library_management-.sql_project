-- =====================================================================
--  COLLEGE LIBRARY MANAGEMENT SYSTEM  |  Group 3  |  DBMS Project (MySQL 8.0+)
--  How to run in MySQL Workbench:
--    1. Open a new SQL tab, paste this whole script.
--    2. Click the lightning icon (Execute All). Run once, top to bottom.
--    3. To reset the data after the CRUD demo, run Parts 1 to 5 again.
--  Tables: Category, Book, Member, Issue, Fine
--  Assumptions: loan period 14 days, fine Rs. 2 per overdue day, max 3 books per member.
--  Sample dates are relative to today (CURDATE), so the overdue results are the same on any day.
-- =====================================================================


-- =====================================================================
-- PART 1: DATABASE AND TABLES (DDL)
-- =====================================================================
DROP DATABASE IF EXISTS library_db;
CREATE DATABASE library_db;
USE library_db;

-- 1.1 CATEGORY: subject categories of books
CREATE TABLE Category (
    category_id    INT AUTO_INCREMENT PRIMARY KEY,
    category_name  VARCHAR(50)  NOT NULL UNIQUE,
    description    VARCHAR(120) NULL
);

-- 1.2 BOOK: one row per title; many books belong to one category (1:N)
CREATE TABLE Book (
    book_id       INT AUTO_INCREMENT PRIMARY KEY,
    isbn          VARCHAR(20)   NOT NULL UNIQUE,
    title         VARCHAR(120)  NOT NULL,
    author        VARCHAR(100)  NOT NULL,
    publisher     VARCHAR(60)   NOT NULL,
    category_id   INT           NOT NULL,
    publish_year  INT           NOT NULL,
    price         DECIMAL(8,2)  NOT NULL,
    total_copies  INT           NOT NULL DEFAULT 1,
    CONSTRAINT chk_copies CHECK (total_copies >= 1),
    CONSTRAINT chk_price CHECK (price > 0),
    CONSTRAINT chk_year CHECK (publish_year BETWEEN 1900 AND 2100),
    CONSTRAINT fk_book_category FOREIGN KEY (category_id)
        REFERENCES Category(category_id) ON UPDATE CASCADE ON DELETE RESTRICT
);

-- 1.3 MEMBER: registered library members (students)
CREATE TABLE Member (
    member_id   INT AUTO_INCREMENT PRIMARY KEY,
    roll_no     VARCHAR(20)  NOT NULL UNIQUE,
    full_name   VARCHAR(60)  NOT NULL,
    email       VARCHAR(80)  NOT NULL UNIQUE,
    phone       CHAR(10)     NOT NULL,
    course      VARCHAR(40)  NOT NULL,
    join_date   DATE         NOT NULL DEFAULT (CURRENT_DATE),
    status      ENUM('Active','Inactive') NOT NULL DEFAULT 'Active',
    CONSTRAINT chk_member_phone CHECK (phone REGEXP '^[0-9]{10}$')
);

-- 1.4 ISSUE: junction table that resolves Book M:N Member (issue and return records)
CREATE TABLE Issue (
    issue_id     INT AUTO_INCREMENT PRIMARY KEY,
    book_id      INT  NOT NULL,
    member_id    INT  NOT NULL,
    issue_date   DATE NOT NULL,
    due_date     DATE NOT NULL,
    return_date  DATE NULL,
    status       ENUM('Issued','Returned') NOT NULL DEFAULT 'Issued',
    CONSTRAINT fk_issue_book FOREIGN KEY (book_id)
        REFERENCES Book(book_id) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT fk_issue_member FOREIGN KEY (member_id)
        REFERENCES Member(member_id) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT chk_due_date CHECK (due_date >= issue_date),
    CONSTRAINT chk_return_date CHECK (return_date IS NULL OR return_date >= issue_date),
    CONSTRAINT chk_issue_status CHECK (
        (status = 'Issued'   AND return_date IS NULL) OR
        (status = 'Returned' AND return_date IS NOT NULL))
);

-- 1.5 FINE: at most one fine per issue (late return)
CREATE TABLE Fine (
    fine_id      INT AUTO_INCREMENT PRIMARY KEY,
    issue_id     INT          NOT NULL UNIQUE,
    days_late    INT          NOT NULL,
    amount       DECIMAL(8,2) NOT NULL,
    paid_status  ENUM('Paid','Unpaid') NOT NULL DEFAULT 'Unpaid',
    CONSTRAINT fk_fine_issue FOREIGN KEY (issue_id)
        REFERENCES Issue(issue_id) ON UPDATE CASCADE ON DELETE RESTRICT,
    CONSTRAINT chk_days_late CHECK (days_late > 0),
    CONSTRAINT chk_fine_amount CHECK (amount > 0)
);


-- =====================================================================
-- PART 2: TRIGGER AND STORED PROCEDURE
-- =====================================================================
-- 2.1 Trigger: checks member status, copy availability and the 3-book limit before an issue
DELIMITER $$
CREATE TRIGGER trg_issue_check
BEFORE INSERT ON Issue
FOR EACH ROW
BEGIN
    DECLARE v_status     VARCHAR(10);
    DECLARE v_total      INT;
    DECLARE v_out        INT;
    DECLARE v_member_out INT;

    IF NEW.status = 'Issued' THEN
        SELECT status INTO v_status FROM Member WHERE member_id = NEW.member_id;
        IF v_status <> 'Active' THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Issue failed: member is not active';
        END IF;

        SELECT total_copies INTO v_total FROM Book WHERE book_id = NEW.book_id;
        SELECT COUNT(*) INTO v_out FROM Issue WHERE book_id = NEW.book_id AND status = 'Issued';
        IF v_out >= v_total THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Issue failed: no copy available';
        END IF;

        SELECT COUNT(*) INTO v_member_out FROM Issue WHERE member_id = NEW.member_id AND status = 'Issued';
        IF v_member_out >= 3 THEN
            SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Issue failed: member already holds 3 books';
        END IF;
    END IF;
END$$

-- 2.2 Procedure: return a book and create the fine (Rs. 2 per late day) if it is overdue
CREATE PROCEDURE sp_return_book(IN p_issue_id INT)
BEGIN
    DECLARE v_due    DATE;
    DECLARE v_status VARCHAR(10);
    DECLARE v_late   INT;

    SELECT due_date, status INTO v_due, v_status FROM Issue WHERE issue_id = p_issue_id;
    IF v_status IS NULL THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Issue record not found';
    END IF;
    IF v_status = 'Returned' THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Book is already returned';
    END IF;

    UPDATE Issue SET return_date = CURDATE(), status = 'Returned' WHERE issue_id = p_issue_id;

    SET v_late = GREATEST(DATEDIFF(CURDATE(), v_due), 0);
    IF v_late > 0 THEN
        INSERT INTO Fine (issue_id, days_late, amount, paid_status)
        VALUES (p_issue_id, v_late, v_late * 2, 'Unpaid');
    END IF;
END$$
DELIMITER ;


-- =====================================================================
-- PART 3: SAMPLE DATA
--   6 categories, 15 books (36 copies), 12 members, 12 issue records, 2 fines
-- =====================================================================
INSERT INTO Category (category_name, description) VALUES
('Computer Science', 'Programming, databases, operating systems'),
('Electronics',      'Digital and analog electronics'),
('Mechanical',       'Thermodynamics and mechanics'),
('Mathematics',      'Engineering and discrete mathematics'),
('Management',       'Management and marketing'),
('Literature',       'General reading and biographies');

INSERT INTO Book (isbn, title, author, publisher, category_id, publish_year, price, total_copies) VALUES
('LIB-ISBN-001','Database System Concepts','Silberschatz, Korth, Sudarshan','McGraw-Hill',1,2019,750,3),
('LIB-ISBN-002','Fundamentals of Database Systems','Elmasri, Navathe','Pearson',1,2016,700,2),
('LIB-ISBN-003','Let Us C','Yashavant Kanetkar','BPB',1,2020,400,4),
('LIB-ISBN-004','Data Structures Using C','Reema Thareja','Oxford',1,2014,550,3),
('LIB-ISBN-005','Operating System Concepts','Silberschatz, Galvin, Gagne','Wiley',1,2018,800,2),
('LIB-ISBN-006','Digital Design','M. Morris Mano','Pearson',2,2008,450,3),
('LIB-ISBN-007','Microelectronic Circuits','Sedra, Smith','Oxford',2,2014,900,2),
('LIB-ISBN-008','Thermodynamics: An Engineering Approach','Cengel, Boles','McGraw-Hill',3,2015,850,2),
('LIB-ISBN-009','Engineering Mechanics','Beer, Johnston','McGraw-Hill',3,2012,650,2),
('LIB-ISBN-010','Higher Engineering Mathematics','B. S. Grewal','Khanna',4,2017,500,4),
('LIB-ISBN-011','Discrete Mathematics and Its Applications','Kenneth Rosen','McGraw-Hill',4,2012,700,2),
('LIB-ISBN-012','Principles of Management','P. C. Tripathi','McGraw-Hill',5,2012,350,2),
('LIB-ISBN-013','Marketing Management','Philip Kotler','Pearson',5,2016,600,1),
('LIB-ISBN-014','Wings of Fire','A. P. J. Abdul Kalam','Universities Press',6,1999,250,3),
('LIB-ISBN-015','The Guide','R. K. Narayan','Penguin',6,2006,300,1);

-- member_id 12 is Inactive (cannot borrow)
INSERT INTO Member (roll_no, full_name, email, phone, course, join_date, status) VALUES
('UIT25CS001','Aarav Sharma','aarav.sharma@example.com','9810000001','B.Tech CSE','2025-07-15','Active'),
('UIT25CS002','Priya Bisht','priya.bisht@example.com','9810000002','B.Tech CSE','2025-07-15','Active'),
('UIT25CS003','Rohan Verma','rohan.verma@example.com','9810000003','B.Tech CSE','2025-07-16','Active'),
('UIT25CS004','Ananya Rawat','ananya.rawat@example.com','9810000004','B.Tech CSE','2025-07-16','Active'),
('UIT25EC001','Karan Singh','karan.singh@example.com','9810000005','B.Tech ECE','2025-07-17','Active'),
('UIT25EC002','Neha Joshi','neha.joshi@example.com','9810000006','B.Tech ECE','2025-07-17','Active'),
('UIT25ME001','Vikram Negi','vikram.negi@example.com','9810000007','B.Tech ME','2025-07-18','Active'),
('UIT25MB001','Pooja Chauhan','pooja.chauhan@example.com','9810000008','MBA','2025-07-18','Active'),
('UIT25CS005','Harsh Kandari','harsh.kandari@example.com','9810000009','B.Tech CSE','2025-07-19','Active'),
('UIT25BB001','Isha Rana','isha.rana@example.com','9810000010','BBA','2025-07-19','Active'),
('UIT25BB002','Tanvi Mehta','tanvi.mehta@example.com','9810000011','BBA','2025-07-20','Active'),
('UIT25ME002','Deepak Pant','deepak.pant@example.com','9810000012','B.Tech ME','2025-07-20','Inactive');

-- Issue records I1 to I12 (loan period 14 days)
INSERT INTO Issue (book_id, member_id, issue_date, due_date, return_date, status) VALUES
-- returned records (I1 to I4)
(3,  1, DATE_SUB(CURDATE(), INTERVAL 40 DAY), DATE_SUB(CURDATE(), INTERVAL 26 DAY), DATE_SUB(CURDATE(), INTERVAL 30 DAY), 'Returned'),
(1,  2, DATE_SUB(CURDATE(), INTERVAL 35 DAY), DATE_SUB(CURDATE(), INTERVAL 21 DAY), DATE_SUB(CURDATE(), INTERVAL 25 DAY), 'Returned'),
(10, 3, DATE_SUB(CURDATE(), INTERVAL 30 DAY), DATE_SUB(CURDATE(), INTERVAL 16 DAY), DATE_SUB(CURDATE(), INTERVAL 12 DAY), 'Returned'),
(14, 4, DATE_SUB(CURDATE(), INTERVAL 28 DAY), DATE_SUB(CURDATE(), INTERVAL 14 DAY), DATE_SUB(CURDATE(), INTERVAL 9 DAY),  'Returned'),
-- currently issued, not overdue (I5 to I7)
(2,  1, DATE_SUB(CURDATE(), INTERVAL 5 DAY),  DATE_ADD(CURDATE(), INTERVAL 9 DAY),  NULL, 'Issued'),
(6,  5, DATE_SUB(CURDATE(), INTERVAL 3 DAY),  DATE_ADD(CURDATE(), INTERVAL 11 DAY), NULL, 'Issued'),
(12, 8, DATE_SUB(CURDATE(), INTERVAL 8 DAY),  DATE_ADD(CURDATE(), INTERVAL 6 DAY),  NULL, 'Issued'),
-- currently issued and overdue (I8 to I12)
(4,  3, DATE_SUB(CURDATE(), INTERVAL 25 DAY), DATE_SUB(CURDATE(), INTERVAL 11 DAY), NULL, 'Issued'),
(5,  6, DATE_SUB(CURDATE(), INTERVAL 30 DAY), DATE_SUB(CURDATE(), INTERVAL 16 DAY), NULL, 'Issued'),
(13, 9, DATE_SUB(CURDATE(), INTERVAL 20 DAY), DATE_SUB(CURDATE(), INTERVAL 6 DAY),  NULL, 'Issued'),
(14, 2, DATE_SUB(CURDATE(), INTERVAL 18 DAY), DATE_SUB(CURDATE(), INTERVAL 4 DAY),  NULL, 'Issued'),
(3,  7, DATE_SUB(CURDATE(), INTERVAL 16 DAY), DATE_SUB(CURDATE(), INTERVAL 2 DAY),  NULL, 'Issued');

-- Fines for the two books that were returned late (I3: 4 days, I4: 5 days)
INSERT INTO Fine (issue_id, days_late, amount, paid_status) VALUES
(3, 4, 8,  'Paid'),
(4, 5, 10, 'Unpaid');


-- =====================================================================
-- PART 4: VERIFY THE DATA (expected: 6, 15, 12, 12, 2)
-- =====================================================================
SELECT 'Category' AS table_name, COUNT(*) AS total_rows FROM Category
UNION ALL SELECT 'Book',   COUNT(*) FROM Book
UNION ALL SELECT 'Member', COUNT(*) FROM Member
UNION ALL SELECT 'Issue',  COUNT(*) FROM Issue
UNION ALL SELECT 'Fine',   COUNT(*) FROM Fine;


-- =====================================================================
-- PART 5: VIEWS (availability and overdue are calculated, never stored)
-- =====================================================================
CREATE VIEW vw_book_availability AS
SELECT b.book_id, b.title, b.author, b.category_id, b.total_copies,
       COUNT(i.issue_id)                    AS issued_copies,
       b.total_copies - COUNT(i.issue_id)   AS available_copies
FROM Book b
LEFT JOIN Issue i ON i.book_id = b.book_id AND i.status = 'Issued'
GROUP BY b.book_id, b.title, b.author, b.category_id, b.total_copies;

CREATE VIEW vw_overdue_books AS
SELECT i.issue_id, b.title, m.full_name AS member_name, m.roll_no, i.due_date,
       DATEDIFF(CURDATE(), i.due_date)     AS days_overdue,
       DATEDIFF(CURDATE(), i.due_date) * 2 AS fine_estimate
FROM Issue i
JOIN Book b   ON i.book_id = b.book_id
JOIN Member m ON i.member_id = m.member_id
WHERE i.status = 'Issued' AND i.due_date < CURDATE();


-- =====================================================================
-- PART 6: SEARCH AND JOIN QUERIES
-- =====================================================================
-- 6.1 SEARCH: books by title or author with availability. Expected: 4 rows
SELECT b.book_id, b.title, b.author, c.category_name, v.available_copies
FROM Book b
JOIN Category c           ON b.category_id = c.category_id
JOIN vw_book_availability v ON b.book_id = v.book_id
WHERE b.title LIKE '%Data%' OR b.author LIKE '%Silberschatz%'
ORDER BY b.title;

-- 6.2 INNER JOIN (4 tables): books currently issued, with member and category
SELECT i.issue_id, b.title, c.category_name, m.full_name, i.issue_date, i.due_date
FROM Issue i
JOIN Book b     ON i.book_id = b.book_id
JOIN Category c ON b.category_id = c.category_id
JOIN Member m   ON i.member_id = m.member_id
WHERE i.status = 'Issued'
ORDER BY i.due_date;

-- 6.3 LEFT JOIN: members who never borrowed a book. Expected: 3 rows (Isha, Tanvi, Deepak)
SELECT m.member_id, m.roll_no, m.full_name
FROM Member m
LEFT JOIN Issue i ON m.member_id = i.member_id
WHERE i.issue_id IS NULL;

-- 6.4 LEFT JOIN: books that were never issued. Expected: 5 rows
SELECT b.book_id, b.title, b.author
FROM Book b
LEFT JOIN Issue i ON b.book_id = i.book_id
WHERE i.issue_id IS NULL;

-- 6.5 SELF JOIN: pairs of members who borrowed the same book. Expected: 2 rows
SELECT b.title, m1.full_name AS member_1, m2.full_name AS member_2
FROM Issue i1
JOIN Issue i2  ON i1.book_id = i2.book_id AND i1.member_id < i2.member_id
JOIN Book b    ON i1.book_id = b.book_id
JOIN Member m1 ON i1.member_id = m1.member_id
JOIN Member m2 ON i2.member_id = m2.member_id
ORDER BY b.title;


-- =====================================================================
-- PART 7: AGGREGATE FUNCTIONS
-- =====================================================================
-- 7.1 COUNT, SUM: titles 15, copies 36, members 12, issued now 8, overdue 5
SELECT (SELECT COUNT(*) FROM Book)                                  AS titles,
       (SELECT SUM(total_copies) FROM Book)                         AS copies,
       (SELECT COUNT(*) FROM Member)                                AS members,
       (SELECT COUNT(*) FROM Issue WHERE status = 'Issued')         AS issued_now,
       (SELECT COUNT(*) FROM Issue WHERE status = 'Issued' AND due_date < CURDATE()) AS overdue;

-- 7.2 AVG, MAX, MIN on book price
SELECT ROUND(AVG(price), 2) AS avg_price, MAX(price) AS max_price, MIN(price) AS min_price FROM Book;

-- 7.3 GROUP BY category: titles and copies. Expected: Computer Science 5 titles, 14 copies
SELECT c.category_name, COUNT(b.book_id) AS titles, SUM(b.total_copies) AS copies
FROM Category c
JOIN Book b ON c.category_id = b.category_id
GROUP BY c.category_id, c.category_name;

-- 7.4 GROUP BY + HAVING: categories with more than 3 titles. Expected: Computer Science
SELECT c.category_name, COUNT(*) AS titles
FROM Category c
JOIN Book b ON c.category_id = b.category_id
GROUP BY c.category_id, c.category_name
HAVING COUNT(*) > 3;

-- 7.5 GROUP BY + HAVING: members with more than one issue record. Expected: 3 members
SELECT m.full_name, COUNT(*) AS books_issued
FROM Member m
JOIN Issue i ON m.member_id = i.member_id
GROUP BY m.member_id, m.full_name
HAVING COUNT(*) > 1;

-- 7.6 SUM: fines by payment status
SELECT paid_status, COUNT(*) AS fines, SUM(amount) AS total_amount FROM Fine GROUP BY paid_status;


-- =====================================================================
-- PART 8: SUBQUERIES
-- =====================================================================
-- 8.1 IN: members who have an overdue book. Expected: 5 members
SELECT member_id, full_name
FROM Member
WHERE member_id IN (SELECT member_id FROM Issue WHERE status = 'Issued' AND due_date < CURDATE());

-- 8.2 NOT EXISTS: books never issued. Expected: 5 rows
SELECT b.book_id, b.title
FROM Book b
WHERE NOT EXISTS (SELECT 1 FROM Issue i WHERE i.book_id = b.book_id);

-- 8.3 Scalar subquery: books priced above the average price. Expected: 8 rows
SELECT title, price FROM Book WHERE price > (SELECT AVG(price) FROM Book) ORDER BY price DESC;

-- 8.4 Correlated subquery: books with no copy left. Expected: Marketing Management
SELECT b.title
FROM Book b
WHERE b.total_copies = (SELECT COUNT(*) FROM Issue i WHERE i.book_id = b.book_id AND i.status = 'Issued');

-- 8.5 Subquery with MAX: the most overdue book
SELECT title, member_name, days_overdue
FROM vw_overdue_books
WHERE days_overdue = (SELECT MAX(days_overdue) FROM vw_overdue_books);


-- =====================================================================
-- PART 9: PROJECT REPORTS
-- =====================================================================
-- 9.1 Library summary. Expected: 15 titles, 36 copies, 12 members, 8 issued, 5 overdue, Rs. 10 unpaid
SELECT (SELECT COUNT(*) FROM Book)                          AS titles,
       (SELECT SUM(total_copies) FROM Book)                 AS copies,
       (SELECT COUNT(*) FROM Member)                        AS members,
       (SELECT COUNT(*) FROM Issue WHERE status = 'Issued') AS issued_now,
       (SELECT COUNT(*) FROM vw_overdue_books)              AS overdue,
       (SELECT IFNULL(SUM(amount), 0) FROM Fine WHERE paid_status = 'Unpaid') AS unpaid_fines;

-- 9.2 Overdue books report. Expected: 5 rows (16, 11, 6, 4, 2 days overdue)
SELECT title, member_name, roll_no, days_overdue, fine_estimate
FROM vw_overdue_books
ORDER BY days_overdue DESC;

-- 9.3 Book availability report (books with no free copy first)
SELECT title, total_copies, issued_copies, available_copies
FROM vw_book_availability
ORDER BY available_copies, title;

-- 9.4 Books currently held by each member
SELECT m.full_name, GROUP_CONCAT(b.title ORDER BY b.title SEPARATOR ', ') AS books_held
FROM Member m
JOIN Issue i ON m.member_id = i.member_id AND i.status = 'Issued'
JOIN Book b  ON i.book_id = b.book_id
GROUP BY m.member_id, m.full_name;

-- 9.5 Unpaid fines with member names. Expected: 1 row (Ananya Rawat, Rs. 10)
SELECT m.full_name, b.title, f.days_late, f.amount
FROM Fine f
JOIN Issue i  ON f.issue_id = i.issue_id
JOIN Member m ON i.member_id = m.member_id
JOIN Book b   ON i.book_id = b.book_id
WHERE f.paid_status = 'Unpaid';


-- =====================================================================
-- PART 10: CRUD OPERATIONS (live demo; these CHANGE the data)
--   Run after Parts 1 to 9. To reset, run Parts 1 to 5 again.
-- =====================================================================
-- CREATE: add a new book and register a new member
INSERT INTO Book (isbn, title, author, publisher, category_id, publish_year, price, total_copies)
VALUES ('LIB-ISBN-016', 'Computer Networks', 'Andrew S. Tanenbaum', 'Pearson', 1, 2011, 650, 2);

INSERT INTO Member (roll_no, full_name, email, phone, course)
VALUES ('UIT25CS006', 'Ishaan Rawat', 'ishaan.rawat@example.com', '9810000013', 'B.Tech CSE');

-- CREATE: issue book 7 (Microelectronic Circuits) to member 10 for 14 days
INSERT INTO Issue (book_id, member_id, issue_date, due_date)
VALUES (7, 10, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 14 DAY));

-- READ: check the availability of book 7 (2 copies, 1 issued)
SELECT title, total_copies, issued_copies, available_copies FROM vw_book_availability WHERE book_id = 7;

-- UPDATE: return the overdue book of issue 8 (the procedure also creates the fine)
CALL sp_return_book(8);
SELECT * FROM Fine ORDER BY fine_id;

-- UPDATE: change a book price and a member phone number
UPDATE Book SET price = 700 WHERE book_id = 4;
UPDATE Member SET phone = '9899999999' WHERE member_id = 3;

-- DELETE: remove the new book (it was never issued)
DELETE FROM Book WHERE isbn = 'LIB-ISBN-016';

-- READ: final check of the issue records
SELECT * FROM Issue ORDER BY issue_id;


-- =====================================================================
-- PART 11: CONSTRAINT TESTS FOR THE VIVA
--   Each statement below FAILS on purpose. They are commented out so the script runs
--   cleanly. To demonstrate one, remove the leading "-- " and run only that statement.
-- =====================================================================
-- (a) UNIQUE: duplicate ISBN
-- INSERT INTO Book (isbn, title, author, publisher, category_id, publish_year, price, total_copies)
-- VALUES ('LIB-ISBN-001', 'Duplicate Book', 'Test Author', 'Test', 1, 2020, 100, 1);

-- (b) Trigger: no copy available (book 13 has 1 copy and it is already issued)
-- INSERT INTO Issue (book_id, member_id, issue_date, due_date)
-- VALUES (13, 10, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 14 DAY));

-- (c) Trigger: inactive member (member 12)
-- INSERT INTO Issue (book_id, member_id, issue_date, due_date)
-- VALUES (9, 12, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 14 DAY));

-- (d) Trigger: limit of 3 books. Member 1 holds 1 book; the first two inserts succeed, the third fails.
-- INSERT INTO Issue (book_id, member_id, issue_date, due_date) VALUES (8, 1, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 14 DAY));
-- INSERT INTO Issue (book_id, member_id, issue_date, due_date) VALUES (9, 1, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 14 DAY));
-- INSERT INTO Issue (book_id, member_id, issue_date, due_date) VALUES (11, 1, CURDATE(), DATE_ADD(CURDATE(), INTERVAL 14 DAY));

-- (e) FOREIGN KEY RESTRICT (referential integrity): book 1 has issue records
-- DELETE FROM Book WHERE book_id = 1;

-- (f) FOREIGN KEY: category 99 does not exist
-- INSERT INTO Book (isbn, title, author, publisher, category_id, publish_year, price, total_copies)
-- VALUES ('LIB-ISBN-099', 'Test Book', 'Test Author', 'Test', 99, 2020, 100, 1);

-- (g) CHECK: due date before issue date
-- INSERT INTO Issue (book_id, member_id, issue_date, due_date)
-- VALUES (9, 10, CURDATE(), DATE_SUB(CURDATE(), INTERVAL 1 DAY));

-- ============================ END OF SCRIPT ============================
