
<img src="https://github.com/user-attachments/assets/b032f2f5-f8bd-4a8e-bbfd-e852bac209a4" width="300" align="right">

What follows is an introduction on how to use QLog to [activate a park](https://parksontheair.com/). This is a guideline only - you may wish to customize different aspects of your workflow once QLog becomes familiar to you.

# Station Setup
The station profile in use during an activation should define which station callsign and park number(s) will be logged for your contacts. Since POTA is typically a mobile operation, it is likely that you will have a mobile station profile defined separately from your base shack station profile. As you activate different parks, update the POTA reference in your mobile station profile to the ID of the current park. This field accepts a comma separated list of park IDs if you are doing multiple activations at once (2fer, 3fer, etc). 

![Screenshot 2024-11-23 at 4 56 19 PM](https://github.com/user-attachments/assets/e12c752a-0525-4952-84f3-bdc4ab14d712)

If you are a club station rotating through multiple operators during the activation (always exchanging just the club's station callsign over the air), update the operator callsign accordingly throughout the activation in the station profile.

If you are activating with a friend and exchanging multiple callsigns over the air (multiple contacts per remote station) you should not log these multiple contacts in the same QLog instance. Your friend should log their own contacts in their own logging program.

# QSO field set up: POTA specific
The only requirement for logging a contact is to enter in the remote station's callsign. If you need to log a park to park contact, use the QSO's POTA field (comma separated list of park IDs can be used if the remote station is activating multiple parks at the same time).

The example below sets up a basic POTA activity configuration.

Navigate to the Activity Editor to start the configuration process:

![Screenshot 2024-11-23 at 5 02 03 PM](https://github.com/user-attachments/assets/e3bba12d-45f7-47b0-addb-3a1ba856e33d)

You will be creating a new activity configuration for POTA (or updating an existing one):

![Screenshot 2024-11-23 at 5 02 11 PM](https://github.com/user-attachments/assets/c984da98-0ed7-4aff-a2ba-7e0213d3dd51)

Use the Layout UI to pull fields in and out of the QSO field rows and the details columns. Use the bottom right drop-down to change which UI area you are configuring fields for. For POTA, you really only _need_ to have the POTA field easy to access in the top row for **park to park contacts**. By default, the POTA field is assigned to the Details Columns UI area so you will need to remove it from that section and assign it to a row. You may also wish to add other fields to the top rows as demonstrated here (comment, name, etc) if this is information you normally exchange. All fields can be accessed in the details tab (if you put them there) but the top rows are easy to focus/tab to for fast data entry.

![Screenshot 2024-11-30 at 12 38 36 PM](https://github.com/user-attachments/assets/fce5fe5b-2cba-49ca-acb1-cee74a11f21f)

![Screenshot 2024-11-30 at 12 38 53 PM](https://github.com/user-attachments/assets/972dbe2e-4c7c-4d4a-b2e2-681f83b07279)

![Screenshot 2024-11-23 at 5 02 30 PM](https://github.com/user-attachments/assets/05756e9b-f2ed-47e8-af58-0dea2061469a)

Your mobile station profile should also be assigned to this activity using the Values tab:

![Screenshot 2024-11-23 at 5 02 35 PM](https://github.com/user-attachments/assets/890db038-e33d-4994-897e-fb249000ba39)

The above example configuration results in a simple field entry area that looks like this:

![Screenshot 2024-11-23 at 5 25 04 PM](https://github.com/user-attachments/assets/189af754-b7e0-483a-bd0d-8cc128a0352f)

# Logging QSOs
Nothing special here. Following on from the example configuration above: enter the remote station's callsign and press tab to focus the signal report fields, then tab again to the POTA field and other fields. If you'd like to focus directly to the POTA field after entering the callsign, press space. Pressing enter at any time or clicking on Save will save the contact to your log database.

You may wish to add POTA and My POTA Ref to the log history columns for better visibility on park to park contacts and to differentiate between POTA vs other contacts in your log. This can be done by right clicking on the column headers, allowing you to choose new columns to show or remove columns currently visible.

![Screenshot 2024-11-23 at 5 36 11 PM](https://github.com/user-attachments/assets/520ec280-c294-4021-ac2d-60e2827a2386)

![Screenshot 2024-11-23 at 5 36 22 PM](https://github.com/user-attachments/assets/8f9b56fc-af74-495d-82de-ea70e302cf47)

# Export QSOs to POTA.app compatible ADIF files
The POTA.app website upload process requires ADIF exports of QSOs to adhere to a variety of requirements. QLog has a POTA specific export type for generating these files. The details of the requirements can be found on the pota.app documentation website, but at a high level:

- Each park ID requires it's own separate ADIF log file.
- For park-to-park logs, each remote park ID requires it's own log record.
- POTA park information must be stored in the ADIF *sig* fields.

The POTA export type in QLog takes care of the transformation steps needed, allowing for easy upload to the pota.app website. To export your POTA logs, you may highlight / select all of the QSOs you want to export in the log history window, then right click and choose Export. Alternatively you may activate the Export feature from the Menu (Logbook > Export) and apply a filter to target your POTA logs.

![Screenshot 2024-11-23 at 5 46 57 PM](https://github.com/user-attachments/assets/da5ea15d-d5de-4402-89b8-f614f0e85a20)
&nbsp;&nbsp;&nbsp;
![Screenshot 2024-11-23 at 5 48 22 PM](https://github.com/user-attachments/assets/79e76622-fc6e-4529-ac43-81d75b11170b)

Within the Export window, use `Browse` to define your main export file name. Change the export type to "POTA" and set your log filters if necessary. Click on Export at the bottom to start the export process.

![Screenshot 2024-11-23 at 5 51 51 PM](https://github.com/user-attachments/assets/d26dc9cc-94a5-4bcc-aef6-10698c30bbbe)

Selecting the POTA export type will auto-set the `Column set` to POTA. Do not change this value.

QLog will split each park's contacts into specific files named correctly for import into the pota.app website. For your reference, the main file that you specified will contain all of the exported logs in one combined file, but it is **not** used for uploading into the pota.app website. The individual park files will be created alongside of it and these park specific files should be uploaded to the pota.app website.

For example, if a station with callsign `VE9KZ` activated parks `CA-5166` and `CA-5085` as a 2-fer (the station profile had the POTA field set to `CA-5166,CA-5085`), 2 park files would be generated: `VE9KZ@CA-5166-20241120-2030.adif` and `VE9KZ@CA-5085-20241120-2030.adif`.


# Import park ADIF files into pota.app website

The exported park specific ADIF files are named appropriately so the pota.app import meta data fields should automatically be populated when you upload the files. The pota.app website will not be explained here, please refer to the introduction material on the activator documentation website ([there is a video overview](https://docs.pota.app/docs/activator_reference/submitting_logs.html#submitting-logs-to-parks-on-the-air)). There may be odd cases where you need to manually set what state you were in if the information cannot be inferred.

# Appendix
## POTA Hunters
POTA fields are not required for POTA hunters for pota.app tracking, so it's logging as usual as a hunter - it is the activators uploading the POTA contacts which assigns credit. Still, as a hunter you may wish to log the POTA field to note which park(s) you had contacted. POTA can be added as a top level row field (as described above) if hunting is the main objective of your session. Otherwise, the POTA field is available in the Details tab when needed.

## POTA documentation
[POTA Activator documentation (pota.app)](https://docs.pota.app/docs/activator.html)