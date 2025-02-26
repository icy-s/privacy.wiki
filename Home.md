This Python script (smoking.py) gathers user input to generate a privacy policy in both JSON and HTML formats. It ensures that the provided email is valid and prompts the user for information regarding data collection, usage, storage duration, and cookie preferences.

<br>

Here’s how it works:

1. The script prompts the user to enter the company name, email address, details about data collection, usage, data retention period, and cookie preferences.
The email is checked to ensure it contains the "@" symbol.

2. The input data is saved in a JSON file (privacy_template.json).

3. The script uses a pre-defined HTML template (privacy_template.html) to dynamically insert the collected information into the HTML structure.

4. After the files are generated, the script saves them and confirms their successful creation with a message.


<br>



How to run this script:

1. Open program of your choice (Thonny/Visual Studio).

2. Click File -> Open and select the .py file.

3. In Thonny, you can run the script by pressing F5 or clicking Run button (green triangle).<br>
In Visual Studio, you also can run file by clicking green Run button.