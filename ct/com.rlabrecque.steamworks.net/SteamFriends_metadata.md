Type: Steamworks.SteamFriends:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetPersonaName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F190E0
		Ram Offset 0x184f1a2e0
		Virtual Method Slot: 65535

	Method: GetFriendCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04F18D70
		Ram Offset 0x184f19f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iFriendFlags
			Type: Steamworks.EFriendFlags
			Default Value: 
	Method: GetFriendByIndex:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x04F18C60
		Ram Offset 0x184f19e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iFriend
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: iFriendFlags
			Type: Steamworks.EFriendFlags
			Default Value: 
	Method: GetFriendPersonaName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F18E30
		Ram Offset 0x184f1a030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamIDFriend
			Type: Steamworks.CSteamID
			Default Value: 
	Method: SetRichPresence:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F191A0
		Ram Offset 0x184f1a3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pchKey
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: pchValue
			Type: System.String
			Default Value: 
	Method: ClearRichPresence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F18BB0
		Ram Offset 0x184f19db0
		Virtual Method Slot: 65535

	Method: GetFriendRichPresence:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04F18F00
		Ram Offset 0x184f1a100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamIDFriend
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: pchKey
			Type: System.String
			Default Value: 