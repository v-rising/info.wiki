Type: ProjectM.Network.TeleportDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Nested Types:
		ProjectM.Network.TeleportDebugEvent/TeleportTarget
		ProjectM.Network.TeleportDebugEvent/TeleportLocation

	Field: MousePosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Target
		Type: ProjectM.Network.TeleportDebugEvent/TeleportTarget
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TargetNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Location
		Type: ProjectM.Network.TeleportDebugEvent/TeleportLocation
		Offset in Defining Type: 0x14
		Has Default: False

	Field: LocationNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LocationPosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBC100
		Ram Offset 0x184bbcd00
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BBC030
		Ram Offset 0x184bbcc30
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 