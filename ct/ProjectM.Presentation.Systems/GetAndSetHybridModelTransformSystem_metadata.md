Type: ProjectM.Hybrid.GetAndSetHybridModelTransformSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/<>c__DisplayClass6_0
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_NonVampires
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_Vampires
		ProjectM.Hybrid.GetAndSetHybridModelTransformSystem/ProjectM.Hybrid.<>c__DisplayClass_SetRendererState

	Static Field: HideLocalCharacter
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: BoolMounting
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: FloatLookAngle
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: FloatTrueAbsoluteAngleToTarget
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Static Field: FloatChestTurnAngle
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _AbilityRotateInDuration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>NonVampires_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>NonVampires_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>Vampires_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>Vampires_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>SetRendererState_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>SetRendererState_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D56680
		Ram Offset 0x182d57880
		Virtual Method Slot: 13

	Method: CheckIfLocalToWorldMatrixIsValid:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D55A80
		Ram Offset 0x182d56c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
	Method: GetPosNeg:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02D56230
		Ram Offset 0x182d57430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: right
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: aim
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D57A50
		Ram Offset 0x182d58c50
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D57970
		Ram Offset 0x182d58b70
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D56300
		Ram Offset 0x182d57500
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForNonVampires_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D573E0
		Ram Offset 0x182d585e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForVampires_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D57770
		Ram Offset 0x182d58970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForSetRendererState_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D575E0
		Ram Offset 0x182d587e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 