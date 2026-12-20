<span class="kicker">RotaryCell / build guide</span>

# Test your RotaryCell

Repeat a brief check after the case is fitted. Closing the telephone can shift a
wire, affect the perceived audio level or reveal interference that was not
obvious while the dial was raised.

<figure markdown>
  ![Completed red RotaryCell telephone assembled and ready for use](images/rotarycell-complete-red-phone.jpg)
  <figcaption>Another completed RotaryCell conversion, assembled and ready for its final call checks.</figcaption>
</figure>

## Final checklist for v0.12.1

- [ ] Incoming call and bell ringing
- [ ] Outgoing call and rotary dialing
- [ ] Hook operation and two-way audio
- [ ] On battery with USB disconnected, service code `9999` completes the hardware power cycle and the phone restarts
- [ ] Dial `0000`, connect to maintenance Wi-Fi and confirm the phone reports firmware v0.12.1.
- [ ] With quiet hours disabled and manual Do Not Disturb off, dial `0002` and listen for one tone. Confirm an incoming call stays silent and can still be answered.
- [ ] Dial `0002` again, listen for two tones and confirm the bell rings on the next call.
- [ ] Charging works with the documented USB-A-to-USB-C cable
- [ ] Battery operation and battery-voltage reporting
- [ ] Connectors remain seated and the wiring has strain relief
- [ ] The closed case leaves the bell, dial and switch-hook mechanism unobstructed


Every build requires a working hardware reset circuit. If `9999` fails on battery power, check the GPIO35 connection and reset wiring before closing out the build.

[Using your RotaryCell](usage.md) covers daily operation and the dial codes.
