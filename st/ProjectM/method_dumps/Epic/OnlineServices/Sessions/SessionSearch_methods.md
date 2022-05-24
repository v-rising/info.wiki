Type: SessionSearch


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	Epic.OnlineServices.Result CopySearchResultByIndex(Epic.OnlineServices.Sessions.SessionSearchCopySearchResultByIndexOptions options, Epic.OnlineServices.Sessions.SessionDetails& outSessionHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchCopySearchResultByIndexOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchCopySearchResultByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionSearch_CopySearchResultByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	System.Void Find(Epic.OnlineServices.Sessions.SessionSearchFindOptions options, System.Object clientData, Epic.OnlineServices.Sessions.SessionSearchOnFindCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchFindOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchFindOptions>()
		Epic.OnlineServices.Sessions.SessionSearchOnFindCallbackInternal sessionSearchOnFindCallbackInternal = new Epic.OnlineServices.Sessions.SessionSearchOnFindCallbackInternal()
		sessionSearchOnFindCallbackInternal.method_ptr = OnFindCallbackInternalImplementation
		sessionSearchOnFindCallbackInternal.method = OnFindCallbackInternalImplementation
		sessionSearchOnFindCallbackInternal.m_target = local4

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_SessionSearch_Find(InnerHandle, local4, local4, sessionSearchOnFindCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, SessionSearchOnFindCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	System.UInt32 GetSearchResultCount(Epic.OnlineServices.Sessions.SessionSearchGetSearchResultCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchGetSearchResultCountOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchGetSearchResultCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_SessionSearch_GetSearchResultCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_SessionSearch_Release(InnerHandle) //(IntPtr sessionSearchHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	Epic.OnlineServices.Result RemoveParameter(Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchRemoveParameterOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionSearch_RemoveParameter(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	Epic.OnlineServices.Result SetMaxResults(Epic.OnlineServices.Sessions.SessionSearchSetMaxResultsOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchSetMaxResultsOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchSetMaxResultsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionSearch_SetMaxResults(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	Epic.OnlineServices.Result SetParameter(Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchSetParameterOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchSetParameterOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionSearch_SetParameter(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	Epic.OnlineServices.Result SetSessionId(Epic.OnlineServices.Sessions.SessionSearchSetSessionIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchSetSessionIdOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchSetSessionIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionSearch_SetSessionId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	Epic.OnlineServices.Result SetTargetUserId(Epic.OnlineServices.Sessions.SessionSearchSetTargetUserIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionSearchSetTargetUserIdOptionsInternal, Epic.OnlineServices.Sessions.SessionSearchSetTargetUserIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionSearch_SetTargetUserId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionSearch
	static System.Void OnFindCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.SessionSearchOnFindCallback, Epic.OnlineServices.Sessions.SessionSearchFindCallbackInfoInternal, Epic.OnlineServices.Sessions.SessionSearchFindCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


