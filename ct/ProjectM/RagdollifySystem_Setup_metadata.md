Type: ProjectM.RagdollifySystem_Setup:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.RagdollifySystem_Setup/<>c__DisplayClass1_0
		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>OnDestroy_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <>OnDestroy_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028FCC30
		Ram Offset 0x1828fde30
		Virtual Method Slot: 13

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028FCAD0
		Ram Offset 0x1828fdcd0
		Virtual Method Slot: 9

	Method: CloneCollider:
		Accessibility: Private
		Return Type: Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider>
		File Offset 0x028FC590
		Ram Offset 0x1828fd790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnDestroy>b__2_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014D1EB0
		Ram Offset 0x1814d30b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: boneEntityBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement>
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x028FC6E0
		Ram Offset 0x1828fd8e0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028FCF80
		Ram Offset 0x1828fe180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnDestroy_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x028FCE20
		Ram Offset 0x1828fe020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnDestroy_LambdaJob0_RunWithoutJobSystem_000016D0$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028FC690
		Ram Offset 0x1828fd890
		Virtual Method Slot: 65535
