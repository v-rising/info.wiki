Type: ProgressionSnapshotInterface


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	Epic.OnlineServices.Result AddProgression(Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptionsInternal, Epic.OnlineServices.ProgressionSnapshot.AddProgressionOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ProgressionSnapshot_AddProgression(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	Epic.OnlineServices.Result BeginSnapshot(Epic.OnlineServices.ProgressionSnapshot.BeginSnapshotOptions options, System.UInt32& outSnapshotId)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProgressionSnapshot.BeginSnapshotOptionsInternal, Epic.OnlineServices.ProgressionSnapshot.BeginSnapshotOptions>()

		System.UInt32 default = Epic.OnlineServices.Helper.GetDefault<System.UInt32>()
		outSnapshotId.m_value = default
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ProgressionSnapshot_BeginSnapshot(InnerHandle, local3, outSnapshotId) //(IntPtr handle, IntPtr options, UInt32& outSnapshotId)
		System.Int32 local10 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local10



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	System.Void DeleteSnapshot(Epic.OnlineServices.ProgressionSnapshot.DeleteSnapshotOptions options, System.Object clientData, Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProgressionSnapshot.DeleteSnapshotOptionsInternal, Epic.OnlineServices.ProgressionSnapshot.DeleteSnapshotOptions>()
		Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallbackInternal onDeleteSnapshotCallbackInternal = new Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallbackInternal()
		ulong local8 = 0

		onDeleteSnapshotCallbackInternal..ctor(local8, {'OnDeleteSnapshotCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_ProgressionSnapshot_DeleteSnapshot(InnerHandle, local4, local4, onDeleteSnapshotCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnDeleteSnapshotCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	Epic.OnlineServices.Result EndSnapshot(Epic.OnlineServices.ProgressionSnapshot.EndSnapshotOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProgressionSnapshot.EndSnapshotOptionsInternal, Epic.OnlineServices.ProgressionSnapshot.EndSnapshotOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_ProgressionSnapshot_EndSnapshot(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	System.Void SubmitSnapshot(Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotOptions options, System.Object clientData, Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallback completionDelegate)
		ulong local4 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotOptionsInternal, Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotOptions>()
		Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallbackInternal onSubmitSnapshotCallbackInternal = new Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallbackInternal()
		ulong local8 = 0

		onSubmitSnapshotCallbackInternal..ctor(local8, {'OnSubmitSnapshotCallbackInternalImplementation' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Epic.OnlineServices.Helper.AddCallback()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_ProgressionSnapshot_SubmitSnapshot(InnerHandle, local4, local4, onSubmitSnapshotCallbackInternal) //(IntPtr handle, IntPtr options, IntPtr clientData, OnSubmitSnapshotCallbackInternal completionDelegate)

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose(local4) //(IntPtr& value)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	static System.Void OnDeleteSnapshotCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.ProgressionSnapshot.OnDeleteSnapshotCallback, Epic.OnlineServices.ProgressionSnapshot.DeleteSnapshotCallbackInfoInternal, Epic.OnlineServices.ProgressionSnapshot.DeleteSnapshotCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.ProgressionSnapshot.ProgressionSnapshotInterface
	static System.Void OnSubmitSnapshotCallbackInternalImplementation(System.IntPtr data)
		ulong local1 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryGetAndRemoveCallback<Epic.OnlineServices.ProgressionSnapshot.OnSubmitSnapshotCallback, Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfoInternal, Epic.OnlineServices.ProgressionSnapshot.SubmitSnapshotCallbackInfo>(data, local1, local1) //(IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)

		if (boolean != False)

		    [instruction error - managed method being called is null]
		endif
        
		return
		throw new System.NullReferenceException()


