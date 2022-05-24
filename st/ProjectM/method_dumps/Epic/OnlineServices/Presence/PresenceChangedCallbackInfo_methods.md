Type: PresenceChangedCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	Epic.OnlineServices.EpicAccountId get_PresenceUserId()
		Epic.OnlineServices.EpicAccountId PresenceUserId = this.<PresenceUserId>k__BackingField
		return PresenceUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Void set_PresenceUserId(Epic.OnlineServices.EpicAccountId value)
		this.<PresenceUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Presence.PresenceChangedCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local4

		    T value2 = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = local9

		    T value3 = .Value

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<PresenceUserId>k__BackingField = local12
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_1848182E3
            endif
		endif
        

		T value = .Value
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = PresenceChangedCallbackInfoInternal

		T value2 = .Value

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		this.<LocalUserId>k__BackingField = PresenceChangedCallbackInfoInternal

		T value3 = .Value

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		this.<PresenceUserId>k__BackingField = PresenceChangedCallbackInfoInternal
		return

		INSN_1848182E3:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceChangedCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


