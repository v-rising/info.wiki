Type: ManagedDataRegistry


	Generated Pseudocode:

	Declaring Type: ProjectM.ManagedDataRegistry
	System.Void .ctor(System.Collections.Generic.Dictionary`2<ProjectM.PrefabLookupKey,System.Object> dataLookupMap)
		this._DataLookupMap = dataLookupMap



	Generated Pseudocode:

	Declaring Type: ProjectM.ManagedDataRegistry
	System.Boolean TryGet(ProjectM.PrefabGUID prefabGUID, T& component)
		System.Int32 local3 = prefabGUID.GuidHash
		ulong local4 = 0

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
		    ulong local6 = 0
		    component. = local6
		else
		      = boolean.

		    if ( == 1)
		    endif
            
		      = boolean.

		    if (boolean != False)
                goto INSN_181B5F4C4
            endif

		    INSN_181B5F4C4:

		    if (local4 == 0)
                goto INSN_181B5F56F
            endif
		    component. = local4
		      = local4.

		    if ( != 1)
                goto INSN_181B5F4F8
            endif

		    INSN_181B5F4F8:
		      = local4.

		    if ("{il2cpp array field il2cppMethodInfo->}" != 1)
                goto INSN_181B5F50D
            endif

		    INSN_181B5F50D:

		    if (local4 == 0)
                goto INSN_181B5F533
            endif

		    if (local4 == 0)
                goto INSN_181B5F563
            endif

		    INSN_181B5F533:
		endif
        
		return local4
		throw new System.NullReferenceException()

		INSN_181B5F56F:



	Generated Pseudocode:

	Declaring Type: ProjectM.ManagedDataRegistry
	T GetOrDefault(ProjectM.PrefabGUID prefabGUID, T defaultValue)
		System.Int32 local3 = prefabGUID.GuidHash

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == 1)
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (boolean == False)
                goto INSN_181B5F3B7
            endif

		    if (boolean == False)
                goto INSN_181B5F3CD
            endif
		else
		endif
        
		return defaultValue
		throw new System.NullReferenceException()

		INSN_181B5F3CD:


