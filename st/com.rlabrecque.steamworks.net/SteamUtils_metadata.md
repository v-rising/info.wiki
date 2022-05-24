Type: Steamworks.SteamUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetAppID:
		Accessibility: Public
		Return Type: Steamworks.AppId_t
		File Offset 0x03762FC0
		Ram Offset 0x183763bc0
		Virtual Method Slot: 65535

	Method: SetOverlayNotificationPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03763110
		Ram Offset 0x183763d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eNotificationPosition
			Type: Steamworks.ENotificationPosition
			Default Value: 
	Method: InitFilterText:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03763050
		Ram Offset 0x183763c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unFilterOptions
			Type: System.UInt32
			Default Value: 0
	Method: FilterText:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03762D40
		Ram Offset 0x183763940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eContext
			Type: Steamworks.ETextFilteringContext
			Default Value: 
		Parameter 1:
			Name: sourceSteamID
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 2:
			Name: pchInputMessage
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: pchOutFilteredText
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: nByteSizeOutFilteredText
			Type: System.UInt32
			Default Value: 