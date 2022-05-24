Type: PresenceModificationDataRecordId


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId
	System.String get_Key()
		System.String Key = this.<Key>k__BackingField
		return Key



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId
	System.Void set_Key(System.String value)
		this.<Key>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Presence.PresenceModificationDataRecordIdInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<Key>k__BackingField = local4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1848195C9
            endif
		endif
        

		T value = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<Key>k__BackingField = PresenceModificationDataRecordIdInternal
		return

		INSN_1848195C9:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModificationDataRecordId
	System.Void .ctor()

		base..ctor()
		return


