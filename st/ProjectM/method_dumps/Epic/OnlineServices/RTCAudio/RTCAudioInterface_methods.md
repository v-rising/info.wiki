Type: RTCAudioInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt64 AddNotifyAudioBeforeRender(Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeRenderOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeRenderOptionsInternal, Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeRenderOptions>()
		Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallbackInternal onAudioBeforeRenderCallbackInternal = new Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallbackInternal()
		ulong local8 = 0

		onAudioBeforeRenderCallbackInternal..ctor(local8, {'OnAudioBeforeRenderCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTCAudio_AddNotifyAudioBeforeRender(InnerHandle, local4, local4, onAudioBeforeRenderCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAudioBeforeRenderCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt64 AddNotifyAudioBeforeSend(Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeSendOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeSendOptionsInternal, Epic.OnlineServices.RTCAudio.AddNotifyAudioBeforeSendOptions>()
		Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallbackInternal onAudioBeforeSendCallbackInternal = new Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallbackInternal()
		ulong local8 = 0

		onAudioBeforeSendCallbackInternal..ctor(local8, {'OnAudioBeforeSendCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTCAudio_AddNotifyAudioBeforeSend(InnerHandle, local4, local4, onAudioBeforeSendCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAudioBeforeSendCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt64 AddNotifyAudioDevicesChanged(Epic.OnlineServices.RTCAudio.AddNotifyAudioDevicesChangedOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AddNotifyAudioDevicesChangedOptionsInternal, Epic.OnlineServices.RTCAudio.AddNotifyAudioDevicesChangedOptions>()
		Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallbackInternal onAudioDevicesChangedCallbackInternal = new Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallbackInternal()
		ulong local8 = 0

		onAudioDevicesChangedCallbackInternal..ctor(local8, {'OnAudioDevicesChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTCAudio_AddNotifyAudioDevicesChanged(InnerHandle, local4, local4, onAudioDevicesChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAudioDevicesChangedCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt64 AddNotifyAudioInputState(Epic.OnlineServices.RTCAudio.AddNotifyAudioInputStateOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnAudioInputStateCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AddNotifyAudioInputStateOptionsInternal, Epic.OnlineServices.RTCAudio.AddNotifyAudioInputStateOptions>()
		Epic.OnlineServices.RTCAudio.OnAudioInputStateCallbackInternal onAudioInputStateCallbackInternal = new Epic.OnlineServices.RTCAudio.OnAudioInputStateCallbackInternal()
		ulong local8 = 0

		onAudioInputStateCallbackInternal..ctor(local8, {'OnAudioInputStateCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTCAudio_AddNotifyAudioInputState(InnerHandle, local4, local4, onAudioInputStateCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAudioInputStateCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt64 AddNotifyAudioOutputState(Epic.OnlineServices.RTCAudio.AddNotifyAudioOutputStateOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AddNotifyAudioOutputStateOptionsInternal, Epic.OnlineServices.RTCAudio.AddNotifyAudioOutputStateOptions>()
		Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallbackInternal onAudioOutputStateCallbackInternal = new Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallbackInternal()
		ulong local8 = 0

		onAudioOutputStateCallbackInternal..ctor(local8, {'OnAudioOutputStateCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTCAudio_AddNotifyAudioOutputState(InnerHandle, local4, local4, onAudioOutputStateCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAudioOutputStateCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt64 AddNotifyParticipantUpdated(Epic.OnlineServices.RTCAudio.AddNotifyParticipantUpdatedOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.AddNotifyParticipantUpdatedOptionsInternal, Epic.OnlineServices.RTCAudio.AddNotifyParticipantUpdatedOptions>()
		Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallbackInternal onParticipantUpdatedCallbackInternal = new Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallbackInternal()
		ulong local8 = 0

		onParticipantUpdatedCallbackInternal..ctor(local8, {'OnParticipantUpdatedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_RTCAudio_AddNotifyParticipantUpdated(InnerHandle, local4, local4, onParticipantUpdatedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnParticipantUpdatedCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.RTCAudio.AudioInputDeviceInfo GetAudioInputDeviceByIndex(Epic.OnlineServices.RTCAudio.GetAudioInputDeviceByIndexOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.GetAudioInputDeviceByIndexOptionsInternal, Epic.OnlineServices.RTCAudio.GetAudioInputDeviceByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_RTCAudio_GetAudioInputDeviceByIndex(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAudio.AudioInputDeviceInfoInternal, Epic.OnlineServices.RTCAudio.AudioInputDeviceInfo>(intPtr, local2) //(IntPtr source, TPublic& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt32 GetAudioInputDevicesCount(Epic.OnlineServices.RTCAudio.GetAudioInputDevicesCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.GetAudioInputDevicesCountOptionsInternal, Epic.OnlineServices.RTCAudio.GetAudioInputDevicesCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_RTCAudio_GetAudioInputDevicesCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo GetAudioOutputDeviceByIndex(Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptionsInternal, Epic.OnlineServices.RTCAudio.GetAudioOutputDeviceByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_RTCAudio_GetAudioOutputDeviceByIndex(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfoInternal, Epic.OnlineServices.RTCAudio.AudioOutputDeviceInfo>(intPtr, local2) //(IntPtr source, TPublic& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.UInt32 GetAudioOutputDevicesCount(Epic.OnlineServices.RTCAudio.GetAudioOutputDevicesCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.GetAudioOutputDevicesCountOptionsInternal, Epic.OnlineServices.RTCAudio.GetAudioOutputDevicesCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_RTCAudio_GetAudioOutputDevicesCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.Result RegisterPlatformAudioUser(Epic.OnlineServices.RTCAudio.RegisterPlatformAudioUserOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.RegisterPlatformAudioUserOptionsInternal, Epic.OnlineServices.RTCAudio.RegisterPlatformAudioUserOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAudio_RegisterPlatformAudioUser(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void RemoveNotifyAudioBeforeRender(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_RemoveNotifyAudioBeforeRender(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void RemoveNotifyAudioBeforeSend(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_RemoveNotifyAudioBeforeSend(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void RemoveNotifyAudioDevicesChanged(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_RemoveNotifyAudioDevicesChanged(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void RemoveNotifyAudioInputState(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_RemoveNotifyAudioInputState(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void RemoveNotifyAudioOutputState(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_RemoveNotifyAudioOutputState(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void RemoveNotifyParticipantUpdated(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_RemoveNotifyParticipantUpdated(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.Result SendAudio(Epic.OnlineServices.RTCAudio.SendAudioOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.SendAudioOptionsInternal, Epic.OnlineServices.RTCAudio.SendAudioOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAudio_SendAudio(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.Result SetAudioInputSettings(Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptionsInternal, Epic.OnlineServices.RTCAudio.SetAudioInputSettingsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAudio_SetAudioInputSettings(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.Result SetAudioOutputSettings(Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptionsInternal, Epic.OnlineServices.RTCAudio.SetAudioOutputSettingsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAudio_SetAudioOutputSettings(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	Epic.OnlineServices.Result UnregisterPlatformAudioUser(Epic.OnlineServices.RTCAudio.UnregisterPlatformAudioUserOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.UnregisterPlatformAudioUserOptionsInternal, Epic.OnlineServices.RTCAudio.UnregisterPlatformAudioUserOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_RTCAudio_UnregisterPlatformAudioUser(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void UpdateReceiving(Epic.OnlineServices.RTCAudio.UpdateReceivingOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.UpdateReceivingOptionsInternal, Epic.OnlineServices.RTCAudio.UpdateReceivingOptions>()
		Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallbackInternal onUpdateReceivingCallbackInternal = new Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallbackInternal()
		ulong local8 = 0

		onUpdateReceivingCallbackInternal..ctor(local8, {'OnUpdateReceivingCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_UpdateReceiving(InnerHandle, local4, local4, onUpdateReceivingCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUpdateReceivingCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	System.Void UpdateSending(Epic.OnlineServices.RTCAudio.UpdateSendingOptions options, System.Object clientData, Epic.OnlineServices.RTCAudio.OnUpdateSendingCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.RTCAudio.UpdateSendingOptionsInternal, Epic.OnlineServices.RTCAudio.UpdateSendingOptions>()
		Epic.OnlineServices.RTCAudio.OnUpdateSendingCallbackInternal onUpdateSendingCallbackInternal = new Epic.OnlineServices.RTCAudio.OnUpdateSendingCallbackInternal()
		ulong local8 = 0

		onUpdateSendingCallbackInternal..ctor(local8, {'OnUpdateSendingCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_RTCAudio_UpdateSending(InnerHandle, local4, local4, onUpdateSendingCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUpdateSendingCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnAudioBeforeRenderCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnAudioBeforeRenderCallback, Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfoInternal, Epic.OnlineServices.RTCAudio.AudioBeforeRenderCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnAudioBeforeSendCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnAudioBeforeSendCallback, Epic.OnlineServices.RTCAudio.AudioBeforeSendCallbackInfoInternal, Epic.OnlineServices.RTCAudio.AudioBeforeSendCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnAudioDevicesChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnAudioDevicesChangedCallback, Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfoInternal, Epic.OnlineServices.RTCAudio.AudioDevicesChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnAudioInputStateCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnAudioInputStateCallback, Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfoInternal, Epic.OnlineServices.RTCAudio.AudioInputStateCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnAudioOutputStateCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnAudioOutputStateCallback, Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfoInternal, Epic.OnlineServices.RTCAudio.AudioOutputStateCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnParticipantUpdatedCallbackInternalImplementation(System.IntPtr data)

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnParticipantUpdatedCallback, Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfoInternal, Epic.OnlineServices.RTCAudio.ParticipantUpdatedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)
            goto INSN_184AFCD8E
        endif

		[instruction error - managed method being called is null]

		INSN_184AFCD8E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnUpdateReceivingCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnUpdateReceivingCallback, Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfoInternal, Epic.OnlineServices.RTCAudio.UpdateReceivingCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.RTCAudio.RTCAudioInterface
	static System.Void OnUpdateSendingCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.RTCAudio.OnUpdateSendingCallback, Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfoInternal, Epic.OnlineServices.RTCAudio.UpdateSendingCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


