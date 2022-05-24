Type: LobbyInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyJoinLobbyAccepted(Epic.OnlineServices.Lobby.AddNotifyJoinLobbyAcceptedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnJoinLobbyAcceptedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyJoinLobbyAcceptedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyJoinLobbyAcceptedOptions>()
		Epic.OnlineServices.Lobby.OnJoinLobbyAcceptedCallbackInternal onJoinLobbyAcceptedCallbackInternal = new Epic.OnlineServices.Lobby.OnJoinLobbyAcceptedCallbackInternal()
		ulong local8 = 0

		onJoinLobbyAcceptedCallbackInternal..ctor(local8, {'OnJoinLobbyAcceptedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyJoinLobbyAccepted(InnerHandle, local4, local4, onJoinLobbyAcceptedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnJoinLobbyAcceptedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyLobbyInviteAccepted(Epic.OnlineServices.Lobby.AddNotifyLobbyInviteAcceptedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnLobbyInviteAcceptedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyLobbyInviteAcceptedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyLobbyInviteAcceptedOptions>()
		Epic.OnlineServices.Lobby.OnLobbyInviteAcceptedCallbackInternal onLobbyInviteAcceptedCallbackInternal = new Epic.OnlineServices.Lobby.OnLobbyInviteAcceptedCallbackInternal()
		ulong local8 = 0

		onLobbyInviteAcceptedCallbackInternal..ctor(local8, {'OnLobbyInviteAcceptedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyLobbyInviteAccepted(InnerHandle, local4, local4, onLobbyInviteAcceptedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLobbyInviteAcceptedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyLobbyInviteReceived(Epic.OnlineServices.Lobby.AddNotifyLobbyInviteReceivedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnLobbyInviteReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyLobbyInviteReceivedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyLobbyInviteReceivedOptions>()
		Epic.OnlineServices.Lobby.OnLobbyInviteReceivedCallbackInternal onLobbyInviteReceivedCallbackInternal = new Epic.OnlineServices.Lobby.OnLobbyInviteReceivedCallbackInternal()
		ulong local8 = 0

		onLobbyInviteReceivedCallbackInternal..ctor(local8, {'OnLobbyInviteReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyLobbyInviteReceived(InnerHandle, local4, local4, onLobbyInviteReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLobbyInviteReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyLobbyMemberStatusReceived(Epic.OnlineServices.Lobby.AddNotifyLobbyMemberStatusReceivedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnLobbyMemberStatusReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyLobbyMemberStatusReceivedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyLobbyMemberStatusReceivedOptions>()
		Epic.OnlineServices.Lobby.OnLobbyMemberStatusReceivedCallbackInternal onLobbyMemberStatusReceivedCallbackInternal = new Epic.OnlineServices.Lobby.OnLobbyMemberStatusReceivedCallbackInternal()
		ulong local8 = 0

		onLobbyMemberStatusReceivedCallbackInternal..ctor(local8, {'OnLobbyMemberStatusReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyLobbyMemberStatusReceived(InnerHandle, local4, local4, onLobbyMemberStatusReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLobbyMemberStatusReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyLobbyMemberUpdateReceived(Epic.OnlineServices.Lobby.AddNotifyLobbyMemberUpdateReceivedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnLobbyMemberUpdateReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyLobbyMemberUpdateReceivedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyLobbyMemberUpdateReceivedOptions>()
		Epic.OnlineServices.Lobby.OnLobbyMemberUpdateReceivedCallbackInternal onLobbyMemberUpdateReceivedCallbackInternal = new Epic.OnlineServices.Lobby.OnLobbyMemberUpdateReceivedCallbackInternal()
		ulong local8 = 0

		onLobbyMemberUpdateReceivedCallbackInternal..ctor(local8, {'OnLobbyMemberUpdateReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyLobbyMemberUpdateReceived(InnerHandle, local4, local4, onLobbyMemberUpdateReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLobbyMemberUpdateReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyLobbyUpdateReceived(Epic.OnlineServices.Lobby.AddNotifyLobbyUpdateReceivedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnLobbyUpdateReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyLobbyUpdateReceivedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyLobbyUpdateReceivedOptions>()
		Epic.OnlineServices.Lobby.OnLobbyUpdateReceivedCallbackInternal onLobbyUpdateReceivedCallbackInternal = new Epic.OnlineServices.Lobby.OnLobbyUpdateReceivedCallbackInternal()
		ulong local8 = 0

		onLobbyUpdateReceivedCallbackInternal..ctor(local8, {'OnLobbyUpdateReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyLobbyUpdateReceived(InnerHandle, local4, local4, onLobbyUpdateReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLobbyUpdateReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt64 AddNotifyRTCRoomConnectionChanged(Epic.OnlineServices.Lobby.AddNotifyRTCRoomConnectionChangedOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnRTCRoomConnectionChangedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.AddNotifyRTCRoomConnectionChangedOptionsInternal, Epic.OnlineServices.Lobby.AddNotifyRTCRoomConnectionChangedOptions>()
		Epic.OnlineServices.Lobby.OnRTCRoomConnectionChangedCallbackInternal onRTCRoomConnectionChangedCallbackInternal = new Epic.OnlineServices.Lobby.OnRTCRoomConnectionChangedCallbackInternal()
		ulong local8 = 0

		onRTCRoomConnectionChangedCallbackInternal..ctor(local8, {'OnRTCRoomConnectionChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Lobby_AddNotifyRTCRoomConnectionChanged(InnerHandle, local4, local4, onRTCRoomConnectionChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRTCRoomConnectionChangedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result CopyLobbyDetailsHandle(Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleOptions options, Epic.OnlineServices.Lobby.LobbyDetails& outLobbyDetailsHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleOptionsInternal, Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_CopyLobbyDetailsHandle()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result CopyLobbyDetailsHandleByInviteId(Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleByInviteIdOptions options, Epic.OnlineServices.Lobby.LobbyDetails& outLobbyDetailsHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleByInviteIdOptionsInternal, Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleByInviteIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_CopyLobbyDetailsHandleByInviteId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result CopyLobbyDetailsHandleByUiEventId(Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleByUiEventIdOptions options, Epic.OnlineServices.Lobby.LobbyDetails& outLobbyDetailsHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleByUiEventIdOptionsInternal, Epic.OnlineServices.Lobby.CopyLobbyDetailsHandleByUiEventIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_CopyLobbyDetailsHandleByUiEventId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void CreateLobby(Epic.OnlineServices.Lobby.CreateLobbyOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnCreateLobbyCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.CreateLobbyOptionsInternal, Epic.OnlineServices.Lobby.CreateLobbyOptions>()
		Epic.OnlineServices.Lobby.OnCreateLobbyCallbackInternal onCreateLobbyCallbackInternal = new Epic.OnlineServices.Lobby.OnCreateLobbyCallbackInternal()
		ulong local8 = 0

		onCreateLobbyCallbackInternal..ctor(local8, {'OnCreateLobbyCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_CreateLobby(InnerHandle, local4, local4, onCreateLobbyCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCreateLobbyCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result CreateLobbySearch(Epic.OnlineServices.Lobby.CreateLobbySearchOptions options, Epic.OnlineServices.Lobby.LobbySearch& outLobbySearchHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.CreateLobbySearchOptionsInternal, Epic.OnlineServices.Lobby.CreateLobbySearchOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_CreateLobbySearch()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbySearch>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void DestroyLobby(Epic.OnlineServices.Lobby.DestroyLobbyOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnDestroyLobbyCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.DestroyLobbyOptionsInternal, Epic.OnlineServices.Lobby.DestroyLobbyOptions>()
		Epic.OnlineServices.Lobby.OnDestroyLobbyCallbackInternal onDestroyLobbyCallbackInternal = new Epic.OnlineServices.Lobby.OnDestroyLobbyCallbackInternal()
		ulong local8 = 0

		onDestroyLobbyCallbackInternal..ctor(local8, {'OnDestroyLobbyCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_DestroyLobby(InnerHandle, local4, local4, onDestroyLobbyCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDestroyLobbyCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.UInt32 GetInviteCount(Epic.OnlineServices.Lobby.GetInviteCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.GetInviteCountOptionsInternal, Epic.OnlineServices.Lobby.GetInviteCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Lobby_GetInviteCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result GetInviteIdByIndex(Epic.OnlineServices.Lobby.GetInviteIdByIndexOptions options, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.GetInviteIdByIndexOptionsInternal, Epic.OnlineServices.Lobby.GetInviteIdByIndexOptions>()
		System.Int32 65 = 65

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 65) //(IntPtr& target, Int32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_GetInviteIdByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result GetRTCRoomName(Epic.OnlineServices.Lobby.GetRTCRoomNameOptions options, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.GetRTCRoomNameOptionsInternal, Epic.OnlineServices.Lobby.GetRTCRoomNameOptions>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 256) //(IntPtr& target, UInt32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_GetRTCRoomName()
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result IsRTCRoomConnected(Epic.OnlineServices.Lobby.IsRTCRoomConnectedOptions options, System.Boolean& bOutIsConnected)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.IsRTCRoomConnectedOptionsInternal, Epic.OnlineServices.Lobby.IsRTCRoomConnectedOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_IsRTCRoomConnected()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet(local8, bOutIsConnected) //(Int32 source, Boolean& target)
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void JoinLobby(Epic.OnlineServices.Lobby.JoinLobbyOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnJoinLobbyCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.JoinLobbyOptionsInternal, Epic.OnlineServices.Lobby.JoinLobbyOptions>()
		Epic.OnlineServices.Lobby.OnJoinLobbyCallbackInternal onJoinLobbyCallbackInternal = new Epic.OnlineServices.Lobby.OnJoinLobbyCallbackInternal()
		ulong local8 = 0

		onJoinLobbyCallbackInternal..ctor(local8, {'OnJoinLobbyCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_JoinLobby(InnerHandle, local4, local4, onJoinLobbyCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnJoinLobbyCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void KickMember(Epic.OnlineServices.Lobby.KickMemberOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnKickMemberCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.KickMemberOptionsInternal, Epic.OnlineServices.Lobby.KickMemberOptions>()
		Epic.OnlineServices.Lobby.OnKickMemberCallbackInternal onKickMemberCallbackInternal = new Epic.OnlineServices.Lobby.OnKickMemberCallbackInternal()
		ulong local8 = 0

		onKickMemberCallbackInternal..ctor(local8, {'OnKickMemberCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_KickMember(InnerHandle, local4, local4, onKickMemberCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnKickMemberCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void LeaveLobby(Epic.OnlineServices.Lobby.LeaveLobbyOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnLeaveLobbyCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LeaveLobbyOptionsInternal, Epic.OnlineServices.Lobby.LeaveLobbyOptions>()
		Epic.OnlineServices.Lobby.OnLeaveLobbyCallbackInternal onLeaveLobbyCallbackInternal = new Epic.OnlineServices.Lobby.OnLeaveLobbyCallbackInternal()
		ulong local8 = 0

		onLeaveLobbyCallbackInternal..ctor(local8, {'OnLeaveLobbyCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_LeaveLobby(InnerHandle, local4, local4, onLeaveLobbyCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLeaveLobbyCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void PromoteMember(Epic.OnlineServices.Lobby.PromoteMemberOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnPromoteMemberCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.PromoteMemberOptionsInternal, Epic.OnlineServices.Lobby.PromoteMemberOptions>()
		Epic.OnlineServices.Lobby.OnPromoteMemberCallbackInternal onPromoteMemberCallbackInternal = new Epic.OnlineServices.Lobby.OnPromoteMemberCallbackInternal()
		ulong local8 = 0

		onPromoteMemberCallbackInternal..ctor(local8, {'OnPromoteMemberCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_PromoteMember(InnerHandle, local4, local4, onPromoteMemberCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnPromoteMemberCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void QueryInvites(Epic.OnlineServices.Lobby.QueryInvitesOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnQueryInvitesCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.QueryInvitesOptionsInternal, Epic.OnlineServices.Lobby.QueryInvitesOptions>()
		Epic.OnlineServices.Lobby.OnQueryInvitesCallbackInternal onQueryInvitesCallbackInternal = new Epic.OnlineServices.Lobby.OnQueryInvitesCallbackInternal()
		ulong local8 = 0

		onQueryInvitesCallbackInternal..ctor(local8, {'OnQueryInvitesCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_QueryInvites(InnerHandle, local4, local4, onQueryInvitesCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryInvitesCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RejectInvite(Epic.OnlineServices.Lobby.RejectInviteOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnRejectInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.RejectInviteOptionsInternal, Epic.OnlineServices.Lobby.RejectInviteOptions>()
		Epic.OnlineServices.Lobby.OnRejectInviteCallbackInternal onRejectInviteCallbackInternal = new Epic.OnlineServices.Lobby.OnRejectInviteCallbackInternal()
		ulong local8 = 0

		onRejectInviteCallbackInternal..ctor(local8, {'OnRejectInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RejectInvite(InnerHandle, local4, local4, onRejectInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRejectInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyJoinLobbyAccepted(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyJoinLobbyAccepted(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyLobbyInviteAccepted(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyLobbyInviteAccepted(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyLobbyInviteReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyLobbyInviteReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyLobbyMemberStatusReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyLobbyMemberStatusReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyLobbyMemberUpdateReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyLobbyMemberUpdateReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyLobbyUpdateReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyLobbyUpdateReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void RemoveNotifyRTCRoomConnectionChanged(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_RemoveNotifyRTCRoomConnectionChanged(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void SendInvite(Epic.OnlineServices.Lobby.SendInviteOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnSendInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.SendInviteOptionsInternal, Epic.OnlineServices.Lobby.SendInviteOptions>()
		Epic.OnlineServices.Lobby.OnSendInviteCallbackInternal onSendInviteCallbackInternal = new Epic.OnlineServices.Lobby.OnSendInviteCallbackInternal()
		ulong local8 = 0

		onSendInviteCallbackInternal..ctor(local8, {'OnSendInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_SendInvite(InnerHandle, local4, local4, onSendInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSendInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	System.Void UpdateLobby(Epic.OnlineServices.Lobby.UpdateLobbyOptions options, System.Object clientData, Epic.OnlineServices.Lobby.OnUpdateLobbyCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.UpdateLobbyOptionsInternal, Epic.OnlineServices.Lobby.UpdateLobbyOptions>()
		Epic.OnlineServices.Lobby.OnUpdateLobbyCallbackInternal onUpdateLobbyCallbackInternal = new Epic.OnlineServices.Lobby.OnUpdateLobbyCallbackInternal()
		ulong local8 = 0

		onUpdateLobbyCallbackInternal..ctor(local8, {'OnUpdateLobbyCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Lobby_UpdateLobby(InnerHandle, local4, local4, onUpdateLobbyCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUpdateLobbyCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	Epic.OnlineServices.Result UpdateLobbyModification(Epic.OnlineServices.Lobby.UpdateLobbyModificationOptions options, Epic.OnlineServices.Lobby.LobbyModification& outLobbyModificationHandle)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.UpdateLobbyModificationOptionsInternal, Epic.OnlineServices.Lobby.UpdateLobbyModificationOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Lobby_UpdateLobbyModification()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Lobby.LobbyModification>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnCreateLobbyCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnCreateLobbyCallback, Epic.OnlineServices.Lobby.CreateLobbyCallbackInfoInternal, Epic.OnlineServices.Lobby.CreateLobbyCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnDestroyLobbyCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnDestroyLobbyCallback, Epic.OnlineServices.Lobby.DestroyLobbyCallbackInfoInternal, Epic.OnlineServices.Lobby.DestroyLobbyCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnJoinLobbyAcceptedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnJoinLobbyAcceptedCallback, Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfoInternal, Epic.OnlineServices.Lobby.JoinLobbyAcceptedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnJoinLobbyCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnJoinLobbyCallback, Epic.OnlineServices.Lobby.JoinLobbyCallbackInfoInternal, Epic.OnlineServices.Lobby.JoinLobbyCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnKickMemberCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnKickMemberCallback, Epic.OnlineServices.Lobby.KickMemberCallbackInfoInternal, Epic.OnlineServices.Lobby.KickMemberCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnLeaveLobbyCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnLeaveLobbyCallback, Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfoInternal, Epic.OnlineServices.Lobby.LeaveLobbyCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnLobbyInviteAcceptedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnLobbyInviteAcceptedCallback, Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfoInternal, Epic.OnlineServices.Lobby.LobbyInviteAcceptedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnLobbyInviteReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnLobbyInviteReceivedCallback, Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfoInternal, Epic.OnlineServices.Lobby.LobbyInviteReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnLobbyMemberStatusReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnLobbyMemberStatusReceivedCallback, Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfoInternal, Epic.OnlineServices.Lobby.LobbyMemberStatusReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnLobbyMemberUpdateReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnLobbyMemberUpdateReceivedCallback, Epic.OnlineServices.Lobby.LobbyMemberUpdateReceivedCallbackInfoInternal, Epic.OnlineServices.Lobby.LobbyMemberUpdateReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnLobbyUpdateReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnLobbyUpdateReceivedCallback, Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfoInternal, Epic.OnlineServices.Lobby.LobbyUpdateReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnPromoteMemberCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnPromoteMemberCallback, Epic.OnlineServices.Lobby.PromoteMemberCallbackInfoInternal, Epic.OnlineServices.Lobby.PromoteMemberCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnQueryInvitesCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnQueryInvitesCallback, Epic.OnlineServices.Lobby.QueryInvitesCallbackInfoInternal, Epic.OnlineServices.Lobby.QueryInvitesCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnRTCRoomConnectionChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnRTCRoomConnectionChangedCallback, Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfoInternal, Epic.OnlineServices.Lobby.RTCRoomConnectionChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnRejectInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnRejectInviteCallback, Epic.OnlineServices.Lobby.RejectInviteCallbackInfoInternal, Epic.OnlineServices.Lobby.RejectInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnSendInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnSendInviteCallback, Epic.OnlineServices.Lobby.SendInviteCallbackInfoInternal, Epic.OnlineServices.Lobby.SendInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyInterface
	static System.Void OnUpdateLobbyCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Lobby.OnUpdateLobbyCallback, Epic.OnlineServices.Lobby.UpdateLobbyCallbackInfoInternal, Epic.OnlineServices.Lobby.UpdateLobbyCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


