Type: Stunlock.Network.Steam.Wrapper.NetMessage:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Info
		Type: Stunlock.Network.Steam.Wrapper.SteamMessageInfo
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Data
		Type: Stunlock.Network.Steam.Wrapper.ByteArray
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0446C490
		Ram Offset 0x18446d090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: info
			Type: Stunlock.Network.Steam.Wrapper.SteamMessageInfo
			Default Value: 
		Parameter 1:
			Name: data
			Type: Stunlock.Network.Steam.Wrapper.ByteArray
			Default Value: 