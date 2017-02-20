Welcome to the compliance-demo wiki!

Here is the description how to install and use the Chef Compliance demo.

When the environment is up and running, login is possible using "vagrant" as user and "vagrant" as password. 

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/01_Compliance_Login.png)

When you´re logged in you can start the Firefox Browser and enter the IP (192.168.100.20) of the Chef Compliance Server as URL. After accepting the EULA you are now able to set a user account.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/02_Create_Admin.png)

Now you can login with you new username and password.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/03_Compliance_Login.png)

As the first step you have to add the nodes you want to check (192.168.100.30). Please name your environment like you want ("Test" for example) and ensure that the **username is "vagrant" and the password is "vagrant"** for both machines.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/04_Add_Linux_Node.png)

After adding the first node you can check the Connectivity using the button on the top of the page.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/05_Check_Connection_Linux.png)

Please do the same with the windows node using WinRM (192.168.100.40).

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/06_Add_Windows_Node.png)

Now feel free to check your compliance.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/07_Scans.png)

Let´s see the results of an immediate scan.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/08_Scans_result.png)

When you want to import a new profile you can find them under /profiles. Please click Compliance on the left and "Add Profile" on the top right.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/09_Add_Profile.png)

Now you have a new Chef Compliance Profile available.

![ScreenShot](https://raw.github.com/cjohannsen81/compliance-demo/master/images/10_Import_Profile.png)