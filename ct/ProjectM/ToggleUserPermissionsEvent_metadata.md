Type: ProjectM.Network.ToggleUserPermissionsEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Permission
		Type: ProjectM.AllyPermissionFlag
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x4
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C37B40
		Ram Offset 0x182c38d40
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C37AD0
		Ram Offset 0x182c38cd0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 