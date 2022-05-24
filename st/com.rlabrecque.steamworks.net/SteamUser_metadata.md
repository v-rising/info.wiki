Type: Steamworks.SteamUser:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetSteamID:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x03762B30
		Ram Offset 0x183763730
		Virtual Method Slot: 65535

	Method: GetAuthSessionTicket:
		Accessibility: Public
		Return Type: Steamworks.HAuthTicket
		File Offset 0x03762920
		Ram Offset 0x183763520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: cbMaxTicket
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pcbTicket
			Type: System.UInt32
			Default Value: 
	Method: CancelAuthTicket:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03762860
		Ram Offset 0x183763460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hAuthTicket
			Type: Steamworks.HAuthTicket
			Default Value: 
	Method: RequestEncryptedAppTicket:
		Accessibility: Public
		Return Type: Steamworks.SteamAPICall_t
		File Offset 0x03762C20
		Ram Offset 0x183763820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pDataToInclude
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: cbDataToInclude
			Type: System.Int32
			Default Value: 
	Method: GetEncryptedAppTicket:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03762A40
		Ram Offset 0x183763640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pTicket
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: cbMaxTicket
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pcbTicket
			Type: System.UInt32
			Default Value: 