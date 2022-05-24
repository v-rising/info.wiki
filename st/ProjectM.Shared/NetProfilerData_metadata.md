Type: ProjectM.Network.NetProfilerData:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.Network.NetProfilerData/ParallelWriter
		ProjectM.Network.NetProfilerData/ParallelJobWriter
		ProjectM.Network.NetProfilerData/NetObjectType
		ProjectM.Network.NetProfilerData/ComponentTypeId

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: ClearAsync:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x00666370
		Ram Offset 0x180666f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: BranchParallelWriter:
		Accessibility: Public
		Return Type: ProjectM.Network.NetProfilerData/ParallelWriter
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

	Method: Serialize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01D2F3C0
		Ram Offset 0x181d2ffc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: frameIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: StartFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F500
		Ram Offset 0x181d30100
		Virtual Method Slot: 65535

	Method: EndFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F280
		Ram Offset 0x181d2fe80
		Virtual Method Slot: 65535

	Method: StartUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F5C0
		Ram Offset 0x181d301c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: userGeneration
			Type: System.Int32
			Default Value: 
	Method: StartUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F600
		Ram Offset 0x181d30200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: userGeneration
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: netBufferAtStart
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: EndUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F340
		Ram Offset 0x181d2ff40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitSize
			Type: System.Int32
			Default Value: 
	Method: EndUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F380
		Ram Offset 0x181d2ff80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: StartEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F4C0
		Ram Offset 0x181d300c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 2:
			Name: prefabHash
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: panicPriority
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: syncRate
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: maxSyncRate
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: isPanic
			Type: System.Boolean
			Default Value: 
	Method: StartEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F480
		Ram Offset 0x181d30080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 1:
			Name: snapshotType
			Type: ProjectM.Network.NetworkSnapshotType
			Default Value: 
		Parameter 2:
			Name: prefabHash
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: priority
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: panicPriority
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: syncRate
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: maxSyncRate
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: isPanic
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: netBufferAtStart
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: EndEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F200
		Ram Offset 0x181d2fe00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitSize
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: usesSynchronizeBit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: wasSerialized
			Type: System.Boolean
			Default Value: 
	Method: EndEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F240
		Ram Offset 0x181d2fe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferAtEnd
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: usesSynchronizeBit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: wasSerialized
			Type: System.Boolean
			Default Value: 
	Method: StartComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F440
		Ram Offset 0x181d30040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentType
			Type: ProjectM.Network.NetProfilerData/ComponentTypeId
			Default Value: 
	Method: StartComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F400
		Ram Offset 0x181d30000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentType
			Type: ProjectM.Network.NetProfilerData/ComponentTypeId
			Default Value: 
		Parameter 1:
			Name: netBufferAtStart
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: EndComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F1C0
		Ram Offset 0x181d2fdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitSize
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: usesSynchronizeBit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: wasSerialized
			Type: System.Boolean
			Default Value: 
	Method: EndComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F180
		Ram Offset 0x181d2fd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferAtEnd
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: usesSynchronizeBit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: wasSerialized
			Type: System.Boolean
			Default Value: 
	Method: StartObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F580
		Ram Offset 0x181d30180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: objectType
			Type: ProjectM.Network.NetProfilerData/NetObjectType
			Default Value: 
	Method: StartObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F540
		Ram Offset 0x181d30140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: objectType
			Type: ProjectM.Network.NetProfilerData/NetObjectType
			Default Value: 
		Parameter 1:
			Name: netBufferAtStart
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: EndObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F300
		Ram Offset 0x181d2ff00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitSize
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: usesSynchronizeBit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: wasSerialized
			Type: System.Boolean
			Default Value: 
	Method: EndObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D2F2C0
		Ram Offset 0x181d2fec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferAtEnd
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: usesSynchronizeBit
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: wasSerialized
			Type: System.Boolean
			Default Value: 