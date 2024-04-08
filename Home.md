---
# Configuration
<br>

## API Account Creation

In JAMF Create a new standard user and give it the following permissions as a minimum.<br>
**API Intergrations**: Create,Read,Update<br>
**Computer Extension Attributes**: Create,Read,Update<br>
**Computers**: Create,Read,Update<br>
**User Extension Attributes**: Create,Read,Update<br>
**Users**: Create,Read,Update<br>

Once the account has been created use the script [here](https://github.com/PezzaD84/macLAPS/blob/main/Encode%20API%20Credentials) to encode your API account for use with the JAMF API Bearer token.

## Extension Attribute Config
Create an Extension Attribute to store the encoded password in the Computer Management inventory. Name this extension attribute "LAPS CryptKey".

<img width="627" alt="Screenshot 2022-02-02 at 15 53 38" src="https://user-images.githubusercontent.com/89595349/152189069-0c40f763-a409-4e59-9f77-efcddcbfe2ab.png">

Repeat this process for the encoded secret calling it "LAPS Secret". You will end up with 2 Extension attributes.

![Screenshot 2023-07-12 at 12 14 15](https://github.com/PezzaD84/macOSLAPS/assets/89595349/35833db3-8d04-4b0e-a789-f0829b48367d)

## Script Config

Upload both Scripts from the git repository to your Jamf instance and give them a name to go with their function.

![Screenshot 2023-07-12 at 12 16 26](https://github.com/PezzaD84/macOSLAPS/assets/89595349/52d149a6-b83b-474a-b639-9b7e1ef9992a)

_Upload the LAPS Branding pkg file to your JAMF Instance_. **(This step is no longer required since v2.3)**

Set the parameters in each script and name each $ function to what it does. (each function can be found in the script header)

Creation and password cycle script

![Screenshot 2023-10-03 at 10 19 42](https://github.com/PezzaD84/macOSLAPS/assets/89595349/ba3dbcc9-9189-438e-adcd-7f7cc1f301e2)

Decoder script

![Screenshot 2023-10-03 at 10 19 00](https://github.com/PezzaD84/macOSLAPS/assets/89595349/6cecd3b0-9b89-4026-b21c-175d04ca6cfa)

## Policy Config
Create 3 policies.
- One for Creating the admin and cycling the password. Create this with a trigger of "Ongoing" and a custom trigger "CreateLAPS". Add the Script and _pkg_. **(PKG no longer required in v2.3)**
- One for Running the LAPS Script Daily, Weekly or Monthly _(Example is Monthly)_ using the custom trigger of the previous policy. Enable the "Files and Processes" Payload and then in the "Execute command" option enter "jamf policy -event CreateLAPS"
- One for the self service Decoder app.

![Screenshot 2023-07-12 at 12 10 53](https://github.com/PezzaD84/macOSLAPS/assets/89595349/e5d037cd-330e-4e82-b29e-d41a1cbc6633)

_Please note that setting up the main policy in this way with a custom trigger, requires the trigger to be added to a provisioning workflow such as DEP Notify or SwiftDialog, where a script will call this custom trigger to run the policy. If you do not use these types of provisioning workflows then you can set this to trigger at enrollment or check-in. Just be carful that if set to run at check-in this will run the policy and cycle the LAPS account at every check-in._


In each policy set the script functions with your credentials and URL. **Please note that the JAMF URL should have no trailing / at the end.**

Creation and password cycle script

![Screenshot 2023-10-03 at 10 12 54](https://github.com/PezzaD84/macOSLAPS/assets/89595349/62f51550-90cc-4cc1-85b4-992eeb64eded)

Decoder script

![Screenshot 2023-10-03 at 10 13 39](https://github.com/PezzaD84/macOSLAPS/assets/89595349/898b2e69-6c3d-4752-a8cf-b9c4c1589893)

Make sure the Decoder script is set as a self service app. You can upload your own Icon and name it how you wish.

![Screenshot 2023-07-12 at 12 12 20](https://github.com/PezzaD84/macOSLAPS/assets/89595349/6a227492-80bb-4c2f-89a4-1bea6a52e400)


<br>
<br>

---
## Decoder Self Service App

The decoder self service policy can be scoped to your Engineers so they can view the local admin password.

The app works as follows:

Enter the device name or Serial number and a reason as to why you require the local admin password

![Screenshot 2023-10-03 at 10 28 02](https://github.com/PezzaD84/macOSLAPS/assets/89595349/213d4042-d141-4e8d-b383-87871d712d1f)

The engineer will then be presented with the password which will disappear after 10seconds. The password is automatically copied to clipboard.

<img width="727" alt="Screenshot 2022-09-28 at 16 32 05 copy" src="https://user-images.githubusercontent.com/89595349/204497771-623d1a81-65f7-41b2-8688-846d5b1b2487.png">
<br>
<br>
<br>
<br>

---
## Computer Inventory Display

If all is working ok then in the computer inventory record you should see the Extension attributes populated as below. Please note, none of these are the local admin passwords and will not do anything if just copied and pasted.

![Screenshot 2023-07-12 at 12 14 34](https://github.com/PezzaD84/macOSLAPS/assets/89595349/7a46893c-cd19-4b9d-b856-7b3b6801e473)

<br>
<br>
<br>
<br>

---
## Additional Extension Attributes

There are additional extension attributes which can display more information in JAMF. These Extension attributes display the Creation date, the last Cycled date and the last date and time the password was decoded and viewed.
<br>
<br>
The extension attributes can be found [here](https://github.com/PezzaD84/macOSLAPS/tree/main/LAPS%20EA%20Scripts) and then uploaded to JAMF like any other Extension attribute.

<img width="717" alt="Screenshot 2023-04-25 at 12 03 52" src="https://user-images.githubusercontent.com/89595349/234260180-8c1dd405-0fba-4d77-8233-4d7289b0f889.png">

<br>
<br>
<br>
<br>

---
# Slack integration

The LAPS Script includes a feature to push notifications to a Slack Channel by using a webhook. To enable these features you will need to create a new app in your slack tenent which you can do [here](https://slack.com/intl/en-gb/help/articles/115005265063-Incoming-webhooks-for-Slack) by following the step by step guide.

Once the app is created make a note of the webhook URL as you will need to use this in a Jamf variable.

![Screenshot 2023-02-01 at 10 45 11](https://user-images.githubusercontent.com/89595349/216022180-ea5843ed-1a21-474b-bbb7-f1f1d8187074.png)

You will need to add a few extra details to your scripts.

For the creation script Parameter 9 should be set up as below.

Script Option

![Screenshot 2023-02-01 at 10 37 57](https://user-images.githubusercontent.com/89595349/216022373-1c3c1253-e7a9-4ab6-9c83-87a6e2ffe51e.png)

Policy configuration

![Screenshot 2023-02-01 at 10 37 18](https://user-images.githubusercontent.com/89595349/216022559-9fbec16b-b5b7-4291-89d6-cfa697be3f53.png)


The decoder script should be set up as below. You can optionally add your service desk to parameter 8 which will enable the "Challenge Request" Button. 

Script Options

![Screenshot 2023-02-01 at 10 38 12](https://user-images.githubusercontent.com/89595349/216022655-a296e72c-d895-4032-9640-bd8d393843ac.png)

Policy configuration

![Screenshot 2023-02-01 at 10 37 38](https://user-images.githubusercontent.com/89595349/216022705-6eaf612d-4619-49eb-a6c9-ce07ea325ba0.png)


If everything is configured correctly you should see the follow notifications in your chosen Slack channel.

<img width="675" alt="Screenshot 2023-01-24 at 15 30 12" src="https://user-images.githubusercontent.com/89595349/216022860-01f53217-d198-45ce-be71-8ee117657ca7.png">
<br>
<br>
<br>
<br>

---
# Teams integration

The LAPS Script includes a feature to push notifications to a Teams Channel by using a webhook. To enable these features you will need to follow this guide to create a WebHook for you chosen Teams Channel which you can find [here](https://learn.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook?tabs=dotnet) by following the step by step guide.

Once the connection is created make a note of the webhook URL as you will need to use this in a Jamf variable.

You will need to add a few extra details to your scripts. Which you can find in the screenshots in the initial setup guide.

If everything is configured correctly you should see the follow notifications in your chosen Teams channel.

<img width="703" alt="Screenshot 2023-10-02 at 11 46 50" src="https://github.com/PezzaD84/macOSLAPS/assets/89595349/c5eca0fe-d9be-4b34-b0bb-4851dc3481c4">
<img width="569" alt="Screenshot 2023-10-02 at 15 02 01" src="https://github.com/PezzaD84/macOSLAPS/assets/89595349/eaf461e0-3e91-4dee-bcb1-0cc5f66f0ad8">
<br>
<br>
<br>
<br>

---
# Troubleshooting

### Account Duplication
If a local account with the same name as the LAPS account exists then the setup process will fail.
<img width="532" alt="Screenshot 2023-02-23 at 09 37 03" src="https://user-images.githubusercontent.com/89595349/220871577-f748744e-05d5-48de-a798-ac287393358b.png">

In this case it is best practice to remove any local accounts with the existing name or choose a new name for the LAPS account being created.
<br>
<br>
<br>

### Authentication issues
You might start noticing the decrytped password is not working or the logs show errors such as the following.
>2023-02-17 15:15:32.094 sysadminctl[13006:77173] Operation is not permitted without secure token unlock.
<dscl_cmd> DS Error: -14090 (eDSAuthFailed)
Authentication for node /Local/Default failed. (-14090, eDSAuthFailed)

This could be a number of issues, for example, the encoded credentials are incorrect or for some reason they did not escrow to Jamf and have been overwritten with an incorrect password.<br>In this case it is recommended to reset the existing LAPS configuration using the reset script here [LAPS Reset Script](https://github.com/PezzaD84/macOSLAPS/blob/main/LAPS%20Reset%20Script) (Please make sure you check the script header to know what JAMF Variables need filling out.)

### Password validation failed
If you see this issue in the JAMF Logs or in the local log this is due to the existing password and new password becoming out of sync with the extension attributes. This can happen if the new encoded credentials are not uploaded to JAMF for any reason. This results in the LAPS script trying to unlock the LAPS account with incorrect credentials and failing.

The resolution for this is to simply run the setup again as there are error checking steps to clean up these issues and get you back on track.