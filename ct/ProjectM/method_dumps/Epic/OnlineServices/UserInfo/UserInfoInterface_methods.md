Type: UserInfoInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	Epic.OnlineServices.Result CopyExternalUserInfoByAccountId(Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountIdOptions options, Epic.OnlineServices.UserInfo.ExternalUserInfo& outExternalUserInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountIdOptionsInternal, Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UserInfo_CopyExternalUserInfoByAccountId()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.UserInfo.ExternalUserInfoInternal, Epic.OnlineServices.UserInfo.ExternalUserInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_UserInfo_ExternalUserInfo_Release(local8) //(IntPtr externalUserInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	Epic.OnlineServices.Result CopyExternalUserInfoByAccountType(Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptions options, Epic.OnlineServices.UserInfo.ExternalUserInfo& outExternalUserInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptionsInternal, Epic.OnlineServices.UserInfo.CopyExternalUserInfoByAccountTypeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UserInfo_CopyExternalUserInfoByAccountType()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.UserInfo.ExternalUserInfoInternal, Epic.OnlineServices.UserInfo.ExternalUserInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_UserInfo_ExternalUserInfo_Release(local8) //(IntPtr externalUserInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	Epic.OnlineServices.Result CopyExternalUserInfoByIndex(Epic.OnlineServices.UserInfo.CopyExternalUserInfoByIndexOptions options, Epic.OnlineServices.UserInfo.ExternalUserInfo& outExternalUserInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.CopyExternalUserInfoByIndexOptionsInternal, Epic.OnlineServices.UserInfo.CopyExternalUserInfoByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UserInfo_CopyExternalUserInfoByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.UserInfo.ExternalUserInfoInternal, Epic.OnlineServices.UserInfo.ExternalUserInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_UserInfo_ExternalUserInfo_Release(local8) //(IntPtr externalUserInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	Epic.OnlineServices.Result CopyUserInfo(Epic.OnlineServices.UserInfo.CopyUserInfoOptions options, Epic.OnlineServices.UserInfo.UserInfoData& outUserInfo)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.CopyUserInfoOptionsInternal, Epic.OnlineServices.UserInfo.CopyUserInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_UserInfo_CopyUserInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.UserInfo.UserInfoDataInternal, Epic.OnlineServices.UserInfo.UserInfoData>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_UserInfo_Release(local8) //(IntPtr userInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	System.UInt32 GetExternalUserInfoCount(Epic.OnlineServices.UserInfo.GetExternalUserInfoCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.GetExternalUserInfoCountOptionsInternal, Epic.OnlineServices.UserInfo.GetExternalUserInfoCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_UserInfo_GetExternalUserInfoCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	System.Void QueryUserInfo(Epic.OnlineServices.UserInfo.QueryUserInfoOptions options, System.Object clientData, Epic.OnlineServices.UserInfo.OnQueryUserInfoCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.QueryUserInfoOptionsInternal, Epic.OnlineServices.UserInfo.QueryUserInfoOptions>()
		Epic.OnlineServices.UserInfo.OnQueryUserInfoCallbackInternal onQueryUserInfoCallbackInternal = new Epic.OnlineServices.UserInfo.OnQueryUserInfoCallbackInternal()
		ulong local8 = 0

		onQueryUserInfoCallbackInternal..ctor(local8, {'OnQueryUserInfoCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_UserInfo_QueryUserInfo(InnerHandle, local4, local4, onQueryUserInfoCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryUserInfoCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	System.Void QueryUserInfoByDisplayName(Epic.OnlineServices.UserInfo.QueryUserInfoByDisplayNameOptions options, System.Object clientData, Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.QueryUserInfoByDisplayNameOptionsInternal, Epic.OnlineServices.UserInfo.QueryUserInfoByDisplayNameOptions>()
		Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallbackInternal onQueryUserInfoByDisplayNameCallbackInternal = new Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallbackInternal()
		ulong local8 = 0

		onQueryUserInfoByDisplayNameCallbackInternal..ctor(local8, {'OnQueryUserInfoByDisplayNameCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_UserInfo_QueryUserInfoByDisplayName(InnerHandle, local4, local4, onQueryUserInfoByDisplayNameCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryUserInfoByDisplayNameCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	System.Void QueryUserInfoByExternalAccount(Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptions options, System.Object clientData, Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptionsInternal, Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountOptions>()
		Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallbackInternal onQueryUserInfoByExternalAccountCallbackInternal = new Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallbackInternal()
		ulong local8 = 0

		onQueryUserInfoByExternalAccountCallbackInternal..ctor(local8, {'OnQueryUserInfoByExternalAccountCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_UserInfo_QueryUserInfoByExternalAccount(InnerHandle, local4, local4, onQueryUserInfoByExternalAccountCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryUserInfoByExternalAccountCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	static System.Void OnQueryUserInfoByDisplayNameCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.UserInfo.OnQueryUserInfoByDisplayNameCallback, Epic.OnlineServices.UserInfo.QueryUserInfoByDisplayNameCallbackInfoInternal, Epic.OnlineServices.UserInfo.QueryUserInfoByDisplayNameCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	static System.Void OnQueryUserInfoByExternalAccountCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.UserInfo.OnQueryUserInfoByExternalAccountCallback, Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfoInternal, Epic.OnlineServices.UserInfo.QueryUserInfoByExternalAccountCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.UserInfo.UserInfoInterface
	static System.Void OnQueryUserInfoCallbackInternalImplementation(System.IntPtr data)

		if (constant1 == 0)
		endif
        
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.UserInfo.OnQueryUserInfoCallback, Epic.OnlineServices.UserInfo.QueryUserInfoCallbackInfoInternal, Epic.OnlineServices.UserInfo.QueryUserInfoCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean == False)
            goto INSN_1826DAD0E
        endif

		[instruction error - managed method being called is null]

		INSN_1826DAD0E:
		return
		throw new System.NullReferenceException()


