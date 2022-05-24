Type: RTCInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.UInt64 AddNotifyDisconnected(Epic.OnlineServices.RTC.AddNotifyDisconnectedOptions options, System.Object clientData, Epic.OnlineServices.RTC.OnDisconnectedCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.AddNotifyDisconnectedOptionsInternal, Epic.OnlineServices.RTC.AddNotifyDisconnectedOptions>()
		Epic.OnlineServices.RTC.OnDisconnectedCallbackInternal onDisconnectedCallbackInternal = new Epic.OnlineServices.RTC.OnDisconnectedCallbackInternal()
		ulong local8 = 0

		onDisconnectedCallbackInternal..ctor(local8, {'OnDisconnectedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTC_AddNotifyDisconnected(InnerHandle, local4, local4, onDisconnectedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDisconnectedCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.UInt64 AddNotifyParticipantStatusChanged(Epic.OnlineServices.RTC.AddNotifyParticipantStatusChangedOptions options, System.Object clientData, Epic.OnlineServices.RTC.OnParticipantStatusChangedCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.AddNotifyParticipantStatusChangedOptionsInternal, Epic.OnlineServices.RTC.AddNotifyParticipantStatusChangedOptions>()
		Epic.OnlineServices.RTC.OnParticipantStatusChangedCallbackInternal onParticipantStatusChangedCallbackInternal = new Epic.OnlineServices.RTC.OnParticipantStatusChangedCallbackInternal()
		ulong local8 = 0

		onParticipantStatusChangedCallbackInternal..ctor(local8, {'OnParticipantStatusChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTC_AddNotifyParticipantStatusChanged(InnerHandle, local4, local4, onParticipantStatusChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnParticipantStatusChangedCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void BlockParticipant(Epic.OnlineServices.RTC.BlockParticipantOptions options, System.Object clientData, Epic.OnlineServices.RTC.OnBlockParticipantCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.BlockParticipantOptionsInternal, Epic.OnlineServices.RTC.BlockParticipantOptions>()
		Epic.OnlineServices.RTC.OnBlockParticipantCallbackInternal onBlockParticipantCallbackInternal = new Epic.OnlineServices.RTC.OnBlockParticipantCallbackInternal()
		ulong local8 = 0

		onBlockParticipantCallbackInternal..ctor(local8, {'OnBlockParticipantCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTC_BlockParticipant(InnerHandle, local4, local4, onBlockParticipantCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnBlockParticipantCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	Epic.OnlineServices.RTCAudio.RTCAudioInterface GetAudioInterface()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_RTC_GetAudioInterface(InnerHandle) //(IntPtr handle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAudio.RTCAudioInterface>()
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void JoinRoom(Epic.OnlineServices.RTC.JoinRoomOptions options, System.Object clientData, Epic.OnlineServices.RTC.OnJoinRoomCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.JoinRoomOptionsInternal, Epic.OnlineServices.RTC.JoinRoomOptions>()
		Epic.OnlineServices.RTC.OnJoinRoomCallbackInternal onJoinRoomCallbackInternal = new Epic.OnlineServices.RTC.OnJoinRoomCallbackInternal()
		ulong local8 = 0

		onJoinRoomCallbackInternal..ctor(local8, {'OnJoinRoomCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTC_JoinRoom(InnerHandle, local4, local4, onJoinRoomCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnJoinRoomCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void LeaveRoom(Epic.OnlineServices.RTC.LeaveRoomOptions options, System.Object clientData, Epic.OnlineServices.RTC.OnLeaveRoomCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.LeaveRoomOptionsInternal, Epic.OnlineServices.RTC.LeaveRoomOptions>()
		Epic.OnlineServices.RTC.OnLeaveRoomCallbackInternal onLeaveRoomCallbackInternal = new Epic.OnlineServices.RTC.OnLeaveRoomCallbackInternal()
		ulong local8 = 0

		onLeaveRoomCallbackInternal..ctor(local8, {'OnLeaveRoomCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTC_LeaveRoom(InnerHandle, local4, local4, onLeaveRoomCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLeaveRoomCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void RemoveNotifyDisconnected(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTC_RemoveNotifyDisconnected(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	System.Void RemoveNotifyParticipantStatusChanged(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTC_RemoveNotifyParticipantStatusChanged(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	Epic.OnlineServices.Result SetRoomSetting(Epic.OnlineServices.RTC.SetRoomSettingOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.SetRoomSettingOptionsInternal, Epic.OnlineServices.RTC.SetRoomSettingOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTC_SetRoomSetting(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	Epic.OnlineServices.Result SetSetting(Epic.OnlineServices.RTC.SetSettingOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTC.SetSettingOptionsInternal, Epic.OnlineServices.RTC.SetSettingOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTC_SetSetting(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	static System.Void OnBlockParticipantCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTC.OnBlockParticipantCallback, Epic.OnlineServices.RTC.BlockParticipantCallbackInfoInternal, Epic.OnlineServices.RTC.BlockParticipantCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	static System.Void OnDisconnectedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTC.OnDisconnectedCallback, Epic.OnlineServices.RTC.DisconnectedCallbackInfoInternal, Epic.OnlineServices.RTC.DisconnectedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	static System.Void OnJoinRoomCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTC.OnJoinRoomCallback, Epic.OnlineServices.RTC.JoinRoomCallbackInfoInternal, Epic.OnlineServices.RTC.JoinRoomCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	static System.Void OnLeaveRoomCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTC.OnLeaveRoomCallback, Epic.OnlineServices.RTC.LeaveRoomCallbackInfoInternal, Epic.OnlineServices.RTC.LeaveRoomCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTC.RTCInterface
	static System.Void OnParticipantStatusChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTC.OnParticipantStatusChangedCallback, Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfoInternal, Epic.OnlineServices.RTC.ParticipantStatusChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


