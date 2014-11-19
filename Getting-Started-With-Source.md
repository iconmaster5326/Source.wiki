_Note: This is a guide for using the Source command line. [SourceBench]( Getting Started With SourceBench) is recommended if you want try out Source._

1. Download Source.jar [here]( https://drone.io/github.com/iconmaster5326/Source/files).
2. On the command line, run:  
`java -jar Source.jar`
3. You'll get a bunch of command line options. Remember those.
4. For now, create a file called `hello.src` in your Source directory. Fill it with this:
    <pre>
    @export
    function hello() {
        print("Hello, Source!")
    }
    </pre>
5. Call Source.jar like so:  
`java -jar Source.jar hello.src -o out.txt`
6. Source should have created a file called out.txt. Look into it. That's some compiled code!
7. To show the output on the command line instead of in a file, do this:  
`java -jar Source.jar hello.src -show`
8. Congratulations! You are now a Source user.