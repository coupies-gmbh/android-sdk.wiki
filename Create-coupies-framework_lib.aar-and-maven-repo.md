# Follow these steps to create the coupies-framework_lib.aar and maven-repo:

1. Open CoupiesFrameworkSource project in Android Studio

2. Increase the version number of the parameter "pom.version" in coupies-framework_lib.gradle:
	
	CoupiesFrameworkSource/coupies-framework_lib/coupies-framework_lib.gradle

3. Open the terminal perspective in Android Studio

4. Run the following 3 commands:
	1. ./gradlew clean\n
	--> clean the project
	
	2. ./gradlew aR\n	
	--> creates the coupies-framework_lib_release.aar in:
	
	CoupiesFrameworkSource/coupies-framework_lib/build/outputs/aar/
	
	3. ./gradlew uploadArchives\n
	--> generate 	maven-metadata.xml,\n
			coupies-framework_lib-<version>.pom and\n
			coupies-framework_lib-<version>.aar in:\n\n
	
	CoupiesFrameworkMaven/de/coupies/android/coupies-framework_lib/<version>
