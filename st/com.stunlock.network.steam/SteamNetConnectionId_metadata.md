Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<Stunlock.Network.Steam.Wrapper.SteamNetConnectionID>

	Field: ID
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: System.IEquatable<Stunlock.Network.Steam.Wrapper.SteamNetConnectionID>.Equals:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014E2450
		Ram Offset 0x1814e3050
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04470130
		Ram Offset 0x184470d30
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x008B9610
		Ram Offset 0x1808ba210
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x044701A0
		Ram Offset 0x184470da0
		Virtual Method Slot: 3

	Method: op_Implicit:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
		File Offset 0x0076A580
		Ram Offset 0x18076b180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.HSteamNetConnection
			Default Value: 