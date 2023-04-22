![TFT_Display](https://user-images.githubusercontent.com/55962781/232348046-81b258d7-6f88-4cda-8a20-3246780e9913.png)

The ILI9341-based TFT touch display is another optional add-on.  It allows selection of multiple pages of SiriusXM favorites.  Simply touching the appropriate panel will start a stream of the selected channel directly to the amp without needing to use the Home Assistant interface or any other devices.

![Display_Pages_All](https://user-images.githubusercontent.com/55962781/232348201-cf489b45-ce48-43ea-9f9d-a1e97fd61b13.jpg)


Use of this add-on does require the SiriusXM and related Home Assistant changes.  Even though the Home Assistant interface (e.g dashboards) are not needed, the primary code used is on the ESP32 controller is ESPHome and this calls various scripts in Home Assistant to launch the proper channel.

Full build details, parts list and code explanations can be found in the following blog article: [Adding Local SiriusXM and Touch to the DIY Amp](https://resinchemtech.blogspot.com/2023/04/amp-siriusxm.html)

An overview video of the project can be seen here: [Local SiriusXM Server and Touch Controls for the DIY amp](https://youtu.be/VQ3LSnCgpeE)

Full copies of the code used, including the ESPHome YAML, can be found in the /sirius-tft-touch-add-on folder.

Even if not using the touch panel for SiriusXM, the code provides a good starting point for using the TFT display for other Home Assistant projects... including displaying information and running scripts when touched.