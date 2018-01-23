# All Form Fitness

## TODO


## Complete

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
* Add random bible versus
    * 1 Corinthians 9:26-27 (NASB) 
        * Therefore I run in such a way, as not without aim; I box in such a way, as not beating the air; but I discipline my body and make it my slave, so that, after I have preached to others, I myself will not be disqualified.
    * 1 Corinthians 6:19-20 (NASB)
        * Or do you not know that your body is a temple of the Holy Spirit who is in you, whom you have from God, and that you are not your own? For you have been bought with a price: therefore glorify God in your body.
    * 1 Corinthians 3:16-17 (NASB)
        * Do you not know that you are a temple of God and that the Spirit of God dwells in you? If any man destroys the temple of God, God will destroy him, for the temple of God is holy, and that is what you are.
* Add copy to menu
* Create and record workout history (most recent first)
* Remove display of current/failed volume
* Update measurements to list most recent first
* Add a link to rate the app
* Re-order default workouts
* Update rate button and add amazon rate button (temporarily hide google button)
* Add touch and hold help on workout screen for starting a workout
* Update Help to be How To
* Add How To for Workout activity
* Add global setting for starting warm up percentage
* Test setting increment/decrement/warmup percentages at 0% and 200% to see if range validation is necessary
* Update default implementation to be more consistent
* Perform analyze action in android studio and make corrections
* Add green color to reps button
* Check for new/edited weight being outside of the min/max weight
* Add range checking for exercise fields
* Add ability to add a not at the end of the workout that is saved to the workout history
* Add How To to home screen with very short high level instructions
* Change wording in How To on workout screen to use the word "workout" less
* Add play/go icon to workouts screen to start a workout
* Remove Start Workout option for workout options menu
* Change Edit to Rename in option menu for programs, workouts, exercises and measurements
* Try to add play icon to how to and help messages instead of saying "start button"
* Fix 1 lb, 1 rep, failed workout bug
* Add Free Weight/Body Weight when creating exercise. Free Weight will configure weight per set. Body Weight will configure reps per set. Need to also support this in Workout and History.
* Comment out MyFitnessPal link
* When creating a program/workout/exercise, automatically enter that item on create
* Update workouts and exercises titles
* Update failed volume to be success volume for accurate PR calculations
* Fix reps bug on body weight workout
* Remove My Fitness Pal from help
* In defaults, change military press to overhead press
* Finalize logo
* Update default programs to just be bodyweight and freeweight programs, freeweight should be 4 wu and 6 sets, default warmup percentage should be 20
* Fix warm-up calculations
* Update description and bullets on amazon appstore
* Update amazon screen shots
* Fix rate on amazon button
* Add blue padding to amazon icons
* Change default decrease percentage to 20%
* Improve performance time when finishing a workout
* Add notes preview to the history page
* Update default programs to included more exercises and few sets per exercise
* Add splash screen
* Improve startup time
* Make media volume the default
* Add configurable tempo timer
* Improve backup performance speed
* Improve create exercise speed
* Add setting to keep screen on
* Remove Instagram

## Release Checklist

* Update release version
* Update android version code
* Update app store button
* Update app store help

# Andriod Asset Studio

## TODO

## Complete

* Fork repo
* Create gh-pages branch
* Update README link to use nateg5
* Update links in html pages to go back to nateg5

# Notes

## Android Commands

If the app gets the 300 second timeout waiting for the AVD error then run the following commands from C:\Users\<username>\AppData\Local\Android\sdk\platform-tools after clicking run and while it is waiting.
    
    adb kill-server
    adb forward --remove-all

Another solution is that once the AVD has started, you can just kill abd.exe in task manager and then restart the app. When the app restarts it will see the running AVD and connect to it.

# Amazon

## Description

### Original

The best app for making progress towards gaining strength, gaining muscle and losing fat! All Form Fitness works great for people that are new to fitness and those that have years of experience. You can customize the app for the type of workouts you prefer. The app automatically tracks your workouts and increases your weight and reps on exercises as you get stronger. You can also track your body measurements and use the HIIT Timer for cardio. If you have any suggestions for improving the app please leave a review when rating the app. Written reviews will be used to add app features requested by users.

### New

Auto-regulated linear progression is what makes All Form Fitness the best app for building muscle, gaining strength and losing fat. The app will automatically increase or decrease the weight you lift based on the number of set and reps you complete. This auto-regulation will ensure you make consistent and continual progress towards your goals without the risk of over-training or frustration of hitting plateaus. Combine this with the ability to create customized programs and you have the number one app for reaching your goals. All Form Fitness also gives the athlete the options to program free weight or body weight exercises, track your workout history, track your body measurements and has a convenient HIIT Timer for cardio. If you have any suggestions for improving the app please leave a review when rating the app. Written reviews will be used to add app features requested by users.

## Bullets

### Original

* Custom programs
* Auto-regulated linear progression
* Free weight exercises
* Body weight exercises
* Workout history
* Body measurement tracking

### New

* Auto-regulated linear progression
* Custom programs
* Free weight exercises
* Body weight exercises
* Workout history
* Body measurement tracking