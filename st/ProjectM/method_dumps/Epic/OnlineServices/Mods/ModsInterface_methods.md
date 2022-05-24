Type: ModsInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	Epic.OnlineServices.Result CopyModInfo(Epic.OnlineServices.Mods.CopyModInfoOptions options, Epic.OnlineServices.Mods.ModInfo& outEnumeratedMods)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.CopyModInfoOptionsInternal, Epic.OnlineServices.Mods.CopyModInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_Mods_CopyModInfo()
		System.Int32 local11 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalGet<Epic.OnlineServices.Mods.ModInfoInternal, Epic.OnlineServices.Mods.ModInfo>()

		if (boolean3 != False)

		    Epic.OnlineServices.Bindings.EOS_Mods_ModInfo_Release(local8) //(IntPtr modInfo)
		endif
        
		return local11



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	System.Void EnumerateMods(Epic.OnlineServices.Mods.EnumerateModsOptions options, System.Object clientData, Epic.OnlineServices.Mods.OnEnumerateModsCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.EnumerateModsOptionsInternal, Epic.OnlineServices.Mods.EnumerateModsOptions>()
		Epic.OnlineServices.Mods.OnEnumerateModsCallbackInternal onEnumerateModsCallbackInternal = new Epic.OnlineServices.Mods.OnEnumerateModsCallbackInternal()
		ulong local8 = 0

		onEnumerateModsCallbackInternal..ctor(local8, {'OnEnumerateModsCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Mods_EnumerateMods(InnerHandle, local4, local4, onEnumerateModsCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnEnumerateModsCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	System.Void InstallMod(Epic.OnlineServices.Mods.InstallModOptions options, System.Object clientData, Epic.OnlineServices.Mods.OnInstallModCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.InstallModOptionsInternal, Epic.OnlineServices.Mods.InstallModOptions>()
		Epic.OnlineServices.Mods.OnInstallModCallbackInternal onInstallModCallbackInternal = new Epic.OnlineServices.Mods.OnInstallModCallbackInternal()
		ulong local8 = 0

		onInstallModCallbackInternal..ctor(local8, {'OnInstallModCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Mods_InstallMod(InnerHandle, local4, local4, onInstallModCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnInstallModCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	System.Void UninstallMod(Epic.OnlineServices.Mods.UninstallModOptions options, System.Object clientData, Epic.OnlineServices.Mods.OnUninstallModCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.UninstallModOptionsInternal, Epic.OnlineServices.Mods.UninstallModOptions>()
		Epic.OnlineServices.Mods.OnUninstallModCallbackInternal onUninstallModCallbackInternal = new Epic.OnlineServices.Mods.OnUninstallModCallbackInternal()
		ulong local8 = 0

		onUninstallModCallbackInternal..ctor(local8, {'OnUninstallModCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Mods_UninstallMod(InnerHandle, local4, local4, onUninstallModCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUninstallModCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	System.Void UpdateMod(Epic.OnlineServices.Mods.UpdateModOptions options, System.Object clientData, Epic.OnlineServices.Mods.OnUpdateModCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Mods.UpdateModOptionsInternal, Epic.OnlineServices.Mods.UpdateModOptions>()
		Epic.OnlineServices.Mods.OnUpdateModCallbackInternal onUpdateModCallbackInternal = new Epic.OnlineServices.Mods.OnUpdateModCallbackInternal()
		ulong local8 = 0

		onUpdateModCallbackInternal..ctor(local8, {'OnUpdateModCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_Mods_UpdateMod(InnerHandle, local4, local4, onUpdateModCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnUpdateModCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	static System.Void OnEnumerateModsCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Mods.OnEnumerateModsCallback, Epic.OnlineServices.Mods.EnumerateModsCallbackInfoInternal, Epic.OnlineServices.Mods.EnumerateModsCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	static System.Void OnInstallModCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Mods.OnInstallModCallback, Epic.OnlineServices.Mods.InstallModCallbackInfoInternal, Epic.OnlineServices.Mods.InstallModCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	static System.Void OnUninstallModCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Mods.OnUninstallModCallback, Epic.OnlineServices.Mods.UninstallModCallbackInfoInternal, Epic.OnlineServices.Mods.UninstallModCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Mods.ModsInterface
	static System.Void OnUpdateModCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.Mods.OnUpdateModCallback, Epic.OnlineServices.Mods.UpdateModCallbackInfoInternal, Epic.OnlineServices.Mods.UpdateModCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


