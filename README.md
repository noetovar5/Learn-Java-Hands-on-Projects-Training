# Learn-Java-Hands-on-Projects-Training
5 hands on labs to learn java


Java Enterprise Application Laboratory
Complete Hands-On Training Guide for Noe Tovar

Noe, I recommend organizing this into six separate OneNote sections: one for preparing your laboratory and one for each of your five Java projects.

We will use Azul Zulu OpenJDK, Apache Tomcat 9, Maven, HTML, CSS, and Java Servlets. This approach will help you understand how Java applications actually work before introducing more complex frameworks.

The instructions below assume:

Windows 11 development workstation
Ubuntu Server 24.04 LTS for Linux testing
x64 processors
Local, isolated training environment
PowerShell on Windows and Bash on Linux
Java 17 for initial development
Java 8, 11, 17, 21, and 25 for compatibility experiments

Important: Perform these exercises on personal lab systems, not production enterprise servers.

OneNote Section 1: Prepare Your Java Laboratory
Step 1: Create your OneNote notebook

Create a notebook named:

Java Enterprise Application Engineering Lab

Add these sections:

Laboratory Setup and Configuration
Project 1: Java Runtime Dashboard
Project 2: Application Health Monitor
Project 3: TLS Certificate Monitor
Project 4: Tomcat Administration Dashboard
Project 5: Java Compatibility Laboratory

For every project, document:

Objective
Software requirements
Installation commands
Source code
Deployment procedure
Validation results
Errors encountered
Troubleshooting steps
Lessons learned
Step 2: Download the software

Download the following:

Software	DownloadAzul Zulu JDK	Azul Downloads
Apache Tomcat 9	https://tomcat.apache.org/download-90.cgi
Apache Maven	https://maven.apache.org/download.cgi
IntelliJ IDEA	JetBrains
Visual Studio Code	https://code.visualstudio.com/
Git	https://git-scm.com/downloads

Azul provides Java 8, 11, 17, 21, and 25 builds for Windows and Linux.

For Java, select:

Azul Zulu Builds of OpenJDK.
Your Java version.
Windows.
x86 64-bit.
JDK.
MSI package.

Repeat for all five Java versions.

Step 3: Install Java on Windows

Install Java 17 first.

For this example, assume the installer creates:

C:\Program Files\Zulu\zulu-17

The actual installation directory may contain additional version numbers. Use the directory created by your installer.

Open PowerShell.

Run:

Get-ChildItem "C:\Program Files\Zulu"


Locate the Java 17 installation.

Set the environment variable for your current PowerShell session:

$env:JAVA_HOME = "C:\Program Files\Zulu\zulu-17"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"


Replace the example path with your actual JDK directory.

Verify:

java -version


Then:

javac -version


Expected result:

openjdk version "17.x.x"
javac 17.x.x


The precise patch version will depend on the build installed.

What you learned
JAVA_HOME identifies the Java installation.
java launches the JVM.
javac compiles Java source code.
The Path environment variable determines which executable Windows finds.
Step 4: Install Maven

Download the Maven binary ZIP.

Extract it to a directory such as:

C:\JavaLab\tools\apache-maven-3.10.2


Set Maven's location in PowerShell:

$env:MAVEN_HOME = "C:\JavaLab\tools\apache-maven-3.10.2"
$env:Path = "$env:MAVEN_HOME\bin;$env:Path"


Verify:

mvn -version


Confirm that Maven reports Java 17.

Maven requires a JDK and can be installed by extracting its binary distribution and adding its bin directory to the system path.

These environment variable changes apply only to the current PowerShell session. For future sessions, configure persistent user environment variables or repeat the commands.

Step 5: Install Apache Tomcat

Download the latest supported Tomcat 9 ZIP distribution.

Extract it to:

C:\JavaLab\tomcat9


Your directory should contain:

tomcat9
  bin
  conf
  lib
  logs
  temp
  webapps
  work


Set the Tomcat environment:

$env:CATALINA_HOME = "C:\JavaLab\tomcat9"


Start Tomcat:

& "$env:CATALINA_HOME\bin\startup.bat"


Open your browser:

http://localhost:8080

You should see the Apache Tomcat welcome page.

Tomcat 9 requires Java 8 or later and supports the Java Servlet 4.0 API.

