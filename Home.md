Welcome to the Lettertray wiki! This is an informational resource on how to use the application.

## About This Application

Lettertray is a desktop application that automatically organizes your files/folders based on your given instructions. The app largely runs in the background without user input, and as such, it is recommended that you enable the app to launch upon login. The app will both sort pre-existing files within the folders you assign it to sort, as well as any files that you add to said folder.



## Using the Editor


The Editor, or the main window, is the primary interface where users can designate what folders to organize, and where files should be sent. It takes shape as an interactive, editable flow graph users can explore and modify at their own will.

The crux of the flow graph system are **nodes and edges**. Nodes are small, connectable blocks that each represent a specific folder you want involved in the sorting process. Edges are the lines that connect individual nodes together, and represent a "rule" on how the application should be sorting files within these particular folders. The yellow triangle on each node can be used to begin a connection of two nodes, while the blue circle on the right end represents the receiving end of the edge. 

To create nodes, you can use the "Add Folder" button to select whichever folder you wish to be involved in the organization process.

To create an edge, begin dragging from the yellow triangle of the node you want to sort files from and attach it to the blue circle of the folder where you want to move files/directories to. Upon attaching the two ends, you will receive a prompt on what "rules" you want to apply on this edge. You can apply rules such as "move all .pdf files" or "move files that start with 'Report'", and even add multiple per connection.

<div>
<img width="580" height="335" alt="Screenshot 2026-09-19 at 5 46 58 PM" src="https://github.com/user-attachments/assets/b135cfa9-d709-4531-ab4e-5b8b69655440" />
</div>

Within this example, there are two nodes, representing the folders "originDirectory" and "newDirectory" within the user's storage. There is an edge connecting the two, and this edge contains two "rules". What the edge tells us is that if any file in **originDirectory** starts with the word "IMG", or is a .png file, that file will automatically move to **newDirectory**. For example, a png file inside originDirectory called "logo.png" would be automatically moved to newDirectory. Likewise, a file called "IMG_5000.jpg" would also be transported to newDirectory since it starts with the word "IMG".


When the user is done editing their rules, they can hide the Editor window from the Taskbar (Windows), Dock (Mac) while keeping the app active through the "Hide Editor button", or the red button at the top left. The Editor window can be reopened by using the app's icon on the **System Tray**.
