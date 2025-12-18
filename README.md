<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Ticket Lifecycle: Intake Through Resolution</h1>
This tutorial outlines the lifecycle of a ticket from intake to resolution within the open-source help desk ticketing system osTicket.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (22H2)

<h2>Ticket Lifecycle Stages</h2>

- Intake - Inception/creation of ticket on our Helpdesk site, or created via email.
- Assignment and Communication - Ticket assigned and communication has been established between the agent and the end-user.
- Working the Issue - Helpdesk Agent works and troubleshoots the issue.
- Resolution - Ticket has been resolved and is acknowledged by the Agent and end-users.

<h2>Lifecycle Stages</h2>

<p>
<img width="1014" height="619" alt="2" src="https://github.com/user-attachments/assets/772452fe-b916-4fe8-909c-ab7eb5466456" />

<img width="1072" height="710" alt="1" src="https://github.com/user-attachments/assets/b1b6f7ff-a280-48a5-8426-dcea5681af32" />

</p>
<p>
Having OsTicket installed and gathering an understanding of OsTicket post-installation, we can proceed with creating a ticket in our newly created Helpdesk! We will create a ticket, observing it's properties and understanding communication between agent and end-user. First we will create a ticket as an end-user using the OsTicket end-user link (links below for reference).
  
-  Admin/Analyst Login Page: http://localhost/osTicket/scp/login.php 
-  End Users osTicket URL: http://localhost/osTicket 
</p>
<br />

<p>
<img width="843" height="990" alt="3" src="https://github.com/user-attachments/assets/92d2fd73-5d77-4985-8980-53c9bc2abc83" />

</p>
<p>
In this example, Frank (an end-user) is not able to access the Online Banking site on his end. He created a ticket, entered his contact information, the relevant Help Topic, and the issue summary/ description.
</p>
<br />

<p>
<img width="1008" height="373" alt="4" src="https://github.com/user-attachments/assets/3138146f-8a51-49bd-9de7-805f4fe34149" />

</p>
<p>
Here we are logged in the Agent Panel in OsTicket and observe Frank's ticket in our open ticket dashboard.
</p>
<br />

<p>
<img width="980" height="624" alt="5" src="https://github.com/user-attachments/assets/9b9d7b71-8fa8-4f00-a536-49c922987535" />


</p>
<p>
Clicking into Frank's ticket, we now have the ability as an agent to set the Priority of the ticket, the Department, who this ticket is assigned to, the Help Topic, and the SLA.
</p>
<br />

<p>
<img width="956" height="699" alt="5" src="https://github.com/user-attachments/assets/f22f95a5-1f49-4b85-a3de-8f9eeaddf375" />


</p>
<p>
Here we assigned this ticket to Jane for high-priority inquiries. We also set the SLA to Sev-A, indicating this ticket is of high priority, as it affects the team's access to the banking portal, making this fall under the Business Critical Outage topic.
</p>
<br />

<p>
<img width="948" height="544" alt="6" src="https://github.com/user-attachments/assets/25fa9b98-b9be-4c11-b306-633cb4bdae26" />

</p>
<p>
Now that this ticket has been assigned to Jane, we can observe the communication between me and the end-user. My comment is addressing his concern as an Admin, providing him with confirmation of an investigation into his inquiry. Additionally, we can see the steps taken to configure the ticket's SLA, priority, and who it is assigned to.
</p>
<br />

<p>
<img width="959" height="848" alt="7" src="https://github.com/user-attachments/assets/147e2fcb-8b75-4e5a-bcd4-999feb66c487" />

</p>
<p>
Jane (the Agent) noticed this ticket in her dashboard and addressed the concern swiftly, effectively answering the end-user's inquiry and resolving the ticket. We can see this ticket's status as being set to closed. This now concludes the ticket lifecycle process.
</p>
<br />
