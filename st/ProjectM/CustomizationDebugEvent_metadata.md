Type: ProjectM.Network.CustomizationDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Category
		Type: ProjectM.CustomizationCategoryEnum
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Index
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B837F0
		Ram Offset 0x184b843f0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B837B0
		Ram Offset 0x184b843b0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 