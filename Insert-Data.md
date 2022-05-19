**-- Insert data:**  
INSERT INTO "subjects" ("id", "subject") VALUES  
(1,'Subject 1'),  
(2,'Subject 2'),  
(3,'Subject 3'),  
(4,'Subject 4'),  
(5,'Subject 5') ON CONFLICT DO NOTHING;

INSERT INTO "faculties" ("id", "faculty", "color") VALUES  
(1, 'Faculty 1', '#009EE3'),  
(2, 'Faculty 2', '#941680'),  
(3, 'Faculty 3', '#94C12D') ON CONFLICT DO NOTHING;

**-- Mapping table of subject proportion per faculty in percent (must count 1.00 in total for each subject):**  
INSERT INTO "l_distributions" ("subject_id", "faculty_id", "distribution") VALUES  
(1, 1, 0.25000),  
(1, 2, 0.25000),  
(1, 3, 0.50000),  
(2, 1, 0.10000),  
(2, 2, 0.35000),  
(2, 3, 0.55000),  
(3, 1, 0.20000),  
(3, 2, 0.50000),  
(3, 3, 0.30000),  
(4, 1, 0.12500),  
(4, 2, 0.37500),  
(4, 3, 0.50000),  
(5, 1, 0.35000),  
(5, 2, 0.35000),  
(5, 3, 0.30000) ON CONFLICT DO NOTHING;  