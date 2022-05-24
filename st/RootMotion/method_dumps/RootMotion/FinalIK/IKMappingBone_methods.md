Type: IKMappingBone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Boolean IsValid(RootMotion.FinalIK.IKSolver solver, System.String& message)
		UnityEngine.Transform bone = this.bone
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(bone, local5) //(Object x, Object y)

		if (boolean == False)
		    return True
		endif
        
		message. = "IKMappingBone's bone is null."
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void .ctor()
		this.maintainRotationWeight = 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap..ctor()
		this.boneMap = boneMap

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void .ctor(UnityEngine.Transform bone)
		this.maintainRotationWeight = 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap..ctor()
		this.boneMap = boneMap

		base..ctor()
		this.bone = bone



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = this.boneMap

		boneMap.StoreDefaultLocalState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void FixTransforms()
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = this.boneMap
		ulong local3 = 0

		boneMap.FixTransform(local3) //(Boolean position)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = this.boneMap

		if (boneMap == 0)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = new RootMotion.FinalIK.IKMapping/BoneMap()

		    boneMap2..ctor()
		    this.boneMap = boneMap2
		endif
        
		UnityEngine.Transform bone = this.bone

		boneMap.Initiate(bone, solver) //(Transform transform, IKSolverFullBody solver)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void ReadPose()
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = this.boneMap

		boneMap.MaintainRotation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingBone
	System.Void WritePose(System.Single solverWeight)
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = this.boneMap
		System.Single local3 = solverWeight * this.maintainRotationWeight

		boneMap.RotateToMaintain(local3) //(Single weight)
		return
		throw new System.NullReferenceException()


