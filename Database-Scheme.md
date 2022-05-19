**-- Drop scheme:**  
DROP TABLE IF EXISTS "subjects" CASCADE;  
DROP TABLE IF EXISTS "faculties" CASCADE;  
DROP TABLE IF EXISTS "l_distributions" CASCADE;

**-- Create scheme:**  
CREATE TABLE "subjects" ("id" SERIAL PRIMARY KEY, "subject" VARCHAR(255) UNIQUE NOT NULL);  
CREATE TABLE "faculties" ("id" SERIAL PRIMARY KEY, "faculty" VARCHAR(255) UNIQUE NOT NULL, "color" VARCHAR(7) UNIQUE NOT NULL);  
CREATE TABLE "l_distributions" ("subject_id" INTEGER NOT NULL REFERENCES "subjects"("id"), "faculty_id" INTEGER NOT NULL REFERENCES "faculties"("id"), "distribution" NUMERIC(9, 8) NOT NULL, PRIMARY KEY ("subject_id", "faculty_id"));

**-- Set ownerships:**  
ALTER DATABASE "<your database>" OWNER TO "<your database user>";  
ALTER SCHEMA "public" OWNER TO "<your database user>";  
ALTER TABLE "subjects" OWNER TO "<your database user>";  
ALTER TABLE "faculties" OWNER TO "<your database user>";  
ALTER TABLE "l_distributions" OWNER TO "<your database user>";  