# AWS Spring Boot Deployment with RDS MySQL

**Deployment and documentation by JOHN JUSTINE TUAZON**

## Project description

I worked on deploying a Spring Boot course management application using AWS Elastic Beanstalk and Amazon RDS for MySQL. My work focused on database setup, Maven packaging, deployment configuration, troubleshooting, and checking the resulting environment.

## My responsibilities

- Prepared the MySQL database and inspected course records using MySQL Workbench.
- Configured the Spring Boot application for database access.
- Resolved Maven POM structure and dependency errors in Eclipse.
- Built the executable JAR with Maven.
- Uploaded the application to Elastic Beanstalk and reviewed environment health.
- Documented the deployment steps and captured the screenshots below.

## Tools used

AWS Elastic Beanstalk, Amazon RDS for MySQL, Spring Boot, Java, Apache Maven, Eclipse IDE, and MySQL Workbench.

## Deployment process

### 1. Prepare the database

I created the `jjdb` schema and inspected the `course` table in MySQL Workbench. I used the following query to verify the stored records.

```sql
USE jjdb;
SELECT * FROM course;
```

### 2. Configure the application

I opened the Maven project in Eclipse and reviewed `application.properties` for the database URL, username, password, and server port. For a public repository, use environment variables or a secret manager for credentials.

### 3. Resolve Maven errors

I corrected the XML structure in `pom.xml`, including the closing `</project>` tag, and used Maven → Update Project in Eclipse. I checked the Problems tab and Maven console after refreshing dependencies.

### 4. Build the JAR

I ran Maven with `clean package -DskipTests`. The console reported **BUILD SUCCESS** and the Spring Boot repackage step produced `target/simple-web.jar`. Test execution was skipped for this build.

### 5. Review Amazon RDS

I checked the MySQL database in the RDS console and confirmed that its status was **Available**. For a deployment, the application must have network access to the database through the appropriate security groups and VPC configuration.

### 6. Deploy to Elastic Beanstalk

I used **Upload and deploy** in the Beanstalk environment for the JAR and reviewed the environment update message and health status. The environment screenshot shows a successful update and **Health: Ok**.

### 7. Verify the results

I checked the course query results in Workbench and reviewed the Beanstalk health overview. The screenshots show the individual checks. The RDS screenshot is in `us-east-1` and the Beanstalk screenshot is in `ap-southeast-2`; confirm the configured database endpoint and network path before treating them as a verified connection between those two environments.

## Screenshots

### Elastic Beanstalk

![Elastic Beanstalk successful update and OK health](screenshots/beanstalk-health.png)

### Amazon RDS

![RDS MySQL instance available](screenshots/rds-database.png)

### Maven build

![Eclipse Maven build success](screenshots/maven-build.png)

### MySQL Workbench

![Course records returned by MySQL](screenshots/mysql-record.png)

## Troubleshooting notes

| Issue | Action |
| --- | --- |
| Non-readable POM | Check XML tags, save the file, and update the Maven project. |
| Unresolved Spring imports | Check the Java version and Maven dependency downloads. |
| Port already in use | Identify the local process and stop the previous application run if it is yours. |
| Database connection failure | Check the endpoint, credentials, database status, security groups, and network path. |
| Unhealthy deployment | Review Beanstalk events, application logs, and the configured port. |

## Documentation

The [deployment report](docs/aws-spring-boot-deployment-guide.pdf) summarizes the process and includes the supplied screenshots.

## Security

Keep database passwords and AWS access keys out of Git. The included screenshots are original and may show account identifiers, environment details, or SQL history. Review them before making the repository public. AWS resources may incur charges.
