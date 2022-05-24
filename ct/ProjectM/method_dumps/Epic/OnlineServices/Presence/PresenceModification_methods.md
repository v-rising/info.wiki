Type: PresenceModification


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	Epic.OnlineServices.Result DeleteData(Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptionsInternal, Epic.OnlineServices.Presence.PresenceModificationDeleteDataOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PresenceModification_DeleteData(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_PresenceModification_Release(InnerHandle) //(IntPtr presenceModificationHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	Epic.OnlineServices.Result SetData(Epic.OnlineServices.Presence.PresenceModificationSetDataOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.PresenceModificationSetDataOptionsInternal, Epic.OnlineServices.Presence.PresenceModificationSetDataOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PresenceModification_SetData(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	Epic.OnlineServices.Result SetJoinInfo(Epic.OnlineServices.Presence.PresenceModificationSetJoinInfoOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.PresenceModificationSetJoinInfoOptionsInternal, Epic.OnlineServices.Presence.PresenceModificationSetJoinInfoOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PresenceModification_SetJoinInfo(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	Epic.OnlineServices.Result SetRawRichText(Epic.OnlineServices.Presence.PresenceModificationSetRawRichTextOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.PresenceModificationSetRawRichTextOptionsInternal, Epic.OnlineServices.Presence.PresenceModificationSetRawRichTextOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PresenceModification_SetRawRichText(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Presence.PresenceModification
	Epic.OnlineServices.Result SetStatus(Epic.OnlineServices.Presence.PresenceModificationSetStatusOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Presence.PresenceModificationSetStatusOptionsInternal, Epic.OnlineServices.Presence.PresenceModificationSetStatusOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_PresenceModification_SetStatus(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8


