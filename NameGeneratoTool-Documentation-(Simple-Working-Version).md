| Emmanuel Roberson |
| :---          	|
| s188038     	|
| Intro to C#  |

## I. Requirements

1. Description of Problem

	- **Winform Application**: 

	- **Problem Statement**: Create an tool using Winform Application
	- **Problem Specifications**: C# Tool Application can load, edit, and resave to a file using serialization and deserialization to demonstrate successful operation of your application

2. Input Information
- Mouse Input

3. Output Information
- String is displayed upon the "Generate" button clicked.
- Xml file is saved to the directory.
   
4. User Interface Information
	- User has a total of 5 buttons to click.
        - Generate button
        - Save button
        - Load button
        - File Button
        - Name Generated Button

## II. Design

1. _System Architecture_

| IBaseNameBuildable
|:-----------
| - GeneratebaseName(int length) : string
| 

|IPrefixable
|:------------
|- Add Prefix(ref string str) : void
|- Prefixes: string[]

|ISuffixable
|:------------
|- AddSuffix(ref string str): void
|- Suffixed: string[]

|BaseNameBuilder : IBaseNameBuildable
|:------------
|- consonants: string[]
|- vowels: string[]
|+ BaseNameBuilder()
|+ RandConsonant: string
|+ RandVowel: string
|- GenerateBaseName(int length): string

|nameGeneratorForm : Form
|:------------
|+ RandomNameBuilder: RandomNameGenerator
|+ nameGenerated: string
|+ nameGeneratorForm()
|- button2_Click(object sender, EventArgs e): void
|- button1_Click(object sender, EventArgs e): void
|- Form1_Load(object sender, EventArgs e): void 
|- nameGeneratedButton_Click(object sender, EventArgs e): void
|- menuStrip1_ItemClicked(object sender, ToolStripItemClickedEventArgs e): void
|- saveToolStripMenuItem_Click(object sender, EventArgs e): void
|- loadToolStripMenuItem_Click(object sender, EventArgs e): void

| PrefixList: IPrefixable
|:-----------
| - rand: Random
| - AddPrefix(ref string str): void
| + Prefixes: string[]

| PRogram
|:-----------
| + Print(string str): void
| - Main(string[] args): void

| RandomNameGenerator
|:-----------
| - _name: string
| + prefixes: IPrefixable 
| + suffixes: ISuffixable
| + nameBuilder: IBaseNameBuildable
| + nameLength: int
| + Name: string
| + GenerateName(): string

| SuffixList : ISuffixable
|:-----------
| - rand : Random
| + Suffixes : string[]

| NameContainer
|:------------
| + name: string
| + nameLength: int

1. _User Interface GIF_

