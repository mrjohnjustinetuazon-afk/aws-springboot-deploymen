# AWS Spring Boot Deployment

**John Justine Tuazon**

I worked on deploying a course management app using Spring Boot, AWS Elastic Beanstalk, and MySQL.

## What I did

1. I created the `jjdb` database in MySQL Workbench.
2. I opened the project in Eclipse and set the database connection in `application.properties`.
3. I fixed the XML errors in `pom.xml` and updated the Maven project.
4. I ran `clean package -DskipTests`. Maven reported BUILD SUCCESS and created `simple-web.jar`. The build skipped test execution.
5. I checked that the RDS MySQL instance was Available.
6. I uploaded the JAR to Elastic Beanstalk and checked that the environment showed OK health.
7. I ran `SELECT * FROM course;` in Workbench to check the saved records.

## Environment settings

- Environment type: Single instance
- Environment tier: Web server environment
- Platform: Corretto 25 on Amazon Linux 2023
- Server port: 5000

The infrastructure settings show on-demand instances, x86_64 architecture, and t3.micro and t3.small as the listed instance types.

## Deployment evidence

- [Elastic Beanstalk](beanstalk-health.png) shows a successful update and OK health.
- [Beanstalk configuration](beanstalk-configuration.png) shows the Single instance environment type.
- [Beanstalk infrastructure](beanstalk-infrastructure.png) shows the compute and scaling settings.
- [Amazon RDS](rds-database.png) shows the MySQL instance as Available.
- [Maven](maven-build.png) shows BUILD SUCCESS. Test execution was skipped.
- [MySQL Workbench](mysql-record.png) shows the course query results.

## Tools

AWS Elastic Beanstalk, Amazon RDS, MySQL Workbench, Eclipse, Spring Boot, Java, and Maven.

## Project report

[Download the deployment report](aws-spring-boot-deployment-guide.pdf)

The RDS and Beanstalk screenshots show different AWS regions. I have not verified that the Beanstalk environment connects to the specific RDS instance shown here.
