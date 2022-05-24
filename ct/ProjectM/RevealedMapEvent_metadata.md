Type: ProjectM.RevealedMapEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.RevealedMapEvent/<PackedRevealData>e__FixedBuffer

	Field: WorldZoneId
		Type: ProjectM.Terrain.WorldZoneId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PackedBufferLength
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PackedRevealData
		Type: ProjectM.RevealedMapEvent/<PackedRevealData>e__FixedBuffer
		Offset in Defining Type: 0x14
		Has Default: False

	Method: CreateEvent:
		Accessibility: Public
		Return Type: ProjectM.RevealedMapEvent
		File Offset 0x025C7130
		Ram Offset 0x1825c8330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldZoneId
			Type: ProjectM.Terrain.WorldZoneId
			Default Value: 
		Parameter 1:
			Name: revealedBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.UserMapZonePackedRevealElement>
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C72E0
		Ram Offset 0x1825c84e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025C7240
		Ram Offset 0x1825c8440
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 