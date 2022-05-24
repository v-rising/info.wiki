Type: BipedIKSolvers


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIKSolvers
	RootMotion.FinalIK.IKSolverLimb[] get_limbs()
		RootMotion.FinalIK.IKSolverLimb[] _limbs = this._limbs

		if (_limbs != 0)

		    if (_limbs.Length != 4)
		    endif
            
		    RootMotion.FinalIK.IKSolverLimb[] local2 = new RootMotion.FinalIK.IKSolverLimb[4]
		    RootMotion.FinalIK.IKSolverLimb leftFoot = this.leftFoot

		    if (leftFoot != 0)

		        if (local2 == 0)
                    goto INSN_183A3F18D
                endif
		    endif
            
		    local2[0] = leftFoot
		    RootMotion.FinalIK.IKSolverLimb rightFoot = this.rightFoot

		    if (rightFoot == 0)
                goto INSN_183A3F0D3
            endif

		    if (local2 == 0)
                goto INSN_183A3F1AD
            endif

		    INSN_183A3F0D3:
		    local2[1] = rightFoot
		    RootMotion.FinalIK.IKSolverLimb leftHand = this.leftHand

		    if (leftHand == 0)
                goto INSN_183A3F10D
            endif

		    if (local2 == 0)
                goto INSN_183A3F1CD
            endif

		    INSN_183A3F10D:
		    local2[2] = leftHand
		    RootMotion.FinalIK.IKSolverLimb rightHand = this.rightHand

		    if (rightHand == 0)
                goto INSN_183A3F147
            endif

		    if (local2 == 0)
                goto INSN_183A3F1ED
            endif

		    INSN_183A3F147:
		    local2[3] = rightHand
		    this._limbs = local2
		endif
        
		return _limbs
		throw new System.NullReferenceException()

		INSN_183A3F18D:

		INSN_183A3F1AD:

		INSN_183A3F1CD:

		INSN_183A3F1ED:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIKSolvers
	RootMotion.FinalIK.IKSolver[] get_ikSolvers()
		RootMotion.FinalIK.IKSolver[] _ikSolvers = this._ikSolvers

		if (_ikSolvers != 0)

		    if (_ikSolvers.Length != 7)
		    endif
            
		    RootMotion.FinalIK.IKSolver[] local2 = new RootMotion.FinalIK.IKSolver[7]
		    RootMotion.FinalIK.IKSolverLimb leftFoot = this.leftFoot

		    if (leftFoot != 0)

		        if (local2 == 0)
                    goto INSN_183A3EF2B
                endif
		    endif
            
		    local2[0] = leftFoot
		    RootMotion.FinalIK.IKSolverLimb rightFoot = this.rightFoot

		    if (rightFoot == 0)
                goto INSN_183A3EDC3
            endif

		    if (local2 == 0)
                goto INSN_183A3EF4B
            endif

		    INSN_183A3EDC3:
		    local2[1] = rightFoot
		    RootMotion.FinalIK.IKSolverLimb leftHand = this.leftHand

		    if (leftHand == 0)
                goto INSN_183A3EDFD
            endif

		    if (local2 == 0)
                goto INSN_183A3EF6B
            endif

		    INSN_183A3EDFD:
		    local2[2] = leftHand
		    RootMotion.FinalIK.IKSolverLimb rightHand = this.rightHand

		    if (rightHand == 0)
                goto INSN_183A3EE37
            endif

		    if (local2 == 0)
                goto INSN_183A3EF8B
            endif

		    INSN_183A3EE37:
		    local2[3] = rightHand
		    RootMotion.FinalIK.IKSolverFABRIK spine = this.spine

		    if (spine == 0)
                goto INSN_183A3EE71
            endif

		    if (local2 == 0)
                goto INSN_183A3EFAB
            endif

		    INSN_183A3EE71:
		    local2[4] = spine
		    RootMotion.FinalIK.IKSolverLookAt lookAt = this.lookAt

		    if (lookAt == 0)
                goto INSN_183A3EEAB
            endif

		    if (local2 == 0)
                goto INSN_183A3EFCB
            endif

		    INSN_183A3EEAB:
		    local2[5] = lookAt
		    RootMotion.FinalIK.IKSolverAim iKSolverAim = this.aim

		    if (iKSolverAim == 0)
                goto INSN_183A3EEE5
            endif

		    if (local2 == 0)
                goto INSN_183A3EFEB
            endif

		    INSN_183A3EEE5:
		    local2[6] = iKSolverAim
		    this._ikSolvers = local2
		endif
        
		return _ikSolvers
		throw new System.NullReferenceException()

		INSN_183A3EF2B:

		INSN_183A3EF4B:

		INSN_183A3EF6B:

		INSN_183A3EF8B:

		INSN_183A3EFAB:

		INSN_183A3EFCB:

		INSN_183A3EFEB:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIKSolvers
	System.Void AssignReferences(RootMotion.BipedReferences references)
		RootMotion.FinalIK.IKSolverLimb leftHand = this.leftHand
		UnityEngine.Transform root = references.root
		ulong local4 = 0
		UnityEngine.Transform leftHand2 = references.leftHand
		UnityEngine.Transform leftForearm = references.leftForearm
		UnityEngine.Transform leftUpperArm = references.leftUpperArm

		System.Boolean boolean = leftHand.SetChain(leftUpperArm, leftForearm, leftHand2, root) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		RootMotion.FinalIK.IKSolverLimb rightHand = this.rightHand
		UnityEngine.Transform root2 = references.root
		UnityEngine.Transform rightHand2 = references.rightHand
		UnityEngine.Transform rightForearm = references.rightForearm
		UnityEngine.Transform rightUpperArm = references.rightUpperArm

		System.Boolean boolean2 = rightHand.SetChain(rightUpperArm, rightForearm, rightHand2, root2) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		RootMotion.FinalIK.IKSolverLimb leftFoot = this.leftFoot
		UnityEngine.Transform root3 = references.root
		UnityEngine.Transform leftFoot2 = references.leftFoot
		UnityEngine.Transform leftCalf = references.leftCalf
		UnityEngine.Transform leftThigh = references.leftThigh

		System.Boolean boolean3 = leftFoot.SetChain(leftThigh, leftCalf, leftFoot2, root3) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		RootMotion.FinalIK.IKSolverLimb rightFoot = this.rightFoot
		UnityEngine.Transform root4 = references.root
		UnityEngine.Transform rightFoot2 = references.rightFoot
		UnityEngine.Transform rightCalf = references.rightCalf
		UnityEngine.Transform rightThigh = references.rightThigh

		System.Boolean boolean4 = rightFoot.SetChain(rightThigh, rightCalf, rightFoot2, root4) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		RootMotion.FinalIK.IKSolverFABRIK spine = this.spine
		UnityEngine.Transform root5 = references.root
		UnityEngine.Transform[] spine2 = references.spine

		System.Boolean boolean5 = spine.SetChain(spine2, root5) //(Transform[] hierarchy, Transform root)
		RootMotion.FinalIK.IKSolverLookAt lookAt = this.lookAt
		UnityEngine.Transform root6 = references.root
		UnityEngine.Transform[] eyes = references.eyes
		UnityEngine.Transform head = references.head
		UnityEngine.Transform[] spine3 = references.spine

		System.Boolean boolean6 = lookAt.SetChain(spine3, head, eyes, root6) //(Transform[] spine, Transform head, Transform[] eyes, Transform root)
		RootMotion.FinalIK.IKSolverAim iKSolverAim = this.aim
		UnityEngine.Transform root7 = references.root
		UnityEngine.Transform[] spine4 = references.spine

		System.Boolean boolean7 = iKSolverAim.SetChain(spine4, root7) //(Transform[] hierarchy, Transform root)
		RootMotion.FinalIK.IKSolverLimb leftFoot3 = this.leftFoot
		leftFoot3.goal = local4
		RootMotion.FinalIK.IKSolverLimb rightFoot3 = this.rightFoot
		rightFoot3.goal = 1
		RootMotion.FinalIK.IKSolverLimb leftHand3 = this.leftHand
		leftHand3.goal = 2
		RootMotion.FinalIK.IKSolverLimb rightHand3 = this.rightHand
		rightHand3.goal = 3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIKSolvers
	System.Void .ctor()
		RootMotion.FinalIK.IKSolverLimb iKSolverLimb = new RootMotion.FinalIK.IKSolverLimb()
		ulong local3 = 0

		iKSolverLimb..ctor(local3) //(AvatarIKGoal goal)
		this.leftFoot = iKSolverLimb
		RootMotion.FinalIK.IKSolverLimb iKSolverLimb2 = new RootMotion.FinalIK.IKSolverLimb()
		System.Int32 1 = 1

		iKSolverLimb2..ctor(1) //(AvatarIKGoal goal)
		this.rightFoot = iKSolverLimb2
		RootMotion.FinalIK.IKSolverLimb iKSolverLimb3 = new RootMotion.FinalIK.IKSolverLimb()
		System.Int32 2 = 2

		iKSolverLimb3..ctor(2) //(AvatarIKGoal goal)
		this.leftHand = iKSolverLimb3
		RootMotion.FinalIK.IKSolverLimb iKSolverLimb4 = new RootMotion.FinalIK.IKSolverLimb()
		System.Int32 3 = 3

		iKSolverLimb4..ctor(3) //(AvatarIKGoal goal)
		this.rightHand = iKSolverLimb4
		RootMotion.FinalIK.IKSolverFABRIK iKSolverFABRIK = new RootMotion.FinalIK.IKSolverFABRIK()

		iKSolverFABRIK..ctor()
		this.spine = iKSolverFABRIK
		RootMotion.FinalIK.IKSolverLookAt iKSolverLookAt = new RootMotion.FinalIK.IKSolverLookAt()

		iKSolverLookAt..ctor()
		this.lookAt = iKSolverLookAt
		RootMotion.FinalIK.IKSolverAim iKSolverAim = new RootMotion.FinalIK.IKSolverAim()

		iKSolverAim..ctor()
		this.aim = iKSolverAim
		RootMotion.FinalIK.Constraints constraints = new RootMotion.FinalIK.Constraints()

		constraints..ctor()
		this.pelvis = constraints

		base..ctor()
		return


