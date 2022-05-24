Type: BipedReferences


	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	System.Boolean get_isFilled()
		UnityEngine.Transform root = this.root
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(root, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform pelvis = this.pelvis
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(pelvis, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform leftThigh = this.leftThigh
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(leftThigh, local11) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Transform leftCalf = this.leftCalf
		            ulong local15 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(leftCalf, local15) //(Object x, Object y)

		            if (boolean4 == False)
		                UnityEngine.Transform leftFoot = this.leftFoot
		                ulong local19 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(leftFoot, local19) //(Object x, Object y)

		                if (boolean5 == False)
		                    UnityEngine.Transform rightThigh = this.rightThigh
		                    ulong local23 = 0

		                    System.Boolean boolean6 = UnityEngine.Object.op_Equality(rightThigh, local23) //(Object x, Object y)

		                    if (boolean6 == False)
		                        UnityEngine.Transform rightCalf = this.rightCalf
		                        ulong local27 = 0

		                        System.Boolean boolean7 = UnityEngine.Object.op_Equality(rightCalf, local27) //(Object x, Object y)

		                        if (boolean7 == False)
		                            UnityEngine.Transform rightFoot = this.rightFoot
		                            ulong local31 = 0

		                            System.Boolean boolean8 = UnityEngine.Object.op_Equality(rightFoot, local31) //(Object x, Object y)

		                            if (boolean8 == False)
		                                UnityEngine.Transform leftUpperArm = this.leftUpperArm
		                                ulong local35 = 0

		                                System.Boolean boolean9 = UnityEngine.Object.op_Equality(leftUpperArm, local35) //(Object x, Object y)

		                                if (boolean9 == False)
		                                    UnityEngine.Transform leftForearm = this.leftForearm
		                                    ulong local39 = 0

		                                    System.Boolean boolean10 = UnityEngine.Object.op_Equality(leftForearm, local39) //(Object x, Object y)

		                                    if (boolean10 == False)
		                                        UnityEngine.Transform leftHand = this.leftHand
		                                        ulong local43 = 0

		                                        System.Boolean boolean11 = UnityEngine.Object.op_Equality(leftHand, local43) //(Object x, Object y)

		                                        if (boolean11 == False)
		                                            UnityEngine.Transform rightUpperArm = this.rightUpperArm
		                                            ulong local47 = 0

		                                            System.Boolean boolean12 = UnityEngine.Object.op_Equality(rightUpperArm, local47) //(Object x, Object y)

		                                            if (boolean12 == False)
		                                                UnityEngine.Transform rightForearm = this.rightForearm
		                                                ulong local51 = 0

		                                                System.Boolean boolean13 = UnityEngine.Object.op_Equality(rightForearm, local51) //(Object x, Object y)

		                                                if (boolean13 == False)
		                                                    UnityEngine.Transform rightHand = this.rightHand
		                                                    ulong local55 = 0

		                                                    System.Boolean boolean14 = UnityEngine.Object.op_Equality(rightHand, local55) //(Object x, Object y)

		                                                    if (boolean14 == False)
		                                                        UnityEngine.Transform[] spine = this.spine
		                                                        ulong local58 = 0
		                                                        System.Int32 length = spine.Length

		                                                        if (local58 < length)
		                                                            UnityEngine.Transform transform = spine[local58]
		                                                            ulong local62 = 0

		                                                            System.Boolean boolean15 = UnityEngine.Object.op_Equality(transform, local62) //(Object x, Object y)

		                                                            if (boolean15 != False)
                                                                        goto INSN_183A49DCC
                                                                    endif
		                                                            local58 += 1
		                                                        endif
                                                                
		                                                        UnityEngine.Transform[] eyes = this.eyes
		                                                        System.Int32 length2 = eyes.Length

		                                                        if (local58 >= length2)
                                                                    goto INSN_183A49DC8
                                                                endif
		                                                        UnityEngine.Transform transform2 = eyes[local58]
		                                                        ulong local68 = 0

		                                                        System.Boolean boolean16 = UnityEngine.Object.op_Equality(transform2, local68) //(Object x, Object y)

		                                                        if (boolean16 != False)
                                                                    goto INSN_183A49DCC
                                                                endif
		                                                        local58 += 1

		                                                        INSN_183A49DC8:
		                                                    else
		                                                        ulong local70 = 0
		                                                    endif
                                                            
		                                                    return local70
		                                                    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	System.Boolean get_isEmpty()

		System.Boolean boolean = base.HasLineInfo()
		return boolean



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	System.Boolean IsEmpty(System.Boolean includeRoot)

		if (includeRoot != False)
		    UnityEngine.Transform root = this.root
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local4) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_183A4835C
            endif
		endif
        
		UnityEngine.Transform pelvis = this.pelvis
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(pelvis, local8) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform head = this.head
		ulong local12 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(head, local12) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform leftThigh = this.leftThigh
		ulong local16 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(leftThigh, local16) //(Object x, Object y)

		if (boolean4 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform leftCalf = this.leftCalf
		ulong local20 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(leftCalf, local20) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform leftFoot = this.leftFoot
		ulong local24 = 0

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality(leftFoot, local24) //(Object x, Object y)

		if (boolean6 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform rightThigh = this.rightThigh
		ulong local28 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(rightThigh, local28) //(Object x, Object y)

		if (boolean7 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform rightCalf = this.rightCalf
		ulong local32 = 0

		System.Boolean boolean8 = UnityEngine.Object.op_Inequality(rightCalf, local32) //(Object x, Object y)

		if (boolean8 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform rightFoot = this.rightFoot
		ulong local36 = 0

		System.Boolean boolean9 = UnityEngine.Object.op_Inequality(rightFoot, local36) //(Object x, Object y)

		if (boolean9 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform leftUpperArm = this.leftUpperArm
		ulong local40 = 0

		System.Boolean boolean10 = UnityEngine.Object.op_Inequality(leftUpperArm, local40) //(Object x, Object y)

		if (boolean10 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform leftForearm = this.leftForearm
		ulong local44 = 0

		System.Boolean boolean11 = UnityEngine.Object.op_Inequality(leftForearm, local44) //(Object x, Object y)

		if (boolean11 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform leftHand = this.leftHand
		ulong local48 = 0

		System.Boolean boolean12 = UnityEngine.Object.op_Inequality(leftHand, local48) //(Object x, Object y)

		if (boolean12 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform rightUpperArm = this.rightUpperArm
		ulong local52 = 0

		System.Boolean boolean13 = UnityEngine.Object.op_Inequality(rightUpperArm, local52) //(Object x, Object y)

		if (boolean13 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform rightForearm = this.rightForearm
		ulong local56 = 0

		System.Boolean boolean14 = UnityEngine.Object.op_Inequality(rightForearm, local56) //(Object x, Object y)

		if (boolean14 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform rightHand = this.rightHand
		ulong local60 = 0

		System.Boolean boolean15 = UnityEngine.Object.op_Inequality(rightHand, local60) //(Object x, Object y)

		if (boolean15 != False)
            goto INSN_183A4835C
        endif
		UnityEngine.Transform[] spine = this.spine
		ulong local63 = 0
		System.Int32 length = spine.Length

		if (local63 >= length)
            goto INSN_183A482FC
        endif
		UnityEngine.Transform transform = spine[local63]
		ulong local67 = 0

		System.Boolean boolean16 = UnityEngine.Object.op_Inequality(transform, local67) //(Object x, Object y)

		if (boolean16 != False)
            goto INSN_183A4835C
        endif
		local63 += 1

		INSN_183A482FC:
		UnityEngine.Transform[] eyes = this.eyes
		System.Int32 length2 = eyes.Length

		if (local63 >= length2)
            goto INSN_183A48358
        endif
		UnityEngine.Transform transform2 = eyes[local63]
		ulong local73 = 0

		System.Boolean boolean17 = UnityEngine.Object.op_Inequality(transform2, local73) //(Object x, Object y)

		if (boolean17 != False)
            goto INSN_183A4835C
        endif
		local63 += 1

		INSN_183A48358:

		INSN_183A4835C:
		ulong local75 = 0
		return local75
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	System.Boolean Contains(UnityEngine.Transform t, System.Boolean ignoreRoot)

		if (ignoreRoot == False)
		    UnityEngine.Transform root = this.root

		    System.Boolean boolean = UnityEngine.Object.op_Equality(root, t) //(Object x, Object y)

		    if (boolean != False)
                goto INSN_183A46C1E
            endif
		endif
        
		UnityEngine.Transform pelvis = this.pelvis

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(pelvis, t) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform leftThigh = this.leftThigh

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(leftThigh, t) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform leftCalf = this.leftCalf

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(leftCalf, t) //(Object x, Object y)

		if (boolean4 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform leftFoot = this.leftFoot

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(leftFoot, t) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform rightThigh = this.rightThigh

		System.Boolean boolean6 = UnityEngine.Object.op_Equality(rightThigh, t) //(Object x, Object y)

		if (boolean6 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform rightCalf = this.rightCalf

		System.Boolean boolean7 = UnityEngine.Object.op_Equality(rightCalf, t) //(Object x, Object y)

		if (boolean7 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform rightFoot = this.rightFoot

		System.Boolean boolean8 = UnityEngine.Object.op_Equality(rightFoot, t) //(Object x, Object y)

		if (boolean8 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform leftUpperArm = this.leftUpperArm

		System.Boolean boolean9 = UnityEngine.Object.op_Equality(leftUpperArm, t) //(Object x, Object y)

		if (boolean9 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform leftForearm = this.leftForearm

		System.Boolean boolean10 = UnityEngine.Object.op_Equality(leftForearm, t) //(Object x, Object y)

		if (boolean10 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform leftHand = this.leftHand

		System.Boolean boolean11 = UnityEngine.Object.op_Equality(leftHand, t) //(Object x, Object y)

		if (boolean11 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform rightUpperArm = this.rightUpperArm

		System.Boolean boolean12 = UnityEngine.Object.op_Equality(rightUpperArm, t) //(Object x, Object y)

		if (boolean12 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform rightForearm = this.rightForearm

		System.Boolean boolean13 = UnityEngine.Object.op_Equality(rightForearm, t) //(Object x, Object y)

		if (boolean13 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform rightHand = this.rightHand

		System.Boolean boolean14 = UnityEngine.Object.op_Equality(rightHand, t) //(Object x, Object y)

		if (boolean14 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform head = this.head

		System.Boolean boolean15 = UnityEngine.Object.op_Equality(head, t) //(Object x, Object y)

		if (boolean15 != False)
            goto INSN_183A46C1E
        endif
		UnityEngine.Transform[] spine = this.spine
		ulong local49 = 0
		System.Int32 length = spine.Length

		if (local49 >= length)
            goto INSN_183A46BBF
        endif
		UnityEngine.Transform transform = spine[local49]

		System.Boolean boolean16 = UnityEngine.Object.op_Equality(transform, t) //(Object x, Object y)

		if (boolean16 != False)
            goto INSN_183A46C1E
        endif
		local49 += 1

		INSN_183A46BBF:
		UnityEngine.Transform[] eyes = this.eyes
		System.Int32 length2 = eyes.Length

		if (local49 >= length2)
            goto INSN_183A46C1A
        endif
		UnityEngine.Transform transform2 = eyes[local49]

		System.Boolean boolean17 = UnityEngine.Object.op_Equality(transform2, t) //(Object x, Object y)

		if (boolean17 != False)
            goto INSN_183A46C1E
        endif
		local49 += 1

		INSN_183A46C1A:

		INSN_183A46C1E:
		return True
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean AutoDetectReferences(RootMotion.BipedReferences& references, UnityEngine.Transform root, RootMotion.BipedReferences/AutoDetectParams autoDetectParams)
		ulong local3 = 0

		if (constant9 == 0)
		    RootMotion.BipedReferences bipedReferences = new RootMotion.BipedReferences()

		    bipedReferences..ctor()
		    references. = bipedReferences
		endif
        
		 += 16

		UnityEngine.Animator component = root.GetComponent<UnityEngine.Animator>()
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local8) //(Object x, Object y)

		if (boolean == False)
            goto INSN_183A4663E
        endif

		System.Boolean isHuman = component.isHuman

		if (isHuman == False)
            goto INSN_183A4663E
        endif

		RootMotion.BipedReferences.AssignHumanoidReferences(references, component, autoDetectParams) //(BipedReferences& references, Animator animator, AutoDetectParams autoDetectParams)
		System.Int64 local13 = 1
		return local13

		INSN_183A4663E:

		RootMotion.BipedReferences.DetectReferencesByNaming()
		. = local3
		//UNKNOWN CLASS OFFSET READ HERE

		if (Warning == 0)
            goto INSN_183A467A2
        endif

		System.Boolean boolean2 = RootMotion.BipedReferences.SetupError()

		if (boolean2 != False)
            goto INSN_183A46782
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean3 = RootMotion.BipedReferences.LimbWarning()

		if (boolean3 != False)
            goto INSN_183A46761
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean4 = RootMotion.BipedReferences.LimbWarning()

		if (boolean4 != False)
            goto INSN_183A46761
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean5 = RootMotion.BipedReferences.LimbWarning()

		if (boolean5 != False)
            goto INSN_183A46761
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean6 = RootMotion.BipedReferences.LimbWarning()

		if (boolean6 != False)
            goto INSN_183A46761
        endif

		System.Boolean boolean7 = RootMotion.BipedReferences.RootHeightWarning()

		if (boolean7 != False)
            goto INSN_183A46761
        endif

		System.Boolean boolean8 = RootMotion.BipedReferences.FacingAxisWarning()

		if (boolean8 == False)
            goto INSN_183A46629
        endif

		INSN_183A46761:
		//UNKNOWN CLASS OFFSET READ HERE

		RootMotion.Warning.Log()

		INSN_183A46782:
		//UNKNOWN CLASS OFFSET READ HERE

		RootMotion.Warning.Log()

		INSN_183A467A2:
		System.Int64 local32 = 1

		RootMotion.Warning.Log("BipedReferences contains one or more missing Transforms.", root, local32) //(String message, Transform context, Boolean logInEditMode)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Void DetectReferencesByNaming(RootMotion.BipedReferences& references, UnityEngine.Transform root, RootMotion.BipedReferences/AutoDetectParams autoDetectParams)
		ulong local3 = 0

		if (constant11 == local3)
		    RootMotion.BipedReferences bipedReferences = new RootMotion.BipedReferences()

		    bipedReferences..ctor()
		    references. = bipedReferences
		endif
        

		UnityEngine.Transform[] componentsInChildren = root.GetComponentsInChildren<UnityEngine.Transform>()
		 += 80

		RootMotion.BipedReferences.DetectLimb()
		System.Int64 local8 = 2
		 += 104
		System.UInt32 local9 = local8 + 1

		RootMotion.BipedReferences.DetectLimb()
		 += 32

		RootMotion.BipedReferences.DetectLimb()
		 += 56

		RootMotion.BipedReferences.DetectLimb()

		System.String[][] string[]Array = System.Array.Empty<System.String[]>()
		ulong local13 = 0
		System.Int32 2 = 2

		UnityEngine.Transform[] bonesOfTypeAndSide = RootMotion.BipedNaming.GetBonesOfTypeAndSide(2, local13, componentsInChildren) //(BoneType boneType, BoneSide boneSide, Transform[] bones)

		UnityEngine.Transform namingMatch = RootMotion.BipedNaming.GetNamingMatch(bonesOfTypeAndSide, string[]Array) //(Transform[] transforms, String[][] namings)
		bonesOfTypeAndSide. = namingMatch
		System.Int64 local18 = 1
		System.String[][] local19 = new System.String[][1]
		System.String[] pelvis = RootMotion.BipedNaming.pelvis

		if (pelvis == 0)
            goto INSN_183A470AE
        endif

		if (local19 == 0)
            goto INSN_183A47911
        endif

		INSN_183A470AE:
		local19[0] = pelvis

		UnityEngine.Transform namingMatch2 = RootMotion.BipedNaming.GetNamingMatch(componentsInChildren, local19) //(Transform[] transforms, String[][] namings)
		componentsInChildren. = namingMatch2
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
            goto INSN_183A4714C
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor()

		if (isAncestor != False)
            goto INSN_183A471C3
        endif

		INSN_183A4714C:
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_183A471C3
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]
		local19. = boolean2

		INSN_183A471C3:
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_183A476ED
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality()

		if (boolean4 == False)
            goto INSN_183A476ED
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		if (boolean5 == False)
            goto INSN_183A476ED
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality()

		if (boolean6 == False)
            goto INSN_183A476ED
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.Transform firstCommonAncestor = RootMotion.Hierarchy.GetFirstCommonAncestor()
		ulong local47 = 0

		System.Boolean boolean7 = UnityEngine.Object.op_Inequality(firstCommonAncestor, local47) //(Object x, Object y)

		if (boolean7 == False)
            goto INSN_183A476ED
        endif
		System.Int64 local49 = 1
		UnityEngine.Transform[] local50 = new UnityEngine.Transform[1]
		local50[0] = firstCommonAncestor
		//UNKNOWN CLASS OFFSET READ HERE
		UnityEngine.Transform local51 = local50[0]

		RootMotion.Hierarchy.AddAncestors()
		ulong local53 = 0
		UnityEngine.Transform[] local54 = new UnityEngine.Transform[local53]
		System.Int32 length = local50.Length

		if (length <= -1)
            goto INSN_183A47613
        endif
		UnityEngine.Transform local56 = local50[componentsInChildren]
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean8 = UnityEngine.Object.op_Equality()

		if (boolean8 == False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.Transform parent = local56.parent

		    System.Boolean boolean9 = UnityEngine.Object.op_Equality(local56, parent) //(Object x, Object y)

		    if (boolean9 != False)

		        if (autoDetectParams != 0)
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local64 = 0

		        System.Boolean boolean10 = UnityEngine.Object.op_Inequality(parent, local64) //(Object x, Object y)

		        if (boolean10 != False)
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean boolean11 = UnityEngine.Object.op_Equality(local56, parent) //(Object x, Object y)

		            if (boolean11 != False)
                        goto INSN_183A475F7
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean isAncestor2 = RootMotion.Hierarchy.IsAncestor()

		            if (isAncestor2 != False)
                        goto INSN_183A475F7
                    endif
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE
		        local64 += 1

		        System.Array.Resize<UnityEngine.Transform>()
		        //UNKNOWN CLASS OFFSET READ HERE
		        UnityEngine.Transform local70 = local50[componentsInChildren]
		          = local56.
		        throw new System.IndexOutOfRangeException()
		    endif
            

		    if (length <= -1)
                goto INSN_183A4760B
            endif
		endwhile
        
		goto INSN_183A47991
        

		INSN_183A47613:
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean12 = UnityEngine.Object.op_Equality()

		if (boolean12 == False)
            goto INSN_183A476ED
        endif

		System.Int32 childCount = firstCommonAncestor.childCount

		if (local3 >= childCount)
            goto INSN_183A476ED
        endif

		UnityEngine.Transform child = firstCommonAncestor.GetChild(local3) //(Int32 index)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean13 = RootMotion.Hierarchy.ContainsChild()

		if (boolean13 != False)
            goto INSN_183A476CC
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean14 = RootMotion.Hierarchy.ContainsChild()

		if (boolean14 == False)
            goto INSN_183A476D2
        endif

		INSN_183A476CC:
		local3 += 1

		INSN_183A476D2:

		INSN_183A476ED:
		System.Int32 6 = 6

		UnityEngine.Transform[] bonesOfType = RootMotion.BipedNaming.GetBonesOfType(6, componentsInChildren) //(BoneType boneType, Transform[] bones)
		ulong local85 = 0
		UnityEngine.Transform[] local86 = new UnityEngine.Transform[local85]

		if (autoDetectParams == 0)
            goto INSN_183A478F0
        endif
		System.Int32 length2 = bonesOfType.Length

		if (local3 >= length2)
            goto INSN_183A478F0
        endif
		UnityEngine.Transform local88 = bonesOfType[]
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean15 = UnityEngine.Object.op_Inequality()

		if (boolean15 == False)
            goto INSN_183A47815
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean isAncestor3 = RootMotion.Hierarchy.IsAncestor()

		if (isAncestor3 == False)
            goto INSN_183A478E5
        endif

		INSN_183A47815:

		UnityEngine.SkinnedMeshRenderer component = local88.GetComponent<UnityEngine.SkinnedMeshRenderer>()
		ulong local96 = 0

		System.Boolean boolean16 = UnityEngine.Object.op_Inequality(component, local96) //(Object x, Object y)

		if (boolean16 != False)
            goto INSN_183A478E5
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		local96 += 1

		System.Array.Resize<UnityEngine.Transform>()
		//UNKNOWN CLASS OFFSET READ HERE
		UnityEngine.Transform local98 = bonesOfType[]
		  = component.
		throw new System.IndexOutOfRangeException()

		INSN_183A478E5:
		local3 += 1

		INSN_183A478F0:
		return

		INSN_183A47911:



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Void AssignHumanoidReferences(RootMotion.BipedReferences& references, UnityEngine.Animator animator, RootMotion.BipedReferences/AutoDetectParams autoDetectParams)

		if (constant6 == 0)
		    RootMotion.BipedReferences bipedReferences = new RootMotion.BipedReferences()

		    bipedReferences..ctor()
		    references. = bipedReferences
		endif
        
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(animator, local6) //(Object x, Object y)

		if (boolean != False)
            goto INSN_183A464D5
        endif

		System.Boolean isHuman = animator.isHuman

		if (isHuman == False)
            goto INSN_183A464CB
        endif
		ulong local10 = 0
		UnityEngine.Transform[] local11 = new UnityEngine.Transform[local10]
		ulong local12 = 0
		UnityEngine.Transform[] local13 = new UnityEngine.Transform[local12]
		System.Int32 10 = 10

		UnityEngine.Transform boneTransform = animator.GetBoneTransform(10) //(HumanBodyBones humanBoneId)
		animator. = boneTransform
		System.Int32 1 = 1

		UnityEngine.Transform boneTransform2 = animator.GetBoneTransform(1) //(HumanBodyBones humanBoneId)
		animator. = boneTransform2
		System.Int32 3 = 3

		UnityEngine.Transform boneTransform3 = animator.GetBoneTransform(3) //(HumanBodyBones humanBoneId)
		animator. = boneTransform3
		System.Int32 5 = 5

		UnityEngine.Transform boneTransform4 = animator.GetBoneTransform(5) //(HumanBodyBones humanBoneId)
		animator. = boneTransform4
		System.Int32 2 = 2

		UnityEngine.Transform boneTransform5 = animator.GetBoneTransform(2) //(HumanBodyBones humanBoneId)
		animator. = boneTransform5
		System.Int32 4 = 4

		UnityEngine.Transform boneTransform6 = animator.GetBoneTransform(4) //(HumanBodyBones humanBoneId)
		animator. = boneTransform6
		System.Int32 6 = 6

		UnityEngine.Transform boneTransform7 = animator.GetBoneTransform(6) //(HumanBodyBones humanBoneId)
		animator. = boneTransform7
		System.Int32 13 = 13

		UnityEngine.Transform boneTransform8 = animator.GetBoneTransform(13) //(HumanBodyBones humanBoneId)
		animator. = boneTransform8
		System.Int32 15 = 15

		UnityEngine.Transform boneTransform9 = animator.GetBoneTransform(15) //(HumanBodyBones humanBoneId)
		animator. = boneTransform9
		System.Int32 17 = 17

		UnityEngine.Transform boneTransform10 = animator.GetBoneTransform(17) //(HumanBodyBones humanBoneId)
		animator. = boneTransform10
		System.Int32 14 = 14

		UnityEngine.Transform boneTransform11 = animator.GetBoneTransform(14) //(HumanBodyBones humanBoneId)
		animator. = boneTransform11
		System.Int32 16 = 16

		UnityEngine.Transform boneTransform12 = animator.GetBoneTransform(16) //(HumanBodyBones humanBoneId)
		animator. = boneTransform12
		System.Int32 18 = 18

		UnityEngine.Transform boneTransform13 = animator.GetBoneTransform(18) //(HumanBodyBones humanBoneId)
		animator. = boneTransform13
		ulong local41 = 0

		UnityEngine.Transform boneTransform14 = animator.GetBoneTransform(local41) //(HumanBodyBones humanBoneId)
		animator. = boneTransform14
		System.Int32 7 = 7

		UnityEngine.Transform boneTransform15 = animator.GetBoneTransform(7) //(HumanBodyBones humanBoneId)

		RootMotion.BipedReferences.AddBoneToHierarchy()
		System.Int32 8 = 8

		UnityEngine.Transform boneTransform16 = animator.GetBoneTransform(8) //(HumanBodyBones humanBoneId)

		RootMotion.BipedReferences.AddBoneToHierarchy()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		if (boolean2 == False)
            goto INSN_183A46471
        endif
		System.Int32 9 = 9

		UnityEngine.Transform boneTransform17 = animator.GetBoneTransform(9) //(HumanBodyBones humanBoneId)
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		if (boolean3 == False)
            goto INSN_183A46432
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		if (boolean4 != False)
            goto INSN_183A46444
        endif

		INSN_183A46432:

		System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor()

		if (isAncestor == False)
            goto INSN_183A46471
        endif

		INSN_183A46444:
		System.Int32 9 = 9

		UnityEngine.Transform boneTransform18 = animator.GetBoneTransform(9) //(HumanBodyBones humanBoneId)

		RootMotion.BipedReferences.AddBoneToHierarchy()

		INSN_183A46471:

		if (autoDetectParams == 0)
            goto INSN_183A464CB
        endif
		System.Int32 21 = 21

		UnityEngine.Transform boneTransform19 = animator.GetBoneTransform(21) //(HumanBodyBones humanBoneId)

		RootMotion.BipedReferences.AddBoneToHierarchy()
		System.Int32 22 = 22

		UnityEngine.Transform boneTransform20 = animator.GetBoneTransform(22) //(HumanBodyBones humanBoneId)

		RootMotion.BipedReferences.AddBoneToHierarchy()

		INSN_183A464CB:

		INSN_183A464D5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean SetupError(RootMotion.BipedReferences references, System.String& errorMessage)

		System.Boolean isFilled = references.isFilled

		if (isFilled != False)
		    UnityEngine.Transform leftFoot = references.leftFoot
		    ulong local4 = 0
		    UnityEngine.Transform leftCalf = references.leftCalf
		    UnityEngine.Transform leftThigh = references.leftThigh

		    System.Boolean boolean = RootMotion.BipedReferences.LimbError(leftThigh, leftCalf, leftFoot, errorMessage) //(Transform bone1, Transform bone2, Transform bone3, String& errorMessage)

		    if (boolean == False)
		        UnityEngine.Transform rightFoot = references.rightFoot
		        UnityEngine.Transform rightCalf = references.rightCalf
		        UnityEngine.Transform rightThigh = references.rightThigh

		        System.Boolean boolean2 = RootMotion.BipedReferences.LimbError(rightThigh, rightCalf, rightFoot, errorMessage) //(Transform bone1, Transform bone2, Transform bone3, String& errorMessage)

		        if (boolean2 == False)
		            UnityEngine.Transform leftHand = references.leftHand
		            UnityEngine.Transform leftForearm = references.leftForearm
		            UnityEngine.Transform leftUpperArm = references.leftUpperArm

		            System.Boolean boolean3 = RootMotion.BipedReferences.LimbError(leftUpperArm, leftForearm, leftHand, errorMessage) //(Transform bone1, Transform bone2, Transform bone3, String& errorMessage)

		            if (boolean3 == False)
		                UnityEngine.Transform rightHand = references.rightHand
		                UnityEngine.Transform rightForearm = references.rightForearm
		                UnityEngine.Transform rightUpperArm = references.rightUpperArm

		                System.Boolean boolean4 = RootMotion.BipedReferences.LimbError(rightUpperArm, rightForearm, rightHand, errorMessage) //(Transform bone1, Transform bone2, Transform bone3, String& errorMessage)

		                if (boolean4 == False)

		                    System.Boolean boolean5 = RootMotion.BipedReferences.SpineError(references, errorMessage) //(BipedReferences references, String& errorMessage)

		                    if (boolean5 == False)

		                        System.Boolean boolean6 = RootMotion.BipedReferences.EyesError(references, errorMessage) //(BipedReferences references, String& errorMessage)

		                        if (boolean6 == False)
		                            return boolean6
		                        endif
                                
		                        return True
		                    endif
                            
		                    errorMessage. = "BipedReferences contains one or more missing Transforms."
		                    return True
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean SetupWarning(RootMotion.BipedReferences references, System.String& warningMessage)
		UnityEngine.Transform leftFoot = references.leftFoot
		UnityEngine.Transform leftCalf = references.leftCalf
		UnityEngine.Transform leftThigh = references.leftThigh
		ulong local5 = 0

		System.Boolean boolean = RootMotion.BipedReferences.LimbWarning(leftThigh, leftCalf, leftFoot, warningMessage) //(Transform bone1, Transform bone2, Transform bone3, String& warningMessage)

		if (boolean == False)
		    UnityEngine.Transform rightFoot = references.rightFoot
		    UnityEngine.Transform rightCalf = references.rightCalf
		    UnityEngine.Transform rightThigh = references.rightThigh

		    System.Boolean boolean2 = RootMotion.BipedReferences.LimbWarning(rightThigh, rightCalf, rightFoot, warningMessage) //(Transform bone1, Transform bone2, Transform bone3, String& warningMessage)

		    if (boolean2 == False)
		        UnityEngine.Transform leftHand = references.leftHand
		        UnityEngine.Transform leftForearm = references.leftForearm
		        UnityEngine.Transform leftUpperArm = references.leftUpperArm

		        System.Boolean boolean3 = RootMotion.BipedReferences.LimbWarning(leftUpperArm, leftForearm, leftHand, warningMessage) //(Transform bone1, Transform bone2, Transform bone3, String& warningMessage)

		        if (boolean3 == False)
		            UnityEngine.Transform rightHand = references.rightHand
		            UnityEngine.Transform rightForearm = references.rightForearm
		            UnityEngine.Transform rightUpperArm = references.rightUpperArm

		            System.Boolean boolean4 = RootMotion.BipedReferences.LimbWarning(rightUpperArm, rightForearm, rightHand, warningMessage) //(Transform bone1, Transform bone2, Transform bone3, String& warningMessage)

		            if (boolean4 == False)

		                System.Boolean boolean5 = RootMotion.BipedReferences.RootHeightWarning(references, warningMessage) //(BipedReferences references, String& warningMessage)

		                if (boolean5 == False)

		                    System.Boolean boolean6 = RootMotion.BipedReferences.FacingAxisWarning(references, warningMessage) //(BipedReferences references, String& warningMessage)

		                    if (boolean6 == False)
		                        return boolean6
		                    endif
                            
		                    return True
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean IsNeckBone(UnityEngine.Transform bone, UnityEngine.Transform leftUpperArm)

		UnityEngine.Transform parent = leftUpperArm.parent
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local5) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = leftUpperArm.parent

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(parent2, bone) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_183A48477
            endif
		endif
        

		System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor(leftUpperArm, bone) //(Transform transform, Transform ancestor)

		if (isAncestor != False)
            goto INSN_183A48477
        endif
		return True

		INSN_183A48477:
		ulong local13 = 0
		return local13
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean AddBoneToEyes(UnityEngine.Transform bone, RootMotion.BipedReferences& references, RootMotion.BipedReferences/AutoDetectParams autoDetectParams)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor()

		    if (isAncestor == False)
                goto INSN_183A45CB5
            endif
		endif
        

		UnityEngine.SkinnedMeshRenderer component = bone.GetComponent<UnityEngine.SkinnedMeshRenderer>()
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component, local10) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_183A45CB5
        endif
		return True

		INSN_183A45CB5:
		ulong local12 = 0
		return local12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean AddBoneToSpine(UnityEngine.Transform bone, RootMotion.BipedReferences& references, RootMotion.BipedReferences/AutoDetectParams autoDetectParams)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.Transform parent = bone.parent

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(bone, parent) //(Object x, Object y)

		    if (boolean2 != False)

		        if (autoDetectParams != 0)
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		        if (boolean3 != False)
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		            if (boolean4 != False)
                        goto INSN_183A45F56
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor()

		            if (isAncestor != False)
                        goto INSN_183A45F56
                    endif
		        endif
                
		        return True
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Void DetectLimb(RootMotion.BipedNaming/BoneType boneType, RootMotion.BipedNaming/BoneSide boneSide, UnityEngine.Transform& firstBone, UnityEngine.Transform& secondBone, UnityEngine.Transform& lastBone, UnityEngine.Transform[] transforms)
		System.Int32 local6 = boneSide.value__
		System.Int32 local7 = boneType.value__

		UnityEngine.Transform[] bonesOfTypeAndSide = RootMotion.BipedNaming.GetBonesOfTypeAndSide()
		System.Int32 length = bonesOfTypeAndSide.Length

		if (length == 3)
		    UnityEngine.Transform local11 = bonesOfTypeAndSide[0]
		    firstBone. = local11
		    UnityEngine.Transform local12 = bonesOfTypeAndSide[1]
		    secondBone. = local12
		    UnityEngine.Transform local13 = bonesOfTypeAndSide[2]
		    System.Int32 length2 = bonesOfTypeAndSide.Length
		endif
        

		if (length2 <= 3)
            goto INSN_183A46D76
        endif
		UnityEngine.Transform local15 = bonesOfTypeAndSide[0]
		firstBone. = local15
		UnityEngine.Transform local16 = bonesOfTypeAndSide[2]
		secondBone. = local16
		System.Int32 length3 = bonesOfTypeAndSide.Length
		System.Int32 local18 = length3 - 1
		UnityEngine.Transform transform = bonesOfTypeAndSide[local18]

		INSN_183A46D76:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Void AddBoneToHierarchy(UnityEngine.Transform[]& bones, UnityEngine.Transform transform)
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local3) //(Object x, Object y)

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    local3 += 1

		    System.Array.Resize<UnityEngine.Transform>()

		    if (transform != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		          = local3.

		        if (constant11 == 0)
                    goto INSN_183A45DA4
                endif
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE
		    bones. = transform
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_183A45DA4:



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean LimbError(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, System.String& errorMessage)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bone1, local5) //(Object x, Object y)

		if (boolean == False)
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(bone2, local8) //(Object x, Object y)

		    if (boolean2 == False)
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(bone3, local11) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Transform[] local13 = new UnityEngine.Transform[3]

		            if (bone1 != 0)

		                if (local13 == 0)
                            goto INSN_183A48AB1
                        endif
		            endif
                    
		            local13[0] = bone1

		            if (bone2 == 0)
                        goto INSN_183A4865B
                    endif

		            if (local13 == 0)
                        goto INSN_183A48AD1
                    endif

		            INSN_183A4865B:
		            local13[1] = bone2

		            if (bone3 == 0)
                        goto INSN_183A48691
                    endif

		            if (local13 == 0)
                        goto INSN_183A48AF1
                    endif

		            INSN_183A48691:
		            local13[2] = bone3

		            UnityEngine.Object object = RootMotion.Hierarchy.ContainsDuplicate(local13) //(Object[] objects)
		            ulong local17 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(object, local17) //(Object x, Object y)

		            if (boolean4 != False)
                        goto INSN_183A48A09
                    endif

		            UnityEngine.Vector3 position = .position
		            System.Single single = position.z

		            UnityEngine.Vector3 position2 = .position
		            System.Single single2 = position2.z

		            System.Boolean boolean5 = UnityEngine.Vector3.op_Equality()

		            if (boolean5 != False)
                        goto INSN_183A489F6
                    endif

		            UnityEngine.Vector3 position3 = .position
		            System.Single single3 = position3.z

		            UnityEngine.Vector3 position4 = .position
		            System.Single single4 = position4.z

		            System.Boolean boolean6 = UnityEngine.Vector3.op_Equality()

		            if (boolean6 != False)
                        goto INSN_183A489C8
                    endif
		            UnityEngine.Transform[] local35 = new UnityEngine.Transform[3]
		            local35[0] = bone1
		            local35[1] = bone2
		            local35[2] = bone3

		            System.Boolean boolean7 = RootMotion.Hierarchy.HierarchyIsValid(local35) //(Transform[] bones)

		            if (boolean7 == False)
                        goto INSN_183A48882
                    endif

		            INSN_183A48882:
		            System.String[] local39 = new System.String[6]
		            local39[0] = "BipedReferences limb hierarchy is invalid. Bone transforms in a limb do not belong to the same ancestry. Please make sure the bones are parented to each other. Bones: "

		            System.String name = bone1.name
		            local39[1] = name
		            local39[2] = ", "

		            System.String name2 = bone2.name
		            local39[3] = name2
		            local39[4] = ", "

		            System.String name3 = bone3.name
		            local39[5] = name3

		            System.String string = System.String.Concat(local39) //(String[] values)
		            errorMessage. = string

		            INSN_183A489C8:
		            errorMessage. = "Third bone's position equals second bone's position in the biped's limb."
		            return True

		            INSN_183A489F6:
		            errorMessage. = "Second bone's position equals first bone's position in the biped's limb."

		            INSN_183A48A09:

		            System.String name4 = .name

		            System.String string2 = System.String.Concat(name4, " is represented multiple times in the same BipedReferences limb.") //(String str0, String str1)
		            errorMessage. = string2
		        endif
                
		        errorMessage. = "Bone 3 of a BipedReferences limb is null."
		        return True
		    endif
            
		    errorMessage. = "Bone 2 of a BipedReferences limb is null."
		    return True
		endif
        
		errorMessage. = "Bone 1 of a BipedReferences limb is null."
		return True

		INSN_183A48AB1:

		INSN_183A48AD1:

		INSN_183A48AF1:



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean LimbWarning(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, System.String& warningMessage)

		UnityEngine.Vector3 position = .position

		UnityEngine.Vector3 position2 = .position

		UnityEngine.Vector3 position3 = .position

		UnityEngine.Vector3 position4 = .position

		UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] local24 = new System.String[5]

		if ("BipedReferences limb is completely stretched out in the initial pose. IK solver can not calculate the default bend plane for the limb. Please make sure you character's limbs are at least slightly bent in the initial pose. First bone: " == 0)
            goto INSN_183A48DE3
        endif

		if ("BipedReferences limb is completely stretched out in the initial pose. IK solver can not calculate the default bend plane for the limb. Please make sure you character's limbs are at least slightly bent in the initial pose. First bone: " == 0)
            goto INSN_183A48F2F
        endif

		INSN_183A48DE3:
		local24[0] = "BipedReferences limb is completely stretched out in the initial pose. IK solver can not calculate the default bend plane for the limb. Please make sure you character's limbs are at least slightly bent in the initial pose. First bone: "

		System.String name = bone1.name

		if (name == 0)
            goto INSN_183A48E26
        endif

		if (name == 0)
            goto INSN_183A48F4F
        endif

		INSN_183A48E26:
		local24[1] = name

		if (", second bone: " == 0)
            goto INSN_183A48E6A
        endif

		if (", second bone: " == 0)
            goto INSN_183A48F6F
        endif

		INSN_183A48E6A:
		local24[2] = ", second bone: "

		System.String name2 = bone2.name

		if (name2 == 0)
            goto INSN_183A48EAD
        endif

		if (name2 == 0)
            goto INSN_183A48F8F
        endif

		INSN_183A48EAD:
		local24[3] = name2

		if ("." == 0)
            goto INSN_183A48EF1
        endif

		if ("." == 0)
            goto INSN_183A48FAF
        endif

		INSN_183A48EF1:
		local24[4] = "."

		System.String string = System.String.Concat(local24) //(String[] values)
		warningMessage. = string
		throw new System.NullReferenceException()

		INSN_183A48F2F:

		INSN_183A48F4F:

		INSN_183A48F6F:

		INSN_183A48F8F:

		INSN_183A48FAF:



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean SpineError(RootMotion.BipedReferences references, System.String& errorMessage)
		ulong local2 = 0
		UnityEngine.Transform[] spine = references.spine

		if (spine.Length != local2)
		    UnityEngine.Transform[] spine2 = references.spine
		    System.Int32 length = spine2.Length

		    if (local2 < length)
		        UnityEngine.Transform transform = spine2[local2]
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local8) //(Object x, Object y)

		        if (boolean == False)
		            boolean += 1
		        endif
                

		        System.String string = transform.ToString()

		        System.String string2 = System.String.Concat("BipedReferences spine bone at index ", string, " is null.") //(String str0, String str1, String str2)
		        errorMessage. = string2
		        return True
		    endif
            

		    UnityEngine.Object object = RootMotion.Hierarchy.ContainsDuplicate(spine2) //(Object[] objects)

		    if (object != 0)
                goto INSN_183A4965D
            endif

		    INSN_183A4965D:
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local16 = 0

		    if (object == 0)
                goto INSN_183A49943
            endif
		    ulong local18 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(object, local18) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_183A498D0
            endif
		    UnityEngine.Transform[] spine3 = references.spine

		    System.Boolean boolean3 = RootMotion.Hierarchy.HierarchyIsValid(spine3) //(Transform[] bones)

		    if (boolean3 == False)
                goto INSN_183A498BA
            endif
		    UnityEngine.Transform[] spine4 = references.spine
		    System.Int32 length2 = spine4.Length

		    if (local2 >= length2)
                goto INSN_183A498F6
            endif

		    if (local2 != 0)
                goto INSN_183A4979F
            endif
		    UnityEngine.Transform local26 = spine4[0]

		    UnityEngine.Vector3 position = local2.position
		    UnityEngine.Transform pelvis = references.pelvis
		    System.Single single = position.z

		    UnityEngine.Vector3 position2 = local2.position

		    System.Boolean boolean4 = UnityEngine.Vector3.op_Equality()

		    INSN_183A4979F:

		    if (single == 0)
                goto INSN_183A4986A
            endif
		    UnityEngine.Transform[] spine5 = references.spine
		    System.Int32 length3 = spine5.Length

		    if (length3 <= 1)
                goto INSN_183A4986A
            endif
		    UnityEngine.Transform transform2 = spine5[single]

		    UnityEngine.Vector3 position3 = single.position
		    UnityEngine.Transform[] spine6 = references.spine
		    System.Single single2 = position3.z
		    UnityEngine.Transform transform3 = spine6[position3]

		    UnityEngine.Vector3 position4 = spine6.position

		    System.Boolean boolean5 = UnityEngine.Vector3.op_Equality()

		    if (boolean5 != False)
                goto INSN_183A4987F
            endif

		    INSN_183A4986A:

		    if (1 != 0)
                goto INSN_183A4987F
            endif
		    System.Single local49 = single2 + 1
		    single2 = local49

		    INSN_183A4987F:

		    System.String string3 = local49.ToString()

		    System.String string4 = System.String.Concat("Biped's spine bone nr ", string3, " position is the same as it's parent spine/pelvis bone's position. Please remove this bone from the spine.") //(String str0, String str1, String str2)
		    errorMessage. = string4

		    INSN_183A498BA:
		    errorMessage. = "BipedReferences spine hierarchy is invalid. Bone transforms in the spine do not belong to the same ancestry. Please make sure the bones are parented to each other."

		    INSN_183A498D0:

		    System.String name = .name

		    System.String string5 = System.String.Concat(name, " is represented multiple times in BipedReferences spine.") //(String str0, String str1)
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean SpineWarning(RootMotion.BipedReferences references, System.String& warningMessage)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean EyesError(RootMotion.BipedReferences references, System.String& errorMessage)
		ulong local2 = 0
		UnityEngine.Transform[] eyes = references.eyes

		if (eyes.Length != local2)
		    UnityEngine.Transform[] eyes2 = references.eyes
		    System.Int32 length = eyes2.Length

		    if (local2 < length)
		        UnityEngine.Transform transform = eyes2[local2]
		        ulong local8 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local8) //(Object x, Object y)

		        if (boolean == False)
		            local2 += 1
		        endif
                

		        System.String string = .ToString()

		        System.String string2 = System.String.Concat("BipedReferences eye bone at index ", string, " is null.") //(String str0, String str1, String str2)
		        errorMessage. = string2
		        return True
		    endif
            

		    UnityEngine.Object object = RootMotion.Hierarchy.ContainsDuplicate(eyes2) //(Object[] objects)

		    if (object == 0)
                goto INSN_183A47B48
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local16 = 0

		    if (object == 0)
                goto INSN_183A47BBA
            endif

		    INSN_183A47B48:
		    ulong local18 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(object, local18) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_183A47B9D
            endif

		    System.String name = object.name

		    System.String string3 = System.String.Concat(name, " is represented multiple times in BipedReferences eyes.") //(String str0, String str1)
		endif
        
		throw new System.NullReferenceException()

		INSN_183A47BBA:



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean EyesWarning(RootMotion.BipedReferences references, System.String& warningMessage)
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean RootHeightWarning(RootMotion.BipedReferences references, System.String& warningMessage)
		UnityEngine.Transform head = references.head
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(head, local4) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform head2 = references.head

		    UnityEngine.Vector3 position = head.position
		    UnityEngine.Transform leftFoot = references.leftFoot

		    UnityEngine.Vector3 position2 = head.position
		    UnityEngine.Transform root = references.root

		    UnityEngine.Quaternion rotation = head.rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    UnityEngine.Transform root2 = references.root

		    UnityEngine.Vector3 position3 = quaternion.position
		    UnityEngine.Transform leftFoot2 = references.leftFoot

		    UnityEngine.Vector3 position4 = quaternion.position
		    UnityEngine.Transform root3 = references.root

		    UnityEngine.Quaternion rotation2 = quaternion.rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Inverse(quaternion) //(Quaternion rotation)

		    UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		    warningMessage. = "Biped's root Transform's position should be at ground level relative to the character (at the character's feet not at it's pelvis)."
		    return True
		endif
        
		ulong local37 = 0
		return local37
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Boolean FacingAxisWarning(RootMotion.BipedReferences references, System.String& warningMessage)
		UnityEngine.Transform rightHand = references.rightHand

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform leftHand = references.leftHand

		UnityEngine.Vector3 position2 = .position
		UnityEngine.Transform rightFoot = references.rightFoot

		UnityEngine.Vector3 position3 = .position
		UnityEngine.Transform leftFoot = references.leftFoot

		UnityEngine.Vector3 position4 = .position

		UnityEngine.Vector3 normalized = .normalized
		UnityEngine.Transform root = references.root

		UnityEngine.Vector3 right = .right

		UnityEngine.Vector3 normalized2 = .normalized
		UnityEngine.Transform root2 = references.root

		UnityEngine.Vector3 right2 = .right
		ulong local33 = 0
		  =  * .
		  =  * .
		  =  * .

		if (local33 <= )
		      =  * .
		      =  * .
		      =  * .

		    if (local33 <= )
		        ulong local34 = 0
		        return local34
		    endif
            
		    warningMessage. = "Biped does not seem to be facing it's forward axis. Please make sure that in the initial pose the character is facing towards the positive Z axis of the Biped root gameobject."
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	static System.Single GetVerticalOffset(UnityEngine.Vector3 p1, UnityEngine.Vector3 p2, UnityEngine.Quaternion rotation)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		System.Single single = p1.z
		System.Single single2 = p2.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.y
		return single3



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedReferences
	System.Void .ctor()
		ulong local1 = 0
		UnityEngine.Transform[] local2 = new UnityEngine.Transform[local1]
		this.spine = local2
		ulong local3 = 0
		UnityEngine.Transform[] local4 = new UnityEngine.Transform[local3]
		this.eyes = local4

		base..ctor()
		return


