Just a short howto for using the scala console for the gndata-editor project inside IDEA. This can be very handy for trying out project code in a more interactive way.

1. Go to `File` --> `Project Structure`.
2. Under `Global Libraries` click the `+` button and select `From Maven ...`
3. Enter `org.scala-lang:scala-compiler` in the search field.
4. Select the latest version of the package.

Now there should be a new entry `org.scala-lang:scala-compiler` in your list of global libraries. Close the project structure window by clicking `OK`. Depending on your connection there might be a maven background task running (indicated in the bottom status bar).
Wait until the task is done and open the project structure dialog again.

5. Under `Modules` **select your project**, click the `+` button and select `Scala`.
6. Go to the drop down `Compiler library` and select the previously specified global scala-compiler library.

Close the project structure window by clicking `OK`. Go to the drop down that is right next to your run button in the tool bar and select `Edit Configurations ...`. Click the `+` button in the top left corner and select `Scala Console`. Give the configuration a good name and click `OK`.

Now you should be able to select the configuration and run it.