Type: OnQueryLeaderboardUserScoresCompleteCallbackInfo


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	Epic.OnlineServices.Result get_ResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField
		return ResultCode



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Void set_ResultCode(Epic.OnlineServices.Result value)
		this.<ResultCode>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Object get_ClientData()
		System.Object ClientData = this.<ClientData>k__BackingField
		return ClientData



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Void set_ClientData(System.Object value)
		this.<ClientData>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Nullable`1<Epic.OnlineServices.Result> GetResultCode()
		Epic.OnlineServices.Result ResultCode = this.<ResultCode>k__BackingField

		..ctor(ResultCode) //(T value)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Void Set(System.Nullable`1<Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfoInternal> other)

		if ( != 0)

		    T value = .Value

		    T value2 = .Value

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		    this.<ClientData>k__BackingField = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Void Set(System.Object other)

		if (constant6 != 0)

		    if ("{il2cpp array field il2cppMethodInfo->}" != other)
                goto INSN_181A23419
            endif
		endif
        

		T value = .Value

		T value2 = .Value

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet()
		this.<ClientData>k__BackingField = OnQueryLeaderboardUserScoresCompleteCallbackInfoInternal
		return

		INSN_181A23419:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo
	System.Void .ctor()

		base..ctor()
		return


