Type: BipedIK


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void OpenUserManual()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/page4.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void OpenScriptReference()

		UnityEngine.Application.OpenURL("http://www.root-motion.com/finalikdox/html/class_root_motion_1_1_final_i_k_1_1_biped_i_k.html") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SupportGroup()

		UnityEngine.Application.OpenURL("https://groups.google.com/forum/#!forum/final-ik") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void ASThread()

		UnityEngine.Application.OpenURL("http://forum.unity3d.com/threads/final-ik-full-body-ik-aim-look-at-fabrik-ccd-ik-1-0-released.222685/") //(String url)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Single GetIKPositionWeight(UnityEngine.AvatarIKGoal goal)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		        endif
                
		        System.Single iKPositionWeight = leftFoot.IKPositionWeight
		        return iKPositionWeight
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Single GetIKRotationWeight(UnityEngine.AvatarIKGoal goal)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		        endif
                
		        System.Single iKRotationWeight = leftFoot.IKRotationWeight
		        return iKRotationWeight
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetIKPositionWeight(UnityEngine.AvatarIKGoal goal, System.Single weight)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		        endif
                

		        leftFoot.SetIKPositionWeight(weight) //(Single weight)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetIKRotationWeight(UnityEngine.AvatarIKGoal goal, System.Single weight)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		        endif
                

		        leftFoot.SetIKRotationWeight(weight) //(Single weight)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetIKPosition(UnityEngine.AvatarIKGoal goal, UnityEngine.Vector3 IKPosition)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		        endif
                
		        System.Single single = IKPosition.z
		        leftFoot.IKPosition.z = single
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetIKRotation(UnityEngine.AvatarIKGoal goal, UnityEngine.Quaternion IKRotation)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		        else
		            RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		            RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		        endif
                
		        leftFoot.IKRotation = constant8
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	UnityEngine.Vector3 GetIKPosition(UnityEngine.AvatarIKGoal goal)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo != 0)
		              = goal.
		              = goal.
		        else
		              = goal.
		              = goal.
		        else
		              = goal.
		              = goal.
		        else
		              = goal.
		              = goal.
		        endif
                

		        System.String string = .ToString()
		          = string.
		        this. = string
		        return this
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	UnityEngine.Quaternion GetIKRotation(UnityEngine.AvatarIKGoal goal)

		if (il2cppMethodInfo != 0)

		    if (il2cppMethodInfo != 0)

		        if (il2cppMethodInfo != 0)
		              = goal.
		        else
		              = goal.
		        else
		              = goal.
		        else
		              = goal.
		        endif
                
		        this. = 
		        return this
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetLookAtWeight(System.Single weight, System.Single bodyWeight, System.Single headWeight, System.Single eyesWeight, System.Single clampWeight, System.Single clampWeightHead, System.Single clampWeightEyes)
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		RootMotion.FinalIK.IKSolverLookAt lookAt = solvers.lookAt

		lookAt.SetLookAtWeight()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetLookAtPosition(UnityEngine.Vector3 lookAtPosition)
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		RootMotion.FinalIK.IKSolverLookAt lookAt = solvers.lookAt
		System.Single single = lookAtPosition.z
		lookAt.IKPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetSpinePosition(UnityEngine.Vector3 spinePosition)
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		RootMotion.FinalIK.IKSolverFABRIK spine = solvers.spine
		System.Single single = spinePosition.z
		spine.IKPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetSpineWeight(System.Single weight)
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		RootMotion.FinalIK.IKSolverFABRIK spine = solvers.spine

		spine.SetIKPositionWeight(weight) //(Single weight)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	RootMotion.FinalIK.IKSolverLimb GetGoalIK(UnityEngine.AvatarIKGoal goal)

		if (goal != 0)

		    if (goal != 0)

		        if (goal != 0)

		            if (goal != 1)
		                ulong local2 = 0
		                return local2
		            endif
                    
		            RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		            RootMotion.FinalIK.IKSolverLimb rightHand = solvers.rightHand
		            return rightHand
		        endif
                
		        RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		        RootMotion.FinalIK.IKSolverLimb leftHand = solvers2.leftHand
		        return leftHand
		    endif
            
		    RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		    RootMotion.FinalIK.IKSolverLimb rightFoot = solvers3.rightFoot
		    return rightFoot
		endif
        
		RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		RootMotion.FinalIK.IKSolverLimb leftFoot = solvers4.leftFoot
		return leftFoot
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void InitiateBipedIK()

		System.Threading.Tasks.Task`1<Unity.Services.Analytics.Internal.GeoIPResponse> task = base.MakeRequest()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void UpdateBipedIK()

		System.Threading.Tasks.Task`1<Unity.Services.Analytics.Internal.GeoIPResponse> task = base.MakeRequest()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void SetToDefaults()
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers

		RootMotion.FinalIK.IKSolverLimb[] limbs = solvers.limbs
		ulong local4 = 0
		System.Int32 length = limbs.Length

		if (local4 < length)
		    RootMotion.FinalIK.IKSolverLimb iKSolverLimb = limbs[local4]
		    ulong local8 = 0

		    iKSolverLimb.SetIKPositionWeight(local8) //(Single weight)
		    ulong local10 = 0

		    iKSolverLimb.SetIKRotationWeight(local10) //(Single weight)
		    local4 += 1
		    iKSolverLimb.bendModifier = local4
		    iKSolverLimb.bendModifierWeight = 1
		endif
        
		RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		RootMotion.FinalIK.IKSolverLimb leftHand = solvers2.leftHand
		leftHand.maintainRotationWeight = local4
		RootMotion.FinalIK.IKSolverLimb rightHand = solvers2.rightHand
		rightHand.maintainRotationWeight = local4
		RootMotion.FinalIK.IKSolverFABRIK spine = solvers2.spine
		ulong local16 = 0

		spine.SetIKPositionWeight(local16) //(Single weight)
		RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		RootMotion.FinalIK.IKSolverFABRIK spine2 = solvers3.spine
		spine2.tolerance = local4
		spine2.maxIterations = 2
		RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		RootMotion.FinalIK.IKSolverFABRIK spine3 = solvers4.spine
		spine3.useRotationLimits = local4
		RootMotion.FinalIK.BipedIKSolvers solvers5 = this.solvers
		RootMotion.FinalIK.IKSolverAim iKSolverAim = solvers5.aim
		ulong local24 = 0

		iKSolverAim.SetIKPositionWeight(local24) //(Single weight)
		RootMotion.FinalIK.BipedIKSolvers solvers6 = this.solvers
		RootMotion.FinalIK.IKSolverAim iKSolverAim2 = solvers6.aim
		iKSolverAim2.tolerance = local4
		iKSolverAim2.maxIterations = 2
		RootMotion.FinalIK.BipedIKSolvers solvers7 = this.solvers
		RootMotion.FinalIK.IKSolverLookAt lookAt = solvers7.lookAt

		lookAt.SetLookAtWeight()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void FixTransforms()
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		RootMotion.FinalIK.IKSolverLookAt lookAt = solvers.lookAt

		lookAt.FixTransforms()
		RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		ulong local4 = 0

		RootMotion.FinalIK.IKSolverLimb[] limbs = solvers2.limbs

		if (local4 < limbs.Length)
		    RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers

		    RootMotion.FinalIK.IKSolverLimb[] limbs2 = solvers3.limbs
		    RootMotion.FinalIK.IKSolverLimb iKSolverLimb = limbs2[local4]

		    iKSolverLimb.FixTransforms()
		    RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void InitiateSolver()
		RootMotion.BipedReferences references = this.references

		System.Boolean boolean = RootMotion.BipedReferences.SetupError(references, local3) //(BipedReferences references, String& errorMessage)

		if (boolean == False)
		    RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		    RootMotion.BipedReferences references2 = this.references
		    RootMotion.FinalIK.IKSolverLimb leftHand = solvers.leftHand
		    UnityEngine.Transform root = references2.root
		    ulong local9 = 0
		    UnityEngine.Transform leftHand2 = references2.leftHand
		    UnityEngine.Transform leftForearm = references2.leftForearm
		    UnityEngine.Transform leftUpperArm = references2.leftUpperArm

		    System.Boolean boolean2 = leftHand.SetChain(leftUpperArm, leftForearm, leftHand2, root) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		    RootMotion.FinalIK.IKSolverLimb rightHand = solvers.rightHand
		    UnityEngine.Transform root2 = references2.root
		    UnityEngine.Transform rightHand2 = references2.rightHand
		    UnityEngine.Transform rightForearm = references2.rightForearm
		    UnityEngine.Transform rightUpperArm = references2.rightUpperArm

		    System.Boolean boolean3 = rightHand.SetChain(rightUpperArm, rightForearm, rightHand2, root2) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		    RootMotion.FinalIK.IKSolverLimb leftFoot = solvers.leftFoot
		    UnityEngine.Transform root3 = references2.root
		    UnityEngine.Transform leftFoot2 = references2.leftFoot
		    UnityEngine.Transform leftCalf = references2.leftCalf
		    UnityEngine.Transform leftThigh = references2.leftThigh

		    System.Boolean boolean4 = leftFoot.SetChain(leftThigh, leftCalf, leftFoot2, root3) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		    RootMotion.FinalIK.IKSolverLimb rightFoot = solvers.rightFoot
		    UnityEngine.Transform root4 = references2.root
		    UnityEngine.Transform rightFoot2 = references2.rightFoot
		    UnityEngine.Transform rightCalf = references2.rightCalf
		    UnityEngine.Transform rightThigh = references2.rightThigh

		    System.Boolean boolean5 = rightFoot.SetChain(rightThigh, rightCalf, rightFoot2, root4) //(Transform bone1, Transform bone2, Transform bone3, Transform root)
		    RootMotion.FinalIK.IKSolverFABRIK spine = solvers.spine
		    UnityEngine.Transform root5 = references2.root
		    UnityEngine.Transform[] spine2 = references2.spine

		    System.Boolean boolean6 = spine.SetChain(spine2, root5) //(Transform[] hierarchy, Transform root)
		    RootMotion.FinalIK.IKSolverLookAt lookAt = solvers.lookAt
		    UnityEngine.Transform root6 = references2.root
		    UnityEngine.Transform[] eyes = references2.eyes
		    UnityEngine.Transform head = references2.head
		    UnityEngine.Transform[] spine3 = references2.spine

		    System.Boolean boolean7 = lookAt.SetChain(spine3, head, eyes, root6) //(Transform[] spine, Transform head, Transform[] eyes, Transform root)
		    RootMotion.FinalIK.IKSolverAim iKSolverAim = solvers.aim
		    UnityEngine.Transform root7 = references2.root
		    UnityEngine.Transform[] spine4 = references2.spine

		    System.Boolean boolean8 = iKSolverAim.SetChain(spine4, root7) //(Transform[] hierarchy, Transform root)
		    RootMotion.FinalIK.IKSolverLimb leftFoot3 = solvers.leftFoot
		    leftFoot3.goal = local9
		    RootMotion.FinalIK.IKSolverLimb rightFoot3 = solvers.rightFoot
		    rightFoot3.goal = 1
		    RootMotion.FinalIK.IKSolverLimb leftHand3 = solvers.leftHand
		    leftHand3.goal = 2
		    RootMotion.FinalIK.IKSolverLimb rightHand3 = solvers.rightHand
		    rightHand3.goal = 3
		    RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers
		    RootMotion.FinalIK.IKSolverFABRIK spine5 = solvers2.spine
		    RootMotion.FinalIK.IKSolver/Bone[] bones = spine5.bones

		    if (bones.Length > 1)

		        UnityEngine.Transform transform = base.transform

		        spine5.Initiate(transform) //(Transform root)
		    endif
            
		    RootMotion.FinalIK.IKSolverLookAt lookAt2 = solvers2.lookAt

		    UnityEngine.Transform transform2 = base.transform

		    lookAt2.Initiate(transform2) //(Transform root)
		    RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers
		    RootMotion.FinalIK.IKSolverAim iKSolverAim2 = solvers3.aim

		    UnityEngine.Transform transform3 = base.transform

		    iKSolverAim2.Initiate(transform3) //(Transform root)
		    RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers

		    RootMotion.FinalIK.IKSolverLimb[] limbs = solvers4.limbs
		    System.Int32 length = limbs.Length

		    if (local9 >= length)
                goto INSN_183A3F88E
            endif
		    RootMotion.FinalIK.IKSolverLimb iKSolverLimb = limbs[local9]

		    UnityEngine.Transform transform4 = base.transform

		    iKSolverLimb.Initiate(transform4) //(Transform root)
		    local9 += 1

		    INSN_183A3F88E:
		    RootMotion.FinalIK.BipedIKSolvers solvers5 = this.solvers
		    RootMotion.BipedReferences references3 = this.references
		    RootMotion.FinalIK.Constraints pelvis = solvers5.pelvis
		    UnityEngine.Transform pelvis2 = references3.pelvis
		    pelvis.transform = pelvis2

		    UnityEngine.Vector3 position = .position
		    System.Single single = position.z
		    pelvis.position.z = single

		    UnityEngine.Vector3 eulerAngles = .eulerAngles
		    System.Single single2 = eulerAngles.z
		    pelvis.rotation.z = single2
		    return
		endif
        
		RootMotion.BipedReferences references4 = this.references
		UnityEngine.Transform root8 = references4.root
		ulong local89 = 0

		RootMotion.Warning.Log(local3, root8, local89) //(String message, Transform context, Boolean logInEditMode)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void UpdateSolver()
		RootMotion.FinalIK.BipedIKSolvers solvers = this.solvers
		ulong local2 = 0

		RootMotion.FinalIK.IKSolverLimb[] limbs = solvers.limbs
		RootMotion.FinalIK.BipedIKSolvers solvers2 = this.solvers

		if (local2 < limbs.Length)

		    RootMotion.FinalIK.IKSolverLimb[] limbs2 = solvers2.limbs
		    RootMotion.FinalIK.IKSolverLimb iKSolverLimb = limbs2[local2]

		    iKSolverLimb.MaintainBend()
		    RootMotion.FinalIK.BipedIKSolvers solvers3 = this.solvers

		    RootMotion.FinalIK.IKSolverLimb[] limbs3 = solvers3.limbs
		    RootMotion.FinalIK.IKSolverLimb iKSolverLimb2 = limbs3[local2]

		    iKSolverLimb2.MaintainRotation()
		    RootMotion.FinalIK.BipedIKSolvers solvers4 = this.solvers
		    local2 += 1
		endif
        
		RootMotion.FinalIK.Constraints pelvis = solvers2.pelvis

		pelvis.Update()
		RootMotion.FinalIK.BipedIKSolvers solvers5 = this.solvers
		RootMotion.FinalIK.IKSolverFABRIK spine = solvers5.spine
		RootMotion.FinalIK.IKSolver/Bone[] bones = spine.bones

		if (bones.Length <= 1)
            goto INSN_183A40032
        endif

		spine.Update()
		RootMotion.FinalIK.BipedIKSolvers solvers6 = this.solvers

		INSN_183A40032:
		RootMotion.FinalIK.IKSolverAim iKSolverAim = solvers6.aim

		iKSolverAim.Update()
		RootMotion.FinalIK.BipedIKSolvers solvers7 = this.solvers
		RootMotion.FinalIK.IKSolverLookAt lookAt = solvers7.lookAt

		lookAt.Update()
		RootMotion.FinalIK.BipedIKSolvers solvers8 = this.solvers

		RootMotion.FinalIK.IKSolverLimb[] limbs4 = solvers8.limbs

		if (local2 >= limbs4.Length)
            goto INSN_183A400D1
        endif
		RootMotion.FinalIK.BipedIKSolvers solvers9 = this.solvers

		RootMotion.FinalIK.IKSolverLimb[] limbs5 = solvers9.limbs
		RootMotion.FinalIK.IKSolverLimb iKSolverLimb3 = limbs5[local2]

		iKSolverLimb3.Update()
		RootMotion.FinalIK.BipedIKSolvers solvers10 = this.solvers
		local2 += 1

		if (solvers10 != 0)
            goto INSN_183A40080
        endif

		INSN_183A400D1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void LogWarning(System.String message)

		UnityEngine.Transform transform = base.transform
		ulong local5 = 0

		RootMotion.Warning.Log(message, transform, local5) //(String message, Transform context, Boolean logInEditMode)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.BipedIK
	System.Void .ctor()
		RootMotion.BipedReferences bipedReferences = new RootMotion.BipedReferences()

		bipedReferences..ctor()
		this.references = bipedReferences
		RootMotion.FinalIK.BipedIKSolvers bipedIKSolvers = new RootMotion.FinalIK.BipedIKSolvers()

		bipedIKSolvers..ctor()
		this.solvers = bipedIKSolvers

		base..ctor()
		return


