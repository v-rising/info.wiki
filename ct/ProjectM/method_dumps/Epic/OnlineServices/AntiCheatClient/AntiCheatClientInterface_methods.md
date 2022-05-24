Type: AntiCheatClientInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.Void .ctor()
		System.Int32 -1 = 4294967295

		System.Int64 int64 = System.Convert.ToInt64(-1) //(Int32 value)
		this.PeerSelf = int64

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.Void .ctor(System.IntPtr innerHandle)
		System.Int32 -1 = 4294967295

		[instruction error - managed method being called is null]
		this.PeerSelf = 

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result AddExternalIntegrityCatalog(Epic.OnlineServices.AntiCheatClient.AddExternalIntegrityCatalogOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.AddExternalIntegrityCatalogOptionsInternal, Epic.OnlineServices.AntiCheatClient.AddExternalIntegrityCatalogOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_AddExternalIntegrityCatalog(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.UInt64 AddNotifyMessageToPeer(Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToPeerOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToPeerOptionsInternal, Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToPeerOptions>()
		Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallbackInternal onMessageToPeerCallbackInternal = new Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallbackInternal()
		ulong local8 = 0

		onMessageToPeerCallbackInternal..ctor(local8, {'OnMessageToPeerCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_AddNotifyMessageToPeer(InnerHandle, local4, local4, onMessageToPeerCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnMessageToPeerCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.UInt64 AddNotifyMessageToServer(Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToServerOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToServerOptionsInternal, Epic.OnlineServices.AntiCheatClient.AddNotifyMessageToServerOptions>()
		Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInternal onMessageToServerCallbackInternal = new Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInternal()
		ulong local8 = 0

		onMessageToServerCallbackInternal..ctor(local8, {'OnMessageToServerCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_AddNotifyMessageToServer(InnerHandle, local4, local4, onMessageToServerCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnMessageToServerCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.UInt64 AddNotifyPeerActionRequired(Epic.OnlineServices.AntiCheatClient.AddNotifyPeerActionRequiredOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.AddNotifyPeerActionRequiredOptionsInternal, Epic.OnlineServices.AntiCheatClient.AddNotifyPeerActionRequiredOptions>()
		Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallbackInternal onPeerActionRequiredCallbackInternal = new Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallbackInternal()
		ulong local8 = 0

		onPeerActionRequiredCallbackInternal..ctor(local8, {'OnPeerActionRequiredCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_AddNotifyPeerActionRequired(InnerHandle, local4, local4, onPeerActionRequiredCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnPeerActionRequiredCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.UInt64 AddNotifyPeerAuthStatusChanged(Epic.OnlineServices.AntiCheatClient.AddNotifyPeerAuthStatusChangedOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.AddNotifyPeerAuthStatusChangedOptionsInternal, Epic.OnlineServices.AntiCheatClient.AddNotifyPeerAuthStatusChangedOptions>()
		Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallbackInternal onPeerAuthStatusChangedCallbackInternal = new Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallbackInternal()
		ulong local8 = 0

		onPeerAuthStatusChangedCallbackInternal..ctor(local8, {'OnPeerAuthStatusChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_AddNotifyPeerAuthStatusChanged(InnerHandle, local4, local4, onPeerAuthStatusChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnPeerAuthStatusChangedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result BeginSession(Epic.OnlineServices.AntiCheatClient.BeginSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.BeginSessionOptionsInternal, Epic.OnlineServices.AntiCheatClient.BeginSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_BeginSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result EndSession(Epic.OnlineServices.AntiCheatClient.EndSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.EndSessionOptionsInternal, Epic.OnlineServices.AntiCheatClient.EndSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_EndSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result GetProtectMessageOutputLength(Epic.OnlineServices.AntiCheatClient.GetProtectMessageOutputLengthOptions options, System.UInt32& outBufferSizeBytes)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.GetProtectMessageOutputLengthOptionsInternal, Epic.OnlineServices.AntiCheatClient.GetProtectMessageOutputLengthOptions>()

		System.UInt32 default = Epic.OnlineServices.Helper.GetDefault<System.UInt32>()
		outBufferSizeBytes.m_value = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_GetProtectMessageOutputLength(InnerHandle, local3, outBufferSizeBytes) //(IntPtr handle, IntPtr options, UInt32& outBufferSizeBytes)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result PollStatus(Epic.OnlineServices.AntiCheatClient.PollStatusOptions options, Epic.OnlineServices.AntiCheatClient.AntiCheatClientViolationType& outViolationType, System.String& outMessage)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.PollStatusOptionsInternal, Epic.OnlineServices.AntiCheatClient.PollStatusOptions>()

		Epic.OnlineServices.AntiCheatClient.AntiCheatClientViolationType default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.AntiCheatClient.AntiCheatClientViolationType>()
		outViolationType.value__ = default

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_PollStatus(InnerHandle, local4, outViolationType, local7) //(IntPtr handle, IntPtr options, AntiCheatClientViolationType& outViolationType, IntPtr outMessage)
		System.Int32 local15 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local7, outMessage) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result ProtectMessage(Epic.OnlineServices.AntiCheatClient.ProtectMessageOptions options, System.Byte[]& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.ProtectMessageOptionsInternal, Epic.OnlineServices.AntiCheatClient.ProtectMessageOptions>()
		System.UInt32 OutBufferSizeBytes = options.<OutBufferSizeBytes>k__BackingField

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, OutBufferSizeBytes) //(IntPtr& target, UInt32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_ProtectMessage(InnerHandle, local3, local3, OutBufferSizeBytes) //(IntPtr handle, IntPtr options, IntPtr outBuffer, UInt32& outBytesWritten)
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result ReceiveMessageFromPeer(Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptionsInternal, Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromPeerOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_ReceiveMessageFromPeer(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result ReceiveMessageFromServer(Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptionsInternal, Epic.OnlineServices.AntiCheatClient.ReceiveMessageFromServerOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_ReceiveMessageFromServer(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result RegisterPeer(Epic.OnlineServices.AntiCheatClient.RegisterPeerOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.RegisterPeerOptionsInternal, Epic.OnlineServices.AntiCheatClient.RegisterPeerOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_RegisterPeer(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.Void RemoveNotifyMessageToPeer(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatClient_RemoveNotifyMessageToPeer(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.Void RemoveNotifyMessageToServer(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatClient_RemoveNotifyMessageToServer(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.Void RemoveNotifyPeerActionRequired(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatClient_RemoveNotifyPeerActionRequired(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	System.Void RemoveNotifyPeerAuthStatusChanged(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatClient_RemoveNotifyPeerAuthStatusChanged(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result UnprotectMessage(Epic.OnlineServices.AntiCheatClient.UnprotectMessageOptions options, System.Byte[]& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.UnprotectMessageOptionsInternal, Epic.OnlineServices.AntiCheatClient.UnprotectMessageOptions>()
		System.UInt32 OutBufferSizeBytes = options.<OutBufferSizeBytes>k__BackingField

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, OutBufferSizeBytes) //(IntPtr& target, UInt32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_UnprotectMessage(InnerHandle, local3, local3, OutBufferSizeBytes) //(IntPtr handle, IntPtr options, IntPtr outBuffer, UInt32& outBytesWritten)
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	Epic.OnlineServices.Result UnregisterPeer(Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptionsInternal, Epic.OnlineServices.AntiCheatClient.UnregisterPeerOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatClient_UnregisterPeer(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	static System.Void OnMessageToPeerCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatClient.OnMessageToPeerCallback, Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal, Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	static System.Void OnMessageToServerCallbackInternalImplementation(System.IntPtr data)

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallback, Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInfoInternal, Epic.OnlineServices.AntiCheatClient.OnMessageToServerCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)
            goto INSN_1822CBFCE
        endif

		[instruction error - managed method being called is null]

		INSN_1822CBFCE:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	static System.Void OnPeerActionRequiredCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatClient.OnPeerActionRequiredCallback, Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfoInternal, Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatClient.AntiCheatClientInterface
	static System.Void OnPeerAuthStatusChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatClient.OnPeerAuthStatusChangedCallback, Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfoInternal, Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


