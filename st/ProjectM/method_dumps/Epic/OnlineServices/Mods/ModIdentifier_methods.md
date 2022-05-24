Type: ModIdentifier


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.String get_NamespaceId()
		System.String NamespaceId = this.<NamespaceId>k__BackingField
		return NamespaceId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void set_NamespaceId(System.String value)
		this.<NamespaceId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.String get_ItemId()
		System.String ItemId = this.<ItemId>k__BackingField
		return ItemId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void set_ItemId(System.String value)
		this.<ItemId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.String get_ArtifactId()
		System.String ArtifactId = this.<ArtifactId>k__BackingField
		return ArtifactId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void set_ArtifactId(System.String value)
		this.<ArtifactId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.String get_Title()
		System.String Title = this.<Title>k__BackingField
		return Title



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void set_Title(System.String value)
		this.<Title>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.String get_Version()
		System.String Version = this.<Version>k__BackingField
		return Version



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void set_Version(System.String value)
		this.<Version>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Mods.ModIdentifierInternal> other)

		if ( != 0)

		    T value = .Value
		      = .
		      = .
		    ulong local3 = 0

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<NamespaceId>k__BackingField = other

		    T value2 = .Value
		      = .
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ItemId>k__BackingField = other

		    T value3 = .Value
		      = .
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ArtifactId>k__BackingField = other

		    T value4 = .Value
		      = .

		    System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Title>k__BackingField = other

		    T value5 = .Value
		      = .

		    System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Version>k__BackingField = other
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_184CE9603
            endif
		endif
        

		this.Set()
		return

		INSN_184CE9603:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModIdentifier
	System.Void .ctor()

		base..ctor()
		return


