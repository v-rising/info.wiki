Type: AuthInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.UInt64 AddNotifyLoginStatusChanged(Epic.OnlineServices.Auth.AddNotifyLoginStatusChangedOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnLoginStatusChangedCallback notification)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.AddNotifyLoginStatusChangedOptionsInternal, Epic.OnlineServices.Auth.AddNotifyLoginStatusChangedOptions>()
		Epic.OnlineServices.Auth.OnLoginStatusChangedCallbackInternal onLoginStatusChangedCallbackInternal = new Epic.OnlineServices.Auth.OnLoginStatusChangedCallbackInternal()
		ulong local8 = 0

		onLoginStatusChangedCallbackInternal..ctor(local8, {'OnLoginStatusChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Auth_AddNotifyLoginStatusChanged(InnerHandle, local4, local4, onLoginStatusChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLoginStatusChangedCallbackInternal notification)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	Epic.OnlineServices.Result CopyIdToken(Epic.OnlineServices.Auth.CopyIdTokenOptions options, Epic.OnlineServices.Auth.IdToken& outIdToken)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.CopyIdTokenOptionsInternal, Epic.OnlineServices.Auth.CopyIdTokenOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Auth_CopyIdToken()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.IdTokenInternal, Epic.OnlineServices.Auth.IdToken>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Auth_IdToken_Release(local8) //(IntPtr idToken)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	Epic.OnlineServices.Result CopyUserAuthToken(Epic.OnlineServices.Auth.CopyUserAuthTokenOptions options, Epic.OnlineServices.EpicAccountId localUserId, Epic.OnlineServices.Auth.Token& outUserAuthToken)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.CopyUserAuthTokenOptionsInternal, Epic.OnlineServices.Auth.CopyUserAuthTokenOptions>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet(local4, localUserId) //(IntPtr& target, Handle source)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Auth_CopyUserAuthToken(InnerHandle, local4, local4, local4) //(IntPtr handle, IntPtr options, IntPtr localUserId, IntPtr& outUserAuthToken)
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Auth.TokenInternal, Epic.OnlineServices.Auth.Token>()

		if (boolean4 != False)

		    Epic.OnlineServices.Bindings.EOS_Auth_Token_Release(local4) //(IntPtr authToken)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void DeletePersistentAuth(Epic.OnlineServices.Auth.DeletePersistentAuthOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnDeletePersistentAuthCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.DeletePersistentAuthOptionsInternal, Epic.OnlineServices.Auth.DeletePersistentAuthOptions>()
		Epic.OnlineServices.Auth.OnDeletePersistentAuthCallbackInternal onDeletePersistentAuthCallbackInternal = new Epic.OnlineServices.Auth.OnDeletePersistentAuthCallbackInternal()
		ulong local8 = 0

		onDeletePersistentAuthCallbackInternal..ctor(local8, {'OnDeletePersistentAuthCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_DeletePersistentAuth(InnerHandle, local4, local4, onDeletePersistentAuthCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDeletePersistentAuthCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	Epic.OnlineServices.EpicAccountId GetLoggedInAccountByIndex(System.Int32 index)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Auth_GetLoggedInAccountByIndex(InnerHandle, index) //(IntPtr handle, Int32 index)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Int32 GetLoggedInAccountsCount()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_Auth_GetLoggedInAccountsCount(InnerHandle) //(IntPtr handle)
		return int32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	Epic.OnlineServices.LoginStatus GetLoginStatus(Epic.OnlineServices.EpicAccountId localUserId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.LoginStatus loginStatus = Epic.OnlineServices.Bindings.EOS_Auth_GetLoginStatus(InnerHandle, local2) //(IntPtr handle, IntPtr localUserId)
		return loginStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	Epic.OnlineServices.EpicAccountId GetMergedAccountByIndex(Epic.OnlineServices.EpicAccountId localUserId, System.UInt32 index)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet(local3, localUserId) //(IntPtr& target, Handle source)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Auth_GetMergedAccountByIndex(InnerHandle, local3, index) //(IntPtr handle, IntPtr localUserId, UInt32 index)
		InnerHandle = intPtr

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>(InnerHandle, local3) //(IntPtr source, T& target)
		return local3



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.UInt32 GetMergedAccountsCount(Epic.OnlineServices.EpicAccountId localUserId)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Auth_GetMergedAccountsCount(InnerHandle, local2) //(IntPtr handle, IntPtr localUserId)
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	Epic.OnlineServices.Result GetSelectedAccountId(Epic.OnlineServices.EpicAccountId localUserId, Epic.OnlineServices.EpicAccountId& outSelectedAccountId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Auth_GetSelectedAccountId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.EpicAccountId>()
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void LinkAccount(Epic.OnlineServices.Auth.LinkAccountOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnLinkAccountCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.LinkAccountOptionsInternal, Epic.OnlineServices.Auth.LinkAccountOptions>()
		Epic.OnlineServices.Auth.OnLinkAccountCallbackInternal onLinkAccountCallbackInternal = new Epic.OnlineServices.Auth.OnLinkAccountCallbackInternal()
		ulong local8 = 0

		onLinkAccountCallbackInternal..ctor(local8, {'OnLinkAccountCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_LinkAccount(InnerHandle, local4, local4, onLinkAccountCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLinkAccountCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void Login(Epic.OnlineServices.Auth.LoginOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnLoginCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.LoginOptionsInternal, Epic.OnlineServices.Auth.LoginOptions>()
		Epic.OnlineServices.Auth.OnLoginCallbackInternal onLoginCallbackInternal = new Epic.OnlineServices.Auth.OnLoginCallbackInternal()
		ulong local8 = 0

		onLoginCallbackInternal..ctor(local8, {'OnLoginCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_Login(InnerHandle, local4, local4, onLoginCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLoginCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void Logout(Epic.OnlineServices.Auth.LogoutOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnLogoutCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.LogoutOptionsInternal, Epic.OnlineServices.Auth.LogoutOptions>()
		Epic.OnlineServices.Auth.OnLogoutCallbackInternal onLogoutCallbackInternal = new Epic.OnlineServices.Auth.OnLogoutCallbackInternal()
		ulong local8 = 0

		onLogoutCallbackInternal..ctor(local8, {'OnLogoutCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_Logout(InnerHandle, local4, local4, onLogoutCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLogoutCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void QueryIdToken(Epic.OnlineServices.Auth.QueryIdTokenOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnQueryIdTokenCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.QueryIdTokenOptionsInternal, Epic.OnlineServices.Auth.QueryIdTokenOptions>()
		Epic.OnlineServices.Auth.OnQueryIdTokenCallbackInternal onQueryIdTokenCallbackInternal = new Epic.OnlineServices.Auth.OnQueryIdTokenCallbackInternal()
		ulong local8 = 0

		onQueryIdTokenCallbackInternal..ctor(local8, {'OnQueryIdTokenCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_QueryIdToken(InnerHandle, local4, local4, onQueryIdTokenCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryIdTokenCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void RemoveNotifyLoginStatusChanged(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_RemoveNotifyLoginStatusChanged(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void VerifyIdToken(Epic.OnlineServices.Auth.VerifyIdTokenOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnVerifyIdTokenCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.VerifyIdTokenOptionsInternal, Epic.OnlineServices.Auth.VerifyIdTokenOptions>()
		Epic.OnlineServices.Auth.OnVerifyIdTokenCallbackInternal onVerifyIdTokenCallbackInternal = new Epic.OnlineServices.Auth.OnVerifyIdTokenCallbackInternal()
		ulong local8 = 0

		onVerifyIdTokenCallbackInternal..ctor(local8, {'OnVerifyIdTokenCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_VerifyIdToken(InnerHandle, local4, local4, onVerifyIdTokenCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnVerifyIdTokenCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void VerifyUserAuth(Epic.OnlineServices.Auth.VerifyUserAuthOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnVerifyUserAuthCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.VerifyUserAuthOptionsInternal, Epic.OnlineServices.Auth.VerifyUserAuthOptions>()
		Epic.OnlineServices.Auth.OnVerifyUserAuthCallbackInternal onVerifyUserAuthCallbackInternal = new Epic.OnlineServices.Auth.OnVerifyUserAuthCallbackInternal()
		ulong local8 = 0

		onVerifyUserAuthCallbackInternal..ctor(local8, {'OnVerifyUserAuthCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_VerifyUserAuth(InnerHandle, local4, local4, onVerifyUserAuthCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnVerifyUserAuthCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnDeletePersistentAuthCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnDeletePersistentAuthCallback, Epic.OnlineServices.Auth.DeletePersistentAuthCallbackInfoInternal, Epic.OnlineServices.Auth.DeletePersistentAuthCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnLinkAccountCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnLinkAccountCallback, Epic.OnlineServices.Auth.LinkAccountCallbackInfoInternal, Epic.OnlineServices.Auth.LinkAccountCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnLoginCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnLoginCallback, Epic.OnlineServices.Auth.LoginCallbackInfoInternal, Epic.OnlineServices.Auth.LoginCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnLoginStatusChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnLoginStatusChangedCallback, Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfoInternal, Epic.OnlineServices.Auth.LoginStatusChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnLogoutCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnLogoutCallback, Epic.OnlineServices.Auth.LogoutCallbackInfoInternal, Epic.OnlineServices.Auth.LogoutCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnQueryIdTokenCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnQueryIdTokenCallback, Epic.OnlineServices.Auth.QueryIdTokenCallbackInfoInternal, Epic.OnlineServices.Auth.QueryIdTokenCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnVerifyIdTokenCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnVerifyIdTokenCallback, Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfoInternal, Epic.OnlineServices.Auth.VerifyIdTokenCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	static System.Void OnVerifyUserAuthCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Auth.OnVerifyUserAuthCallback, Epic.OnlineServices.Auth.VerifyUserAuthCallbackInfoInternal, Epic.OnlineServices.Auth.VerifyUserAuthCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Auth.AuthInterface
	System.Void Login(Epic.OnlineServices.Auth.IOSLoginOptions options, System.Object clientData, Epic.OnlineServices.Auth.OnLoginCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Auth.IOSLoginOptionsInternal, Epic.OnlineServices.Auth.IOSLoginOptions>()
		Epic.OnlineServices.Auth.OnLoginCallbackInternal onLoginCallbackInternal = new Epic.OnlineServices.Auth.OnLoginCallbackInternal()
		ulong local8 = 0

		onLoginCallbackInternal..ctor(local8, {'OnLoginCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Auth_Login(InnerHandle, local4, local4, onLoginCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLoginCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return


