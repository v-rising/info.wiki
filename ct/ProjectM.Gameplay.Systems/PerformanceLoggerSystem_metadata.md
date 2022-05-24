Type: ProjectM.PerformanceLoggerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: MB
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1048576

	Field: _FrameTimeArray
		Type: Unity.Collections.NativeArray`1<System.Single>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ClientFpsArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerFpsArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _NetworkLatencyArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _NetworkBytesSentPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _NetworkBytesReceivedPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _NetworkPacketsSentPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _NetworkPacketsReceivedPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _NetworkMessagesSentPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _NetworkMessagesReceivedPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _NetworkMessagesMaxBytesSentPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _NetworkMessagesMaxBytesReceivedPerSecondArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _SoundCpuUsageArray
		Type: Unity.Collections.NativeArray`1<System.Single>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _SoundMemoryUsageArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _ActiveHybridModelCountArray
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _PositionArray
		Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _WorldFrame
		Type: SingletonAccessor`1<ProjectM.WorldFrame>
		Offset in Defining Type: 0x118
		Has Default: False

	Field: _LastLogTime
		Type: System.Double
		Offset in Defining Type: 0x128
		Has Default: False

	Field: _NextSnapshotIndex
		Type: System.Int32
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _FpsCounter
		Type: System.Int32
		Offset in Defining Type: 0x134
		Has Default: False

	Field: _NextFpsTime
		Type: System.Single
		Offset in Defining Type: 0x138
		Has Default: False

	Field: _Fps
		Type: System.Int32
		Offset in Defining Type: 0x13C
		Has Default: False

	Field: _SummaryBufferEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _ClientBootstrapSystem
		Type: ProjectM.ClientBootstrapSystem
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_10
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_11
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02418950
		Ram Offset 0x182419b50
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02418E10
		Ram Offset 0x18241a010
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02418F90
		Ram Offset 0x18241a190
		Virtual Method Slot: 13

	Method: GetArchetypeCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02418560
		Ram Offset 0x182419760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: GetCurrentControlledPosition:
		Accessibility: Private
		Return Type: Unity.Mathematics.float2
		File Offset 0x02418630
		Ram Offset 0x182419830
		Virtual Method Slot: 65535

	Method: GetHourOfDay:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02418700
		Ram Offset 0x182419900
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02418830
		Ram Offset 0x182419a30
		Virtual Method Slot: 4
