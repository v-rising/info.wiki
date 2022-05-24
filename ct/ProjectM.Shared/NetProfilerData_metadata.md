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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: ClearAsync:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x01A2C5C0
		Ram Offset 0x181a2d7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: BranchParallelWriter:
		Accessibility: Public
		Return Type: ProjectM.Network.NetProfilerData/ParallelWriter
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 65535

	Method: Serialize:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0386A480
		Ram Offset 0x18386b680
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
		File Offset 0x0386A5C0
		Ram Offset 0x18386b7c0
		Virtual Method Slot: 65535

	Method: EndFrame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A340
		Ram Offset 0x18386b540
		Virtual Method Slot: 65535

	Method: StartUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A680
		Ram Offset 0x18386b880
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
		File Offset 0x0386A6C0
		Ram Offset 0x18386b8c0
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
		File Offset 0x0386A400
		Ram Offset 0x18386b600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitSize
			Type: System.Int32
			Default Value: 
	Method: EndUser:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A440
		Ram Offset 0x18386b640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: StartEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A580
		Ram Offset 0x18386b780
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
		File Offset 0x0386A540
		Ram Offset 0x18386b740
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
		File Offset 0x0386A2C0
		Ram Offset 0x18386b4c0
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
		File Offset 0x0386A300
		Ram Offset 0x18386b500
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
		File Offset 0x0386A500
		Ram Offset 0x18386b700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentType
			Type: ProjectM.Network.NetProfilerData/ComponentTypeId
			Default Value: 
	Method: StartComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A4C0
		Ram Offset 0x18386b6c0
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
		File Offset 0x0386A280
		Ram Offset 0x18386b480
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
		File Offset 0x0386A240
		Ram Offset 0x18386b440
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
		File Offset 0x0386A640
		Ram Offset 0x18386b840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: objectType
			Type: ProjectM.Network.NetProfilerData/NetObjectType
			Default Value: 
	Method: StartObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0386A600
		Ram Offset 0x18386b800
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
		File Offset 0x0386A3C0
		Ram Offset 0x18386b5c0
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
		File Offset 0x0386A380
		Ram Offset 0x18386b580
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