### What is SourceBox?

SourceBox is a SIL VM. What is that, you ask? Well, it's a Source interpreter! You can now run Source code in real time.

### Using SourceBox in the [Command Line]( Getting Started With Source)

1. Download SourceBox [here](https://drone.io/github.com/iconmaster5326/SourceBox/files).
2. Create a new folder called `plats`. Put SourceBox.jar in there.
3. From the folder containing `plats`, run Source like so:  
`java -jar Source.jar -libs plats -p SourceBox <your file> -run`
4. If your program had any `print`s, you should see a window pop up with output.

### Using SourceBox in [SourceBench]( Getting Started With SourceBench)

1. Download SourceBox [here](https://drone.io/github.com/iconmaster5326/SourceBox/files).
2. Go into the `BenchData` folder SourceBench creates when you run it. Place SourceBox.jar in the `libs` folder.
3. Run SourceBench. SourceBox should now be an option in the Platform dropdown menu.
4. Select SourceBox as your platform, and hit 'Run'.
5. If your program had any `print`s, you should see a window pop up with output.