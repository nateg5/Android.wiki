#Ripped Giant Fitness

##TODO

* Add random bible versus
    * 1 Corinthians 9:26-27 
        * Thus I do not run aimlessly; I do not fight as if I were shadowboxing. No, I drive my body and train it, for fear that, after having preached to others, I myself should be disqualified.
* Add copy to menu
* Maybe create history chart of measurements
* Maybe record history of completed volume and add charting

##Complete

* Create shared preferences framwork
* Create program tracker
* Create auto increase/decrease framework
* Create HIIT timer
* Create instagram account and link from app
* Create app launcher icon
* Add backup/restore
* Add section line separators on home screen
* Rework shared preferences defaults
* Refactor package name to com.rgf.rippedgiantfitness
* Re-save launcher icon images at higher quality
* Reduce APK size, remove unused images
* Add 1% auto increase and 10% auto decrease based on volume
* Remove unused Increment Sets setting
* Fix HIIT timer beep bug on go end
* Add HIT default program with 5 warmups and 1 set
* Add measurements tracker
* Update rest time for HIT default to 120 seconds
* Change Hypertrophy and Strength to 10x10 and 5x5, also remove Abs from the defaults
* Add Help
* Add myfitnesspal button
* Enabled decimal places for measurement entries
* Add support for kgs labels instead of lbs
* Other possible settings, decrement %, increment %
* Update workout screen title
* Add settings text to help screen

#Andriod Asset Studio

##TODO

##Complete

* Fork repo
* Create gh-pages branch
* Update README link to use nateg5
* Update links in html pages to go back to nateg5

#Notes

##Android Commands

Execute these commands from

    C:\Users\<username>\AppData\Local\Android\sdk\tools

###List Android Targets

    android list targets

###Create AVD

    android create avd -n <avd name> -t <target id> -s <skin name> -c <size in MB>M -a

###Create AVD Help

    android create avd -h

###Use Hardware Keyboard

Add to C:\Users\<username>\.android\avd\<avd name>.avd\config.ini

    hw.keyboard=yes