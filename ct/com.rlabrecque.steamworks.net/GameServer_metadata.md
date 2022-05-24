Type: Steamworks.GameServer:
	Base Class: 
		System.Object

	Interfaces:

	Method: Init:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F0C8B0
		Ram Offset 0x184f0dab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unIP
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: usGamePort
			Type: System.UInt16
			Default Value: 
		Parameter 2:
			Name: usQueryPort
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: eServerMode
			Type: Steamworks.EServerMode
			Default Value: 
		Parameter 4:
			Name: pchVersionString
			Type: System.String
			Default Value: 
	Method: Shutdown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0CB10
		Ram Offset 0x184f0dd10
		Virtual Method Slot: 65535

	Method: RunCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F0CAC0
		Ram Offset 0x184f0dcc0
		Virtual Method Slot: 65535

	Method: GetHSteamPipe:
		Accessibility: Public
		Return Type: Steamworks.HSteamPipe
		File Offset 0x04F0C830
		Ram Offset 0x184f0da30
		Virtual Method Slot: 65535

	Method: GetHSteamUser:
		Accessibility: Public
		Return Type: Steamworks.HSteamUser
		File Offset 0x04F0C840
		Ram Offset 0x184f0da40
		Virtual Method Slot: 65535
