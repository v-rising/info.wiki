Type: MagicaAvatarAccess


	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarAccess
	MagicaCloth.MagicaAvatarRuntime get_Runtime()
		MagicaCloth.MagicaAvatar owner = this.owner
		MagicaCloth.MagicaAvatarRuntime runtime = owner.runtime
		runtime.owner = owner
		MagicaCloth.MagicaAvatarRuntime runtime2 = owner.runtime
		return runtime2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarAccess
	System.Void SetParent(MagicaCloth.MagicaAvatar avatar)
		this.owner = avatar



	Generated Pseudocode:

	Declaring Type: MagicaCloth.MagicaAvatarAccess
	System.Void .ctor()

		base..ctor()
		return


