![Arduino IDE](images/Screenshot%20from%202022-10-31%2018-26-27.png)

# Using with Arduino IDE

- Navigate to `File`–>`Preferences` ![Board Manager](images/Screenshot%20from%202022-10-29%2019-38-44.png)
- Copy-paste the following link to the Additional Boards Manager URLs: `https://raw.githubusercontent.com/Proton-Electronics/proton-plc/main/package_proton_ArdPlc_index.json`

- Press OK button
- Then navigate to `Tools`–>`Board: 'xxxxxx'`–>`Boards Manager`
- In the Boards Manager type `Proton` into the filter text box and search for `Proton Arduino PLC boards` ![Proton Arduino PLC](images/Screenshot%20from%202022-10-29%2019-35-45.png)
- When found, select the latest version and install it. The installation process should be fully automated
- When finished - check in `Tools`–>`Board: 'xxxxxx'`–> menu that you can see the `Proton Ard PLC A5 w/ ATmega328` boards there ![Proton Arduino PLC A5 Board](images/Screenshot%20from%202022-10-29%2019-42-05.png)

- [See also Proton_Arduino_PLC Class](Proton_Arduino_PLC.md)
