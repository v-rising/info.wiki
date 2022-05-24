Type: IKMappingLimb


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Boolean IsValid(RootMotion.FinalIK.IKSolver solver, System.String& message)
		ulong local3 = 0
		UnityEngine.Transform bone1 = this.bone1

		System.Boolean boolean = base.BoneIsValid(bone1, solver, message, local3) //(Transform bone, IKSolver solver, String& message, Logger logger)

		if (boolean != False)
		    UnityEngine.Transform bone2 = this.bone2

		    System.Boolean boolean2 = base.BoneIsValid(bone2, solver, message, local3) //(Transform bone, IKSolver solver, String& message, Logger logger)

		    if (boolean2 != False)
		        UnityEngine.Transform bone3 = this.bone3

		        System.Boolean boolean3 = base.BoneIsValid(bone3, solver, message, local3) //(Transform bone, IKSolver solver, String& message, Logger logger)

		        if (boolean3 != False)
		        else
		            ulong local10 = 0
		        endif
                
		        return local10



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	RootMotion.FinalIK.IKMapping/BoneMap GetBoneMap(RootMotion.FinalIK.IKMappingLimb/BoneMapType boneMap)
		System.Int32 local2 = boneMap.value__

		if (local2 != 0)

		    if (local2 != 0)

		        if (local2 != 1)
		            RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = this.boneMap3
		            return boneMap3
		        endif
                
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2
		        return boneMap2
		    endif
            
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1
		    return boneMap1
		endif
        
		UnityEngine.Transform parentBone = this.parentBone
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(parentBone, local8) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1839BD7BB
        endif
		UnityEngine.Transform bone1 = this.bone1
		ulong local12 = 0

		RootMotion.Warning.Log("This limb does not have a parent (shoulder) bone", bone1, local12) //(String message, Transform context, Boolean logInEditMode)

		INSN_1839BD7BB:
		RootMotion.FinalIK.IKMapping/BoneMap boneMapParent = this.boneMapParent
		return boneMapParent



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void SetLimbOrientation(UnityEngine.Vector3 upper, UnityEngine.Vector3 lower)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1
		UnityEngine.Transform bone1 = this.bone1

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		UnityEngine.Transform bone2 = this.bone2

		UnityEngine.Vector3 position = this.position
		UnityEngine.Transform bone12 = this.bone1

		UnityEngine.Vector3 position2 = this.position
		UnityEngine.Transform bone13 = this.bone1

		UnityEngine.Quaternion rotation2 = this.rotation
		System.Single single = upper.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Inverse()
		boneMap1.defaultLocalTargetRotation = constant12
		UnityEngine.Transform bone22 = this.bone2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2

		UnityEngine.Quaternion rotation3 = single.rotation

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Inverse()
		UnityEngine.Transform bone3 = this.bone3

		UnityEngine.Vector3 position3 = single.position
		UnityEngine.Transform bone23 = this.bone2

		UnityEngine.Vector3 position4 = single.position
		UnityEngine.Transform bone24 = this.bone2

		UnityEngine.Quaternion rotation4 = single.rotation
		System.Single single2 = lower.z

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.Inverse()
		boneMap2.defaultLocalTargetRotation = constant23
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void .ctor()
		this.weight = 1
		this.updatePlaneRotations = True
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap..ctor()
		this.boneMapParent = boneMap
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap2..ctor()
		this.boneMap1 = boneMap2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap3..ctor()
		this.boneMap2 = boneMap3
		RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap4..ctor()
		this.boneMap3 = boneMap4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void .ctor(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, UnityEngine.Transform parentBone)
		this.weight = 1
		this.updatePlaneRotations = True
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap..ctor()
		this.boneMapParent = boneMap
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap2..ctor()
		this.boneMap1 = boneMap2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap3..ctor()
		this.boneMap2 = boneMap3
		RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap4..ctor()
		this.boneMap3 = boneMap4

		base..ctor()
		this.bone1 = bone1
		this.bone2 = bone2
		this.bone3 = bone3
		this.parentBone = 0



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void SetBones(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, UnityEngine.Transform parentBone)
		this.bone1 = bone1
		this.bone2 = bone2
		this.bone3 = bone3
		this.parentBone = 0



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void StoreDefaultLocalState()
		UnityEngine.Transform parentBone = this.parentBone
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parentBone, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMapParent = this.boneMapParent

		    boneMapParent.StoreDefaultLocalState()
		endif
        
		RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1

		boneMap1.StoreDefaultLocalState()
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2

		boneMap2.StoreDefaultLocalState()
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = this.boneMap3

		boneMap3.StoreDefaultLocalState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void FixTransforms()
		UnityEngine.Transform parentBone = this.parentBone
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parentBone, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMapParent = this.boneMapParent
		    ulong local7 = 0

		    boneMapParent.FixTransform(local7) //(Boolean position)
		endif
        
		RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1

		boneMap1.FixTransform(True) //(Boolean position)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2
		ulong local12 = 0

		boneMap2.FixTransform(local12) //(Boolean position)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = this.boneMap3
		ulong local15 = 0

		boneMap3.FixTransform(local15) //(Boolean position)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)

		if (this.boneMapParent == 0)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		    boneMap..ctor()
		    this.boneMapParent = boneMap
		endif
        

		if (this.boneMap1 != 0)
            goto INSN_1839BD87C
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap2..ctor()
		this.boneMap1 = boneMap2

		INSN_1839BD87C:

		if (this.boneMap2 != 0)
            goto INSN_1839BD8AC
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap3..ctor()
		this.boneMap2 = boneMap3

		INSN_1839BD8AC:

		if (this.boneMap3 != 0)
            goto INSN_1839BD8DC
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap4..ctor()
		this.boneMap3 = boneMap4

		INSN_1839BD8DC:
		UnityEngine.Transform parentBone = this.parentBone
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parentBone, local12) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1839BD92B
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMapParent = this.boneMapParent
		UnityEngine.Transform parentBone2 = this.parentBone

		boneMapParent.Initiate(parentBone2, solver) //(Transform transform, IKSolverFullBody solver)

		INSN_1839BD92B:
		RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1
		UnityEngine.Transform bone1 = this.bone1

		boneMap1.Initiate(bone1, solver) //(Transform transform, IKSolverFullBody solver)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2
		UnityEngine.Transform bone2 = this.bone2

		boneMap2.Initiate(bone2, solver) //(Transform transform, IKSolverFullBody solver)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = this.boneMap3
		UnityEngine.Transform bone3 = this.bone3

		boneMap3.Initiate(bone3, solver) //(Transform transform, IKSolverFullBody solver)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap12 = this.boneMap1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap22 = this.boneMap2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap32 = this.boneMap3
		UnityEngine.Transform transform = boneMap32.transform
		ulong local30 = 0
		UnityEngine.Transform transform2 = boneMap22.transform
		UnityEngine.Transform transform3 = boneMap12.transform

		boneMap12.SetPlane(solver, transform3, transform2, transform) //(IKSolverFullBody solver, Transform planeBone1, Transform planeBone2, Transform planeBone3)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap23 = this.boneMap2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap33 = this.boneMap3
		RootMotion.FinalIK.IKMapping/BoneMap boneMap13 = this.boneMap1
		UnityEngine.Transform transform4 = boneMap13.transform
		UnityEngine.Transform transform5 = boneMap33.transform
		UnityEngine.Transform transform6 = boneMap23.transform

		boneMap23.SetPlane(solver, transform6, transform5, transform4) //(IKSolverFullBody solver, Transform planeBone1, Transform planeBone2, Transform planeBone3)
		UnityEngine.Transform parentBone3 = this.parentBone
		ulong local41 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parentBone3, local41) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1839BDA65
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMapParent2 = this.boneMapParent
		RootMotion.FinalIK.IKMapping/BoneMap boneMap14 = this.boneMap1

		boneMapParent2.SetLocalSwingAxis(boneMap14) //(BoneMap swingTarget)

		INSN_1839BDA65:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void ReadPose()
		RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1
		System.Boolean updatePlaneRotations = this.updatePlaneRotations

		boneMap1.UpdatePlane(updatePlaneRotations, True) //(Boolean rotation, Boolean position)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2
		System.Boolean updatePlaneRotations2 = this.updatePlaneRotations
		ulong local7 = 0

		boneMap2.UpdatePlane(updatePlaneRotations2, local7) //(Boolean rotation, Boolean position)
		System.Single weight = this.weight
		ulong local10 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local10, 1) //(Single value, Single min, Single max)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = this.boneMap3
		this.weight = single

		boneMap3.MaintainRotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingLimb
	System.Void WritePose(RootMotion.FinalIK.IKSolverFullBody solver, System.Boolean fullBody)
		ulong local3 = 0

		if (local3 < this.weight)

		    if (fullBody != False)
		        UnityEngine.Transform parentBone = this.parentBone
		        ulong local6 = 0

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(parentBone, local6) //(Object x, Object y)

		        if (boolean != False)
		            RootMotion.FinalIK.IKMapping/BoneMap boneMap1 = this.boneMap1
		            RootMotion.FinalIK.IKMapping/BoneMap boneMapParent = this.boneMapParent
		            System.Int32 nodeIndex = boneMap1.nodeIndex
		            System.Int32 chainIndex = boneMap1.chainIndex

		            RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		            System.Single single = node.solverPosition.z

		            boneMapParent.Swing()
		        endif
                
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap12 = this.boneMap1
		        System.Single weight = this.weight
		        ulong local19 = 0

		        boneMap12.FixToNode(solver, weight, local19) //(IKSolverFullBody solver, Single weight, Node fixNode)
		    endif
            
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap13 = this.boneMap1
		    System.Single weight2 = this.weight

		    boneMap13.RotateToPlane(solver, weight2) //(IKSolverFullBody solver, Single weight)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = this.boneMap2
		    System.Single weight3 = this.weight

		    boneMap2.RotateToPlane(solver, weight3) //(IKSolverFullBody solver, Single weight)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = this.boneMap3
		    System.Single maintainRotationWeight = this.maintainRotationWeight
		    System.Single local30 = maintainRotationWeight * this.weight
		    System.Single local31 = local30 * solver.IKPositionWeight

		    boneMap3.RotateToMaintain(local31) //(Single weight)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap32 = this.boneMap3
		    System.Single weight4 = this.weight

		    boneMap32.RotateToEffector(solver, weight4) //(IKSolverFullBody solver, Single weight)
		endif
        
		return
		throw new System.NullReferenceException()


