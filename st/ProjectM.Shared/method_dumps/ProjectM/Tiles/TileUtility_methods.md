Type: TileUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Void RotateTilePosition(System.Int32& x, System.Int32& y, ProjectM.Tiles.TileRotation tileRotation, System.Boolean rotateAroundTileCenter)

		if (tileRotation != constant3)

		    if (tileRotation != constant4)

		        if (tileRotation == constant5)
		            x.m_value = constant2
		            y.m_value = constant1
		        else
		            x.m_value = constant1
		        else
		            x.m_value = constant2
		        endif
                
		        y.m_value = constant1
		    endif
            

		    if (rotateAroundTileCenter != False)
                goto INSN_180FDBF47
            endif

		    if (tileRotation == constant7)
                goto INSN_180FDBF43
            endif

		    if (tileRotation == constant8)
                goto INSN_180FDBF3E
            endif

		    if (tileRotation != constant9)
                goto INSN_180FDBF47
            endif
		    return

		    INSN_180FDBF3E:
		    return

		    INSN_180FDBF43:
		    y.m_value = constant1

		    INSN_180FDBF47:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Void RotateTilePosition(System.Int32& x, System.Int32& y, ProjectM.Tiles.TileRotation tileRotation, ProjectM.TilePivotSettings pivotSettings)

		if (tileRotation != constant3)

		    if (tileRotation != constant4)

		        if (tileRotation == constant5)
		        else
		            x.m_value = constant1
		            y.m_value = constant2
		        else
		        endif
                
		        x.m_value = constant2
		        y.m_value = constant1
		    endif
            
		    System.Single single = pivotSettings.CustomPivotPoint.y

		    Unity.Mathematics.int2 tileRotationOffset = ProjectM.Tiles.TilePivot.GetTileRotationOffset()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.int2 RotateTilePosition(Unity.Mathematics.int2 tile, ProjectM.Tiles.TileRotation tileRotation)

		if (tileRotation == constant1)
		    return tile
		    System.Int32 local2 = tile.x
		    return local2
		endif
        
		return tile



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.int2 GetTileRotationOffset(ProjectM.Tiles.TileRotation tileRotation, ProjectM.TilePivotSettings pivotSettings)
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 tileRotationOffset = ProjectM.Tiles.TilePivot.GetTileRotationOffset()
		return tileRotationOffset



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Single GetEulerRotation(System.Int32 stepsRotated)
		stepsRotated += 1
		stepsRotated += 4
		stepsRotated += 1
		System.Int64 local1 = stepsRotated * 90
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.Tiles.TileRotation GetTileRotationFromEulerY(System.Single eulerY)
		System.Single local1 = eulerY / 90
		System.Single local2 = local1 * 0.25
		ulong local4 = 0
		System.Single local5 = local4 * 4
		return Math



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Single nfmod(System.Single a, System.Single b)
		return a



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Single GetEulerRotationFromTileRotation(ProjectM.Tiles.TileRotation tileRotation)
		System.Int64 local1 = tileRotation * 90
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.BoundsMinMax TransformLocalBounds(Unity.Mathematics.float3 position, Unity.Mathematics.quaternion rotation, ProjectM.TilePivotSettings pivotSettings, ProjectM.BoundsMinMax localBounds)
		  = rotation.

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.LocalToTile()

		ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		Unity.Mathematics.int2 int22 = localBounds.Max

		ProjectM.BoundsMinMax boundsMinMax = .Rotate()
		local13 += int2
		int22 += int2
		ulong local16 = 0
		position.x = local16
		position.z = local16

		[instruction error - managed method being called is null]
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.Tiles.TileRotation GetTileRotationFromQuaternion(Unity.Mathematics.quaternion rot)

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single = forward.z

		[instruction error - managed method being called is null]
		  = single.
		  =  * .
		  =  * .
		  =  * .
		  =  * .

		Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		System.Single single2 = float3.z

		System.Boolean boolean = ProjectM.FloatExtensions.ApproxEquals()

		if (boolean != False)
		    ulong local14 = 0

		    System.Boolean boolean2 = ProjectM.FloatExtensions.ApproxEquals(single2, local14) //(Single a, Single b)

		    if (boolean2 != False)
		    else

		        System.Boolean boolean3 = ProjectM.FloatExtensions.ApproxEquals()

		        if (boolean3 != False)

		            System.Boolean boolean4 = ProjectM.FloatExtensions.ApproxEquals(single2, -1) //(Single a, Single b)

		            if (boolean4 != False)
		            else

		                System.Boolean boolean5 = ProjectM.FloatExtensions.ApproxEquals()

		                if (boolean5 != False)
		                    ulong local24 = 0

		                    System.Boolean boolean6 = ProjectM.FloatExtensions.ApproxEquals(single2, local24) //(Single a, Single b)

		                    if (boolean6 != False)
		                    else
		                        ulong local26 = 0
		                    endif
                            
		                    return local26



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Single GetAngleFromQuaternion(Unity.Mathematics.quaternion rot)

		ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()

		if (tileRotationFromQuaternion != constant3)

		    if (tileRotationFromQuaternion != constant3)

		        if (tileRotationFromQuaternion != constant3)

		            if (tileRotationFromQuaternion == constant4)
		                return constant5
		            endif
                    
		            return constant6
		        endif
                
		        return constant7
		    endif
            
		    ulong local4 = 0
		    return local4
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("Unknown tile rotation") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.Tiles.TileRotation GetTileRotation(Unity.Transforms.LocalToWorld& localToWorld)
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 forward = .Forward
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 up = .Up

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single local14 = local13 / 90
		System.Single local15 = local14 * 0.25
		ulong local17 = 0
		System.Single local18 = local17 * 4
		return Math



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Single GetAngleFromTileRotation(ProjectM.Tiles.TileRotation tileRotation)

		if (tileRotation != constant1)

		    if (tileRotation != constant1)

		        if (tileRotation != constant1)

		            if (tileRotation == constant2)
		                return constant3
		            endif
                    
		            return constant4
		        endif
                
		        return constant5
		    endif
            
		    ulong local1 = 0
		    return local1
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("Unknown tile rotation") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float2 GetNormalFromRotation(ProjectM.Tiles.TileRotation tileRotation)

		if (tileRotation != constant1)

		    if (tileRotation != constant1)

		        if (tileRotation != constant1)

		            if (tileRotation == constant2)
		                return 
		            endif
                    
		            return 
		        endif
                
		        return 
		    endif
            
		    return 
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor("Unknown tile rotation") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float3 GetSnappedPosition(Unity.Mathematics.float3 position)
		ulong local1 = 0
		. = 0
		ulong local2 = 0

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single = snappedPosition.z
		position.z = single
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float3 GetSnappedPosition(Unity.Mathematics.float3 position, ProjectM.TilePivotSettings pivotSettings)
		ulong local2 = 0
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		System.Single single2 = snappedPosition.z
		position.z = single2
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float3 GetSnappedPosition(Unity.Mathematics.float3 position, ProjectM.TilePivotSettings pivotSettings, ProjectM.TileSnapType snapType, System.Single& tileRotation)

		ProjectM.Tiles.TileRotation tileRotationFromEulerY = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY()
		  = snapType.

		Unity.Mathematics.bool2 pivotInCenterOfTile = ProjectM.Tiles.TilePivot.GetPivotInCenterOfTile()

		if (tileRotationFromEulerY != constant6)
		endif
        

		if (pivotInCenterOfTile == 0)
            goto INSN_180FDB505
        endif

		INSN_180FDB505:

		if (pivotInCenterOfTile != 0)
            goto INSN_180FDB513
        endif

		INSN_180FDB513:

		if (tileRotation > 11)
            goto INSN_180FDB818
        endif
		 += constant12
		System.Single local14 =  / 90

		if (tileRotation == 1)
            goto INSN_180FDB5A1
        endif

		INSN_180FDB5A1:
		System.Single local16 =  / 90

		if (tileRotation != 1)
            goto INSN_180FDB597
        endif
		System.Single local19 = local17 / 90

		if (tileRotation == 1)
            goto INSN_180FDB597
        endif
		System.Single local22 =  / 90

		if (tileRotation == 1)
            goto INSN_180FDB6B7
        endif

		INSN_180FDB6B7:
		System.Single local24 =  / 90

		if (tileRotation == 1)
            goto INSN_180FDB720
        endif

		INSN_180FDB720:
		System.Single local26 =  / 90

		if (tileRotation == 1)
            goto INSN_180FDB77C
        endif

		INSN_180FDB77C:

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.TileUtility.StandardSnap()
		position.x = constant33
		position.z = constant33
		position.y = constant26
		return position

		INSN_180FDB818:
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor("SnapType wasn't implemented") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float3 GetSnappedPositionWithHeight(Unity.Mathematics.float3 position, ProjectM.TilePivotSettings pivotSettings, ProjectM.TileSnapType snapType, System.Single& tileRotation, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPickingConfig, Unity.Physics.CollisionWorld& collisionWorld)
		ulong local6 = 0
		  = snapType.
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		ulong local10 = 0
		System.Single single2 = snappedPosition.z

		if ( != local10)

		    T value = .Value
		      = .

		    T value2 = .Value
		      = .

		    T value3 = .Value
		      = .

		    T value4 = .Value
		      = .

		    if (value4 != 0)
		        ulong local20 = 0

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()

		        [instruction error - managed method being called is null]

		        T value5 = .Value
		          = .

		        T value6 = .Value
		          = .

		        [instruction error - managed method being called is null]
		          = .
		    endif
            

		    if ( != 0)
                goto INSN_180FDB084
            endif
		endif
        

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		INSN_180FDB084:

		if (local10 == 0)
            goto INSN_180FDB145
        endif

		if (local10 != 1)
            goto INSN_180FDB0F5
        endif

		INSN_180FDB0F5:

		System.String string = System.String.Format("Missing HeightOffset type {0}", "Missing HeightOffset type {0}") //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_180FDB145:
		position.z = single2
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float3 GetSnappedPosition(Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> getTileData, Unity.Physics.CollisionWorld& collisionWorld, Unity.Entities.Entity tileModel, Unity.Mathematics.float3 position, System.Single rotation, System.Boolean autoSnapToGrid)
		ulong local8 = 0

		System.Boolean boolean = collisionWorld.HasComponent()

		if (boolean != False)

		    ProjectM.TileData item = collisionWorld.Item

		    ProjectM.TileBlob value = collisionWorld.Value

		    ProjectM.TileBlob value2 = collisionWorld.Value

		    ProjectM.TileBlob value3 = collisionWorld.Value
		      = value3.
		      = value3.
		else
		endif
        
		ulong local17 = 0
		  = boolean.

		Unity.Mathematics.float3 snappedPositionWithHeight = ProjectM.Tiles.TileUtility.GetSnappedPositionWithHeight()
		System.Single single = snappedPositionWithHeight.z
		getTileData.m_TypeIndex = single
		return getTileData



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float3 GetPositionWithHeight(Unity.Mathematics.float3 position, Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Physics.CollisionFilterFlags collisionFilterFlags)
		  = collisionWorld.

		System.Single height = ProjectM.Physics.Raycasting.GetHeight()
		  = collisionWorld.
		position.z = Raycasting
		return position



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Single GetBuildingHeightOffset(ProjectM.PlacementHeightOffset heightOffset)
		System.Int32 local1 = heightOffset.value__

		if (local1 != 0)

		    if (local1 == 1)
		        return constant8
		    endif
            

		    System.String string = System.String.Format("Missing HeightOffset type {0}", "Missing HeightOffset type {0}") //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.float2 StandardSnap(Unity.Mathematics.float2 xz, Unity.Mathematics.float2 snapOffset, Unity.Mathematics.float2 snapSize)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Int32 Mod(System.Int32 x, System.Int32 m)
		x = m
		return x



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.Tiles.TileRotation TileRotationFromInt(System.Int32 stepsRotated)
		stepsRotated += 1
		stepsRotated += 4
		System.Int32 local1 = stepsRotated - 1
		local1 += 1
		return local1
		local1 = stepsRotated
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.Tiles.TileRotation AddTileRotation(ProjectM.Tiles.TileRotation sourceTileRotation, ProjectM.Tiles.TileRotation tileRotationToAdd)
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.Tiles.TileRotation SubtractTileRotation(ProjectM.Tiles.TileRotation sourceTileRotation, ProjectM.Tiles.TileRotation tileRotationToSubtract)
		sourceTileRotation -= tileRotationToSubtract
		sourceTileRotation += 1
		tileRotationToSubtract += 1
		return tileRotationToSubtract
		return sourceTileRotation



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Boolean InsideMap(Unity.Mathematics.int2 tile)
		System.Boolean local2 = tile > 0
		System.Boolean local3 = tile > 0

		if (local3 != local2)

		    if (tile < 0x3200)
		        System.Boolean local4 = tile < 0x3200
		        return local4
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Boolean InsideMap(System.Int32 x, System.Int32 y)
		System.Boolean local3 = x > 0
		System.Boolean local4 = x > 0

		if (local4 != local3)

		    if (x < 0x3200)
		        System.Boolean local5 = x < 0x3200
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static ProjectM.BoundsMinMax MapBounds()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		il2cppMethodInfo. = local0

		[instruction error - managed method being called is null]
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static System.Int32 BlockCount()
		return 0x190000



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileUtility
	static Unity.Mathematics.int2 GetSourceTileRespectPivotRotation(ProjectM.TilePosition tilePosition, ProjectM.TilePivotSettings pivotSettings)
		ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		System.Single single = pivotSettings.CustomPivotPoint.y

		Unity.Mathematics.int2 tileRotationOffset = ProjectM.Tiles.TilePivot.GetTileRotationOffset()
		 -= tileRotationOffset
		 -= tileRotationOffset
		return local6


