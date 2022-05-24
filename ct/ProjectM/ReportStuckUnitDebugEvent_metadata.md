Type: ProjectM.Network.ReportStuckUnitDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Position
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Message
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C22E0
		Ram Offset 0x1825c34e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C2230
		Ram Offset 0x1825c3430
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 