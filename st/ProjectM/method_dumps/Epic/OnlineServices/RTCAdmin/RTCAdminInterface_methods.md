Type: RTCAdminInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	Epic.OnlineServices.Result CopyUserTokenByIndex(Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptions options, Epic.OnlineServices.RTCAdmin.UserToken& outUserToken)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptionsInternal, Epic.OnlineServices.RTCAdmin.CopyUserTokenByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAdmin_CopyUserTokenByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAdmin.UserTokenInternal, Epic.OnlineServices.RTCAdmin.UserToken>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_RTCAdmin_UserToken_Release(local8) //(IntPtr userToken)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	Epic.OnlineServices.Result CopyUserTokenByUserId(Epic.OnlineServices.RTCAdmin.CopyUserTokenByUserIdOptions options, Epic.OnlineServices.RTCAdmin.UserToken& outUserToken)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAdmin.CopyUserTokenByUserIdOptionsInternal, Epic.OnlineServices.RTCAdmin.CopyUserTokenByUserIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAdmin_CopyUserTokenByUserId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAdmin.UserTokenInternal, Epic.OnlineServices.RTCAdmin.UserToken>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_RTCAdmin_UserToken_Release(local8) //(IntPtr userToken)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	System.Void Kick(Epic.OnlineServices.RTCAdmin.KickOptions options, System.Object clientData, Epic.OnlineServices.RTCAdmin.OnKickCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAdmin.KickOptionsInternal, Epic.OnlineServices.RTCAdmin.KickOptions>()
		Epic.OnlineServices.RTCAdmin.OnKickCompleteCallbackInternal onKickCompleteCallbackInternal = new Epic.OnlineServices.RTCAdmin.OnKickCompleteCallbackInternal()
		ulong local8 = 0

		onKickCompleteCallbackInternal..ctor(local8, {'OnKickCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAdmin_Kick(InnerHandle, local4, local4, onKickCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnKickCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	System.Void QueryJoinRoomToken(Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenOptions options, System.Object clientData, Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenOptionsInternal, Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenOptions>()
		Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallbackInternal onQueryJoinRoomTokenCompleteCallbackInternal = new Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallbackInternal()
		ulong local8 = 0

		onQueryJoinRoomTokenCompleteCallbackInternal..ctor(local8, {'OnQueryJoinRoomTokenCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAdmin_QueryJoinRoomToken(InnerHandle, local4, local4, onQueryJoinRoomTokenCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryJoinRoomTokenCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	System.Void SetParticipantHardMute(Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteOptions options, System.Object clientData, Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteOptionsInternal, Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteOptions>()
		Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallbackInternal onSetParticipantHardMuteCompleteCallbackInternal = new Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallbackInternal()
		ulong local8 = 0

		onSetParticipantHardMuteCompleteCallbackInternal..ctor(local8, {'OnSetParticipantHardMuteCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAdmin_SetParticipantHardMute(InnerHandle, local4, local4, onSetParticipantHardMuteCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSetParticipantHardMuteCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	static System.Void OnKickCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAdmin.OnKickCompleteCallback, Epic.OnlineServices.RTCAdmin.KickCompleteCallbackInfoInternal, Epic.OnlineServices.RTCAdmin.KickCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	static System.Void OnQueryJoinRoomTokenCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAdmin.OnQueryJoinRoomTokenCompleteCallback, Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfoInternal, Epic.OnlineServices.RTCAdmin.QueryJoinRoomTokenCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAdmin.RTCAdminInterface
	static System.Void OnSetParticipantHardMuteCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAdmin.OnSetParticipantHardMuteCompleteCallback, Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfoInternal, Epic.OnlineServices.RTCAdmin.SetParticipantHardMuteCompleteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


