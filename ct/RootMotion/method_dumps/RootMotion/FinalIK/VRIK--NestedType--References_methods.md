Type: References


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK/References
	UnityEngine.Transform[] GetTransforms()
		UnityEngine.Transform[] local1 = new UnityEngine.Transform[22]
		UnityEngine.Transform root = this.root

		if (root != 0)

		    if (local1 == 0)
                goto INSN_185E5D0C6
            endif
		endif
        
		local1[0] = root
		UnityEngine.Transform pelvis = this.pelvis

		if (pelvis == 0)
            goto INSN_185E5CBD6
        endif

		if (local1 == 0)
            goto INSN_185E5D0E6
        endif

		INSN_185E5CBD6:
		local1[1] = pelvis
		UnityEngine.Transform spine = this.spine

		if (spine == 0)
            goto INSN_185E5CC10
        endif

		if (local1 == 0)
            goto INSN_185E5D106
        endif

		INSN_185E5CC10:
		local1[2] = spine
		UnityEngine.Transform chest = this.chest

		if (chest == 0)
            goto INSN_185E5CC4A
        endif

		if (local1 == 0)
            goto INSN_185E5D126
        endif

		INSN_185E5CC4A:
		local1[3] = chest
		UnityEngine.Transform neck = this.neck

		if (neck == 0)
            goto INSN_185E5CC84
        endif

		if (local1 == 0)
            goto INSN_185E5D146
        endif

		INSN_185E5CC84:
		local1[4] = neck
		UnityEngine.Transform head = this.head

		if (head == 0)
            goto INSN_185E5CCBE
        endif

		if (local1 == 0)
            goto INSN_185E5D166
        endif

		INSN_185E5CCBE:
		local1[5] = head
		UnityEngine.Transform leftShoulder = this.leftShoulder

		if (leftShoulder == 0)
            goto INSN_185E5CCF8
        endif

		if (local1 == 0)
            goto INSN_185E5D186
        endif

		INSN_185E5CCF8:
		local1[6] = leftShoulder
		UnityEngine.Transform leftUpperArm = this.leftUpperArm

		if (leftUpperArm == 0)
            goto INSN_185E5CD32
        endif

		if (local1 == 0)
            goto INSN_185E5D1A6
        endif

		INSN_185E5CD32:
		local1[7] = leftUpperArm
		UnityEngine.Transform leftForearm = this.leftForearm

		if (leftForearm == 0)
            goto INSN_185E5CD6C
        endif

		if (local1 == 0)
            goto INSN_185E5D1C6
        endif

		INSN_185E5CD6C:
		local1[8] = leftForearm
		UnityEngine.Transform leftHand = this.leftHand

		if (leftHand == 0)
            goto INSN_185E5CDA6
        endif

		if (local1 == 0)
            goto INSN_185E5D1E6
        endif

		INSN_185E5CDA6:
		local1[9] = leftHand
		UnityEngine.Transform rightShoulder = this.rightShoulder

		if (rightShoulder == 0)
            goto INSN_185E5CDE0
        endif

		if (local1 == 0)
            goto INSN_185E5D206
        endif

		INSN_185E5CDE0:
		local1[10] = rightShoulder
		UnityEngine.Transform rightUpperArm = this.rightUpperArm

		if (rightUpperArm == 0)
            goto INSN_185E5CE1A
        endif

		if (local1 == 0)
            goto INSN_185E5D226
        endif

		INSN_185E5CE1A:
		local1[11] = rightUpperArm
		UnityEngine.Transform rightForearm = this.rightForearm

		if (rightForearm == 0)
            goto INSN_185E5CE54
        endif

		if (local1 == 0)
            goto INSN_185E5D246
        endif

		INSN_185E5CE54:
		local1[12] = rightForearm
		UnityEngine.Transform rightHand = this.rightHand

		if (rightHand == 0)
            goto INSN_185E5CE91
        endif

		if (local1 == 0)
            goto INSN_185E5D266
        endif

		INSN_185E5CE91:
		local1[13] = rightHand
		UnityEngine.Transform leftThigh = this.leftThigh

		if (leftThigh == 0)
            goto INSN_185E5CED1
        endif

		if (local1 == 0)
            goto INSN_185E5D286
        endif

		INSN_185E5CED1:
		local1[14] = leftThigh
		UnityEngine.Transform leftCalf = this.leftCalf

		if (leftCalf == 0)
            goto INSN_185E5CF11
        endif

		if (local1 == 0)
            goto INSN_185E5D2A6
        endif

		INSN_185E5CF11:
		local1[15] = leftCalf
		UnityEngine.Transform leftFoot = this.leftFoot

		if (leftFoot == 0)
            goto INSN_185E5CF51
        endif

		if (local1 == 0)
            goto INSN_185E5D2C6
        endif

		INSN_185E5CF51:
		local1[16] = leftFoot
		UnityEngine.Transform leftToes = this.leftToes

		if (leftToes == 0)
            goto INSN_185E5CF91
        endif

		if (local1 == 0)
            goto INSN_185E5D2E6
        endif

		INSN_185E5CF91:
		local1[17] = leftToes
		UnityEngine.Transform rightThigh = this.rightThigh

		if (rightThigh == 0)
            goto INSN_185E5CFD1
        endif

		if (local1 == 0)
            goto INSN_185E5D306
        endif

		INSN_185E5CFD1:
		local1[18] = rightThigh
		UnityEngine.Transform rightCalf = this.rightCalf

		if (rightCalf == 0)
            goto INSN_185E5D011
        endif

		if (local1 == 0)
            goto INSN_185E5D326
        endif

		INSN_185E5D011:
		local1[19] = rightCalf
		UnityEngine.Transform rightFoot = this.rightFoot

		if (rightFoot == 0)
            goto INSN_185E5D051
        endif

		if (local1 == 0)
            goto INSN_185E5D346
        endif

		INSN_185E5D051:
		local1[20] = rightFoot
		UnityEngine.Transform rightToes = this.rightToes

		if (rightToes == 0)
            goto INSN_185E5D091
        endif

		if (local1 == 0)
            goto INSN_185E5D366
        endif

		INSN_185E5D091:
		local1[21] = rightToes
		return local1
		throw new System.NullReferenceException()

		INSN_185E5D0C6:

		INSN_185E5D0E6:

		INSN_185E5D106:

		INSN_185E5D126:

		INSN_185E5D146:

		INSN_185E5D166:

		INSN_185E5D186:

		INSN_185E5D1A6:

		INSN_185E5D1C6:

		INSN_185E5D1E6:

		INSN_185E5D206:

		INSN_185E5D226:

		INSN_185E5D246:

		INSN_185E5D266:

		INSN_185E5D286:

		INSN_185E5D2A6:

		INSN_185E5D2C6:

		INSN_185E5D2E6:

		INSN_185E5D306:

		INSN_185E5D326:

		INSN_185E5D346:

		INSN_185E5D366:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK/References
	System.Boolean get_isFilled()
		UnityEngine.Transform root = this.root
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(root, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform pelvis = this.pelvis
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(pelvis, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform spine = this.spine
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(spine, local11) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Transform head = this.head
		            ulong local15 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(head, local15) //(Object x, Object y)

		            if (boolean4 == False)
		                UnityEngine.Transform leftUpperArm = this.leftUpperArm
		                ulong local19 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(leftUpperArm, local19) //(Object x, Object y)

		                if (boolean5 == False)
		                    UnityEngine.Transform leftForearm = this.leftForearm
		                    ulong local23 = 0

		                    System.Boolean boolean6 = UnityEngine.Object.op_Equality(leftForearm, local23) //(Object x, Object y)

		                    if (boolean6 == False)
		                        UnityEngine.Transform leftHand = this.leftHand
		                        ulong local27 = 0

		                        System.Boolean boolean7 = UnityEngine.Object.op_Equality(leftHand, local27) //(Object x, Object y)

		                        if (boolean7 == False)
		                            UnityEngine.Transform rightUpperArm = this.rightUpperArm
		                            ulong local31 = 0

		                            System.Boolean boolean8 = UnityEngine.Object.op_Equality(rightUpperArm, local31) //(Object x, Object y)

		                            if (boolean8 == False)
		                                UnityEngine.Transform rightForearm = this.rightForearm
		                                ulong local35 = 0

		                                System.Boolean boolean9 = UnityEngine.Object.op_Equality(rightForearm, local35) //(Object x, Object y)

		                                if (boolean9 == False)
		                                    UnityEngine.Transform rightHand = this.rightHand
		                                    ulong local39 = 0

		                                    System.Boolean boolean10 = UnityEngine.Object.op_Equality(rightHand, local39) //(Object x, Object y)

		                                    if (boolean10 == False)
		                                        UnityEngine.Transform leftThigh = this.leftThigh
		                                        ulong local43 = 0

		                                        System.Boolean boolean11 = UnityEngine.Object.op_Equality(leftThigh, local43) //(Object x, Object y)

		                                        if (boolean11 != False)
		                                            UnityEngine.Transform leftCalf = this.leftCalf
		                                            ulong local47 = 0

		                                            System.Boolean boolean12 = UnityEngine.Object.op_Equality(leftCalf, local47) //(Object x, Object y)

		                                            if (boolean12 != False)
		                                                UnityEngine.Transform leftFoot = this.leftFoot
		                                                ulong local51 = 0

		                                                System.Boolean boolean13 = UnityEngine.Object.op_Equality(leftFoot, local51) //(Object x, Object y)

		                                                if (boolean13 != False)
		                                                    UnityEngine.Transform rightThigh = this.rightThigh
		                                                    ulong local55 = 0

		                                                    System.Boolean boolean14 = UnityEngine.Object.op_Equality(rightThigh, local55) //(Object x, Object y)

		                                                    if (boolean14 != False)
		                                                        UnityEngine.Transform rightCalf = this.rightCalf
		                                                        ulong local59 = 0

		                                                        System.Boolean boolean15 = UnityEngine.Object.op_Equality(rightCalf, local59) //(Object x, Object y)

		                                                        if (boolean15 != False)
		                                                            UnityEngine.Transform rightFoot = this.rightFoot
		                                                            ulong local63 = 0

		                                                            System.Boolean boolean16 = UnityEngine.Object.op_Equality(rightFoot, local63) //(Object x, Object y)

		                                                            if (boolean16 != False)
		                                                                return True
		                                                            endif
                                                                    
		                                                            UnityEngine.Transform leftThigh2 = this.leftThigh
		                                                            ulong local67 = 0

		                                                            System.Boolean boolean17 = UnityEngine.Object.op_Equality(leftThigh2, local67) //(Object x, Object y)

		                                                            if (boolean17 != False)
                                                                        goto INSN_185E5DDA6
                                                                    endif
		                                                            UnityEngine.Transform leftCalf2 = this.leftCalf
		                                                            ulong local71 = 0

		                                                            System.Boolean boolean18 = UnityEngine.Object.op_Equality(leftCalf2, local71) //(Object x, Object y)

		                                                            if (boolean18 != False)
                                                                        goto INSN_185E5DDA6
                                                                    endif
		                                                            UnityEngine.Transform leftFoot2 = this.leftFoot
		                                                            ulong local75 = 0

		                                                            System.Boolean boolean19 = UnityEngine.Object.op_Equality(leftFoot2, local75) //(Object x, Object y)

		                                                            if (boolean19 != False)
                                                                        goto INSN_185E5DDA6
                                                                    endif
		                                                            UnityEngine.Transform rightThigh2 = this.rightThigh
		                                                            ulong local79 = 0

		                                                            System.Boolean boolean20 = UnityEngine.Object.op_Equality(rightThigh2, local79) //(Object x, Object y)

		                                                            if (boolean20 != False)
                                                                        goto INSN_185E5DDA6
                                                                    endif
		                                                            UnityEngine.Transform rightCalf2 = this.rightCalf
		                                                            ulong local83 = 0

		                                                            System.Boolean boolean21 = UnityEngine.Object.op_Equality(rightCalf2, local83) //(Object x, Object y)

		                                                            if (boolean21 != False)
                                                                        goto INSN_185E5DDA6
                                                                    endif
		                                                            UnityEngine.Transform rightFoot2 = this.rightFoot
		                                                            ulong local87 = 0

		                                                            System.Boolean boolean22 = UnityEngine.Object.op_Equality(rightFoot2, local87) //(Object x, Object y)

		                                                            if (boolean22 != False)
		                                                            endif
                                                                    
		                                                            ulong local89 = 0
		                                                            return local89



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK/References
	System.Boolean get_isEmpty()
		UnityEngine.Transform root = this.root
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(root, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform pelvis = this.pelvis
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(pelvis, local7) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Transform spine = this.spine
		        ulong local11 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Inequality(spine, local11) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Transform chest = this.chest
		            ulong local15 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(chest, local15) //(Object x, Object y)

		            if (boolean4 == False)
		                UnityEngine.Transform neck = this.neck
		                ulong local19 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Inequality(neck, local19) //(Object x, Object y)

		                if (boolean5 == False)
		                    UnityEngine.Transform head = this.head
		                    ulong local23 = 0

		                    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(head, local23) //(Object x, Object y)

		                    if (boolean6 == False)
		                        UnityEngine.Transform leftShoulder = this.leftShoulder
		                        ulong local27 = 0

		                        System.Boolean boolean7 = UnityEngine.Object.op_Inequality(leftShoulder, local27) //(Object x, Object y)

		                        if (boolean7 == False)
		                            UnityEngine.Transform leftUpperArm = this.leftUpperArm
		                            ulong local31 = 0

		                            System.Boolean boolean8 = UnityEngine.Object.op_Inequality(leftUpperArm, local31) //(Object x, Object y)

		                            if (boolean8 == False)
		                                UnityEngine.Transform leftForearm = this.leftForearm
		                                ulong local35 = 0

		                                System.Boolean boolean9 = UnityEngine.Object.op_Inequality(leftForearm, local35) //(Object x, Object y)

		                                if (boolean9 == False)
		                                    UnityEngine.Transform leftHand = this.leftHand
		                                    ulong local39 = 0

		                                    System.Boolean boolean10 = UnityEngine.Object.op_Inequality(leftHand, local39) //(Object x, Object y)

		                                    if (boolean10 == False)
		                                        UnityEngine.Transform rightShoulder = this.rightShoulder
		                                        ulong local43 = 0

		                                        System.Boolean boolean11 = UnityEngine.Object.op_Inequality(rightShoulder, local43) //(Object x, Object y)

		                                        if (boolean11 == False)
		                                            UnityEngine.Transform rightUpperArm = this.rightUpperArm
		                                            ulong local47 = 0

		                                            System.Boolean boolean12 = UnityEngine.Object.op_Inequality(rightUpperArm, local47) //(Object x, Object y)

		                                            if (boolean12 == False)
		                                                UnityEngine.Transform rightForearm = this.rightForearm
		                                                ulong local51 = 0

		                                                System.Boolean boolean13 = UnityEngine.Object.op_Inequality(rightForearm, local51) //(Object x, Object y)

		                                                if (boolean13 == False)
		                                                    UnityEngine.Transform rightHand = this.rightHand
		                                                    ulong local55 = 0

		                                                    System.Boolean boolean14 = UnityEngine.Object.op_Inequality(rightHand, local55) //(Object x, Object y)

		                                                    if (boolean14 == False)
		                                                        UnityEngine.Transform leftThigh = this.leftThigh
		                                                        ulong local59 = 0

		                                                        System.Boolean boolean15 = UnityEngine.Object.op_Inequality(leftThigh, local59) //(Object x, Object y)

		                                                        if (boolean15 == False)
		                                                            UnityEngine.Transform leftCalf = this.leftCalf
		                                                            ulong local63 = 0

		                                                            System.Boolean boolean16 = UnityEngine.Object.op_Inequality(leftCalf, local63) //(Object x, Object y)

		                                                            if (boolean16 == False)
		                                                                UnityEngine.Transform leftFoot = this.leftFoot
		                                                                ulong local67 = 0

		                                                                System.Boolean boolean17 = UnityEngine.Object.op_Inequality(leftFoot, local67) //(Object x, Object y)

		                                                                if (boolean17 == False)
		                                                                    UnityEngine.Transform leftToes = this.leftToes
		                                                                    ulong local71 = 0

		                                                                    System.Boolean boolean18 = UnityEngine.Object.op_Inequality(leftToes, local71) //(Object x, Object y)

		                                                                    if (boolean18 == False)
		                                                                        UnityEngine.Transform rightThigh = this.rightThigh
		                                                                        ulong local75 = 0

		                                                                        System.Boolean boolean19 = UnityEngine.Object.op_Inequality(rightThigh, local75) //(Object x, Object y)

		                                                                        if (boolean19 == False)
		                                                                            UnityEngine.Transform rightCalf = this.rightCalf
		                                                                            ulong local79 = 0

		                                                                            System.Boolean boolean20 = UnityEngine.Object.op_Inequality(rightCalf, local79) //(Object x, Object y)

		                                                                            if (boolean20 == False)
		                                                                                UnityEngine.Transform rightFoot = this.rightFoot
		                                                                                ulong local83 = 0

		                                                                                System.Boolean boolean21 = UnityEngine.Object.op_Inequality(rightFoot, local83) //(Object x, Object y)

		                                                                                if (boolean21 == False)
		                                                                                    UnityEngine.Transform rightToes = this.rightToes
		                                                                                    ulong local87 = 0

		                                                                                    System.Boolean boolean22 = UnityEngine.Object.op_Inequality(rightToes, local87) //(Object x, Object y)

		                                                                                    if (boolean22 == False)
		                                                                                        return True
		                                                                                    endif
                                                                                            
		                                                                                    ulong local89 = 0
		                                                                                    return local89



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK/References
	static System.Boolean AutoDetectReferences(UnityEngine.Transform root, RootMotion.FinalIK.VRIK/References& references)
		RootMotion.FinalIK.VRIK/References references = new RootMotion.FinalIK.VRIK/References()

		references..ctor()
		references. = references

		UnityEngine.Animator componentInChildren = root.GetComponentInChildren<UnityEngine.Animator>()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(componentInChildren, local6) //(Object x, Object y)

		if (boolean == False)

		    System.Boolean isHuman = componentInChildren.isHuman

		    if (isHuman != False)
		         += 16
		        ulong local11 = 0

		        UnityEngine.Transform boneTransform = componentInChildren.GetBoneTransform(local11) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform
		        System.Int32 7 = 7

		        UnityEngine.Transform boneTransform2 = componentInChildren.GetBoneTransform(7) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform2
		        System.Int32 8 = 8

		        UnityEngine.Transform boneTransform3 = componentInChildren.GetBoneTransform(8) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform3
		        System.Int32 9 = 9

		        UnityEngine.Transform boneTransform4 = componentInChildren.GetBoneTransform(9) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform4
		        System.Int32 10 = 10

		        UnityEngine.Transform boneTransform5 = componentInChildren.GetBoneTransform(10) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform5
		        System.Int32 11 = 11

		        UnityEngine.Transform boneTransform6 = componentInChildren.GetBoneTransform(11) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform6
		        System.Int32 13 = 13

		        UnityEngine.Transform boneTransform7 = componentInChildren.GetBoneTransform(13) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform7
		        System.Int32 15 = 15

		        UnityEngine.Transform boneTransform8 = componentInChildren.GetBoneTransform(15) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform8
		        System.Int32 17 = 17

		        UnityEngine.Transform boneTransform9 = componentInChildren.GetBoneTransform(17) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform9
		        System.Int32 12 = 12

		        UnityEngine.Transform boneTransform10 = componentInChildren.GetBoneTransform(12) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform10
		        System.Int32 14 = 14

		        UnityEngine.Transform boneTransform11 = componentInChildren.GetBoneTransform(14) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform11
		        System.Int32 16 = 16

		        UnityEngine.Transform boneTransform12 = componentInChildren.GetBoneTransform(16) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform12
		        System.Int32 18 = 18

		        UnityEngine.Transform boneTransform13 = componentInChildren.GetBoneTransform(18) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform13
		        System.Int32 1 = 1

		        UnityEngine.Transform boneTransform14 = componentInChildren.GetBoneTransform(1) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform14
		        System.Int32 3 = 3

		        UnityEngine.Transform boneTransform15 = componentInChildren.GetBoneTransform(3) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform15
		        System.Int32 5 = 5

		        UnityEngine.Transform boneTransform16 = componentInChildren.GetBoneTransform(5) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform16
		        System.Int32 19 = 19

		        UnityEngine.Transform boneTransform17 = componentInChildren.GetBoneTransform(19) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform17
		        System.Int32 2 = 2

		        UnityEngine.Transform boneTransform18 = componentInChildren.GetBoneTransform(2) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform18
		        System.Int32 4 = 4

		        UnityEngine.Transform boneTransform19 = componentInChildren.GetBoneTransform(4) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform19
		        System.Int32 6 = 6

		        UnityEngine.Transform boneTransform20 = componentInChildren.GetBoneTransform(6) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform20
		        System.Int32 20 = 20

		        UnityEngine.Transform boneTransform21 = componentInChildren.GetBoneTransform(20) //(HumanBodyBones humanBoneId)
		        componentInChildren. = boneTransform21
		        System.Int64 local53 = 1
		        return local53
		    endif
            

		    UnityEngine.Debug.LogWarning("VRIK needs a Humanoid Animator to auto-detect biped references. Please assign references manually.") //(Object message)
		    ulong local55 = 0
		    return local55
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.VRIK/References
	System.Void .ctor()

		base..ctor()
		return


