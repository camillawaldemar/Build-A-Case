# Can a robot file our supplier invoices?

Hansen & Co. A/S (fictional) receives all supplier documents through its scanning bureau, ScanDocs, which forwards each scanned PDF from one fixed email address. An accounts payable clerk currently saves every PDF in the correct supplier folder by hand. The CFO wants a robot to take over, but nothing may be filed incorrectly: anything the robot cannot handle with certainty must go to a person.

Robotic process automation (RPA) tools such as Microsoft Power Automate follow fixed rules. You are not expected to know Power Automate. An LLM will guide you through building the robot, and you will then test whether an LLM could have done the robot's job instead.

## Starting materials

- `emails/`: one folder for each of 10 test emails, each designed to test the filing rules. In each folder, `EMAIL.txt` contains the sender, recipient, subject and text of the email. All other files in the folder are the attachments.
- `llm_input.csv`: 50 emails from an ordinary month at ScanDocs, as a table, for Task 4.
- `llm_answer_key.csv`: the correct outcome for each of the 50 emails. Do not give this file to the LLM.

## Setup

1. Create a new, free Gmail account for this exercise, for example `scandocs.yourname@gmail.com`. This is your **ScanDocs Gmail**: every email you send from it counts as an email from the scanning bureau.
2. Sign in to [Power Automate](https://make.powerautomate.com) and Outlook with your SDU account. Check that an environment is selected in the top-right corner of Power Automate. Open OneDrive once before you start.
3. Allow pop-up windows for Power Automate and Outlook in your browser. Sign-in windows for connections open as pop-ups.
4. In Outlook, create three folders: `Test inbox`, `Processed` and `Manual review`.
5. Send the 10 emails in `emails/`. For each folder, write the email exactly as described in `EMAIL.txt` and attach every other file in the folder. Then move all 10 emails to `Test inbox`.
6. Check that `Test inbox` contains 10 emails: 9 from your ScanDocs Gmail and 1 from your SDU address.

## Filing rules

The robot must move an email to `Manual review` if any of the following applies:

1. The sender is not your ScanDocs Gmail.
2. The subject does not have three parts separated by `|`: document type, supplier and document number.
3. The document type is not *Invoice* or *Credit note*. Ignore upper and lower case and extra spaces.
4. The supplier is not *Nordic Office Supply*, *Funen Energy* or *CleanPro Services*.
5. The email does not have exactly one PDF attachment. Attachments that are not PDFs are ignored.

Otherwise, the robot must save the PDF in OneDrive as `/Invoices/<Supplier>/<Supplier>_<Document type>_<Number>.pdf` and move the email to `Processed`. Use the spelling of document types and suppliers given in the rules.

## Tasks

1. Before you build anything, write down the expected outcome for each of the 10 emails according to the filing rules.
2. Build the robot as an instant cloud flow in Power Automate with the help of a general-purpose LLM, such as Claude or ChatGPT:
   - Give the LLM the filing rules and ask it to plan the flow step by step.
   - Ask it to write every expression you need, and paste them into your flow.
   - When something fails, give the LLM the error message or the run output and ask it to fix the problem.
   - Store the address of your ScanDocs Gmail in a variable called `ApprovedSender` and check the sender against this variable.
   - Do not use AI actions inside the flow. The robot must follow fixed rules.
3. Run the robot on `Test inbox` and compare the result with your expected outcomes. Fix the robot until every email ends up in the right place.
4. Test whether an LLM could replace the robot. Write a prompt that asks an LLM to apply the filing rules to the emails in `llm_input.csv` and return the decision, rule number and file path for each email. Run your prompt in three separate chats with the same model and compare each run with `llm_answer_key.csv`.

## Deliverables

- Your expected outcome for each of the 10 emails you sent.
- Screenshots of your flow, your OneDrive `Invoices` folder and your Outlook `Manual review` folder after the final run.
- Two examples from your conversation with the LLM.
- The prompt you used in Task 4.
- How many of the 50 emails the LLM handled correctly in each of the three runs.
- One paragraph explaining when a rule-based robot is the better choice and when an LLM is, based on your results.
