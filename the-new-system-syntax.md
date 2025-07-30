`
worldspawn/
	save/
		settings/ #coming soon
		world name/
			settings:
				name: "world n"
				bannedPlayers: {"ID"}
				bannedIPs: {"0.0.0.0"}
				seed: 123456789
				userID: "1234567890"
				address: 0.0.0.0/5555
				type: host/client
				packages: ["worldspawn","MYPACKAGE"]
				packageLinks: ["MYPACKAGE":"DOWNLOADLINK"]
			log.txt:
				every event in text and time 
			players/# here the players data is saved by ids
			dimensions/
				overworld/
					chunk_X_Y.pkl
					
	data/
		default/#This is the most important data every simple thing is in there
		media/#This is the output core,they are loader
		packages/
			#This is the folder for loading packages, they are the actual content of the game
			package/
				dynamic/ # have id
					tiles/
						baseObject.py # the base object for 
				static/ # does not have id
					items/
						breed.py
				assets/
					images/...
					sounds/...
	platform.py/ #this is where everything run in `