- ![GIF](https://media.giphy.com/media/3d72EdulkgexwyHgtr/giphy.gif)

1. _Object Information_
 	- Class
    	-  **Name**: IBaseNameBuildable
          	-  Description: Interface for Generating a base name
        	-  Base Class: 
        	- **Attributes**:
            	- Name:
                	- Description: 
                	- Type: 
                	- Range of Acceptable Values: 

        	- **Operations**:
            	- Prototype: GenerateBaseName(int length)
                	- Description: Generates a base name
                	- Pre-Condition: N/A
                	- Post-Condition: A string is returned
                	- Visibility: Public
            	               	 
 	- Class
    	-  **Name**: IPrefixable
        	-  Description: Holds an array of prefixes
        	- Base Class:
        	- **Attributes**:
            	- Name: Prefixes
                	- Description: Holds a string array 
                	- Type: Propertu
                	- Range of Acceptable Values: Any String Array

        	- **Operations**:
            	- Prototype: AddPrefix(ref string str)
                	- Description: Adds a prefix to a string
                	- Pre-Condition: N/A
                	- Post-Condition: A string is returned
                	- Visibility: Public

	- Class
    	-  **Name**: ISuffixable
        	-  Description: Holds an array of suffixes
        	- Base Class: 
        	- **Attributes**:
            	- Name: Suffixes
                	- Description: Holds a string array 
                	- Type: Property
                	- Range of Acceptable Values: Any string array

        	- **Operations**:
            	- Prototype: AddSuffix(ref string str)
                	- Description: Adds a suffix to a string 
                	- Pre-Condition: N/A
                	- Post-Condition: A string is returned
                	- Visibility: Public

	- Class
    	-  **Name**: BaseNameBuilder
        	-  Description: Builds the base of a name
        	- Base Class: IBaseNameBuildable
        	- **Attributes**:
            	- Name: rand
                	- Description: Random number generator
                	- Type: Random
                	- Range of Acceptable Values: Any Random value

            	- Name: consonants
                	- Description: Array of consonants
                	- Type: String Array
                	- Range of Acceptable Values: Any string array

            	- Name: vowels
                	- Description: Array of vowels 
                	- Type: String Array
                	- Range of Acceptable Values: Any String Array 

            	- Name: RandConsonant
                	- Description: Returns a random consonant
                	- Type: Property
                	- Range of Acceptable Values: any String

            	- Name: RandVowel
                	- Description: Returns a random consonant 
                	- Type: Property
                	- Range of Acceptable Values: any String

        	- **Operations**:
            	- Prototype: BaseNameBuilder()
                	- Description: Constructor
                	- Pre-Condition: N/A
                	- Post-Condition: Fields are initialized
                	- Visibility: Public

            	- Prototype: GenerateBaseName(int length)
                	- Description: Generates a base for a name
                	- Pre-Condition: N/A
                	- Post-Condition: A string is generatoed
                	- Visibility: Public

	- Class
    	-  **Name**: nameGeneratorForm
        	-  Description: Winform application
        	- Base Class: Form
        	- **Attributes**:
            	- Name: RandomNameBuilder
                	- Description: The random name generator
                	- Type: RandomNameGenerator
                	- Range of Acceptable Values: Any RandomNameGenerator

        	- **Attributes**:
            	- Name: nameGenerated
                	- Description: Holds the generated name
                	- Type: string
                	- Range of Acceptable Values: any string

        	- **Operations**:
            	- Prototype: nameGeneratorForm()
                	- Description: Constructor
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Public

            	- Prototype: button2_Click(object sender, EventArgs e)
                	- Description: Save Button
                	- Pre-Condition: Button is Clicked
                	- Post-Condition: An Xml file is saved
                	- Visibility: Private

            	- Prototype: button1_Click(object sender, EventArgs e)
                	- Description: Generates the name
                	- Pre-Condition: Button is Clicked
                	- Post-Condition: Name is generated
                	- Visibility: Private

            	- Prototype: Form1_Load(object sender, EventArgs e)
                	- Description: N/A
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Private

            	- Prototype: nameGeneratedButton_Click(object sender, EventArgs e)
                	- Description: N/A
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Private

            	- Prototype: menuStrip1_ItemClicked(object sender, ToolStripItemClickedEventArgs e)
                	- Description: N/A
                	- Pre-Condition: N/A
                	- Post-Condition: N/A
                	- Visibility: Private

            	- Prototype: saveToolStripMenuItem_Click(object sender, EventArgs e)
                	- Description: Saves the name to an xml file
                	- Pre-Condition: Button is clicked
                	- Post-Condition: Xml file is saved
                	- Visibility: Private

            	- Prototype: loadToolStripMenuItem_Click(object sender, EventArgs e)
                	- Description: Loads a previoiusly saved Xml file
                	- Pre-Condition: Button is clicked
                	- Post-Condition: 
                	- Visibility: Private

	- Class
    	-  **Name**: PrefixList
        	-  Description: Holds an array of prefixes
        	- Base Class: IPrefixable
        	- **Attributes**:
            	- Name: rand
                	- Description: Random number generator
                	- Type: Random
                	- Range of Acceptable Values: Any Random value

            	- Name: Prefixes
                	- Description: Holds an array of prefixes 
                	- Type: string[]
                	- Range of Acceptable Values: Any string array 

        	- **Operations**:
            	- Prototype: AddPrefix(ref string str)
                	- Description: Adds a prefix to the string
                	- Pre-Condition: N/A
                	- Post-Condition: A prefix is added to the string
                	- Visibility: Public

	- Class
    	-  **Name**: Program
        	-  Description: N/A
        	- Base Class:
            	- Name: _name
                	- Description: Holds the name generated 
                	- Type: string
                	- Range of Acceptable Values: any string value

            	- Name: prefixes
                	- Description: Holds the prefixes
                	- Type: IPrefixable
                	- Range of Acceptable Values: Any IPrefixable value

            	- Name: suffixes
                	- Description: Holds the suffixes 
                	- Type: ISuffixable
                	- Range of Acceptable Values: Any Suffixable Value

            	- Name: nameBuilder
                	- Description: Builds the name that is generated
                	- Type: IBaseNameBuildable
                	- Range of Acceptable Values: Any IBaseNameBuildable value 

            	- Name: nameLength
                	- Description: Length of the name generated 
                	- Type: int
                	- Range of Acceptable Values: Any integer

            	- Name: Name
                	- Description: Sets the value for _name 
                	- Type: Property
                	- Range of Acceptable Values: Any string 

        	- **Operations**:
            	- Prototype: GenerateName
                	- Description: Generates the name
                	- Pre-Condition: N/A
                	- Post-Condition: A string is returned
                	- Visibility: Public

	- Class
    	-  **Name**: SuffixList
        	-  Description: Holds an array of suffixes
        	- Base Class: ISuffixable
        	- **Attributes**:
            	- Name: rand
                	- Description: Random number generator
                	- Type: Random
                	- Range of Acceptable Values: Any Random value

            	- Name: Suffixes
                	- Description: Holds an array of suffixes
                	- Type: string[]
                	- Range of Acceptable Values: Any string array 

        	- **Operations**:
            	- Prototype: AddSuffix(ref string str)
                	- Description: Adds a suffix to the string
                	- Pre-Condition: N/A
                	- Post-Condition: A suffix is added to the string
                	- Visibility: Public

- Class
    	-  **Name**: NameContainer
        	-  Description: Holds the name and the length of a name
        	- Base Class: 
        	- **Attributes**:
            	- Name: name
                	- Description: Holds the data for a name
                	- Type: string
                	- Range of Acceptable Values: Any string value

            	- Name: nameLength
                	- Description: Holds the length of the name
                	- Type: string[]
                	- Range of Acceptable Values: Any integer value


## III Implementation Documentation

**IBaseNameBuildable.cs**
```c#
namespace IntroToCSharp
{
    public interface IBaseNameBuildable
    {
        string GenerateBaseName(int length);
    }
}
```

**IPrefixable.cs**
```c#

namespace IntroToCSharp
{
    public interface IPrefixable
    {
        void AddPrefix(ref string str);

        string[] Prefixes { get; set; }
    }
}
```
**ISuffixable.cs**
```c#
namespace IntroToCSharp
{
    public interface ISuffixable
    {
        void AddSuffix(ref string str);

        string[] Suffixes{ get; set; }
    }

}
```

**BaseNameBuilder.cs**
```c#
using System;

namespace IntroToCSharp
{
    public class BaseNameBuilder : IBaseNameBuildable
    {

        private string[] consonants = new string[157];
        private string[] vowels = new string[103];

        Random rand = new Random();

        //reference: https://docs.google.com/spreadsheets/d/1K0wAiYK7E9vOz3iQrcHnCfab6TBLh7GnjLx6tlPvZI0/edit?usp=sharing
        public BaseNameBuilder()
        {
            int consonantIndexesFilled = 0;
            int vowelIndexesFilled = 0;
            // loops with more than one assignment operations have letters the same frequency

            //vowel assignments
            {
                for (int i = vowelIndexesFilled; i < vowelIndexesFilled + 33; i++)
                    vowels[i] = "e";

                vowelIndexesFilled += 33;

                for (int i = vowelIndexesFilled; i < vowelIndexesFilled + 21; i++)
                    vowels[i] = "a";

                vowelIndexesFilled += 21;

                for (int i = vowelIndexesFilled; i < vowelIndexesFilled + 19; i++)
                    vowels[i] = "o";

                vowelIndexesFilled += 19;

                for (int i = vowelIndexesFilled; i < vowelIndexesFilled + 18; i++)
                    vowels[i] = "i";

                vowelIndexesFilled += 18;

                for (int i = vowelIndexesFilled; i < vowelIndexesFilled + 7; i++)
                    vowels[i] = "u";

                vowelIndexesFilled += 7;

                for (int i = vowelIndexesFilled; i < vowelIndexesFilled + 5; i++)
                    vowels[i] = "y";

                vowelIndexesFilled += 5;
            }

            //consonant assignments
            {
                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 23; i++)
                    consonants[i] = "t";

                consonantIndexesFilled += 23;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 18; i++)
                    consonants[i] = "n";

                consonantIndexesFilled += 18;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 16; i++)
                    consonants[i] = "s";

                consonantIndexesFilled += 16;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 16; i++)
                    consonants[i] = "h";

                consonantIndexesFilled += 16;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 16; i++)
                    consonants[i] = "r";

                consonantIndexesFilled += 16;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 11; i++)
                    consonants[i] = "d";

                consonantIndexesFilled += 11;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 10; i++)
                    consonants[i] = "l";

                consonantIndexesFilled += 10;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 7; i++)
                    consonants[i] = "c";

                consonantIndexesFilled += 7;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 6; i++)
                    consonants[i] = "m";

                consonantIndexesFilled += 6;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 6; i++)
                    consonants[i] = "w";

                consonantIndexesFilled += 6;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 6; i++)
                    consonants[i] = "f";

                    consonantIndexesFilled += 6;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 5; i++)
                    consonants[i] = "g";

                consonantIndexesFilled += 5;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 5; i++)
                    consonants[i] = "p";

                consonantIndexesFilled += 5;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 4; i++)
                    consonants[i] = "b";

                consonantIndexesFilled += 4;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 2; i++)
                    consonants[i] = "v";

                consonantIndexesFilled += 2;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 2; i++)
                    consonants[i] = "k";

                consonantIndexesFilled += 2;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 1; i++)
                    consonants[i] = "j";

                consonantIndexesFilled += 1;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 1; i++)
                    consonants[i] = "x";

                consonantIndexesFilled += 1;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 1; i++)
                    consonants[i] = "q";

                consonantIndexesFilled += 1;

                for (int i = consonantIndexesFilled; i < consonantIndexesFilled + 1; i++)
                    consonants[i] = "z";
            }
        }

        public string RandConsonant
        {
            get { return consonants[rand.Next(0, consonants.Length)]; }
        }

        public string RandVowel
        {
            get { return vowels[rand.Next(0, vowels.Length)]; }
        }

        string IBaseNameBuildable.GenerateBaseName(int length)
        {

            string baseName;

            int consonant = rand.Next(0, consonants.Length);

            int vowel = rand.Next(0, vowels.Length);

            //initializes baseName with wither a vowel or consonant
            baseName = (length % 2 == 0) ?
                consonants[consonant].ToUpper() :
                vowels[vowel].ToUpper();

            //i is set to length % 2 so it will follow it up with the alternate type of letter
            for (int i = length % 2; i < length; i++)
            {
                consonant = rand.Next(0, consonants.Length);
                vowel = rand.Next(0, vowels.Length);

                baseName += (i % 2 != 0) ? consonants[consonant] : vowels[vowel];
            }

            return baseName;
        }
    }
}
```

**Form.cs**
```c#
using System;
using System.IO;
using System.Windows.Forms;
using System.Xml.Serialization;
using System.Xml;
using IntroToCSharp;

namespace NameGeneratorProject
{
    public partial class nameGeneratorForm : Form
    {

        public RandomNameGenetator RandomNameBuilder;
        public string nameGenerated;

        public nameGeneratorForm()
        {
            InitializeComponent();
            RandomNameBuilder = new RandomNameGenetator
            {
                nameBuilder = new BaseNameBuilder(),
                prefixes = new PrefixList(),
                suffixes = new SuffixList()
            };
        }

        //Save Name
        private void button2_Click(object sender, EventArgs e)
        {
            XmlSerializer serializer = new XmlSerializer(typeof(string));

            var filepath = Path.Combine(Directory.GetCurrentDirectory(), "RandomlyGeneratedName.xml");

            TextWriter writer = new StreamWriter("RandomlyGeneratedName.xml");

            serializer.Serialize(writer, nameGenerated);

            writer.Close();

        }

        //GENERATE NAME
        private void button1_Click(object sender, EventArgs e)
        {
            nameGenerated = RandomNameBuilder.GenerateName();
            nameGeneratedTextBox.Text = nameGenerated;
        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }

        //[No Name Generated]
        private void nameGeneratedButton_Click(object sender, EventArgs e)
        {

        }

        private void menuStrip1_ItemClicked(object sender, ToolStripItemClickedEventArgs e)
        {

        }

        private void saveToolStripMenuItem_Click(object sender, EventArgs e)
        {
            XmlSerializer serializer = new XmlSerializer(typeof(string));

            var filepath = Path.Combine(Directory.GetCurrentDirectory(), nameGenerated + ".xml");

            TextWriter writer = new StreamWriter(nameGenerated + ".xml");

            serializer.Serialize(writer, nameGenerated);
            writer.Close();
        }

        private void loadToolStripMenuItem_Click(object sender, EventArgs e)
        {
            OpenFileDialog ofd = new OpenFileDialog();
            ofd.InitialDirectory = Directory.GetCurrentDirectory();
            ofd.ShowDialog();

            XmlSerializer serializer = new XmlSerializer(typeof(string));
            XmlReader reader = new XmlTextReader(ofd.FileName);
            nameGenerated = (string) serializer.Deserialize(reader);
            reader.Close();
            nameGeneratedTextBox.Text = nameGenerated;
        }
    }
}
```

**PrefixList.cs**
```c#
using System;

namespace IntroToCSharp
{
    class PrefixList : IPrefixable
    {
        Random rand = new Random();
        void IPrefixable.AddPrefix(ref string str)
        {
            int prefixIndex = rand.Next(0, 30);

            // this is so the name wont have a capital letter anywhere but the beginning
            if (prefixIndex < 18)
                str = str.ToLower();

            if (Prefixes[prefixIndex].EndsWith("a")
                || Prefixes[prefixIndex].EndsWith("e")
                || Prefixes[prefixIndex].EndsWith("i")
                || Prefixes[prefixIndex].EndsWith("o")
                || Prefixes[prefixIndex].EndsWith("u")
                || Prefixes[prefixIndex].EndsWith("y"))
            {
                BaseNameBuilder bridgeVowelToConants = new BaseNameBuilder();
                str = bridgeVowelToConants.RandConsonant + str;
            }

            str = Prefixes[prefixIndex] + str;
        }

        public string[] Prefixes { get; set; } =
        {
            "Wes", "Ka", "Yu", "Mc",
            "Ta", "Jam", "Con",
            "Ay", "Har", "Dar",
            "El", "Si", "Fran", "Mon",
            "Aram", "Oli", "Gat", "Lo",
            "","","","","","",
            "","","","","",""
        };
    }
}
```

**Program.cs**
```c#
using System;
using System.Windows.Forms;
using NameGeneratorProject;

namespace IntroToCSharp
{
    class Program
    {
        static public void Print(string str)
        {
            Console.WriteLine(str);
        }

        [STAThread]
        static void Main(string[] args)
        {

            nameGeneratorForm nameGeneratorForm = new nameGeneratorForm();

            Application.EnableVisualStyles();
            Application.Run(nameGeneratorForm);
        }
    }
}
```

**RandomNameGenerator.cs**
```c#
using System;

namespace IntroToCSharp
{
    public class RandomNameGenetator
    {
        private string _name;

        public IPrefixable prefixes;
        public ISuffixable suffixes;
        public IBaseNameBuildable nameBuilder;

        public int nameLength;
        public string Name
        {
            get
            {
                return _name;
            }

            set
            {
                _name = value;
            }
        }

        public string GenerateName()
        {
            Random rand = new Random(DateTime.Now.Millisecond);

            nameLength = rand.Next(1, 3);

            //generates the base name
            Name = nameBuilder.GenerateBaseName(nameLength);

            //adds the prefix
            prefixes.AddPrefix(ref _name);

            //adds the suffix
            suffixes.AddSuffix(ref _name);

            return Name;
        }
    }
}
```

** SuffixList.cs*
```c#
using System;

namespace IntroToCSharp
{
    class SuffixList : ISuffixable
    {
        Random rand = new Random();
        void ISuffixable.AddSuffix(ref string str)
        {
            int suffixIndex = rand.Next(0, 30);

            str += Suffixes[suffixIndex];
        }

        public string[] Suffixes { get; set; } =
        {
            "o", "dule", "ster","son",
            "ard", "iams", "s",
            "es","ing", "smith",
            "an","e", "ins",
            "ell", "er","eaux",
            "berg", "y", "ers",
            "retta","beth","sson","","","","",
            "","","",""
        };
    }
}
```

**NameContainer.cs**
```c#
namespace NameGeneratorProject
{
    public class NameContainer
    {
        public string name;
        public int nameLength;
    }
}

```