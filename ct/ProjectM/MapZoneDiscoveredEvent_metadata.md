Type: ProjectM.Network.MapZoneDiscoveredEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		ProjectM.Network.INetworkEventData

	Field: ZoneId
		Type: ProjectM.Terrain.MapZoneId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ShowDiscoveredAnnouncement
		Type: System.Boolean
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFC010
		Ram Offset 0x182efd210
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFBF90
		Ram Offset 0x182efd190
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 