Stop Tomcat
& "$env:CATALINA_HOME\bin\shutdown.bat"

Troubleshooting

If Tomcat does not start:

Confirm JAVA_HOME.
Check whether port 8080 is occupied.
Review Tomcat logs.
Confirm the JDK installation.
Check for errors in the console.

Check port 8080:

Get-NetTCPConnection -LocalPort 8080 -ErrorAction SilentlyContinue


Check the Tomcat logs:

Get-ChildItem "$env:CATALINA_HOME\logs"

OneNote Section 2: Project 1, Java Runtime Dashboard

Objective: Build a working Java web application that displays information about the JVM running it.

Estimated duration: 4–6 hours.

Step 1: Create the project directory

Open PowerShell:

New-Item -ItemType Directory -Force C:\JavaLab\projects\runtime-dashboard


Navigate into the directory:

cd C:\JavaLab\projects\runtime-dashboard


Create the Java source directory:

New-Item -ItemType Directory -Force src\main\java\com\tovar\lab


Create the web application directory:

New-Item -ItemType Directory -Force src\main\webapp

Step 2: Create the Maven configuration

Create a file named:

pom.xml

Paste:

<project xmlns="http://maven.apache.org/POM/4.0.0"
 xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
 https://maven.apache.org/xsd/maven-4.0.0.xsd">

 <modelVersion>4.0.0</modelVersion>

 <groupId>com.tovar.lab</groupId>
 <artifactId>runtime-dashboard</artifactId>
 <version>1.0</version>
 <packaging>war</packaging>

 <properties>
  <maven.compiler.source>8</maven.compiler.source>
  <maven.compiler.target>8</maven.compiler.target>
  <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
 </properties>

 <dependencies>
  <dependency>
   <groupId>javax.servlet</groupId>
   <artifactId>javax.servlet-api</artifactId>
   <version>4.0.1</version>
   <scope>provided</scope>
  </dependency>
 </dependencies>

 <build>
  <finalName>runtime-dashboard</finalName>
  <plugins>
   <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.13.0</version>
   </plugin>
   <plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-war-plugin</artifactId>
    <version>3.4.0</version>
   </plugin>
  </plugins>
 </build>
</project>

Why this file matters

Maven uses pom.xml to identify:

The project name
Dependencies
Java compilation settings
Build plugins
WAR packaging instructions

Setting the compiler target to Java 8 allows us to investigate compatibility across multiple JVM versions.

It does not guarantee that every dependency or API is compatible.

Step 3: Create your first Java Servlet

Create:

src\main\java\com\tovar\lab\RuntimeServlet.java


Paste:

package com.tovar.lab;

import java.io.IOException;
import java.io.PrintWriter;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/runtime")
public class RuntimeServlet extends HttpServlet {

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response)
            throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        Runtime runtime = Runtime.getRuntime();

        long total = runtime.totalMemory();
        long free = runtime.freeMemory();
        long used = total - free;

        PrintWriter out = response.getWriter();

        out.println("<html><head><title>Java Runtime Lab</title></head>");
        out.println("<body style='font-family:Arial;padding:30px'>");

        out.println("<h1>Java Runtime Dashboard</h1>");

        out.println("<h3>Java Information</h3>");

        out.println("<p>Java Version: "
                + System.getProperty("java.version") + "</p>");

        out.println("<p>Java Vendor: "
                + System.getProperty("java.vendor") + "</p>");

        out.println("<p>Operating System: "
                + System.getProperty("os.name") + "</p>");

        out.println("<p>OS Architecture: "
                + System.getProperty("os.arch") + "</p>");

        out.println("<p>Available Processors: "
                + runtime.availableProcessors() + "</p>");

        out.println("<h3>JVM Memory</h3>");

        out.println("<p>Allocated Heap: "
                + total / 1024 / 1024 + " MB</p>");

        out.println("<p>Used Heap: "
                + used / 1024 / 1024 + " MB</p>");

        out.println("<p>Maximum Heap: "
                + runtime.maxMemory() / 1024 / 1024 + " MB</p>");

        out.println("</body></html>");
    }
}

Step 4: Build the application

Run:

mvn clean package


Expected output:

BUILD SUCCESS


Maven creates:

target\runtime-dashboard.war


