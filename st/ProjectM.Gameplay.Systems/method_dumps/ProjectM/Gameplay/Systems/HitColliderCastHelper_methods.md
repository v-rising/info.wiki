Type: HitColliderCastHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitColliderCastHelper
	static System.Void DoCollisionCasts(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger>& hitTriggers, ProjectM.HitColliderCast& hitColliderCast, Unity.Transforms.Rotation& rotation, Unity.Physics.CollisionWorld collisionWorld, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>& hits, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>& directionalShieldHits, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>& terrainHits, Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.AoETarget>& targets, Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult>& results, ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs getFuncs, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellBlockWhileImmaterial> getSBWhileImmaterial, System.Boolean showDebug, System.Int32 castIndex)

		T item = .Item
		  = .

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.EntityOwner item2 = .Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        T item3 = .Item
		          = .
		          = .
		    endif
            
		endif
        

		System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18109B4D9
        endif

		T item4 = .Item
		  = .

		INSN_18109B4D9:
		  = rotation.
		  =  * .
		  =  * .
		  =  * .
		  =  * .

		.Clear()

		.Clear()

		.Clear()
		ProjectM.CollisionShape shape = hitColliderCast.Shape
		System.Int64 local28 = 3
		  = rotation.

		if (shape == 0)
            goto INSN_18109C040
        endif

		if (shape == 1)
            goto INSN_18109BD91
        endif

		if (shape == 2)
            goto INSN_18109BBB0
        endif

		if (shape != local28)
            goto INSN_18109C245
        endif
		  = shape.
		  = shape.
		  = shape.
		  = shape.
		  = shape.
		  = shape.
		  = shape.

		if (shape != local28)
            goto INSN_18109B7A0
        endif
		  = shape.
		System.Single circle_Radius = hitColliderCast.Circle_Radius
		System.Single innerCircle_Radius = hitColliderCast.InnerCircle_Radius
		  = shape.
		  = shape.
		  = shape.
		  = shape.
		ulong local35 = 0

		System.Boolean boolean4 = ProjectM.Physics.Raycasting.DonutCast()

		if (hitColliderCast.IncludeDirectionalShield == False)
            goto INSN_18109BA4A
        endif
		  = boolean4.
		rotation. = constant82
		  = boolean4.
		rotation. = constant70
		  = boolean4.
		rotation. = constant82
		  = boolean4.
		rotation. = constant70
		  = boolean4.
		rotation. = constant82
		  = boolean4.
		rotation. = constant70
		  = boolean4.
		rotation. = constant82
		rotation. = constant70

		if (hitColliderCast.IncludeDirectionalShield != False)
            goto INSN_18109B910
        endif
		  = boolean4.
		System.Single circle_Radius2 = hitColliderCast.Circle_Radius
		System.Single innerCircle_Radius2 = hitColliderCast.InnerCircle_Radius
		rotation.Value = constant83
		  = boolean4.
		rotation. = constant70
		  = boolean4.
		rotation. = constant83
		  = boolean4.
		  = boolean4.
		rotation. = constant70
		rotation. = constant83
		rotation. = boolean4
		ulong local41 = 0

		System.Boolean boolean5 = ProjectM.Physics.Raycasting.DonutCast()

		INSN_18109BA4A:

		if (hitColliderCast.IncludeTerrain == False)
            goto INSN_18109C245
        endif
		  = boolean5.
		rotation. = constant91
		  = boolean5.
		rotation. = constant70
		  = boolean5.
		rotation. = constant91
		  = boolean5.
		rotation. = constant70
		  = boolean5.
		rotation. = constant91
		  = boolean5.
		rotation. = constant70
		  = boolean5.
		rotation. = constant91
		rotation. = constant70

		if (hitColliderCast.IncludeTerrain != False)
            goto INSN_18109BA62
        endif
		  = boolean5.
		System.Single terrainColliderModifier = hitColliderCast.TerrainColliderModifier
		rotation.Value = constant92
		  = boolean5.
		rotation. = constant70
		  = boolean5.
		rotation. = constant92
		  = boolean5.
		  = boolean5.
		rotation. = constant70
		rotation. = constant92
		rotation. = boolean5

		System.Boolean boolean6 = ProjectM.Physics.Raycasting.DonutCast()

		INSN_18109BBB0:
		ulong local54 = 0

		System.Boolean boolean7 = ProjectM.Physics.Raycasting.SphereCast()

		if (hitColliderCast.IncludeDirectionalShield == False)
            goto INSN_18109BCEC
        endif
		ulong local59 = 0
		local53 = local58

		System.Boolean boolean8 = ProjectM.Physics.Raycasting.SphereCast()

		INSN_18109BCEC:

		if (hitColliderCast.IncludeTerrain == False)
            goto INSN_18109C245
        endif
		local53 = local63

		System.Boolean boolean9 = ProjectM.Physics.Raycasting.SphereCast()

		INSN_18109BD91:
		System.Single box_Length = hitColliderCast.Box_Length
		ulong local73 = 0

		System.Boolean boolean10 = ProjectM.Physics.Raycasting.BoxCast()

		if (hitColliderCast.IncludeDirectionalShield == False)
            goto INSN_18109BF4F
        endif
		ulong local78 = 0

		System.Boolean boolean11 = ProjectM.Physics.Raycasting.BoxCast()

		INSN_18109BF4F:

		if (hitColliderCast.IncludeTerrain == False)
            goto INSN_18109C245
        endif
		System.Single terrainColliderModifier2 = hitColliderCast.TerrainColliderModifier
		terrainColliderModifier = terrainColliderModifier2

		System.Boolean boolean12 = ProjectM.Physics.Raycasting.BoxCast()

		INSN_18109C040:
		System.Single cone_Angle = hitColliderCast.Cone_Angle
		ulong local90 = 0
		local53 = local88

		System.Boolean boolean13 = ProjectM.Physics.Raycasting.ConeCast()

		if (hitColliderCast.IncludeDirectionalShield == False)
            goto INSN_18109C198
        endif
		System.Single cone_Angle2 = hitColliderCast.Cone_Angle
		ulong local95 = 0
		local53 = local93

		System.Boolean boolean14 = ProjectM.Physics.Raycasting.ConeCast()

		INSN_18109C198:

		if (hitColliderCast.IncludeTerrain == False)
            goto INSN_18109C245
        endif
		System.Single cone_Angle3 = hitColliderCast.Cone_Angle
		local53 = local98

		System.Boolean boolean15 = ProjectM.Physics.Raycasting.ConeCast()

		INSN_18109C245:
		  = rotation.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()
		  = rotation.

		ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()

		if (hitColliderCast.IgnoreImmaterial != False)
            goto INSN_18109C39E
        endif
		ulong local106 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18109C39E
        endif

		T item5 = .Item
		  = .
		  = .

		System.Boolean boolean16 = .HasComponent()

		if (boolean16 == False)
            goto INSN_18109C385
        endif

		ProjectM.Immaterial item6 = .Item
		ProjectM.ModifiableBool local112 = item6.Value

		System.Boolean boolean17 = ProjectM.ModifiableBool.op_Implicit(local112) //(ModifiableBool e)

		if (boolean17 == False)
            goto INSN_18109C385
        endif

		local112.RemoveAtSwapBack(local106) //(Int32 index)

		INSN_18109C385:
		local106 += 1

		System.Int32 length2 = local112.Length

		INSN_18109C39E:

		System.Boolean boolean18 = local112.HasComponent(entity) //(Entity entity)

		if (boolean18 == False)
            goto INSN_18109C7E2
        endif

		T item7 = local112.Item



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HitColliderCastHelper
	static System.Void OrderHitsByImportance(Unity.Entities.Entity entity, Unity.Physics.CollisionWorld collisionWorld, ProjectM.HitColliderCast hitColliderCast, Unity.Collections.NativeList`1<ProjectM.Physics.PhysicsCastResult> hitResults, Unity.Mathematics.float3 originPosition, Unity.Mathematics.float3 aimPosition, ProjectM.Gameplay.Systems.HitColliderCastHelper/GetHitColliderComponentsFuncs getFuncs, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Physics.PhysicsParent> getPhysicsParent, Unity.Collections.NativeList`1<ProjectM.Gameplay.Systems.AoETarget> targets, Unity.Entities.DynamicBuffer`1<ProjectM.HitTrigger>& hitTriggers, System.Int32 castIndex)
		ulong local11 = 0
		  = local11.
		System.Int32 128 = 128

		..ctor()

		if (Math != 0)
		    System.Single cone_Radius = hitColliderCast.Cone_Radius

		    if (hitColliderCast.Shape != 0)

		        if (hitColliderCast.Shape == 1)
                    goto INSN_18109DAB6
                endif
		    else
		    endif
            

		    System.Boolean boolean = ProjectM.Physics.Raycasting.SphereCast()
		      = boolean.

		    ProjectM.Physics.Raycasting.RemapHitsToPhysicsParent()
		endif
        
		ulong local31 = 0

		System.Int32 length = hitResults.Length

		if (length <= 0)
            goto INSN_18109DE77
        endif

		ProjectM.Physics.PhysicsCastResult item = hitResults.Item
		System.Single single = item.SurfaceNormal.z

		[instruction error - managed method being called is null]
		Unity.Mathematics.float3 position = item.Position

		[instruction error - managed method being called is null]
		System.Single single2 = position.z
		  = single2 * .

		if ( == 0)
            goto INSN_18109DDFD
        endif
		ulong local41 = 0

		System.Int32 length2 = single2.Length

		if (length2 <= 0)
            goto INSN_18109DDF8
        endif

		T item2 = single2.Item
		  = .

		[instruction error - managed method being called is null]

		if (item2 != 0)
            goto INSN_18109E045
        endif
		local41 += 1

		System.Int32 length3 = single2.Length

		INSN_18109DDF8:

		INSN_18109DDFD:

		System.Boolean boolean2 = length.HasComponent()

		length.Add()
		local31 += 1

		System.Int32 length4 = hitResults.Length

		INSN_18109DE77:
		ulong local49 = 0

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Gameplay.Systems.AoETarget, ProjectM.Gameplay.Systems.AoETargetComparer>(hitResults, local49) //(NativeList`1 list, U comp)

		ProjectM.Physics.PhysicsCastResult item3 = hitResults.Item
		ulong local51 = 0

		System.Int32 length5 = hitResults.Length

		if (length5 <= 0)
            goto INSN_18109E006
        endif

		ProjectM.Physics.PhysicsCastResult item4 = hitResults.Item
		ulong local54 = 0

		System.Int32 length6 = local41.Length

		if (length6 <= 0)
            goto INSN_18109DF6D
        endif

		T item5 = local41.Item

		[instruction error - managed method being called is null]

		if (item5 != 0)
            goto INSN_18109DFEB
        endif
		local54 += 1

		System.Int32 length7 = local41.Length

		INSN_18109DF6D:

		System.Int32 int32 = local41.Add()

		INSN_18109DFEB:
		local51 += 1

		System.Int32 length8 = local41.Length

		INSN_18109E006:
		return

		INSN_18109E045:


