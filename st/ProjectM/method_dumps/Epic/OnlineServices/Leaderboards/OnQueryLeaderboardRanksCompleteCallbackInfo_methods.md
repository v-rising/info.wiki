Type: OnQueryLeaderboardRanksCompleteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Void Set(System.Object other)

		if (constant2 == 0)
		endif
        

		if (constant6 == 0)
            goto INSN_181A22E6E
        endif

		if ("{il2cpp array field il2cppMethodInfo->}" != other)
            goto INSN_181A22F69
        endif

		INSN_181A22E6E:

		T value = .Value

		T value2 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnQueryLeaderboardRanksCompleteCallbackInfoInternal
		return

		INSN_181A22F69:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


