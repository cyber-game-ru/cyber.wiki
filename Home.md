using System.IO;

string line, Text;
FileStream filestr = new FileStream(@"путь к файлу с форматом", FileMode.Open);
StreamReader file = new StreamReader(filestr, Encoding.UTF8);
while ((line = file.ReadLine()) != null)
{
                       Text = Text + line + "\n";
} 