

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
