Type: SessionModification


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result AddAttribute(Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_AddAttribute(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_SessionModification_Release(InnerHandle) //(IntPtr sessionModificationHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result RemoveAttribute(Epic.OnlineServices.Sessions.SessionModificationRemoveAttributeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationRemoveAttributeOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationRemoveAttributeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_RemoveAttribute(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result SetBucketId(Epic.OnlineServices.Sessions.SessionModificationSetBucketIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationSetBucketIdOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationSetBucketIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_SetBucketId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result SetHostAddress(Epic.OnlineServices.Sessions.SessionModificationSetHostAddressOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationSetHostAddressOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationSetHostAddressOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_SetHostAddress(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result SetInvitesAllowed(Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_SetInvitesAllowed(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result SetJoinInProgressAllowed(Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_SetJoinInProgressAllowed(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result SetMaxPlayers(Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_SetMaxPlayers(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Sessions.SessionModification
	Epic.OnlineServices.Result SetPermissionLevel(Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptionsInternal, Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_SessionModification_SetPermissionLevel(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8


