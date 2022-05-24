Type: ConnectInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.UInt64 AddNotifyAuthExpiration(Epic.OnlineServices.Connect.AddNotifyAuthExpirationOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnAuthExpirationCallback notification)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.AddNotifyAuthExpirationOptionsInternal, Epic.OnlineServices.Connect.AddNotifyAuthExpirationOptions>()
		Epic.OnlineServices.Connect.OnAuthExpirationCallbackInternal onAuthExpirationCallbackInternal = new Epic.OnlineServices.Connect.OnAuthExpirationCallbackInternal()
		ulong local8 = 0

		onAuthExpirationCallbackInternal..ctor(local8, {'OnAuthExpirationCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Connect_AddNotifyAuthExpiration(InnerHandle, local4, local4, onAuthExpirationCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnAuthExpirationCallbackInternal notification)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.UInt64 AddNotifyLoginStatusChanged(Epic.OnlineServices.Connect.AddNotifyLoginStatusChangedOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnLoginStatusChangedCallback notification)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.AddNotifyLoginStatusChangedOptionsInternal, Epic.OnlineServices.Connect.AddNotifyLoginStatusChangedOptions>()
		Epic.OnlineServices.Connect.OnLoginStatusChangedCallbackInternal onLoginStatusChangedCallbackInternal = new Epic.OnlineServices.Connect.OnLoginStatusChangedCallbackInternal()
		ulong local8 = 0

		onLoginStatusChangedCallbackInternal..ctor(local8, {'OnLoginStatusChangedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_Connect_AddNotifyLoginStatusChanged(InnerHandle, local4, local4, onLoginStatusChangedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLoginStatusChangedCallbackInternal notification)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.Result CopyIdToken(Epic.OnlineServices.Connect.CopyIdTokenOptions options, Epic.OnlineServices.Connect.IdToken& outIdToken)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CopyIdTokenOptionsInternal, Epic.OnlineServices.Connect.CopyIdTokenOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Connect_CopyIdToken()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Connect.IdTokenInternal, Epic.OnlineServices.Connect.IdToken>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Connect_IdToken_Release(local8) //(IntPtr idToken)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.Result CopyProductUserExternalAccountByAccountId(Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountIdOptions options, Epic.OnlineServices.Connect.ExternalAccountInfo& outExternalAccountInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountIdOptionsInternal, Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Connect_CopyProductUserExternalAccountByAccountId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Connect.ExternalAccountInfoInternal, Epic.OnlineServices.Connect.ExternalAccountInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Connect_ExternalAccountInfo_Release(local8) //(IntPtr externalAccountInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.Result CopyProductUserExternalAccountByAccountType(Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptions options, Epic.OnlineServices.Connect.ExternalAccountInfo& outExternalAccountInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptionsInternal, Epic.OnlineServices.Connect.CopyProductUserExternalAccountByAccountTypeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Connect_CopyProductUserExternalAccountByAccountType()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Connect.ExternalAccountInfoInternal, Epic.OnlineServices.Connect.ExternalAccountInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Connect_ExternalAccountInfo_Release(local8) //(IntPtr externalAccountInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.Result CopyProductUserExternalAccountByIndex(Epic.OnlineServices.Connect.CopyProductUserExternalAccountByIndexOptions options, Epic.OnlineServices.Connect.ExternalAccountInfo& outExternalAccountInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CopyProductUserExternalAccountByIndexOptionsInternal, Epic.OnlineServices.Connect.CopyProductUserExternalAccountByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Connect_CopyProductUserExternalAccountByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Connect.ExternalAccountInfoInternal, Epic.OnlineServices.Connect.ExternalAccountInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Connect_ExternalAccountInfo_Release(local8) //(IntPtr externalAccountInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.Result CopyProductUserInfo(Epic.OnlineServices.Connect.CopyProductUserInfoOptions options, Epic.OnlineServices.Connect.ExternalAccountInfo& outExternalAccountInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CopyProductUserInfoOptionsInternal, Epic.OnlineServices.Connect.CopyProductUserInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Connect_CopyProductUserInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Connect.ExternalAccountInfoInternal, Epic.OnlineServices.Connect.ExternalAccountInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Connect_ExternalAccountInfo_Release(local8) //(IntPtr externalAccountInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void CreateDeviceId(Epic.OnlineServices.Connect.CreateDeviceIdOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnCreateDeviceIdCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CreateDeviceIdOptionsInternal, Epic.OnlineServices.Connect.CreateDeviceIdOptions>()
		Epic.OnlineServices.Connect.OnCreateDeviceIdCallbackInternal onCreateDeviceIdCallbackInternal = new Epic.OnlineServices.Connect.OnCreateDeviceIdCallbackInternal()
		ulong local8 = 0

		onCreateDeviceIdCallbackInternal..ctor(local8, {'OnCreateDeviceIdCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_CreateDeviceId(InnerHandle, local4, local4, onCreateDeviceIdCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCreateDeviceIdCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void CreateUser(Epic.OnlineServices.Connect.CreateUserOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnCreateUserCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.CreateUserOptionsInternal, Epic.OnlineServices.Connect.CreateUserOptions>()
		Epic.OnlineServices.Connect.OnCreateUserCallbackInternal onCreateUserCallbackInternal = new Epic.OnlineServices.Connect.OnCreateUserCallbackInternal()
		ulong local8 = 0

		onCreateUserCallbackInternal..ctor(local8, {'OnCreateUserCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_CreateUser(InnerHandle, local4, local4, onCreateUserCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCreateUserCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void DeleteDeviceId(Epic.OnlineServices.Connect.DeleteDeviceIdOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnDeleteDeviceIdCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.DeleteDeviceIdOptionsInternal, Epic.OnlineServices.Connect.DeleteDeviceIdOptions>()
		Epic.OnlineServices.Connect.OnDeleteDeviceIdCallbackInternal onDeleteDeviceIdCallbackInternal = new Epic.OnlineServices.Connect.OnDeleteDeviceIdCallbackInternal()
		ulong local8 = 0

		onDeleteDeviceIdCallbackInternal..ctor(local8, {'OnDeleteDeviceIdCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_DeleteDeviceId(InnerHandle, local4, local4, onDeleteDeviceIdCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDeleteDeviceIdCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.ProductUserId GetExternalAccountMapping(Epic.OnlineServices.Connect.GetExternalAccountMappingsOptions options)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.GetExternalAccountMappingsOptionsInternal, Epic.OnlineServices.Connect.GetExternalAccountMappingsOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Connect_GetExternalAccountMapping(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local2) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>(intPtr, local2) //(IntPtr source, T& target)
		return local2



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.ProductUserId GetLoggedInUserByIndex(System.Int32 index)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.IntPtr intPtr = Epic.OnlineServices.Bindings.EOS_Connect_GetLoggedInUserByIndex(InnerHandle, index) //(IntPtr handle, Int32 index)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.ProductUserId>()
		return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Int32 GetLoggedInUsersCount()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_Connect_GetLoggedInUsersCount(InnerHandle) //(IntPtr handle)
		return int32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.LoginStatus GetLoginStatus(Epic.OnlineServices.ProductUserId localUserId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.LoginStatus loginStatus = Epic.OnlineServices.Bindings.EOS_Connect_GetLoginStatus(InnerHandle, local2) //(IntPtr handle, IntPtr localUserId)
		return loginStatus



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.UInt32 GetProductUserExternalAccountCount(Epic.OnlineServices.Connect.GetProductUserExternalAccountCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.GetProductUserExternalAccountCountOptionsInternal, Epic.OnlineServices.Connect.GetProductUserExternalAccountCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Connect_GetProductUserExternalAccountCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	Epic.OnlineServices.Result GetProductUserIdMapping(Epic.OnlineServices.Connect.GetProductUserIdMappingOptions options, System.String& outBuffer)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.GetProductUserIdMappingOptionsInternal, Epic.OnlineServices.Connect.GetProductUserIdMappingOptions>()

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(local3, 257) //(IntPtr& target, Int32 size)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Connect_GetProductUserIdMapping()
		System.Int32 local11 = result.value__

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)

		System.Boolean boolean4 = Epic.OnlineServices.Helper.TryMarshalGet(local3, outBuffer) //(IntPtr source, String& target)

		System.Boolean boolean5 = Epic.OnlineServices.Helper.TryMarshalDispose(local3) //(IntPtr& value)
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void LinkAccount(Epic.OnlineServices.Connect.LinkAccountOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnLinkAccountCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.LinkAccountOptionsInternal, Epic.OnlineServices.Connect.LinkAccountOptions>()
		Epic.OnlineServices.Connect.OnLinkAccountCallbackInternal onLinkAccountCallbackInternal = new Epic.OnlineServices.Connect.OnLinkAccountCallbackInternal()
		ulong local8 = 0

		onLinkAccountCallbackInternal..ctor(local8, {'OnLinkAccountCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_LinkAccount(InnerHandle, local4, local4, onLinkAccountCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLinkAccountCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void Login(Epic.OnlineServices.Connect.LoginOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnLoginCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.LoginOptionsInternal, Epic.OnlineServices.Connect.LoginOptions>()
		Epic.OnlineServices.Connect.OnLoginCallbackInternal onLoginCallbackInternal = new Epic.OnlineServices.Connect.OnLoginCallbackInternal()
		ulong local8 = 0

		onLoginCallbackInternal..ctor(local8, {'OnLoginCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_Login(InnerHandle, local4, local4, onLoginCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnLoginCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void QueryExternalAccountMappings(Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptionsInternal, Epic.OnlineServices.Connect.QueryExternalAccountMappingsOptions>()
		Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallbackInternal onQueryExternalAccountMappingsCallbackInternal = new Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallbackInternal()
		ulong local8 = 0

		onQueryExternalAccountMappingsCallbackInternal..ctor(local8, {'OnQueryExternalAccountMappingsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_QueryExternalAccountMappings(InnerHandle, local4, local4, onQueryExternalAccountMappingsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryExternalAccountMappingsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void QueryProductUserIdMappings(Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptionsInternal, Epic.OnlineServices.Connect.QueryProductUserIdMappingsOptions>()
		Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallbackInternal onQueryProductUserIdMappingsCallbackInternal = new Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallbackInternal()
		ulong local8 = 0

		onQueryProductUserIdMappingsCallbackInternal..ctor(local8, {'OnQueryProductUserIdMappingsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_QueryProductUserIdMappings(InnerHandle, local4, local4, onQueryProductUserIdMappingsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryProductUserIdMappingsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void RemoveNotifyAuthExpiration(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_RemoveNotifyAuthExpiration(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void RemoveNotifyLoginStatusChanged(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_RemoveNotifyLoginStatusChanged(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void TransferDeviceIdAccount(Epic.OnlineServices.Connect.TransferDeviceIdAccountOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.TransferDeviceIdAccountOptionsInternal, Epic.OnlineServices.Connect.TransferDeviceIdAccountOptions>()
		Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallbackInternal onTransferDeviceIdAccountCallbackInternal = new Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallbackInternal()
		ulong local8 = 0

		onTransferDeviceIdAccountCallbackInternal..ctor(local8, {'OnTransferDeviceIdAccountCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_TransferDeviceIdAccount(InnerHandle, local4, local4, onTransferDeviceIdAccountCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnTransferDeviceIdAccountCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void UnlinkAccount(Epic.OnlineServices.Connect.UnlinkAccountOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnUnlinkAccountCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.UnlinkAccountOptionsInternal, Epic.OnlineServices.Connect.UnlinkAccountOptions>()
		Epic.OnlineServices.Connect.OnUnlinkAccountCallbackInternal onUnlinkAccountCallbackInternal = new Epic.OnlineServices.Connect.OnUnlinkAccountCallbackInternal()
		ulong local8 = 0

		onUnlinkAccountCallbackInternal..ctor(local8, {'OnUnlinkAccountCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_UnlinkAccount(InnerHandle, local4, local4, onUnlinkAccountCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUnlinkAccountCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	System.Void VerifyIdToken(Epic.OnlineServices.Connect.VerifyIdTokenOptions options, System.Object clientData, Epic.OnlineServices.Connect.OnVerifyIdTokenCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Connect.VerifyIdTokenOptionsInternal, Epic.OnlineServices.Connect.VerifyIdTokenOptions>()
		Epic.OnlineServices.Connect.OnVerifyIdTokenCallbackInternal onVerifyIdTokenCallbackInternal = new Epic.OnlineServices.Connect.OnVerifyIdTokenCallbackInternal()
		ulong local8 = 0

		onVerifyIdTokenCallbackInternal..ctor(local8, {'OnVerifyIdTokenCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Connect_VerifyIdToken(InnerHandle, local4, local4, onVerifyIdTokenCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnVerifyIdTokenCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnAuthExpirationCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnAuthExpirationCallback, Epic.OnlineServices.Connect.AuthExpirationCallbackInfoInternal, Epic.OnlineServices.Connect.AuthExpirationCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnCreateDeviceIdCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnCreateDeviceIdCallback, Epic.OnlineServices.Connect.CreateDeviceIdCallbackInfoInternal, Epic.OnlineServices.Connect.CreateDeviceIdCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnCreateUserCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnCreateUserCallback, Epic.OnlineServices.Connect.CreateUserCallbackInfoInternal, Epic.OnlineServices.Connect.CreateUserCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnDeleteDeviceIdCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnDeleteDeviceIdCallback, Epic.OnlineServices.Connect.DeleteDeviceIdCallbackInfoInternal, Epic.OnlineServices.Connect.DeleteDeviceIdCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnLinkAccountCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnLinkAccountCallback, Epic.OnlineServices.Connect.LinkAccountCallbackInfoInternal, Epic.OnlineServices.Connect.LinkAccountCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnLoginCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnLoginCallback, Epic.OnlineServices.Connect.LoginCallbackInfoInternal, Epic.OnlineServices.Connect.LoginCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnLoginStatusChangedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnLoginStatusChangedCallback, Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfoInternal, Epic.OnlineServices.Connect.LoginStatusChangedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnQueryExternalAccountMappingsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnQueryExternalAccountMappingsCallback, Epic.OnlineServices.Connect.QueryExternalAccountMappingsCallbackInfoInternal, Epic.OnlineServices.Connect.QueryExternalAccountMappingsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnQueryProductUserIdMappingsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnQueryProductUserIdMappingsCallback, Epic.OnlineServices.Connect.QueryProductUserIdMappingsCallbackInfoInternal, Epic.OnlineServices.Connect.QueryProductUserIdMappingsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnTransferDeviceIdAccountCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnTransferDeviceIdAccountCallback, Epic.OnlineServices.Connect.TransferDeviceIdAccountCallbackInfoInternal, Epic.OnlineServices.Connect.TransferDeviceIdAccountCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnUnlinkAccountCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnUnlinkAccountCallback, Epic.OnlineServices.Connect.UnlinkAccountCallbackInfoInternal, Epic.OnlineServices.Connect.UnlinkAccountCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Connect.ConnectInterface
	static System.Void OnVerifyIdTokenCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Connect.OnVerifyIdTokenCallback, Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfoInternal, Epic.OnlineServices.Connect.VerifyIdTokenCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


