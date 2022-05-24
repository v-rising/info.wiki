Type: Steamworks.GameServer:
	Base Class: 
		System.Object

	Interfaces:

	Method: Init:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03751940
		Ram Offset 0x183752540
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
		File Offset 0x03751BA0
		Ram Offset 0x1837527a0
		Virtual Method Slot: 65535

	Method: RunCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03751B50
		Ram Offset 0x183752750
		Virtual Method Slot: 65535

	Method: GetHSteamPipe:
		Accessibility: Public
		Return Type: Steamworks.HSteamPipe
		File Offset 0x037518C0
		Ram Offset 0x1837524c0
		Virtual Method Slot: 65535

	Method: GetHSteamUser:
		Accessibility: Public
		Return Type: Steamworks.HSteamUser
		File Offset 0x037518D0
		Ram Offset 0x1837524d0
		Virtual Method Slot: 65535
