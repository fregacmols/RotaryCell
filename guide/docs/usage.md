# Using your RotaryCell

Your RotaryCell uses the cellular network for calls. You can carry it around the house, and the original bell still rings. The phone creates its own Wi-Fi network when you want to check the battery or change settings.

**For firmware v0.12.1.** This guide covers everyday calls, quiet hours and the four dial codes.

## Make your first call

1. **Activate service.** If the installed SIM is new, follow the carrier’s activation instructions using the number on the SIM packaging. Keep the packaging until you’ve made and received a call.
2. **Wake the phone.** Leave the handset on the cradle. Plug a USB-A to USB-C cable into a USB-A wall charger and connect it to the phone. Give the phone a few minutes to register on the cellular network.
3. **Listen for dial tone.** Lift the handset. Put your finger in the hole for the first digit, turn clockwise to the stop, then let the dial return on its own. Repeat for all ten digits, including the area code.
4. **Wait for the call to connect.** The phone waits about five seconds after the tenth digit before placing the call. If you make a mistake, hang up and start again.

To answer, lift the handset when the bell rings. To end either kind of call, settle the handset firmly on both cradle buttons.

**Charging.** Once the phone wakes up, you can unplug it. Use the same cable to recharge it. If a USB-C to USB-C charger doesn’t wake the phone, use a charger with the larger rectangular USB-A socket.

## Silence the bell

Lift the handset, wait for dial tone, dial **0002** and listen before hanging up. Each use changes the setting. It does not simply report the current state.

- **One tone** means the bell is silent until you turn manual Do Not Disturb off.
- **Two tones** mean manual silence is off and the bell can ring now.
- **Three regular tones** mean manual silence is off, but scheduled quiet hours are still in effect.
- **Three lower tones** mean the phone couldn’t save the change. Check the setting on the maintenance page.

Do Not Disturb silences the bell. You can still make calls and pick up an incoming call while it’s ringing silently.

## Open the maintenance page

1. Lift the handset, dial **0000** and hang up. This switches the phone’s temporary Wi-Fi network on or off. If it’s already visible, skip this step.
2. Within ten minutes, join **ESP-RotaryCell** from a smartphone or computer. The default password is **rotarycell** in lowercase. If you changed either one, use your saved details.
3. Choose **Stay connected** if your device warns that this network has no internet. Enter [http://192.168.4.1](http://192.168.4.1) directly in your browser’s address bar.
4. Open **Overview** to check battery and signal. When finished, dial **0000** again if the network is still on, then rejoin your usual Wi-Fi.

If you have two RotaryCells, switch on maintenance Wi-Fi on just one at a time. Both start with the same network name.

## Set quiet hours

On the maintenance page, open **Phone Settings**. Under **Do Not Disturb**, clear **On until turned off** so the schedule can take over. Select **Enable daily schedule**, choose the start and end times, check **Phone time zone** and select **Save settings**.

For a quiet night, set the start to **22:00** and the end to **06:00**. The bell will stay silent from 10 p.m. until 6 a.m. the next morning. Scheduled quiet hours pause if the phone hasn’t synchronized its clock.

## Manage calls

Open **Calls** to review the last 100 calls, including blocked attempts. Incoming and outgoing calls have separate filters. Choose **Off** to stop using a list, **Whitelist** to allow only listed numbers or **Blacklist** to block listed numbers. Select **Save settings** after editing a list.

**Emergency calls.** RotaryCell can block 911 through its outgoing call settings, minimum digit count or whitelist. Keep another phone available for emergencies.

## If something goes wrong

**No dial tone.** Charge the phone, replace the handset and allow a few minutes for cellular service. Lift the handset again. If the problem continues, confirm activation with your carrier and check signal strength on the maintenance page.

**The bell stays quiet.** Check manual silence and quiet hours in **Phone Settings**. If only some callers get through, check the incoming filter and private caller settings under **Calls**.

**Forgot the maintenance password.** Dial **0001**. After three short tones, stay off hook and dial **0001** again within 30 seconds. Four tones confirm the phone has restored the default Wi-Fi name and password and started Wi-Fi. This leaves your other settings alone. To cancel after the first entry, hang up.

**The phone needs a restart.** Disconnect USB power. With the phone running on battery, lift the handset and dial **9999**. Replace the handset and give the phone time to reconnect. The built-in hardware reset circuit cycles power to the phone. The firmware records diagnostics during the restart.

[RotaryCell build guide](https://evilroot.net/RotaryCell/) · [Firmware notes for v0.12.1](https://github.com/fregacmols/RotaryCell/blob/main/development/firmware/ESP-RotaryCell_v0.12.1/README.md)
