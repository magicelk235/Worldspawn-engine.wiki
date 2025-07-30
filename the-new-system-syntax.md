`worldspawn/`
	`save/`
		`settings:`
			`//coming soon`
		`world name/`
			`settings:`
				`packages: ["worldspawn","package"] # order matter for overwriting`
				`customPackagesLink: googleDrive/packages # useful for custom online worlds`
				`code: 0:0:0:0/5555 `
				`type: host/client`
				`id: 1234567890`
			`log.txt:`
				`every event`
			`SAVEDDATA`
	`data/`
		`default/#This is the most important data every simple thing is in there`
		`media/#This is the output core loader, images and sounds are loaded in the files soundLoaded and imageLoader`
		`packages/`
			`#This is the folder for loading packages, they are the actual content of the game`
			`package/`
				`dynamic/ # have id`
					`tiles/`
						`baseObject.py # the base object for `
				`static/ # does not have id`
					`items/`
						`wand.py`
				`assets/`
					`images/...`
					`sounds/...`