
<img width="677" height="423" alt="Image" src="https://github.com/user-attachments/assets/21e3b546-0d10-4b47-a4f3-70d71e5c766b" />

Parametric Profiles.  Here's a different approach to modifying Reflow Profiles, by changing parameters in a systematic way.  Here's highlight of this firmware.

- Easy way to fine tune profiles for variations due to ambient temperatures, SMD components sizes, PCB size changes, varying solder paste characteristics, or other considerations.

Parametric Profile Features
- Seven fully editable reflow profiles
- 13 user editable profile parameters, plus title length up to 19 characters
- All changes are saved to EEPROM.
- Default profiles can be restored, if needed.

Other improvements

When running a reflow profile...
- History is maintained on display until user manually exits back to main menu or restarts another reflow run 
- Reflow Phases are shown on display as a status message (preheat, soak, reflow, cooldown)
- Countdown timers for all phases and for total reflow runtime.
- Improved PID Tuning, using linear interpolation between all data points over entire profile
- Some bug fixes included

Some screenshots:

Edits enabled for all selectable Reflow Profiles

<img width="657" height="441" alt="Image" src="https://github.com/user-attachments/assets/df073664-01a7-4e24-9c04-06e6d19e0969" />

Profile Edit Options

<img width="659" height="450" alt="Image" src="https://github.com/user-attachments/assets/e817acdf-fbc7-4ebc-8bf8-1c5db157246a" />

Edit Parameters Scrolling Menu with scrollbar

<img width="647" height="445" alt="Image" src="https://github.com/user-attachments/assets/7b6299e0-5779-4af8-ae3e-524677941fd7" />


<img width="559" height="371" alt="Image" src="https://github.com/user-attachments/assets/22ffa4c5-5be8-480e-8e66-8421a0a0ec58" />


<img width="551" height="369" alt="Image" src="https://github.com/user-attachments/assets/208988e1-f539-4032-8241-4f50d452c336" />


Rename Profile Menu

<img width="534" height="388" alt="Image" src="https://github.com/user-attachments/assets/84d3ab3d-6e99-4112-8473-2e16716605ed" />

Restore Defaults

<img width="497" height="347" alt="Image" src="https://github.com/user-attachments/assets/930bb86c-e5e6-4ba7-9f91-17b982aeed79" />

Example Reflow Run

<img width="443" height="296" alt="Image" src="https://github.com/user-attachments/assets/92406818-84db-4627-8867-be60c3a71c61" />

<img width="426" height="292" alt="Image" src="https://github.com/user-attachments/assets/2f9654cf-3b4b-41d7-af4f-df8e0ba0ee73" />

Reflow Run Completed, Cycling Message on Status line

<img width="423" height="289" alt="Image" src="https://github.com/user-attachments/assets/62b2cdcb-04b1-44ab-8f04-e172c51c2349" />

<img width="396" height="273" alt="Image" src="https://github.com/user-attachments/assets/f937fee8-a3be-4e81-bcf5-ee857398f798" />

<img width="382" height="264" alt="Image" src="https://github.com/user-attachments/assets/60f79c0d-b763-408c-b775-c420e86241a7" />

Example RAMP SPEED TEST

<img width="382" height="258" alt="Image" src="https://github.com/user-attachments/assets/448e3858-a8a5-43d5-87b6-aaa16ef02769" />

_____________________

Download Firmware Release Version: PP.12.20.25: HEX File:

[firmwarePP12_20_2025.zip](https://github.com/user-attachments/files/24275685/firmwarePP12_20_2025.zip)

Firmware Installation Considerations

- No affect on Setup values saved to EEPROM.  All oven setup settings are retained.
- This firmware **does** overwrite any Custom 1 and Custom 2 temperature values previously stored in EEPROM.
- Recommend, immediately after flashing firmware, turning off power switch, disconnect ISP ground wire and FTDI serial programmer, then do a power-on boot.

Profile Support Info:

- Solder Paste Datasheets with manufacturer's guidance on adjusting reflow profiles... 

[Amtech Syntech_LF_42Sn58Bi.pdf](https://github.com/user-attachments/files/24275689/Amtech.Syntech_LF_42Sn58Bi.pdf)

[Amtech_4300 63Sn37Pb.pdf](https://github.com/user-attachments/files/24275690/Amtech_4300.63Sn37Pb.pdf)

[Amtech_NC_31_42Sn57Bi.pdf](https://github.com/user-attachments/files/24275691/Amtech_NC_31_42Sn57Bi.pdf)


Final thoughts...

PID re-tuning was done for later model unmodified T-962 oven with exhaust vent duct.  Tuning should be good for other models too.   This firmware seems pretty bullet proof to me, but there might be something I missed or didn't fully test.  Post comments if you have any problems.   Enjoy.