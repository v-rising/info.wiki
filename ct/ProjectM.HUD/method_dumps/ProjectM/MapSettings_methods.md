Type: MapSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.MapSettings
	System.Boolean TryGetSettings(ProjectM.MapIconType type, ProjectM.MapIcon& setting)
		System.Int32 local4 = type.value__
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		System.Collections.Generic.List`1<ProjectM.MapIcon> mapIconMappings = this.MapIconMappings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( == local4)
		        setting. = local5
		        local7 += 1
		    else
		        local7 += 1
		    endif
            

		    .Dispose()

		    if (constant17 != 0)
                goto INSN_18285ACEB
            endif

		    if (local7 == 0)
                goto INSN_18285ACCE
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 68)
                goto INSN_18285ACCE
            endif
		    return local6

		    INSN_18285ACCE:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_18285ACEB:



	Generated Pseudocode:

	Declaring Type: ProjectM.MapSettings
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.MapIcon> list = new System.Collections.Generic.List`1<ProjectM.MapIcon>()

		list..ctor()
		this.MapIconMappings = list

		base..ctor()
		return


