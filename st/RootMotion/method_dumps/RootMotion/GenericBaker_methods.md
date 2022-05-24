Type: GenericBaker


	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Void Awake()
		UnityEngine.Transform root = this.root

		UnityEngine.Transform[] componentsInChildren = root.GetComponentsInChildren<UnityEngine.Transform>()
		ulong local3 = 0
		RootMotion.BakerTransform[] local4 = new RootMotion.BakerTransform[local3]
		this.children = local4
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 length = componentsInChildren.Length

		if (local5 < length)
		    local6 += 4
		    ulong local8 = 0
		    UnityEngine.Transform[] ignoreList = this.ignoreList
		    System.Int32 length2 = ignoreList.Length

		    if (local8 < length2)
		        UnityEngine.Transform transform = ignoreList[local8]

		        System.Boolean boolean = UnityEngine.Object.op_Equality()

		        if (boolean != False)
                    goto INSN_1839ACB25
                endif
		        local8 += 1
		    endif
            
		      = length2.
		    local4 += 1

		    System.Array.Resize<RootMotion.BakerTransform>()

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 == False)
                goto INSN_1839ACA90
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    this.rootChildIndex = constant30

		    INSN_1839ACA90:

		    System.Boolean boolean3 = this.BakePosition()
		    RootMotion.BakerTransform bakerTransform = new RootMotion.BakerTransform()

		    bakerTransform..ctor()
		    throw new System.IndexOutOfRangeException()

		    INSN_1839ACB25:
		    local6 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	UnityEngine.Transform GetCharacterRoot()
		UnityEngine.Transform root = this.root
		return root



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Void OnStartBaking()
		ulong local1 = 0
		RootMotion.BakerTransform[] children = this.children

		while (local1 < children.Length)
		    RootMotion.BakerTransform bakerTransform = children[local1]

		    bakerTransform.Reset()

		    if (local1 == this.rootChildIndex)
		        RootMotion.BakerTransform[] children2 = this.children
		        UnityEngine.Transform root = this.root
		        RootMotion.BakerTransform bakerTransform2 = children2[local1]

		        UnityEngine.Vector3 position = .position
		        UnityEngine.Transform root2 = this.root
		        System.Single single = position.z

		        UnityEngine.Quaternion rotation = .rotation

		        bakerTransform2.SetRelativeSpace()
		    endif
            
		    RootMotion.BakerTransform[] children3 = this.children
		    local1 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Void OnSetLoopFrame(System.Single time)
		RootMotion.BakerTransform[] children = this.children
		ulong local3 = 0

		while (local3 < children.Length)
		    RootMotion.BakerTransform bakerTransform = children[local3]

		    bakerTransform.AddLoopFrame(time) //(Single time)
		    RootMotion.BakerTransform[] children2 = this.children
		    local3 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Void OnSetCurves(UnityEngine.AnimationClip& clip)
		RootMotion.BakerTransform[] children = this.children
		ulong local3 = 0

		while (local3 < children.Length)
		    RootMotion.BakerTransform bakerTransform = children[local3]

		    bakerTransform.SetCurves(clip) //(AnimationClip& clip)
		    RootMotion.BakerTransform[] children2 = this.children
		    local3 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Void OnSetKeyframes(System.Single time, System.Boolean lastFrame)
		RootMotion.BakerTransform[] children = this.children
		ulong local4 = 0

		while (local4 < children.Length)
		    RootMotion.BakerTransform bakerTransform = children[local4]

		    bakerTransform.SetKeyframes(time) //(Single time)
		    RootMotion.BakerTransform[] children2 = this.children
		    local4 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Boolean IsIgnored(UnityEngine.Transform t)
		UnityEngine.Transform[] ignoreList = this.ignoreList
		ulong local3 = 0

		while (local3 < ignoreList.Length)
		    UnityEngine.Transform transform = ignoreList[local3]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(t, transform) //(Object x, Object y)

		    if (boolean == False)
		        UnityEngine.Transform[] ignoreList2 = this.ignoreList
		        local3 += 1
		    endwhile
            
		    goto INSN_1839ACD45
            
		    return True

		    INSN_1839ACD45:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Boolean BakePosition(UnityEngine.Transform t)
		UnityEngine.Transform[] bakePositionList = this.bakePositionList
		ulong local3 = 0

		while (local3 < bakePositionList.Length)
		    UnityEngine.Transform transform = bakePositionList[local3]

		    System.Boolean boolean = UnityEngine.Object.op_Equality(t, transform) //(Object x, Object y)

		    if (boolean == False)
		        UnityEngine.Transform[] bakePositionList2 = this.bakePositionList
		        local3 += 1
		    endwhile
            
		    goto INSN_1839ACC65
            
		    return True

		    INSN_1839ACC65:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.GenericBaker
	System.Void .ctor()
		ulong local1 = 0
		RootMotion.BakerTransform[] local2 = new RootMotion.BakerTransform[local1]
		this.children = local2
		this.rootChildIndex = 4294967295

		base..ctor()
		return


