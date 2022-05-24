Type: BankLoadException


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.BankLoadException
	System.Void .ctor(System.String path, FMOD.RESULT result)
		  = result.

		System.String string = FMOD.Error.String()

		System.String string2 = System.String.Format("[FMOD] Could not load bank '{0}' : {1} : {2}", path, "[FMOD] Could not load bank '{0}' : {1} : {2}", string) //(String format, Object arg0, Object arg1, Object arg2)

		base..ctor(string2) //(String message)
		this.Path = path
		this.Result = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.BankLoadException
	System.Void .ctor(System.String path, System.String error)

		System.String string = System.String.Format("[FMOD] Could not load bank '{0}' : {1}", path, error) //(String format, Object arg0, Object arg1)

		base..ctor(string) //(String message)
		this.Path = path
		this.Result = 28
		return


