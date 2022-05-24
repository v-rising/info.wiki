Type: EventNotFoundException


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.EventNotFoundException
	System.Void .ctor(System.String path)

		System.String string = System.String.Concat("[FMOD] Event not found '", path, "'") //(String str0, String str1, String str2)

		base..ctor(string) //(String message)
		this.Path = path



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.EventNotFoundException
	System.Void .ctor(System.Guid guid)

		System.String string = guid.ToString("b") //(String format)

		System.String string2 = System.String.Concat("[FMOD] Event not found ", string) //(String str0, String str1)

		base..ctor(string2) //(String message)
		this.Guid = constant13
		return


