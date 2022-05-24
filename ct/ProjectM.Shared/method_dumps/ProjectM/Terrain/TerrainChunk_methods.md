Type: TerrainChunk


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static ProjectM.Terrain.TerrainChunk get_MiddleOfTheWorld()
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Int32 get_X()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Int32 get_Y()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Void .ctor(System.Int32 x, System.Int32 y)
		this.ChunkCoordinate = x
		this. = y
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Void .ctor(Unity.Mathematics.int2 xy)
		this.ChunkCoordinate = xy
		this. = xy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.int2 GetTileOffset()
		  = this.
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.int2 GetBlockOffset()
		  = this.
		il2cppMethodInfo += il2cppMethodInfo
		this += this
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.float2 GetWorldOffset()
		System.Single local1 =  * 160
		System.Single local2 =  * 160
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.float2 GetWorldCenter()
		ulong local1 = 0
		ulong local2 = 0
		System.Single local3 = local1 * 160
		System.Single local4 = local2 * 160
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Int32 GetHashCode()
		System.Int64 local1 = constant1 * 0x83B58237
		System.UInt64 local7 = local5 * local2
		local1 += 2849577407
		local1 += local1
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)
		            System.Boolean local4 =  == local3
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Boolean IsWithinWorldLimit()
		ulong local1 = 0

		if (constant1 == 0)

		    if (local2 == 0)
		        System.Boolean local4 = constant1 <= 40
		        System.Boolean local5 = constant1 <= 40
		        System.Boolean local6 = 1 == 0
		        return local6
		        System.Boolean local7 = local1 == 0
		        return local7
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Boolean Equals(Unity.Mathematics.int2 other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 =  == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Boolean Equals(ProjectM.Terrain.TerrainChunk other)

		if (constant1 != other)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 =  == other
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static ProjectM.Terrain.TerrainChunk FromPosition(Unity.Mathematics.float3 worldPos)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		System.Single local4 =  / 320
		System.Single local5 =  / 320
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static ProjectM.Terrain.TerrainChunk FromPosition(Unity.Mathematics.float2 worldPos)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(worldPos) //(float2 pos)
		System.Single local3 =  / 320
		System.Single local4 =  / 320
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static ProjectM.Terrain.TerrainChunk FromWorldTile(Unity.Mathematics.int2 worldTile)
		System.Single local1 =  / 320
		System.Single local2 =  / 320
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.int2 GetRelativeTileCoordinate(Unity.Mathematics.float3 worldPos)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		  = this.
		System.Int32 local6 = int2.x
		local6 -= il2cppMethodInfo
		int2 -= il2cppMethodInfo
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.int2 GetRelativeTileCoordinate(Unity.Mathematics.float2 worldPos)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		  = this.
		System.Int32 local5 = int2.x
		local5 -= il2cppMethodInfo
		int2 -= il2cppMethodInfo
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.int2 GetRelativeTileCoordinate(Unity.Mathematics.float3 worldPos, System.Boolean& insideChunk)
		ulong local4 = 0

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		ulong local6 = 0
		  = this.
		System.Int32 local7 = int2.x
		local7 -= insideChunk
		int2 -= insideChunk

		if (local7 < 320)
		    System.Boolean local8 = local7 < 320
		endif
        
		insideChunk.m_value = local6
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static Unity.Mathematics.int2 GetLocalTileCoordinate(Unity.Mathematics.float3 worldPos)
		System.Single single = worldPos.z

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()
		ulong local4 = 0
		System.Single single2 = worldPos.z

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()
		System.Int32 local8 = int2.x
		local8 -= 
		int2 -= local7
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	ProjectM.BoundsMinMax GetBounds()
		this += local1
		this.ChunkCoordinate = this
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.AABB GetAABB()
		System.Single local2 =  * 160
		System.Single local3 =  * 160
		this.ChunkCoordinate = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	ProjectM.Terrain.TerrainChunkShared ToShared()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static System.Void GetIntersectingChunks(ProjectM.BoundsMinMax worldBounds, Unity.Collections.NativeList`1<ProjectM.Terrain.TerrainChunk/Intersection> intersections)
		ulong local3 = 0
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		System.UInt64 local7 = (System.UInt64) "Extreme Bounds Received? Bounds Min: {0},{1}, Max: {2},{3}. ChunkCount: {4},{5}" / 320
		local6 += local6
		local7 += local7
		ulong local8 = 0
		System.Single local9 =  / 320
		System.Single local10 =  / 320

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.ceil()
		 -= local6
		 -= float2
		System.Int32 local13 = local8 * local3

		intersections.ResizeUninitialized(local13) //(Int32 length)

		if (local3 > 0)

		    while ( > 0)
		        System.Int32 0 = 0
		        worldBounds += intersections

		        intersections.ResizeUninitialized()

		        intersections.set_Item()
		        local3 += 1

		        while ( == 0)
		            worldBounds += 
		            local3 += 1
		            local6 -= 
		        endwhile
                
		        goto INSN_183705DB2
                
		        return
		        System.Int64 local16 = 6
		        System.Object[] local17 = new System.Object[6]
		        local17[0] = local18
		        local17[1] = local19
		        local17[2] = local20
		        local17[3] = local21
		        local17[4] = local22
		        local17[5] = local23
		        System.Int64 local24 = 6
		        System.Object[] local25 = new System.Object[6]

		        if (local26 == 0)
                    goto INSN_183705FF9
                endif

		        if (local26 == 0)
                    goto INSN_18370627B
                endif

		        INSN_183705FF9:
		        local25[0] = local26

		        if (local27 == 0)
                    goto INSN_183706054
                endif

		        if (local27 == 0)
                    goto INSN_18370629B
                endif

		        INSN_183706054:
		        local25[1] = local27

		        if (local28 == 0)
                    goto INSN_1837060AC
                endif

		        if (local28 == 0)
                    goto INSN_1837062BB
                endif

		        INSN_1837060AC:
		        local25[2] = local28

		        if (local29 == 0)
                    goto INSN_183706107
                endif

		        if (local29 == 0)
                    goto INSN_1837062DB
                endif

		        INSN_183706107:
		        local25[3] = local29

		        if (local30 == 0)
                    goto INSN_183706154
                endif

		        if (local30 == 0)
                    goto INSN_1837062FB
                endif

		        INSN_183706154:
		        local25[4] = local30

		        if (local31 == 0)
                    goto INSN_1837061A3
                endif

		        if (local31 == 0)
                    goto INSN_18370631B
                endif

		        INSN_1837061A3:
		        local25[5] = local31

		        System.String string = System.String.Format("Negative Bounds Received? Bounds Min: {0},{1}, Max: {2},{3}. ChunkCount: {4},{5}", local25) //(String format, Object[] args)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        ulong local35 = 0

		        local3.ResizeUninitialized(local35) //(Int32 length)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> GetIntersectingChunks(ProjectM.BoundsMinMax worldBounds, Unity.Collections.Allocator allocator)
		//Looks like there should be an integer division here but the divisor couldn't be resolved.
		System.UInt64 local6 = (System.UInt64) "Extreme Bounds Received? Bounds Min: {0},{1}, Max: {2},{3}. ChunkCount: {4},{5}" / 320
		local5 += local5
		local6 += local6
		ulong local7 = 0
		System.Single local8 =  / 320
		System.Single local9 =  / 320

		Unity.Mathematics.float2 float2 = Unity.Mathematics.math.ceil()
		 -= local5
		 -= local5
		System.Int32 local12 = local7 * local11

		..ctor()
		ulong local15 = 0

		if (local11 > 0)
		    ulong local16 = 0
		    ulong local17 = 0

		    if ( > 0)
		        System.Int32 0 = 0
		        System.Int32 0 = 0
		         += local18

		        ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Intersection()
		        local17 += 1
		         += 320
		    endif
            
		    local16 += 
		    local15 += 1
		endif
        
		System.Int64 local21 = 6
		System.Object[] local22 = new System.Object[6]
		local22[0] = local23
		local22[1] = local24
		local22[2] = local25
		local22[3] = local26
		local22[4] = local27
		local22[5] = local28
		System.Int64 local29 = 6
		System.Object[] local30 = new System.Object[6]

		if (local31 == 0)
            goto INSN_18370684D
        endif

		if (local31 == 0)
            goto INSN_183706B0C
        endif

		INSN_18370684D:
		local30[0] = local31

		if (local32 == 0)
            goto INSN_1837068A8
        endif

		if (local32 == 0)
            goto INSN_183706B2C
        endif

		INSN_1837068A8:
		local30[1] = local32

		if (local33 == 0)
            goto INSN_1837068FE
        endif

		if (local33 == 0)
            goto INSN_183706B4C
        endif

		INSN_1837068FE:
		local30[2] = local33

		if (local34 == 0)
            goto INSN_18370695B
        endif

		if (local34 == 0)
            goto INSN_183706B6C
        endif

		INSN_18370695B:
		local30[3] = local34

		if (local35 == 0)
            goto INSN_1837069AA
        endif

		if (local35 == 0)
            goto INSN_183706B8C
        endif

		INSN_1837069AA:
		local30[4] = local35

		if (local36 == 0)
            goto INSN_1837069F9
        endif

		if (local36 == 0)
            goto INSN_183706BAC
        endif

		INSN_1837069F9:
		local30[5] = local36

		System.String string = System.String.Format("Negative Bounds Received? Bounds Min: {0},{1}, Max: {2},{3}. ChunkCount: {4},{5}", local30) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)

		string..ctor()
		worldBounds.Min = constant75
		return worldBounds
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static System.Void GetChunkTilesWithinWorldBounds(ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Entities.BufferFromEntity`1<T> getTiles, ProjectM.BoundsMinMax worldBounds, T invalidDefaultValue, Unity.Collections.NativeArray`1<T> result)
		ulong local6 = 0

		Unity.Mathematics.int2 size = worldBounds.GetSize()
		Unity.Mathematics.int2 local9 = size * size

		if (worldBounds == local9)
		    System.Int32 15 = 15
		    ulong local11 = 0

		    worldBounds.LogIfUnreasonable(15, local11) //(BoundsCheckSource source, Int32 guidHash)
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunk/Intersection> intersectingChunks = ProjectM.Terrain.TerrainChunk.GetIntersectingChunks()

		    if (intersectingChunks > 0)

		        ProjectM.BoundsMinMax chunkBounds = local6.GetChunkBounds()
		        ulong local17 = 0

		        [instruction error - managed method being called is null]

		        ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create(local6, local17) //(TerrainChunk coordinate, ChunkSceneType sceneType)

		        System.Boolean boolean = terrainChunks.TryGetChunk(local17, local6) //(ChunkSceneId chunkSceneId, Entity& terrainChunkEntity)

		        if (boolean != False)
                    goto INSN_18230F55C
                endif

		        if (local18 < constant17)

		            if (local18 < constant17)
		                local18 += 1
		                local18 += chunkBounds
		                 -= local26
		                 -= local26
		                System.UInt64 local28 = local25 * size
		                local28 += 
		                getTiles.m_EntityComponentStore = invalidDefaultValue
		            endif
                    
		            local18 += 1
		        endif
                
		        local6 += 1
		        local6 += 24
		    endif
            
		    throw new System.MissingMethodException()

		    INSN_18230F55C:
		    System.String _helpURL = local29._helpURL
		      = _helpURL.

		    Unity.Entities.DynamicBuffer`1<T> item = worldBounds.Item

		    if (local13 >= constant22)
                goto INSN_18230F684
            endif

		    while (local13 < constant22)
		        System.Int32 0 = 0
		        local13 += local6
		         -= local34
		        local32 -= local34

		        System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex()
		          = .
		          = .

		        [instruction error - managed method being called is null]
		        System.Int32 local36 = size.x
		        System.Int32 local37 = local36 * local32
		        local13 += 1
		        local37 += 0
		        local13 += 1
		    endwhile
            
		    goto INSN_18230F66D
            

		    INSN_18230F684:
		endif
        
		Unity.Mathematics.int2 local39 = size * size

		System.String string = System.String.Format("Invalid result array! result length {0} did not match expected length {1}", local38, local38) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	Unity.Mathematics.float4x4 GetWorldTransformMatrix(ProjectM.Terrain.OrthogonalRotation rotation, System.Boolean includeWorldOffset)

		if (il2cppMethodInfo != 0)
		    System.Single local3 =  * 160
		    System.Single local4 =  * 160
		else
		endif
        

		Unity.Mathematics.float4x4 worldTransformMatrix = ProjectM.Terrain.TerrainChunk.GetWorldTransformMatrix()
		Unity.Mathematics.float4 float4 = worldTransformMatrix.c1
		this.ChunkCoordinate = constant3
		Unity.Mathematics.float4 float42 = worldTransformMatrix.c2
		this. = float4
		Unity.Mathematics.float4 float43 = worldTransformMatrix.c3
		this. = float42
		this. = float43
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static Unity.Mathematics.float4x4 GetWorldTransformMatrix(ProjectM.Terrain.OrthogonalRotation rotation, Unity.Mathematics.float2 additionalWorldOffset)
		System.Single local2 = additionalWorldOffset.x

		System.Single single = ProjectM.Tiles.SpaceConversion.TileToLocal(320) //(Int32 value)
		System.Single local5 =  / 180
		System.Single local6 = local5 * 3.1415927
		Unity.Mathematics.float4x4 identity = Unity.Mathematics.float4x4.identity
		  = .
		  = .
		  = .

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.mul()
		  = .
		ulong local19 = 0

		Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float4 = float4x42.c1

		Unity.Mathematics.float4x4 float4x43 = Unity.Mathematics.math.mul()
		Unity.Mathematics.float4 float42 = float4x43.c2
		Unity.Mathematics.float4 float43 = float4x43.c3

		Unity.Mathematics.float4x4 float4x44 = Unity.Mathematics.math.mul()
		Unity.Mathematics.quaternion identity2 = Unity.Mathematics.quaternion.identity

		Unity.Mathematics.float4x4 float4x45 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float44 = float4x45.c1

		Unity.Mathematics.float4x4 float4x46 = Unity.Mathematics.math.mul()
		Unity.Mathematics.float4 float45 = float4x46.c1
		Unity.Mathematics.float4 float46 = float4x46.c2
		Unity.Mathematics.float4 float47 = float4x46.c3
		rotation.value__ = constant69
		rotation. = float45
		rotation. = float46
		rotation. = float47
		return rotation



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.String ToString()
		  = this.

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static System.Boolean op_Equality(ProjectM.Terrain.TerrainChunk a, ProjectM.Terrain.TerrainChunk b)

		if (a != b)
		    ulong local2 = 0
		    return local2
		endif
        
		System.Boolean local3 = a == b
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static System.Boolean op_Inequality(ProjectM.Terrain.TerrainChunk a, ProjectM.Terrain.TerrainChunk b)

		if (a != b)
		    return True
		endif
        
		System.Boolean local2 = a != b
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	static System.Boolean TryParse(System.String value, ProjectM.Terrain.TerrainChunk& result)

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace(value) //(String value)

		if (isNullOrWhiteSpace == False)
		    System.Char[] local4 = new System.Char[1]
		    local4[0] = 44

		    System.String[] stringArray = value.Split(local4) //(Char[] separator)

		    if (stringArray.Length == 2)
		        System.String local7 = stringArray[0]

		        System.Boolean boolean = System.Int32.TryParse()

		        if (boolean != False)
		            System.String local10 = stringArray[1]

		            System.Boolean boolean2 = System.Int32.TryParse()

		            if (boolean2 != False)
		                return True
		            endif
                    
		            ulong local13 = 0
		            result.ChunkCoordinate = local13
		            return local13
		            throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunk
	System.Int32 CompareTo(ProjectM.Terrain.TerrainChunk other)
		  = this.

		System.Int32 int32 = .CompareTo()
		return int32


