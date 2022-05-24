Type: LeaderboardsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	Epic.OnlineServices.Result CopyLeaderboardDefinitionByIndex(Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByIndexOptions options, Epic.OnlineServices.Leaderboards.Definition& outLeaderboardDefinition)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByIndexOptionsInternal, Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Leaderboards_CopyLeaderboardDefinitionByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.DefinitionInternal, Epic.OnlineServices.Leaderboards.Definition>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Leaderboards_Definition_Release(local8) //(IntPtr leaderboardDefinition)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	Epic.OnlineServices.Result CopyLeaderboardDefinitionByLeaderboardId(Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByLeaderboardIdOptions options, Epic.OnlineServices.Leaderboards.Definition& outLeaderboardDefinition)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByLeaderboardIdOptionsInternal, Epic.OnlineServices.Leaderboards.CopyLeaderboardDefinitionByLeaderboardIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Leaderboards_CopyLeaderboardDefinitionByLeaderboardId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.DefinitionInternal, Epic.OnlineServices.Leaderboards.Definition>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Leaderboards_Definition_Release(local8) //(IntPtr leaderboardDefinition)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	Epic.OnlineServices.Result CopyLeaderboardRecordByIndex(Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByIndexOptions options, Epic.OnlineServices.Leaderboards.LeaderboardRecord& outLeaderboardRecord)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByIndexOptionsInternal, Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Leaderboards_CopyLeaderboardRecordByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal, Epic.OnlineServices.Leaderboards.LeaderboardRecord>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Leaderboards_LeaderboardRecord_Release(local8) //(IntPtr leaderboardRecord)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	Epic.OnlineServices.Result CopyLeaderboardRecordByUserId(Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByUserIdOptions options, Epic.OnlineServices.Leaderboards.LeaderboardRecord& outLeaderboardRecord)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByUserIdOptionsInternal, Epic.OnlineServices.Leaderboards.CopyLeaderboardRecordByUserIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Leaderboards_CopyLeaderboardRecordByUserId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.LeaderboardRecordInternal, Epic.OnlineServices.Leaderboards.LeaderboardRecord>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Leaderboards_LeaderboardRecord_Release(local8) //(IntPtr leaderboardRecord)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	Epic.OnlineServices.Result CopyLeaderboardUserScoreByIndex(Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptions options, Epic.OnlineServices.Leaderboards.LeaderboardUserScore& outLeaderboardUserScore)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptionsInternal, Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Leaderboards_CopyLeaderboardUserScoreByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal, Epic.OnlineServices.Leaderboards.LeaderboardUserScore>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Leaderboards_LeaderboardUserScore_Release(local8) //(IntPtr leaderboardUserScore)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	Epic.OnlineServices.Result CopyLeaderboardUserScoreByUserId(Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByUserIdOptions options, Epic.OnlineServices.Leaderboards.LeaderboardUserScore& outLeaderboardUserScore)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByUserIdOptionsInternal, Epic.OnlineServices.Leaderboards.CopyLeaderboardUserScoreByUserIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Leaderboards_CopyLeaderboardUserScoreByUserId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Leaderboards.LeaderboardUserScoreInternal, Epic.OnlineServices.Leaderboards.LeaderboardUserScore>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Leaderboards_LeaderboardUserScore_Release(local8) //(IntPtr leaderboardUserScore)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.UInt32 GetLeaderboardDefinitionCount(Epic.OnlineServices.Leaderboards.GetLeaderboardDefinitionCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.GetLeaderboardDefinitionCountOptionsInternal, Epic.OnlineServices.Leaderboards.GetLeaderboardDefinitionCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Leaderboards_GetLeaderboardDefinitionCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.UInt32 GetLeaderboardRecordCount(Epic.OnlineServices.Leaderboards.GetLeaderboardRecordCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.GetLeaderboardRecordCountOptionsInternal, Epic.OnlineServices.Leaderboards.GetLeaderboardRecordCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Leaderboards_GetLeaderboardRecordCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.UInt32 GetLeaderboardUserScoreCount(Epic.OnlineServices.Leaderboards.GetLeaderboardUserScoreCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.GetLeaderboardUserScoreCountOptionsInternal, Epic.OnlineServices.Leaderboards.GetLeaderboardUserScoreCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Leaderboards_GetLeaderboardUserScoreCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.Void QueryLeaderboardDefinitions(Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptions options, System.Object clientData, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptionsInternal, Epic.OnlineServices.Leaderboards.QueryLeaderboardDefinitionsOptions>()
		Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal onQueryLeaderboardDefinitionsCompleteCallbackInternal = new Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInternal()
		ulong local8 = 0

		onQueryLeaderboardDefinitionsCompleteCallbackInternal..ctor(local8, {'OnQueryLeaderboardDefinitionsCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Leaderboards_QueryLeaderboardDefinitions(InnerHandle, local4, local4, onQueryLeaderboardDefinitionsCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryLeaderboardDefinitionsCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.Void QueryLeaderboardRanks(Epic.OnlineServices.Leaderboards.QueryLeaderboardRanksOptions options, System.Object clientData, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.QueryLeaderboardRanksOptionsInternal, Epic.OnlineServices.Leaderboards.QueryLeaderboardRanksOptions>()
		Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInternal onQueryLeaderboardRanksCompleteCallbackInternal = new Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInternal()
		ulong local8 = 0

		onQueryLeaderboardRanksCompleteCallbackInternal..ctor(local8, {'OnQueryLeaderboardRanksCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Leaderboards_QueryLeaderboardRanks(InnerHandle, local4, local4, onQueryLeaderboardRanksCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryLeaderboardRanksCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	System.Void QueryLeaderboardUserScores(Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions options, System.Object clientData, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptionsInternal, Epic.OnlineServices.Leaderboards.QueryLeaderboardUserScoresOptions>()
		Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInternal onQueryLeaderboardUserScoresCompleteCallbackInternal = new Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInternal()
		ulong local8 = 0

		onQueryLeaderboardUserScoresCompleteCallbackInternal..ctor(local8, {'OnQueryLeaderboardUserScoresCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Leaderboards_QueryLeaderboardUserScores(InnerHandle, local4, local4, onQueryLeaderboardUserScoresCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryLeaderboardUserScoresCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	static System.Void OnQueryLeaderboardDefinitionsCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallback, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInfoInternal, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardDefinitionsCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	static System.Void OnQueryLeaderboardRanksCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallback, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfoInternal, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardRanksCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Leaderboards.LeaderboardsInterface
	static System.Void OnQueryLeaderboardUserScoresCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallback, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfoInternal, Epic.OnlineServices.Leaderboards.OnQueryLeaderboardUserScoresCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


