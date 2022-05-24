Type: UnityEngineExtensions


	Generated Pseudocode:

	Declaring Type: ProjectM.UnityEngineExtensions
	static System.Boolean IsPrefab(UnityEngine.Object this)

		if (this != 0)

		    if (this != 0)

		        UnityEngine.SceneManagement.Scene scene = this.scene

		        System.Boolean isValid = .IsValid()
		        System.Boolean local7 = isValid == False
		        return local7
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityEngineExtensions
	static System.Boolean IsPrefab(UnityEngine.GameObject this)

		UnityEngine.SceneManagement.Scene scene = this.scene

		System.Boolean isValid = .IsValid()
		System.Boolean local6 = isValid == False
		return local6
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityEngineExtensions
	static System.Boolean IsAsset(UnityEngine.Object this)
		ulong local1 = 0

		if (this != 0)

		    if (this != 0)
		        ulong local2 = 0
		        return local2
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != Component)
                goto INSN_1827E1FC2
            endif
		    System.Boolean local3 = this == 0
		    return local3

		    INSN_1827E1FC2:
		    ulong local4 = 0
		endif
        
		System.Boolean local5 = local1 == 0
		return local5


