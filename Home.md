# Spring MVC Framework를 활용한 수강 조회/신청 웹 프로그램

한성대학교 웹서버프로그래밍 과제


## 초기 설정 (pom.xml)

롬복 등록

 <dependency>
	 <groupId>org.projectlombok</groupId>
  	 <artifactId>lombok</artifactId>
	 <version>1.16.16</version>
 	 <scope>provided</scope>
 </dependency>

spring jdbc 등록

<dependency>
	<groupId>org.springframework</groupId>
	<artifactId>spring-jdbc</artifactId>
	<version>${org.springframework-version}</version>
</dependency>

commons dbcp2 등록

<dependency>
	<groupId>org.apache.commons</groupId>
	<artifactId>commons-dbcp2</artifactId>
	<version>2.1.1</version>
</dependency>

mysql connector 등록
<dependency>
	<groupId>mysql</groupId>
	<artifactId>mysql-connector-java</artifactId>
	<version>5.1.38</version>
</dependency>

hibernate validator 등록

<!-- hibernate-validator -->
<dependency>
	<groupId>org.hibernate.validator</groupId>
	<artifactId>hibernate-validator</artifactId>
	<version>6.0.2.Final</version>
</dependency>

spring security 등록

<dependency>
	<groupId>org.springframework.security</groupId>
	<artifactId>spring-security-config</artifactId>
	<version>${org.springsecurity-version}</version>
</dependency>

		<dependency>
			<groupId>org.springframework.security</groupId>
			<artifactId>spring-security-core</artifactId>
			<version>${org.springsecurity-version}</version>
		</dependency>