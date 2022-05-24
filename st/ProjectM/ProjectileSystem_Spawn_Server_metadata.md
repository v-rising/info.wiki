Type: ProjectM.ProjectileSystem_Spawn_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ProjectileSystem_Spawn_Server/Initialized
		ProjectM.ProjectileSystem_Spawn_Server/<>c
		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.ProjectileSystem_Spawn_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0482C960
		Ram Offset 0x18482d560
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__1_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8920
		Ram Offset 0x1800c9520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: spellMovement
			Type: ProjectM.SpellMovement
			Default Value: 
		Parameter 2:
			Name: projectile
			Type: ProjectM.Projectile
			Default Value: 
		Parameter 3:
			Name: lifeTime
			Type: ProjectM.LifeTime
			Default Value: 
		Parameter 4:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 5:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 6:
			Name: entityOwner
			Type: ProjectM.EntityOwner
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0482C780
		Ram Offset 0x18482d380
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0482CC00
		Ram Offset 0x18482d800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0482CEB0
		Ram Offset 0x18482dab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F98$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0482C6E0
		Ram Offset 0x18482d2e0
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000F9F$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0482C730
		Ram Offset 0x18482d330
		Virtual Method Slot: 65535
