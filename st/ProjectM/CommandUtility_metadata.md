Type: ProjectM.Network.CommandUtility:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Network.CommandUtility/RemoveOldInputCommands
		ProjectM.Network.CommandUtility/ClearInputCommands
		ProjectM.Network.CommandUtility/InputCommandStateHistorySystem_Server
		ProjectM.Network.CommandUtility/InputCommandStateHistorySystem_Client
		ProjectM.Network.CommandUtility/InputCommandStateHistorySystem_Base
		ProjectM.Network.CommandUtility/InputCommandAbilityStateHistorySystem_Server
		ProjectM.Network.CommandUtility/InputCommandAbilityStateHistorySystem_Client
		ProjectM.Network.CommandUtility/InputCommandAbilityStateHistorySystem_Base
		ProjectM.Network.CommandUtility/TileCollisionHistorySystem_Base

	Static Field: filter
		Type: Unity.Physics.CollisionFilter
		Offset in Defining Type: 0x2D83FF
		Has Default: False

	Method: DoCommand:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A148D0
		Ram Offset 0x184a154d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.Network.CommandInput
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: output
			Type: ProjectM.Network.CommandOutput
			Default Value: 
	Method: DoRotationAndAim:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A17570
		Ram Offset 0x184a18170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 1:
			Name: rotationInput
			Type: ProjectM.Network.CommandRotationInput
			Default Value: 
		Parameter 2:
			Name: aimData
			Type: ProjectM.EntityAimData
			Default Value: 
		Parameter 3:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 4:
			Name: entityPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: deltaTime
			Type: System.Single
			Default Value: 
	Method: DoMountedMovementAndRotation:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A166B0
		Ram Offset 0x184a172b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
		Parameter 1:
			Name: constantMountData
			Type: ProjectM.Network.ConstantCommandMountData
			Default Value: 
		Parameter 2:
			Name: inputCommandState
			Type: ProjectM.Network.InputCommandStateHistoryBufferElement
			Default Value: 
		Parameter 3:
			Name: velocity
			Type: ProjectM.Velocity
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
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
		Parameter 7:
			Name: deltaTime
			Type: System.Single
			Default Value: 
	Method: DoMovement:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A16E30
		Ram Offset 0x184a17a30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputCommandState
			Type: ProjectM.Network.InputCommandStateHistoryBufferElement
			Default Value: 
		Parameter 1:
			Name: latestInputCommandState
			Type: ProjectM.Network.InputCommandStateHistoryBufferElement
			Default Value: 
		Parameter 2:
			Name: movementInput
			Type: ProjectM.Network.CommandMovementInput
			Default Value: 
		Parameter 3:
			Name: controlledEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: velocity
			Type: ProjectM.Velocity
			Default Value: 
		Parameter 5:
			Name: moveVelocity
			Type: ProjectM.MoveVelocity
			Default Value: 
		Parameter 6:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 7:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 8:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
		Parameter 9:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 10:
			Name: timeSinceCast
			Type: System.Single
			Default Value: 
		Parameter 11:
			Name: commandDeltaTime
			Type: System.Single
			Default Value: 
		Parameter 12:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 13:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 14:
			Name: getDead
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
			Default Value: 
		Parameter 15:
			Name: getMoveStopTrigger
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger>
			Default Value: 
		Parameter 16:
			Name: getEntityCategory
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory>
			Default Value: 
		Parameter 17:
			Name: getDynamicCollision
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision>
			Default Value: 
		Parameter 18:
			Name: getImmaterial
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial>
			Default Value: 
		Parameter 19:
			Name: moveStopHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
	Method: MoveStop:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A17AA0
		Ram Offset 0x184a186a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: controlledEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: newVelocity
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: forward
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: moveStop
			Type: ProjectM.MoveStopAbilityData
			Default Value: 
		Parameter 6:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 7:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 8:
			Name: getDead
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
			Default Value: 
		Parameter 9:
			Name: getMoveStopTrigger
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger>
			Default Value: 
		Parameter 10:
			Name: getEntityCategory
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory>
			Default Value: 
		Parameter 11:
			Name: getDynamicCollision
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision>
			Default Value: 
		Parameter 12:
			Name: getImmaterial
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial>
			Default Value: 
		Parameter 13:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
	Method: ResolveDynamicCollision:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A180D0
		Ram Offset 0x184a18cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: deltaTime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 3:
			Name: collisionDetection
			Type: ProjectM.CollisionDetection
			Default Value: 
		Parameter 4:
			Name: dynamicCollision
			Type: ProjectM.DynamicCollision
			Default Value: 
		Parameter 5:
			Name: collisionRadius
			Type: ProjectM.CollisionRadius
			Default Value: 
		Parameter 6:
			Name: getCollisionRadius
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius>
			Default Value: 
		Parameter 7:
			Name: getDynamicCollision
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision>
			Default Value: 
		Parameter 8:
			Name: getPlayerCharacter
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter>
			Default Value: 
		Parameter 9:
			Name: isPlayer
			Type: System.Boolean
			Default Value: 
		Parameter 10:
			Name: castResults
			Type: Unity.Collections.NativeList`1<ProjectM.CastResult>
			Default Value: 
	Method: ResolveStaticCollision:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A18870
		Ram Offset 0x184a19470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 1:
			Name: lastTranslation
			Type: ProjectM.LastTranslation
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/MapData
			Default Value: 
		Parameter 4:
			Name: mapCollisionFlags
			Type: ProjectM.Tiles.MapCollisionFlags
			Default Value: 
		Parameter 5:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 
	Method: ResolveStaticCollision:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A187C0
		Ram Offset 0x184a193c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 1:
			Name: lastTranslation
			Type: ProjectM.LastTranslation
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: mapData
			Type: ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData
			Default Value: 
		Parameter 4:
			Name: mapCollisionFlags
			Type: ProjectM.Tiles.MapCollisionFlags
			Default Value: 
		Parameter 5:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 
	Method: ResolveStaticCollision:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00366220
		Ram Offset 0x180366e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 1:
			Name: lastTranslation
			Type: ProjectM.LastTranslation
			Default Value: 
		Parameter 2:
			Name: mapCollision
			Type: ProjectM.MapCollision
			Default Value: 
		Parameter 3:
			Name: mapData
			Type: TMapData
			Default Value: 
		Parameter 4:
			Name: mapCollisionFlags
			Type: ProjectM.Tiles.MapCollisionFlags
			Default Value: 
		Parameter 5:
			Name: insideBounds
			Type: System.Boolean
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A18920
		Ram Offset 0x184a19520
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AA6$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A17A60
		Ram Offset 0x184a18660
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AB4$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A17A70
		Ram Offset 0x184a18670
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AC8$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A17A80
		Ram Offset 0x184a18680
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002ADC$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A17A90
		Ram Offset 0x184a18690
		Virtual Method Slot: 65535
