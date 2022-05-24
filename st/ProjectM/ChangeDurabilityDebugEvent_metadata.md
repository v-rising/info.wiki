Type: ProjectM.Network.ChangeDurabilityDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: EquipmentType
		Type: ProjectM.EquipmentType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Amount
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AF320
		Ram Offset 0x1849aff20
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AF2E0
		Ram Offset 0x1849afee0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 