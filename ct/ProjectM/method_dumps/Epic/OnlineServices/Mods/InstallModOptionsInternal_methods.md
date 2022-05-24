Type: InstallModOptionsInternal


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.InstallModOptionsInternal
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.InstallModOptionsInternal
	System.Void set_Mod(Epic.OnlineServices.Mods.ModIdentifier value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.ModIdentifierInternal, Epic.OnlineServices.Mods.ModIdentifier>()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.InstallModOptionsInternal
	System.Void set_RemoveAfterExit(System.Boolean value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.InstallModOptionsInternal
	System.Void Set(Epic.OnlineServices.Mods.InstallModOptions other)

		if (other != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		    Epic.OnlineServices.Mods.ModIdentifier Mod = other.<Mod>k__BackingField

		    this.Mod = Mod

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.InstallModOptionsInternal
	System.Void Set(System.Object other)

		if (other == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0
		endif
        

		this.Set()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.InstallModOptionsInternal
	System.Void Dispose()

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return


