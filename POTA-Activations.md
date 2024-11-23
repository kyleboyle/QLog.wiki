
<img src="https://github.com/user-attachments/assets/b032f2f5-f8bd-4a8e-bbfd-e852bac209a4" width="200" align="right">

What follows is an introduction on how to use QLog to [activate a park](https://parksontheair.com/). This is a guideline only - you may wish to customize different aspects of your workflow once QLog becomes familiar to you.

# Station Setup
The station profile in use during an activation should define which station callsign and park number(s) will be logged for your contacts. Since POTA is typically mobile operation, it is likely that you will have a mobile station profile and a base station profile. As you activate different parks, update the POTA reference in your mobile station profile to the ID for the current park. This field accepts a comma separated list of park IDs if you are doing multiple activations at once (2fer, 3fer, etc). 

If you are a club station rotating through multiple operators during the activation (always exchanging just the club's callsign over the air), update the operator callsign accordingly in the station profile.

If you are activating with a friend and exchanging multiple callsigns over the air (multiple contacts per remote station) you should not log these multiple contacts in the same QLog instance. Your friend should log their own contacts in their own logging program.

# logging field set up - POTA specific field layout
- POTA field - park to park
- QSO log history columns

# Export QSOs to pota specific adif files
Multi park activations and park to multi parks will cause multiple adif entries to be generated.
- one adif per park ID
- one qso per park to park
- sig and sig info derived from the pota fields

# Import adif files into pota.app online website
- generated adif files are named approriately so generally no required upload fields will need to be manually set

# Appendix
## POTA Hunters

Generally POTA fields are not required for POTA hunters for the pota.app tracking, as it is the activators who are uploading the POTA contacts. Still, you may wish to log the POTA field to note which park(s) your QSO is for. POTA can be added as a top level row field (as described above) if hunting is the main objective of your session. Otherwise, the POTA field is available in the Details tab when needed.

## POTA documentation
[POTA Activator documentation (pota.app)](https://docs.pota.app/docs/activator.html)