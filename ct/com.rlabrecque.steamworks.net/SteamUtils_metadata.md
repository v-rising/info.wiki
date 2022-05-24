Type: Steamworks.SteamUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetAppID:
		Accessibility: Public
		Return Type: Steamworks.AppId_t
		File Offset 0x04F1DF30
		Ram Offset 0x184f1f130
		Virtual Method Slot: 65535

	Method: SetOverlayNotificationPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F1E080
		Ram Offset 0x184f1f280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: eNotificationPosition
			Type: Steamworks.ENotificationPosition
			Default Value: 
	Method: InitFilterText:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F1DFC0
		Ram Offset 0x184f1f1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unFilterOptions
			Type: System.UInt32
			Default Value: 0
	Method: FilterText:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F1DCB0
		Ram Offset 0x184f1eeb0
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