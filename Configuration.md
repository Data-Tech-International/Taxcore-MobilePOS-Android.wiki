
# V-SDC or E-SDC service

After you install the certificate(s), the application is connected to a V-SDC server by default. For that reason, the V-SDC server address is configured automatically from the certificate. 

![Connecting to VSDC-ccb0e15b-c9d7-462f-8208-f5b6335d3c68](https://user-images.githubusercontent.com/107615589/211808494-b1ebc9b1-1e25-4f2d-bac9-61fba89553bb.png)



However, you can switch to using E-SDC at any time. 

<div style="padding: 3px;background-color: orange;">

<span><strong>NOTE:</strong><br> Only one connection can be established at a time, meaning you can either connect to a V-SDC or E-SDC service, but never to both at the same time.</span>
</div><br>

## Switching from V-SDC to E-SDC service

<div style="padding: 3px;background-color: orange;">

<span><strong>NOTE:</strong><br> For the initial setup of an E-SDC connection, you will need to have an internet connection (as well as every next time when you want to update the details of the connection). Once you set up the connection, you will be able to use the app with E-SDC without the Internet. </span>
</div>
<br>

To switch to E-SDC, open the **Settings** section on the home screen and choose **SDC Server**.

![Connecting to VSDC - 2-0e6688f0-2c8f-46ab-93dc-160c33e0f709](https://user-images.githubusercontent.com/107615589/211809907-ef2d9a76-45c3-4cb9-8841-661fe805eb86.jpeg)



On the new screen, tap on the switch button next to **Switch Active SDC server**.

![Connecting to VSDC - 3-9959df0a-7b47-423f-8888-bff0efa3de48](https://user-images.githubusercontent.com/107615589/211810467-20013be7-b05f-478f-a22d-859d06b38f2e.jpeg)


In the confirmation box, tap **Switch**.


You need to enter the details of the E-SDC connection:

- **Environment** - select an environment from the list - the environment must match the jurisdiction in which you are using your smart card connected to E-SDC.
- **E-SDC name** - provide a name for the E-SDC server (useful for distinguishing between multiple E-SDC servers that might be in use at the same business location).
- **Protocol** - predefined for HTTP.
- **IP address** - the unique IP address of the E-SDC server you want to use.
- **Port** - manufacturer-specific port of the E-SDC server (provided in the E-SDC user manual).

![Connecting to VSDC - 5 1-dac0dcd8-7d6f-4b06-9681-3fef94a16bbf](https://user-images.githubusercontent.com/107615589/211811139-a6a244aa-19a3-4f42-9841-d012f48e98f4.jpeg)



After you fill in the form, you can use the **Ping** option to test the availability of the E-SDC service.

If everything is ok, just tap **Save** and the connection to this E-SDC server will be established.

<div style="padding: 3px;background-color: orange;">

<span><strong>NOTE:</strong><br> If pinging the E-SDC service is unsuccessful, check the information you entered and whether the E-SDC is turned on and properly set up.
</span>
</div>
<br>

![Connecting to VSDC - 5-8eb26820-3e49-4612-ab48-cc4ec4e12b66](https://user-images.githubusercontent.com/107615589/211811280-77ca09d4-3da0-41d3-8333-488e381e4b47.jpeg)



You will see that the configuration is changed for an ESDC.

![Connecting to VSDC - 6-f35b455d-9911-4029-a31e-341f3a28e353](https://user-images.githubusercontent.com/107615589/211811412-468e9c9c-ee62-4bce-8c1c-831cca7f312a.jpeg)


This setting will be saved, so that the next time when you switch from a V-SDC to the E-SDC server, you will not have to enter the same information again (unless you want to update the E-SDC server configuration - see below).

![Connecting to VSDC - 7 1-a7a036a7-8d9e-4791-9724-6bd924cd88c9](https://user-images.githubusercontent.com/107615589/211811600-f94cfc68-75f3-4dd9-917c-097db4ede976.jpeg)



## Updating E-SDC server configuration

To update the E-SDC server configuration (changing the environment, E-SDC name, or E-SDC device you want to connect to), tap **Configure** in the E-SDC server settings.

![Connecting to VSDC - 7-6b04626b-25bd-4920-af49-9e085ff9a414](https://user-images.githubusercontent.com/107615589/211811840-abfe1a83-6f3d-4f5b-8a00-d647ef622e32.jpeg)


Enter the new information and tap **Save** to update the configuration.

### Changing the environment for testing purposes

<div style="padding: 3px;background-color: orange;">

<span><strong>NOTE:</strong><br> The below information applies to E-SDC vendors who wish to use the app to test their E-SDC solution before applying for accreditation.</span>
</div>
<br>

TaxCore mobile POS app allows you to define your own custom environment for E-SDC testing purposes.

To do that, open the E-SDC configuration setting and tap on the symbol ![Connecting to VSDC - 9-d3d2e24d-2500-4e9b-b153-bc85997be2fb](https://user-images.githubusercontent.com/107615589/211812008-b385b5d3-8798-4018-9334-346b18a8a4fe.png) in the top-right corner.

![Connecting to VSDC - 8-748471c2-5e91-4d9f-9fc0-835c4e16fd39](https://user-images.githubusercontent.com/107615589/211812175-419c9aef-6101-49ae-aeb9-3ebc1b49b0e8.jpeg)



You will notice that the symbol has changed. You can now select **Custom** from the **Environment** list and provide a new **Configuration URL**.

![Connecting to VSDC - 10-561074c0-609c-40d0-b94d-1c6441a26ed4](https://user-images.githubusercontent.com/107615589/211812584-6cf25df5-2b6d-43d3-962d-be72839ee9d8.jpeg)



For completing the configuration, follow the same steps for setting up a regular E-SDC configuration (for the production environment), as described above.

## Switching from E-SDC to V-SDC service

Every time when you switch back to a V-SDC server, you will need to select the certificate you wish to work with and click **Select** (just like during the initial application setup).

<div style="padding: 3px;background-color: orange;">

<span><strong>NOTE:</strong><br> If you do not select any certificate, you will see the **Application Not Configured** message on the home screen.</span>
</div>
<br>

![Connecting to VSDC - 11-62c7737a-5a99-4968-bfb7-8589ca859b9f](https://user-images.githubusercontent.com/107615589/211812811-37e2469f-3ea9-4060-90e7-bf8163fe09e6.jpeg)

# Cashiers

You can easily see the list of existing cashiers or add new cashiers by tapping on **Cashiers** in the **Settings** menu:

![Connecting to VSDC - 13-f11188e0-36ad-4b93-8175-936bbb41ab4d](https://user-images.githubusercontent.com/107615589/211816724-5d708948-370c-4eb6-bf28-90c52ca5b959.jpeg)



## Adding cashiers

<div style="padding: 3px;background-color: lightblue;">

<span><strong>NOTE:</strong><br> If you are configuring the application for the first time, there will not be any cashiers on the list.</span>
</div>
<br>

You can start to add cashiers, by tapping **Add Cashier**.

![Connecting to VSDC - 14-1436f943-3b03-4e82-8298-3c32e626a9a1](https://user-images.githubusercontent.com/107615589/211816958-c112cd92-07d6-43fe-a554-dd2f7d6ae3ef.jpeg)


In the pop-up box, you need to provide the cashier's name and ID.


![Connecting to VSDC - 15-70d9b2c1-aea0-4490-8505-f56301111612](https://user-images.githubusercontent.com/107615589/211817211-c2d25737-d10c-458f-a4e5-4be5ce28f27a.jpeg)



After you press **Done**, you will see the cashier added.

![Cashiers - 6-d6627159-b015-4555-bd7d-7ed5c990e3d1](https://user-images.githubusercontent.com/107615589/211817370-120bdf58-4a2c-4b17-a5a0-a861d5bf3fa3.jpeg)


Follow the same steps for all other cashiers.

## Switching the active cashier

You can easily switch the current cashier by tapping on their names on the list.

<div style="padding: 3px;background-color: orange;">

<span><strong>NOTE:</strong><br> Only one cashier can active at a time. The option of switching active cashiers is used to keep track of cashiers' activity during their work shifts.</span>
</div>
<br>

The currently active cashier will always be displayed when you enter the **Cashiers** section.

![Cashiers - 6-63409984-85a6-4060-8ca1-4291ba0fb96a](https://user-images.githubusercontent.com/107615589/211817560-90bf4fe1-05fc-432c-ab7e-dabf203c9ac2.jpeg)



To see the list of all cashiers, tap **View Cashiers**.

![Connecting to VSDC - 16-edc8f01d-6e08-4af8-b3a8-f5fccec7b63c](https://user-images.githubusercontent.com/107615589/211817688-3e74f9c2-752a-4064-87dd-1f778c8ef691.jpeg)



To switch the active cashier, all you need to do is to tap on their name in the list.

![Cashiers - 7-2ffc08ce-4070-4d6e-938e-a64c2d63a510](https://user-images.githubusercontent.com/107615589/211817843-54bd1160-9250-4b28-bc57-148429d3baf6.jpeg)



## Editing cashiers

To edit an existing cashier, tap on ![Connecting to VSDC.png](/attachments/Connecting%20to%20VSDC-69b7228a-e567-4fd2-80cf-6b2150666014.png) icon below their name.

![Connecting to VSDC - 17-e70fed29-1cfc-4710-ba10-6da5a0ce97b7](https://user-images.githubusercontent.com/107615589/211817989-6c304d62-331f-4955-adb5-fea237a0b02f.jpeg)


You can then just update the information in the pop-up box and tap **Done**.

![Connecting to VSDC - 19-94dd798b-08a6-477c-924c-1853537c7242](https://user-images.githubusercontent.com/107615589/211818137-e959e2b5-794e-4f23-884f-f312c52f4cd8.jpeg)



## Deleting cashiers

To delete an existing cashier, tap on ![Connecting to VSDC - 18.png](/attachments/Connecting%20to%20VSDC%20-%2018-d9a0bfe8-948a-45ce-92a4-6f339547a4fa.png) icon below their name.

![Connecting to VSDC - 20-35354984-4600-4776-bf3e-13fd4e185a69](https://user-images.githubusercontent.com/107615589/211818485-c8138af5-f8b9-48b4-b799-619f9c2cd197.jpeg)



Confirm the action by tapping **Delete** in the pop-up box.

![Cashiers-63e59069-3a98-4281-96b8-43a57039479b](https://user-images.githubusercontent.com/107615589/211818915-7bcc2ef1-3896-48cb-a71e-f540d1a82dc6.jpeg)


The **Success** message will appear on the screen.

![Cashiers - 2-ba39bfc7-2816-4bff-8e33-74e1b6767c33](https://user-images.githubusercontent.com/107615589/211819026-1d946356-b66d-484b-a2cf-d8bf9c2154c9.jpeg)


## Searching cashiers

To search for a specific cashier from the list, tap on the search symbol in the top-right corner.

![Cashiers - 3-acb675e8-d60f-462d-bac3-8783d6cea984](https://user-images.githubusercontent.com/107615589/211819164-48053d3c-8447-4aaa-891f-bb15d2d82cba.jpeg)


The search results will adapt automatically as you type.

![Cashiers - 4-5d507a37-2a46-4de0-a892-1e2761ae2379](https://user-images.githubusercontent.com/107615589/211819289-fbd49ee1-88c7-4d7f-be7b-aa203755355a.jpeg)


Follow the same steps for all other cashiers.

## Taxes


The list of active taxes is configured automatically from the certificate and cannot be altered. To see the current list, open the **Settings** menu and choose **Taxes**.

![Connecting to VSDC - 12-a1e43888-b940-469f-b794-7038abec448a](https://user-images.githubusercontent.com/107615589/211819907-f326e665-f7da-48bf-a522-b5f3e8884abf.jpeg)









