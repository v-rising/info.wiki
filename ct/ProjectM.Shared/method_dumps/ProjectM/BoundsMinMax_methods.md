Type: BoundsMinMax


	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	static ProjectM.BoundsMinMax get_Empty()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.float2 get_Center()
		Unity.Mathematics.int2 int2 = this.Max
		System.Int32 local2 = int2.x
		local2 -= constant1
		int2 -= constant1
		System.Single local4 =  * 0.5
		System.Single local5 =  * 0.5
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Void .ctor(System.Int32 minX, System.Int32 minY, System.Int32 maxX, System.Int32 maxY)
		this.Min = minX
		this.Max = maxX
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Void .ctor(Unity.Mathematics.int2 min, Unity.Mathematics.int2 max)
		this.Min = min
		this.Max = max
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Boolean Contains(ProjectM.BoundsMinMax bounds)
		Unity.Mathematics.int2 int2 = this.Max
		  = this.
		System.Int32 int32 = this.Max.y
		System.Boolean local12 = constant4 <= int32
		return local12
		ulong local13 = 0
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Boolean Contains(Unity.Mathematics.int2 tile)
		Unity.Mathematics.int2 int2 = this.Max
		ulong local3 = 0
		  = this.
		System.Boolean local4 = tile <= constant1
		System.Int32 int32 = this.Max.y
		System.Boolean local6 = int32 <= this
		System.Boolean local7 = tile <= int2
		System.Boolean local8 = int32 <= this

		System.Int32 int322 = Unity.Mathematics.math.bitmask()
		System.Boolean local11 = int322 == 3
		return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	static ProjectM.BoundsMinMax Combine(ProjectM.BoundsMinMax bounds1, ProjectM.BoundsMinMax bounds2)
		Unity.Mathematics.int2 int2 = bounds2.Max
		System.Int32 int32 = bounds2.Max.y
		System.Boolean local5 =  < int32
		System.Boolean local7 = "{il2cpp array field il2cppMethodInfo->}" < int32

		if ("{il2cpp array field il2cppMethodInfo->}" != int32)
		else

		    if (local7 != False)

		        if (local7 != False)
		        else
		        endif
                

		        if (local5 != False)
		        endwhile
                
		        goto INSN_1827B158E
                
		    else
		    endif
            
		endif
        
		bounds1.Min = constant14
		return bounds1



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	static ProjectM.BoundsMinMax Intersection(ProjectM.BoundsMinMax bounds1, ProjectM.BoundsMinMax bounds2)
		if ( > bounds1) Unity.Mathematics.int2 local2 = bounds1.Min
		bounds1.Min = constant2
		return bounds1



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Boolean Contains(Unity.Mathematics.float2 worldPosition)

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile()

		System.Boolean boolean = this.Contains(int2) //(int2 tile)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	static System.Boolean Intersects(ProjectM.BoundsMinMax bounds1, ProjectM.BoundsMinMax bounds2)

		if ( > local2)

		    if ( < constant3)

		        if (constant4 > local7)
		            System.Boolean local10 = local8 < constant5
		            return local10
		        endif
                
		        ulong local11 = 0
		        return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Boolean Equals(ProjectM.BoundsMinMax other)

		if (constant2 == local2)

		    if ( == local2)

		        if (this.Max == constant3)
		            System.Boolean local4 =  == constant3
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Boolean Equals(System.Object obj)

		if (obj != 0)

		    if (obj != 0)
		        local3 = obj

		        if (constant10 == local3)

		            if ( == local3)

		                if (this.Max == constant11)
		                    System.Boolean local4 =  == constant11
		                    return local4
		                endif
                        
		                ulong local5 = 0
		                return local5
		            endif
                    

		            System.Boolean boolean = .Equals(obj) //(Object obj)
		            return boolean
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Int32 GetHashCode()
		System.Int64 local2 = constant1 * 0x83B58237
		Unity.Mathematics.int2 int2 = this.Max
		System.Int64 local8 = int2 * 0x83B58237
		Unity.Mathematics.int2 local11 = int2 * int2
		int2 += local2
		local11 += local8
		Unity.Mathematics.int2 local12 = int2 * local11
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	static System.Boolean op_Equality(ProjectM.BoundsMinMax a, ProjectM.BoundsMinMax b)

		if (constant2 == local2)

		    if ( == local2)

		        if (a.Max == constant3)
		            System.Boolean local4 =  == constant3
		            return local4
		        endif
                
		        ulong local5 = 0
		        return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	static System.Boolean op_Inequality(ProjectM.BoundsMinMax a, ProjectM.BoundsMinMax b)

		if (a == local3)

		    if (a == local3)

		        if (constant3 == constant4)
		            System.Boolean local5 = constant3 != constant4
		            return local5
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.int2 GetSize()
		Unity.Mathematics.int2 int2 = this.Max
		System.Int32 local2 = int2.x
		local2 -= constant1
		int2 -= constant1
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Int32 GetTotalTiles()
		Unity.Mathematics.int2 int2 = this.Max
		System.Int32 local2 = int2.x
		local2 -= constant1
		int2 -= constant1
		System.Int32 local4 = local2 * local2
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Boolean IsEmpty()
		Unity.Mathematics.int2 int2 = this.Max
		return True
		System.Int32 int32 = this.Max.y
		System.Boolean local3 =  <= int32
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.String ToString()
		Unity.Mathematics.int2 int2 = this.Max

		System.String string = System.String.Format()
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.int2 GetLocalTileFromLocalIndex(System.Int32 localIndex)
		Unity.Mathematics.int2 int2 = this.Max
		System.Int32 local3 = int2.x
		local3 -= constant1
		int2 -= constant1
		System.Int32 local5 = local3 * local3

		if (localIndex < local5)
		    local5 = localIndex
		    return localIndex
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("localIndex is not within local bounds") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.int2 GetWorldTileFromLocalIndex(System.Int32 localIndex)

		Unity.Mathematics.int2 localTileFromLocalIndex = this.GetLocalTileFromLocalIndex(localIndex) //(Int32 localIndex)
		 += localTileFromLocalIndex
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Int32 GetLocalIndexFromLocalTile(Unity.Mathematics.int2 localTile)
		Unity.Mathematics.int2 int2 = this.Max
		System.Int32 local3 = int2.x
		local3 -= constant1
		int2 -= constant1

		if (localTile < local3)

		    if (localTile < local3)
		        Unity.Mathematics.int2 local5 = localTile * local3
		        local5 += localTile
		        return local5
		    endif
            

		    System.String string = System.String.Format()
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Int32 GetLocalIndexFromWorldTile(Unity.Mathematics.int2 worldTile)

		System.Boolean boolean = this.Contains(worldTile) //(int2 tile)

		if (boolean != False)
		    System.Int32 local4 = worldTile.x
		    local4 -= constant2
		    worldTile -= constant2

		    System.Int32 localIndexFromLocalTile = this.GetLocalIndexFromLocalTile()
		    return localIndexFromLocalTile
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("WorldTile is not within bounds") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	ProjectM.BoundsMinMax Offset(Unity.Mathematics.int2 tileOffset)
		  = tileOffset.
		 += il2cppMethodInfo
		this += il2cppMethodInfo
		this.Min = local3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.AABB ToWorldSpaceAABB(System.Single yCenter, System.Single yHeight)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		Unity.Mathematics.AABB aABB = .ToAABB()
		this.Min = constant5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.AABB ToLocalSpaceAABB(System.Single yCenter, System.Single yHeight)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal()

		Unity.Mathematics.AABB aABB = .ToAABB()
		this.Min = constant5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	Unity.Mathematics.AABB ToAABB(System.Single yCenter, System.Single yHeight, Unity.Mathematics.float2 position)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal()
		System.Single local6 = float2 * 0.5
		System.Single local7 =  * 0.5
		local7 = local6
		this.Min = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	UnityEngine.Bounds ToWorldSpaceBounds(System.Single yCenter, System.Single yHeight)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		UnityEngine.Bounds bounds = .ToBounds()
		this.Min = constant5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	UnityEngine.Bounds ToLocalSpaceBounds(System.Single yCenter, System.Single yHeight)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal()

		UnityEngine.Bounds bounds = .ToBounds()
		this.Min = constant5
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	UnityEngine.Bounds ToBounds(System.Single yCenter, System.Single yHeight, Unity.Mathematics.float2 position)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal()

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z
		System.Single local10 = yHeight * 0.5
		System.Single local11 = single * 0.5
		local11 = local10

		[instruction error - managed method being called is null]
		  = local11.

		[instruction error - managed method being called is null]
		  = local11.
		ulong local14 = 0
		this.Min = local14
		this.Max = local14
		this. = local14

		this..ctor()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	ProjectM.BoundsMinMax Rotate(ProjectM.Tiles.TileRotation tileRotation)
		  = tileRotation.
		 -= constant1
		 -= constant1

		if ( != 0)
		     -= 

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.TileUtility.RotateTilePosition()

		    Unity.Mathematics.int2 int22 = ProjectM.Tiles.TileUtility.RotateTilePosition()
		    System.Int32 local6 = int2.x
		    if (int2 >= int22) System.Int32 local7 = int22.x
		    System.Int32 local8 = int2.x
		    if (int2 >= int22) System.Int32 local9 = int22.x
		    if (int2 <= int22) System.Int32 local10 = int22.x
		    if (int2 <= int22) System.Int32 local11 = int22.x
		    System.Int32 local12 = local10 + 1
		    local9 += local12
		else
		endif
        
		this.Min = constant3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	ProjectM.BoundsMinMax Rotate(ProjectM.Tiles.TileRotation tileRotation, ProjectM.TilePivotSettings tilePivotSettings)
		  = tileRotation.
		il2cppMethodInfo -= constant1
		 -= constant1

		if (il2cppMethodInfo != 0)
		    il2cppMethodInfo -= il2cppMethodInfo

		    ProjectM.Tiles.TileUtility.RotateTilePosition()

		    ProjectM.Tiles.TileUtility.RotateTilePosition()
		    il2cppMethodInfo += il2cppMethodInfo
		else
		endif
        
		this.Min = constant3
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	ProjectM.BoundsMinMax Transform(Unity.Mathematics.float4x4& transformationMatrix)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToLocal()

		Unity.Mathematics.AABB aABB = .ToAABB()

		Unity.Mathematics.AABB aABB2 = Unity.Mathematics.AABB.Transform()

		Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.LocalToTile()

		Unity.Mathematics.float3 size = .Size
		ulong local15 = 0

		Unity.Mathematics.int2 int22 = ProjectM.Tiles.SpaceConversion.LocalToTile()
		int22 -= local15
		System.Int32 local18 = int22.x
		System.Int32 local19 = int22.x
		local19 -= local15
		System.Int32 local20 = int2.x
		local20 -= local18
		local20 += int22
		int2 -= local19
		local19 += int22
		this.Min = constant4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.BoundsMinMax
	System.Void LogIfUnreasonable(ProjectM.BoundsCheckSource source, System.Int32 guidHash)
		System.Int32 local3 = source.value__
		Unity.Mathematics.int2 int2 = this.Max
		System.Boolean local6 = constant9 > int2
		System.Boolean local7 = constant9 > int2

		if ("BoundsMinMax.LogIfUnreasonable (ID {0}) - Bounds was negative. Min: {1},{2} Max: {3},{4}, attached prefab GUID: {5}" == 0)
		    int2 -= constant9
		    int2 -= constant9

		    if ("BoundsMinMax.LogIfUnreasonable (ID {0}) - Bounds was negative. Min: {1},{2} Max: {3},{4}, attached prefab GUID: {5}" > 640)
		        System.Int64 local8 = 8
		        System.Object[] local9 = new System.Object[8]

		        if (local10 != 0)

		            if (local10 == 0)
                        goto INSN_1827B26BC
                    endif
		        endif
                
		        local9[0] = local10

		        if (local11 == 0)
                    goto INSN_1827B1F91
                endif

		        if (local11 == 0)
                    goto INSN_1827B26DC
                endif

		        INSN_1827B1F91:
		        local9[1] = local11

		        if (local12 == 0)
                    goto INSN_1827B1FE1
                endif

		        if (local12 == 0)
                    goto INSN_1827B26FC
                endif

		        INSN_1827B1FE1:
		        local9[2] = local12

		        if (local13 == 0)
                    goto INSN_1827B2030
                endif

		        if (local13 == 0)
                    goto INSN_1827B271C
                endif

		        INSN_1827B2030:
		        local9[3] = local13
		          = this.

		        if (local14 == 0)
                    goto INSN_1827B2080
                endif

		        if (local14 == 0)
                    goto INSN_1827B273C
                endif

		        INSN_1827B2080:
		        local9[4] = local14

		        if (local16 == 0)
                    goto INSN_1827B20D0
                endif

		        if (local16 == 0)
                    goto INSN_1827B275C
                endif

		        INSN_1827B20D0:
		        local9[5] = local16

		        if (local18 == 0)
                    goto INSN_1827B2120
                endif

		        if (local18 == 0)
                    goto INSN_1827B277C
                endif

		        INSN_1827B2120:
		        local9[6] = local18

		        if (local19 == 0)
                    goto INSN_1827B216D
                endif

		        if (local19 == 0)
                    goto INSN_1827B279C
                endif

		        INSN_1827B216D:
		        local9[7] = local19

		        System.String string = System.String.Format("BoundsMinMax.LogIfUnreasonable (ID {0}) - Bounds was larger than two chunks. Size: {1},{2} Min: {3},{4} Max: {5},{6}, attached prefab GUID: {7}", local9) //(String format, Object[] args)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    return
		    System.Int64 local23 = 8
		    System.Object[] local24 = new System.Object[8]

		    if (local25 == 0)
                goto INSN_1827B222E
            endif

		    if (local25 == 0)
                goto INSN_1827B27C2
            endif

		    INSN_1827B222E:
		    local24[0] = local25

		    if (local26 == 0)
                goto INSN_1827B227A
            endif

		    if (local26 == 0)
                goto INSN_1827B27E2
            endif

		    INSN_1827B227A:
		    local24[1] = local26

		    if (local27 == 0)
                goto INSN_1827B22CA
            endif

		    if (local27 == 0)
                goto INSN_1827B2802
            endif

		    INSN_1827B22CA:
		    local24[2] = local27

		    if (local28 == 0)
                goto INSN_1827B2319
            endif

		    if (local28 == 0)
                goto INSN_1827B2822
            endif

		    INSN_1827B2319:
		    local24[3] = local28
		      = this.

		    if (local29 == 0)
                goto INSN_1827B2369
            endif

		    if (local29 == 0)
                goto INSN_1827B2842
            endif

		    INSN_1827B2369:
		    local24[4] = local29

		    if (local31 == 0)
                goto INSN_1827B23B9
            endif

		    if (local31 == 0)
                goto INSN_1827B2862
            endif

		    INSN_1827B23B9:
		    local24[5] = local31

		    if (local33 == 0)
                goto INSN_1827B2409
            endif

		    if (local33 == 0)
                goto INSN_1827B2882
            endif

		    INSN_1827B2409:
		    local24[6] = local33

		    if (local34 == 0)
                goto INSN_1827B2456
            endif

		    if (local34 == 0)
                goto INSN_1827B28A2
            endif

		    INSN_1827B2456:
		    local24[7] = local34
		else
		    System.Int64 local35 = 6
		    System.Object[] local36 = new System.Object[6]

		    if (local37 != 0)

		        if (local37 == 0)
                    goto INSN_1827B28C8
                endif
		    endif
            
		    local36[0] = local37

		    if (local38 == 0)
                goto INSN_1827B251E
            endif

		    if (local38 == 0)
                goto INSN_1827B28E8
            endif

		    INSN_1827B251E:
		    local36[1] = local38
		      = this.

		    if (local39 == 0)
                goto INSN_1827B256E
            endif

		    if (local39 == 0)
                goto INSN_1827B2908
            endif

		    INSN_1827B256E:
		    local36[2] = local39

		    if (local41 == 0)
                goto INSN_1827B25BE
            endif

		    if (local41 == 0)
                goto INSN_1827B2928
            endif

		    INSN_1827B25BE:
		    local36[3] = local41

		    if (local43 == 0)
                goto INSN_1827B260E
            endif

		    if (local43 == 0)
                goto INSN_1827B2948
            endif

		    INSN_1827B260E:
		    local36[4] = local43

		    if (local44 == 0)
                goto INSN_1827B265B
            endif

		    if (local44 == 0)
                goto INSN_1827B2968
            endif

		    INSN_1827B265B:
		    local36[5] = local44
		endif
        

		System.String string2 = System.String.Format("BoundsMinMax.LogIfUnreasonable (ID {0}) - Bounds was negative. Min: {1},{2} Max: {3},{4}, attached prefab GUID: {5}", local36) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string2) //(Object message)
		throw new System.NullReferenceException()

		INSN_1827B26BC:

		INSN_1827B26DC:

		INSN_1827B26FC:

		INSN_1827B271C:

		INSN_1827B273C:

		INSN_1827B275C:

		INSN_1827B277C:

		INSN_1827B279C:

		INSN_1827B27C2:

		INSN_1827B27E2:

		INSN_1827B2802:

		INSN_1827B2822:

		INSN_1827B2842:

		INSN_1827B2862:

		INSN_1827B2882:

		INSN_1827B28A2:

		INSN_1827B28C8:

		INSN_1827B28E8:

		INSN_1827B2908:

		INSN_1827B2928:

		INSN_1827B2948:

		INSN_1827B2968:


