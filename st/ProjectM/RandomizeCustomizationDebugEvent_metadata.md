Type: ProjectM.Network.RandomizeCustomizationDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.RandomizeCustomizationDebugEvent/RandomizeOptions

	Field: Options
		Type: ProjectM.Network.RandomizeCustomizationDebugEvent/RandomizeOptions
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x046F3D30
		Ram Offset 0x1846f4930
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049BA1F0
		Ram Offset 0x1849badf0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 