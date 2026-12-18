-- ==========================================
-- NGO COMMUNITY HEALTH & NUTRITION ANALYSIS
-- ==========================================

-- 1. Database Setup
CREATE TABLE clinics (
    clinic_id INT PRIMARY KEY,
    clinic_name TEXT,
    sub_county TEXT
);

CREATE TABLE child_screenings (
    screening_id INT PRIMARY KEY,
    clinic_id INT,
    child_age_months INT,
    muac_cm DECIMAL(4,1),
    vaccinated TEXT,
    visit_date DATE
);

INSERT INTO clinics VALUES
(1, 'Tala Outreach Clinic', 'Matungulu'),
(2, 'Malaa Health Post', 'Matungulu'),
(3, 'Kangundo Mobile Unit', 'Kangundo'),
(4, 'Nguluni Community Clinic', 'Matungulu'),
(5, 'Kathiani Rural Center', 'Kathiani');

INSERT INTO child_screenings VALUES
(101, 1, 14, 11.2, 'Yes', '2026-11-05'),
(102, 1, 24, 13.8, 'Yes', '2026-11-06'),
(103, 2, 9,  12.1, 'No',  '2026-11-07'),
(104, 2, 36, 14.2, 'Yes', '2026-11-08'),
(105, 3, 18, 10.9, 'No',  '2026-11-10'),
(106, 3, 29, 12.4, 'Yes', '2026-11-11'),
(107, 4, 12, 13.5, 'Yes', '2026-11-12'),
(108, 4, 42, 11.4, 'No',  '2026-11-14'),
(109, 1, 16, 12.0, 'Yes', '2026-11-15'),
(110, 3, 21, 14.0, 'Yes', '2026-11-16');

-- 2. Categorize Nutrition Status using LEFT JOIN & CASE WHEN
SELECT 
    c.clinic_name,
    c.sub_county,
    s.muac_cm,
    CASE 
        WHEN s.muac_cm < 11.5 THEN 'Severe Malnutrition'
        WHEN s.muac_cm BETWEEN 11.5 AND 12.5 THEN 'Moderate Risk'
        WHEN s.muac_cm > 12.5 THEN 'Healthy'
        ELSE 'No Screenings Yet'
    END AS nutrition_status
FROM clinics c
LEFT JOIN child_screenings s 
    ON c.clinic_id = s.clinic_id;

-- 3. Summarize Cases by Sub-County using a CTE (WITH clause)
WITH categorized_data AS (
    SELECT 
        c.clinic_name,
        c.sub_county,
        CASE 
            WHEN s.muac_cm < 11.5 THEN 'Severe Malnutrition'
            WHEN s.muac_cm BETWEEN 11.5 AND 12.5 THEN 'Moderate Risk'
            WHEN s.muac_cm > 12.5 THEN 'Healthy'
            ELSE 'No Screenings Yet'
        END AS nutrition_status
    FROM clinics c
    LEFT JOIN child_screenings s 
        ON c.clinic_id = s.clinic_id
)
SELECT 
    sub_county,
    nutrition_status,
    COUNT(*) AS total_cases
FROM categorized_data
GROUP BY sub_county, nutrition_status;

-- 4. Prioritize Top Urgent Case per Sub-County using Window Functions
WITH ranked_cases AS (
    SELECT 
        c.sub_county,
        c.clinic_name,
        s.screening_id,
        s.muac_cm,
        RANK() OVER (
            PARTITION BY c.sub_county 
            ORDER BY s.muac_cm ASC
        ) AS priority_rank
    FROM clinics c
    INNER JOIN child_screenings s 
        ON c.clinic_id = s.clinic_id
)
SELECT *
FROM ranked_cases
WHERE priority_rank = 1;