If Maven reports that it cannot resolve dependencies, verify internet connectivity and access to Maven Central. The first build requires dependency downloads.

Step 5: Deploy to Tomcat

Ensure Tomcat is running.

Copy the WAR file:

Copy-Item `
  target\runtime-dashboard.war `
  C:\JavaLab\tomcat9\webapps\


Wait for Tomcat to deploy the application.

Open:

http://localhost:8080/runtime-dashboard/runtime

Expected result

Your browser displays:

Java version
Java vendor
Operating system
Processor count
JVM memory information
Step 6: Perform Java version experiments

Stop Tomcat.

Change JAVA_HOME to your installed Java 11 directory.

Start Tomcat again.

Open the dashboard.

Record the displayed version.

Repeat using Java 8, 17, 21, and 25.

Important: Verify Tomcat compatibility and patch-level support before running each newer JVM. Use a current patched Tomcat 9 installation and record any failures.

Documentation exercise

Create this table in OneNote:

Java	Starts?	Memory	Errors8			
11			
17			
21			
25			
Completion criteria
 Java source compiles.
 Maven builds the WAR.
 Tomcat deploys the application.
 Browser displays JVM information.
 Java 17 test is successful.
 Other Java versions have been tested and documented.
OneNote Section 3: Project 2, Application Health Monitor

Objective: Build a Java application that checks HTTP endpoints and reports availability.

Estimated duration: 5–7 hours.

This project introduces Java networking, HTTP responses, exception handling, and monitoring.

Step 1: Create a new Maven project

Create:

C:\JavaLab\projects\health-monitor


Use the same directory structure as Project 1.

Copy Project 1's pom.xml.

Change:

<artifactId>runtime-dashboard</artifactId>


To:

<artifactId>health-monitor</artifactId>


Also change:

<finalName>runtime-dashboard</finalName>


To:

<finalName>health-monitor</finalName>

Step 2: Create HealthServlet.java

Create:

src\main\java\com\tovar\lab\HealthServlet.java


Paste:

package com.tovar.lab;

import java.io.IOException;
import java.io.PrintWriter;
import java.net.HttpURLConnection;
import java.net.URL;

import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/health")
public class HealthServlet extends HttpServlet {

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response)
            throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        PrintWriter out = response.getWriter();

        // Fixed local endpoint for a safe introductory lab.
        String target = "http://127.0.0.1:8080/";

        out.println("<html><body style='font-family:Arial;padding:30px'>");
        out.println("<h1>Application Health Monitor</h1>");

        HttpURLConnection connection = null;

        try {

            URL url = new URL(target);

            connection = (HttpURLConnection) url.openConnection();

            connection.setRequestMethod("GET");
            connection.setConnectTimeout(5000);
            connection.setReadTimeout(5000);
            connection.setInstanceFollowRedirects(false);

            long start = System.nanoTime();

            int status = connection.getResponseCode();

            long elapsed =
                (System.nanoTime() - start) / 1000000;

            out.println("<p>Target: Local Tomcat</p>");
            out.println("<p>HTTP Status: " + status + "</p>");
            out.println("<p>Response Time: " + elapsed + " ms</p>");

            if (status >= 200 && status < 400) {
                out.println("<h2 style='color:green'>Reachable</h2>");
            } else {
                out.println("<h2 style='color:red'>HTTP Error</h2>");
            }

        } catch (Exception ex) {

            out.println("<h2 style='color:red'>Unavailable</h2>");
            out.println("<p>Connection failed. Check Tomcat logs.</p>");

            getServletContext().log("Health check failed", ex);

        } finally {

            if (connection != null) {
                connection.disconnect();
            }
        }

        out.println("</body></html>");
    }
}

Step 3: Build the application
cd C:\JavaLab\projects\health-monitor
mvn clean package

Step 4: Deploy
Copy-Item `
  target\health-monitor.war `
  C:\JavaLab\tomcat9\webapps\

Step 5: Test

Open:

http://localhost:8080/health-monitor/health

The application should report the HTTP status of your local Tomcat instance.

Step 6: Create a failure test

In HealthServlet.java, change:

String target = "http://127.0.0.1:8080/";


To:

String target = "http://127.0.0.1:65534/";


Rebuild:

mvn clean package


Redeploy the updated WAR.

Refresh the browser.

