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
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x047815B0
		Ram Offset 0x1847821b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: innerHandle
			Type: System.IntPtr
			Default Value: 
	Method: AddAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F4700
		Ram Offset 0x1849f5300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationAddAttributeOptions
			Default Value: 
	Method: AddMemberAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F47B0
		Ram Offset 0x1849f53b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationAddMemberAttributeOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F4860
		Ram Offset 0x1849f5460
		Virtual Method Slot: 65535

	Method: RemoveAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F4870
		Ram Offset 0x1849f5470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationRemoveAttributeOptions
			Default Value: 
	Method: RemoveMemberAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F4920
		Ram Offset 0x1849f5520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationRemoveMemberAttributeOptions
			Default Value: 
	Method: SetBucketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F49D0
		Ram Offset 0x1849f55d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetBucketIdOptions
			Default Value: 
	Method: SetInvitesAllowed:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F4A80
		Ram Offset 0x1849f5680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetInvitesAllowedOptions
			Default Value: 
	Method: SetMaxMembers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F4B30
		Ram Offset 0x1849f5730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetMaxMembersOptions
			Default Value: 
	Method: SetPermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049F4BE0
		Ram Offset 0x1849f57e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyModificationSetPermissionLevelOptions
			Default Value: 