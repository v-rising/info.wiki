Type: Steamworks.SteamNetworkingIPAddr:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<Steamworks.SteamNetworkingIPAddr>

	Field: m_ipv6
		Type: System.Byte[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_port
		Type: System.UInt16
		Offset in Defining Type: 0x8
		Has Default: False

	Method: SetIPv4:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F14F80
		Ram Offset 0x184f16180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nIP
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: nPort
			Type: System.UInt16
			Default Value: 
	Method: GetIPv4:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x04F14D70
		Ram Offset 0x184f15f70
		Virtual Method Slot: 65535

	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F14E50
		Ram Offset 0x184f16050
		Virtual Method Slot: 4

		Parameter 0:
			Name: x
			Type: Steamworks.SteamNetworkingIPAddr
			Default Value: 