# Verification Plan & Report Management System

Java 17 / Jakarta Servlet-compatible Java EE (Servlet 4, JSP), JDBC, Oracle XE, PL/SQL, Tomcat 9.

## Run
1. Install Java 17, Maven, Oracle XE and Tomcat 9.
2. Run `sql/01_schema.sql`, then `sql/02_packages_triggers.sql`, then `sql/03_seed.sql` in SQL Developer as `VPR` (create user per README SQL first).
3. Set `DB_URL=jdbc:oracle:thin:@localhost:1521/XEPDB1`, `DB_USER=vpr`, `DB_PASSWORD=yourpassword` (or edit `src/main/java/.../DB.java`).
4. `mvn clean package`; deploy `target/vpr.war` to Tomcat 9; open `/vpr/`.

The demo seeded dataset has requirements and linked cases/requests. SQL files include a starter user grant section. Adjust database service name for your XE installation.
