<h1>To-Do List</h1>
Our project idea will be a reminder/to-do list system. This will be similar to trello but more organized and team oriented. 
<h4>Group/Team system</h4>
A user will be able to create a new group in which they can invite other users to join. The groups will be able to share reminders and to-do lists to get a certain project/task done. There will be owners of lists and contributors who can modify the list. 
<ul><li>As a user, I will be able to create a group and invite others to join</li>
<li>As a user, I can add tasks to the to-do lists for the group to work on</li>
<li>As a user, I can create a new list to add tasks so that multiple tasks can be grouped and organized can be organized</li>
<li>As a user, I can mark tasks as 'in progress' so that the rest of the group knows I am working on it</li>
<li>As a user, I can mark tasks as complete so that the rest of the group knows it is done</li></ul>
<h4>Permissions</h4>
Users will have set permissions as to how they can interact with the lists such as adding/removing, editing or just marking completion. 
<ul><li>As a group owner, I will be the admin for the project so that I can control user permissions</li>
<li>As a project admin, I can grant users the right to add or delete tasks or to modify a tasks completion status</li>
<li>As a project admin, I can grant other users as project admins</li></ul>
<h4>Notifications</h4>
Notifications can be sent out by email so that users who do not frequent the site will be able to stay up to date with a project. 

<h3>Requirements:</h3>
3 column to-do list:
<ol><li>List of tasks assigned by team members</li>
<li>List of work in progress</li>
<li>List of completed tasks</li></ol>

Use of pubsub:<br>
When someone marks assignment as done, everyone subscribed to the channel will be notified of completion