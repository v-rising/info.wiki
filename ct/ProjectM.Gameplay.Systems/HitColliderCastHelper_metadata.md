Type: ProjectM.Gameplay.Systems.HitColliderCastHelper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs

	Method: DoCollisionCasts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028D1890
		Ram Offset 0x1828d2a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: hitTriggers
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger>
			Default Value: 
		Parameter 2:
			Name: hitColliderCast
			Type: ProjectM.HitColliderCast
			Default Value: 
		Parameter 3:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 4:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 5:
			Name: hits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 6:
			Name: directionalShieldHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 7:
			Name: terrainHits
			Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
			Default Value: 
		Parameter 8:
			Name: targets
			Type: Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.AoETarget>
			Default Value: 
		Parameter 9:
			Name: results
			Type: Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult>
			Default Value: 
		Parameter 10:
			Name: getFuncs
			Type: ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs
			Default Value: 
		Parameter 11:
			Name: getImmaterial
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial>
			Default Value: 
		Parameter 12:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 13:
			Name: getSBWhileImmaterial
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellBlockWhileImmaterial>
			Default Value: 
		Parameter 14:
			Name: showDebug
			Type: System.Boolean
			Default Value: 
		Parameter 15:
			Name: castIndex
			Type: System.Int32
			Default Value: 
	Method: OrderHitsByImportance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028D3F50
		Ram Offset 0x1828d5150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: hitColliderCast
			Type: ProjectM.HitColliderCast
			Default Value: 
		Parameter 3:
			Name: hitResults
			Type: Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult>
			Default Value: 
		Parameter 4:
			Name: originPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: aimPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: getFuncs
			Type: ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs
			Default Value: 
		Parameter 7:
			Name: getPhysicsParent
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent>
			Default Value: 
		Parameter 8:
			Name: targets
			Type: Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.AoETarget>
			Default Value: 
		Parameter 9:
			Name: hitTriggers
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger>
			Default Value: 
		Parameter 10:
			Name: castIndex
			Type: System.Int32
			Default Value: 