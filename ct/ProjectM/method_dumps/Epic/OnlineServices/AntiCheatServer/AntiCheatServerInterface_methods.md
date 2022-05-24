Type: AntiCheatServerInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.UInt64 AddNotifyClientActionRequired(Epic.OnlineServices.AntiCheatServer.AddNotifyClientActionRequiredOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.AddNotifyClientActionRequiredOptionsInternal, Epic.OnlineServices.AntiCheatServer.AddNotifyClientActionRequiredOptions>()
		Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallbackInternal onClientActionRequiredCallbackInternal = new Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallbackInternal()
		ulong local8 = 0

		onClientActionRequiredCallbackInternal..ctor(local8, {'OnClientActionRequiredCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_AddNotifyClientActionRequired(InnerHandle, local4, local4, onClientActionRequiredCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnClientActionRequiredCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.UInt64 AddNotifyClientAuthStatusChanged(Epic.OnlineServices.AntiCheatServer.AddNotifyClientAuthStatusChangedOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.AddNotifyClientAuthStatusChangedOptionsInternal, Epic.OnlineServices.AntiCheatServer.AddNotifyClientAuthStatusChangedOptions>()
		Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallbackInternal onClientAuthStatusChangedCallbackInternal = new Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallbackInternal()
		ulong local8 = 0

		onClientAuthStatusChangedCallbackInternal..ctor(local8, {'OnClientAuthStatusChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_AddNotifyClientAuthStatusChanged(InnerHandle, local4, local4, onClientAuthStatusChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnClientAuthStatusChangedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.UInt64 AddNotifyMessageToClient(Epic.OnlineServices.AntiCheatServer.AddNotifyMessageToClientOptions options, System.Object clientData, Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.AddNotifyMessageToClientOptionsInternal, Epic.OnlineServices.AntiCheatServer.AddNotifyMessageToClientOptions>()
		Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallbackInternal onMessageToClientCallbackInternal = new Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallbackInternal()
		ulong local8 = 0

		onMessageToClientCallbackInternal..ctor(local8, {'OnMessageToClientCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_AddNotifyMessageToClient(InnerHandle, local4, local4, onMessageToClientCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnMessageToClientCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result BeginSession(Epic.OnlineServices.AntiCheatServer.BeginSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.BeginSessionOptionsInternal, Epic.OnlineServices.AntiCheatServer.BeginSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_BeginSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result EndSession(Epic.OnlineServices.AntiCheatServer.EndSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.EndSessionOptionsInternal, Epic.OnlineServices.AntiCheatServer.EndSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_EndSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result GetProtectMessageOutputLength(Epic.OnlineServices.AntiCheatServer.GetProtectMessageOutputLengthOptions options, System.UInt32& outBufferSizeBytes)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.GetProtectMessageOutputLengthOptionsInternal, Epic.OnlineServices.AntiCheatServer.GetProtectMessageOutputLengthOptions>()

		System.UInt32 default = Epic.OnlineServices.Helper.GetDefault<System.UInt32>()
		outBufferSizeBytes.m_value = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_GetProtectMessageOutputLength(InnerHandle, local3, outBufferSizeBytes) //(IntPtr handle, IntPtr options, UInt32& outBufferSizeBytes)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogEvent(Epic.OnlineServices.AntiCheatCommon.LogEventOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogEventOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogEvent(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogGameRoundEnd(Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogGameRoundEndOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogGameRoundEnd(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogGameRoundStart(Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogGameRoundStartOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogGameRoundStart(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerDespawn(Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerDespawnOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerDespawn(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerRevive(Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerReviveOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerRevive(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerSpawn(Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerSpawnOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerSpawn(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerTakeDamage(Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerTakeDamageOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerTakeDamage(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerTick(Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerTickOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerTick(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerUseAbility(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerUseAbilityOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerUseAbility(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result LogPlayerUseWeapon(Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptionsInternal, Epic.OnlineServices.AntiCheatCommon.LogPlayerUseWeaponOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_LogPlayerUseWeapon(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result ProtectMessage(Epic.OnlineServices.AntiCheatServer.ProtectMessageOptions options, System.Byte[]& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.ProtectMessageOptionsInternal, Epic.OnlineServices.AntiCheatServer.ProtectMessageOptions>()
		System.UInt32 OutBufferSizeBytes = options.<OutBufferSizeBytes>k__BackingField

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, OutBufferSizeBytes) //(IntPtr& target, UInt32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_ProtectMessage(InnerHandle, local3, local3, OutBufferSizeBytes) //(IntPtr handle, IntPtr options, IntPtr outBuffer, UInt32& outBytesWritten)
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result ReceiveMessageFromClient(Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptionsInternal, Epic.OnlineServices.AntiCheatServer.ReceiveMessageFromClientOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_ReceiveMessageFromClient(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result RegisterClient(Epic.OnlineServices.AntiCheatServer.RegisterClientOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal, Epic.OnlineServices.AntiCheatServer.RegisterClientOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_RegisterClient(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result RegisterEvent(Epic.OnlineServices.AntiCheatCommon.RegisterEventOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal, Epic.OnlineServices.AntiCheatCommon.RegisterEventOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_RegisterEvent(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.Void RemoveNotifyClientActionRequired(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatServer_RemoveNotifyClientActionRequired(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.Void RemoveNotifyClientAuthStatusChanged(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatServer_RemoveNotifyClientAuthStatusChanged(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	System.Void RemoveNotifyMessageToClient(System.UInt64 notificationId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(notificationId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_AntiCheatServer_RemoveNotifyMessageToClient(InnerHandle, notificationId) //(IntPtr handle, UInt64 notificationId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result SetClientDetails(Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptionsInternal, Epic.OnlineServices.AntiCheatCommon.SetClientDetailsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_SetClientDetails(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result SetClientNetworkState(Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptionsInternal, Epic.OnlineServices.AntiCheatServer.SetClientNetworkStateOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_SetClientNetworkState(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result SetGameSessionId(Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptionsInternal, Epic.OnlineServices.AntiCheatCommon.SetGameSessionIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_SetGameSessionId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result UnprotectMessage(Epic.OnlineServices.AntiCheatServer.UnprotectMessageOptions options, System.Byte[]& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.UnprotectMessageOptionsInternal, Epic.OnlineServices.AntiCheatServer.UnprotectMessageOptions>()
		System.UInt32 OutBufferSizeBytes = options.<OutBufferSizeBytes>k__BackingField

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, OutBufferSizeBytes) //(IntPtr& target, UInt32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_UnprotectMessage(InnerHandle, local3, local3, OutBufferSizeBytes) //(IntPtr handle, IntPtr options, IntPtr outBuffer, UInt32& outBytesWritten)
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<System.Byte>()

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	Epic.OnlineServices.Result UnregisterClient(Epic.OnlineServices.AntiCheatServer.UnregisterClientOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.AntiCheatServer.UnregisterClientOptionsInternal, Epic.OnlineServices.AntiCheatServer.UnregisterClientOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_AntiCheatServer_UnregisterClient(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	static System.Void OnClientActionRequiredCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatServer.OnClientActionRequiredCallback, Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfoInternal, Epic.OnlineServices.AntiCheatCommon.OnClientActionRequiredCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	static System.Void OnClientAuthStatusChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatServer.OnClientAuthStatusChangedCallback, Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfoInternal, Epic.OnlineServices.AntiCheatCommon.OnClientAuthStatusChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.AntiCheatServer.AntiCheatServerInterface
	static System.Void OnMessageToClientCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.AntiCheatServer.OnMessageToClientCallback, Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfoInternal, Epic.OnlineServices.AntiCheatCommon.OnMessageToClientCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


