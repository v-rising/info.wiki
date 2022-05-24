Type: PresenceInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.UInt64 AddNotifyJoinGameAccepted(Epic.OnlineServices.Presence.AddNotifyJoinGameAcceptedOptions options, System.Object clientData, Epic.OnlineServices.Presence.OnJoinGameAcceptedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.AddNotifyJoinGameAcceptedOptionsInternal, Epic.OnlineServices.Presence.AddNotifyJoinGameAcceptedOptions>()
		Epic.OnlineServices.Presence.OnJoinGameAcceptedCallbackInternal onJoinGameAcceptedCallbackInternal = new Epic.OnlineServices.Presence.OnJoinGameAcceptedCallbackInternal()
		ulong local8 = 0

		onJoinGameAcceptedCallbackInternal..ctor(local8, {'OnJoinGameAcceptedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Presence_AddNotifyJoinGameAccepted(InnerHandle, local4, local4, onJoinGameAcceptedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnJoinGameAcceptedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.UInt64 AddNotifyOnPresenceChanged(Epic.OnlineServices.Presence.AddNotifyOnPresenceChangedOptions options, System.Object clientData, Epic.OnlineServices.Presence.OnPresenceChangedCallback notificationHandler)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.AddNotifyOnPresenceChangedOptionsInternal, Epic.OnlineServices.Presence.AddNotifyOnPresenceChangedOptions>()
		Epic.OnlineServices.Presence.OnPresenceChangedCallbackInternal onPresenceChangedCallbackInternal = new Epic.OnlineServices.Presence.OnPresenceChangedCallbackInternal()
		ulong local8 = 0

		onPresenceChangedCallbackInternal..ctor(local8, {'OnPresenceChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Presence_AddNotifyOnPresenceChanged(InnerHandle, local4, local4, onPresenceChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnPresenceChangedCallbackInternal notificationHandler)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	Epic.OnlineServices.Result CopyPresence(Epic.OnlineServices.Presence.CopyPresenceOptions options, Epic.OnlineServices.Presence.Info& outPresence)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.CopyPresenceOptionsInternal, Epic.OnlineServices.Presence.CopyPresenceOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Presence_CopyPresence()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Presence.InfoInternal, Epic.OnlineServices.Presence.Info>()

		if (boolean3 == False)
            goto INSN_18203E8DD
        endif

		Epic.OnlineServices.Bindings.EOS_Presence_Info_Release(local8) //(IntPtr presenceInfo)

		INSN_18203E8DD:
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	Epic.OnlineServices.Result CreatePresenceModification(Epic.OnlineServices.Presence.CreatePresenceModificationOptions options, Epic.OnlineServices.Presence.PresenceModification& outPresenceModificationHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.CreatePresenceModificationOptionsInternal, Epic.OnlineServices.Presence.CreatePresenceModificationOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Presence_CreatePresenceModification()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Presence.PresenceModification>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	Epic.OnlineServices.Result GetJoinInfo(Epic.OnlineServices.Presence.GetJoinInfoOptions options, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.GetJoinInfoOptionsInternal, Epic.OnlineServices.Presence.GetJoinInfoOptions>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 256) //(IntPtr& target, Int32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Presence_GetJoinInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Boolean HasPresence(Epic.OnlineServices.Presence.HasPresenceOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.HasPresenceOptionsInternal, Epic.OnlineServices.Presence.HasPresenceOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_Presence_HasPresence(InnerHandle, local3) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet()
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Void QueryPresence(Epic.OnlineServices.Presence.QueryPresenceOptions options, System.Object clientData, Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.QueryPresenceOptionsInternal, Epic.OnlineServices.Presence.QueryPresenceOptions>()
		Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallbackInternal onQueryPresenceCompleteCallbackInternal = new Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallbackInternal()
		ulong local8 = 0

		onQueryPresenceCompleteCallbackInternal..ctor(local8, {'OnQueryPresenceCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Presence_QueryPresence(InnerHandle, local4, local4, onQueryPresenceCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryPresenceCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Void RemoveNotifyJoinGameAccepted(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Presence_RemoveNotifyJoinGameAccepted(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Void RemoveNotifyOnPresenceChanged(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Presence_RemoveNotifyOnPresenceChanged(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	System.Void SetPresence(Epic.OnlineServices.Presence.SetPresenceOptions options, System.Object clientData, Epic.OnlineServices.Presence.SetPresenceCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.SetPresenceOptionsInternal, Epic.OnlineServices.Presence.SetPresenceOptions>()
		Epic.OnlineServices.Presence.SetPresenceCompleteCallbackInternal setPresenceCompleteCallbackInternal = new Epic.OnlineServices.Presence.SetPresenceCompleteCallbackInternal()
		ulong local8 = 0

		setPresenceCompleteCallbackInternal..ctor(local8, {'SetPresenceCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Presence_SetPresence(InnerHandle, local4, local4, setPresenceCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, SetPresenceCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	static System.Void OnJoinGameAcceptedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Presence.OnJoinGameAcceptedCallback, Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfoInternal, Epic.OnlineServices.Presence.JoinGameAcceptedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	static System.Void OnPresenceChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Presence.OnPresenceChangedCallback, Epic.OnlineServices.Presence.PresenceChangedCallbackInfoInternal, Epic.OnlineServices.Presence.PresenceChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	static System.Void OnQueryPresenceCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Presence.OnQueryPresenceCompleteCallback, Epic.OnlineServices.Presence.QueryPresenceCallbackInfoInternal, Epic.OnlineServices.Presence.QueryPresenceCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceInterface
	static System.Void SetPresenceCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Presence.SetPresenceCompleteCallback, Epic.OnlineServices.Presence.SetPresenceCallbackInfoInternal, Epic.OnlineServices.Presence.SetPresenceCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


