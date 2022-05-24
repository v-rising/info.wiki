Type: UISoundMapping


	Generated Pseudocode:

	Declaring Type: ProjectM.UISoundMapping
	System.Boolean TryGetFmodEvent(ProjectM.UISoundType type, Stunlock.Fmod.FmodEvent& fmodEvent)
		ProjectM.UISoundMapping/UISound[] sounds = this.Sounds
		ulong local4 = 0
		System.Int32 length = sounds.Length

		while (local4 < length)
		    System.Int32 0 = 0

		    if ("{il2cpp array field local3->}" != type)
		        local4 += 1
		    endwhile
            
		    goto INSN_180FE25FB
            
		    System.Int32 0 = 0
		    fmodEvent.Guid = 
		    return True

		    INSN_180FE25FB:
		    ulong local7 = 0
		    fmodEvent.Guid = local7
		    fmodEvent.EventPath = local7
		    return local7
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UISoundMapping
	Stunlock.Fmod.FmodEvent GetFmodEvent(ProjectM.UISoundType type)
		  = type.
		ulong local2 = 0

		while (local2 < )
		    System.Int32 0 = 0

		    if ( != il2cppMethodInfo)
		        local2 += 1
		    endwhile
            
		    goto INSN_180FE2555
            
		    System.Int32 0 = 0
		    this. = local2
		    return this

		    INSN_180FE2555:
		    ulong local4 = 0
		    this. = local4
		    return this
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UISoundMapping
	System.Void .ctor()
		ulong local1 = 0
		ProjectM.UISoundMapping/UISound[] local2 = new ProjectM.UISoundMapping/UISound[local1]
		this.Sounds = local2

		base..ctor()
		return


