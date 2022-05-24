Type: Epic.OnlineServices.Lobby.LobbyModification:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: LobbymodificationAddattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationAddmemberattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationMaxAttributeLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: LobbymodificationMaxAttributes
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: LobbymodificationRemoveattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationRemovememberattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationSetbucketidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationSetinvitesallowedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationSetmaxmembersApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbymodificationSetpermissionlevelApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DBD3B0
		Ram Offset 0x181dbe5b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02454590
		Ram Offset 0x182455790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptions
			Default Value: 
	Method: AddMemberAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02454640
		Ram Offset 0x182455840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x024546F0
		Ram Offset 0x1824558f0
		Virtual Method Slot: 65535

	Method: RemoveAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02454700
		Ram Offset 0x182455900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationRemoveAttributeOptions
			Default Value: 
	Method: RemoveMemberAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x024547B0
		Ram Offset 0x1824559b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationRemoveMemberAttributeOptions
			Default Value: 
	Method: SetBucketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02454860
		Ram Offset 0x182455a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetBucketIdOptions
			Default Value: 
	Method: SetInvitesAllowed:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02454910
		Ram Offset 0x182455b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptions
			Default Value: 
	Method: SetMaxMembers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x024549C0
		Ram Offset 0x182455bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetMaxMembersOptions
			Default Value: 
	Method: SetPermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02454A70
		Ram Offset 0x182455c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptions
			Default Value: 