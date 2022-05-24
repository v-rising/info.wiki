Type: BusNotFoundException


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.BusNotFoundException
	System.Void .ctor(System.String path)

		System.String string = System.String.Concat("[FMOD] Bus not found '", path, "'") //(String str0, String str1, String str2)

		base..ctor(string) //(String message)
		this.Path = path


