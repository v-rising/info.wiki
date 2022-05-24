Type: IKMappingSpine


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Boolean IsValid(RootMotion.FinalIK.IKSolver solver, System.String& message)
		UnityEngine.Transform[] spineBones = this.spineBones
		ulong local4 = 0
		System.Int32 length = spineBones.Length

		if (local4 < length)
		    UnityEngine.Transform transform = spineBones[local4]
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local8) //(Object x, Object y)

		    if (boolean == False)
		        local4 += 1
		    endif
            
		    message. = "Spine bones contains a null reference."
		    ulong local10 = 0
		    return local10
		endif
        
		UnityEngine.Transform[] spineBones2 = this.spineBones

		while (local4 < spineBones2.Length)
		    UnityEngine.Transform transform2 = spineBones2[local4]

		    RootMotion.FinalIK.IKSolver/Point point = solver.GetPoint(transform2) //(Transform transform)

		    if (point != 0)
		        local4 += 1
		    endif
            
		    UnityEngine.Transform[] spineBones3 = this.spineBones
		    local4 += 1
		endwhile
        

		if (local4 == 0)
            goto INSN_1839BF551
        endif
		UnityEngine.Transform leftUpperArmBone = this.leftUpperArmBone
		ulong local17 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(leftUpperArmBone, local17) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1839BF53B
        endif
		UnityEngine.Transform rightUpperArmBone = this.rightUpperArmBone
		ulong local21 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(rightUpperArmBone, local21) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_1839BF525
        endif
		UnityEngine.Transform leftThighBone = this.leftThighBone
		ulong local25 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(leftThighBone, local25) //(Object x, Object y)

		if (boolean4 != False)
            goto INSN_1839BF50F
        endif
		UnityEngine.Transform rightThighBone = this.rightThighBone
		ulong local29 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(rightThighBone, local29) //(Object x, Object y)

		if (boolean5 != False)
            goto INSN_1839BF4F9
        endif
		UnityEngine.Transform leftUpperArmBone2 = this.leftUpperArmBone

		RootMotion.FinalIK.IKSolver/Point point2 = solver.GetPoint(leftUpperArmBone2) //(Transform transform)

		if (point2 == 0)
            goto INSN_1839BF4E3
        endif
		UnityEngine.Transform rightUpperArmBone2 = this.rightUpperArmBone

		RootMotion.FinalIK.IKSolver/Point point3 = solver.GetPoint(rightUpperArmBone2) //(Transform transform)

		if (point3 == 0)
            goto INSN_1839BF4CD
        endif
		UnityEngine.Transform leftThighBone2 = this.leftThighBone

		RootMotion.FinalIK.IKSolver/Point point4 = solver.GetPoint(leftThighBone2) //(Transform transform)

		if (point4 == 0)
            goto INSN_1839BF4B7
        endif
		UnityEngine.Transform rightThighBone2 = this.rightThighBone

		RootMotion.FinalIK.IKSolver/Point point5 = solver.GetPoint(rightThighBone2) //(Transform transform)

		if (point5 == 0)
            goto INSN_1839BF4A1
        endif

		INSN_1839BF4A1:
		message. = "Full Body IK is missing the right thigh node."

		INSN_1839BF4B7:
		message. = "Full Body IK is missing the left thigh node."

		INSN_1839BF4CD:
		message. = "Full Body IK is missing the right upper arm node."

		INSN_1839BF4E3:
		message. = "Full Body IK is missing the left upper arm node."

		INSN_1839BF4F9:
		message. = "IKMappingSpine is missing the right thigh bone."

		INSN_1839BF50F:
		message. = "IKMappingSpine is missing the left thigh bone."

		INSN_1839BF525:
		message. = "IKMappingSpine is missing the right upper arm bone."

		INSN_1839BF53B:
		message. = "IKMappingSpine is missing the left upper arm bone."

		INSN_1839BF551:
		message. = "IKMappingSpine does not contain any nodes."
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void .ctor()
		this.iterations = 3
		ulong local1 = 0
		this.twistWeight = 1
		RootMotion.FinalIK.IKMapping/BoneMap[] local2 = new RootMotion.FinalIK.IKMapping/BoneMap[local1]
		this.spine = local2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap..ctor()
		this.leftUpperArm = boneMap
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap2..ctor()
		this.rightUpperArm = boneMap2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap3..ctor()
		this.leftThigh = boneMap3
		RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap4..ctor()
		this.rightThigh = boneMap4

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void .ctor(UnityEngine.Transform[] spineBones, UnityEngine.Transform leftUpperArmBone, UnityEngine.Transform rightUpperArmBone, UnityEngine.Transform leftThighBone, UnityEngine.Transform rightThighBone)
		this.iterations = 3
		ulong local6 = 0
		this.twistWeight = 1
		RootMotion.FinalIK.IKMapping/BoneMap[] local7 = new RootMotion.FinalIK.IKMapping/BoneMap[local6]
		this.spine = local7
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap..ctor()
		this.leftUpperArm = boneMap
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap2..ctor()
		this.rightUpperArm = boneMap2
		RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap3..ctor()
		this.leftThigh = boneMap3
		RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap4..ctor()
		this.rightThigh = boneMap4

		base..ctor()
		this.spineBones = spineBones
		this.leftUpperArmBone = leftUpperArmBone
		this.rightUpperArmBone = rightUpperArmBone
		this.leftThighBone = 0
		this.rightThighBone = 0



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void SetBones(UnityEngine.Transform[] spineBones, UnityEngine.Transform leftUpperArmBone, UnityEngine.Transform rightUpperArmBone, UnityEngine.Transform leftThighBone, UnityEngine.Transform rightThighBone)
		this.spineBones = spineBones
		this.leftUpperArmBone = leftUpperArmBone
		this.rightUpperArmBone = rightUpperArmBone
		this.leftThighBone = 0
		this.rightThighBone = 0



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		ulong local2 = 0

		while (local2 < spine.Length)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine[local2]

		    boneMap.StoreDefaultLocalState()
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void FixTransforms()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		ulong local2 = 0
		ulong local3 = 0

		while (local3 < spine.Length)
		    System.Int32 length = spine.Length
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine[local2]

		    if (local2 == 0)
		        System.Int32 1 = 1
		    else
		        System.Int32 local6 = length - 1
		        System.Boolean local8 = local2 == local6
		    endif
            

		    boneMap.FixTransform(local8) //(Boolean position)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine
		    local2 += 1
		    local3 = local2
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void Initiate(RootMotion.FinalIK.IKSolverFullBody solver)
		this.iterations = 3
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine

		if (spine != 0)
		    UnityEngine.Transform[] spineBones = this.spineBones
		    System.Int32 length = spineBones.Length

		    if (spine.Length == length)
                goto INSN_1839BE9BD
            endif
		endif
        
		UnityEngine.Transform[] spineBones2 = this.spineBones
		System.Int32 length2 = spineBones2.Length
		RootMotion.FinalIK.IKMapping/BoneMap[] local7 = new RootMotion.FinalIK.IKMapping/BoneMap[length2]
		this.spine = local7
		UnityEngine.Transform[] spineBones3 = this.spineBones

		INSN_1839BE9BD:
		ulong local9 = 0
		this.rootNodeIndex = 4294967295
		ulong local10 = 0

		while (local10 < spineBones3.Length)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine

		    if ("{il2cpp array field local11->}" == 0)
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap = new RootMotion.FinalIK.IKMapping/BoneMap()

		        boneMap..ctor()
		        throw new System.IndexOutOfRangeException()
		    endif
            
		    UnityEngine.Transform[] spineBones4 = this.spineBones
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = spine2[local9]
		    UnityEngine.Transform transform = spineBones4[local9]

		    boneMap2.Initiate(transform, solver) //(Transform transform, IKSolverFullBody solver)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine3 = this.spine
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = spine3[local9]

		    System.Boolean isNodeBone = boneMap3.isNodeBone

		    if (isNodeBone == False)
                goto INSN_1839BEAB8
            endif
		    this.rootNodeIndex = local9

		    INSN_1839BEAB8:
		    UnityEngine.Transform[] spineBones5 = this.spineBones
		    local9 += 1
		    local10 = local9
		endwhile
        

		if (this.leftUpperArm != 0)
            goto INSN_1839BEAFE
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap4..ctor()
		this.leftUpperArm = boneMap4

		INSN_1839BEAFE:

		if (this.rightUpperArm != 0)
            goto INSN_1839BEB2E
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap5 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap5..ctor()
		this.rightUpperArm = boneMap5

		INSN_1839BEB2E:

		if (this.leftThigh != 0)
            goto INSN_1839BEB5E
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap6 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap6..ctor()
		this.leftThigh = boneMap6

		INSN_1839BEB5E:

		if (this.rightThigh != 0)
            goto INSN_1839BEB8E
        endif
		RootMotion.FinalIK.IKMapping/BoneMap boneMap7 = new RootMotion.FinalIK.IKMapping/BoneMap()

		boneMap7..ctor()
		this.rightThigh = boneMap7

		INSN_1839BEB8E:
		RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm = this.leftUpperArm

		leftUpperArm.Initiate()
		RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm = this.rightUpperArm

		rightUpperArm.Initiate()
		RootMotion.FinalIK.IKMapping/BoneMap leftThigh = this.leftThigh

		leftThigh.Initiate()
		RootMotion.FinalIK.IKMapping/BoneMap rightThigh = this.rightThigh

		rightThigh.Initiate()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine4 = this.spine
		ulong local46 = 0
		ulong local47 = 0

		if (local46 < spine4.Length)
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap8 = spine4[local47]

		    boneMap8.SetIKPosition()
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine5 = this.spine
		    local47 += 1
		    local46 = local47

		    if (spine5 == 0)
		    endwhile
            
		    goto INSN_1839BEC5A
            
		else
		    System.Int32 length3 = spine4.Length
		    System.Int32 rootNodeIndex = this.rootNodeIndex
		    RootMotion.FinalIK.IKMapping/BoneMap local53 = spine4[0]
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap9 = spine4[rootNodeIndex]
		    RootMotion.FinalIK.IKMapping/BoneMap leftThigh2 = this.leftThigh
		    RootMotion.FinalIK.IKMapping/BoneMap rightThigh2 = this.rightThigh
		    UnityEngine.Transform transform2 = rightThigh2.transform

		    local53.SetPlane()
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine6 = this.spine
		    ulong local62 = 0
		    ulong local63 = 0
		    System.Int32 length4 = spine6.Length

		    if (local62 < length4)
		        System.Int32 length5 = spine6.Length
		        System.Int32 1 = 1
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap10 = spine6[local63]
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap11 = spine6[]

		        boneMap10.SetLength(boneMap11) //(BoneMap nextBone)
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine7 = this.spine
		        System.Int32 length6 = spine7.Length
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap12 = spine7[local63]
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap13 = spine7[]

		        boneMap12.SetLocalSwingAxis(boneMap13) //(BoneMap swingTarget)
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine8 = this.spine
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap14 = spine8[local63]
		        RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm2 = this.leftUpperArm
		        UnityEngine.Transform transform3 = leftUpperArm2.transform

		        UnityEngine.Vector3 position = boneMap12.position
		        RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm2 = this.rightUpperArm
		        System.Single single = position.z
		        UnityEngine.Transform transform4 = rightUpperArm2.transform

		        UnityEngine.Vector3 position2 = boneMap12.position
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine9 = this.spine
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap15 = spine9[]
		        UnityEngine.Transform transform5 = boneMap15.transform

		        UnityEngine.Vector3 position3 = boneMap12.position
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine10 = this.spine
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap16 = spine10[local63]
		        UnityEngine.Transform transform6 = boneMap16.transform

		        UnityEngine.Vector3 position4 = boneMap16.position

		        boneMap14.SetLocalTwistAxis()
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine11 = this.spine
		        local63 += 1

		        if (spine11 == 0)
		        else
		            System.Int32 length7 = spine6.Length
		            System.Int32 local101 = length7 - 1
		            RootMotion.FinalIK.IKMapping/BoneMap boneMap17 = spine6[local101]
		            System.Int32 rootNodeIndex2 = this.rootNodeIndex
		            RootMotion.FinalIK.IKMapping/BoneMap boneMap18 = spine6[rootNodeIndex2]
		            RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm3 = this.leftUpperArm
		            RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm3 = this.rightUpperArm
		            UnityEngine.Transform transform7 = rightUpperArm3.transform

		            boneMap17.SetPlane()
		            RootMotion.FinalIK.IKMapping/BoneMap[] spine12 = this.spine
		            System.Int32 length8 = spine12.Length
		            System.Int32 local113 = length8 - 1
		            RootMotion.FinalIK.IKMapping/BoneMap boneMap19 = spine12[local113]
		            RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm4 = this.rightUpperArm
		            RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm4 = this.leftUpperArm

		            boneMap19.SetLocalSwingAxis(leftUpperArm4, rightUpperArm4) //(BoneMap bone1, BoneMap bone2)
		            RootMotion.FinalIK.IKMapping/BoneMap[] spine13 = this.spine
		            System.Boolean local119 = this.rootNodeIndex != 1
		            this.useFABRIK = local119
		            this.useFABRIK = 1
		            return
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Boolean UseFABRIK()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine

		if (this.rootNodeIndex == 1)
		    ulong local2 = 0
		    return local2
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void ReadPose()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		RootMotion.FinalIK.IKMapping/BoneMap local2 = spine[0]

		local2.UpdatePlane(True, True) //(Boolean rotation, Boolean position)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine
		ulong local5 = 0
		System.Int32 length = spine2.Length

		if (local5 < length)
		    System.Int32 length2 = spine2.Length
		    System.Int32 1 = 1
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine2[local5]
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = spine2[]

		    boneMap.SetLength(boneMap2) //(BoneMap nextBone)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine3 = this.spine
		    System.Int32 length3 = spine3.Length
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = spine3[local5]
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = spine3[]

		    boneMap3.SetLocalSwingAxis(boneMap4) //(BoneMap swingTarget)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine4 = this.spine
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap5 = spine4[local5]
		    RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm = this.leftUpperArm
		    UnityEngine.Transform transform = leftUpperArm.transform

		    UnityEngine.Vector3 position = boneMap3.position
		    RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm = this.rightUpperArm
		    UnityEngine.Transform transform2 = rightUpperArm.transform

		    UnityEngine.Vector3 position2 = boneMap3.position
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine5 = this.spine
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap6 = spine5[]
		    UnityEngine.Transform transform3 = boneMap6.transform

		    UnityEngine.Vector3 position3 = boneMap3.position
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine6 = this.spine
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap7 = spine6[local5]
		    UnityEngine.Transform transform4 = boneMap7.transform

		    UnityEngine.Vector3 position4 = boneMap7.position

		    boneMap5.SetLocalTwistAxis()
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine7 = this.spine
		    local5 += 1
		endif
        
		System.Int32 length4 = spine2.Length
		System.Int32 local43 = length4 - 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap8 = spine2[local43]

		boneMap8.UpdatePlane(True, True) //(Boolean rotation, Boolean position)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine8 = this.spine
		System.Int32 length5 = spine8.Length
		System.Int32 local48 = length5 - 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap9 = spine8[local48]
		RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm2 = this.rightUpperArm
		RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm2 = this.leftUpperArm

		boneMap9.SetLocalSwingAxis(leftUpperArm2, rightUpperArm2) //(BoneMap bone1, BoneMap bone2)
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void WritePose(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		RootMotion.FinalIK.IKMapping/BoneMap local3 = spine[0]

		UnityEngine.Vector3 planePosition = this.GetPlanePosition()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine
		System.Single single = planePosition.z
		System.Int32 rootNodeIndex = this.rootNodeIndex
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine2[rootNodeIndex]
		System.Int32 nodeIndex = boneMap.nodeIndex
		System.Int32 chainIndex = boneMap.chainIndex

		RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine3 = this.spine
		System.Single single2 = node.solverPosition.z
		System.Int32 length = spine3.Length
		System.Int32 local17 = length - 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = spine3[local17]

		UnityEngine.Vector3 planePosition2 = local17.GetPlanePosition()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine4 = this.spine
		System.Single single3 = planePosition2.z

		if (this.useFABRIK == False)
		    RootMotion.FinalIK.IKMapping/BoneMap local23 = spine4[0]
		    local23.ikPosition.z = single
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine5 = this.spine
		    System.Int32 rootNodeIndex2 = this.rootNodeIndex
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = spine5[rootNodeIndex2]
		    boneMap3.ikPosition.z = single2
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine6 = this.spine
		    System.Int32 length2 = spine6.Length
		    System.Int32 local29 = length2 - 1
		else
		    System.Int32 rootNodeIndex3 = this.rootNodeIndex
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = spine4[rootNodeIndex3]
		    System.Int32 nodeIndex2 = boneMap4.nodeIndex
		    System.Int32 chainIndex2 = boneMap4.chainIndex

		    RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(chainIndex2, nodeIndex2) //(Int32 chainIndex, Int32 nodeIndex)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine7 = this.spine
		    System.Int32 rootNodeIndex4 = this.rootNodeIndex
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap5 = spine7[rootNodeIndex4]
		    UnityEngine.Transform transform = boneMap5.transform

		    UnityEngine.Vector3 position = spine7.position
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine8 = this.spine
		    ulong local45 = 0

		    while (local45 < spine8.Length)
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap6 = spine8[local45]
		        UnityEngine.Transform transform2 = boneMap6.transform

		        UnityEngine.Vector3 position2 = local45.position
		        System.Single single4 = position2.z
		        local45 += 1
		        boneMap6.ikPosition.z = single4
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine9 = this.spine
		    endwhile
            

		    if (this.iterations > local45)

		        this.ForwardReach()

		        this.BackwardReach()
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine10 = this.spine
		        System.Int32 rootNodeIndex5 = this.rootNodeIndex
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap7 = spine10[rootNodeIndex5]
		        local45 += 1
		        boneMap7.ikPosition.z = single2
		    endif
            
		    rootNodeIndex5. = single3

		    this.MapToSolverPositions(solver) //(IKSolverFullBody solver)
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void ForwardReach(UnityEngine.Vector3 position)
		UnityEngine.Transform[] spineBones = this.spineBones
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		System.Int32 length = spineBones.Length
		RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine[length]
		System.Single single = position.z
		boneMap.ikPosition.z = single
		RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine
		System.Int32 length2 = spine2.Length

		if (length2 > -1)
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine3 = this.spine
		    System.Int32 length3 = spine3.Length
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = spine3[length2]
		    length2 += 1
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = spine3[length2]
		    System.Single single2 = boneMap3.ikPosition.z
		    System.Single single3 = boneMap2.ikPosition.z

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single4 = normalized.z
		    local14 = single3
		    boneMap2.ikPosition.z = single4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void BackwardReach(UnityEngine.Vector3 position)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		RootMotion.FinalIK.IKMapping/BoneMap local3 = spine[0]
		System.Single single = position.z
		local3.ikPosition.z = single
		RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine

		while (1 < spine2.Length)
		    System.Int32 length = spine2.Length
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine2[]
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = spine2[]
		    System.Single single2 = boneMap2.ikPosition.z
		    System.Single single3 = boneMap.ikPosition.y
		    System.Single single4 = boneMap.ikPosition.z

		    UnityEngine.Vector3 normalized = .normalized
		    System.Single single5 = normalized.z
		    single4 = single3
		     += 1
		    boneMap.ikPosition.z = single5
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine3 = this.spine
		endwhile
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKMappingSpine
	System.Void MapToSolverPositions(RootMotion.FinalIK.IKSolverFullBody solver)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine = this.spine
		RootMotion.FinalIK.IKMapping/BoneMap local3 = spine[0]

		local3.SetToIKPosition()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine2 = this.spine
		RootMotion.FinalIK.IKMapping/BoneMap local6 = spine2[0]

		local6.RotateToPlane(solver, 1) //(IKSolverFullBody solver, Single weight)
		RootMotion.FinalIK.IKMapping/BoneMap[] spine3 = this.spine
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 length = spine3.Length

		if (1 < length)
		    System.Int32 length2 = spine3.Length
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap = spine3[]
		    RootMotion.FinalIK.IKMapping/BoneMap boneMap2 = spine3[]
		    System.Single single = boneMap.ikPosition.z

		    boneMap2.Swing()
		    System.Single twistWeight = this.twistWeight

		    if (twistWeight > local10)
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine4 = this.spine
		        RootMotion.FinalIK.IKMapping/BoneMap leftUpperArm = this.leftUpperArm
		        System.Int32 nodeIndex = leftUpperArm.nodeIndex
		        System.Int32 chainIndex = leftUpperArm.chainIndex

		        RootMotion.FinalIK.IKSolver/Node node = solver.GetNode(chainIndex, nodeIndex) //(Int32 chainIndex, Int32 nodeIndex)
		        System.Single single2 = node.solverPosition.z
		        RootMotion.FinalIK.IKMapping/BoneMap rightUpperArm = this.rightUpperArm
		        System.Int32 nodeIndex2 = rightUpperArm.nodeIndex
		        System.Int32 chainIndex2 = rightUpperArm.chainIndex

		        RootMotion.FinalIK.IKSolver/Node node2 = solver.GetNode(chainIndex2, nodeIndex2) //(Int32 chainIndex, Int32 nodeIndex)
		        RootMotion.FinalIK.IKMapping/BoneMap[] spine5 = this.spine
		        System.Int32 length3 = spine5.Length
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap3 = spine5[]
		        RootMotion.FinalIK.IKMapping/BoneMap boneMap4 = spine5[]
		        System.Single single3 = boneMap4.ikPosition.z
		        UnityEngine.Transform transform = boneMap3.transform

		        UnityEngine.Vector3 position = spine5.position
		        System.Single local44 =  * this.twistWeight

		        boneMap3.Twist()
		    endif
            
		    RootMotion.FinalIK.IKMapping/BoneMap[] spine6 = this.spine
		     += 1
		endif
        
		System.Int32 length4 = spine3.Length
		System.Int32 local47 = length4 - 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap5 = spine3[local47]

		boneMap5.SetToIKPosition()
		RootMotion.FinalIK.IKMapping/BoneMap[] spine7 = this.spine
		System.Int32 length5 = spine7.Length
		System.Int32 local52 = length5 - 1
		RootMotion.FinalIK.IKMapping/BoneMap boneMap6 = spine7[local52]

		boneMap6.RotateToPlane(solver, 1) //(IKSolverFullBody solver, Single weight)
		return
		throw new System.IndexOutOfRangeException()


