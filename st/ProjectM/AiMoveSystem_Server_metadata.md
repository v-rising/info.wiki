Type: ProjectM.AiMoveSystem_Server:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.AiMoveSystem_Server/AiMoveJob
		ProjectM.AiMoveSystem_Server/<>c
		ProjectM.AiMoveSystem_Server/<>c__DisplayClass7_0
		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_AiMove_RotateTowardsMouse
		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_WriteInterpolationData
		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerPopPathBufferJob
		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_ServerCopyPathBufferToAiMoveJob
		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateCircleDirAndDistanceOnCast
		ProjectM.AiMoveSystem_Server/ProjectM.<>c__DisplayClass_UpdateSeekDistance

	Field: _AiMoveQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ServerDebugSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CurveCollectionSystem
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: <>AiMove_RotateTowardsMouse_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: <>WriteInterpolationData_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>ServerPopPathBufferJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <>ServerCopyPathBufferToAiMoveJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x80
		Has Default: False

	Field: <>UpdateCircleDirAndDistanceOnCast_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <>UpdateSeekDistance_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04928970
		Ram Offset 0x184929570
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04928C90
		Ram Offset 0x184929890
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04928CF0
		Ram Offset 0x1849298f0
		Virtual Method Slot: 13

	Method: SchedulePreMoveJobs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049290F0
		Ram Offset 0x184929cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isNpcsEnabled
			Type: System.Boolean
			Default Value: 
	Method: ServerPopPathBufferJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049297B0
		Ram Offset 0x18492a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deltaTime
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: pathBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer>
			Default Value: 
		Parameter 2:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 4:
			Name: velocity
			Type: ProjectM.Velocity
			Default Value: 
	Method: ServerCopyPathBufferToAiMoveJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049296A0
		Ram Offset 0x18492a2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pathBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.Pathfinding.PathBuffer>
			Default Value: 
		Parameter 1:
			Name: aiMoveShared
			Type: ProjectM.AiMove_Shared
			Default Value: 
		Parameter 2:
			Name: aiMoveServer
			Type: ProjectM.AiMove_Server
			Default Value: 
		Parameter 3:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 4:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
	Method: TryGetTargetPositionFromPositionOrEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04929970
		Ram Offset 0x18492a570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aiMoveServer
			Type: ProjectM.AiMove_Server
			Default Value: 
		Parameter 1:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 2:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetTargetEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x04928750
		Ram Offset 0x184929350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aiMoveServer
			Type: ProjectM.AiMove_Server
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x049287A0
		Ram Offset 0x1849293a0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAiMove_RotateTowardsMouse_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04929A80
		Ram Offset 0x18492a680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForWriteInterpolationData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0492A550
		Ram Offset 0x18492b150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForServerPopPathBufferJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04929F50
		Ram Offset 0x18492ab50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForServerCopyPathBufferToAiMoveJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x04929CB0
		Ram Offset 0x18492a8b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCircleDirAndDistanceOnCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0492A1C0
		Ram Offset 0x18492adc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateSeekDistance_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0492A320
		Ram Offset 0x18492af20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 