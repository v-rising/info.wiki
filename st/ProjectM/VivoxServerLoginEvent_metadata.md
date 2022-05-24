Type: ProjectM.Network.VivoxServerLoginEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Field: Token
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Issuer
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x200
		Has Default: False

	Field: Domain
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x280
		Has Default: False

	Field: APIEndpoint
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x300
		Has Default: False

	Field: Username
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x380
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6B1F0
		Ram Offset 0x184a6bdf0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A6AF60
		Ram Offset 0x184a6bb60
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 