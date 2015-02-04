# Follow these steps to create the coupies-framework_lib.aar and maven-repo:

1. Open CoupiesFrameworkSource project in Android Studio

2. Increase the version number of the parameter "pom.version" in coupies-framework_lib.gradle: <br/>
	
	CoupiesFrameworkSource/coupies-framework_lib/coupies-framework_lib.gradle

3. Open the terminal perspective in Android Studio

4. Run the following 3 commands:
	1. ./gradlew clean <br/>
	--> clean the project
	
	2. ./gradlew aR	
	--> creates the coupies-framework_lib_release.aar in:
	
	CoupiesFrameworkSource/coupies-framework_lib/build/outputs/aar/
	
	3. ./gradlew uploadArchives <br/>
	--> generate 	maven-metadata.xml, <br/>
			coupies-framework_lib-<version>.pom and <br/>
			coupies-framework_lib-<version>.aar in: <br/><br/>
	
	CoupiesFrameworkMaven/de/coupies/android/coupies-framework_lib/<version>
