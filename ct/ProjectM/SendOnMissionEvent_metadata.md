Type: ProjectM.Network.SendOnMissionEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: Throne
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Servant1
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Servant2
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Servant3
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MissionDataID
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MapZoneId
		Type: ProjectM.Terrain.MapZoneId
		Offset in Defining Type: 0x24
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D600
		Ram Offset 0x182e5e800
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02E5D520
		Ram Offset 0x182e5e720
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 