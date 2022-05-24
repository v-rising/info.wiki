Type: ProjectM.Network.EnterShapeshiftEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Shapeshift
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ExitOnSameForm
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D75D0
		Ram Offset 0x1848d81d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048D7590
		Ram Offset 0x1848d8190
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 