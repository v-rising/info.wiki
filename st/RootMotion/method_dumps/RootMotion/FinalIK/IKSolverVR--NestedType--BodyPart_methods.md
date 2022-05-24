Type: BodyPart


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Single get_sqrMag()
		System.Single sqrMag = this.<sqrMag>k__BackingField
		return sqrMag



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void set_sqrMag(System.Single value)
		this.<sqrMag>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Single get_mag()
		System.Single mag = this.<mag>k__BackingField
		return mag



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void set_mag(System.Single value)
		this.<mag>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void SetLOD(System.Int32 LOD)
		this.LOD = LOD
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void Read(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations, System.Boolean hasChest, System.Boolean hasNeck, System.Boolean hasShoulders, System.Boolean hasToes, System.Boolean hasLegs, System.Int32 rootIndex, System.Int32 index)
		this.index = 0
		this.rootPosition.z = 
		 += 
		this.rootRotation = 

		this.OnRead()

		System.Single single = RootMotion.FinalIK.IKSolverVR/VirtualBone.PreSolve()
		this.<mag>k__BackingField = single
		this.initiated = True
		this.<sqrMag>k__BackingField = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void MovePosition(UnityEngine.Vector3 position)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local3 = bones[0]
		System.Single single = local3.solverPosition.z
		System.Single single2 = position.z
		ulong local6 = 0
		System.Int32 length = bones.Length

		if (local6 < length)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local6]
		    System.Single single3 = virtualBone.solverPosition.z
		    local6 += 1
		    virtualBone.solverPosition.z = single3
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void MoveRotation(UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local3 = bones[0]
		UnityEngine.Quaternion solverRotation = local3.solverRotation

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local9 = bones2[0]
		System.Single single = local9.solverPosition.z

		RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void Translate(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local4 = bones[0]
		System.Single single = local4.solverPosition.z
		System.Single single2 = position.z
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 length = bones.Length

		if (local8 < length)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local7]
		    System.Single single3 = virtualBone.solverPosition.z
		    local7 += 1
		    virtualBone.solverPosition.z = single3
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local13 = bones2[0]
		UnityEngine.Quaternion solverRotation = local13.solverRotation

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local19 = bones3[0]
		System.Single single4 = local19.solverPosition.z

		RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void TranslateRoot(UnityEngine.Vector3 newRootPos, UnityEngine.Quaternion newRootRot)
		System.Single single = this.rootPosition.z
		System.Single single2 = newRootPos.z
		ulong local5 = 0
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		this.rootPosition.z = single2
		ulong local7 = 0
		System.Int32 length = bones.Length

		if (local7 < length)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local5]
		    System.Single single3 = virtualBone.solverPosition.z
		    local5 += 1
		    virtualBone.solverPosition.z = single3
		endif
        
		UnityEngine.Quaternion rootRotation = this.rootRotation

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Single single4 = newRootPos.z
		this.rootRotation = constant7

		RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void RotateTo(RootMotion.FinalIK.IKSolverVR/VirtualBone bone, UnityEngine.Quaternion rotation, System.Single weight)
		ulong local4 = 0

		if (local4 < weight)

		    UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Slerp()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		    ulong local15 = 0
		    ulong local16 = 0
		    System.Int32 length = bones.Length

		    while (local16 < length)
		        local16 = local15
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local15]

		        if (virtualBone != bone)
		            local15 += 1
		            local16 = local15
		        endwhile
                
		        goto INSN_1839EA394
                
		        System.Single single = virtualBone.solverPosition.z

		        RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()

		        INSN_1839EA394:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void Visualize(UnityEngine.Color color)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		ulong local3 = 0
		System.Int32 length = bones.Length

		if (local3 < length)
		    System.Int32 length2 = bones.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local3]
		    System.Single single = virtualBone.solverPosition.z
		    System.Int32 1 = 1
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[]
		    System.Single single2 = virtualBone2.solverPosition.z

		    UnityEngine.Debug.DrawLine()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		    local3 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void Visualize()

		UnityEngine.Color white = UnityEngine.Color.white
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		ulong local4 = 0
		System.Int32 length = bones.Length

		if (local4 < length)
		    System.Int32 length2 = bones.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local4]
		    System.Single single = virtualBone.solverPosition.z
		    System.Int32 1 = 1
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[]
		    System.Single single2 = virtualBone2.solverPosition.z

		    UnityEngine.Debug.DrawLine()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		    local4 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/BodyPart
	System.Void .ctor()
		ulong local1 = 0
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] local2 = new RootMotion.FinalIK.IKSolverVR/VirtualBone[local1]
		this.bones = local2

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.index = 4294967295
		this.rootRotation = constant7

		base..ctor()
		return


