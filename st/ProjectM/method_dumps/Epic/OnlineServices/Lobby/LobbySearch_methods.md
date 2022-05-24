Type: LobbySearch


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	Epic.OnlineServices.Result CopySearchResultByIndex(Epic.OnlineServices.Lobby.LobbySearchCopySearchResultByIndexOptions options, Epic.OnlineServices.Lobby.LobbyDetails& outLobbyDetailsHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchCopySearchResultByIndexOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchCopySearchResultByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbySearch_CopySearchResultByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	System.Void Find(Epic.OnlineServices.Lobby.LobbySearchFindOptions options, System.Object clientData, Epic.OnlineServices.Lobby.LobbySearchOnFindCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchFindOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchFindOptions>()
		Epic.OnlineServices.Lobby.LobbySearchOnFindCallbackInternal lobbySearchOnFindCallbackInternal = new Epic.OnlineServices.Lobby.LobbySearchOnFindCallbackInternal()
		lobbySearchOnFindCallbackInternal.method_ptr = OnFindCallbackInternalImplementation
		lobbySearchOnFindCallbackInternal.method = OnFindCallbackInternalImplementation
		lobbySearchOnFindCallbackInternal.m_target = local4

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_LobbySearch_Find(InnerHandle, local4, local4, lobbySearchOnFindCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, LobbySearchOnFindCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	System.UInt32 GetSearchResultCount(Epic.OnlineServices.Lobby.LobbySearchGetSearchResultCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchGetSearchResultCountOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchGetSearchResultCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_LobbySearch_GetSearchResultCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_LobbySearch_Release(InnerHandle) //(IntPtr lobbySearchHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	Epic.OnlineServices.Result RemoveParameter(Epic.OnlineServices.Lobby.LobbySearchRemoveParameterOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchRemoveParameterOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchRemoveParameterOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbySearch_RemoveParameter(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	Epic.OnlineServices.Result SetLobbyId(Epic.OnlineServices.Lobby.LobbySearchSetLobbyIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchSetLobbyIdOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchSetLobbyIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbySearch_SetLobbyId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	Epic.OnlineServices.Result SetMaxResults(Epic.OnlineServices.Lobby.LobbySearchSetMaxResultsOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchSetMaxResultsOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchSetMaxResultsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbySearch_SetMaxResults(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	Epic.OnlineServices.Result SetParameter(Epic.OnlineServices.Lobby.LobbySearchSetParameterOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchSetParameterOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchSetParameterOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbySearch_SetParameter(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	Epic.OnlineServices.Result SetTargetUserId(Epic.OnlineServices.Lobby.LobbySearchSetTargetUserIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbySearchSetTargetUserIdOptionsInternal, Epic.OnlineServices.Lobby.LobbySearchSetTargetUserIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbySearch_SetTargetUserId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbySearch
	static System.Void OnFindCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.LobbySearchOnFindCallback, Epic.OnlineServices.Lobby.LobbySearchFindCallbackInfoInternal, Epic.OnlineServices.Lobby.LobbySearchFindCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


