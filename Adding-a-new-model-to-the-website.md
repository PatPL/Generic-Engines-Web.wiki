To understand this guide you'll need to know at least the basics of Blender and Javascript

## Setup

To add a new model to the website, you need Typescript compiler (And therefore Node.js), the model (.mu and .dds texture files), Blender, and [Blender's mu addon](https://github.com/taniwha/io_object_mu). I suggest using VSCode for file editing.

In this example I'll add an 'LV-NX4 "Fat Mun" Atomic Rocket Motor' from SXT.

Start Blender and import the model. Move the model to the (0,0,0) point of the scene. Then, add a cyllinder mesh. Set Vertices to 500, Radius to 0.5, and Depth to 1.0. This will be your reference cyllinder of size 1m x 1m. We'll use it later to find various sizes and positions. Move it to (0,0,0).

![](https://imgur.com/Qr6fhmJ.png)

Use CMD to navigate to the directory with 'tsconfig.json' file, and run 'tsc -w' command. This will compile Typescript into Javascript on the fly. Keep the terminal open. (Or open the project's folder in VSCode, and type 'tsc -w' in the terminal (Ctrl + `)).

![](https://imgur.com/fOlmtyb.png)

## Adding the new model's template

First, add a new entry to the bottom of the 'Model' enum in Enums/Model.ts. I chose name 'NERVAwide'. This is the unique ID used to recognize the model.

![](https://imgur.com/AN1ZE0Q.png)


Then, navigate to the Data/ModelInfo.ts file. Add a new object to the bottom of the 'models' array. VSCode should let you know of any missing properties. I'll describe every property later. You can also look for a template on the bottom of the file. I'll use the template in this guide.

![](https://imgur.com/tOb0a1F.png)

## Filling out the properties

I will fill out the fields in an order, that makes the most sense.

### The comment
Currently, the 'models' array is not indexed. This might change in the future. For now it's important to keep Model enum and the array synchronized. That's why you should type the name of the model in the comment.

`//Model.NERVAwide`

### HiddenMuObjects
GE's engines use neither fairings, nor any additional adaptors. That's why they have to be hidden in game. This array has names of objects, that have to be hidden. Our model has a fairing, so I have to hide it. I find the fairing in the Blender's Outliner, and copy the fairing's name. I paste this name in the array. Then I delete the fairing from the scene. You should also remove any colliders from the scene, as they just obscure the view. Don't type collider's names in the array though.

    HiddenMuObjects: [
        "fairing"
    ],

![](https://imgur.com/03OcLlW.png)