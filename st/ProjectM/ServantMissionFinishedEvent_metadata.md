Type: ProjectM.Network.ServantMissionFinishedEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Field: CoffinEntity
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MissionId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Success
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048023D0
		Ram Offset 0x184802fd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04802350
		Ram Offset 0x184802f50
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 