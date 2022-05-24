Type: Steamworks.SteamFriends:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetPersonaName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0375E170
		Ram Offset 0x18375ed70
		Virtual Method Slot: 65535

	Method: GetFriendCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0375DE00
		Ram Offset 0x18375ea00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: iFriendFlags
			Type: Steamworks.EFriendFlags
			Default Value: 
	Method: GetFriendByIndex:
		Accessibility: Public
		Return Type: Steamworks.CSteamID
		File Offset 0x0375DCF0
		Ram Offset 0x18375e8f0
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
		File Offset 0x0375DEC0
		Ram Offset 0x18375eac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamIDFriend
			Type: Steamworks.CSteamID
			Default Value: 
	Method: SetRichPresence:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375E230
		Ram Offset 0x18375ee30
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
		File Offset 0x0375DC40
		Ram Offset 0x18375e840
		Virtual Method Slot: 65535

	Method: GetFriendRichPresence:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0375DF90
		Ram Offset 0x18375eb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamIDFriend
			Type: Steamworks.CSteamID
			Default Value: 
		Parameter 1:
			Name: pchKey
			Type: System.String
			Default Value: 