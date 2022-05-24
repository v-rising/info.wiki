Type: ProjectM.DisableWhenNoPlayersInRangeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.DisableWhenNoPlayersInRangeSystem/Input
		ProjectM.DisableWhenNoPlayersInRangeSystem/DisableEntitiesJob
		ProjectM.DisableWhenNoPlayersInRangeSystem/EnableEntitiesJob
		ProjectM.DisableWhenNoPlayersInRangeSystem/<>c__DisplayClass15_0
		ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_DebugLogDisabledEntitiesJob
		ProjectM.DisableWhenNoPlayersInRangeSystem/ProjectM.<>c__DisplayClass_CreateEnableEventsJob

	Field: _EventPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastFrameEventQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _StartSimulationGroupBarrier
		Type: ProjectM.StartSimulationGroupBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UserActivityGridSystem
		Type: ProjectM.Network.UserActivityGridSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _EnableEntities
		Type: Unity.Collections.NativeQueue`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _EnableEntitiesChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _DisableEntitiesChunkRange
		Type: ProjectM.ChunkRange
		Offset in Defining Type: 0x64
		Has Default: False

	Field: _EnableEntityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _DisableEntityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SpreadOutEnableJob
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>DebugLogDisabledEntitiesJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>DebugLogDisabledEntitiesJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049CFFC0
		Ram Offset 0x1849d0bc0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049D06F0
		Ram Offset 0x1849d12f0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049D0730
		Ram Offset 0x1849d1330
		Virtual Method Slot: 13

	Method: Disable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CF8A0
		Ram Offset 0x1849d04a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: input
			Type: ProjectM.DisableWhenNoPlayersInRangeSystem/Input
			Default Value: 
	Method: DisableEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CF750
		Ram Offset 0x1849d0350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.DisableWhenNoPlayersInRangeSystem/Input
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Enable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CFC60
		Ram Offset 0x1849d0860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: input
			Type: ProjectM.DisableWhenNoPlayersInRangeSystem/Input
			Default Value: 
	Method: EnableEntity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049CFB20
		Ram Offset 0x1849d0720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: input
			Type: ProjectM.DisableWhenNoPlayersInRangeSystem/Input
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049CFEE0
		Ram Offset 0x1849d0ae0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDebugLogDisabledEntitiesJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x049D12F0
		Ram Offset 0x1849d1ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 