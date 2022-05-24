Type: Epic.OnlineServices.Lobby.LobbyDetails:
	Base Class: 
		Epic.OnlineServices.Handle

	Interfaces:

	Static Field: LobbydetailsCopyattributebyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsCopyattributebykeyApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsCopyinfoApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsCopymemberattributebyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsCopymemberattributebykeyApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsGetattributecountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsGetlobbyownerApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsGetmemberattributecountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsGetmemberbyindexApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsGetmembercountApiLatest
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: LobbydetailsInfoApiLatest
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
	Method: CopyAttributeByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049EF8C0
		Ram Offset 0x1849f04c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outAttribute
			Type: Epic.OnlineServices.Lobby.Attribute
			Default Value: 
	Method: CopyAttributeByKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049EF9C0
		Ram Offset 0x1849f05c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsCopyAttributeByKeyOptions
			Default Value: 
		Parameter 1:
			Name: outAttribute
			Type: Epic.OnlineServices.Lobby.Attribute
			Default Value: 
	Method: CopyInfo:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049EFAC0
		Ram Offset 0x1849f06c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsCopyInfoOptions
			Default Value: 
		Parameter 1:
			Name: outLobbyDetailsInfo
			Type: Epic.OnlineServices.Lobby.LobbyDetailsInfo
			Default Value: 
	Method: CopyMemberAttributeByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049EFBC0
		Ram Offset 0x1849f07c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByIndexOptions
			Default Value: 
		Parameter 1:
			Name: outAttribute
			Type: Epic.OnlineServices.Lobby.Attribute
			Default Value: 
	Method: CopyMemberAttributeByKey:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x049EFCC0
		Ram Offset 0x1849f08c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsCopyMemberAttributeByKeyOptions
			Default Value: 
		Parameter 1:
			Name: outAttribute
			Type: Epic.OnlineServices.Lobby.Attribute
			Default Value: 
	Method: GetAttributeCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x049EFDC0
		Ram Offset 0x1849f09c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetAttributeCountOptions
			Default Value: 
	Method: GetLobbyOwner:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049EFE70
		Ram Offset 0x1849f0a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetLobbyOwnerOptions
			Default Value: 
	Method: GetMemberAttributeCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x049EFF50
		Ram Offset 0x1849f0b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetMemberAttributeCountOptions
			Default Value: 
	Method: GetMemberByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x049F0000
		Ram Offset 0x1849f0c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetMemberByIndexOptions
			Default Value: 
	Method: GetMemberCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x049F00E0
		Ram Offset 0x1849f0ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetMemberCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049F0190
		Ram Offset 0x1849f0d90
		Virtual Method Slot: 65535
