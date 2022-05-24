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
		File Offset 0x04BDDE40
		Ram Offset 0x184bdea40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04BDDEA0
		Ram Offset 0x184bdeaa0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04BDD9D0
		Ram Offset 0x184bde5d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForCleanupCastleBuildingAttachmentsWhenChildDestroyed_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BDE220
		Ram Offset 0x184bdee20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForCleanupCastleBuildingAttachmentsWhenParentDestroyed_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04BDE3B0
		Ram Offset 0x184bdefb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenChildDestroyed_RunWithoutJobSystem_00000088$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BDD930
		Ram Offset 0x184bde530
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CleanupCastleBuildingAttachmentsWhenParentDestroyed_RunWithoutJobSystem_00000091$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04BDD980
		Ram Offset 0x184bde580
		Virtual Method Slot: 65535
