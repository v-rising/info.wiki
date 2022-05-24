Type: FriendsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void AcceptInvite(Epic.OnlineServices.Friends.AcceptInviteOptions options, System.Object clientData, Epic.OnlineServices.Friends.OnAcceptInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.AcceptInviteOptionsInternal, Epic.OnlineServices.Friends.AcceptInviteOptions>()
		Epic.OnlineServices.Friends.OnAcceptInviteCallbackInternal onAcceptInviteCallbackInternal = new Epic.OnlineServices.Friends.OnAcceptInviteCallbackInternal()
		ulong local8 = 0

		onAcceptInviteCallbackInternal..ctor(local8, {'OnAcceptInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Friends_AcceptInvite(InnerHandle, local4, local4, onAcceptInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAcceptInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.UInt64 AddNotifyFriendsUpdate(Epic.OnlineServices.Friends.AddNotifyFriendsUpdateOptions options, System.Object clientData, Epic.OnlineServices.Friends.OnFriendsUpdateCallback friendsUpdateHandler)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.AddNotifyFriendsUpdateOptionsInternal, Epic.OnlineServices.Friends.AddNotifyFriendsUpdateOptions>()
		Epic.OnlineServices.Friends.OnFriendsUpdateCallbackInternal onFriendsUpdateCallbackInternal = new Epic.OnlineServices.Friends.OnFriendsUpdateCallbackInternal()
		ulong local8 = 0

		onFriendsUpdateCallbackInternal..ctor(local8, {'OnFriendsUpdateCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Friends_AddNotifyFriendsUpdate(InnerHandle, local4, local4, onFriendsUpdateCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnFriendsUpdateCallbackInternal friendsUpdateHandler)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	Epic.OnlineServices.EpicAccountId GetFriendAtIndex(Epic.OnlineServices.Friends.GetFriendAtIndexOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.GetFriendAtIndexOptionsInternal, Epic.OnlineServices.Friends.GetFriendAtIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Friends_GetFriendAtIndex(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>(intPtr, local2) //(IntPtr source, T& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Int32 GetFriendsCount(Epic.OnlineServices.Friends.GetFriendsCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.GetFriendsCountOptionsInternal, Epic.OnlineServices.Friends.GetFriendsCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_Friends_GetFriendsCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return int32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	Epic.OnlineServices.Friends.FriendsStatus GetStatus(Epic.OnlineServices.Friends.GetStatusOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.GetStatusOptionsInternal, Epic.OnlineServices.Friends.GetStatusOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Friends.FriendsStatus friendsStatus = Epic.OnlineServices.Bindings.EOS_Friends_GetStatus(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = friendsStatus.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void QueryFriends(Epic.OnlineServices.Friends.QueryFriendsOptions options, System.Object clientData, Epic.OnlineServices.Friends.OnQueryFriendsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.QueryFriendsOptionsInternal, Epic.OnlineServices.Friends.QueryFriendsOptions>()
		Epic.OnlineServices.Friends.OnQueryFriendsCallbackInternal onQueryFriendsCallbackInternal = new Epic.OnlineServices.Friends.OnQueryFriendsCallbackInternal()
		ulong local8 = 0

		onQueryFriendsCallbackInternal..ctor(local8, {'OnQueryFriendsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Friends_QueryFriends(InnerHandle, local4, local4, onQueryFriendsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryFriendsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void RejectInvite(Epic.OnlineServices.Friends.RejectInviteOptions options, System.Object clientData, Epic.OnlineServices.Friends.OnRejectInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.RejectInviteOptionsInternal, Epic.OnlineServices.Friends.RejectInviteOptions>()
		Epic.OnlineServices.Friends.OnRejectInviteCallbackInternal onRejectInviteCallbackInternal = new Epic.OnlineServices.Friends.OnRejectInviteCallbackInternal()
		ulong local8 = 0

		onRejectInviteCallbackInternal..ctor(local8, {'OnRejectInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Friends_RejectInvite(InnerHandle, local4, local4, onRejectInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRejectInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void RemoveNotifyFriendsUpdate(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Friends_RemoveNotifyFriendsUpdate(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	System.Void SendInvite(Epic.OnlineServices.Friends.SendInviteOptions options, System.Object clientData, Epic.OnlineServices.Friends.OnSendInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Friends.SendInviteOptionsInternal, Epic.OnlineServices.Friends.SendInviteOptions>()
		Epic.OnlineServices.Friends.OnSendInviteCallbackInternal onSendInviteCallbackInternal = new Epic.OnlineServices.Friends.OnSendInviteCallbackInternal()
		ulong local8 = 0

		onSendInviteCallbackInternal..ctor(local8, {'OnSendInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Friends_SendInvite(InnerHandle, local4, local4, onSendInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSendInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	static System.Void OnAcceptInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Friends.OnAcceptInviteCallback, Epic.OnlineServices.Friends.AcceptInviteCallbackInfoInternal, Epic.OnlineServices.Friends.AcceptInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	static System.Void OnFriendsUpdateCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Friends.OnFriendsUpdateCallback, Epic.OnlineServices.Friends.OnFriendsUpdateInfoInternal, Epic.OnlineServices.Friends.OnFriendsUpdateInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	static System.Void OnQueryFriendsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Friends.OnQueryFriendsCallback, Epic.OnlineServices.Friends.QueryFriendsCallbackInfoInternal, Epic.OnlineServices.Friends.QueryFriendsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	static System.Void OnRejectInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Friends.OnRejectInviteCallback, Epic.OnlineServices.Friends.RejectInviteCallbackInfoInternal, Epic.OnlineServices.Friends.RejectInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Friends.FriendsInterface
	static System.Void OnSendInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Friends.OnSendInviteCallback, Epic.OnlineServices.Friends.SendInviteCallbackInfoInternal, Epic.OnlineServices.Friends.SendInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


