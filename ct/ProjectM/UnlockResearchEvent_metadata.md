Type: ProjectM.Network.UnlockResearchEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Researchstation
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ResearchGUID
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC8800
		Ram Offset 0x181dc9a00
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC8790
		Ram Offset 0x181dc9990
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 