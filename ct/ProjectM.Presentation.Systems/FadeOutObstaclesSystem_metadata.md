Type: ProjectM.Presentation.FadeOutObstaclesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.FadeOutObstaclesSystem/<>c__DisplayClass9_0
		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_SphereCast
		ProjectM.Presentation.FadeOutObstaclesSystem/ProjectM.Presentation.<>c__DisplayClass_Update_CanFadeOut

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CollisionFilter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CollisionFilterInFly
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _FadeOutMode
		Type: ProjectM.Presentation.FadeOutModeEnum
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Hits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _UniqueHitsHashSet
		Type: Unity.Collections.NativeHashSet`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>SphereCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>SphereCast_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>Update_CanFadeOut_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SingletonEntityQuery_HybridCameraData_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_8
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D54760
		Ram Offset 0x182d55960
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D548B0
		Ram Offset 0x182d55ab0
		Virtual Method Slot: 9

	Method: SetFadeOutMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C94920
		Ram Offset 0x180c95b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.Presentation.FadeOutModeEnum
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D54910
		Ram Offset 0x182d55b10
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
		File Offset 0x02D544B0
		Ram Offset 0x182d556b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForSphereCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D54FA0
		Ram Offset 0x182d561a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_SphereCast_RunWithoutJobSystem_00000181$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D54410
		Ram Offset 0x182d55610
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_Update_CanFadeOut_RunWithoutJobSystem_00000189$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D54460
		Ram Offset 0x182d55660
		Virtual Method Slot: 65535
