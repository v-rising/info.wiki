Type: LobbyModification


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	System.Void .ctor(System.IntPtr innerHandle)

		base..ctor(innerHandle) //(IntPtr innerHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result AddAttribute(Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_AddAttribute(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result AddMemberAttribute(Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_AddMemberAttribute(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	System.Void Release()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Bindings.EOS_LobbyModification_Release(InnerHandle) //(IntPtr lobbyModificationHandle)
		return



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result RemoveAttribute(Epic.OnlineServices.Lobby.LobbyModificationRemoveAttributeOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationRemoveAttributeOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationRemoveAttributeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_RemoveAttribute(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result RemoveMemberAttribute(Epic.OnlineServices.Lobby.LobbyModificationRemoveMemberAttributeOptions options)

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationRemoveMemberAttributeOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationRemoveMemberAttributeOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_RemoveMemberAttribute(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result SetBucketId(Epic.OnlineServices.Lobby.LobbyModificationSetBucketIdOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationSetBucketIdOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationSetBucketIdOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_SetBucketId(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result SetInvitesAllowed(Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_SetInvitesAllowed(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result SetMaxMembers(Epic.OnlineServices.Lobby.LobbyModificationSetMaxMembersOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationSetMaxMembersOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationSetMaxMembersOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_SetMaxMembers(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Lobby.LobbyModification
	Epic.OnlineServices.Result SetPermissionLevel(Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptions options)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalSet<Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptionsInternal, Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptions>()
		System.IntPtr InnerHandle = this.<InnerHandle>k__BackingField

		Epic.OnlineServices.Result result = Epic.OnlineServices.Bindings.EOS_LobbyModification_SetPermissionLevel(InnerHandle, local2) //(IntPtr handle, IntPtr options)
		System.Int32 local8 = result.value__

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose()
		return local8


