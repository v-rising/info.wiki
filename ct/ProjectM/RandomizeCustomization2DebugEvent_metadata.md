Type: ProjectM.Network.RandomizeCustomization2DebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.RandomizeCustomization2DebugEvent/RndOpt

	Field: Options
		Type: ProjectM.Network.RandomizeCustomization2DebugEvent/RndOpt
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FDA50
		Ram Offset 0x1828fec50
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FDA20
		Ram Offset 0x1828fec20
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 