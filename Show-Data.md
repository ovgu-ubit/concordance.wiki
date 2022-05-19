**-- Show distributions:**  
SELECT "faculties"."faculty" AS "faculty", "subjects"."subject" AS "subject", "l_distributions"."distribution" AS "distribution" FROM "l_distributions"  
INNER JOIN "faculties" ON "l_distributions"."faculty_id" = "faculties"."id"  
INNER JOIN "subjects" ON "l_distributions"."subject_id" = "subjects"."id"  
ORDER BY "faculties"."faculty", "subjects"."subject", "l_distributions"."distribution"

**-- Show colors:**  
SELECT "faculties"."faculty" AS "faculty", "faculties"."color" AS "color" FROM "faculties"  
ORDER BY "faculties"."id"  