Type: SystemNotInitializedException


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.SystemNotInitializedException
	System.Void .ctor(FMOD.RESULT result, System.String location)
		  = location.

		System.String string = FMOD.Error.String()

		System.String string2 = System.String.Format("[FMOD] Initialization failed : {2} : {0} : {1}", "[FMOD] Initialization failed : {2} : {0} : {1}", string, location) //(String format, Object arg0, Object arg1, Object arg2)

		base..ctor(string2) //(String message)
		this.Location = location
		this.Result = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.SystemNotInitializedException
	System.Void .ctor(System.Exception inner)

		base..ctor("[FMOD] Initialization failed", inner) //(String message, Exception innerException)
		return


