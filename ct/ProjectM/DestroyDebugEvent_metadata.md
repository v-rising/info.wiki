Type: ProjectM.Network.DestroyDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.DestroyDebugEvent/DestroyWhat
		ProjectM.Network.DestroyDebugEvent/DestroyWhere

	Field: What
		Type: Unity.Collections.FixedString128
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Where
		Type: ProjectM.Network.DestroyDebugEvent/DestroyWhere
		Offset in Defining Type: 0x80
		Has Default: False

	Field: PrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x84
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Amount
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02428710
		Ram Offset 0x182429910
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02428610
		Ram Offset 0x182429810
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 