Type: ProjectM.DiscoveredMapZonesEvent:
	Base Class: 
		System.ValueType

	Interfaces:
		ProjectM.Network.INetworkEventData
		Unity.Entities.IComponentData

	Nested Types:
		ProjectM.DiscoveredMapZonesEvent/<MapZoneData>e__FixedBuffer

	Static Field: MAX_ZONES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Field: MapZoneDataLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MAX_DATA_LENGTH_BYTES
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 608

	Field: MapZoneData
		Type: ProjectM.DiscoveredMapZonesEvent/<MapZoneData>e__FixedBuffer
		Offset in Defining Type: 0x4
		Has Default: False

	Method: CreateEvent:
		Accessibility: Public
		Return Type: ProjectM.DiscoveredMapZonesEvent
		File Offset 0x049D37D0
		Ram Offset 0x1849d43d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: discoveredMapZoneElements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>
			Default Value: 
	Method: ReadEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D3D50
		Ram Offset 0x1849d4950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: discoveredMapZonesEvent
			Type: ProjectM.DiscoveredMapZonesEvent
			Default Value: 
		Parameter 1:
			Name: discoveredMapZoneElements
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.DiscoveredMapZoneElement>
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D3F40
		Ram Offset 0x1849d4b40
		Virtual Method Slot: 4

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D3CE0
		Ram Offset 0x1849d48e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 