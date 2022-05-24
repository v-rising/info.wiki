Type: IKSolverArm


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.IKSolver/Point chest = this.chest
		UnityEngine.Transform transform = chest.transform
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local5) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder
		    UnityEngine.Transform transform2 = shoulder.transform
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, local10) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm
		        UnityEngine.Transform transform3 = upperArm.transform
		        ulong local15 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, local15) //(Object x, Object y)

		        if (boolean3 == False)
		            RootMotion.FinalIK.IKSolver/Point forearm = this.forearm
		            UnityEngine.Transform transform4 = forearm.transform
		            ulong local20 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(transform4, local20) //(Object x, Object y)

		            if (boolean4 == False)
		                RootMotion.FinalIK.IKSolver/Point hand = this.hand
		                UnityEngine.Transform transform5 = hand.transform
		                ulong local25 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(transform5, local25) //(Object x, Object y)

		                if (boolean5 == False)
		                    UnityEngine.Transform[] local27 = new UnityEngine.Transform[5]
		                    RootMotion.FinalIK.IKSolver/Point chest2 = this.chest
		                    local27[0] = local29
		                    RootMotion.FinalIK.IKSolver/Point shoulder2 = this.shoulder
		                    local27[1] = local31
		                    RootMotion.FinalIK.IKSolver/Point upperArm2 = this.upperArm
		                    local27[2] = local33
		                    RootMotion.FinalIK.IKSolver/Point forearm2 = this.forearm
		                    local27[3] = local35
		                    RootMotion.FinalIK.IKSolver/Point hand2 = this.hand
		                    local27[4] = local37

		                    UnityEngine.Object object = RootMotion.Hierarchy.ContainsDuplicate(local27) //(Object[] objects)
		                    ulong local41 = 0

		                    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(object, local41) //(Object x, Object y)

		                    if (boolean6 == False)
		                    else

		                        System.String name = object.name

		                        System.String string = System.String.Concat(name, " is represented multiple times in the ArmIK.") //(String str0, String str1)
		                        message. = string
		                        ulong local47 = 0
		                    endif
                            
		                    return local47
		                endif
                        
		                message. = "Please assign all bone slots of the Arm IK solver."
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Boolean SetChain(UnityEngine.Transform chest, UnityEngine.Transform shoulder, UnityEngine.Transform upperArm, UnityEngine.Transform forearm, UnityEngine.Transform hand, UnityEngine.Transform root)
		RootMotion.FinalIK.IKSolver/Point chest = this.chest
		chest.transform = chest
		RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder
		shoulder.transform = shoulder
		RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm
		upperArm.transform = upperArm
		RootMotion.FinalIK.IKSolver/Point forearm = this.forearm
		forearm.transform = 0
		RootMotion.FinalIK.IKSolver/Point hand = this.hand
		hand.transform = 0

		base.Initiate()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		RootMotion.FinalIK.IKSolver/Point[] local1 = new RootMotion.FinalIK.IKSolver/Point[5]
		RootMotion.FinalIK.IKSolver/Point chest = this.chest

		if (chest != 0)

		    if (local1 == 0)
                goto INSN_1837A036F
            endif
		endif
        
		local1[0] = chest
		RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder

		if (shoulder == 0)
            goto INSN_1837A0286
        endif

		if (local1 == 0)
            goto INSN_1837A038F
        endif

		INSN_1837A0286:
		local1[1] = shoulder
		RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm

		if (upperArm == 0)
            goto INSN_1837A02C3
        endif

		if (local1 == 0)
            goto INSN_1837A03AF
        endif

		INSN_1837A02C3:
		local1[2] = upperArm
		RootMotion.FinalIK.IKSolver/Point forearm = this.forearm

		if (forearm == 0)
            goto INSN_1837A0300
        endif

		if (local1 == 0)
            goto INSN_1837A03CF
        endif

		INSN_1837A0300:
		local1[3] = forearm
		RootMotion.FinalIK.IKSolver/Point hand = this.hand

		if (hand == 0)
            goto INSN_1837A033D
        endif

		if (local1 == 0)
            goto INSN_1837A03EF
        endif

		INSN_1837A033D:
		local1[4] = hand
		return local1
		throw new System.NullReferenceException()

		INSN_1837A036F:

		INSN_1837A038F:

		INSN_1837A03AF:

		INSN_1837A03CF:

		INSN_1837A03EF:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.IKSolver/Point chest = this.chest
		UnityEngine.Transform transform = chest.transform

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder
		    UnityEngine.Transform transform2 = shoulder.transform

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, transform) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm
		        UnityEngine.Transform transform3 = upperArm.transform

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, transform) //(Object x, Object y)

		        if (boolean3 == False)
		            RootMotion.FinalIK.IKSolver/Point forearm = this.forearm
		            UnityEngine.Transform transform4 = forearm.transform

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(transform4, transform) //(Object x, Object y)

		            if (boolean4 == False)
		                RootMotion.FinalIK.IKSolver/Point hand = this.hand
		                UnityEngine.Transform transform5 = hand.transform

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(transform5, transform) //(Object x, Object y)

		                if (boolean5 == False)
		                    ulong local22 = 0
		                    return local22
		                endif
                        
		                RootMotion.FinalIK.IKSolver/Point hand2 = this.hand
		                return hand2
		            endif
                    
		            RootMotion.FinalIK.IKSolver/Point forearm2 = this.forearm
		            return forearm2
		        endif
                
		        RootMotion.FinalIK.IKSolver/Point upperArm2 = this.upperArm
		        return upperArm2
		    endif
            
		    RootMotion.FinalIK.IKSolver/Point shoulder2 = this.shoulder
		    return shoulder2
		endif
        
		RootMotion.FinalIK.IKSolver/Point chest2 = this.chest
		return chest2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder

		shoulder.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm

		upperArm.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point forearm = this.forearm

		forearm.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point hand = this.hand

		hand.StoreDefaultLocalState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void FixTransforms()

		if ( != 0)
		    RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder

		    shoulder.FixTransform()
		    RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm

		    upperArm.FixTransform()
		    RootMotion.FinalIK.IKSolver/Point forearm = this.forearm

		    forearm.FixTransform()
		    RootMotion.FinalIK.IKSolver/Point hand = this.hand

		    hand.FixTransform()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void OnInitiate()
		RootMotion.FinalIK.IKSolver/Point hand = this.hand
		UnityEngine.Transform transform = hand.transform

		UnityEngine.Vector3 position = .position
		RootMotion.FinalIK.IKSolver/Point hand2 = this.hand
		System.Single single = position.z
		this.IKPosition.z = single
		UnityEngine.Transform transform2 = hand2.transform

		UnityEngine.Quaternion rotation = .rotation
		this.IKRotation = constant7

		this.Read()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void OnUpdate()

		this.Read()
		RootMotion.FinalIK.IKSolverVR/Arm arm = this.arm

		arm.PreSolve()
		RootMotion.FinalIK.IKSolverVR/Arm arm2 = this.arm

		arm2.ApplyOffsets()
		RootMotion.FinalIK.IKSolverVR/Arm arm3 = this.arm
		System.Boolean isLeft = this.isLeft

		arm3.Solve(isLeft) //(Boolean isLeft)
		RootMotion.FinalIK.IKSolverVR/Arm arm4 = this.arm

		arm4.ResetOffsets()

		this.Write()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void Solve()
		RootMotion.FinalIK.IKSolverVR/Arm arm = this.arm

		arm.PreSolve()
		RootMotion.FinalIK.IKSolverVR/Arm arm2 = this.arm

		arm2.ApplyOffsets()
		RootMotion.FinalIK.IKSolverVR/Arm arm3 = this.arm
		System.Boolean isLeft = this.isLeft

		arm3.Solve(isLeft) //(Boolean isLeft)
		RootMotion.FinalIK.IKSolverVR/Arm arm4 = this.arm

		arm4.PreSolve()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void Read()
		RootMotion.FinalIK.IKSolverVR/Arm arm = this.arm
		System.Single single = this.IKPosition.z
		arm.IKPosition.z = single
		RootMotion.FinalIK.IKSolverVR/Arm arm2 = this.arm
		System.Single iKPositionWeight = this.IKPositionWeight
		arm2.positionWeight = iKPositionWeight
		RootMotion.FinalIK.IKSolverVR/Arm arm3 = this.arm
		UnityEngine.Quaternion iKRotation = this.IKRotation
		arm3.IKRotation = iKRotation
		RootMotion.FinalIK.IKSolverVR/Arm arm4 = this.arm
		System.Single iKRotationWeight = this.IKRotationWeight
		arm4.rotationWeight = iKRotationWeight
		UnityEngine.Transform root = this.root
		UnityEngine.Vector3[] positions = this.positions

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z
		positions[1] = single2
		RootMotion.FinalIK.IKSolver/Point chest = this.chest
		UnityEngine.Vector3[] positions2 = this.positions
		UnityEngine.Transform transform = chest.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single3 = position2.z
		positions2[2] = single3
		RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder
		UnityEngine.Vector3[] positions3 = this.positions
		UnityEngine.Transform transform2 = shoulder.transform

		UnityEngine.Vector3 position3 = .position
		System.Single single4 = position3.z
		positions3[4] = single4
		RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm
		UnityEngine.Vector3[] positions4 = this.positions
		UnityEngine.Transform transform3 = upperArm.transform

		UnityEngine.Vector3 position4 = .position
		System.Single single5 = position4.z
		positions4[5] = single5
		RootMotion.FinalIK.IKSolver/Point forearm = this.forearm
		UnityEngine.Vector3[] positions5 = this.positions
		UnityEngine.Transform transform4 = forearm.transform

		UnityEngine.Vector3 position5 = .position
		System.Single single6 = position5.z
		positions5[7] = single6
		RootMotion.FinalIK.IKSolver/Point hand = this.hand
		UnityEngine.Vector3[] positions6 = this.positions
		UnityEngine.Transform transform5 = hand.transform

		UnityEngine.Vector3 position6 = .position
		System.Single single7 = position6.z
		positions6[8] = single7
		UnityEngine.Transform root2 = this.root
		UnityEngine.Quaternion[] rotations = this.rotations

		UnityEngine.Quaternion rotation = .rotation
		rotations[0] = constant38
		RootMotion.FinalIK.IKSolver/Point chest2 = this.chest
		UnityEngine.Quaternion[] rotations2 = this.rotations
		UnityEngine.Transform transform6 = chest2.transform

		UnityEngine.Quaternion rotation2 = .rotation
		rotations2[2] = constant44
		RootMotion.FinalIK.IKSolver/Point shoulder2 = this.shoulder
		UnityEngine.Quaternion[] rotations3 = this.rotations
		UnityEngine.Transform transform7 = shoulder2.transform

		UnityEngine.Quaternion rotation3 = .rotation
		rotations3[4] = constant50
		RootMotion.FinalIK.IKSolver/Point upperArm2 = this.upperArm
		UnityEngine.Quaternion[] rotations4 = this.rotations
		UnityEngine.Transform transform8 = upperArm2.transform

		UnityEngine.Quaternion rotation4 = .rotation
		rotations4[6] = constant56
		RootMotion.FinalIK.IKSolver/Point forearm2 = this.forearm
		UnityEngine.Quaternion[] rotations5 = this.rotations
		UnityEngine.Transform transform9 = forearm2.transform

		UnityEngine.Quaternion rotation5 = .rotation
		rotations5[8] = constant62
		RootMotion.FinalIK.IKSolver/Point hand2 = this.hand
		UnityEngine.Quaternion[] rotations6 = this.rotations
		UnityEngine.Transform transform10 = hand2.transform

		UnityEngine.Quaternion rotation6 = .rotation
		rotations6[10] = constant68
		RootMotion.FinalIK.IKSolverVR/Arm arm5 = this.arm
		UnityEngine.Quaternion[] rotations7 = this.rotations
		ulong local75 = 0
		UnityEngine.Vector3[] positions7 = this.positions

		arm5.Read(positions7, rotations7, local75, local83, local82, local81, local80, local79, local78) //(Vector3[] positions, Quaternion[] rotations, Boolean hasChest, Boolean hasNeck, Boolean hasShoulders, Boolean hasToes, Boolean hasLegs, Int32 rootIndex, Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void Write()
		RootMotion.FinalIK.IKSolverVR/Arm arm = this.arm

		arm.Write()
		RootMotion.FinalIK.IKSolver/Point shoulder = this.shoulder
		UnityEngine.Quaternion[] rotations = this.rotations
		UnityEngine.Transform transform = shoulder.transform
		UnityEngine.Quaternion local5 = rotations[4]

		transform.rotation = local5
		RootMotion.FinalIK.IKSolver/Point upperArm = this.upperArm
		UnityEngine.Quaternion[] rotations2 = this.rotations
		UnityEngine.Transform transform2 = upperArm.transform
		UnityEngine.Quaternion local10 = rotations2[6]

		transform2.rotation = local10
		RootMotion.FinalIK.IKSolver/Point forearm = this.forearm
		UnityEngine.Quaternion[] rotations3 = this.rotations
		UnityEngine.Transform transform3 = forearm.transform
		UnityEngine.Quaternion local15 = rotations3[8]

		transform3.rotation = local15
		RootMotion.FinalIK.IKSolver/Point hand = this.hand
		UnityEngine.Quaternion[] rotations4 = this.rotations
		UnityEngine.Transform transform4 = hand.transform
		UnityEngine.Quaternion local20 = rotations4[10]

		transform4.rotation = local20
		RootMotion.FinalIK.IKSolver/Point forearm2 = this.forearm
		UnityEngine.Vector3[] positions = this.positions
		UnityEngine.Transform transform5 = forearm2.transform
		UnityEngine.Vector3 local25 = positions[7]

		transform5.set_position()
		RootMotion.FinalIK.IKSolver/Point hand2 = this.hand
		UnityEngine.Vector3[] positions2 = this.positions
		UnityEngine.Transform transform6 = hand2.transform
		UnityEngine.Vector3 local30 = positions2[8]

		transform6.set_position()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverArm
	System.Void .ctor()
		this.IKRotationWeight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.IKRotation = constant8
		RootMotion.FinalIK.IKSolver/Point point = new RootMotion.FinalIK.IKSolver/Point()

		point..ctor()
		this.chest = point
		RootMotion.FinalIK.IKSolver/Point point2 = new RootMotion.FinalIK.IKSolver/Point()

		point2..ctor()
		this.shoulder = point2
		RootMotion.FinalIK.IKSolver/Point point3 = new RootMotion.FinalIK.IKSolver/Point()

		point3..ctor()
		this.upperArm = point3
		RootMotion.FinalIK.IKSolver/Point point4 = new RootMotion.FinalIK.IKSolver/Point()

		point4..ctor()
		this.forearm = point4
		RootMotion.FinalIK.IKSolver/Point point5 = new RootMotion.FinalIK.IKSolver/Point()

		point5..ctor()
		this.hand = point5
		RootMotion.FinalIK.IKSolverVR/Arm arm = new RootMotion.FinalIK.IKSolverVR/Arm()

		arm..ctor()
		this.arm = arm
		UnityEngine.Vector3[] local15 = new UnityEngine.Vector3[6]
		this.positions = local15
		UnityEngine.Quaternion[] local16 = new UnityEngine.Quaternion[6]
		this.rotations = local16

		base..ctor()
		return


