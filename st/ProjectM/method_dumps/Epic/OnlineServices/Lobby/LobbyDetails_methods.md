Type: LobbyDetails


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.Result CopyAttributeByIndex(Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByIndexOptions options, Epic.OnlineServices.Lobby.Attribute& outAttribute)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByIndexOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyDetails_CopyAttributeByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeInternal, Epic.OnlineServices.Lobby.Attribute>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Lobby_Attribute_Release(local8) //(IntPtr lobbyAttribute)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.Result CopyAttributeByKey(Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByKeyOptions options, Epic.OnlineServices.Lobby.Attribute& outAttribute)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByKeyOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByKeyOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyDetails_CopyAttributeByKey()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeInternal, Epic.OnlineServices.Lobby.Attribute>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Lobby_Attribute_Release(local8) //(IntPtr lobbyAttribute)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.Result CopyInfo(Epic.OnlineServices.Lobby.LobbyDetailsCopyInfoOptions options, Epic.OnlineServices.Lobby.LobbyDetailsInfo& outLobbyDetailsInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsCopyInfoOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsCopyInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyDetails_CopyInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyDetailsInfoInternal, Epic.OnlineServices.Lobby.LobbyDetailsInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_LobbyDetails_Info_Release(local8) //(IntPtr lobbyDetailsInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.Result CopyMemberAttributeByIndex(Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByIndexOptions options, Epic.OnlineServices.Lobby.Attribute& outAttribute)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByIndexOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyDetails_CopyMemberAttributeByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeInternal, Epic.OnlineServices.Lobby.Attribute>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Lobby_Attribute_Release(local8) //(IntPtr lobbyAttribute)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.Result CopyMemberAttributeByKey(Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByKeyOptions options, Epic.OnlineServices.Lobby.Attribute& outAttribute)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByKeyOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByKeyOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyDetails_CopyMemberAttributeByKey()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.AttributeInternal, Epic.OnlineServices.Lobby.Attribute>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Lobby_Attribute_Release(local8) //(IntPtr lobbyAttribute)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	System.UInt32 GetAttributeCount(Epic.OnlineServices.Lobby.LobbyDetailsGetAttributeCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsGetAttributeCountOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsGetAttributeCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_LobbyDetails_GetAttributeCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.ProductUserId GetLobbyOwner(Epic.OnlineServices.Lobby.LobbyDetailsGetLobbyOwnerOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsGetLobbyOwnerOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsGetLobbyOwnerOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_LobbyDetails_GetLobbyOwner(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>(intPtr, local2) //(IntPtr source, T& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	System.UInt32 GetMemberAttributeCount(Epic.OnlineServices.Lobby.LobbyDetailsGetMemberAttributeCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsGetMemberAttributeCountOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsGetMemberAttributeCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_LobbyDetails_GetMemberAttributeCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	Epic.OnlineServices.ProductUserId GetMemberByIndex(Epic.OnlineServices.Lobby.LobbyDetailsGetMemberByIndexOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsGetMemberByIndexOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsGetMemberByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_LobbyDetails_GetMemberByIndex(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>(intPtr, local2) //(IntPtr source, T& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	System.UInt32 GetMemberCount(Epic.OnlineServices.Lobby.LobbyDetailsGetMemberCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyDetailsGetMemberCountOptionsInternal, Epic.OnlineServices.Lobby.LobbyDetailsGetMemberCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_LobbyDetails_GetMemberCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyDetails
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_LobbyDetails_Release(InnerHandle) //(IntPtr lobbyHandle)
		return


