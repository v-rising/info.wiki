Type: Job_BlockCaseArchetype


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	ProjectM.Terrain.CornerCaseType get_CornerCaseType()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType1()
		this._CornerCaseType = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType2()
		this._CornerCaseType = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType3()
		this._CornerCaseType = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel get_TileType4()
		this._CornerCaseType = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	static ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype Create(ProjectM.Terrain.CornerCaseType cornerCaseType, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType1, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType2, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType3, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType4)
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileType local5 = tileType1.TileType
		ProjectM.AssetGuid local8 = local5.AssetGUID
		  = tileType3.
		  = tileType2.

		cornerCaseType..ctor()
		return cornerCaseType



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Void .ctor(ProjectM.Terrain.CornerCaseType cornerCaseType, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType1, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType2, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType3, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType4)
		System.Int32 local6 = cornerCaseType.value__
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		if ( != 0)

		    .Add()
		endif
        

		if ( == 0)
            goto INSN_1811EB4E4
        endif

		.Add()

		INSN_1811EB4E4:

		if ( == 0)
            goto INSN_1811EB4FE
        endif

		.Add()

		INSN_1811EB4FE:

		if ( == 0)
            goto INSN_1811EB518
        endif

		.Add()

		INSN_1811EB518:

		Unity.Collections.NativeSortExtension.Sort<ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1811EB56A
        endif

		T item = .Item
		  = .

		INSN_1811EB56A:
		this._TileType1 = constant24
		this. = 

		System.Int32 length2 = .Length

		if (length2 <= 1)
            goto INSN_1811EB5D7
        endif

		T item2 = .Item
		  = .

		INSN_1811EB5D7:
		this._TileType2 = constant29
		this. = 

		System.Int32 length3 = .Length

		if (length3 <= 2)
            goto INSN_1811EB644
        endif

		T item3 = .Item
		  = .

		INSN_1811EB644:
		this._TileType3 = constant34
		this. = 

		System.Int32 length4 = .Length

		if (length4 <= 3)
            goto INSN_1811EB6B1
        endif

		T item4 = .Item
		  = .

		INSN_1811EB6B1:
		ulong local20 = 0
		this._TileType4 = constant39
		this. = 

		.Dispose()
		this._CornerCaseType = local6
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean BaseArchetypeEquals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType)

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean == False)
		    return boolean
		endif
        
		System.Boolean local5 =  == constant3
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean DuoArchetypeEquals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType1, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType2)

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.AssetGuid.op_Equality()

		    if (boolean2 != False)
		        System.Boolean local9 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x2B}" == boolean2
		    else
		        ulong local10 = 0
		    endif
            
		    return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean TrioArchetypeEquals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType1, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType2, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType3)

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.AssetGuid.op_Equality()

		    if (boolean2 != False)

		        System.Boolean boolean3 = ProjectM.AssetGuid.op_Equality()

		        if (boolean3 != False)
		            System.Boolean local13 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x23}" == boolean3
		        else
		            ulong local14 = 0
		        endif
                
		        return local14



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean QuatroArchetypeEquals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType1, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType2, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType3, ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel tileType4)

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.AssetGuid.op_Equality()

		    if (boolean2 != False)

		        System.Boolean boolean3 = ProjectM.AssetGuid.op_Equality()

		        if (boolean3 != False)

		            System.Boolean boolean4 = ProjectM.AssetGuid.op_Equality()

		            if (boolean4 != False)
		                System.Boolean local17 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x1B}" == boolean4
		            else
		                ulong local18 = 0
		            endif
                    
		            return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean IsValid()

		if (constant2 != 0)

		    if (constant2 != 0)

		        if (constant2 != 0)

		            if (constant2 != 0)

		                if (constant2 == 1)
		                      = this.

		                    if ( != 0)
		                          = this.

		                        if ( != 0)
		                              = this.

		                            if ( != 0)
		                                  = this.

		                                if ( != 0)

		                                    System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean != False)
		                                    endif
                                            

		                                    System.Boolean boolean2 = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean2 == False)
                                                goto INSN_1811EAEA5
                                            endif

		                                    INSN_1811EAEA5:

		                                    System.Boolean boolean3 = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean3 == False)
                                                goto INSN_1811EAEEC
                                            endif

		                                    INSN_1811EAEEC:

		                                    System.Boolean boolean4 = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean4 == False)
                                                goto INSN_1811EAF30
                                            endif

		                                    INSN_1811EAF30:

		                                    System.Boolean boolean5 = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean5 == False)
                                                goto INSN_1811EAF77
                                            endif

		                                    INSN_1811EAF77:
		                                else
		                                      = this.

		                                    if ( == 0)
                                                goto INSN_1811EB0F0
                                            endif
		                                      = this.

		                                    if ( == 0)
                                                goto INSN_1811EB0F0
                                            endif
		                                      = this.

		                                    if ( == 0)
                                                goto INSN_1811EB0F0
                                            endif

		                                    System.Boolean boolean6 = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean6 != False)
		                                    endif
                                            

		                                    System.Boolean boolean7 = ProjectM.AssetGuid.op_Equality()

		                                    if (boolean7 == False)
                                                goto INSN_1811EB058
                                            endif

		                                    INSN_1811EB058:
		                                else
		                                      = this.

		                                    if ( == 0)
                                                goto INSN_1811EB0F0
                                            endif
		                                      = this.

		                                    if ( == 0)
                                                goto INSN_1811EB0F0
                                            endif
		                                endif
                                        

		                                System.Boolean boolean8 = ProjectM.AssetGuid.op_Equality()

		                                if (boolean8 == False)
                                            goto INSN_1811EB0C9
                                        endif

		                                INSN_1811EB0C9:
		                                System.Int64 local37 = 1
		                                return local37
		                            endif
                                    
		                              = this.
		                            return 
		                        endif
                                
		                        ulong local38 = 0
		                        return local38
		                    endif
                            
		                    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		                    notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean Equals(ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype other)

		if (constant2 == constant3)

		    if (constant2 != 0)

		        if (constant2 != 0)

		            if (constant2 != 0)

		                if (constant2 != 0)

		                    if (constant2 == 1)
		                          = other.
		                        ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType3 = other._TileType3
		                          = other.
		                        ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType2 = other._TileType2
		                          = other.
		                        ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType1 = other._TileType1
		                          = other.

		                        System.Boolean boolean = this.QuatroArchetypeEquals()
		                        return boolean
		                    endif
                            
		                    ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType32 = other._TileType3
		                      = other.
		                      = other.
		                    ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType22 = other._TileType2
		                      = other.

		                    System.Boolean boolean2 = this.TrioArchetypeEquals()
		                    return boolean2
		                endif
                        
		                ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType23 = other._TileType2
		                  = other.
		                ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType12 = other._TileType1
		                  = other.

		                System.Boolean boolean3 = this.DuoArchetypeEquals(_TileType12, _TileType23) //(Job_BlocksetTileWithLevel tileType1, Job_BlocksetTileWithLevel tileType2)
		                return boolean3
		            endif
                    

		            System.Boolean boolean4 = ProjectM.AssetGuid.op_Equality()

		            if (boolean4 != False)
		                System.Boolean local21 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xFFFFFFFFFFFFFF84}" == constant16
		                return local21
		            endif
                    
		            System.Int64 local22 = 1
		            return local22
		        endif
                
		        ulong local23 = 0
		        return local23
		    endif
            
		    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		    notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Boolean Equals(System.Object obj)
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.
		  = this.

		System.Boolean boolean = Equality.StandardEquals<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype>()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
	System.Int32 GetHashCode()
		ulong local2 = 0
		  = this.
		  = this.
		  = this.
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel _TileType4 = this._TileType4
		  = this.

		System.Int32 hashCode = local2.GetHashCode()

		System.Int32 hashCode2 = .GetHashCode()

		System.Int32 hashCode3 = .GetHashCode()

		System.Int32 hashCode4 = .GetHashCode()

		System.Int32 hashCode5 = .GetHashCode()
		hashCode4 += 1029775
		System.Int64 local16 = constant8 * 31
		local16 += constant7
		local16 += hashCode3
		System.Int64 local17 = local16 * 31
		local17 += constant9
		local17 += hashCode4
		System.Int64 local18 = local17 * 31
		local18 += hashCode5
		local18 += 
		System.Int64 local19 = local18 * 31
		return local19


