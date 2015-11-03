#Prequisites:
- [Oracle Java 8](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html)
- [32-Bit Libraries](http://askubuntu.com/questions/454253/how-to-run-android-sdk-in-ubuntu-64-bits)

#Instructions:
1. Install Oracle Java 7 (might as well install 8 also if you want)
	- `sudo add-apt-repository ppa:webupd8team/java`
	- `sudo apt-get update`
	- `sudo apt-get install oracle-java7-installer`
	- `sudo apt-get install oracle-java8-installer`
		- make sure java oracle 8 is the main java jdk
2. Install 32-bit libraries (assuming 12.04 or 14.04 ubuntu)
	- `sudo apt-get install libc6:i386`
	- `sudo apt-get install libncurses5:i386`
	- `sudo apt-get install libstdc++6:i386`
	- `sudo apt-get install lib32z1`
3. Install Android Studio..
	- `sudo add-apt-repository ppa:paolorotolo/android-studio`
	- `sudo apt-get update`
	- `sudo apt-get install android-studio`
4. Install the update that pops up (would be 1.0.2)
5. Install the SDK Manager and install
	- API 16 to the most recent (21 atm)
	- Google Play Services
	- Google Repositories
	- ... pretty much everything kinda a little
	
Do not open the project until you do all of these steps....