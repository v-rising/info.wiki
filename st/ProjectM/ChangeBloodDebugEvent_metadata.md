Type: ProjectM.Network.ChangeBloodDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Amount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Quality
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Source
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AF080
		Ram Offset 0x1849afc80
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049AF030
		Ram Offset 0x1849afc30
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 