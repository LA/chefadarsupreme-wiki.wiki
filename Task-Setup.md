* Note: In order to create a task, you **must** make an item first. Refer to the item setup page to learn how to do this.
* Click on the task once created to make any edits to the task you may have. 
* To fill out each field, follow the steps below:
1. Site: Select Supreme (Guide for Supreme online only)
2. Item: Select one of the items that you made during item setup
3. Profile: Select one of the profiles you made during profile setup
4. Specific Proxy: This is if you would like the task to use a specific proxy while monitoring/checking out. This is an optional field, can be left blank. User:pass or Ip Auth proxy can be put here. Refer to the Settings page of this guide for more information on entering proxies. 
5. Optional Timer: If you would like to schedule your tasks to start at a specific time, fill this field out. If you will be at the bot at drop time to start tasks then you do not need to do this. Each field (HH, MM, and SS) are 2 digits long. It is in 24 hour format. (Ex. 11 05 20, would be 11:05:20 AM)
6. Refresh Delay: Enter the delay you want the task to refresh at. This is in milliseconds. For example, if you put 1000, the task would refresh every second. The recommended refresh delay is: 300
7. Checkout Delay: Enter the delay you want the task to wait before it checks out. This is in milliseconds. For example, if you put 1000, the task would wait one second before submitting order. The recommended checkout delay is: 0
8. Parse Method: Refer to the Parse Method/Variant Page for information on each method and when you should use each. 
9. Captcha Bypass: For all your tasks or almost all of your tasks, you want to have captcha bypass selected. As of now, it is not patched, so use it to your advantage.
10. Mass Update: Select this if you want the task to be affected by a mass update (explained later in this page). If you want the task to keep running the way you set it up, then don't select it.
11. Use Proxy From List: Select this if you want the task to use monitor proxies from the list. If you don't select this, it will refresh using the specific proxy if you entered one or on your Local IP.
12. Safe Mode: Does not work with variant mode! If selected, the bot will do everything Supreme expects from requests and force a 2250ms Checkout Delay. This mode is not necessary, but you may want to try with the low sellout times recently.

* Other Parts of the Task Screen:
1. Start/Stop All: Starts/Stops all the tasks currently present on the screen
2. Create Task: Allows you to make a task, refer to the info above on how to create your task
3. Clear All: Clears all tasks currently present on the screen
4. Mass Update: When you click this, you are prompted to enter a variant or direct link of an item. Once you do this and click Send to Mass Update Tasks, all of the tasks with mass update selected in the create task screen will be affected
5. Mobile Visualizer: Use this mostly on hyped drops, where Supreme might try to mess with bots. Around drop time, open the mobile visualizer and refresh continuously until new items appear. If your tasks don't pick up the hyped item, navigate to the item using the visual monitor and click send to mass update tasks to change the link of all those tasks. 