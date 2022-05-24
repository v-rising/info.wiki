Type: SessionsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.UInt64 AddNotifyJoinSessionAccepted(Epic.OnlineServices.Sessions.AddNotifyJoinSessionAcceptedOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AddNotifyJoinSessionAcceptedOptionsInternal, Epic.OnlineServices.Sessions.AddNotifyJoinSessionAcceptedOptions>()
		Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallbackInternal onJoinSessionAcceptedCallbackInternal = new Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallbackInternal()
		ulong local8 = 0

		onJoinSessionAcceptedCallbackInternal..ctor(local8, {'OnJoinSessionAcceptedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Sessions_AddNotifyJoinSessionAccepted(InnerHandle, local4, local4, onJoinSessionAcceptedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnJoinSessionAcceptedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.UInt64 AddNotifySessionInviteAccepted(Epic.OnlineServices.Sessions.AddNotifySessionInviteAcceptedOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AddNotifySessionInviteAcceptedOptionsInternal, Epic.OnlineServices.Sessions.AddNotifySessionInviteAcceptedOptions>()
		Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallbackInternal onSessionInviteAcceptedCallbackInternal = new Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallbackInternal()
		ulong local8 = 0

		onSessionInviteAcceptedCallbackInternal..ctor(local8, {'OnSessionInviteAcceptedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Sessions_AddNotifySessionInviteAccepted(InnerHandle, local4, local4, onSessionInviteAcceptedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSessionInviteAcceptedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.UInt64 AddNotifySessionInviteReceived(Epic.OnlineServices.Sessions.AddNotifySessionInviteReceivedOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.AddNotifySessionInviteReceivedOptionsInternal, Epic.OnlineServices.Sessions.AddNotifySessionInviteReceivedOptions>()
		Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallbackInternal onSessionInviteReceivedCallbackInternal = new Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallbackInternal()
		ulong local8 = 0

		onSessionInviteReceivedCallbackInternal..ctor(local8, {'OnSessionInviteReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Sessions_AddNotifySessionInviteReceived(InnerHandle, local4, local4, onSessionInviteReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSessionInviteReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result CopyActiveSessionHandle(Epic.OnlineServices.Sessions.CopyActiveSessionHandleOptions options, Epic.OnlineServices.Sessions.ActiveSession& outSessionHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.CopyActiveSessionHandleOptionsInternal, Epic.OnlineServices.Sessions.CopyActiveSessionHandleOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_CopyActiveSessionHandle()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.ActiveSession>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result CopySessionHandleByInviteId(Epic.OnlineServices.Sessions.CopySessionHandleByInviteIdOptions options, Epic.OnlineServices.Sessions.SessionDetails& outSessionHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.CopySessionHandleByInviteIdOptionsInternal, Epic.OnlineServices.Sessions.CopySessionHandleByInviteIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_CopySessionHandleByInviteId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result CopySessionHandleByUiEventId(Epic.OnlineServices.Sessions.CopySessionHandleByUiEventIdOptions options, Epic.OnlineServices.Sessions.SessionDetails& outSessionHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.CopySessionHandleByUiEventIdOptionsInternal, Epic.OnlineServices.Sessions.CopySessionHandleByUiEventIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_CopySessionHandleByUiEventId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result CopySessionHandleForPresence(Epic.OnlineServices.Sessions.CopySessionHandleForPresenceOptions options, Epic.OnlineServices.Sessions.SessionDetails& outSessionHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.CopySessionHandleForPresenceOptionsInternal, Epic.OnlineServices.Sessions.CopySessionHandleForPresenceOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_CopySessionHandleForPresence()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionDetails>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result CreateSessionModification(Epic.OnlineServices.Sessions.CreateSessionModificationOptions options, Epic.OnlineServices.Sessions.SessionModification& outSessionModificationHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.CreateSessionModificationOptionsInternal, Epic.OnlineServices.Sessions.CreateSessionModificationOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_CreateSessionModification()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionModification>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result CreateSessionSearch(Epic.OnlineServices.Sessions.CreateSessionSearchOptions options, Epic.OnlineServices.Sessions.SessionSearch& outSessionSearchHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.CreateSessionSearchOptionsInternal, Epic.OnlineServices.Sessions.CreateSessionSearchOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_CreateSessionSearch()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionSearch>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void DestroySession(Epic.OnlineServices.Sessions.DestroySessionOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnDestroySessionCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.DestroySessionOptionsInternal, Epic.OnlineServices.Sessions.DestroySessionOptions>()
		Epic.OnlineServices.Sessions.OnDestroySessionCallbackInternal onDestroySessionCallbackInternal = new Epic.OnlineServices.Sessions.OnDestroySessionCallbackInternal()
		ulong local8 = 0

		onDestroySessionCallbackInternal..ctor(local8, {'OnDestroySessionCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_DestroySession(InnerHandle, local4, local4, onDestroySessionCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDestroySessionCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result DumpSessionState(Epic.OnlineServices.Sessions.DumpSessionStateOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.DumpSessionStateOptionsInternal, Epic.OnlineServices.Sessions.DumpSessionStateOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_DumpSessionState(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void EndSession(Epic.OnlineServices.Sessions.EndSessionOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnEndSessionCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.EndSessionOptionsInternal, Epic.OnlineServices.Sessions.EndSessionOptions>()
		Epic.OnlineServices.Sessions.OnEndSessionCallbackInternal onEndSessionCallbackInternal = new Epic.OnlineServices.Sessions.OnEndSessionCallbackInternal()
		ulong local8 = 0

		onEndSessionCallbackInternal..ctor(local8, {'OnEndSessionCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_EndSession(InnerHandle, local4, local4, onEndSessionCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnEndSessionCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.UInt32 GetInviteCount(Epic.OnlineServices.Sessions.GetInviteCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.GetInviteCountOptionsInternal, Epic.OnlineServices.Sessions.GetInviteCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Sessions_GetInviteCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result GetInviteIdByIndex(Epic.OnlineServices.Sessions.GetInviteIdByIndexOptions options, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.GetInviteIdByIndexOptionsInternal, Epic.OnlineServices.Sessions.GetInviteIdByIndexOptions>()
		System.Int32 65 = 65

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 65) //(IntPtr& target, Int32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_GetInviteIdByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result IsUserInSession(Epic.OnlineServices.Sessions.IsUserInSessionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.IsUserInSessionOptionsInternal, Epic.OnlineServices.Sessions.IsUserInSessionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_IsUserInSession(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void JoinSession(Epic.OnlineServices.Sessions.JoinSessionOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnJoinSessionCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.JoinSessionOptionsInternal, Epic.OnlineServices.Sessions.JoinSessionOptions>()
		Epic.OnlineServices.Sessions.OnJoinSessionCallbackInternal onJoinSessionCallbackInternal = new Epic.OnlineServices.Sessions.OnJoinSessionCallbackInternal()
		ulong local8 = 0

		onJoinSessionCallbackInternal..ctor(local8, {'OnJoinSessionCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_JoinSession(InnerHandle, local4, local4, onJoinSessionCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnJoinSessionCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void QueryInvites(Epic.OnlineServices.Sessions.QueryInvitesOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnQueryInvitesCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.QueryInvitesOptionsInternal, Epic.OnlineServices.Sessions.QueryInvitesOptions>()
		Epic.OnlineServices.Sessions.OnQueryInvitesCallbackInternal onQueryInvitesCallbackInternal = new Epic.OnlineServices.Sessions.OnQueryInvitesCallbackInternal()
		ulong local8 = 0

		onQueryInvitesCallbackInternal..ctor(local8, {'OnQueryInvitesCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_QueryInvites(InnerHandle, local4, local4, onQueryInvitesCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryInvitesCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void RegisterPlayers(Epic.OnlineServices.Sessions.RegisterPlayersOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnRegisterPlayersCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.RegisterPlayersOptionsInternal, Epic.OnlineServices.Sessions.RegisterPlayersOptions>()
		Epic.OnlineServices.Sessions.OnRegisterPlayersCallbackInternal onRegisterPlayersCallbackInternal = new Epic.OnlineServices.Sessions.OnRegisterPlayersCallbackInternal()
		ulong local8 = 0

		onRegisterPlayersCallbackInternal..ctor(local8, {'OnRegisterPlayersCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_RegisterPlayers(InnerHandle, local4, local4, onRegisterPlayersCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRegisterPlayersCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void RejectInvite(Epic.OnlineServices.Sessions.RejectInviteOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnRejectInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.RejectInviteOptionsInternal, Epic.OnlineServices.Sessions.RejectInviteOptions>()
		Epic.OnlineServices.Sessions.OnRejectInviteCallbackInternal onRejectInviteCallbackInternal = new Epic.OnlineServices.Sessions.OnRejectInviteCallbackInternal()
		ulong local8 = 0

		onRejectInviteCallbackInternal..ctor(local8, {'OnRejectInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_RejectInvite(InnerHandle, local4, local4, onRejectInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRejectInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void RemoveNotifyJoinSessionAccepted(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_RemoveNotifyJoinSessionAccepted(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void RemoveNotifySessionInviteAccepted(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_RemoveNotifySessionInviteAccepted(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void RemoveNotifySessionInviteReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_RemoveNotifySessionInviteReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void SendInvite(Epic.OnlineServices.Sessions.SendInviteOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnSendInviteCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SendInviteOptionsInternal, Epic.OnlineServices.Sessions.SendInviteOptions>()
		Epic.OnlineServices.Sessions.OnSendInviteCallbackInternal onSendInviteCallbackInternal = new Epic.OnlineServices.Sessions.OnSendInviteCallbackInternal()
		ulong local8 = 0

		onSendInviteCallbackInternal..ctor(local8, {'OnSendInviteCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_SendInvite(InnerHandle, local4, local4, onSendInviteCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSendInviteCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void StartSession(Epic.OnlineServices.Sessions.StartSessionOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnStartSessionCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.StartSessionOptionsInternal, Epic.OnlineServices.Sessions.StartSessionOptions>()
		Epic.OnlineServices.Sessions.OnStartSessionCallbackInternal onStartSessionCallbackInternal = new Epic.OnlineServices.Sessions.OnStartSessionCallbackInternal()
		ulong local8 = 0

		onStartSessionCallbackInternal..ctor(local8, {'OnStartSessionCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_StartSession(InnerHandle, local4, local4, onStartSessionCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnStartSessionCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void UnregisterPlayers(Epic.OnlineServices.Sessions.UnregisterPlayersOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnUnregisterPlayersCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.UnregisterPlayersOptionsInternal, Epic.OnlineServices.Sessions.UnregisterPlayersOptions>()
		Epic.OnlineServices.Sessions.OnUnregisterPlayersCallbackInternal onUnregisterPlayersCallbackInternal = new Epic.OnlineServices.Sessions.OnUnregisterPlayersCallbackInternal()
		ulong local8 = 0

		onUnregisterPlayersCallbackInternal..ctor(local8, {'OnUnregisterPlayersCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_UnregisterPlayers(InnerHandle, local4, local4, onUnregisterPlayersCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUnregisterPlayersCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	System.Void UpdateSession(Epic.OnlineServices.Sessions.UpdateSessionOptions options, System.Object clientData, Epic.OnlineServices.Sessions.OnUpdateSessionCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.UpdateSessionOptionsInternal, Epic.OnlineServices.Sessions.UpdateSessionOptions>()
		Epic.OnlineServices.Sessions.OnUpdateSessionCallbackInternal onUpdateSessionCallbackInternal = new Epic.OnlineServices.Sessions.OnUpdateSessionCallbackInternal()
		ulong local8 = 0

		onUpdateSessionCallbackInternal..ctor(local8, {'OnUpdateSessionCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sessions_UpdateSession(InnerHandle, local4, local4, onUpdateSessionCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUpdateSessionCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	Epic.OnlineServices.Result UpdateSessionModification(Epic.OnlineServices.Sessions.UpdateSessionModificationOptions options, Epic.OnlineServices.Sessions.SessionModification& outSessionModificationHandle)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.UpdateSessionModificationOptionsInternal, Epic.OnlineServices.Sessions.UpdateSessionModificationOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sessions_UpdateSessionModification()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sessions.SessionModification>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnDestroySessionCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnDestroySessionCallback, Epic.OnlineServices.Sessions.DestroySessionCallbackInfoInternal, Epic.OnlineServices.Sessions.DestroySessionCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnEndSessionCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnEndSessionCallback, Epic.OnlineServices.Sessions.EndSessionCallbackInfoInternal, Epic.OnlineServices.Sessions.EndSessionCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnJoinSessionAcceptedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnJoinSessionAcceptedCallback, Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfoInternal, Epic.OnlineServices.Sessions.JoinSessionAcceptedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnJoinSessionCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnJoinSessionCallback, Epic.OnlineServices.Sessions.JoinSessionCallbackInfoInternal, Epic.OnlineServices.Sessions.JoinSessionCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnQueryInvitesCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnQueryInvitesCallback, Epic.OnlineServices.Sessions.QueryInvitesCallbackInfoInternal, Epic.OnlineServices.Sessions.QueryInvitesCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnRegisterPlayersCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnRegisterPlayersCallback, Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfoInternal, Epic.OnlineServices.Sessions.RegisterPlayersCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnRejectInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnRejectInviteCallback, Epic.OnlineServices.Sessions.RejectInviteCallbackInfoInternal, Epic.OnlineServices.Sessions.RejectInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnSendInviteCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnSendInviteCallback, Epic.OnlineServices.Sessions.SendInviteCallbackInfoInternal, Epic.OnlineServices.Sessions.SendInviteCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnSessionInviteAcceptedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnSessionInviteAcceptedCallback, Epic.OnlineServices.Sessions.SessionInviteAcceptedCallbackInfoInternal, Epic.OnlineServices.Sessions.SessionInviteAcceptedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnSessionInviteReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnSessionInviteReceivedCallback, Epic.OnlineServices.Sessions.SessionInviteReceivedCallbackInfoInternal, Epic.OnlineServices.Sessions.SessionInviteReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnStartSessionCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnStartSessionCallback, Epic.OnlineServices.Sessions.StartSessionCallbackInfoInternal, Epic.OnlineServices.Sessions.StartSessionCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnUnregisterPlayersCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnUnregisterPlayersCallback, Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfoInternal, Epic.OnlineServices.Sessions.UnregisterPlayersCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionsInterface
	static System.Void OnUpdateSessionCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sessions.OnUpdateSessionCallback, Epic.OnlineServices.Sessions.UpdateSessionCallbackInfoInternal, Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


