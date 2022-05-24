Type: ProjectM.Presentation.VolumeCompanionSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob1
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3

	Field: _CreatedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DestroyedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _DisabledQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _EntityToGameObject
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.GameObject>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Parent
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>OnUpdate_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>OnUpdate_LambdaJob2_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: <>OnUpdate_LambdaJob3_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AD0330
		Ram Offset 0x180ad0f30
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00AD05C0
		Ram Offset 0x180ad11c0
		Virtual Method Slot: 13

	Method: DestroyGameObjectAndRemoveKey:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ACFC00
		Ram Offset 0x180ad0800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SpawnVolume:
		Accessibility: Private
		Return Type: UnityEngine.GameObject
		File Offset 0x00AD0AD0
		Ram Offset 0x180ad16d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
		Parameter 1:
			Name: companion
			Type: ProjectM.VolumeCompanion
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00AD1810
		Ram Offset 0x180ad2410
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD0DA0
		Ram Offset 0x180ad19a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: companion
			Type: ProjectM.VolumeCompanion
			Default Value: 
		Parameter 2:
			Name: companionCollider
			Type: ProjectM.VolumeCompanionBoxCollider
			Default Value: 
		Parameter 3:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: <OnUpdate>b__6_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD0EF0
		Ram Offset 0x180ad1af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: companion
			Type: ProjectM.VolumeCompanion
			Default Value: 
		Parameter 2:
			Name: companionCollider
			Type: ProjectM.VolumeCompanionSphereCollider
			Default Value: 
		Parameter 3:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: <OnUpdate>b__6_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD1010
		Ram Offset 0x180ad1c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: <OnUpdate>b__6_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00AD1010
		Ram Offset 0x180ad1c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00ACFD80
		Ram Offset 0x180ad0980
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD1020
		Ram Offset 0x180ad1c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD1250
		Ram Offset 0x180ad1e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD1480
		Ram Offset 0x180ad2080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00AD1650
		Ram Offset 0x180ad2250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 