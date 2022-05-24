Type: ProjectM.DismantleTileModelEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventWithTarget
		ProjectM.Network.INetworkEventData

	Field: Target
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Method: ProjectM.Network.INetworkEventWithTarget.get_Target:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00D94890
		Ram Offset 0x180d95a90
		Virtual Method Slot: 4

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02434C00
		Ram Offset 0x182435e00
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02434B90
		Ram Offset 0x182435d90
		Virtual Method Slot: 6

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 