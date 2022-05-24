Type: Lidgren.Network.NetUtility:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: IsMono
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: s_broadcastAddress
		Type: System.Net.IPAddress
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: s_timeInitialized
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: s_dInvFreq
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: s_sha
		Type: System.Security.Cryptography.SHA256
		Offset in Defining Type: 0x20
		Has Default: False

	Method: GetCachedBroadcastAddress:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x05E9C090
		Ram Offset 0x185e9d290
		Virtual Method Slot: 65535

	Method: Resolve:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x05E9C710
		Ram Offset 0x185e9d910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ipOrHost
			Type: System.String
			Default Value: 
	Method: ToHexString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E9CC80
		Ram Offset 0x185e9de80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Int64
			Default Value: 
	Method: ToHexString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E9CE70
		Ram Offset 0x185e9e070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Byte[]
			Default Value: 
	Method: ToHexString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E9CB20
		Ram Offset 0x185e9dd20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: length
			Type: System.Int32
			Default Value: 
	Method: BitsToHoldUInt:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E548B0
		Ram Offset 0x185e55ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: BitsToHoldUInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E9BA70
		Ram Offset 0x185e9cc70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: BytesToHoldBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E9BA90
		Ram Offset 0x185e9cc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numBits
			Type: System.Int32
			Default Value: 
	Method: RelativeSequenceNumber:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x05E9C6E0
		Ram Offset 0x185e9d8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: nr
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: expected
			Type: System.Int32
			Default Value: 
	Method: GetWindowSize:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E9C600
		Ram Offset 0x185e9d800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
	Method: SortMembersList:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x05E9C970
		Ram Offset 0x185e9db70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Reflection.MemberInfo[]
			Default Value: 
	Method: GetDeliveryMethod:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetDeliveryMethod
		File Offset 0x05E9C170
		Ram Offset 0x185e9d370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mtp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
	Method: ComputeSHAHash:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x05E9BAA0
		Ram Offset 0x185e9cca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytes
			Type: System.Byte[]
			Default Value: 
	Method: MapToIPv6:
		Accessibility: Assembly
		Return Type: System.Net.IPEndPoint
		File Offset 0x05E9C630
		Ram Offset 0x185e9d830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: GetPlatformSeed:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x05E9C590
		Ram Offset 0x185e9d790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seedInc
			Type: System.Int32
			Default Value: 
	Method: GetNetworkInterface:
		Accessibility: Private
		Return Type: System.Net.NetworkInformation.NetworkInterface
		File Offset 0x05E9C220
		Ram Offset 0x185e9d420
		Virtual Method Slot: 65535

	Method: GetMacAddressBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x05E9C1A0
		Ram Offset 0x185e9d3a0
		Virtual Method Slot: 65535

	Method: GetBroadcastAddress:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x05E9BC80
		Ram Offset 0x185e9ce80
		Virtual Method Slot: 65535

	Method: Sleep:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E9C960
		Ram Offset 0x185e9db60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: milliseconds
			Type: System.Int32
			Default Value: 
	Method: CreateAddressFromBytes:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x05E9BC20
		Ram Offset 0x185e9ce20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytes
			Type: System.Byte[]
			Default Value: 
	Method: ComputeSHAHash:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x05E9BB80
		Ram Offset 0x185e9cd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytes
			Type: System.Byte[]
			Default Value: 
		Parameter 1:
			Name: offset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: count
			Type: System.Int32
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E9CFE0
		Ram Offset 0x185e9e1e0
		Virtual Method Slot: 65535
