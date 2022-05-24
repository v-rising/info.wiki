Type: ProjectM.MoveEntitySystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.MoveEntitySystem/<>c__DisplayClass7_0
		ProjectM.MoveEntitySystem/ProjectM.<>c__DisplayClass_DoMovement

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MoveStopHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ServerTime
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>DoMovement_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>DoMovement_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF7790
		Ram Offset 0x184cf8390
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF78D0
		Ram Offset 0x184cf84d0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CF7950
		Ram Offset 0x184cf8550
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
		File Offset 0x04CF7680
		Ram Offset 0x184cf8280
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForDoMovement_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04CF7DD0
		Ram Offset 0x184cf89d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_DoMovement_RunWithoutJobSystem_00000EB0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CF7630
		Ram Offset 0x184cf8230
		Virtual Method Slot: 65535
