Type: Steamworks.SteamNetworkingIdentity:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<Steamworks.SteamNetworkingIdentity>

	Field: m_eType
		Type: Steamworks.ESteamNetworkingIdentityType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_cbSize
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_reserved
		Type: System.UInt32[]
		Offset in Defining Type: 0x8
		Has Default: False

	Method: SetSteamID:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03762210
		Ram Offset 0x183762e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: Steamworks.CSteamID
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0375A100
		Ram Offset 0x18375ad00
		Virtual Method Slot: 4

		Parameter 0:
			Name: x
			Type: Steamworks.SteamNetworkingIdentity
			Default Value: 