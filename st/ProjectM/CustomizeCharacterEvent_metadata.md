Type: ProjectM.Network.CustomizeCharacterEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: BodyTypeIndex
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

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B83D20
		Ram Offset 0x184b84920
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B83C90
		Ram Offset 0x184b84890
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: ContainsValidData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B83840
		Ram Offset 0x184b84440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customizationSettingsEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: CheckFeaturesRequirements:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F48540
		Ram Offset 0x180f49140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: userContent
			Type: ProjectM.Shared.UserContentFlags
			Default Value: 
		Parameter 2:
			Name: features
			Type: Unity.Entities.DynamicBuffer`1<T>
			Default Value: 