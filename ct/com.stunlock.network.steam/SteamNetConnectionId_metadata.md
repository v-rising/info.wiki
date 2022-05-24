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
		File Offset 0x00EE3F60
		Ram Offset 0x180ee5160
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05D796E0
		Ram Offset 0x185d7a8e0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01072F40
		Ram Offset 0x181074140
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05D79750
		Ram Offset 0x185d7a950
		Virtual Method Slot: 3

	Method: op_Implicit:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SteamNetConnectionID
		File Offset 0x00D1B5C0
		Ram Offset 0x180d1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Steamworks.HSteamNetConnection
			Default Value: 