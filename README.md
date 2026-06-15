Step-by-Step Guide (Very Simple)
You already finished database import. Follow these steps in order.

PART A — Keep database running (every time)
Step 1. Open XAMPP Control Panel

Step 2. Click Start on MySQL
Wait until it shows Running (green).

Step 3. Check database exists (one time check):

Open browser: http://localhost/phpmyadmin
Left side: click ems_db
You should see tables users and employees
(You already imported — good.)
PART B — Install Maven (one time only)
Maven builds your project into a .war file for Tomcat.

Step 4. Press Windows key, type PowerShell, open it.

Step 5. Copy and paste this line, press Enter:

winget install Apache.Maven --accept-package-agreements --accept-source-agreements
Step 6. When finished, close PowerShell and open a new PowerShell window.

Step 7. Test Maven — paste and press Enter:

mvn -version
If you see version info (e.g. Apache Maven 3.x), Maven is ready.

PART C — Build the project (one time, or after code changes)
Step 8. In PowerShell, paste these lines one by one:

cd C:\Users\mishr\employee-management-system
mvn clean package
Step 9. Wait until you see BUILD SUCCESS

Step 10. Your WAR file is here:

C:\Users\mishr\employee-management-system\target\employee-management-system.war
PART D — Deploy on Tomcat (every time you reb
