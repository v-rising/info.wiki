Type: KWSInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.UInt64 AddNotifyPermissionsUpdateReceived(Epic.OnlineServices.KWS.AddNotifyPermissionsUpdateReceivedOptions options, System.Object clientData, Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallback notificationFn)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.AddNotifyPermissionsUpdateReceivedOptionsInternal, Epic.OnlineServices.KWS.AddNotifyPermissionsUpdateReceivedOptions>()
		Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallbackInternal onPermissionsUpdateReceivedCallbackInternal = new Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallbackInternal()
		ulong local8 = 0

		onPermissionsUpdateReceivedCallbackInternal..ctor(local8, {'OnPermissionsUpdateReceivedCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt64 uInt64 = Epic.OnlineServices.Bindings.EOS_KWS_AddNotifyPermissionsUpdateReceived(InnerHandle, local4, local4, onPermissionsUpdateReceivedCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnPermissionsUpdateReceivedCallbackInternal notificationFn)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAssignNotificationIdToCallback(local4, uInt64) //(IntPtr clientDataAddress, UInt64 notificationId)
		return uInt64



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	Epic.OnlineServices.Result CopyPermissionByIndex(Epic.OnlineServices.KWS.CopyPermissionByIndexOptions options, Epic.OnlineServices.KWS.PermissionStatus& outPermission)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.CopyPermissionByIndexOptionsInternal, Epic.OnlineServices.KWS.CopyPermissionByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_KWS_CopyPermissionByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.KWS.PermissionStatusInternal, Epic.OnlineServices.KWS.PermissionStatus>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_KWS_PermissionStatus_Release(local8) //(IntPtr permissionStatus)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void CreateUser(Epic.OnlineServices.KWS.CreateUserOptions options, System.Object clientData, Epic.OnlineServices.KWS.OnCreateUserCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.CreateUserOptionsInternal, Epic.OnlineServices.KWS.CreateUserOptions>()
		Epic.OnlineServices.KWS.OnCreateUserCallbackInternal onCreateUserCallbackInternal = new Epic.OnlineServices.KWS.OnCreateUserCallbackInternal()
		ulong local8 = 0

		onCreateUserCallbackInternal..ctor(local8, {'OnCreateUserCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_KWS_CreateUser(InnerHandle, local4, local4, onCreateUserCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnCreateUserCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	Epic.OnlineServices.Result GetPermissionByKey(Epic.OnlineServices.KWS.GetPermissionByKeyOptions options, Epic.OnlineServices.KWS.KWSPermissionStatus& outPermission)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.GetPermissionByKeyOptionsInternal, Epic.OnlineServices.KWS.GetPermissionByKeyOptions>()

		Epic.OnlineServices.KWS.KWSPermissionStatus default = Epic.OnlineServices.Helper.GetDefault<Epic.OnlineServices.KWS.KWSPermissionStatus>()
		outPermission.value__ = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_KWS_GetPermissionByKey(InnerHandle, local3, outPermission) //(IntPtr handle, IntPtr options, KWSPermissionStatus& outPermission)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Int32 GetPermissionsCount(Epic.OnlineServices.KWS.GetPermissionsCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.GetPermissionsCountOptionsInternal, Epic.OnlineServices.KWS.GetPermissionsCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.Int32 int32 = Epic.OnlineServices.Bindings.EOS_KWS_GetPermissionsCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return int32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void QueryAgeGate(Epic.OnlineServices.KWS.QueryAgeGateOptions options, System.Object clientData, Epic.OnlineServices.KWS.OnQueryAgeGateCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.QueryAgeGateOptionsInternal, Epic.OnlineServices.KWS.QueryAgeGateOptions>()
		Epic.OnlineServices.KWS.OnQueryAgeGateCallbackInternal onQueryAgeGateCallbackInternal = new Epic.OnlineServices.KWS.OnQueryAgeGateCallbackInternal()
		ulong local8 = 0

		onQueryAgeGateCallbackInternal..ctor(local8, {'OnQueryAgeGateCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_KWS_QueryAgeGate(InnerHandle, local4, local4, onQueryAgeGateCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryAgeGateCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void QueryPermissions(Epic.OnlineServices.KWS.QueryPermissionsOptions options, System.Object clientData, Epic.OnlineServices.KWS.OnQueryPermissionsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.QueryPermissionsOptionsInternal, Epic.OnlineServices.KWS.QueryPermissionsOptions>()
		Epic.OnlineServices.KWS.OnQueryPermissionsCallbackInternal onQueryPermissionsCallbackInternal = new Epic.OnlineServices.KWS.OnQueryPermissionsCallbackInternal()
		ulong local8 = 0

		onQueryPermissionsCallbackInternal..ctor(local8, {'OnQueryPermissionsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_KWS_QueryPermissions(InnerHandle, local4, local4, onQueryPermissionsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryPermissionsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void RemoveNotifyPermissionsUpdateReceived(System.UInt64 inId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRemoveCallbackByNotificationId(inId) //(UInt64 notificationId)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_KWS_RemoveNotifyPermissionsUpdateReceived(InnerHandle, inId) //(IntPtr handle, UInt64 inId)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void RequestPermissions(Epic.OnlineServices.KWS.RequestPermissionsOptions options, System.Object clientData, Epic.OnlineServices.KWS.OnRequestPermissionsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.RequestPermissionsOptionsInternal, Epic.OnlineServices.KWS.RequestPermissionsOptions>()
		Epic.OnlineServices.KWS.OnRequestPermissionsCallbackInternal onRequestPermissionsCallbackInternal = new Epic.OnlineServices.KWS.OnRequestPermissionsCallbackInternal()
		ulong local8 = 0

		onRequestPermissionsCallbackInternal..ctor(local8, {'OnRequestPermissionsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_KWS_RequestPermissions(InnerHandle, local4, local4, onRequestPermissionsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnRequestPermissionsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	System.Void UpdateParentEmail(Epic.OnlineServices.KWS.UpdateParentEmailOptions options, System.Object clientData, Epic.OnlineServices.KWS.OnUpdateParentEmailCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.KWS.UpdateParentEmailOptionsInternal, Epic.OnlineServices.KWS.UpdateParentEmailOptions>()
		Epic.OnlineServices.KWS.OnUpdateParentEmailCallbackInternal onUpdateParentEmailCallbackInternal = new Epic.OnlineServices.KWS.OnUpdateParentEmailCallbackInternal()
		ulong local8 = 0

		onUpdateParentEmailCallbackInternal..ctor(local8, {'OnUpdateParentEmailCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_KWS_UpdateParentEmail(InnerHandle, local4, local4, onUpdateParentEmailCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUpdateParentEmailCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	static System.Void OnCreateUserCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.KWS.OnCreateUserCallback, Epic.OnlineServices.KWS.CreateUserCallbackInfoInternal, Epic.OnlineServices.KWS.CreateUserCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	static System.Void OnPermissionsUpdateReceivedCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.KWS.OnPermissionsUpdateReceivedCallback, Epic.OnlineServices.KWS.PermissionsUpdateReceivedCallbackInfoInternal, Epic.OnlineServices.KWS.PermissionsUpdateReceivedCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	static System.Void OnQueryAgeGateCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.KWS.OnQueryAgeGateCallback, Epic.OnlineServices.KWS.QueryAgeGateCallbackInfoInternal, Epic.OnlineServices.KWS.QueryAgeGateCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	static System.Void OnQueryPermissionsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.KWS.OnQueryPermissionsCallback, Epic.OnlineServices.KWS.QueryPermissionsCallbackInfoInternal, Epic.OnlineServices.KWS.QueryPermissionsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	static System.Void OnRequestPermissionsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.KWS.OnRequestPermissionsCallback, Epic.OnlineServices.KWS.RequestPermissionsCallbackInfoInternal, Epic.OnlineServices.KWS.RequestPermissionsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.KWS.KWSInterface
	static System.Void OnUpdateParentEmailCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.KWS.OnUpdateParentEmailCallback, Epic.OnlineServices.KWS.UpdateParentEmailCallbackInfoInternal, Epic.OnlineServices.KWS.UpdateParentEmailCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


