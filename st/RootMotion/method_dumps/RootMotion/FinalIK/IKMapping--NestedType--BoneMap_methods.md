Type: BoneMap


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void Initiate(UnityEngine.Transform transform, RootMotion.FinalIK.IKSolverFullBody solver)
		this.transform = transform

		solver.GetChainAndNodeIndexes()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	UnityEngine.Vector3 get_swingDirection()

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void StoreDefaultLocalState()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 localPosition = .localPosition
		UnityEngine.Transform transform2 = this.transform
		System.Single single = localPosition.z
		this.defaultLocalPosition.z = single

		UnityEngine.Quaternion localRotation = .localRotation
		this.defaultLocalRotation = constant5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void FixTransform(System.Boolean position)

		if (position != False)
		    UnityEngine.Transform transform = this.transform
		    System.Single single = this.defaultLocalPosition.z

		    transform.set_localPosition()
		endif
        
		UnityEngine.Transform transform2 = this.transform
		UnityEngine.Quaternion defaultLocalRotation = this.defaultLocalRotation

		transform2.localRotation = defaultLocalRotation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Boolean get_isNodeBone()
		System.Boolean local1 = this.nodeIndex != -1
		return local1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetLength(RootMotion.FinalIK.IKMapping/BoneMap nextBone)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		UnityEngine.Transform transform2 = nextBone.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		this.length = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetLocalSwingAxis(RootMotion.FinalIK.IKMapping/BoneMap swingTarget)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		UnityEngine.Transform transform2 = swingTarget.transform

		UnityEngine.Vector3 position = .position
		UnityEngine.Transform transform3 = this.transform
		System.Single single = position.z

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		this.localSwingAxis.z = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetLocalSwingAxis(RootMotion.FinalIK.IKMapping/BoneMap bone1, RootMotion.FinalIK.IKMapping/BoneMap bone2)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		UnityEngine.Transform transform2 = bone1.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		UnityEngine.Transform transform3 = bone2.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z
		this.localSwingAxis.z = single3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetLocalTwistAxis(UnityEngine.Vector3 twistDirection, UnityEngine.Vector3 normalDirection)

		[instruction error - managed method being called is null]
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = .rotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		System.Single single = twistDirection.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		this.localTwistAxis.z = single2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetPlane(RootMotion.FinalIK.IKSolverFullBody solver, UnityEngine.Transform planeBone1, UnityEngine.Transform planeBone2, UnityEngine.Transform planeBone3)
		this.planeBone1 = planeBone1
		this.planeBone2 = planeBone2
		this.planeBone3 = 0

		solver.GetChainAndNodeIndexes()

		solver.GetChainAndNodeIndexes()

		solver.GetChainAndNodeIndexes()
		System.Int64 local8 = 1

		this.UpdatePlane(local8, local8) //(Boolean rotation, Boolean position)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void UpdatePlane(System.Boolean rotation, System.Boolean position)
		UnityEngine.Transform planeBone1 = this.planeBone1

		UnityEngine.Vector3 position = this.position
		UnityEngine.Transform planeBone3 = this.planeBone3

		UnityEngine.Vector3 position2 = this.position

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)
		    UnityEngine.Transform planeBone2 = this.planeBone2

		    UnityEngine.Vector3 position3 = this.position
		    UnityEngine.Transform planeBone12 = this.planeBone1

		    UnityEngine.Vector3 position4 = this.position
		    UnityEngine.Transform planeBone32 = this.planeBone3

		    UnityEngine.Vector3 position5 = this.position
		    UnityEngine.Transform planeBone13 = this.planeBone1

		    UnityEngine.Vector3 position6 = this.position

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		else

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		endif
        

		if (rotation == False)
            goto INSN_1839EC69D
        endif
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = this.rotation

		UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.RotationToLocalSpace()
		this.defaultLocalTargetRotation = constant12

		INSN_1839EC69D:

		if (position == False)
            goto INSN_1839EC772
        endif

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Vector3 position7 = this.position
		UnityEngine.Transform planeBone14 = this.planeBone1

		UnityEngine.Vector3 position8 = this.position

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z
		this.planePosition.z = single

		INSN_1839EC772:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetIKPosition()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this.ikPosition.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void MaintainRotation()
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = .rotation
		this.maintainRotation = constant3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void SetToIKPosition()
		UnityEngine.Transform transform = this.transform
		System.Single single = this.ikPosition.z

		transform.set_position()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void FixToNode(RootMotion.FinalIK.IKSolverFullBody solver, System.Single weight, RootMotion.FinalIK.IKSolver/Node fixNode)

		if (fixNode == 0)
		    System.Int32 nodeIndex = this.nodeIndex
		    System.Int32 chainIndex = this.chainIndex

		    RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		endif
        

		if (weight >= 1)
            goto INSN_1839EB1A4
        endif
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = .position
		System.Single single = fixNode.solverPosition.z
		System.Single single2 = position.z

		System.Single single3 = UnityEngine.Mathf.Clamp01(weight) //(Single value)

		transform.set_position()
		return

		INSN_1839EB1A4:
		System.IntPtr m_CachedPtr = transform.m_CachedPtr
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	UnityEngine.Vector3 GetPlanePosition(RootMotion.FinalIK.IKSolverFullBody solver)
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node = il2cppMethodInfo.GetNode()
		System.Single single = node.solverPosition.z

		UnityEngine.Quaternion targetRotation = .GetTargetRotation(solver) //(IKSolverFullBody solver)
		  = solver.

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void PositionToPlane(RootMotion.FinalIK.IKSolverFullBody solver)
		UnityEngine.Transform transform = this.transform
		System.Int32 plane1NodeIndex = this.plane1NodeIndex
		System.Int32 plane1ChainIndex = this.plane1ChainIndex

		RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(plane1ChainIndex, plane1NodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		System.Single single = node.solverPosition.z

		UnityEngine.Quaternion targetRotation = .GetTargetRotation()
		System.Single single2 = this.planePosition.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single3 = vector3.z

		transform.set_position()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void RotateToPlane(RootMotion.FinalIK.IKSolverFullBody solver, System.Single weight)

		UnityEngine.Quaternion targetRotation = .GetTargetRotation()
		UnityEngine.Quaternion defaultLocalTargetRotation = this.defaultLocalTargetRotation

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform transform = this.transform

		if (weight < 1)

		    UnityEngine.Quaternion rotation = .rotation

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()

		    transform.set_rotation()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void Swing(UnityEngine.Vector3 swingTarget, System.Single weight)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Vector3 position = this.position
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Quaternion rotation = this.rotation
		System.Single single = this.localSwingAxis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = swingTarget.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		UnityEngine.Transform transform3 = this.transform

		UnityEngine.Quaternion rotation2 = single2.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform transform4 = this.transform

		if (weight < 1)

		    UnityEngine.Quaternion rotation3 = single2.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		    transform4.set_rotation()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void Swing(UnityEngine.Vector3 pos1, UnityEngine.Vector3 pos2, System.Single weight)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = this.rotation
		System.Single single = this.localSwingAxis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = pos1.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Quaternion rotation2 = single2.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform transform3 = this.transform

		if (weight < 1)

		    UnityEngine.Quaternion rotation3 = single2.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		    transform3.set_rotation()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void Twist(UnityEngine.Vector3 twistDirection, UnityEngine.Vector3 normalDirection, System.Single weight)

		UnityEngine.Vector3.OrthoNormalize2(normalDirection, twistDirection) //(Vector3& a, Vector3& b)
		UnityEngine.Transform transform = this.transform

		UnityEngine.Quaternion rotation = normalDirection.rotation
		System.Single single = this.localTwistAxis.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = twistDirection.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()
		UnityEngine.Transform transform2 = this.transform

		UnityEngine.Quaternion rotation2 = single2.rotation

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Transform transform3 = this.transform

		if (weight < 1)

		    UnityEngine.Quaternion rotation3 = single2.rotation

		    UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()

		    transform3.set_rotation()
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void RotateToMaintain(System.Single weight)
		ulong local2 = 0

		if (local2 < weight)
		    UnityEngine.Transform transform = this.transform

		    UnityEngine.Quaternion rotation = .rotation
		    UnityEngine.Quaternion maintainRotation = this.maintainRotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()

		    transform.set_rotation()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void RotateToEffector(RootMotion.FinalIK.IKSolverFullBody solver, System.Single weight)
		System.Int32 nodeIndex = this.nodeIndex

		if (nodeIndex != -1)
		    System.Int32 chainIndex = this.chainIndex

		    RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		    System.Single local7 = weight * node.effectorRotationWeight
		    ulong local8 = 0

		    if (local8 < local7)
		        UnityEngine.Transform transform = this.transform

		        if (local7 < 1)

		            UnityEngine.Quaternion rotation = .rotation
		            System.Int32 nodeIndex2 = this.nodeIndex
		            System.Int32 chainIndex2 = this.chainIndex

		            RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(chainIndex2, nodeIndex2) //(Int32 chainIndex, Int32 nodeIndex)
		            UnityEngine.Quaternion solverRotation = node2.solverRotation

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()
		        else
		            System.Int32 nodeIndex3 = this.nodeIndex
		            System.Int32 chainIndex3 = this.chainIndex

		            RootMotion.FinalIK.IKSolver/Node node3 = solver.GetNode(chainIndex3, nodeIndex3) //(Int32 chainIndex, Int32 nodeIndex)
		            UnityEngine.Quaternion solverRotation2 = node3.solverRotation
		        endif
                

		        transform.rotation = solverRotation2
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	UnityEngine.Quaternion GetTargetRotation(RootMotion.FinalIK.IKSolverFullBody solver)
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node = il2cppMethodInfo.GetNode()
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node2 = il2cppMethodInfo.GetNode()
		  = solver.

		RootMotion.FinalIK.IKSolver/Node node3 = il2cppMethodInfo.GetNode()
		System.Single single = node3.solverPosition.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		    this. = constant6
		    return this
		endif
        

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	UnityEngine.Quaternion get_lastAnimatedTargetRotation()

		UnityEngine.Vector3 position = this.position

		UnityEngine.Vector3 position2 = this.position

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Vector3 position3 = this.position

		    UnityEngine.Vector3 position4 = this.position

		    UnityEngine.Vector3 position5 = this.position

		    UnityEngine.Vector3 position6 = this.position

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()
		    this. = constant8
		    return this
		endif
        

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMapping/BoneMap
	System.Void .ctor()
		this.chainIndex = 18446744073709551615
		this.plane1ChainIndex = 18446744073709551615
		this.plane2ChainIndex = 18446744073709551615
		this.plane3ChainIndex = 18446744073709551615

		base..ctor()
		return


