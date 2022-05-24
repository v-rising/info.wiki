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
		File Offset 0x0450C570
		Ram Offset 0x18450d170
		Virtual Method Slot: 65535

	Method: get_IsIPv4:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0450C600
		Ram Offset 0x18450d200
		Virtual Method Slot: 65535

	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0450C280
		Ram Offset 0x18450ce80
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
		File Offset 0x0450C130
		Ram Offset 0x18450cd30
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
		File Offset 0x0450B770
		Ram Offset 0x18450c370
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
		File Offset 0x0450B720
		Ram Offset 0x18450c320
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
		File Offset 0x0450B7C0
		Ram Offset 0x18450c3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: steamID
			Type: System.UInt64
			Default Value: 
	Method: .ctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0450C4C0
		Ram Offset 0x18450d0c0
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
		File Offset 0x0450C490
		Ram Offset 0x18450d090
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
		File Offset 0x0450BF40
		Ram Offset 0x18450cb40
		Virtual Method Slot: 3

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0450C610
		Ram Offset 0x18450d210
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
		File Offset 0x0450C6C0
		Ram Offset 0x18450d2c0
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
		File Offset 0x0450BB00
		Ram Offset 0x18450c700
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01809740
		Ram Offset 0x18180a340
		Virtual Method Slot: 2

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0450BC50
		Ram Offset 0x18450c850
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
		File Offset 0x0450B860
		Ram Offset 0x18450c460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 