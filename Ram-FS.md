### Use the Ram FS

#import the ramfs:
`#import "H/ramfs.h`

#Create a partition:
`Directory Directory(name);`

#Create a file:
`Directory.NewFile(name, extention);`

#Go to a directory:
`Directory.cd(name);`

#List directory:
`Directory.ls();`

#New directory:
`Directory.NewDirectory(Name);`

#Open a file:
`File * name = Directory.open(name,ext);`

#Read a file:
`name.Read();`

#Write a file:

Erase: `name.Write(content);`

Append: `name.Append(content);`