You should see an unavailable result if nothing is listening on port 65534.

What you learned
How Java opens HTTP connections
How HTTP status codes work
How to measure response times
How connection timeouts behave
How to handle failures without crashing the application
Next development exercises

After completing the basic application:

Add a list of approved application URLs.
Monitor multiple endpoints.
Save results to a database.
Display monitoring history.
Add scheduled checks.

Keep monitored destinations on an explicit allowlist. Do not turn this lab into an unrestricted URL-request service.

OneNote Section 4: Project 3, TLS Certificate Monitor

Objective: Build a Java application that retrieves TLS certificate information from an HTTPS endpoint.

Estimated duration: 6–8 hours.

This is particularly relevant to your AppViewX and certificate management experience.

Step 1: Create the project

Create:

C:\JavaLab\projects\certificate-monitor


Copy the Maven structure from Project 1.

Update the artifact ID and final name to:

certificate-monitor

Step 2: Create CertificateServlet.java

Create:

src\main\java\com\tovar\lab\CertificateServlet.java


Paste:

package com.tovar.lab;

import java.io.IOException;
import java.io.PrintWriter;
import java.net.URL;
import java.security.cert.Certificate;
import java.security.cert.X509Certificate;
import java.time.temporal.ChronoUnit;

import javax.net.ssl.HttpsURLConnection;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/certificate")
public class CertificateServlet extends HttpServlet {

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response)
            throws IOException {

        response.setContentType("text/html;charset=UTF-8");

        PrintWriter out = response.getWriter();

        out.println("<html><body style='font-family:Arial;padding:30px'>");
        out.println("<h1>TLS Certificate Monitor</h1>");

        HttpsURLConnection connection = null;

        try {

            URL url = new URL("https://www.example.com");

            connection = (HttpsURLConnection) url.openConnection();

            connection.setConnectTimeout(5000);
            connection.setReadTimeout(5000);

            connection.connect();

            Certificate[] certificates =
                connection.getServerCertificates();

            X509Certificate certificate =
                (X509Certificate) certificates[0];

            long daysRemaining = ChronoUnit.DAYS.between(
                java.time.LocalDate.now(),
                certificate.getNotAfter()
                    .toInstant()
                    .atZone(java.time.ZoneId.systemDefault())
                    .toLocalDate()
            );

            out.println("<p>Subject: "
                + escape(certificate.getSubjectX500Principal().getName())
                + "</p>");

            out.println("<p>Issuer: "
                + escape(certificate.getIssuerX500Principal().getName())
                + "</p>");

            out.println("<p>Expiration: "
                + certificate.getNotAfter() + "</p>");

            out.println("<p>Days Remaining: "
                + daysRemaining + "</p>");

        } catch (Exception ex) {

            out.println("<p>Certificate inspection failed.</p>");

            getServletContext().log(
                "Certificate inspection error", ex);

        } finally {

            if (connection != null) {
                connection.disconnect();
            }
        }

        out.println("</body></html>");
    }

    private String escape(String value) {
        return value.replace("&", "&amp;")
                    .replace("<", "&lt;")
                    .replace(">", "&gt;")
                    .replace("\"", "&quot;")
                    .replace("'", "&#39;");
    }
}

Step 3: Build
cd C:\JavaLab\projects\certificate-monitor
mvn clean package

Step 4: Deploy
Copy-Item `
  target\certificate-monitor.war `
  C:\JavaLab\tomcat9\webapps\

Step 5: Test

Open:

http://localhost:8080/certificate-monitor/certificate

The application should display the certificate information for www.example.com, assuming the endpoint is reachable and its certificate is trusted by the running JVM.

Step 6: Compare with Java keytool

Run:

keytool -printcert -sslserver www.example.com:443


Compare:

Certificate subject
Issuer
Expiration date
Certificate chain

Java's keytool supports inspecting certificates and managing Java keystores.

Troubleshooting exercise

If Java reports:

PKIX path building failed


Investigate:

The server's certificate chain.
Whether an intermediate certificate is missing.
The JVM truststore.
Whether the certificate authority is trusted.
TLS interception or proxy configuration.

Do not disable certificate validation to make the test succeed.

Completion criteria
 Application builds.
 Certificate information displays.
 Expiration calculation works.
 Keytool output is compared.
 Certificate validation failures are documented.
