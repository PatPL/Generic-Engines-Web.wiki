## Setup

To add a new model to the website, you need Typescript compiler (And therefore Node.js), the model (.mu and .dds texture files), Blender, and [Blender's mu addon](https://github.com/taniwha/io_object_mu). I suggest using VSCode for file editing.

In this example I'll add an 'LV-NX4 "Fat Mun" Atomic Rocket Motor' from SXT.

Use CMD to navigate to the directory with 'tsconfig.json' file, and run 'tsc -w' command. This will compile Typescript into Javascript on the fly. Keep the terminal open. (Or open the project's folder in VSCode, and type 'tsc -w' in the terminal (Ctrl + `)).

## Adding the new model's template

First, add a new entry to the bottom of the 'Model' enum in Enums/Model.ts. I chose name 'NERVAwide'. This is the unique ID used to recognize the model.

![](https://imgur.com/AN1ZE0Q.png)


Then, navigate to the Data/ModelInfo.ts file. Add a new object to the bottom of the 'models' array. VSCode should let you know of any missing properties. I'll describe every property later. You can also look for a template on the bottom of the file. I'll use the template in this guide.

![](https://imgur.com/tOb0a1F.png)

## Filling out the properties

### The comment
Currently, the 'models' array is not indexed. This might change in the future. For now it's important to keep Model enum and the array synchronized. That's why you should type the name of the model in the comment.

`//Model.NERVAwide`