## The following steps will allow you to import the newly-cloned SampleApp into Intellij

1. Open IntelliJ and select -> Import Project
![Import Project from main screen](images/Import-IntelliJ-Step-1.png)

2. Select path to recently cloned project
![Select path to recently cloned project](images/Import-IntelliJ-Step-2.png)

3. Select Gradle as the external model for creating the project
![Select Gradle as the external model for creating the project](images/Import-IntelliJ-Step-3.png)

4. Configure Gradle project using the default gradle wrapper option. **Note: gradle home will be empty, that's OK**
![Configure Gradle project using the default gradle wrapper option](images/Import-IntelliJ-Step-4.png)

5. Verify Project SDK is 1.7.
Navigate to Project Structure via File->Project Structure...
![Navigate to Project Structure via File->Project Structure...](images/Import-IntelliJ-Step-5-1.png)
Ensure that Project SDK version is 1.7, if not change it
![Ensure that Project SDK version is 1.7, if not change it](images/Import-IntelliJ-Step-5-2.png)

6. Create a run Configuration:
    - Navigate to __src/main/java/com/intuit/developer/sampleapp/ecommerce/Application.java__
    - Right-click and select: Run 'Application.main()'
 
![Create a run Configuration by navigating to Application.java, right clicking, and selecting: Run 'Application.main()'](images/Import-IntelliJ-Step-6.png)

**That's it! Your project should start running after completing the last step.**