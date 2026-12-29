FIXTRACK

A single-file issue and maintenance tracker for communities and facilities. Residents report problems, staff work on them, and both can discuss each ticket.

This is a prototype. All data and access checks live in the browser, so do not use it with real passwords or sensitive reports.


FEATURES

Resident and Staff accounts.
Tickets with category, location, priority, safety flag and optional anonymous display.
Suggestions for possible duplicates while you type a new report.
A dashboard with counts, search, filters, sorting and table or card views.
SLA breach alerts, ticket chat and an activity timeline.
FAQ page, light and dark themes, and a layout that fits phones and computers.


GETTING STARTED

There is no build step or server.

1. Save the code as index.html.
2. Open it in a modern browser. You need an internet connection for the styling and font.
3. Register an account. There are no demo users or sample tickets.

To register as staff, choose Staff / Admin and enter the access code STAFF123.


HOW TO USE: EVERYONE

Sign up and sign in
1. Select "Need an account? Register".
2. Enter your name, email and a password of at least 6 characters.
3. Choose your role, then select Register.

Report a problem
1. Select New Report.
2. Enter a title (at least 5 characters), location and category.
3. If a similar ticket appears, select Open and Join, then select Affects Me Too.
4. Otherwise, choose a priority and describe the problem (at least 10 characters).
5. Tick Submit Anonymously or Safety Risk if needed.
6. Select Submit Ticket.

Find a ticket
Use the search box, the status buttons or the priority filter on the Dashboard. Select a column heading to sort, or select Cards to change the view.

Follow a ticket
Open it to see its details, chat and timeline. Type a message and select Send. In table view, the Open button gives you a quick chat window.


HOW TO USE: RESIDENTS

When your ticket is marked Resolved, open its full page. Select "Confirm It's Fixed" to close it, or "Still Broken" to reopen it.


HOW TO USE: STAFF

1. Open an Open ticket and select Start Work.
2. Post updates in the chat.
3. When the work is done, select Mark as Fixed.
4. The reporter then confirms the fix or reopens the ticket.

To set any status directly, use the quick chat window in table view, choose a status and select Save Status Changes.


WHO CAN DO WHAT

All signed-in users can create tickets, see every ticket and chat, and comment.
Users can join other people's tickets until they are closed.
Only staff can start work, mark tickets as fixed or set any status.
On the full ticket page, only the reporter can confirm or reopen a resolved ticket.


DUE DATES AND SLA RULES

Safety tickets are set to High priority and are due in 24 hours.
All other tickets, including High priority, are due in 3 days.
A ticket is overdue when its due time has passed and it is not Resolved or Closed.
A ticket breaches SLA when it is High or Safety, is Open or In Progress, and is more than 24 hours old or overdue.


DATA STORAGE

Data is saved in the browser's local storage, so it is not shared between devices or browsers. It uses these keys:

fixtrack_users_v3 (accounts)
fixtrack_session_v3 (signed-in user)
fixtrack_reports_v3 (tickets, messages and timelines)
fixtrack_theme_v3 (theme choice)

To reset the app, remove these keys using your browser's developer tools.


CONFIGURATION

In the script, change STAFF_CODE to set the staff registration code, or CATEGORIES to edit the ticket categories.


KNOWN LIMITATIONS

Passwords are stored in plain text.
The staff code is visible in the source and on the registration screen.
Role checks can be bypassed by editing browser storage.
Anonymity is partial. A reporter's name still appears if they send a message, confirm a fix or reopen the ticket. It is also saved with the ticket.
Sorting by priority treats Low and Medium as equal.
Changing the theme on a ticket page returns you to the dashboard.
The Tailwind CDN script is meant for development, not production.


BEFORE PRODUCTION

Add a server with a shared database.
Check logins and roles on the server, and hash passwords.
Protect anonymous reporters' identities on the server.
Compile Tailwind as part of a build.


BUILT WITH

HTML, JavaScript, Tailwind CSS and browser local storage.
