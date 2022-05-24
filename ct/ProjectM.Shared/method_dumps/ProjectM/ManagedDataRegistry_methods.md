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
                goto INSN_183B6FAF4
            endif

		    INSN_183B6FAF4:

		    if (local4 == 0)
                goto INSN_183B6FB9F
            endif
		    component. = local4
		      = local4.

		    if ( != 1)
                goto INSN_183B6FB28
            endif

		    INSN_183B6FB28:
		      = local4.

		    if ("{il2cpp array field il2cppMethodInfo->}" != 1)
                goto INSN_183B6FB3D
            endif

		    INSN_183B6FB3D:

		    if (local4 == 0)
                goto INSN_183B6FB63
            endif

		    if (local4 == 0)
                goto INSN_183B6FB93
            endif

		    INSN_183B6FB63:
		endif
        
		return local4
		throw new System.NullReferenceException()

		INSN_183B6FB9F:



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
                goto INSN_183B6F9E7
            endif

		    if (boolean == False)
                goto INSN_183B6F9FD
            endif
		else
		endif
        
		return defaultValue
		throw new System.NullReferenceException()

		INSN_183B6F9FD:


