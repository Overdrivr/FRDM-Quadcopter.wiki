1. Download the sensor fusion library for Kinetis MCUs from [Freescale's website](http://www.freescale.com/webapp/sps/site/overview.jsp?code=XTRSICSNSTLBOX&fsrch=1&sr=1&pageNum=1)

2. Run the executable and install it (it's actually only decompressing files in a folder). Choose a path without special characters.

3. Open CodeWarrior. File -> Import. In the "General" (?) section, choose "existing project" (?). Go to the folder where you installed/decompressed the executable and select the folder CodeWarrior/FRDM_KL26Z (or the one associated with the name of your board if not using KL26Z).

4. Right click on ProcessorExpert->Generate Processor expert code

5. Your project is ready. Return to [Freescale's page](http://www.freescale.com/webapp/sps/site/overview.jsp?code=XTRSICSNSTLBOX&fsrch=1&sr=1&pageNum=1), and go to the Online training (middle column at the bottom). Register then read the powerpoint, which is stuffed with good information.
