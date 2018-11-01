* **Variants:**
- These are a faster way of monitoring/checking out products on Supreme recently implemented in most bots
- These are put in the Keyword section when making an Item 
- They can be found in the #keywords channel of the discord
- Be sure to only use the variants for your region
- They are generally 5 digits long
- Input them in this format: **v:variantID (Ex. v:12345)**
- These can be used for JP, US, and EU as of now
- They can also be used when mass updating tasks
- Variants and keywords cannot be monitored in the same task

* **Parse Methods:**
- There are 4 different parse methods in this bot: Desktop, Mobile Task, Mobile Monitor, and Combined API
1. Desktop: This monitors for the product through the desktop API. Make sure at least some of your tasks have this parse method. 
2. Mobile Monitor: For all tasks with this parse method, they will be controlled by a single monitor of the mobile API. This means that all tasks with this selected will monitor the mobile API and will pickup the item for the specific task at the same time as all the other tasks with this selected, since it is a shared monitor
3. Mobile Task: This monitors for the product through the mobile API as well. However, the tasks with this method are not on a single shared monitor, they each will have their own individual monitor
4. Combined API: This method is especially useful when Supreme uploads products earlier or later to a specific API. However, this can combat that by monitoring both the desktop and mobile APIs to ensure the product is picked up when it actually drops. Note that this is not an official API, just a monitor that watches both the desktop and mobile APIs. 