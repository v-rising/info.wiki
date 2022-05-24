Type: ProjectM.Network.PlayerTeleportDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.PlayerTeleportDebugEvent/TeleportTarget

	Field: Target
		Type: ProjectM.Network.PlayerTeleportDebugEvent/TeleportTarget
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Position
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04816F30
		Ram Offset 0x184817b30
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04816ED0
		Ram Offset 0x184817ad0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 