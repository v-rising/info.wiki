Type: Epic.OnlineServices.Sessions.SessionModification:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: SessionmodificationAddattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationMaxSessionAttributeLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: SessionmodificationMaxSessionAttributes
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: SessionmodificationMaxSessionidoverrideLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 64

	Static Field: SessionmodificationMinSessionidoverrideLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: SessionmodificationRemoveattributeApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationSetbucketidApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationSethostaddressApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationSetinvitesallowedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationSetjoininprogressallowedApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationSetmaxplayersApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: SessionmodificationSetpermissionlevelApiLatest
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
		File Offset 0x048CF3B0
		Ram Offset 0x1848cffb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048CF460
		Ram Offset 0x1848d0060
		Virtual Method Slot: 65535

	Method: RemoveAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF470
		Ram Offset 0x1848d0070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationRemoveAttributeOptions
			Default Value: 
	Method: SetBucketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF520
		Ram Offset 0x1848d0120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetBucketIdOptions
			Default Value: 
	Method: SetHostAddress:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF5D0
		Ram Offset 0x1848d01d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetHostAddressOptions
			Default Value: 
	Method: SetInvitesAllowed:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF680
		Ram Offset 0x1848d0280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptions
			Default Value: 
	Method: SetJoinInProgressAllowed:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF730
		Ram Offset 0x1848d0330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptions
			Default Value: 
	Method: SetMaxPlayers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF7E0
		Ram Offset 0x1848d03e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptions
			Default Value: 
	Method: SetPermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x048CF890
		Ram Offset 0x1848d0490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions
			Default Value: 