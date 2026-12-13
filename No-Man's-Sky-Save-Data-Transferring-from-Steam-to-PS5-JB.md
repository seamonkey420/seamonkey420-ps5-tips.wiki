Transferring save files from Steam PC to PS5 (non PSN / Crosssave method)

<img width="1080" height="545" alt="image" src="https://github.com/user-attachments/assets/e241b97c-4697-4e14-9b65-53df286bfd04" />

hello my fellow interlopers. so i've been playing around w/my 'other' PS5 and doing 'things'. however one thing i really wanted was to get my real PS5 Pro save over to my other PS5 w/o internet or crosssave/psn cloud saves.

this normally can't be done since all ps5 saves are cloud and not accessible by users on normal ps5s however w/NMS we have cross save abilities. after hours of messing around, i found a way to transfer my steam cross save to my 'other' PS5 via Garlic Transfer or PS5 Upload.

For anyone interested in how to do this, here are my notes:

first off need to have cross save enabled in NMS and for Steam and latest file uploaded. in Steam, sync your save so it gets the cross save you want.

Start NMS on your 'other' PS5.

Start a new game (i do creative). Once in, manually save by getting in your ship and out. exit NMS on the 'other' PS5. this creates the needed SavedData02 and saveddata03 folder on the PS5.

Using Garlic Save Manager or PS5 Upload, mount the save file and then copy out the .hg files (savedata02.hg, manifest02.hg and sce_sys folder ) for just the saveddata02 folder, we'll just copy the modified save files back to both 02 and 03 folders.

Now we need to use NomNom save editor to copy the steam saves to the ps5 save file exported.
in NomNom, open both the save folders (File > Open). The PS5 save file will show up as Nintendo Switch platform in NomNom, this is because its using what appears to be a nextgen save format (you'll see what i mean later on in NMSE). 

The steam one will show as Steam.

Click on the Nintendo Switch save (ie our ps5 save) and then open. Lets delete the original save we temp created. At the top under Edit, choose Save Transfer

In the transfer window find your steam save and the save slot on left window and then on right window, choose the ps5 save (again shows a nintendo switch save). This screen does freeze up at times but just let it work.
on the right side, be sure to copy the UID and LID number from the left side. For the USN, i use my username on the 'other' PS5 (not sure if this matters but just in case). Use slot 1 (so it will save as saveddata02 and saveddata03). Click the Start Transfer.

<img width="1080" height="565" alt="image" src="https://github.com/user-attachments/assets/b3ce747d-144b-403b-9d91-9d2d243a5212" />


This may look like it freezes but its working. should take a few mins and then when done, close out of the app.
the last thing we will need to do is match up the save file version w/the version of NMS that is running on your 'other' PS5. for m it is running 7.4.0 so save version: 7226. this version number is shown in NMS in the lower left corner of the main screen.

we will do this using NMSE (nomanssky save editor) v1.7.4. and using its JSON editor feature. we basically need to make the save we copied be compatible w/the version on our 'other' ps5.

load the save we transferred in step 6. then go to the "Raw JSON editor" tab. we mainly need to updated the version to be the one your ps5 is on. Right click it > Edit and change to proper number (for me, 7226) and then File > Save. Do this to both the saveddata02.hg and saveddata03.hg.

<img width="1080" height="665" alt="image" src="https://github.com/user-attachments/assets/6319323d-741b-48d4-8196-6d9d5afb1b2d" />


in garlic or ps5upload, go to NMS and saves and mount the savedata02 and then copy the new manfest02.hg and savedata002.hg into folder, unmount, then do the same for saveddata03.

<img width="1080" height="535" alt="image" src="https://github.com/user-attachments/assets/daf1215b-29d4-42cf-ac96-6acd878d2f7f" />


open up NMS on your 'other' PS5 and hopefully you load into your save!!! this is a VERY rough overview but did work fine for me. yay! got all my bases!!!

If you save gets over 16mbs in size, something went wrong and start over! good luck!


<img width="618" height="360" alt="image" src="https://github.com/user-attachments/assets/f64421e4-cc9d-40b3-a57f-e4d3a61cdfe5" />
