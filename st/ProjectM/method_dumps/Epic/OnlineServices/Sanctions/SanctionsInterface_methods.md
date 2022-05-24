Type: SanctionsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.SanctionsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.SanctionsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.SanctionsInterface
	Epic.OnlineServices.Result CopyPlayerSanctionByIndex(Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptions options, Epic.OnlineServices.Sanctions.PlayerSanction& outSanction)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptionsInternal, Epic.OnlineServices.Sanctions.CopyPlayerSanctionByIndexOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Sanctions_CopyPlayerSanctionByIndex()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Sanctions.PlayerSanctionInternal, Epic.OnlineServices.Sanctions.PlayerSanction>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Sanctions_PlayerSanction_Release(local8) //(IntPtr sanction)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.SanctionsInterface
	System.UInt32 GetPlayerSanctionCount(Epic.OnlineServices.Sanctions.GetPlayerSanctionCountOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sanctions.GetPlayerSanctionCountOptionsInternal, Epic.OnlineServices.Sanctions.GetPlayerSanctionCountOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		System.UInt32 uInt32 = Epic.OnlineServices.Bindings.EOS_Sanctions_GetPlayerSanctionCount(InnerHandle, local2) //(IntPtr handle, IntPtr options)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return uInt32



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.SanctionsInterface
	System.Void QueryActivePlayerSanctions(Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsOptions options, System.Object clientData, Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsOptionsInternal, Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsOptions>()
		Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallbackInternal onQueryActivePlayerSanctionsCallbackInternal = new Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallbackInternal()
		ulong local8 = 0

		onQueryActivePlayerSanctionsCallbackInternal..ctor(local8, {'OnQueryActivePlayerSanctionsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate[] delegateArray = System.Array.Empty<System.Delegate>()

		Epic.OnlineServices.Helper.AddCallback(local4, clientData, completionDelegate, onQueryActivePlayerSanctionsCallbackInternal, delegateArray) //(IntPtr& clientDataAddress, Object clientData, Delegate publicDelegate, Delegate privateDelegate, Delegate[] structDelegates)
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Sanctions_QueryActivePlayerSanctions(InnerHandle, local4, local4, onQueryActivePlayerSanctionsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnQueryActivePlayerSanctionsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sanctions.SanctionsInterface
	static System.Void OnQueryActivePlayerSanctionsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Sanctions.OnQueryActivePlayerSanctionsCallback, Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfoInternal, Epic.OnlineServices.Sanctions.QueryActivePlayerSanctionsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