OneNote Section 5: Project 4, Tomcat Administration Dashboard

Objective: Create a Java web application that displays information about applications deployed to Tomcat.

Estimated duration: 6–8 hours.

For the initial lab, the dashboard will be read-only.

Step 1: Configure a Tomcat Manager account

Stop Tomcat.

Open:

C:\JavaLab\tomcat9\conf\tomcat-users.xml


Inside the existing <tomcat-users> element, add:

<role rolename="manager-script"/>

<user username="labmonitor"
      password="REPLACE_WITH_A_UNIQUE_STRONG_PASSWORD"
      roles="manager-script"/>


Replace the placeholder with a strong password.

Do not create a second <tomcat-users> root element.

Save the file.

Restart Tomcat.

Tomcat's Manager text interface supports listing deployed applications and inspecting JVM information. It uses the manager-script role.

Step 2: Verify Manager access

In PowerShell:

curl.exe --user labmonitor `
  http://127.0.0.1:8080/manager/text/list


Enter the password when prompted, if supported by your curl build.

Alternatively, use an interactive credential prompt in your Java application later.

Expected response begins with:

OK - Listed applications


You should see deployed application context paths.

If access fails:

Verify the username.
Verify the password.
Confirm the manager-script role.
Confirm the Manager application is installed.
Check the Manager application's access restrictions.

Keep the Manager interface restricted to localhost.

Step 3: Create the project

Create:

C:\JavaLab\projects\tomcat-dashboard


Copy the Maven structure from Project 1.

Update the artifact ID and final name.

Step 4: Create TomcatServlet.java

Create:

src\main\java\com\tovar\lab\TomcatServlet.java


Paste:

package com.tovar.lab;

import java.io.IOException;
import java.io.PrintWriter;
import java.net.HttpURLConnection;
import java.net.URL;
import java.nio.charset.StandardCharsets;
import java.util.Base64;
import java.util.Scanner;

import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/tomcat")
public class TomcatServlet extends HttpServlet {

    @Override
    protected void doGet(
            HttpServletRequest request,
            HttpServletResponse response)
            throws IOException {

        response.setContentType("text/plain;charset=UTF-8");

        PrintWriter out = response.getWriter();

        String username = System.getenv("LAB_MANAGER_USER");
        String password = System.getenv("LAB_MANAGER_PASSWORD");

        if (username == null || password == null) {
            response.setStatus(503);
            out.println("Manager credentials are not configured.");
            return;
        }

        HttpURLConnection connection = null;

        try {

            URL url = new URL(
                "http://127.0.0.1:8080/manager/text/list");

            connection =
                (HttpURLConnection) url.openConnection();

            String credentials = username + ":" + password;

            String encoded = Base64.getEncoder().encodeToString(
                credentials.getBytes(StandardCharsets.UTF_8));

            connection.setRequestProperty(
                "Authorization", "Basic " + encoded);

            connection.setConnectTimeout(5000);
            connection.setReadTimeout(5000);

            int status = connection.getResponseCode();

            if (status != 200) {
                response.setStatus(502);
                out.println("Tomcat Manager returned HTTP " + status);
                return;
            }

            try (Scanner scanner = new Scanner(
                    connection.getInputStream(), "UTF-8")) {

                while (scanner.hasNextLine()) {
                    out.println(scanner.nextLine());
                }
            }

        } catch (Exception ex) {

            response.setStatus(502);
            out.println("Unable to retrieve Tomcat applications.");

            getServletContext().log(
                "Tomcat Manager request failed", ex);

        } finally {

            if (connection != null) {
                connection.disconnect();
            }
        }
    }
}

Step 5: Configure credentials

Before starting Tomcat, configure the credentials in the same PowerShell session:

$env:LAB_MANAGER_USER = "labmonitor"
$env:LAB_MANAGER_PASSWORD = Read-Host "Enter Tomcat Manager password"


For this isolated exercise, Tomcat inherits these environment variables when launched from that session.

For a real deployment, use a proper secrets-management mechanism instead.

Step 6: Build
cd C:\JavaLab\projects\tomcat-dashboard
mvn clean package

Step 7: Deploy
Copy-Item `
  target\tomcat-dashboard.war `
  C:\JavaLab\tomcat9\webapps\


Open:

http://localhost:8080/tomcat-dashboard/tomcat

You should see the list of applications returned by Tomcat Manager.

What you learned
Tomcat Manager authentication
Application deployment status
HTTP Basic authentication
Java HTTP requests
Java environment variables
Administrative API access
Security note

This introductory endpoint is not itself authenticated. Keep Tomcat bound to loopback and do not expose the dashboard to other systems.

The next iteration should add application authentication and authorization before any broader access is allowed.

OneNote Section 6: Project 5, Java Compatibility Laboratory

Objective: Understand how Java versions affect compiled applications and runtime behavior.

Estimated duration: 8–10 hours.

This is where the previous four projects come together.

Step 1: Create your baseline

Use Project 1's Runtime Dashboard.

Confirm it works with Java 17.

Save the working WAR:

New-Item -ItemType Directory -Force C:\JavaLab\baseline

Copy-Item `
  C:\JavaLab\projects\runtime-dashboard\target\runtime-dashboard.war `
  C:\JavaLab\baseline\

Step 2: Record Java 17 results

Start Tomcat with Java 17.

Record:

java -version

javac -version

mvn -version


Open the Runtime Dashboard.

Record:

JVM version
Operating system
Allocated heap
Used heap
Maximum heap
Application startup result
Step 3: Stop Tomcat
& "C:\JavaLab\tomcat9\bin\shutdown.bat"


Wait until Tomcat has stopped.

Confirm port 8080 is no longer listening.

Step 4: Switch to Java 11

Update the current session's Java environment:

$env:JAVA_HOME = "C:\Program Files\Zulu\zulu-11"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"


Replace the path with your installed Java 11 directory.

Verify:

java -version


Start Tomcat.

Open the Runtime Dashboard.

Record the results.

Step 5: Repeat for every version

Repeat the procedure using:

Java 8
Java 11
Java 17
Java 21
Java 25

Use the same WAR for each test.

This is important because you want to isolate the effect of changing the runtime.

Step 6: Understand Java bytecode compatibility

Java source code is compiled into bytecode.

The JVM executes that bytecode.

Different Java releases support different class-file versions.

Java Version	Class File Major VersionJava 8	52
Java 11	55
Java 17	61
Java 21	65
Java 25	69

A newer JVM generally supports older class files, subject to application and dependency compatibility.

An older JVM cannot execute class files requiring a newer Java release.

Step 7: Inspect your compiled Java class

Navigate to:

cd C:\JavaLab\projects\runtime-dashboard


Run:

javap -verbose target\classes\com\tovar\lab\RuntimeServlet.class


Look for:

major version: 52


This indicates Java 8-compatible class-file output.

Step 8: Compile for Java 17

Open pom.xml.

Change:

<maven.compiler.source>8</maven.compiler.source>
<maven.compiler.target>8</maven.compiler.target>


To:

<maven.compiler.source>17</maven.compiler.source>
<maven.compiler.target>17</maven.compiler.target>


Build using JDK 17:

mvn clean package


Inspect the class again:

javap -verbose target\classes\com\tovar\lab\RuntimeServlet.class


Expected:

major version: 61

Step 9: Test the Java 17 build on Java 8

Stop Tomcat.

Configure Tomcat to use Java 8.

Deploy the Java 17-compiled WAR.

Start Tomcat.

The application should fail to load because Java 8 cannot execute Java 17 class files.

A typical error is:

java.lang.UnsupportedClassVersionError


This is an intentional failure.

Document the exact error in OneNote.

Step 10: Restore your working application

Stop Tomcat.

Switch back to Java 17.

Restore the original Java 8-compatible WAR from:

C:\JavaLab\baseline


Start Tomcat.

Verify the application works.

Final compatibility worksheet
Test	Java 8	Java 11	Java 17	Java 21	Java 25JVM starts					
Tomcat starts					
Application deploys					
Dashboard loads					
Health monitor works					
Certificate monitor works					
Errors observed					
Linux Deployment Laboratory

Once the Windows exercises work, repeat deployment on Ubuntu.

Step 1: Prepare Ubuntu

Open a terminal:

sudo apt update


Install utilities:

sudo apt install -y curl unzip wget tar

Step 2: Install Java

For the initial Linux test, install OpenJDK 17:

sudo apt install -y openjdk-17-jdk


Verify:

java -version

javac -version


This installs Ubuntu's OpenJDK distribution, not Azul Zulu.

For direct vendor-to-vendor comparisons, install the equivalent Azul Zulu build using Azul's official Linux installation instructions.

Step 3: Install Maven
sudo apt install -y maven


Verify:

mvn -version

Step 4: Install Tomcat 9 manually

Download the current Tomcat 9 Linux archive from the official Tomcat website.

Create the installation directory:

sudo mkdir -p /opt/tomcat9


Assuming the downloaded archive is in your home directory:

sudo tar -xzf ~/apache-tomcat-9*.tar.gz \
  -C /opt/tomcat9 \
  --strip-components=1


Give the startup scripts executable permissions:

sudo chmod +x /opt/tomcat9/bin/*.sh


For this initial isolated lab, start Tomcat manually:

sudo /opt/tomcat9/bin/startup.sh


Note: This is a simplified lab startup procedure. For a persistent Linux service, create a dedicated non-root Tomcat user, configure permissions, and use systemd.

Step 5: Deploy your application

Copy the WAR from your Windows development workstation to Ubuntu using your preferred secure file-transfer method.

Once the file is on Ubuntu, copy it into Tomcat's deployment directory:

sudo cp runtime-dashboard.war /opt/tomcat9/webapps/


Test locally:

curl http://127.0.0.1:8080/runtime-dashboard/runtime


The output should contain HTML showing the Linux JVM information.

Step 6: Review Linux logs
ls -l /opt/tomcat9/logs/


For console output:

sudo tail -n 100 /opt/tomcat9/logs/catalina.out

Step 7: Compare Windows and Linux

Record:

Metric	Windows	LinuxJava version		
Java vendor		
Tomcat version		
Application startup		
Memory usage		
Errors		
Troubleshooting Reference for All Five Projects
Problem	Likely Cause	First Checkjava not recognized	Incorrect PATH	java -version
javac not recognized	JDK missing or PATH incorrect	javac -version
Maven build failure	Dependencies or compiler configuration	Maven error output
HTTP 404	Incorrect URL or failed deployment	Tomcat logs
HTTP 500	Application exception	Tomcat application logs
Port 8080 unavailable	Port already occupied	Listening ports
UnsupportedClassVersionError	Bytecode requires newer Java	javap -verbose
ClassNotFoundException	Missing dependency	WAR contents and logs
NoClassDefFoundError	Missing or incompatible class	Dependency versions
PKIX path building failed	Certificate trust validation problem	Certificate chain and truststore
Tomcat Manager HTTP 401	Authentication failure	Credentials
Tomcat Manager HTTP 403	Authorization or access restriction	Roles and access configuration
Your OneNote Documentation Template

Copy this template into each project section.

Project Name

Objective:

Date Started:

Date Completed:

Operating System:

Java Version:

Tomcat Version:

Maven Version:

1. Prerequisites
 Java installed
 Maven installed
 Tomcat installed
 Project directory created
2. Development
 Source code created
 Dependencies configured
 Application compiled
 WAR generated
3. Deployment
 Tomcat started
 WAR deployed
 Application URL tested
4. Validation

Expected Result:

Actual Result:

Errors Encountered:

Resolution:

5. What I Learned

Java concepts:

Tomcat concepts:

Operating system concepts:

Troubleshooting techniques:

6. Improvements for the Next Version
Important next steps

This gives you a working foundation for all five projects, including starter source code, build instructions, deployment, and validation exercises.

There are three important refinements before treating this as a complete, production-quality engineering curriculum:

Security: Add authentication to administrative dashboards, avoid exposing Tomcat Manager, and run Linux services under dedicated non-root accounts.
Automation: Add repeatable Maven tests, deployment scripts, and configuration management.
Application design: Enhance the starter applications with databases, scheduled monitoring, dashboards, and automated reporting.

I recommend completing Project 1 on Windows and Linux before proceeding to Project 2. That first project establishes the build, deployment, and JVM troubleshooting skills needed for everything that follows.

The most valuable habit throughout this laboratory will be to record not only what worked, but also why it worked, what failed, and how you diagnosed the failure. That is the difference between simply deploying Java applications and developing the engineering skills to support them confidently.
