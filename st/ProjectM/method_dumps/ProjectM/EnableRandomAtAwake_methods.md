Type: EnableRandomAtAwake


	Generated Pseudocode:

	Declaring Type: ProjectM.EnableRandomAtAwake
	System.Void Awake()
		UnityEngine.GameObject[] objects = this.Objects
		System.Int32 length = objects.Length

		if (length == 0)

		    System.String string = System.String.Format("EnableRandomAtAwake has an empty Objects list. GameObject: {0}", this) //(String format, Object arg0)

		    UnityEngine.Debug.LogWarning(string, this) //(Object message, Object context)
		    return
		endif
        
		ulong local7 = 0

		System.Int32 int32 = UnityEngine.Random.Range(local7, length) //(Int32 minInclusive, Int32 maxExclusive)
		UnityEngine.GameObject[] objects2 = this.Objects
		ulong local10 = 0

		while (local10 < objects2.Length)
		    UnityEngine.GameObject gameObject = objects2[local10]
		    ulong local13 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(gameObject, local13) //(Object x, Object y)

		    if (boolean == False)
		        UnityEngine.GameObject[] objects3 = this.Objects

		        if (local10 != int32)
		            UnityEngine.GameObject gameObject2 = objects3[local10]
		        else
		            UnityEngine.GameObject gameObject3 = objects3[local10]
		        endif
                

		        gameObject3.SetActive(True) //(Boolean value)
		        UnityEngine.GameObject[] objects4 = this.Objects
		        local10 += 1
		    endwhile
            
		    goto INSN_184A34CF0
            

		    System.String string2 = System.String.Format("EnableRandomAtAwake has an unassigned object element. Index: {0} GameObject: {1}", local21, this) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string2, this) //(Object message, Object context)
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EnableRandomAtAwake
	System.Void .ctor()
		ulong local1 = 0
		UnityEngine.GameObject[] local2 = new UnityEngine.GameObject[local1]
		this.Objects = local2

		base..ctor()
		return


