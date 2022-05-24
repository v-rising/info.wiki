Type: ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/<>c__DisplayClass2_0
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed
		ProjectM.CastleBuilding.CastleBuildingAttachmentCleanup/ProjectM.CastleBuilding.<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed

	Field: _SpawnBarrier
		Type: ProjectM.SpawnBarrier
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>CleanupCastleBuildingAttachmentsWhenChildDestroyed_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>CleanupCastleBuildingAttachmentsWhenChildDestroyed_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>CleanupCastleBuildingAttachmentsWhenParentDestroyed_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>CleanupCastleBuildingAttachmentsWhenParentDestroyed_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C99F80
		Ram Offset 0x182c9b180
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C99FE0
		Ram Offset 0x182c9b1e0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02C99B10
		Ram Offset 0x182c9ad10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanupCastleBuildingAttachmentsWhenChildDestroyed_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C9A360
		Ram Offset 0x182c9b560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCleanupCastleBuildingAttachmentsWhenParentDestroyed_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02C9A4F0
		Ram Offset 0x182c9b6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed_RunWithoutJobSystem_00000088$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C99A70
		Ram Offset 0x182c9ac70
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed_RunWithoutJobSystem_00000091$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C99AC0
		Ram Offset 0x182c9acc0
		Virtual Method Slot: 65535
