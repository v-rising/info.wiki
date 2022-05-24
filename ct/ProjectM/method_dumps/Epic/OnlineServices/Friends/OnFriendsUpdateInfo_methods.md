Type: OnFriendsUpdateInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	Epic.OnlineServices.EpicAccountId get_LocalUserId()
		Epic.OnlineServices.EpicAccountId LocalUserId = this.<LocalUserId>k__BackingField
		return LocalUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void set_LocalUserId(Epic.OnlineServices.EpicAccountId value)
		this.<LocalUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	Epic.OnlineServices.EpicAccountId get_TargetUserId()
		Epic.OnlineServices.EpicAccountId TargetUserId = this.<TargetUserId>k__BackingField
		return TargetUserId



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void set_TargetUserId(Epic.OnlineServices.EpicAccountId value)
		this.<TargetUserId>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	Epic.OnlineServices.Friends.FriendsStatus get_PreviousStatus()
		Epic.OnlineServices.Friends.FriendsStatus PreviousStatus = this.<PreviousStatus>k__BackingField
		return PreviousStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void set_PreviousStatus(Epic.OnlineServices.Friends.FriendsStatus value)
		this.<PreviousStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	Epic.OnlineServices.Friends.FriendsStatus get_CurrentStatus()
		Epic.OnlineServices.Friends.FriendsStatus CurrentStatus = this.<CurrentStatus>k__BackingField
		return CurrentStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void set_CurrentStatus(Epic.OnlineServices.Friends.FriendsStatus value)
		this.<CurrentStatus>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal> other)

		if ( != 0)

		    T value = .Value
		      = .

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet({'Helper' (constant value of type Mono.Cecil.TypeReference)}, other) //(IntPtr source, Object& target)
		    this.<ClientData>k__BackingField = other

		    T value2 = .Value
		      = .

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<LocalUserId>k__BackingField = other

		    T value3 = .Value
		      = .

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		    this.<TargetUserId>k__BackingField = other

		    T value4 = .Value
		      = .

		    T value5 = .Value
		      = .
		    this.<CurrentStatus>k__BackingField = value5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_183657E8B
            endif
		endif
        

		this.Set()
		return

		INSN_183657E8B:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.OnFriendsUpdateInfo
	System.Void .ctor()

		base..ctor()
		return


