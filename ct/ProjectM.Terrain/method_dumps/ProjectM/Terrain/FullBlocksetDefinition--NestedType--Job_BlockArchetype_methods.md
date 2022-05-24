Type: Job_BlockArchetype


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	ProjectM.Terrain.CornerCaseType get_CornerCaseType()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType1()
		this.CaseArchetype = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType2()
		this.CaseArchetype = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType3()
		this.CaseArchetype = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType4()
		this.CaseArchetype = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	System.Boolean IsValid()
		ProjectM.Terrain.CornerCase cornerCase = this.CornerCase

		ProjectM.Terrain.CornerCaseType cornerCaseType = ProjectM.Terrain.CornerCaseExtensions.ToCornerCaseType(cornerCase) //(CornerCase cornerCase)

		if (cornerCaseType == constant1)

		    System.Boolean isValid = this.IsValid()
		    return isValid
		endif
        
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	System.Boolean Equals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype other)
		  = other.
		  = other.
		  = other.
		  = other.
		  = other.
		  = other.
		  = other.
		  = other.
		  = other.
		  = other.

		if (this.CornerCase == constant3)
		      = other.
		      = other.
		      = other.
		      = other.
		      = other.
		      = other.
		      = other.
		      = other.
		      = other.
		      = other.

		    System.Boolean boolean = this.Equals()
		    return boolean
		endif
        
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	System.Boolean Equals(System.Object obj)
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	System.Int32 GetHashCode()

		System.Int32 hashCode = this.GetHashCode()
		hashCode += 527
		System.Int64 local3 = hashCode * 31
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel> CalculateValidCornerConfigurations(System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.BlocksetTileType> tileTypes, Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local2 = 0

		..ctor()

		if (local2 != 0)
		      = local2.

		    if ( <= )
                goto INSN_182B1B232
            endif
		endwhile
        
		goto INSN_182B1B28E
        

		if (local2 == 0)
            goto INSN_182B1B1FE
        endif

		INSN_182B1B1FE:

		if (local7 != 0)
            goto INSN_182B1B294
        endif
		return constant19
		throw new System.NullReferenceException()

		INSN_182B1B232:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel job_BlocksetTileWithLevel = ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel.Create()
		throw new System.NullReferenceException()

		INSN_182B1B28E:
		throw new System.NullReferenceException()

		INSN_182B1B294:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static System.Void CalculateBlockArchetypes(Unity.Collections.NativeHashMap`2<ProjectM.Terrain.BlockCornerConfiguration,ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel> validConfigurations, Unity.Collections.NativeArray`1<ProjectM.Terrain.BlockGroup> allBlockGroups, ProjectM.Terrain.FullBlocksetDefinition/Job_PersistantBlockPrefab& terrainBlock, Unity.Collections.NativeHashSet`1<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetypeWithRotation> out_BlockArchetypes)
		ProjectM.Terrain.BlockGroup subType = terrainBlock.Corner1.SubType
		ulong local11 = 0
		System.Int32 2 = 2

		..ctor()

		if (constant20 > 0)

		    if (constant25 != subType)

		        .Add()
		    endif
            

		    if (constant25 == subType)
		    endif
            
		    ProjectM.Terrain.BlockGroup subType2 = terrainBlock.Corner2.SubType
		    ulong local14 = 0
		    System.Int32 2 = 2

		    ..ctor()

		    if (constant33 <= 0)
                goto INSN_182B1A76F
            endif

		    if (constant38 == subType2)
                goto INSN_182B1A765
            endif

		    .Add()

		    INSN_182B1A765:

		    if (constant38 != subType2)
                goto INSN_182B1A740
            endif

		    INSN_182B1A76F:
		    ProjectM.Terrain.BlockGroup subType3 = terrainBlock.Corner3.SubType
		    ulong local17 = 0
		    System.Int32 2 = 2

		    ..ctor()

		    if (constant46 <= 0)
                goto INSN_182B1A811
            endif

		    if (constant51 == subType3)
                goto INSN_182B1A807
            endif

		    .Add()

		    INSN_182B1A807:

		    if (constant51 != subType3)
                goto INSN_182B1A7E2
            endif

		    INSN_182B1A811:
		    ProjectM.Terrain.BlockGroup subType4 = terrainBlock.Corner4.SubType
		    ulong local20 = 0
		    System.Int32 2 = 2

		    ..ctor()

		    if (constant59 <= 0)
                goto INSN_182B1A8BF
            endif

		    if (constant64 == subType4)
                goto INSN_182B1A8B5
            endif

		    .Add()

		    INSN_182B1A8B5:

		    if (constant64 != subType4)
                goto INSN_182B1A890
            endif

		    INSN_182B1A8BF:
		    ulong local21 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_182B1AE5D
            endif

		    ProjectM.Terrain.BlockGroup item = .Item
		    ulong local24 = 0

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_182B1ADDB
            endif

		    ProjectM.Terrain.BlockGroup item2 = .Item
		    ulong local27 = 0

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_182B1ADBD
            endif

		    ProjectM.Terrain.BlockGroup item3 = .Item
		    ulong local30 = 0

		    System.Int32 length4 = .Length

		    if (length4 <= 0)
                goto INSN_182B1AD96
            endif

		    ProjectM.Terrain.BlockGroup item4 = .Item
		    System.Int32 level = terrainBlock.Corner4.Level

		    System.Boolean boolean = validConfigurations.TryGetValue()

		    if (boolean == False)
                goto INSN_182B1AD75
            endif

		    System.Boolean boolean2 = validConfigurations.TryGetValue()

		    if (boolean2 == False)
                goto INSN_182B1AD75
            endif

		    System.Boolean boolean3 = validConfigurations.TryGetValue()

		    if (boolean3 == False)
                goto INSN_182B1AD75
            endif

		    System.Boolean boolean4 = validConfigurations.TryGetValue()

		    if (boolean4 == False)
                goto INSN_182B1AD75
            endif

		    ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype.CalculateBlockArchetype()
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.
		      = boolean4.

		    INSN_182B1AD75:
		    local30 += 1

		    System.Int32 length5 = .Length

		    INSN_182B1AD96:
		    item3 += 1

		    System.Int32 length6 = .Length

		    INSN_182B1ADBD:
		    local24 += 1

		    System.Int32 length7 = .Length

		    INSN_182B1ADDB:
		    local21 += 1

		    System.Int32 length8 = .Length

		    INSN_182B1AE5D:

		    .Dispose()

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static Unity.Collections.NativeList`1<ProjectM.Terrain.BlockGroup> GetSetFlags(ProjectM.Terrain.BlockGroup blockGroupFlags, Unity.Collections.NativeArray`1<ProjectM.Terrain.BlockGroup> allBlockGroups, Unity.Collections.Allocator allocator)
		System.Void* local3 = allBlockGroups.m_Buffer
		  = allocator.
		ulong local4 = 0

		..ctor()

		if ( > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (local3 != local4)

		        .Add(local4) //(T& value)
		    endif
            
		     += 4

		    if (local3 == local4)
		    endif
            
		    blockGroupFlags.value__ = local4
		    return blockGroupFlags



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static System.Void CalculateBlockArchetype(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel c1, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel c2, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel c3, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel c4, ProjectM.Terrain.OrthogonalRotation baseRotation, ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype& blockArchetype, ProjectM.Terrain.OrthogonalRotation& blockRotation)
		ulong local7 = 0

		if ( != local7)

		    if ( != local7)

		        if ( != local7)

		            if ( != local7)
		                System.Int32 4 = 4
		                System.Int32 2 = 2

		                ..ctor(4, 2) //(Int32 capacity, Allocator allocator)
		                  = c1.

		                System.Boolean local9 = .Add()
		                  = c2.

		                System.Boolean local11 = .Add()
		                  = c3.

		                System.Boolean local13 = .Add()
		                  = c4.

		                System.Boolean local15 = .Add()

		                System.Int32 local16 = .Count()

		                Unity.Collections.NativeArray`1<T> local17 = .ToNativeArray()

		                Unity.Collections.NativeSortExtension.Sort<ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel>()

		                if (Sort > 0)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static System.Boolean IsRotationVariantOf(ProjectM.Terrain.CornerCase cornerCase, ProjectM.Terrain.BlockCorners cornerValues, ProjectM.Terrain.OrthogonalRotation baseRotation, ProjectM.Terrain.OrthogonalRotation& meshRotation)
		System.Int32 local4 = baseRotation.value__
		System.Int32 local5 = cornerCase.value__

		System.Boolean boolean = ProjectM.Terrain.CornerCaseExtensions.TryGetCornerValueArchetype()

		if (boolean != False)
		    ulong local9 = 0
		    ulong local10 = 0

		    System.Boolean boolean2 = ProjectM.Terrain.BlockCorners.op_Equality()

		    if (boolean2 != False)
                goto INSN_182B1B804
            endif

		    ProjectM.Terrain.BlockCorners blockCorners = .RotateClockwise()
		    local9 += 90
		    local10 += 1
		     += local9
		    System.UInt64 local16 = (System.UInt64) local9 / 360
		    local16 += local16
		    System.Int64 local17 = local16 * 360
		    local9 -= local17
		endif
        
		ulong local18 = 0
		return local18

		INSN_182B1B804:
		local5 += constant16
		 += local5
		System.UInt64 local20 = (System.UInt64) local5 / 360
		local20 += local20
		System.Int64 local21 = local20 * 360
		local5 -= local21
		meshRotation.value__ = local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static System.Collections.Generic.Dictionary`2<ProjectM.Terrain.BlockCornerConfiguration,ProjectM.Terrain.BlocksetTileWithLevel> CalculateValidCornerConfigurations(System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.BlocksetTileType> tileTypes)
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<ProjectM.Terrain.BlockCornerConfiguration,ProjectM.Terrain.BlocksetTileWithLevel> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Terrain.BlockCornerConfiguration,ProjectM.Terrain.BlocksetTileWithLevel>()

		dictionary..ctor()

		if (dictionary == 0)
            goto INSN_182B1B039
        endif
		  = dictionary.
		endwhile
    
		goto INSN_182B1B09C
    

		[instruction error - managed method being called is null]
		System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = dictionary.values
		  = dictionary.

		dictionary.set_Item()
		 += 1
		endwhile

		goto INSN_182B1B091


		if (dictionary == 0)
    goto INSN_182B1B077
endif

		INSN_182B1B077:

		if (local10 != 0)
    goto INSN_182B1B0A2
endif
		return dictionary
		throw new System.NullReferenceException()

		INSN_182B1B091:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182B1B09C:
		throw new System.NullReferenceException()

		INSN_182B1B0A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static System.Collections.Generic.List`1<ProjectM.Terrain.BlockGroup> GetSetFlags(ProjectM.Terrain.BlockGroup blockGroupFlags)
		System.Int32 local1 = blockGroupFlags.value__
		System.Collections.Generic.List`1<ProjectM.Terrain.BlockGroup> list = new System.Collections.Generic.List`1<ProjectM.Terrain.BlockGroup>()

		list..ctor()
		ulong local3 = 0
		ProjectM.Terrain.BlockGroup[] _AllBlockGroups = ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype._AllBlockGroups
		System.Int32 length = _AllBlockGroups.Length

		if (local3 < length)
		    ProjectM.Terrain.BlockGroup blockGroup = _AllBlockGroups[local3]

		    if (local1 != blockGroup)

		        list.Add(blockGroup) //(T item)
		    endif
            
		    local3 += 1
		endif
        
		return list
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
	static System.Void .cctor()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BlockGroup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		System.Collections.Generic.IEnumerable`1<ProjectM.Terrain.BlockGroup> iEnumerable = System.Linq.Enumerable.Cast<ProjectM.Terrain.BlockGroup>(values) //(IEnumerable source)

		ProjectM.Terrain.BlockGroup[] blockGroupArray = System.Linq.Enumerable.ToArray<ProjectM.Terrain.BlockGroup>(iEnumerable) //(IEnumerable`1 source)
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype._AllBlockGroups = blockGroupArray


