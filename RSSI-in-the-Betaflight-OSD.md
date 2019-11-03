This article describles how get the RSSI as in indicator for the received signal strength into in the Betaflight or INAV OSD when using Flysky Receivers. 
Basically there are the following types of Flysky Receivers:
1. Receiver supports telemetry, i.e. data is sent from the Nirvana to the receiver and also from the receiver back to the Nirvana. Examples are x6b, ia8x, i6b etc
2. Receiver supports telemetry and outputs RSSI on a channel (mostly 14). Example Fli14+.
3. Receiver does not support telemetry but outputs RSSI on a channel (mostly 14).
4. Receiver does not support telemetry and does not put RSSI on a channel. With this type of receiver you cannot get the RSSI into the OSD.

# Configuring the Nirvana:
For receiver #1 you need to configure the Nirvana, to send the RSSI back to the Receiver on a channel. One this is managed, it basically behaves like #2 and #3 with respect to the configuration in Betaflight. For #2 or #3 you do not need to do a configuration within the Nirvana. To find out if your receiver supports telemetry, check the sensors on the last tab (Telemetry) of the model setup. Delete all sensors, then detect sensors. If sensors show up and you find RSSI, you are good to go.
Make sure that the checkbox "Flysky RSSI #" on the telemetry tab is NOT checked. If this is checked, the scaling mentioned below does not fit.
Now move to the Inputs tab of the model setup. Create an input on channel 14 and enter:
* Name RSSI
* Source RSSI
* Scale 73 (note: in case your max RSSI on the Nirvana is different, use your maximum RSSI value)
* Weight 100%

Move to the Mixers tab and create a mixer on channel 14
* Mix name RSSI
* Source 14
* Weight 500%
* Offset -400%
Keep output of channel 14 at its default values. You now have put RSSI to channel 14 and scaled it in a reasonable way.

# Configuring Betaflight / INAV:
The BF configuration is the same as for most other radios, which provide RSSI as a channel output. 
* Make sure that the analog RSSI input on the Configuration tab is disabled.
* On the receiver tab set RSSI Channel to Aux 10 (which is channel 14).
* On the Failsafe tab set Aux 10 to 1000 as fallback. 
* Enable RSSI on the OSD tab.
You should now see the RSSI value in the OSD.

# What does the RSSI value mean?
If the receiver is close to the radio, you will see a RSSI of 71-73. The inital scale factor (73) brings this to a value of 1.0. The mixer scaling values scale the value into a range of -1 to 1. An RSSI of 73 will output channel 14 at maximum and you will see 99% in the BF OSD. In the way that RSSI is implemented on the Nirvana, a value of around 50 can be considered critical. Our scaling will create -0.58, resulting in a BF OSD value of approx 20%. So at 30-40% RSSI you should go back latest. Keep in mind that RSSI is always just a rough indicator and results depend on your receiver.
