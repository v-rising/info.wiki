Type: P2PInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result AcceptConnection(Epic.OnlineServices.P2P.AcceptConnectionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.AcceptConnectionOptionsInternal, Epic.OnlineServices.P2P.AcceptConnectionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_AcceptConnection(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.UInt64 AddNotifyIncomingPacketQueueFull(Epic.OnlineServices.P2P.AddNotifyIncomingPacketQueueFullOptions options, System.Object clientData, Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallback incomingPacketQueueFullHandler)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.AddNotifyIncomingPacketQueueFullOptionsInternal, Epic.OnlineServices.P2P.AddNotifyIncomingPacketQueueFullOptions>()
		Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallbackInternal onIncomingPacketQueueFullCallbackInternal = new Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallbackInternal()
		ulong local8 = 0

		onIncomingPacketQueueFullCallbackInternal..ctor(local8, {'OnIncomingPacketQueueFullCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_P2P_AddNotifyIncomingPacketQueueFull(InnerHandle, local4, local4, onIncomingPacketQueueFullCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnIncomingPacketQueueFullCallbackInternal incomingPacketQueueFullHandler)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.UInt64 AddNotifyPeerConnectionClosed(Epic.OnlineServices.P2P.AddNotifyPeerConnectionClosedOptions options, System.Object clientData, Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallback connectionClosedHandler)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.AddNotifyPeerConnectionClosedOptionsInternal, Epic.OnlineServices.P2P.AddNotifyPeerConnectionClosedOptions>()
		Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallbackInternal onRemoteConnectionClosedCallbackInternal = new Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallbackInternal()
		ulong local8 = 0

		onRemoteConnectionClosedCallbackInternal..ctor(local8, {'OnRemoteConnectionClosedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_P2P_AddNotifyPeerConnectionClosed(InnerHandle, local4, local4, onRemoteConnectionClosedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRemoteConnectionClosedCallbackInternal connectionClosedHandler)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.UInt64 AddNotifyPeerConnectionEstablished(Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptions options, System.Object clientData, Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallback connectionEstablishedHandler)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptionsInternal, Epic.OnlineServices.P2P.AddNotifyPeerConnectionEstablishedOptions>()
		Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallbackInternal onPeerConnectionEstablishedCallbackInternal = new Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallbackInternal()
		ulong local8 = 0

		onPeerConnectionEstablishedCallbackInternal..ctor(local8, {'OnPeerConnectionEstablishedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_P2P_AddNotifyPeerConnectionEstablished(InnerHandle, local4, local4, onPeerConnectionEstablishedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnPeerConnectionEstablishedCallbackInternal connectionEstablishedHandler)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.UInt64 AddNotifyPeerConnectionRequest(Epic.OnlineServices.P2P.AddNotifyPeerConnectionRequestOptions options, System.Object clientData, Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallback connectionRequestHandler)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.AddNotifyPeerConnectionRequestOptionsInternal, Epic.OnlineServices.P2P.AddNotifyPeerConnectionRequestOptions>()
		Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallbackInternal onIncomingConnectionRequestCallbackInternal = new Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallbackInternal()
		ulong local8 = 0

		onIncomingConnectionRequestCallbackInternal..ctor(local8, {'OnIncomingConnectionRequestCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_P2P_AddNotifyPeerConnectionRequest(InnerHandle, local4, local4, onIncomingConnectionRequestCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnIncomingConnectionRequestCallbackInternal connectionRequestHandler)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result ClearPacketQueue(Epic.OnlineServices.P2P.ClearPacketQueueOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.ClearPacketQueueOptionsInternal, Epic.OnlineServices.P2P.ClearPacketQueueOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_ClearPacketQueue(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result CloseConnection(Epic.OnlineServices.P2P.CloseConnectionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.CloseConnectionOptionsInternal, Epic.OnlineServices.P2P.CloseConnectionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_CloseConnection(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result CloseConnections(Epic.OnlineServices.P2P.CloseConnectionsOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.CloseConnectionsOptionsInternal, Epic.OnlineServices.P2P.CloseConnectionsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_CloseConnections(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result GetNATType(Epic.OnlineServices.P2P.GetNATTypeOptions options, Epic.OnlineServices.P2P.NATType& outNATType)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.GetNATTypeOptionsInternal, Epic.OnlineServices.P2P.GetNATTypeOptions>()

		Epic.OnlineServices.P2P.NATType default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.P2P.NATType>()
		outNATType.value__ = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_GetNATType(InnerHandle, local3, outNATType) //(IntPtr handle, IntPtr options, NATType& outNATType)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result GetNextReceivedPacketSize(Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptions options, System.UInt32& outPacketSizeBytes)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptionsInternal, Epic.OnlineServices.P2P.GetNextReceivedPacketSizeOptions>()

		System.UInt32 default = Epic.OnlineServices.Helper.GetDefault<System.UInt32>()
		outPacketSizeBytes.m_value = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_GetNextReceivedPacketSize(InnerHandle, local3, outPacketSizeBytes) //(IntPtr handle, IntPtr options, UInt32& outPacketSizeBytes)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result GetPacketQueueInfo(Epic.OnlineServices.P2P.GetPacketQueueInfoOptions options, Epic.OnlineServices.P2P.PacketQueueInfo& outPacketQueueInfo)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.GetPacketQueueInfoOptionsInternal, Epic.OnlineServices.P2P.GetPacketQueueInfoOptions>()

		Epic.OnlineServices.P2P.PacketQueueInfoInternal default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.P2P.PacketQueueInfoInternal>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField
		System.UInt64 m_IncomingPacketQueueCurrentPacketCount = default.m_IncomingPacketQueueCurrentPacketCount
		System.UInt64 m_OutgoingPacketQueueCurrentSizeBytes = default.m_OutgoingPacketQueueCurrentSizeBytes

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_GetPacketQueueInfo()
		System.Int32 local13 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.P2P.PacketQueueInfoInternal, Epic.OnlineServices.P2P.PacketQueueInfo>()
		return local13



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result GetPortRange(Epic.OnlineServices.P2P.GetPortRangeOptions options, System.UInt16& outPort, System.UInt16& outNumAdditionalPortsToTry)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.GetPortRangeOptionsInternal, Epic.OnlineServices.P2P.GetPortRangeOptions>()

		System.UInt16 default = Epic.OnlineServices.Helper.GetDefault<System.UInt16>()
		outPort.m_value = default

		System.UInt16 default2 = Epic.OnlineServices.Helper.GetDefault<System.UInt16>()
		outNumAdditionalPortsToTry.m_value = default2
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_GetPortRange(InnerHandle, local4, outPort, outNumAdditionalPortsToTry) //(IntPtr handle, IntPtr options, UInt16& outPort, UInt16& outNumAdditionalPortsToTry)
		System.Int32 local12 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local12



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result GetRelayControl(Epic.OnlineServices.P2P.GetRelayControlOptions options, Epic.OnlineServices.P2P.RelayControl& outRelayControl)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.GetRelayControlOptionsInternal, Epic.OnlineServices.P2P.GetRelayControlOptions>()

		Epic.OnlineServices.P2P.RelayControl default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.P2P.RelayControl>()
		outRelayControl.value__ = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_GetRelayControl(InnerHandle, local3, outRelayControl) //(IntPtr handle, IntPtr options, RelayControl& outRelayControl)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void QueryNATType(Epic.OnlineServices.P2P.QueryNATTypeOptions options, System.Object clientData, Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.QueryNATTypeOptionsInternal, Epic.OnlineServices.P2P.QueryNATTypeOptions>()
		Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallbackInternal onQueryNATTypeCompleteCallbackInternal = new Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallbackInternal()
		ulong local8 = 0

		onQueryNATTypeCompleteCallbackInternal..ctor(local8, {'OnQueryNATTypeCompleteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_P2P_QueryNATType(InnerHandle, local4, local4, onQueryNATTypeCompleteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryNATTypeCompleteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result ReceivePacket(Epic.OnlineServices.P2P.ReceivePacketOptions options, Epic.OnlineServices.ProductUserId& outPeerId, Epic.OnlineServices.P2P.SocketId& outSocketId, System.Byte& outChannel, System.Byte[]& outData)
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.ReceivePacketOptionsInternal, Epic.OnlineServices.P2P.ReceivePacketOptions>()

		Epic.OnlineServices.P2P.SocketIdInternal default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.P2P.SocketIdInternal>()

		System.Byte default2 = Epic.OnlineServices.Helper.GetDefault<System.Byte>()
		options. = default2

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_ReceivePacket()
		System.Int32 local16 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(InnerHandle) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.P2P.SocketIdInternal, Epic.OnlineServices.P2P.SocketId>()

		System.Boolean boolean6 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()

		System.Boolean boolean7 = Epic.OnlineServices.Helper.TryMarshalDispose(InnerHandle) //(IntPtr& value)
		return local16



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void RemoveNotifyIncomingPacketQueueFull(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_P2P_RemoveNotifyIncomingPacketQueueFull(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void RemoveNotifyPeerConnectionClosed(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_P2P_RemoveNotifyPeerConnectionClosed(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void RemoveNotifyPeerConnectionEstablished(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_P2P_RemoveNotifyPeerConnectionEstablished(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	System.Void RemoveNotifyPeerConnectionRequest(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_P2P_RemoveNotifyPeerConnectionRequest(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result SendPacket(Epic.OnlineServices.P2P.SendPacketOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SendPacketOptionsInternal, Epic.OnlineServices.P2P.SendPacketOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_SendPacket(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result SetPacketQueueSize(Epic.OnlineServices.P2P.SetPacketQueueSizeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SetPacketQueueSizeOptionsInternal, Epic.OnlineServices.P2P.SetPacketQueueSizeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_SetPacketQueueSize(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result SetPortRange(Epic.OnlineServices.P2P.SetPortRangeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SetPortRangeOptionsInternal, Epic.OnlineServices.P2P.SetPortRangeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_SetPortRange(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	Epic.OnlineServices.Result SetRelayControl(Epic.OnlineServices.P2P.SetRelayControlOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.P2P.SetRelayControlOptionsInternal, Epic.OnlineServices.P2P.SetRelayControlOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_P2P_SetRelayControl(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	static System.Void OnIncomingConnectionRequestCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.P2P.OnIncomingConnectionRequestCallback, Epic.OnlineServices.P2P.OnIncomingConnectionRequestInfoInternal, Epic.OnlineServices.P2P.OnIncomingConnectionRequestInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	static System.Void OnIncomingPacketQueueFullCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.P2P.OnIncomingPacketQueueFullCallback, Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfoInternal, Epic.OnlineServices.P2P.OnIncomingPacketQueueFullInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	static System.Void OnPeerConnectionEstablishedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.P2P.OnPeerConnectionEstablishedCallback, Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfoInternal, Epic.OnlineServices.P2P.OnPeerConnectionEstablishedInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	static System.Void OnQueryNATTypeCompleteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.P2P.OnQueryNATTypeCompleteCallback, Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfoInternal, Epic.OnlineServices.P2P.OnQueryNATTypeCompleteInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.P2P.P2PInterface
	static System.Void OnRemoteConnectionClosedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.P2P.OnRemoteConnectionClosedCallback, Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfoInternal, Epic.OnlineServices.P2P.OnRemoteConnectionClosedInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


