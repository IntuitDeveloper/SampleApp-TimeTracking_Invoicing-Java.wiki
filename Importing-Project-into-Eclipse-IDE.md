eCommerce Sample Application with Eclipse
---
Written using *Luna Service Release 1 (4.4.1)*


1. Download the eCommerce Sample App from GitHub

    ```
    $ git clone git@github.com:IntuitDeveloper/SampleApp-ECommerce_Payments_SalesReceipt-Java.git
    ```
    or download via .zip file.

2. In the root of the repository, run:

    ```
    $ ./gradlew eclipse
    ```
3. Open Eclipse
4. Select **File** > **Import...**
    ![](images/Eclipse_1.png)
5. Type `Existing Projects` into the search box, then choose **Existing Projects into Workspace** from the list.
    ![](images/Eclipse_2.png)
6. Choose **Select root directory**, then use the **Browse...** button to locate the root directory eCommerce Sample App that you downloaded in Step 1.
    ![](images/Eclipse_3.png)
7. Verify that three (3) projects are listed and checked in the **Projects** section. If not, click the **Select All** button.
8. Check **Search for nested projects**, under the **Options** section.
    ![](images/Eclipse_4.png)
9. Click the **Finish** button.
10. Verify that the 3 projects were imported successfully.
    ![](images/Eclipse_5.png)
11. When you're ready to run the application, locate `Application.java`, right-click and select **Run As...** > ** Java Application**
    ![](images/Eclipse_6.png)