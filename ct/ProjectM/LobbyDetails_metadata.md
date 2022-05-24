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
	Method: CopyAttributeByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.Result
		File Offset 0x0244F750
		Ram Offset 0x182450950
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
		File Offset 0x0244F850
		Ram Offset 0x182450a50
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
		File Offset 0x0244F950
		Ram Offset 0x182450b50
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
		File Offset 0x0244FA50
		Ram Offset 0x182450c50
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
		File Offset 0x0244FB50
		Ram Offset 0x182450d50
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
		File Offset 0x0244FC50
		Ram Offset 0x182450e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetAttributeCountOptions
			Default Value: 
	Method: GetLobbyOwner:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0244FD00
		Ram Offset 0x182450f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetLobbyOwnerOptions
			Default Value: 
	Method: GetMemberAttributeCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0244FDE0
		Ram Offset 0x182450fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetMemberAttributeCountOptions
			Default Value: 
	Method: GetMemberByIndex:
		Accessibility: Public
		Return Type: Epic.OnlineServices.ProductUserId
		File Offset 0x0244FE90
		Ram Offset 0x182451090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetMemberByIndexOptions
			Default Value: 
	Method: GetMemberCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x0244FF70
		Ram Offset 0x182451170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: options
			Type: Epic.OnlineServices.Lobby.LobbyDetailsGetMemberCountOptions
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02450020
		Ram Offset 0x182451220
		Virtual Method Slot: 65535
