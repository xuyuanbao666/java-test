<h1 align="center">Java in 21 Lessons</h1>

<p align="center">Twenty-one Java examples with matching practice tasks and expected results.</p>

<p align="center">
  <a href="src/Lesson01_Variables.java">Lesson 1</a> &nbsp;·&nbsp; <a href="https://github.com/xuyuanbao666/java-test/releases/tag/v1.0.0">Source ZIP</a> &nbsp;·&nbsp; <a href="https://github.com/xuyuanbao666/java-test/actions/workflows/checks.yml">JDK 17 checks</a> &nbsp;·&nbsp; <a href="README.md">简体中文</a>
</p>

<p align="center">
  <img src="docs/readme/learning-path.svg" width="100%" alt="Lessons 1–6 cover syntax, 7–12 objects, 13–18 core APIs and 19–21 networking, JDBC and build tools.">
</p>

## Run lesson 1

Use JDK 17 at the repository root. Some examples use text blocks. The source and console messages include Chinese text, so use UTF-8 when compiling.

```sh
mkdir -p build/classes
javac -encoding UTF-8 -d build/classes src/*.java
java -cp build/classes Lesson01_Variables
```

<details>
<summary>Windows PowerShell</summary>

```powershell
New-Item -ItemType Directory -Force -Path build/classes | Out-Null
$files = (Get-ChildItem -Path src -Filter '*.java' -File).FullName
javac -encoding UTF-8 -d build/classes $files
java -cp build/classes Lesson01_Variables
```

</details>

Look for `98.6°F = 37.0°C` in the output. Change the Fahrenheit value to 32 and recompile. The result should be 0.0°C. To continue, run `java -cp build/classes Lesson02_Operators`.

## Practice by topic

Start with syntax in lessons 1–6, then work through objects in 7–12 and core APIs in 13–18. The final three exercises involve a local network, test database and build tools. Keep your solutions in a separate working directory.

| Lesson | Try this |
| --- | --- |
| [01 · Variables](src/Lesson01_Variables.java) | Convert 125 minutes to 2 hours and 5 minutes. |
| [02 · Operators](src/Lesson02_Operators.java) | Divide 7 by 2 using integer and floating-point operands. Expect 3 and 3.5. |
| [03 · Conditionals](src/Lesson03_IfElse.java) | Check that 59 fails and 60 passes. |
| [04 · Loops](src/Lesson04_Loop.java) | Add the even numbers from 1 to 100. Expect 2,550. |
| [05 · Arrays](src/Lesson05_Array.java) | Find the maximum of [-7, -2, -8]. Expect -2. |
| [06 · Methods](src/Lesson06_Method.java) | Overload area for a square of side 4 and a 3 × 5 rectangle. Expect 16 and 15. |
| [07 · Classes and objects](src/Lesson07_ClassAndObject.java) | Create two books. Rename one without changing the other. |
| [08 · Encapsulation](src/Lesson08_Encapsulation.java) | Reject a withdrawal of 30 from a balance of 20 and preserve the balance. |
| [09 · Inheritance](src/Lesson09_Inheritance.java) | Read an inherited name and a grade from a derived class. |
| [10 · Polymorphism](src/Lesson10_Polymorphism.java) | Use the same base reference to call two different animal sounds. |
| [11 · Interfaces](src/Lesson11_Interface.java) | Apply a 20% discount to 1,000 cents. Expect 800. |
| [12 · Abstract classes](src/Lesson12_AbstractClass.java) | Implement a triangle with base 6 and height 4. Expect an area of 12. |
| [13 · Core classes](src/Lesson13_CommonClasses.java) | Reverse Java17 with a StringBuilder. Expect 71avaJ. |
| [14 · Exceptions](src/Lesson14_Exception.java) | Parse 42, x and 0. Keep two numbers totaling 42. |
| [15 · File I/O](src/Lesson15_FileIO.java) | Round-trip two UTF-8 lines through a temporary file. |
| [16 · Collections](src/Lesson16_Collection.java) | Count a, b, a in a map. Expect two occurrences of a and one of b. |
| [17 · Generics](src/Lesson17_Generic.java) | Return the first item of a nonempty list while retaining its type. |
| [18 · Threads](src/Lesson18_Multithreading.java) | Join two threads after 1,000 atomic increments each. Expect 2,000. |
| [19 · Networking](src/Lesson19_Network.java) | Echo ping on a loopback-only socket using an assigned port. |
| [20 · JDBC](src/Lesson20_JDBC.java) | Use a parameterized lookup against a test database. Verify one row and no rows. |
| [21 · Build tools](src/Lesson21_BuildTools.java) | Build a separate Hello class with Maven or Gradle and repeat from a clean build. |

The repository also includes [App.java](src/App.java).

## License

The original Java examples, exercises and explanations are covered by the [MIT License](LICENSE). Include the copyright and permission notices with copies or substantial portions of the material.

The JDK, database drivers and external tools retain their own licenses.
