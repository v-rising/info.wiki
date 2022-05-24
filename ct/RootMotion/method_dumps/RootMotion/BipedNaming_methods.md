Type: BipedNaming


	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static UnityEngine.Transform[] GetBonesOfType(RootMotion.BipedNaming/BoneType boneType, UnityEngine.Transform[] bones)
		System.Int32 local2 = boneType.value__
		ulong local3 = 0
		UnityEngine.Transform[] local4 = new UnityEngine.Transform[local3]
		ulong local5 = 0
		System.Int32 length = bones.Length

		if (local5 < length)
		    UnityEngine.Transform transform = bones[local5]
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local9) //(Object x, Object y)

		    if (boolean != False)

		        System.String name = transform.name

		        RootMotion.BipedNaming/BoneType boneType = RootMotion.BipedNaming.GetBoneType(name) //(String boneName)

		        if (boneType == local2)
		            System.Int32 length2 = local4.Length
		            length2 += 1

		            System.Array.Resize<UnityEngine.Transform>()
		            System.Int32 length3 = local4.Length
		            throw new System.IndexOutOfRangeException()
		        endif
                
		        local5 += 1
		    endif
            
		    return local4
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static UnityEngine.Transform[] GetBonesOfSide(RootMotion.BipedNaming/BoneSide boneSide, UnityEngine.Transform[] bones)
		System.Int32 local2 = boneSide.value__
		ulong local3 = 0
		UnityEngine.Transform[] local4 = new UnityEngine.Transform[local3]
		ulong local5 = 0
		System.Int32 length = bones.Length

		if (local5 < length)
		    UnityEngine.Transform transform = bones[local5]
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local9) //(Object x, Object y)

		    if (boolean != False)

		        System.String name = transform.name

		        RootMotion.BipedNaming/BoneSide boneSide = RootMotion.BipedNaming.GetBoneSide(name) //(String boneName)

		        if (boneSide == local2)
		            System.Int32 length2 = local4.Length
		            length2 += 1

		            System.Array.Resize<UnityEngine.Transform>()
		            System.Int32 length3 = local4.Length
		            throw new System.IndexOutOfRangeException()
		        endif
                
		        local5 += 1
		    endif
            
		    return local4
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static UnityEngine.Transform[] GetBonesOfTypeAndSide(RootMotion.BipedNaming/BoneType boneType, RootMotion.BipedNaming/BoneSide boneSide, UnityEngine.Transform[] bones)
		System.Int32 local3 = boneSide.value__
		System.Int32 local4 = boneType.value__

		UnityEngine.Transform[] bonesOfType = RootMotion.BipedNaming.GetBonesOfType()
		ulong local7 = 0
		UnityEngine.Transform[] local8 = new UnityEngine.Transform[local7]
		ulong local9 = 0
		System.Int32 length = bonesOfType.Length

		if (local9 < length)
		    UnityEngine.Transform transform = bonesOfType[local9]
		    ulong local13 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(transform, local13) //(Object x, Object y)

		    if (boolean != False)

		        System.String name = transform.name

		        RootMotion.BipedNaming/BoneSide boneSide = RootMotion.BipedNaming.GetBoneSide(name) //(String boneName)

		        if (boneSide == local3)
		            System.Int32 length2 = local8.Length
		            length2 += 1

		            System.Array.Resize<UnityEngine.Transform>()
		            System.Int32 length3 = local8.Length
		            throw new System.IndexOutOfRangeException()
		        endif
                
		        local9 += 1
		    endif
            
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static UnityEngine.Transform GetFirstBoneOfTypeAndSide(RootMotion.BipedNaming/BoneType boneType, RootMotion.BipedNaming/BoneSide boneSide, UnityEngine.Transform[] bones)
		System.Int32 local3 = boneSide.value__
		System.Int32 local4 = boneType.value__

		UnityEngine.Transform[] bonesOfTypeAndSide = RootMotion.BipedNaming.GetBonesOfTypeAndSide()
		System.Int32 length = bonesOfTypeAndSide.Length

		if (length != 0)
		    UnityEngine.Transform local8 = bonesOfTypeAndSide[0]
		    return local8
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static UnityEngine.Transform GetNamingMatch(UnityEngine.Transform[] transforms, System.String[][] namings)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 length = transforms.Length

		if (local3 < length)
		    ulong local5 = 0
		    UnityEngine.Transform transform = transforms[local2]

		    if (local5 >= namings.Length)
                goto INSN_18516EE2D
            endif
		    System.String[] stringArray = namings[local5]

		    System.String name = transform.name

		    System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(name, stringArray) //(String boneName, String[] namingConvention)

		    if (boolean != False)
		        local5 += 1
		    endwhile
            
		    goto INSN_18516EE52
            
		    local2 += 1

		    INSN_18516EE2D:
		    return transform
		endif
        

		INSN_18516EE52:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static RootMotion.BipedNaming/BoneType GetBoneType(System.String boneName)
		System.String[] typeSpine = RootMotion.BipedNaming.typeSpine

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeSpine) //(String boneName, String[] namingConvention)

		if (boolean != False)
		    System.String[] typeExcludeSpine = RootMotion.BipedNaming.typeExcludeSpine

		    System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeSpine) //(String boneName, String[] namingConvention)

		    if (boolean2 == False)
		        return 1
		    endif
            
		    System.String[] typeHead = RootMotion.BipedNaming.typeHead

		    System.Boolean boolean3 = RootMotion.BipedNaming.matchesNaming(boneName, typeHead) //(String boneName, String[] namingConvention)

		    if (boolean3 == False)
                goto INSN_18516E3BB
            endif
		    System.String[] typeExcludeHead = RootMotion.BipedNaming.typeExcludeHead

		    System.Boolean boolean4 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeHead) //(String boneName, String[] namingConvention)

		    if (boolean4 != False)
                goto INSN_18516E3BB
            endif
		    return 2

		    INSN_18516E3BB:
		    System.String[] typeArm = RootMotion.BipedNaming.typeArm

		    System.Boolean boolean5 = RootMotion.BipedNaming.matchesNaming(boneName, typeArm) //(String boneName, String[] namingConvention)

		    if (boolean5 == False)
                goto INSN_18516E48E
            endif
		    System.String[] typeExcludeArm = RootMotion.BipedNaming.typeExcludeArm

		    System.Boolean boolean6 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeArm) //(String boneName, String[] namingConvention)

		    if (boolean6 != False)
                goto INSN_18516E48E
            endif
		    return 3

		    INSN_18516E48E:
		    System.String[] typeLeg = RootMotion.BipedNaming.typeLeg

		    System.Boolean boolean7 = RootMotion.BipedNaming.matchesNaming(boneName, typeLeg) //(String boneName, String[] namingConvention)

		    if (boolean7 == False)
                goto INSN_18516E561
            endif
		    System.String[] typeExcludeLeg = RootMotion.BipedNaming.typeExcludeLeg

		    System.Boolean boolean8 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeLeg) //(String boneName, String[] namingConvention)

		    if (boolean8 != False)
                goto INSN_18516E561
            endif
		    return 4

		    INSN_18516E561:
		    System.String[] typeTail = RootMotion.BipedNaming.typeTail

		    System.Boolean boolean9 = RootMotion.BipedNaming.matchesNaming(boneName, typeTail) //(String boneName, String[] namingConvention)

		    if (boolean9 == False)
                goto INSN_18516E634
            endif
		    System.String[] typeExcludeTail = RootMotion.BipedNaming.typeExcludeTail

		    System.Boolean boolean10 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeTail) //(String boneName, String[] namingConvention)

		    if (boolean10 != False)
                goto INSN_18516E634
            endif
		    return 5

		    INSN_18516E634:
		    System.String[] typeEye = RootMotion.BipedNaming.typeEye

		    System.Boolean boolean11 = RootMotion.BipedNaming.matchesNaming(boneName, typeEye) //(String boneName, String[] namingConvention)

		    if (boolean11 == False)
                goto INSN_18516E707
            endif
		    System.String[] typeExcludeEye = RootMotion.BipedNaming.typeExcludeEye

		    System.Boolean boolean12 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeEye) //(String boneName, String[] namingConvention)

		    if (boolean12 != False)
                goto INSN_18516E707
            endif
		    return 6

		    INSN_18516E707:
		    ulong local37 = 0
		    return local37



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static RootMotion.BipedNaming/BoneSide GetBoneSide(System.String boneName)
		System.String[] typeLeft = RootMotion.BipedNaming.typeLeft

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeLeft) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    System.Int32 m_stringLength = boneName.m_stringLength
		    System.Int32 1 = 1

		    System.String string = boneName.Substring(m_stringLength, 1) //(Int32 startIndex, Int32 length)

		    System.Boolean boolean2 = System.String.Equals(string, "L") //(String a, String b)

		    if (boolean2 == False)
		        ulong local10 = 0
		        System.Int32 1 = 1

		        System.String string2 = boneName.Substring(local10, 1) //(Int32 startIndex, Int32 length)

		        System.Boolean boolean3 = System.String.Equals(string2, "L") //(String a, String b)

		        if (boolean3 == False)
		            System.String[] typeRight = RootMotion.BipedNaming.typeRight

		            System.Boolean boolean4 = RootMotion.BipedNaming.matchesNaming(boneName, typeRight) //(String boneName, String[] namingConvention)

		            if (boolean4 == False)
		                System.Int32 m_stringLength2 = boneName.m_stringLength
		                System.Int32 1 = 1

		                System.String string3 = boneName.Substring(m_stringLength2, 1) //(Int32 startIndex, Int32 length)

		                System.Boolean boolean5 = System.String.Equals(string3, "R") //(String a, String b)

		                if (boolean5 == False)
		                    ulong local23 = 0
		                    System.Int32 1 = 1

		                    System.String string4 = boneName.Substring(local23, 1) //(Int32 startIndex, Int32 length)

		                    System.Boolean boolean6 = System.String.Equals(string4, "R") //(String a, String b)

		                    if (boolean6 == False)
		                        ulong local27 = 0
		                        return local27
		                    endif
                            
		                    return 2
		                endif
                        
		                return 1
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static UnityEngine.Transform GetBone(UnityEngine.Transform[] transforms, RootMotion.BipedNaming/BoneType boneType, RootMotion.BipedNaming/BoneSide boneSide, System.String[][] namings)
		System.Int32 local4 = boneSide.value__
		System.Int32 local5 = boneType.value__

		UnityEngine.Transform[] bonesOfTypeAndSide = RootMotion.BipedNaming.GetBonesOfTypeAndSide()

		UnityEngine.Transform namingMatch = RootMotion.BipedNaming.GetNamingMatch(bonesOfTypeAndSide, namings) //(Transform[] transforms, String[][] namings)
		return namingMatch



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isLeft(System.String boneName)
		System.String[] typeLeft = RootMotion.BipedNaming.typeLeft

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeLeft) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    System.Int32 m_stringLength = boneName.m_stringLength
		    System.Int32 1 = 1

		    System.String string = boneName.Substring(m_stringLength, 1) //(Int32 startIndex, Int32 length)

		    System.Boolean boolean2 = System.String.Equals(string, "L") //(String a, String b)

		    if (boolean2 == False)
		        ulong local10 = 0
		        System.Int32 1 = 1

		        System.String string2 = boneName.Substring(local10, 1) //(Int32 startIndex, Int32 length)

		        System.Boolean boolean3 = System.String.Equals(string2, "L") //(String a, String b)
		        return boolean3
		    endif
            
		    return True
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isRight(System.String boneName)
		System.String[] typeRight = RootMotion.BipedNaming.typeRight

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeRight) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    System.Int32 m_stringLength = boneName.m_stringLength
		    System.Int32 1 = 1

		    System.String string = boneName.Substring(m_stringLength, 1) //(Int32 startIndex, Int32 length)

		    System.Boolean boolean2 = System.String.Equals(string, "R") //(String a, String b)

		    if (boolean2 == False)
		        ulong local10 = 0
		        System.Int32 1 = 1

		        System.String string2 = boneName.Substring(local10, 1) //(Int32 startIndex, Int32 length)

		        System.Boolean boolean3 = System.String.Equals(string2, "R") //(String a, String b)
		        return boolean3
		    endif
            
		    return True
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isSpine(System.String boneName)
		System.String[] typeSpine = RootMotion.BipedNaming.typeSpine

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeSpine) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] typeExcludeSpine = RootMotion.BipedNaming.typeExcludeSpine

		System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeSpine) //(String boneName, String[] namingConvention)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isHead(System.String boneName)
		System.String[] typeHead = RootMotion.BipedNaming.typeHead

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeHead) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] typeExcludeHead = RootMotion.BipedNaming.typeExcludeHead

		System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeHead) //(String boneName, String[] namingConvention)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isArm(System.String boneName)
		System.String[] typeArm = RootMotion.BipedNaming.typeArm

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeArm) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] typeExcludeArm = RootMotion.BipedNaming.typeExcludeArm

		System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeArm) //(String boneName, String[] namingConvention)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isLeg(System.String boneName)
		System.String[] typeLeg = RootMotion.BipedNaming.typeLeg

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeLeg) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] typeExcludeLeg = RootMotion.BipedNaming.typeExcludeLeg

		System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeLeg) //(String boneName, String[] namingConvention)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isTail(System.String boneName)
		System.String[] typeTail = RootMotion.BipedNaming.typeTail

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeTail) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] typeExcludeTail = RootMotion.BipedNaming.typeExcludeTail

		System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeTail) //(String boneName, String[] namingConvention)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isEye(System.String boneName)
		System.String[] typeEye = RootMotion.BipedNaming.typeEye

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeEye) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    return boolean
		endif
        
		System.String[] typeExcludeEye = RootMotion.BipedNaming.typeExcludeEye

		System.Boolean boolean2 = RootMotion.BipedNaming.excludesNaming(boneName, typeExcludeEye) //(String boneName, String[] namingConvention)
		System.Boolean local7 = boolean2 == False
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean isTypeExclude(System.String boneName)
		System.String[] typeExclude = RootMotion.BipedNaming.typeExclude

		System.Boolean boolean = RootMotion.BipedNaming.matchesNaming(boneName, typeExclude) //(String boneName, String[] namingConvention)
		return boolean



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean matchesNaming(System.String boneName, System.String[] namingConvention)
		System.String[] typeExclude = RootMotion.BipedNaming.typeExclude

		System.Boolean boolean = RootMotion.BipedNaming.excludesNaming(boneName, typeExclude) //(String boneName, String[] namingConvention)

		if (boolean == False)
		    ulong local5 = 0
		    System.Int32 length = namingConvention.Length

		    if (local5 < length)
		        System.String string = namingConvention[local5]

		        System.Boolean boolean2 = boneName.Contains(string) //(String value)

		        if (boolean2 == False)
		            local5 += 1
		        endif
                
		        return True
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean excludesNaming(System.String boneName, System.String[] namingConvention)
		ulong local2 = 0
		System.Int32 length = namingConvention.Length

		if (local2 < length)
		    System.String string = namingConvention[local2]

		    System.Boolean boolean = boneName.Contains(string) //(String value)

		    if (boolean == False)
		        local2 += 1
		    endif
            
		    return True
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean matchesLastLetter(System.String boneName, System.String[] namingConvention)
		ulong local2 = 0
		System.Int32 length = namingConvention.Length

		if (local2 < length)
		    System.String string = namingConvention[local2]

		    System.Boolean boolean = RootMotion.BipedNaming.LastLetterIs(boneName, string) //(String boneName, String letter)

		    if (boolean == False)
		        local2 += 1
		    endif
            
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Boolean LastLetterIs(System.String boneName, System.String letter)
		System.Int32 m_stringLength = boneName.m_stringLength
		System.Int32 1 = 1

		System.String string = boneName.Substring(m_stringLength, 1) //(Int32 startIndex, Int32 length)

		System.Boolean boolean = System.String.Equals(string, letter) //(String a, String b)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.String firstLetter(System.String boneName)
		return ""
		ulong local2 = 0
		System.Int32 1 = 1

		System.String string = boneName.Substring(local2, 1) //(Int32 startIndex, Int32 length)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.String lastLetter(System.String boneName)
		System.Int32 m_stringLength = boneName.m_stringLength
		return ""
		System.Int32 1 = 1

		System.String string = boneName.Substring(m_stringLength, 1) //(Int32 startIndex, Int32 length)
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.BipedNaming
	static System.Void .cctor()
		System.Int64 local0 = 9
		System.String[] local1 = new System.String[9]

		if (" L " != 0)

		    if (" L " == 0)
                goto INSN_18517185E
            endif
		endif
        
		local1[0] = " L "

		if ("_L_" == 0)
            goto INSN_18516F446
        endif

		if ("_L_" == 0)
            goto INSN_18517187E
        endif

		INSN_18516F446:
		local1[1] = "_L_"

		if ("-L-" == 0)
            goto INSN_18516F48A
        endif

		if ("-L-" == 0)
            goto INSN_18517189E
        endif

		INSN_18516F48A:
		local1[2] = "-L-"

		if (" l " == 0)
            goto INSN_18516F4CE
        endif

		if (" l " == 0)
            goto INSN_1851718BE
        endif

		INSN_18516F4CE:
		local1[3] = " l "

		if ("_l_" == 0)
            goto INSN_18516F512
        endif

		if ("_l_" == 0)
            goto INSN_1851718DE
        endif

		INSN_18516F512:
		local1[4] = "_l_"

		if ("-l-" == 0)
            goto INSN_18516F556
        endif

		if ("-l-" == 0)
            goto INSN_1851718FE
        endif

		INSN_18516F556:
		local1[5] = "-l-"

		if ("Left" == 0)
            goto INSN_18516F59A
        endif

		if ("Left" == 0)
            goto INSN_18517191E
        endif

		INSN_18516F59A:
		local1[6] = "Left"

		if ("left" == 0)
            goto INSN_18516F5DE
        endif

		if ("left" == 0)
            goto INSN_18517193E
        endif

		INSN_18516F5DE:
		local1[7] = "left"

		if ("CATRigL" == 0)
            goto INSN_18516F622
        endif

		if ("CATRigL" == 0)
            goto INSN_18517195E
        endif

		INSN_18516F622:
		local1[8] = "CATRigL"
		RootMotion.BipedNaming.typeLeft = local1
		System.Int64 local2 = 9
		System.String[] local3 = new System.String[9]

		if (" R " == 0)
            goto INSN_18516F69C
        endif

		if (" R " == 0)
            goto INSN_18517197E
        endif

		INSN_18516F69C:
		local3[0] = " R "

		if ("_R_" == 0)
            goto INSN_18516F6E0
        endif

		if ("_R_" == 0)
            goto INSN_18517199E
        endif

		INSN_18516F6E0:
		local3[1] = "_R_"

		if ("-R-" == 0)
            goto INSN_18516F724
        endif

		if ("-R-" == 0)
            goto INSN_1851719BE
        endif

		INSN_18516F724:
		local3[2] = "-R-"

		if (" r " == 0)
            goto INSN_18516F768
        endif

		if (" r " == 0)
            goto INSN_1851719DE
        endif

		INSN_18516F768:
		local3[3] = " r "

		if ("_r_" == 0)
            goto INSN_18516F7AC
        endif

		if ("_r_" == 0)
            goto INSN_1851719FE
        endif

		INSN_18516F7AC:
		local3[4] = "_r_"

		if ("-r-" == 0)
            goto INSN_18516F7F0
        endif

		if ("-r-" == 0)
            goto INSN_185171A1E
        endif

		INSN_18516F7F0:
		local3[5] = "-r-"

		if ("Right" == 0)
            goto INSN_18516F834
        endif

		if ("Right" == 0)
            goto INSN_185171A3E
        endif

		INSN_18516F834:
		local3[6] = "Right"

		if ("right" == 0)
            goto INSN_18516F878
        endif

		if ("right" == 0)
            goto INSN_185171A5E
        endif

		INSN_18516F878:
		local3[7] = "right"

		if ("CATRigR" == 0)
            goto INSN_18516F8BC
        endif

		if ("CATRigR" == 0)
            goto INSN_185171A7E
        endif

		INSN_18516F8BC:
		local3[8] = "CATRigR"
		 += 8
		RootMotion.BipedNaming.typeLeft = local3
		System.Int64 local4 = 16
		System.String[] local5 = new System.String[16]

		if ("Spine" == 0)
            goto INSN_18516F93A
        endif

		if ("Spine" == 0)
            goto INSN_185171A9E
        endif

		INSN_18516F93A:
		local5[0] = "Spine"

		if ("spine" == 0)
            goto INSN_18516F97E
        endif

		if ("spine" == 0)
            goto INSN_185171ABE
        endif

		INSN_18516F97E:
		local5[1] = "spine"

		if ("Pelvis" == 0)
            goto INSN_18516F9C2
        endif

		if ("Pelvis" == 0)
            goto INSN_185171ADE
        endif

		INSN_18516F9C2:
		local5[2] = "Pelvis"

		if ("pelvis" == 0)
            goto INSN_18516FA06
        endif

		if ("pelvis" == 0)
            goto INSN_185171AFE
        endif

		INSN_18516FA06:
		local5[3] = "pelvis"

		if ("Root" == 0)
            goto INSN_18516FA4A
        endif

		if ("Root" == 0)
            goto INSN_185171B1E
        endif

		INSN_18516FA4A:
		local5[4] = "Root"

		if ("root" == 0)
            goto INSN_18516FA8E
        endif

		if ("root" == 0)
            goto INSN_185171B3E
        endif

		INSN_18516FA8E:
		local5[5] = "root"

		if ("Torso" == 0)
            goto INSN_18516FAD2
        endif

		if ("Torso" == 0)
            goto INSN_185171B5E
        endif

		INSN_18516FAD2:
		local5[6] = "Torso"

		if ("torso" == 0)
            goto INSN_18516FB16
        endif

		if ("torso" == 0)
            goto INSN_185171B7E
        endif

		INSN_18516FB16:
		local5[7] = "torso"

		if ("Body" == 0)
            goto INSN_18516FB5A
        endif

		if ("Body" == 0)
            goto INSN_185171B9E
        endif

		INSN_18516FB5A:
		local5[8] = "Body"

		if ("body" == 0)
            goto INSN_18516FB9E
        endif

		if ("body" == 0)
            goto INSN_185171BBE
        endif

		INSN_18516FB9E:
		local5[9] = "body"

		if ("Hips" == 0)
            goto INSN_18516FBE2
        endif

		if ("Hips" == 0)
            goto INSN_185171BDE
        endif

		INSN_18516FBE2:
		local5[10] = "Hips"

		if ("hips" == 0)
            goto INSN_18516FC26
        endif

		if ("hips" == 0)
            goto INSN_185171BFE
        endif

		INSN_18516FC26:
		local5[11] = "hips"

		if ("Neck" == 0)
            goto INSN_18516FC6A
        endif

		if ("Neck" == 0)
            goto INSN_185171C1E
        endif

		INSN_18516FC6A:
		local5[12] = "Neck"

		if ("neck" == 0)
            goto INSN_18516FCB1
        endif

		if ("neck" == 0)
            goto INSN_185171C3E
        endif

		INSN_18516FCB1:
		local5[13] = "neck"

		if ("Chest" == 0)
            goto INSN_18516FCF8
        endif

		if ("Chest" == 0)
            goto INSN_185171C5E
        endif

		INSN_18516FCF8:
		local5[14] = "Chest"

		if ("chest" == 0)
            goto INSN_18516FD3F
        endif

		if ("chest" == 0)
            goto INSN_185171C7E
        endif

		INSN_18516FD3F:
		local5[15] = "chest"
		 += 16
		RootMotion.BipedNaming.typeLeft = local5
		System.Int64 local6 = 2
		System.String[] local7 = new System.String[2]

		if ("Head" == 0)
            goto INSN_18516FDC0
        endif

		if ("Head" == 0)
            goto INSN_185171C9E
        endif

		INSN_18516FDC0:
		local7[0] = "Head"

		if ("head" == 0)
            goto INSN_18516FE04
        endif

		if ("head" == 0)
            goto INSN_185171CBE
        endif

		INSN_18516FE04:
		local7[1] = "head"
		 += 24
		RootMotion.BipedNaming.typeLeft = local7
		System.Int64 local8 = 10
		System.String[] local9 = new System.String[10]

		if ("Arm" == 0)
            goto INSN_18516FE82
        endif

		if ("Arm" == 0)
            goto INSN_185171CDE
        endif

		INSN_18516FE82:
		local9[0] = "Arm"

		if ("arm" == 0)
            goto INSN_18516FEC6
        endif

		if ("arm" == 0)
            goto INSN_185171CFE
        endif

		INSN_18516FEC6:
		local9[1] = "arm"

		if ("Hand" == 0)
            goto INSN_18516FF0A
        endif

		if ("Hand" == 0)
            goto INSN_185171D1E
        endif

		INSN_18516FF0A:
		local9[2] = "Hand"

		if ("hand" == 0)
            goto INSN_18516FF4E
        endif

		if ("hand" == 0)
            goto INSN_185171D3E
        endif

		INSN_18516FF4E:
		local9[3] = "hand"

		if ("Wrist" == 0)
            goto INSN_18516FF92
        endif

		if ("Wrist" == 0)
            goto INSN_185171D5E
        endif

		INSN_18516FF92:
		local9[4] = "Wrist"

		if ("Wrist" == 0)
            goto INSN_18516FFD6
        endif

		if ("Wrist" == 0)
            goto INSN_185171D7E
        endif

		INSN_18516FFD6:
		local9[5] = "Wrist"

		if ("Elbow" == 0)
            goto INSN_18517001A
        endif

		if ("Elbow" == 0)
            goto INSN_185171D9E
        endif

		INSN_18517001A:
		local9[6] = "Elbow"

		if ("elbow" == 0)
            goto INSN_18517005E
        endif

		if ("elbow" == 0)
            goto INSN_185171DBE
        endif

		INSN_18517005E:
		local9[7] = "elbow"

		if ("Palm" == 0)
            goto INSN_1851700A2
        endif

		if ("Palm" == 0)
            goto INSN_185171DDE
        endif

		INSN_1851700A2:
		local9[8] = "Palm"

		if ("palm" == 0)
            goto INSN_1851700E6
        endif

		if ("palm" == 0)
            goto INSN_185171DFE
        endif

		INSN_1851700E6:
		local9[9] = "palm"
		 += 32
		RootMotion.BipedNaming.typeLeft = local9
		System.Int64 local10 = 16
		System.String[] local11 = new System.String[16]

		if ("Leg" == 0)
            goto INSN_185170164
        endif

		if ("Leg" == 0)
            goto INSN_185171E1E
        endif

		INSN_185170164:
		local11[0] = "Leg"

		if ("leg" == 0)
            goto INSN_1851701A8
        endif

		if ("leg" == 0)
            goto INSN_185171E3E
        endif

		INSN_1851701A8:
		local11[1] = "leg"

		if ("Thigh" == 0)
            goto INSN_1851701EC
        endif

		if ("Thigh" == 0)
            goto INSN_185171E5E
        endif

		INSN_1851701EC:
		local11[2] = "Thigh"

		if ("thigh" == 0)
            goto INSN_185170230
        endif

		if ("thigh" == 0)
            goto INSN_185171E7E
        endif

		INSN_185170230:
		local11[3] = "thigh"


