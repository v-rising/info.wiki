Type: ModInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	Epic.OnlineServices.Mods.ModIdentifier[] get_Mods()
		Epic.OnlineServices.Mods.ModIdentifier[] Mods = this.<Mods>k__BackingField
		return Mods



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	System.Void set_Mods(Epic.OnlineServices.Mods.ModIdentifier[] value)
		this.<Mods>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	Epic.OnlineServices.Mods.ModEnumerationType get_Type()
		Epic.OnlineServices.Mods.ModEnumerationType Type = this.<Type>k__BackingField
		return Type



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	System.Void set_Type(Epic.OnlineServices.Mods.ModEnumerationType value)
		this.<Type>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Mods.ModInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Mods.ModIdentifierInternal, Epic.OnlineServices.Mods.ModIdentifier>()
		    this.<Mods>k__BackingField = local4

		    T value2 = .Value
		    this.<Type>k__BackingField = 0
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184CE9A14
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Mods.ModIdentifierInternal, Epic.OnlineServices.Mods.ModIdentifier>()
		this.<Mods>k__BackingField = ModInfoInternal

		T value2 = .Value
		this.<Type>k__BackingField = value2
		return

		INSN_184CE9A14:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModInfo
	System.Void .ctor()

		base..ctor()
		return


