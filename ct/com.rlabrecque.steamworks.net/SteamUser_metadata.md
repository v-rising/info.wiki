Type: Steamworks.SteamUser:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetSteamID:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x04F1DAA0
		Ram Offset 0x184f1eca0
		Virtual Method Slot: 65535

	Method: GetAuthSessionTicket:
		Accessibility: Public
		Return Type: Steamworks.HAuthTicket
		File Offset 0x04F1D890
		Ram Offset 0x184f1ea90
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
		File Offset 0x04F1D7D0
		Ram Offset 0x184f1e9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hAuthTicket
			Type: Steamworks.HAuthTicket
			Default Value: 
	Method: RequestEncryptedAppTicket:
		Accessibility: Public
		Return Type: Steamworks.SteamAPICall_t
		File Offset 0x04F1DB90
		Ram Offset 0x184f1ed90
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
		File Offset 0x04F1D9B0
		Ram Offset 0x184f1ebb0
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