Type: CommandUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void DoCommand(ProjectM.Network.CommandInput& input, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Network.CommandOutput& output)
		System.Int32 108 = 108
		System.Int32 120 = 120
		System.Boolean isServer = input.IsServer
		ulong local8 = 0

		if (isServer != False)
		else
		    System.Int32 clientFrame = input.Command.ClientFrame
		endif
        
		System.Int32 currentFrame = input.CurrentFrame
		System.Boolean local12 = clientFrame <= local8
		if (clientFrame > local8) currentFrame = clientFrame
		System.Int32 local14 = currentFrame - 1
		 += currentFrame
		System.UInt64 local15 = (System.UInt64) currentFrame / 120
		local15 += local15
		System.Int64 local16 = local15 * 120
		currentFrame -= local16
		 += currentFrame
		System.UInt64 local18 = (System.UInt64) currentFrame / 120
		local18 += local18
		System.Int64 local19 = local18 * 120
		currentFrame -= local19

		if (clientFrame == local8)
            goto INSN_182477BC9
        endif
		 += local14
		System.UInt64 local21 = (System.UInt64) local14 / 120
		local21 += local21
		System.Int64 local22 = local21 * 120
		local14 -= local22

		INSN_182477BC9:
		Unity.Entities.Entity controlledEntity = input.ControlledEntity
		if (isServer == False) local14 = currentFrame
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 

		if (isServer != False)
            goto INSN_182477BF2
        endif
		  = input.
		local19.m_value = 
		  = input.
		  = input.
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 
		local19. = 

		if (isServer != False)
            goto INSN_182477D00
        endif
		local19.m_value = 
		local19. = 
		local19. = 
		input.Command = 
		input.Command = 
		input.Command = 
		input.Command = 
		input.Command = 
		input.Command = 
		input.Command = 
		input.Command = 

		if (isServer != False)
            goto INSN_182477D70
        endif
		input.Command = 
		input.Command = 
		  = input.
		input.Command = 

		Unity.Entities.DynamicBuffer`1<T> item = local19.Item

		T item2 = local19.Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if ( != 0)
            goto INSN_18247946A
        endif
		  = input.

		Unity.Entities.DynamicBuffer`1<T> item3 = local19.Item

		T item4 = local19.Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		if (currentFrame != local14)
            goto INSN_18247916D
        endif
		ulong local37 = 0

		if (item4 != 0)
            goto INSN_18247827B
        endif
		ulong local38 = 0

		ProjectM.Network.CommandUtility.DoRotationAndAim()
		Unity.Entities.LookupCache m_Cache = input.GetTranslation.m_Cache

		ProjectM.Network.CommandUtility.DoMovement()

		INSN_18247827B:
		ulong local66 = 0

		if ( == local66)
            goto INSN_182478317
        endif

		ProjectM.Network.CommandUtility.DoMountedMovementAndRotation()

		INSN_182478317:

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.forward()
		System.Single single = float3.z

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		System.Single single2 = UnityEngine.Vector3.Angle()

		if (single2 > )
            goto INSN_18247842D
        endif
		System.Single single3 = input.Command.RawInput.AimPositionPlane.z

		INSN_18247842D:

		[instruction error - managed method being called is null]
		  = single3.

		[instruction error - managed method being called is null]
		  = single3.
		System.Single local85 = single2 * 0.017453292

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.RotateTowards()
		System.Single single4 = vector3.z

		if (input.UseDynamicCollision == False)
            goto INSN_182478759
        endif

		if (single4 == 0)
            goto INSN_182478759
        endif

		T item5 = single.Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.CollisionRadius item6 = single.Item

		if (single4 != 0)
            goto INSN_182478683
        endif

		if (single4 != 0)
            goto INSN_182478683
        endif

		if (single4 != 0)
            goto INSN_182478679
        endif

		INSN_182478679:
		System.Int64 local102 = 1

		if (local102 == 0)
            goto INSN_182478750
        endif

		INSN_182478683:

		ProjectM.Network.CommandUtility.ResolveDynamicCollision()

		INSN_182478750:

		INSN_182478759:
		ulong local105 = 0

		if (input.UseTileCollision == local105)
            goto INSN_1824790F4
        endif

		if (local105 == 0)
            goto INSN_1824790F4
        endif

		T item7 = controlledEntity.Item
		  = .

		System.Single single5 = Unity.Mathematics.math.length()

		if ( == 0)
            goto INSN_182478802
        endif

		INSN_182478802:

		if (local66 == 0)
            goto INSN_182478810
        endif

		INSN_182478810:
		ulong local112 = 0

		System.Boolean boolean = ProjectM.ModifiableBool.op_Implicit()

		if (boolean == False)
            goto INSN_18247882A
        endif

		INSN_18247882A:
		  = input.

		Unity.Entities.DynamicBuffer`1<T> item8 = controlledEntity.Item

		Unity.Collections.NativeArray`1<T> nativeArray = controlledEntity.AsNativeArray()

		Unity.Collections.NativeArray`1<System.Byte> nativeArray2 = controlledEntity.Reinterpret<System.Byte>()
		  = input.

		Unity.Entities.DynamicBuffer`1<T> item9 = controlledEntity.Item

		Unity.Collections.NativeArray`1<T> nativeArray3 = controlledEntity.AsNativeArray()

		Unity.Collections.NativeArray`1<ProjectM.Terrain.ChunkGameplayHeights> nativeArray4 = controlledEntity.Reinterpret<ProjectM.Terrain.ChunkGameplayHeights>()
		  = input.

		Unity.Entities.DynamicBuffer`1<T> item10 = controlledEntity.Item

		Unity.Collections.NativeArray`1<T> nativeArray5 = controlledEntity.AsNativeArray()

		Unity.Collections.NativeArray`1<Unity.Mathematics.int2> nativeArray6 = controlledEntity.Reinterpret<Unity.Mathematics.int2>()
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local127 = local112 * 0x9C4
		System.Int64 local129 = 0x9C4

		..ctor(local112, local127, local129) //(NativeArray`1 array, Int32 start, Int32 length)
		System.Int64 local131 = 0x9C4

		..ctor(local112, local127, local131) //(NativeArray`1 array, Int32 start, Int32 length)

		ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData snapshotMapData = ProjectM.Tiles.TileCollisionHelper.CreateSnapshotMapData()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void DoRotationAndAim(ProjectM.EntityInput& entityInput, ProjectM.Network.CommandRotationInput& rotationInput, ProjectM.EntityAimData& aimData, Unity.Transforms.Rotation& rotation, Unity.Mathematics.float3& entityPosition, System.Single deltaTime)
		ulong local6 = 0
		  = rotationInput.

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		System.Single local12 =  * rotationInput.RotationSpeed
		System.Single single = entityInput.AimPosition.z

		if (rotationInput.AimDependsOnRotation == False)
		    aimData. = single
		    System.Single single2 = entityInput.AimPositionPlane.z
		    aimData.AimPositionPlane.z = single2
		else
		    Unity.Mathematics.float3 aimPosition = entityInput.AimPosition
		    Unity.Mathematics.float3 aimPosition2 = entityInput.AimPosition
		    ulong local19 = 0
		    aimData. = aimPosition2
		    aimData.AimPositionPlane.z = aimPosition2
		endif
        
		aimData.ProjectileAimPosition.z = aimPosition2

		if (rotationInput.CanRotate == False)
            goto INSN_18247A98C
        endif
		System.Single single3 = rotationInput.ForcedDirection.z
		  = single3 * .

		if (local19 > local6)
            goto INSN_18247A91C
        endif
		  = rotationInput.
		  = single3 * .

		if (constant24 <= local6)
            goto INSN_18247A98C
        endif

		Unity.Mathematics.quaternion quaternion2 = quaternionextensions.RotateTowards()

		INSN_18247A91C:
		Unity.Mathematics.float4 local25 = quaternion2.value

		Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.LookRotation()
		rotation.Value = constant46

		INSN_18247A98C:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void DoMountedMovementAndRotation(ProjectM.EntityInput& entityInput, ProjectM.Network.ConstantCommandMountData& constantMountData, ProjectM.Network.InputCommandStateHistoryBufferElement& inputCommandState, ProjectM.Velocity& velocity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.CurveCollection curveCollection, System.Single deltaTime)
		ulong local8 = 0
		  = velocity.
		  = local9 * .
		System.Int32 1 = 1

		System.Single analogValue = .GetAnalogValue(1) //(AnalogInput inputType)
		System.Int32 2 = 2

		System.Single analogValue2 = .GetAnalogValue(2) //(AnalogInput inputType)

		System.Boolean isInputPressed = .IsInputPressed(0x4000000000000000) //(InputFlag flag)

		if (isInputPressed != False)

		    if ( > local8)
		        System.Int32 1 = 1

		        System.Single analogValue3 = .GetAnalogValue(1) //(AnalogInput inputType)
		        ulong local22 = 0

		        System.Boolean boolean = ProjectM.FloatExtensions.ApproxEquals(analogValue3, local22) //(Single a, Single b)

		        if (boolean == False)
                    goto INSN_1824798A2
                endif
		    else
		        ulong local24 = 0

		        INSN_1824798A2:

		        if (boolean == False)
                    goto INSN_182479B9D
                endif
		    endif
            

		    if (local8 <= analogValue)
                goto INSN_1824798BD
            endif

		    INSN_1824798BD:

		    System.Single single = .Evaluate()
		    analogValue = single

		    if (local24 != 0)
                goto INSN_182479AD8
            endif
		    System.Single local29 = analogValue * 0.017453292
		    System.Single local30 = local29 * 0.5
		    single = local30
		    single = local30
		      =  * .
		    analogValue2 = single
		      =  * .
		    local30 = single
		      = single * .
		      =  * .
		    System.Single local32 =  * -1

		    INSN_182479AD8:

		    Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		    single = local30

		    Unity.Mathematics.quaternion quaternion2 = quaternionextensions.RotateTowards()

		    INSN_182479B9D:
		      = velocity.

		    if (constant63 <= local8)
                goto INSN_182479BD9
            endif

		    INSN_182479BD9:
		    ulong local44 = 0

		    if (local8 <= constant63)
                goto INSN_182479BE7
            endif

		    INSN_182479BE7:

		    if (local8 != constant63)
                goto INSN_182479C49
            endif

		    System.Single single2 = Unity.Mathematics.math.max()

		    if (local44 <= local8)
                goto INSN_182479C30
            endif

		    INSN_182479C30:
		    ulong local50 = 0

		    if (local8 > local44)
                goto INSN_182479C3C
            endif

		    INSN_182479C3C:

		    INSN_182479C49:
		    System.Single mountMaxSpeed = inputCommandState.MountMaxSpeed
		    ulong local53 = 0

		    if (local50 > mountMaxSpeed)
                goto INSN_182479C7C
            endif
		    System.Single maxSpeedReverse = constantMountData.MaxSpeedReverse

		    if (maxSpeedReverse > local50)
                goto INSN_182479C72
            endif

		    if (local8 > local32)
                goto INSN_182479C7C
            endif

		    if (local32 <= local8)
                goto INSN_182479C8A
            endif

		    INSN_182479C72:
		    System.Single local55 = local53 * constantMountData.Acceleration

		    INSN_182479C7C:
		    System.Single deceleration = constantMountData.Deceleration

		    INSN_182479C8A:

		    if (local8 > deceleration)
                goto INSN_182479CAA
            endif

		    if (deceleration <= local8)
                goto INSN_182479CC1
            endif
		    deceleration = mountMaxSpeed

		    System.Single single3 = Unity.Mathematics.math.min(local50, deceleration) //(Single x, Single y)

		    INSN_182479CAA:
		    System.Single maxSpeedReverse2 = constantMountData.MaxSpeedReverse

		    System.Single single4 = Unity.Mathematics.math.max(maxSpeedReverse2, local50) //(Single x, Single y)

		    INSN_182479CC1:
		    velocity. = local35
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void DoMovement(ProjectM.Network.InputCommandStateHistoryBufferElement& inputCommandState, ProjectM.Network.InputCommandStateHistoryBufferElement& latestInputCommandState, ProjectM.Network.CommandMovementInput& movementInput, Unity.Entities.Entity& controlledEntity, ProjectM.Velocity& velocity, ProjectM.MoveVelocity& moveVelocity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.CurveCollection curveCollection, ProjectM.TeamCheckerMain& teamChecker, System.Single timeSinceCast, System.Single commandDeltaTime, Unity.Physics.CollisionWorld& collisionWorld, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead, Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> getMoveStopTrigger, Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory, Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> moveStopHits)
		ulong local20 = 0

		if (inputCommandState.CanMove != local20)
		    ulong local21 = 0

		    if (inputCommandState.CanMove != local20)

		        if ( == local20)
		              = latestInputCommandState.
		              = latestInputCommandState.
		              = latestInputCommandState.
		        else
		              = inputCommandState.
		              = inputCommandState.
		              = inputCommandState.
		        endif
                
		        ulong local26 = 0

		        if (local20 != quaternion)
                    goto INSN_182479FA6
                endif
		        ulong local27 = 0

		        Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()
		        System.Single abilityCastSpeedMultipier = movementInput.AbilityCastSpeedMultipier

		        [instruction error - managed method being called is null]

		        if (float2 != 0)
                    goto INSN_182479F27
                endif

		        if (abilityCastSpeedMultipier <= 0x3F800000)
                    goto INSN_182479F2B
                endif

		        INSN_182479F27:

		        INSN_182479F2B:

		        [instruction error - managed method being called is null]

		        if (float2 != 0)
                    goto INSN_182479F3F
                endif

		        if (local21 <= 0x3F800000)
                    goto INSN_182479F42
                endif

		        INSN_182479F3F:
		        ulong local32 = 0

		        INSN_182479F42:
		        System.Single local33 = local32 * inputCommandState.MovementSpeed
		        inputCommandState.CanMove = float2

		        System.Single single = Unity.Mathematics.math.length()
		        float2.x = single

		        INSN_182479FA6:

		        Unity.Mathematics.float3 float3 = .EvaluateCurves(local33, local27) //(Single t, CurveCollection curveCollection)

		        Unity.Mathematics.float3 float32 = .EvaluateCurves(local33, local27) //(Single t, CurveCollection curveCollection)

		        T value = .Value

		        [instruction error - managed method being called is null]
		        inputCommandState.CanMove = value
		        System.Boolean canMove = inputCommandState.CanMove

		        [instruction error - managed method being called is null]
		          = canMove.
		          = canMove.
		          = canMove.
		          = canMove.
		          = canMove.
		          = canMove.
		          = canMove.

		        System.Boolean boolean = ProjectM.Network.CommandUtility.MoveStop()

		        if (boolean == False)
                    goto INSN_18247A425
                endif
		        ulong local46 = 0
		        inputCommandState.Frame = local46
		        inputCommandState.CanMove = local46

		        INSN_18247A425:
		        System.Single abilityCastSpeedMultipier2 = movementInput.AbilityCastSpeedMultipier
		        movementInput.AbilityCastSpeedMultipier = abilityCastSpeedMultipier2

		        ProjectM.DebugHelper.LogIfNaN()
		    endif
            
		    return
		endif
        
		ulong local48 = 0
		ulong local49 = 0
		local20.m_value = local48
		local20. = local48
		local20.m_value = local49



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Boolean MoveStop(Unity.Physics.CollisionWorld& collisionWorld, Unity.Entities.Entity& controlledEntity, Unity.Mathematics.float3& position, Unity.Mathematics.float3& newVelocity, Unity.Mathematics.float3& forward, ProjectM.MoveStopAbilityData& moveStop, ProjectM.TeamCheckerMain& teamChecker, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> getDead, Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveStopTrigger> getMoveStopTrigger, Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCategory> getEntityCategory, Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> getImmaterial, Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit> hits)
		ulong local15 = 0
		System.Single single = newVelocity.z
		  = single * .
		ulong local17 = 0
		ulong local18 = 0
		ulong local19 = 0

		if (local18 > local19)
		    System.Single single2 = newVelocity.z
		else
		endif
        

		.Clear()
		System.Single single3 = position.z
		  = .

		System.Boolean boolean = collisionWorld.SphereCastAll()
		ulong local27 = 0

		System.Int32 length = collisionWorld.Length

		if (length <= 0)
            goto INSN_18247AFDD
        endif

		T item = collisionWorld.Item
		  = .

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_18247AFC4
        endif

		System.Boolean boolean2 = single3.HasComponent()

		if (boolean2 == False)
            goto INSN_18247AFC4
        endif

		System.Boolean boolean3 = single3.HasComponent()

		if (boolean3 != False)
            goto INSN_18247AFC4
        endif

		System.Boolean boolean4 = single3.HasComponent()

		if (boolean4 == False)
            goto INSN_18247AFC4
        endif
		  = position.

		System.Boolean isAllies = single3.IsAllies()

		if (isAllies != False)
            goto INSN_18247AFC4
        endif

		System.Boolean boolean5 = single3.HasComponent()

		if (boolean5 == False)
            goto INSN_18247AE5B
        endif

		T item2 = single3.Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean6 = ProjectM.ModifiableBool.op_Implicit()

		if (boolean6 == False)
            goto INSN_18247AFC4
        endif

		INSN_18247AE5B:

		System.Boolean boolean7 = single3.HasComponent()

		if (boolean7 == False)
            goto INSN_18247AE94
        endif

		ProjectM.Immaterial item3 = single3.Item
		ProjectM.ModifiableBool local43 = item3.Value

		System.Boolean boolean8 = ProjectM.ModifiableBool.op_Implicit(local43) //(ModifiableBool e)

		if (boolean8 != False)
            goto INSN_18247AFC4
        endif

		INSN_18247AE94:

		System.Boolean boolean9 = collisionWorld.HasComponent()

		if (boolean9 == False)
            goto INSN_18247AECC
        endif

		ProjectM.EntityCategory item4 = collisionWorld.Item

		if (item4 == 0)
            goto INSN_18247AECC
        endif

		INSN_18247AECC:

		T item5 = collisionWorld.Item
		  = .
		  = .

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalizesafe()

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local15 > )
            goto INSN_18247AFC4
        endif
		  = float2.

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local15 <= )
            goto INSN_18247B01E
        endif

		INSN_18247AFC4:
		local27 += 1

		System.Int32 length2 = collisionWorld.Length

		INSN_18247AFDD:
		ulong local57 = 0
		return local57

		INSN_18247B01E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void ResolveDynamicCollision(Unity.Entities.Entity entity, System.Single deltaTime, Unity.Transforms.Translation& translation, ProjectM.CollisionDetection& collisionDetection, ProjectM.DynamicCollision& dynamicCollision, ProjectM.CollisionRadius& collisionRadius, Unity.Entities.ComponentDataFromEntity`1<ProjectM.CollisionRadius> getCollisionRadius, Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> getDynamicCollision, Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> getPlayerCharacter, System.Boolean isPlayer, Unity.Collections.NativeList`1<ProjectM.CastResult> castResults)
		ulong local12 = 0
		System.Int32 108 = 108
		ulong local13 = 0

		if ( == local13)

		    ProjectM.DynamicCollisionSettings collisionData = .GetCollisionData(local12) //(Boolean isPlayer)

		    ProjectM.DynamicCollisionSettings collisionData2 = .GetCollisionData(local12) //(Boolean isPlayer)
		    System.Single _Value = collisionData2.PushStrengthMin._Value

		    System.Single radius = .GetRadius(_Value) //(Single defaultBaseRadius)

		    System.Single radius2 = .GetRadius(_Value) //(Single defaultBaseRadius)
		    radius2 = radius

		    System.Boolean isNaN = System.Single.IsNaN(radius2) //(Single f)

		    if (isNaN == False)

		        if (radius2 <= radius)
		        else
		        endif
                

		        .Clear()
		          = translation.
		        ulong local29 = 0

		        System.Boolean boolean = collisionDetection.OverlappingCircleSortedClosestFirst()

		        System.Int32 length = collisionDetection.Length

		        if (length == 0)
                    goto INSN_18247B6E8
                endif

		        System.Int32 length2 = collisionDetection.Length

		        if (length2 <= 0)
                    goto INSN_18247B6E8
                endif
		        ulong local33 = 0

		        T item = collisionDetection.Item
		          = .

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_18247B688
                endif

		        System.Boolean boolean2 = collisionDetection.HasComponent(entity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_18247B688
                endif

		        ProjectM.DynamicCollision item2 = collisionDetection.Item
		        ulong local38 = 0
		          = item2.
		          = item2.
		          = item2.
		          = item2.
		          = item2.
		          = item2.
		        System.Single radiusOverride = item2.AgainstPlayers.RadiusOverride
		        ProjectM.ModifiableBool isActive = item2.IsActive

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit(isActive) //(ModifiableBool e)

		        if (boolean3 == False)
                    goto INSN_18247B688
                endif

		        System.Boolean boolean4 = isActive.HasComponent(local38) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_18247B43F
                endif
		        radius2 = radius

		        INSN_18247B43F:

		        System.Boolean boolean5 = isActive.HasComponent(local38) //(Entity )
		          = boolean5.
		          = boolean5.

		        ProjectM.CollisionRadius item3 = isActive.Item

		        System.Single radius3 = .GetRadius(radiusOverride) //(Single defaultBaseRadius)

		        if (boolean4 == False)
                    goto INSN_18247B688
                endif
		          = translation.
		        radius3 = radius2
		          = radiusOverride * .
		          = radius3 * .

		        if (radiusOverride <= local33)
                    goto INSN_18247B551
                endif

		        INSN_18247B551:

		        if (radius3 <= local33)
                    goto INSN_18247B679
                endif
		        radiusOverride = radius2
		        radius3 = radius2

		        [instruction error - managed method being called is null]

		        System.Single single = Unity.Mathematics.math.max(radius3, local33) //(Single x, Single y)

		        if (radius2 <= local33)
                    goto INSN_18247B604
                endif

		        System.Single single2 = Unity.Mathematics.math.min(radius3, 1) //(Single x, Single y)

		        INSN_18247B604:
		          = radius2 * .

		        System.Single single3 = Unity.Mathematics.math.max(single, radius2) //(Single x, Single y)
		        radius2 = single3
		        single3 = radius3

		        System.Single single4 = Unity.Mathematics.math.min(single3, radius2) //(Single x, Single y)
		          = translation.
		        translation.Value = constant38
		        translation. = radius2

		        INSN_18247B679:

		        INSN_18247B688:
		        local29 += 1

		        System.Int32 length3 = .Length

		        INSN_18247B6E8:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void ResolveStaticCollision(Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, ProjectM.MapCollision& mapCollision, ProjectM.Tiles.TileMapCollisionMath/MapData& mapData, ProjectM.Tiles.MapCollisionFlags mapCollisionFlags, System.Boolean& insideBounds)

		ProjectM.Network.CommandUtility.ResolveStaticCollision<ProjectM.Tiles.TileMapCollisionMath/MapData, ProjectM.Tiles.TileMapCollisionMath/MapData/CollisionCheck>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void ResolveStaticCollision(Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, ProjectM.MapCollision& mapCollision, ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData& mapData, ProjectM.Tiles.MapCollisionFlags mapCollisionFlags, System.Boolean& insideBounds)

		ProjectM.Network.CommandUtility.ResolveStaticCollision<ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData, ProjectM.Tiles.TileMapCollisionMath/SnapshotMapData/CollisionCheck>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void ResolveStaticCollision(Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, ProjectM.MapCollision& mapCollision, TMapData& mapData, ProjectM.Tiles.MapCollisionFlags mapCollisionFlags, System.Boolean& insideBounds)
		  = .
		ulong local6 = 0
		  = lastTranslation.
		  = translation.
		translation.Value = constant1
		  = .
		translation. = 
		  = .
		translation. = constant1
		  = .
		translation. = 
		  = .
		translation. = constant1
		  = .
		translation. = 
		  = .
		translation. = constant1
		  = .
		translation. = constant1
		  = .
		translation. = 
		  = .
		translation. = constant1
		translation. = 
		  = local6.

		if (local6 != 0)

		    if (local6 == 0)
		    else
		          = .
		        local6.m_value = constant9
		          = .
		        local6. = 
		          = .
		        local6. = constant9
		          = .
		        local6. = 
		          = .
		        local6. = constant9
		          = .
		        local6. = 
		          = .
		        local6. = constant9
		          = .
		        local6. = 
		          = .
		        local6. = constant9
		          = .
		        local6. = 
		        local6. = constant9
		          = local6.

		        if ( == 0)
                    goto INSN_18166E841
                endif
		        mapCollision.Result.CollisionNormal.y = local12
		    endif
            
		    translation. = local14

		    ProjectM.DebugHelper.LogIfNaN()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void .cctor()
		. = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AA6$BurstDirectCall()
		ulong local0 = 0

		ProjectM.Network.CommandUtility/RemoveOldInputCommands.Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AA6$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AB4$BurstDirectCall()
		ulong local0 = 0

		ProjectM.Network.CommandUtility/ClearInputCommands.Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AB4$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AC8$BurstDirectCall()
		ulong local0 = 0

		ProjectM.Network.CommandUtility/InputCommandStateHistorySystem_Base.Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002AC8$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CommandUtility
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002ADC$BurstDirectCall()
		ulong local0 = 0

		ProjectM.Network.CommandUtility/InputCommandAbilityStateHistorySystem_Base.Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002ADC$BurstDirectCall()
		return


