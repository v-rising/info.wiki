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
		File Offset 0x022C1E50
		Ram Offset 0x1822c3050
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022C2170
		Ram Offset 0x1822c3370
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022C21D0
		Ram Offset 0x1822c33d0
		Virtual Method Slot: 13

	Method: SchedulePreMoveJobs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022C25D0
		Ram Offset 0x1822c37d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: isNpcsEnabled
			Type: System.Boolean
			Default Value: 
	Method: ServerPopPathBufferJob:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022C2C90
		Ram Offset 0x1822c3e90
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
		File Offset 0x022C2B80
		Ram Offset 0x1822c3d80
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
		File Offset 0x022C2E50
		Ram Offset 0x1822c4050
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
		File Offset 0x022C1C30
		Ram Offset 0x1822c2e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aiMoveServer
			Type: ProjectM.AiMove_Server
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x022C1C80
		Ram Offset 0x1822c2e80
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForAiMove_RotateTowardsMouse_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022C2F60
		Ram Offset 0x1822c4160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForWriteInterpolationData_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022C3A30
		Ram Offset 0x1822c4c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForServerPopPathBufferJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022C3430
		Ram Offset 0x1822c4630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForServerCopyPathBufferToAiMoveJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022C3190
		Ram Offset 0x1822c4390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateCircleDirAndDistanceOnCast_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022C36A0
		Ram Offset 0x1822c48a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateSeekDistance_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x022C3800
		Ram Offset 0x1822c4a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 