Type: ProjectM.Network.RenameUserDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: NewName
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A02E90
		Ram Offset 0x184a03a90
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A02DF0
		Ram Offset 0x184a039f0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 