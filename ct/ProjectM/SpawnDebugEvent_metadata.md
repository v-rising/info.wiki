Type: ProjectM.Network.SpawnDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.SpawnDebugEvent/TeamEnum

	Field: PrefabGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Rotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Team
		Type: ProjectM.Network.SpawnDebugEvent/TeamEnum
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Control
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Roam
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E2C190
		Ram Offset 0x181e2d390
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E2C080
		Ram Offset 0x181e2d280
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 