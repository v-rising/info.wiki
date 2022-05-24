Type: ProjectM.UI.DebugViewMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.DebugViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _ClientConnectState
		Type: Stunlock.Network.ClientConnectState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerEntitiesEnabled
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _ServerEntitiesDisabled
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x24
		Has Default: False

	Field: _ClientEntitiesEnabled
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _ClientEntitiesDisabled
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ServerNetworkedEntities
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x34
		Has Default: False

	Field: _ClientNetworkedEntities
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: _ServerArchetypeCount
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ClientArchetypeCount
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServerUsers
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: _MaxServerUsers
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x54
		Has Default: False

	Field: _ClientUsers
		Type: System.Int32
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _ServerFps
		Type: System.Int32
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AiEnabledCount
		Type: System.Int32
		Offset in Defining Type: 0x64
		Has Default: False

	Field: _AiHighPriorityCount
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _Fps
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _Latency
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ServerChunksLoaded
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x74
		Has Default: False

	Field: _ServerChunksRequested
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x7C
		Has Default: False

	Field: _ServerChunksTotal
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x84
		Has Default: False

	Field: _ClientChunksLoaded
		Type: System.Int32
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: _ClientChunksRequested
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _ClientChunksTotal
		Type: System.Int32
		Offset in Defining Type: 0x94
		Has Default: False

	Field: _ClientNetStats
		Type: System.String
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _CurrentChunk
		Type: System.String
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ServerNetworkTime
		Type: System.Single
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ReplayData
		Type: ProjectM.UI.DebugViewData/ReplayData
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _Element
		Type: ProjectM.UI.DebugView
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _BinderSystem
		Type: ProjectM.UI.DebugViewBinderSystem
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _LocalCoordinate
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _WorldCoordinate
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _MousePositionWorld
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xEC
		Has Default: False

	Field: _ServerDebugViewData
		Type: ProjectM.ServerDebugViewData
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x158
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA5E50
		Ram Offset 0x182da7050
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA5EB0
		Ram Offset 0x182da70b0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA5F60
		Ram Offset 0x182da7160
		Virtual Method Slot: 13

	Method: UpdateElements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA6C40
		Ram Offset 0x182da7e40
		Virtual Method Slot: 65535

	Method: UpdateFps:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA71D0
		Ram Offset 0x182da83d0
		Virtual Method Slot: 65535

	Method: UpdatePositions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA85D0
		Ram Offset 0x182da97d0
		Virtual Method Slot: 65535

	Method: UpdateEntities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA6E50
		Ram Offset 0x182da8050
		Virtual Method Slot: 65535

	Method: UpdateArchetypes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA6560
		Ram Offset 0x182da7760
		Virtual Method Slot: 65535

	Method: UpdateNetwork:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA7850
		Ram Offset 0x182da8a50
		Virtual Method Slot: 65535

	Method: UpdateChunks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA6810
		Ram Offset 0x182da7a10
		Virtual Method Slot: 65535

	Method: UpdateReplay:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA90B0
		Ram Offset 0x182daa2b0
		Virtual Method Slot: 65535

	Method: UpdateAi:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA63E0
		Ram Offset 0x182da75e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02DA94F0
		Ram Offset 0x182daa6f0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__35_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA61B0
		Ram Offset 0x182da73b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: canvas
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02DA5C50
		Ram Offset 0x182da6e50
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02DA6280
		Ram Offset 0x182da7480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 