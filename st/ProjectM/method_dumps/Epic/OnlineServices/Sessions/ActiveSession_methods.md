Type: ActiveSession


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSession
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSession
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSession
	Epic.OnlineServices.Result CopyInfo(Epic.OnlineServices.Sessions.ActiveSessionCopyInfoOptions options, Epic.OnlineServices.Sessions.ActiveSessionInfo& outActiveSessionInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.ActiveSessionCopyInfoOptionsInternal, Epic.OnlineServices.Sessions.ActiveSessionCopyInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ActiveSession_CopyInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.ActiveSessionInfoInternal, Epic.OnlineServices.Sessions.ActiveSessionInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_ActiveSession_Info_Release(local8) //(IntPtr activeSessionInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSession
	Epic.OnlineServices.ProductUserId GetRegisteredPlayerByIndex(Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerByIndexOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerByIndexOptionsInternal, Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_ActiveSession_GetRegisteredPlayerByIndex(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>(intPtr, local2) //(IntPtr source, T& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSession
	System.UInt32 GetRegisteredPlayerCount(Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerCountOptionsInternal, Epic.OnlineServices.Sessions.ActiveSessionGetRegisteredPlayerCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_ActiveSession_GetRegisteredPlayerCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.ActiveSession
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_ActiveSession_Release(InnerHandle) //(IntPtr activeSessionHandle)
		return


