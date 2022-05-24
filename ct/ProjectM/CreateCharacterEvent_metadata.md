Type: ProjectM.Network.CreateCharacterEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: GenderIndex
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SkintoneIndex
		Type: System.Byte
		Offset in Defining Type: 0x1
		Has Default: False

	Field: FaceIndex
		Type: System.Byte
		Offset in Defining Type: 0x2
		Has Default: False

	Field: EyeColorIndex
		Type: System.Byte
		Offset in Defining Type: 0x3
		Has Default: False

	Field: HairStyleIndex
		Type: System.Byte
		Offset in Defining Type: 0x4
		Has Default: False

	Field: HairColorIndex
		Type: System.Byte
		Offset in Defining Type: 0x5
		Has Default: False

	Field: FeaturesIndex
		Type: System.Byte
		Offset in Defining Type: 0x6
		Has Default: False

	Field: AccessoriesIndex
		Type: System.Byte
		Offset in Defining Type: 0x7
		Has Default: False

	Field: Name
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SpawnLocationIcon
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02488140
		Ram Offset 0x182489340
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02488040
		Ram Offset 0x182489240
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 