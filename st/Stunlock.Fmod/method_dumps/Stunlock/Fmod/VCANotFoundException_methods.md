Type: VCANotFoundException


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.VCANotFoundException
	System.Void .ctor(System.String path)

		System.String string = System.String.Concat("[FMOD] VCA not found '", path, "'") //(String str0, String str1, String str2)

		base..ctor(string) //(String message)
		this.Path = path


