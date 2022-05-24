Type: ProjectM.Network.ServerSalvageEventSucceeded:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: TargetEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MaterialType
		Type: ProjectM.Sequencer.ImpactMaterialType
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DefaultImpactSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ImpactMapping
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x14
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x021210E0
		Ram Offset 0x1821222e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02121000
		Ram Offset 0x182122200
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 