Type: ProjectM.Network.PrioritizeSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Network.PrioritizeSystem/PriorityData
		ProjectM.Network.PrioritizeSystem/AttachParentPrioritization
		ProjectM.Network.PrioritizeSystem/AddAlwaysSyncToUsersJob
		ProjectM.Network.PrioritizeSystem/AddCloseToUserJob
		ProjectM.Network.PrioritizeSystem/AddAttachedJob
		ProjectM.Network.PrioritizeSystem/AddEntitiesToUsersJob
		ProjectM.Network.PrioritizeSystem/<>c__DisplayClass13_0
		ProjectM.Network.PrioritizeSystem/<>c
		ProjectM.Network.PrioritizeSystem/<>c__DisplayClass14_0
		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_ClearUserBufferJob
		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_BuildAndSortPriorityList
		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_SortEntitiesToSerialize
		ProjectM.Network.PrioritizeSystem/ProjectM.Network.<>c__DisplayClass_GetDebugInfo

	Field: _UserActivityGridSystem
		Type: ProjectM.Network.UserActivityGridSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AlwaysNetworkEntityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CloseToUserQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _AttachedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _Dependency
		Type: Unity.Jobs.JobHandle
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AttachParentPrioritization
		Type: Unity.Collections.NativeArray`1<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ClearUserBufferJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>SortEntitiesToSerialize_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>GetDebugInfo_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>GetDebugInfo_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0481F170
		Ram Offset 0x18481fd70
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0481F650
		Ram Offset 0x184820250
		Virtual Method Slot: 9

	Method: GetAttachParentPrioritizationAsync:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<ProjectM.Network.PrioritizeSystem/AttachParentPrioritization>
		File Offset 0x0481DC50
		Ram Offset 0x18481e850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0481DB60
		Ram Offset 0x18481e760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0481F690
		Ram Offset 0x184820290
		Virtual Method Slot: 13

	Method: LogDebugging:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0481DEE0
		Ram Offset 0x18481eae0
		Virtual Method Slot: 65535

	Method: Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0481DBA0
		Ram Offset 0x18481e7a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: list
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Network.OnlySyncToUserBuffer>
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetPriority:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0481DDC0
		Ram Offset 0x18481e9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userActivityGrid
			Type: ProjectM.Network.UserActivityGrid
			Default Value: 
		Parameter 1:
			Name: userIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: rootEntityNetworkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 3:
			Name: basePriority
			Type: System.Single
			Default Value: 
	Method: GetPriorityWithPosition:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0481DC70
		Ram Offset 0x18481e870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userActivityGrid
			Type: ProjectM.Network.UserActivityGrid
			Default Value: 
		Parameter 1:
			Name: userIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: rootEntityNetworkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
		Parameter 3:
			Name: basePriority
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: LogNetworkIdError:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0481E9C0
		Ram Offset 0x18481f5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chunk
			Type: Unity.Entities.ArchetypeChunk
			Default Value: 
		Parameter 1:
			Name: entityIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: entityType
			Type: Unity.Entities.EntityTypeHandle
			Default Value: 
		Parameter 3:
			Name: prefabGuidType
			Type: Unity.Entities.ComponentTypeHandle`1<ProjectM.PrefabGUID>
			Default Value: 
		Parameter 4:
			Name: networkId
			Type: ProjectM.Network.NetworkId
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0481ED60
		Ram Offset 0x18481f960
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForClearUserBufferJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04820700
		Ram Offset 0x184821300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSortEntitiesToSerialize_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04820AD0
		Ram Offset 0x1848216d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForGetDebugInfo_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x048208D0
		Ram Offset 0x1848214d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 