Type: ProjectM.Scripting.TriggerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Scripting.TriggerSystem/Result
		ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_0
		ProjectM.Scripting.TriggerSystem/<>c__DisplayClass13_1
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_OverlappingSphere
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_CheckTriggers
		ProjectM.Scripting.TriggerSystem/ProjectM.Scripting.<>c__DisplayClass_BRST

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ScriptMapper
		Type: ProjectM.Scripting.ServerScriptMapper
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TempColliderHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _TempDistanceHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _TempEntityHits
		Type: Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _AllHits
		Type: Unity.Collections.NativeList`1<ProjectM.Scripting.HitResult>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Result
		Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerSystem/Result>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _TriggerData
		Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>OverlappingSphere_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OverlappingSphere_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>CheckTriggers_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>BRST_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: get_TriggerData:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
		File Offset 0x027DB100
		Ram Offset 0x1827dc300
		Virtual Method Slot: 65535

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027DA3B0
		Ram Offset 0x1827db5b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027DA590
		Ram Offset 0x1827db790
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027DA650
		Ram Offset 0x1827db850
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
		File Offset 0x027D9FC0
		Ram Offset 0x1827db1c0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOverlappingSphere_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x027DAF70
		Ram Offset 0x1827dc170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OverlappingSphere_RunWithoutJobSystem_0000138E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D9F70
		Ram Offset 0x1827db170
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_CheckTriggers_RunWithoutJobSystem_00001396$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D9F20
		Ram Offset 0x1827db120
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_BRST_RunWithoutJobSystem_0000139C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D9ED0
		Ram Offset 0x1827db0d0
		Virtual Method Slot: 65535
