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
		File Offset 0x021FCA20
		Ram Offset 0x1821fdc20
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x021FCCB0
		Ram Offset 0x1821fdeb0
		Virtual Method Slot: 13

	Method: DestroyGameObjectAndRemoveKey:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021FC2F0
		Ram Offset 0x1821fd4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SpawnVolume:
		Accessibility: Private
		Return Type: UnityEngine.GameObject
		File Offset 0x021FD1C0
		Ram Offset 0x1821fe3c0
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
		File Offset 0x021FDF00
		Ram Offset 0x1821ff100
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021FD490
		Ram Offset 0x1821fe690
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
		File Offset 0x021FD5E0
		Ram Offset 0x1821fe7e0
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
		File Offset 0x021FD700
		Ram Offset 0x1821fe900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: <OnUpdate>b__6_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x021FD700
		Ram Offset 0x1821fe900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x021FC470
		Ram Offset 0x1821fd670
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FD710
		Ram Offset 0x1821fe910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FD940
		Ram Offset 0x1821feb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob2_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FDB70
		Ram Offset 0x1821fed70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob3_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x021FDD40
		Ram Offset 0x1821fef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 