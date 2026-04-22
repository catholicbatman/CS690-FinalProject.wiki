This document is to show how to run and use this application when running.

### Run the application

* You can follow the steps in the [deployment document](https://github.com/catholicbatman/CS690-FinalProject/wiki/Deployment-Document) to run it in your local environment.

### Important notes on functionality
* Currently, in version 3.0.0, The first 3 options on the main menu are all fully implemented and therefore working, but the last two which are the meal system and the dog info are still not yet done, however there are 18 function requirements implemented out of 23!. All of the other menu and submenu options are COMING SOON, so bear with us as we work to fully develop this software! 

### Usage

* The app uses the selection panel for you to choose what you would like to do. You can pick an option by using arrow keys to move up and down and hitting enter to choose the option you want on all selection menus.

* You will face an initial menu where you can choose what to manage. Currently only the Track Medical Information option is implemented (as stated). 
<img width="830" height="175" alt="Screenshot 2026-04-07 154958" src="https://github.com/user-attachments/assets/fc4a8414-d312-448f-9f5a-28797bc3812c" />

## Managing Supply Inventory

* After selecting the Manage Supply Inventory option you will face a submenu for items to manage that looks as follows:
<img width="413" height="191" alt="Screenshot 2026-04-07 134558" src="https://github.com/user-attachments/assets/9bb589be-3e71-4224-9beb-8a19bd542c8d" />

* If you choose to list low supply items the system will show you any supply item that you have less than 3 of in the supply log. See the following example:
<img width="751" height="184" alt="Screenshot 2026-04-07 134641" src="https://github.com/user-attachments/assets/60f60cd2-f77f-484a-acc4-aefa059aef1c" />

* If you select to add a supply item you will be asked a short amount of questions about the supply item, one example of this series of questions (with answers) is shown below.
<img width="596" height="103" alt="Screenshot 2026-04-07 134726" src="https://github.com/user-attachments/assets/37ee621c-e367-4ba2-8d8a-7d1f9b653b67" />

* If you want to edit the inventory of items in the supply log then you can simply select that option, choose the item from a list you can select from, and then tell the system how many of that item should be in the inventory.
<img width="776" height="541" alt="Screenshot 2026-04-07 134613" src="https://github.com/user-attachments/assets/0b6afb48-b5e7-4796-a926-0900fd0e4f55" />
<img width="795" height="83" alt="Screenshot 2026-04-07 134630" src="https://github.com/user-attachments/assets/85e4cd86-ed91-43d0-a998-93ee08e1f0b3" />

* If you want to view the exact supply log listing of supplies and you select that option you will get a listing of everything in the supply log one at a time with the amount of each item as seen below.
<img width="717" height="531" alt="Screenshot 2026-04-07 134758" src="https://github.com/user-attachments/assets/d4e8027a-bffc-4125-89b3-e3a6d9987297" />

## Tracking Medical Information

* After selecting the Track Medical Information option you will face a submenu for items to manage that looks as follows:
<img width="257" height="98" alt="Screenshot 2026-03-20 182359" src="https://github.com/user-attachments/assets/72b4db0f-e388-4800-866c-663021bfc719" />

### Appointments

* If you choose to manage appointments you will be given a menu with a few options for managing appointments that looks like this:
<img width="240" height="112" alt="Screenshot 2026-03-20 182407" src="https://github.com/user-attachments/assets/629d7ce6-1ead-422b-9826-f6a85682639f" />

* If there are appointments and you view appointments you will get a screen that looks like this with appointments in a numbered list that are either scheduled or completed and tell what the reason is and when the appointment is (day and time).
<img width="258" height="395" alt="Screenshot 2026-03-20 182603" src="https://github.com/user-attachments/assets/0046363d-27bc-478e-af2b-0b4acf801ee2" />

* If you choose to add an appointment, you will have to answer a small series of questions to add your appointment. Those questions include what the reason is, what year, month, and day the appointment is scheduled for, and finally the time of the appointment - first listing the hour of the appointment and then the minutes. You will hit enter after each entry. IMPORTANT: You give the hour in 24 hour format, so 6 PM would be 18. The program will not take an AM or PM input, simply the hour of the appointment (and then the minutes). An example entry to these series of questions is shown below.
<img width="806" height="116" alt="Screenshot 2026-03-20 182503" src="https://github.com/user-attachments/assets/c904b0d6-12bd-4e01-bd26-c447d1d28aa6" />

* If you wish to mark an appointment complete you will select the menu from a selection menu like the one below, provided you have appointments added.
<img width="288" height="239" alt="Screenshot 2026-03-20 182531" src="https://github.com/user-attachments/assets/27d778e1-941d-4bca-92db-ae3cf47e8c41" />

* If you want to remove an appointment, you use the drop down menu to select an appointment that has already been made to remove. See the below example to see how the menu will look. 
<img width="234" height="212" alt="Screenshot 2026-03-20 182620" src="https://github.com/user-attachments/assets/1c565903-6282-4d00-8b2f-59615447f17e" />

* Every selection menu has a return to the previous menu option as you can see in the images above.

### Medications

* If you choose to manage medications you will be given a menu with a few options for managing medications that looks like this:
<img width="262" height="127" alt="Screenshot 2026-03-20 182650" src="https://github.com/user-attachments/assets/036065e3-6c32-4897-98de-80bba58b1af5" />

* If you select to view the medications that are in the log, you'll get something like this.
<img width="409" height="76" alt="Screenshot 2026-03-20 182655" src="https://github.com/user-attachments/assets/b42db2eb-ee92-49fe-9785-640f4c43dcdb" />

* If want to add a medication you have to answer what the medication is, hit enter, and then tell how many times a day it is administered.
<img width="374" height="74" alt="Screenshot 2026-03-20 182737" src="https://github.com/user-attachments/assets/c636554e-99b6-42c1-ba20-5f0369911817" />

* If you want to remove a medication you will get a selection menu that includes all the current medications that the dog is taking to select one to remove.
<img width="137" height="50" alt="Screenshot 2026-03-20 182751" src="https://github.com/user-attachments/assets/0bde171a-d3f9-4e60-9b09-f9098814deb8" />

* If you want to view the medication reminders it will give you a list with the medication name and how many times you need to administer each medication.
<img width="346" height="50" alt="Screenshot 2026-04-22 182905" src="https://github.com/user-attachments/assets/1ac38346-eb16-43ec-8c16-d09505879b81" />


### Vaccinations

* If you choose to manage vaccinations you will get a menu like this:
<img width="322" height="170" alt="Screenshot 2026-04-07 133910" src="https://github.com/user-attachments/assets/986c3e46-b537-48d9-8ebe-1d95d7941668" />

* If you want to view the vaccinations given up to this point and you select that you will get a screen like this with the current vaccinations recorded:
<img width="524" height="188" alt="Screenshot 2026-04-07 133918" src="https://github.com/user-attachments/assets/83d29f4c-605d-4278-8a78-e4f92ee0b8e1" />

* If you want to get a reminder about when recurring vaccinations need to be scheduled and then given to the dog, you can select the view vaccination reminder option and it will provide you with a screen that shows what vaccines the dog has been given that are recurring, when the dog received them, and when you should schedule another one based on the recurrence time for that vaccine in the system. See below image for an example.
<img width="826" height="196" alt="Screenshot 2026-04-07 133936" src="https://github.com/user-attachments/assets/8b01a152-8816-46ab-8c1b-4640a981430b" />

* If you want to add a vaccination and select that option you will be asked a series of questions to enter it into the system, including the type, date it was administered, whether it is recurring or not, and if recurring how long until the next vaccination should be given. Please note the recurrence time needs to be given in months.
<img width="763" height="171" alt="Screenshot 2026-04-07 134139" src="https://github.com/user-attachments/assets/123c6c26-d3b9-4aa2-bdac-a929180a5be9" />

## Track Exercise

* You will first face a submenu that looks like this where you can choose what to do:
<img width="325" height="158" alt="Screenshot 2026-04-07 135132" src="https://github.com/user-attachments/assets/25edbdfd-ae33-458d-ba8b-4dfe52c1c66f" />

* When you select to add a walk for the day you simply have to give the number of minutes you walked the dog; the system will automatically record today's date. See the below example. 
<img width="463" height="48" alt="Screenshot 2026-04-07 135146" src="https://github.com/user-attachments/assets/d4a0f503-8aff-4c82-ac5b-fb311ef29ec2" />

* If you choose to view the walks for the day the system will show you all of the walks in the walk log for that day. 
<img width="414" height="77" alt="Screenshot 2026-04-07 135154" src="https://github.com/user-attachments/assets/e6815af1-dc92-42bd-8111-ea77bfd36a8b" />

* Finally, if you choose to see all the walks recorded for the week, the system will show you all of the walks in the log in the order they were entered for that week, and tells you the date and time of the walk and how long the dog was walked for each entry. The system considers the week to start on Sunday, so it will show you all of the walks from Sunday of that week up to the day you currently are on. See the picture below.
<img width="528" height="560" alt="Screenshot 2026-04-07 135213" src="https://github.com/user-attachments/assets/79fa1894-3d4c-4cd2-bc56-7fa72df95fb4" />

