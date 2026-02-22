# Welcome to the CS690-FinalProject for Gabriel Dannemiller wiki! My scenario and also my requirements are listed below.

## Scenario: A Day in the Life of Liam

Morning

Liam wakes up to Bella, his energetic Labrador, jumping on the bed. He smiles and pats her head but quickly wonders, “Did I give her flea medicine this month?”

He checks the box on the counter and realizes he didn’t mark the date the last dose was given. “I’ll write it down later,” he mutters, rushing to get ready for work.


Late Morning

At work, Liam’s phone buzzes with a message from his vet. “Bella’s annual vaccination is due soon. Call to schedule an appointment.” Liam makes a mental note but knows he might forget.

“I need to track all of her health stuff in one place,” he thinks.


Lunch

Over lunch, Liam chats with his coworker Sofia, who has a cat. “I track Max’s weight and meals in an app,” Sofia says. “It helps me know if he’s eating too much or too little.”

Liam nods, thinking it’d be great to track Bella’s meals and exercise too. “Sometimes I forget if she’s had enough walks for the day,” he admits.


Afternoon

On his way home, Liam stops at the pet store to grab dog food. Standing in the aisle, he hesitates. “Am I running low on treats or just food?” he wonders. He grabs both, just to be safe.


Evening

After dinner, Liam takes Bella for a walk and decides to skip the park today. “I think she got enough exercise this week,” he tells himself, but he isn’t sure. Back home, he flips through Bella’s vet papers and realizes they’re scattered and incomplete.

“I need to track her health and activities better,” he thinks, jotting down a rough plan in his notebook.

## Business Requirement
 
Create a software to track and manage a dog's health, activities, and supply to help the user keep this information organized and reduce forgetfulness of it.

## Use cases
* UC1: Manage Supply Inventory
	* [FR1: List low supply items](https://github.com/catholicbatman/CS690-FinalProject/issues/1)
	* [FR2: Add item to supply inventory](https://github.com/catholicbatman/CS690-FinalProject/issues/2)
	* [FR3: View exact inventory](https://github.com/catholicbatman/CS690-FinalProject/issues/3)
	* [FR4: Edit inventory for a selected item](https://github.com/catholicbatman/CS690-FinalProject/issues/4)
* UC2: Track Medical Information
	* [FR5: Selection screen for appointments, vaccinations, and medications](https://github.com/catholicbatman/CS690-FinalProject/issues/5)
	* [FR6: View vet appointments (current or past)](https://github.com/catholicbatman/CS690-FinalProject/issues/6)
	* [FR7: Add vet appointment (date, reason, time)](https://github.com/catholicbatman/CS690-FinalProject/issues/7)
	* [FR8: Mark Appointment complete](https://github.com/catholicbatman/CS690-FinalProject/issues/8)
	* [FR9: Remove Appointment](https://github.com/catholicbatman/CS690-FinalProject/issues/9)
	* [FR10: Record a vaccination(type, date, if recurring, recurrence time)](https://github.com/catholicbatman/CS690-FinalProject/issues/10)
	* [FR11: Vaccination reminders](https://github.com/catholicbatman/CS690-FinalProject/issues/11)
	* [FR12: Vaccination history](https://github.com/catholicbatman/CS690-FinalProject/issues/12)
	* [FR13: View current medications](https://github.com/catholicbatman/CS690-FinalProject/issues/13)
	* [FR14: Add/remove medications](https://github.com/catholicbatman/CS690-FinalProject/issues/14)
	* [FR15: Medication administration reminders](https://github.com/catholicbatman/CS690-FinalProject/issues/15)
	* [NFR1:PER1: Adding appointments, medications, and vaccinations in the record will take the system less than 5.0 seconds on average per addition.](https://github.com/catholicbatman/CS690-FinalProject/issues/16)
* UC3: Track Exercise
	* [FR16: Record a walk (data, time-walked)](https://github.com/catholicbatman/CS690-FinalProject/issues/17)
	* [FR17: View walks recorded today](https://github.com/catholicbatman/CS690-FinalProject/issues/18)
	* [FR18: View recorded walks for the week](https://github.com/catholicbatman/CS690-FinalProject/issues/19)
* UC4: Control Meal Records
	* [FR19: View daily meal log](https://github.com/catholicbatman/CS690-FinalProject/issues/20)
	* [FR20: Add meal to log (type, date/time)](https://github.com/catholicbatman/CS690-FinalProject/issues/21)
* UC5: Track dog physical information
	* [FR21: View dog weight history](https://github.com/catholicbatman/CS690-FinalProject/issues/22)
	* [FR22: Add new dog weight to history (date, weight)](https://github.com/catholicbatman/CS690-FinalProject/issues/23)

## Constraints

* The UI will be console-based.
* You have to use dotnet latest version (10 currently).

## Prototype

<img width="1013" height="1007" alt="image" src="https://github.com/user-attachments/assets/5454989a-e26a-4b02-82c0-d4e935e033de" />

## Prioritization and Reasoning

### Use Cases

* High Priority: UC1, UC2 
Reasoning: Both of these use cases are the most important for the user (Liam) because they might mean the difference between the dog surviving or not since they have to do with managing the medical issues and having food supply. So while all of the use issues are things the user requested these two take top priority.

* Medium Priority: UC3
Reasoning: Tracking the dog's exercise is valuable for it's health and requested by the user (Liam), but not as important as medical issues or food supply, however it is more important than the dog's weight and meal recording. 

* Low Priority: UC4, UC5
Reasoning: Managing the meals in a log and tracking the dog's weight are requested by the user and provide valuable intel for tracking of foods the dog is eating as well as weight but that is not as important as exercise or medical needs.

### Functional Requirements

* High Priority: FR2, FR3, FR4, FR6, FR7, FR13, FR14, FR15, FR16, FR17
Reasoning: These functional requirements focus on the most critical aspects of the software for Liam's needs for his dog, namely, managing food inventory, medications, veterinary appointments, and recording exercise.

* Medium Priority: FR1, FR10, FR11, FR12, FR18, FR19, FR20, FR21, FR22, NFR1
Reasoning: These functional requirements are things that add to the high priority requirements to make them more expansive or provide additional functionality, such as listing low supply items, recording meal information, and viewing a weekly walk record, however these are not as significant as the high priority one and therefore are a lower priority. The nonfunctional requirement is placed here because although it is important that the system record medical information into the logs quickly, it's not critical to be super fast as long as it works initially for the user, but it is necessary to eventually get it to be quickly responsive as the medical aspects of the dog are the most important.

* Low Priority: FR5, FR8, FR9
Reasoning: These functional requirements are kind of like the icing on the cake. The provide some additional things that aren't strictly necessary but help with functionality and make the system use easier for the user. These include things like marking an appointment complete or removing one, and having a nice selection screen.

