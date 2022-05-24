Type: BrushUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static System.Boolean TryGetMousePlaneIntersection(Unity.Physics.CollisionWorld& collisionWorld, ProjectM.Terrain.EditorMouseInput& mouseInput, UnityEngine.Vector3& intersection)
		ulong local3 = 0

		if ( != local3)

		    T value = .Value

		    Unity.Physics.RaycastInput ray = ProjectM.Physics.Raycasting.GetRay()
		      = ray.
		      = ray.
		      = ray.

		    System.Boolean boolean = ProjectM.Physics.Raycasting.Single()

		    if (boolean == False)
                goto INSN_181806E66
            endif

		    [instruction error - managed method being called is null]
		      = local3.
		else

		    INSN_181806E66:

		    UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		    System.Single single = zero.z
		    ulong local17 = 0
		endif
        
		intersection.z = single
		return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static UnityEngine.Vector2 WorldToGridFloatCoordinate(UnityEngine.Vector3 brushPos, ProjectM.Terrain.TerrainCoordinateSystem coordinateSystem)

		if (coordinateSystem != 0)

		    if (coordinateSystem != 0)

		        if (coordinateSystem == 1)
		        else
		        else
		        endif
                
		        System.Single single = brushPos.z
		        brushPos.z = single
		    endif
            
		    System.Single single2 = brushPos.z
		    return single2
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static System.Single GetGridWorldSize(ProjectM.Terrain.TerrainCoordinateSystem coordinateSystem)

		if (coordinateSystem != 0)

		    if (coordinateSystem != 0)

		        if (coordinateSystem == 1)
		        endif
                
		        return constant3
		    endif
            
		    return constant4
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static ProjectM.Terrain.TerrainCoordinate WorldToGridCoordinate(UnityEngine.Vector3 brushPos, ProjectM.Terrain.TerrainCoordinateSystem coordinateSystem)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo == 1)
		              = coordinateSystem.
		              = coordinateSystem.
		            coordinateSystem. = local3
		        else
		        else
		        endif
                
		          = coordinateSystem.

		        System.Int32 int32 = UnityEngine.Mathf.FloorToInt()
		          = coordinateSystem.

		        System.Int32 int322 = UnityEngine.Mathf.FloorToInt()
		        ulong local8 = 0
		        brushPos.x = local8
		        brushPos.z = local8

		        [instruction error - managed method being called is null]
		        return brushPos
		    endif
            
		    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		    notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static UnityEngine.Vector2 GridToWorldCoordinate(ProjectM.Terrain.TerrainCoordinate coordinate)
		System.UInt32 uInt32 = coordinate.Y

		if (constant3 != 0)

		    if (constant3 != 0)

		        if (constant3 == 1)
		        endif
                
		    else
		    endif
            

		    if (constant3 == 2)
                goto INSN_181806C74
            endif

		    INSN_181806C74:
		    return uInt32
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static UnityEngine.Vector2 GridToWorldCoordinate(UnityEngine.Vector2 gridCoordinate, ProjectM.Terrain.TerrainCoordinateSystem coordinateSystem)
		System.Int32 local2 = coordinateSystem.value__

		if (coordinateSystem != 0)

		    if (coordinateSystem != 0)

		        if (local2 == 1)
		        endif
                
		    else
		    endif
            

		    if (coordinateSystem == 2)
                goto INSN_181806B93
            endif

		    INSN_181806B93:
		    return 
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BrushUtilities
	static ProjectM.Terrain.TerrainCoordinate ClampToCoord(UnityEngine.Vector2 floatCoordinate, ProjectM.Terrain.TerrainCoordinateSystem coordinateSystem)

		System.UInt32 chunkWidth = ProjectM.Terrain.TerrainCoordinateSystemExtensions.GetChunkWidth()

		System.Int32 int32 = UnityEngine.Mathf.FloorToInt()

		System.Int32 int322 = UnityEngine.Mathf.FloorToInt()
		ulong local8 = 0
		System.UInt32 local9 = chunkWidth - 1
		ulong local10 = 0
		floatCoordinate.x = local10
		floatCoordinate. = local10

		[instruction error - managed method being called is null]
		return floatCoordinate


