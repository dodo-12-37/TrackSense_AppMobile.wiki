# How the Application Works
The mobile application allows you to retrieve a route from the onboard application and send it to the API to be saved in the database. Finally, it enables you to view the completed routes.

## Main Page
The routes saved in the database are displayed on the home page. Each route is shown in a rectangle containing summary information about the route (date, distance, name of the planned route).

To retrieve the routes saved in the database, simply pull the screen downwards.

If no routes are present in the database or if you are not connected to the internet, no routes will be displayed.

![No Data Page](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/6f537e51-ce7b-48ac-888c-ecffccb31b45)

In the toolbar, there is a button named "TrackSense" that allows you to switch to the TrackSense login page. Another button provides access to the application's settings.

## Bluetooth Connection Page
This page can be accessed by pressing the "TrackSense" button on the home page. During navigation, a one-second scan is performed, after which nearby TrackSense devices are displayed.

By clicking on a device, you can connect to it. If the connection is established, the mobile application returns to the home page.

If a route has been completed and is saved in the memory of TrackSense, it will be automatically sent to the mobile application. A banner will appear on the home page during the transfer, asking the user not to turn off their TrackSense.

![Bluetooth Connection](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/49d711a5-d710-4780-90c4-9dcaedf23c9d)

## Route Details
By clicking on a route from the home page, you can navigate to the **Statistics** page, which allows you to view detailed information about the selected route.

![Route Details Page](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/b32ff9aa-42a0-4898-90db-88ae2bc4d64b)

## Settings
The **Settings** page allows you to configure the TrackSense device and the mobile application.

![Settings](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/842a426a-a769-49be-b431-d6d66b20b257)

### Edit the API Link

The "Edit API URL" option allows you to add the URL of your API.
- If you host the API online, you will need to enter your URL in the following format: `https://[your URL]/api`
- If you host the API locally only, you will need to enter your IP address in the following format: `http://[your IP address]/api`

You can then create an account using the "Create an Account" option.

![Change API URL](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/51b4ff8f-0d73-42bc-b6bc-c95ee477e59a)

### Create an Account

The TrackSense application does not yet support the creation of complete user accounts. However, you can create an account in the API by simply entering a username. This allows you to add routes under different user names.

![Create Account](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/1ddacbe0-2927-470c-87ce-20726c009e3f)

### Change Account

The login and logout features have not yet been added to the application. However, you can change accounts from the "Change Account" option on the settings page.

![Change Account](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/7778de94-e8ae-4515-9917-e6c5e426bfba)

### Change the TrackSense Screen Orientation

You can change the orientation of your TrackSense device's screen from the settings page. To display the options, you must first [connect the TrackSense device](#bluetooth-connection-page) from the mobile application.

![Change Screen Orientation](https://github.com/dodo-12-37/TrackSense_AppMobile/assets/97980855/bcf6d934-230e-4736-941e-beee710c12d8)

***

You can proceed to the next step [here](https://github.com/dodo-12-37/TrackSense/wiki/Home_en-US#5-user-manual).