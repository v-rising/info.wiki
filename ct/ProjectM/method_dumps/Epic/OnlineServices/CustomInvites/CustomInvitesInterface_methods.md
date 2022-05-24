Type: CustomInvitesInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.UInt64 AddNotifyCustomInviteAccepted(Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteAcceptedOptions options, System.Object clientData, Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteAcceptedOptionsInternal, Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteAcceptedOptions>()
		Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInternal onCustomInviteAcceptedCallbackInternal = new Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInternal()
		ulong local8 = 0

		onCustomInviteAcceptedCallbackInternal..ctor(local8, {'OnCustomInviteAcceptedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_CustomInvites_AddNotifyCustomInviteAccepted(InnerHandle, local4, local4, onCustomInviteAcceptedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCustomInviteAcceptedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.UInt64 AddNotifyCustomInviteReceived(Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteReceivedOptions options, System.Object clientData, Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteReceivedOptionsInternal, Epic.OnlineServices.CustomInvites.AddNotifyCustomInviteReceivedOptions>()
		Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInternal onCustomInviteReceivedCallbackInternal = new Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInternal()
		ulong local8 = 0

		onCustomInviteReceivedCallbackInternal..ctor(local8, {'OnCustomInviteReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_CustomInvites_AddNotifyCustomInviteReceived(InnerHandle, local4, local4, onCustomInviteReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCustomInviteReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	Epic.OnlineServices.Result FinalizeInvite(Epic.OnlineServices.CustomInvites.FinalizeInviteOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.CustomInvites.FinalizeInviteOptionsInternal, Epic.OnlineServices.CustomInvites.FinalizeInviteOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_CustomInvites_FinalizeInvite(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.Void RemoveNotifyCustomInviteAccepted(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_CustomInvites_RemoveNotifyCustomInviteAccepted(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.Void RemoveNotifyCustomInviteReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_CustomInvites_RemoveNotifyCustomInviteReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	System.Void SendCustomInvite(Epic.OnlineServices.CustomInvites.SendCustomInviteOptions options, System.Object clientData, Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.CustomInvites.SendCustomInviteOptionsInternal, Epic.OnlineServices.CustomInvites.SendCustomInviteOptions>()
		Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallbackInternal onSendCustomInviteCallbackInternal = new Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallbackInternal()
		ulong local8 = 0

		onSendCustomInviteCallbackInternal..ctor(local8, {'OnSendCustomInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_CustomInvites_SendCustomInvite(InnerHandle, local4, local4, onSendCustomInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSendCustomInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	Epic.OnlineServices.Result SetCustomInvite(Epic.OnlineServices.CustomInvites.SetCustomInviteOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.CustomInvites.SetCustomInviteOptionsInternal, Epic.OnlineServices.CustomInvites.SetCustomInviteOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_CustomInvites_SetCustomInvite(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	static System.Void OnCustomInviteAcceptedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallback, Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInfoInternal, Epic.OnlineServices.CustomInvites.OnCustomInviteAcceptedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	static System.Void OnCustomInviteReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallback, Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfoInternal, Epic.OnlineServices.CustomInvites.OnCustomInviteReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.CustomInvites.CustomInvitesInterface
	static System.Void OnSendCustomInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.CustomInvites.OnSendCustomInviteCallback, Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfoInternal, Epic.OnlineServices.CustomInvites.SendCustomInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


