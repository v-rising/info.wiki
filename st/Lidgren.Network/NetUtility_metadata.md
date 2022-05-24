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
		File Offset 0x04581900
		Ram Offset 0x184582500
		Virtual Method Slot: 65535

	Method: Resolve:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x04581F80
		Ram Offset 0x184582b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: ipOrHost
			Type: System.String
			Default Value: 
	Method: ToHexString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x045824F0
		Ram Offset 0x1845830f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Int64
			Default Value: 
	Method: ToHexString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x045826E0
		Ram Offset 0x1845832e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: System.Byte[]
			Default Value: 
	Method: ToHexString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04582390
		Ram Offset 0x184582f90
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
		File Offset 0x04510F70
		Ram Offset 0x184511b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: BitsToHoldUInt64:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x045812E0
		Ram Offset 0x184581ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: BytesToHoldBits:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04581300
		Ram Offset 0x184581f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: numBits
			Type: System.Int32
			Default Value: 
	Method: RelativeSequenceNumber:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x04581F50
		Ram Offset 0x184582b50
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
		File Offset 0x04581E70
		Ram Offset 0x184582a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: method
			Type: Lidgren.Network.NetDeliveryMethod
			Default Value: 
	Method: SortMembersList:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x045821E0
		Ram Offset 0x184582de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: System.Reflection.MemberInfo[]
			Default Value: 
	Method: GetDeliveryMethod:
		Accessibility: Assembly
		Return Type: Lidgren.Network.NetDeliveryMethod
		File Offset 0x045819E0
		Ram Offset 0x1845825e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mtp
			Type: Lidgren.Network.NetMessageType
			Default Value: 
	Method: ComputeSHAHash:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x04581310
		Ram Offset 0x184581f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytes
			Type: System.Byte[]
			Default Value: 
	Method: MapToIPv6:
		Accessibility: Assembly
		Return Type: System.Net.IPEndPoint
		File Offset 0x04581EA0
		Ram Offset 0x184582aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: endPoint
			Type: System.Net.IPEndPoint
			Default Value: 
	Method: GetPlatformSeed:
		Accessibility: Public
		Return Type: System.UInt64
		File Offset 0x04581E00
		Ram Offset 0x184582a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: seedInc
			Type: System.Int32
			Default Value: 
	Method: GetNetworkInterface:
		Accessibility: Private
		Return Type: System.Net.NetworkInformation.NetworkInterface
		File Offset 0x04581A90
		Ram Offset 0x184582690
		Virtual Method Slot: 65535

	Method: GetMacAddressBytes:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x04581A10
		Ram Offset 0x184582610
		Virtual Method Slot: 65535

	Method: GetBroadcastAddress:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x045814F0
		Ram Offset 0x1845820f0
		Virtual Method Slot: 65535

	Method: Sleep:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045821D0
		Ram Offset 0x184582dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: milliseconds
			Type: System.Int32
			Default Value: 
	Method: CreateAddressFromBytes:
		Accessibility: Public
		Return Type: System.Net.IPAddress
		File Offset 0x04581490
		Ram Offset 0x184582090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytes
			Type: System.Byte[]
			Default Value: 
	Method: ComputeSHAHash:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x045813F0
		Ram Offset 0x184581ff0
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
		File Offset 0x04582850
		Ram Offset 0x184583450
		Virtual Method Slot: 65535
