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
		File Offset 0x02128630
		Ram Offset 0x182129830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021286E0
		Ram Offset 0x1821298e0
		Virtual Method Slot: 65535

	Method: RemoveAttribute:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x021286F0
		Ram Offset 0x1821298f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationRemoveAttributeOptions
			Default Value: 
	Method: SetBucketId:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x021287A0
		Ram Offset 0x1821299a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetBucketIdOptions
			Default Value: 
	Method: SetHostAddress:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02128850
		Ram Offset 0x182129a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetHostAddressOptions
			Default Value: 
	Method: SetInvitesAllowed:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02128900
		Ram Offset 0x182129b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetInvitesAllowedOptions
			Default Value: 
	Method: SetJoinInProgressAllowed:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x021289B0
		Ram Offset 0x182129bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetJoinInProgressAllowedOptions
			Default Value: 
	Method: SetMaxPlayers:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02128A60
		Ram Offset 0x182129c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetMaxPlayersOptions
			Default Value: 
	Method: SetPermissionLevel:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x02128B10
		Ram Offset 0x182129d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Sessions.SessionModificationSetPermissionLevelOptions
			Default Value: 