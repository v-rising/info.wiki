Type: Stunlock.Network.ConnectAddress:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: Protocol_SteamIPv4
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: SteamIPv4://

	Static Field: Protocol_SteamP2P
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: SteamP2P://

	Static Field: Protocol_Lidgren
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Lidgren://

	Static Field: ProtocolFormat_SteamIPv4
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: SteamIPv4://{0}:{1}

	Static Field: ProtocolFormat_SteamP2P
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: SteamP2P://{0}

	Static Field: ProtocolFormat_Lidgren
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Lidgren://{0}:{1}

	Field: Protocol
		Type: Stunlock.Network.TransportLayerProtocol
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Address
		Type: Unity.Collections.FixedString32
		Offset in Defining Type: 0x2
		Has Default: False

	Field: Port
		Type: System.UInt16
		Offset in Defining Type: 0x22
		Has Default: False

	Field: TargetSteamId
		Type: System.UInt64
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_Invalid:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectAddress
		File Offset 0x05E4FEB0
		Ram Offset 0x185e510b0
		Virtual Method Slot: 65535

	Method: get_IsIPv4:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E4FF40
		Ram Offset 0x185e51140
		Virtual Method Slot: 65535

	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E4FBC0
		Ram Offset 0x185e50dc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectURL
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: connectData
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: TryParseIPv4:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x05E4FA70
		Ram Offset 0x185e50c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectURL
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: protocolHeader
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: protocol
			Type: Stunlock.Network.TransportLayerProtocol
			Default Value: 
		Parameter 3:
			Name: connectData
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: CreateSteamIPv4:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectAddress
		File Offset 0x05E4F0B0
		Ram Offset 0x185e502b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: address
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
	Method: CreateLidgrenIPv4:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectAddress
		File Offset 0x05E4F060
		Ram Offset 0x185e50260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: address
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: port
			Type: System.UInt16
			Default Value: 
	Method: CreateSteamP2P:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectAddress
		File Offset 0x05E4F100
		Ram Offset 0x185e50300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: System.UInt64
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E4FE00
		Ram Offset 0x185e51000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Network.TransportLayerProtocol
			Default Value: 
		Parameter 1:
			Name: address
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: targetSteamId
			Type: System.UInt64
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E4FDD0
		Ram Offset 0x185e50fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Network.TransportLayerProtocol
			Default Value: 
		Parameter 1:
			Name: address
			Type: Unity.Collections.FixedString32
			Default Value: 
		Parameter 2:
			Name: port
			Type: System.UInt16
			Default Value: 
		Parameter 3:
			Name: targetSteamId
			Type: System.UInt64
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E4F880
		Ram Offset 0x185e50a80
		Virtual Method Slot: 3

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E4FF50
		Ram Offset 0x185e51150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 1:
			Name: b
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: op_Inequality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E50000
		Ram Offset 0x185e51200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
		Parameter 1:
			Name: b
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E4F440
		Ram Offset 0x185e50640
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x032D85D0
		Ram Offset 0x1832d97d0
		Virtual Method Slot: 2

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E4F590
		Ram Offset 0x185e50790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: address
			Type: Stunlock.Network.ConnectAddress
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: Stunlock.Network.ConnectAddress
		File Offset 0x05E4F1A0
		Ram Offset 0x185e503a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 