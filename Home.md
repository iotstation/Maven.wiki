
Manual Installation:MAC OS
Download Maven:

Visit the official Apache Maven download page: Apache Maven Download.  https://maven.apache.org/download.cgi
Under "Files," find the latest stable release and download the ZIP file (e.g., apache-maven-x.x.x-bin.zip).
Extract the ZIP file:

Open Terminal and navigate to the directory where you downloaded the ZIP file.
Use the unzip command to extract the contents (replace x.x.x with the Maven version):
bash
Copy code
unzip apache-maven-x.x.x-bin.zip
Move the Maven folder to a desired location:

Move the extracted folder to a location of your choice (e.g., /usr/local/):
sudo mv apache-maven-x.x.x /usr/local/

Configure Environment Variables:

Open or create the ~/.bash_profile file using a text editor:

nano ~/.bash_profile
Add the following lines to set the environment variables (replace x.x.x with the Maven version):

 export M2_HOME=/usr/local/apache-maven-x.x.x

 export PATH=$PATH:$M2_HOME/bin
Save and close the file. If you used nano, press Ctrl + X, then Y, and finally Enter.

Load the changes to your current session:
source ~/.bash_profile

Verify the Installation:
Open a new Terminal window and run the following command to verify the Maven installation:
mvn -v
This should display Maven's version information, confirming that the installation was successful.