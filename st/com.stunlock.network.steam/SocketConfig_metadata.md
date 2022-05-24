Type: Stunlock.Network.Steam.Wrapper.SocketConfig:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		Stunlock.Network.Steam.Wrapper.SocketConfig/Type

	Static Field: None
		Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SocketType
		Type: Stunlock.Network.Steam.Wrapper.SocketConfig/Type
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SteamVirtualPort
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: ReadableIP
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: IP
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Port
		Type: System.UInt16
		Offset in Defining Type: 0x14
		Has Default: False

	Method: CreateIPv4:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		File Offset 0x0446EC30
		Ram Offset 0x18446f830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ip
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
	Method: CreateSDRP2P:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		File Offset 0x0446EDC0
		Ram Offset 0x18446f9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamVirtualPort
			Type: System.Int32
			Default Value: 
	Method: CreateSDRFakeIp:
		Accessibility: Public
		Return Type: Stunlock.Network.Steam.Wrapper.SocketConfig
		File Offset 0x0446ED50
		Ram Offset 0x18446f950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fakeIpPort
			Type: System.UInt16
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0446EE30
		Ram Offset 0x18446fa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketType
			Type: Stunlock.Network.Steam.Wrapper.SocketConfig/Type
			Default Value: 
		Parameter 1:
			Name: readableIP
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: ip
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 4:
			Name: steamVirtualPort
			Type: System.Int32
			Default Value: 