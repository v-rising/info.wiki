Type: ProjectM.Network.CastAbilityServerDebugEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Who
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AimPosition
		Type: System.Nullable`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: AbilityGroup
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFDAA0
		Ram Offset 0x181dfeca0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DFD980
		Ram Offset 0x181dfeb80
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 