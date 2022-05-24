Type: GetComponentUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.GetComponentUtility
	static UnityEngine.Transform[] GetAllChildren(UnityEngine.Transform transform)

		System.Int32 childCount = transform.childCount
		UnityEngine.Transform[] local3 = new UnityEngine.Transform[childCount]
		ulong local4 = 0

		if (childCount > 0)

		    UnityEngine.Transform child = transform.GetChild(local4) //(Int32 index)

		    if (child != 0)

		        if (child == 0)
                    goto INSN_185E862B3
                endif
		    endif
            
		    local4 += 4
		    transform. = child
		    local4 += 1
		endif
        
		return local3
		throw new System.NullReferenceException()

		INSN_185E862B3:



	Generated Pseudocode:

	Declaring Type: ProjectM.GetComponentUtility
	static T GetComponentInParent(UnityEngine.GameObject gameObject)

		UnityEngine.Transform transform = gameObject.transform
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local4) //(Object x, Object y)

		if (boolean != False)

		    if (boolean != False)
                goto INSN_1828A9B77
            endif

		    UnityEngine.Transform parent = transform.parent
		endif
        
		ulong local8 = 0

		INSN_1828A9B77:
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GetComponentUtility
	static T GetComponentInChildren(UnityEngine.GameObject gameObject)

		System.Int32 fullChars = gameObject.GetFullChars()
		return fullChars
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GetComponentUtility
	static T[] GetComponentsInChildren(UnityEngine.GameObject gameObject)

		System.Int32 fullChars = gameObject.GetFullChars()
		return fullChars
		throw new System.NullReferenceException()


