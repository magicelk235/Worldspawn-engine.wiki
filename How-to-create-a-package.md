`in data/packages add a new folder with your package name`
`in the package you have to create 3 folders and 2 files`

`settings.yaml:`
`name: "package"`
`version: v1.0.0`
`author: "my name"`

`start.py:                                                               `
`this file is the code that runs when a new world is created if you want to add something specific this is the file for it                                                      `

`assets:`
`images/this is the folder for every image                                                                              `
`sounds/this is the folder for every sound`
`you can modify anything you want in images and sounds(add folders name it whatever you like it doesnt matter) `

`static:`
`this folder is for storing classes/or other varbs(lists,sets,dict whatever) without id or data that already set(items,recipes,biomes) it works like this                                            `
`static/GROUPNAME/NAME.py,ANOTHERNAME.py`

`dynamic:`
`this folder is for storing classes and only classes like entities tiles projectiles players they must inherent from at least data/default/runnable.py and above(aliveObject,npcObject...)                                                                           `
`it works like this`
`dynamic/GROUPNAME/                                                                                                                `
`base.py # very important!! this file is the base object that every other file in the group inherent from it                                   `
`NAME.py ....`

`important!!!:`
`in static and dynamic every file must have a function named "getObject" that returns the class or var you want this is for creating getters without it the code will break`