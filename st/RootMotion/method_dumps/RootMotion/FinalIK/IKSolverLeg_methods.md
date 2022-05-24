Type: IKSolverLeg


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Boolean IsValid(System.String& message)
		RootMotion.FinalIK.IKSolver/Point pelvis = this.pelvis
		UnityEngine.Transform transform = pelvis.transform
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, local5) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolver/Point thigh = this.thigh
		    UnityEngine.Transform transform2 = thigh.transform
		    ulong local10 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, local10) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IKSolver/Point calf = this.calf
		        UnityEngine.Transform transform3 = calf.transform
		        ulong local15 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, local15) //(Object x, Object y)

		        if (boolean3 == False)
		            RootMotion.FinalIK.IKSolver/Point foot = this.foot
		            UnityEngine.Transform transform4 = foot.transform
		            ulong local20 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(transform4, local20) //(Object x, Object y)

		            if (boolean4 == False)
		                RootMotion.FinalIK.IKSolver/Point point = this.toe
		                UnityEngine.Transform transform5 = point.transform
		                ulong local25 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(transform5, local25) //(Object x, Object y)

		                if (boolean5 == False)
		                    UnityEngine.Transform[] local27 = new UnityEngine.Transform[5]
		                    RootMotion.FinalIK.IKSolver/Point pelvis2 = this.pelvis
		                    local27[0] = local29
		                    RootMotion.FinalIK.IKSolver/Point thigh2 = this.thigh
		                    local27[1] = local31
		                    RootMotion.FinalIK.IKSolver/Point calf2 = this.calf
		                    local27[2] = local33
		                    RootMotion.FinalIK.IKSolver/Point foot2 = this.foot
		                    local27[3] = local35
		                    RootMotion.FinalIK.IKSolver/Point point2 = this.toe
		                    local27[4] = local37

		                    UnityEngine.Object object = RootMotion.Hierarchy.ContainsDuplicate(local27) //(Object[] objects)
		                    ulong local41 = 0

		                    System.Boolean boolean6 = UnityEngine.Object.op_Inequality(object, local41) //(Object x, Object y)

		                    if (boolean6 == False)
		                    else

		                        System.String name = object.name

		                        System.String string = System.String.Concat(name, " is represented multiple times in the LegIK.") //(String str0, String str1)
		                        message. = string
		                        ulong local47 = 0
		                    endif
                            
		                    return local47
		                endif
                        
		                message. = "Please assign all bone slots of the Leg IK solver."
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Boolean SetChain(UnityEngine.Transform pelvis, UnityEngine.Transform thigh, UnityEngine.Transform calf, UnityEngine.Transform foot, UnityEngine.Transform toe, UnityEngine.Transform root)
		RootMotion.FinalIK.IKSolver/Point pelvis = this.pelvis
		pelvis.transform = pelvis
		RootMotion.FinalIK.IKSolver/Point thigh = this.thigh
		thigh.transform = thigh
		RootMotion.FinalIK.IKSolver/Point calf = this.calf
		calf.transform = calf
		RootMotion.FinalIK.IKSolver/Point foot = this.foot
		foot.transform = 0
		RootMotion.FinalIK.IKSolver/Point point = this.toe
		point.transform = 0

		base.Initiate()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	RootMotion.FinalIK.IKSolver/Point[] GetPoints()
		RootMotion.FinalIK.IKSolver/Point[] local1 = new RootMotion.FinalIK.IKSolver/Point[5]
		RootMotion.FinalIK.IKSolver/Point pelvis = this.pelvis

		if (pelvis != 0)

		    if (local1 == 0)
                goto INSN_1837AF38F
            endif
		endif
        
		local1[0] = pelvis
		RootMotion.FinalIK.IKSolver/Point thigh = this.thigh

		if (thigh == 0)
            goto INSN_1837AF2A6
        endif

		if (local1 == 0)
            goto INSN_1837AF3AF
        endif

		INSN_1837AF2A6:
		local1[1] = thigh
		RootMotion.FinalIK.IKSolver/Point calf = this.calf

		if (calf == 0)
            goto INSN_1837AF2E3
        endif

		if (local1 == 0)
            goto INSN_1837AF3CF
        endif

		INSN_1837AF2E3:
		local1[2] = calf
		RootMotion.FinalIK.IKSolver/Point foot = this.foot

		if (foot == 0)
            goto INSN_1837AF320
        endif

		if (local1 == 0)
            goto INSN_1837AF3EF
        endif

		INSN_1837AF320:
		local1[3] = foot
		RootMotion.FinalIK.IKSolver/Point point = this.toe

		if (point == 0)
            goto INSN_1837AF35D
        endif

		if (local1 == 0)
            goto INSN_1837AF40F
        endif

		INSN_1837AF35D:
		local1[4] = point
		return local1
		throw new System.NullReferenceException()

		INSN_1837AF38F:

		INSN_1837AF3AF:

		INSN_1837AF3CF:

		INSN_1837AF3EF:

		INSN_1837AF40F:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	RootMotion.FinalIK.IKSolver/Point GetPoint(UnityEngine.Transform transform)
		RootMotion.FinalIK.IKSolver/Point pelvis = this.pelvis
		UnityEngine.Transform transform = pelvis.transform

		System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform) //(Object x, Object y)

		if (boolean == False)
		    RootMotion.FinalIK.IKSolver/Point thigh = this.thigh
		    UnityEngine.Transform transform2 = thigh.transform

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(transform2, transform) //(Object x, Object y)

		    if (boolean2 == False)
		        RootMotion.FinalIK.IKSolver/Point calf = this.calf
		        UnityEngine.Transform transform3 = calf.transform

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(transform3, transform) //(Object x, Object y)

		        if (boolean3 == False)
		            RootMotion.FinalIK.IKSolver/Point foot = this.foot
		            UnityEngine.Transform transform4 = foot.transform

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(transform4, transform) //(Object x, Object y)

		            if (boolean4 == False)
		                RootMotion.FinalIK.IKSolver/Point point = this.toe
		                UnityEngine.Transform transform5 = point.transform

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(transform5, transform) //(Object x, Object y)

		                if (boolean5 == False)
		                    ulong local22 = 0
		                    return local22
		                endif
                        
		                RootMotion.FinalIK.IKSolver/Point point2 = this.toe
		                return point2
		            endif
                    
		            RootMotion.FinalIK.IKSolver/Point foot2 = this.foot
		            return foot2
		        endif
                
		        RootMotion.FinalIK.IKSolver/Point calf2 = this.calf
		        return calf2
		    endif
            
		    RootMotion.FinalIK.IKSolver/Point thigh2 = this.thigh
		    return thigh2
		endif
        
		RootMotion.FinalIK.IKSolver/Point pelvis2 = this.pelvis
		return pelvis2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point thigh = this.thigh

		thigh.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point calf = this.calf

		calf.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point foot = this.foot

		foot.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/Point point = this.toe

		point.StoreDefaultLocalState()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void FixTransforms()

		if ( != 0)
		    RootMotion.FinalIK.IKSolver/Point thigh = this.thigh

		    thigh.FixTransform()
		    RootMotion.FinalIK.IKSolver/Point calf = this.calf

		    calf.FixTransform()
		    RootMotion.FinalIK.IKSolver/Point foot = this.foot

		    foot.FixTransform()
		    RootMotion.FinalIK.IKSolver/Point point = this.toe

		    point.FixTransform()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void OnInitiate()
		RootMotion.FinalIK.IKSolver/Point point = this.toe
		UnityEngine.Transform transform = point.transform

		UnityEngine.Vector3 position = .position
		RootMotion.FinalIK.IKSolver/Point point2 = this.toe
		System.Single single = position.z
		this.IKPosition.z = single
		UnityEngine.Transform transform2 = point2.transform

		UnityEngine.Quaternion rotation = .rotation
		this.IKRotation = constant7

		this.Read()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void OnUpdate()

		this.Read()
		RootMotion.FinalIK.IKSolverVR/Leg leg = this.leg
		System.Single single = this.heelOffset.z
		System.Single single2 = leg.heelPositionOffset.z
		leg.heelPositionOffset.z = single
		RootMotion.FinalIK.IKSolverVR/Leg leg2 = this.leg

		leg2.PreSolve()
		RootMotion.FinalIK.IKSolverVR/Leg leg3 = this.leg

		leg3.ApplyOffsets()
		RootMotion.FinalIK.IKSolverVR/Leg leg4 = this.leg

		leg4.Solve(True) //(Boolean stretch)
		RootMotion.FinalIK.IKSolverVR/Leg leg5 = this.leg

		leg5.ResetOffsets()

		this.Write()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void Solve()
		RootMotion.FinalIK.IKSolverVR/Leg leg = this.leg
		System.Single single = this.heelOffset.z
		System.Single single2 = leg.heelPositionOffset.z
		leg.heelPositionOffset.z = single
		RootMotion.FinalIK.IKSolverVR/Leg leg2 = this.leg

		leg2.PreSolve()
		RootMotion.FinalIK.IKSolverVR/Leg leg3 = this.leg

		leg3.ApplyOffsets()
		RootMotion.FinalIK.IKSolverVR/Leg leg4 = this.leg

		leg4.Solve(True) //(Boolean stretch)
		RootMotion.FinalIK.IKSolverVR/Leg leg5 = this.leg

		leg5.PreSolve()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void Read()
		RootMotion.FinalIK.IKSolverVR/Leg leg = this.leg
		System.Single single = this.IKPosition.z
		leg.IKPosition.z = single
		RootMotion.FinalIK.IKSolverVR/Leg leg2 = this.leg
		System.Single iKPositionWeight = this.IKPositionWeight
		leg2.positionWeight = iKPositionWeight
		RootMotion.FinalIK.IKSolverVR/Leg leg3 = this.leg
		UnityEngine.Quaternion iKRotation = this.IKRotation
		leg3.IKRotation = iKRotation
		RootMotion.FinalIK.IKSolverVR/Leg leg4 = this.leg
		System.Single iKRotationWeight = this.IKRotationWeight
		leg4.rotationWeight = iKRotationWeight
		UnityEngine.Transform root = this.root
		UnityEngine.Vector3[] positions = this.positions

		UnityEngine.Vector3 position = .position
		System.Single single2 = position.z
		positions[1] = single2
		RootMotion.FinalIK.IKSolver/Point pelvis = this.pelvis
		UnityEngine.Vector3[] positions2 = this.positions
		UnityEngine.Transform transform = pelvis.transform

		UnityEngine.Vector3 position2 = .position
		System.Single single3 = position2.z
		positions2[2] = single3
		RootMotion.FinalIK.IKSolver/Point thigh = this.thigh
		UnityEngine.Vector3[] positions3 = this.positions
		UnityEngine.Transform transform2 = thigh.transform

		UnityEngine.Vector3 position3 = .position
		System.Single single4 = position3.z
		positions3[4] = single4
		RootMotion.FinalIK.IKSolver/Point calf = this.calf
		UnityEngine.Vector3[] positions4 = this.positions
		UnityEngine.Transform transform3 = calf.transform

		UnityEngine.Vector3 position4 = .position
		System.Single single5 = position4.z
		positions4[5] = single5
		RootMotion.FinalIK.IKSolver/Point foot = this.foot
		UnityEngine.Vector3[] positions5 = this.positions
		UnityEngine.Transform transform4 = foot.transform

		UnityEngine.Vector3 position5 = .position
		System.Single single6 = position5.z
		positions5[7] = single6
		RootMotion.FinalIK.IKSolver/Point point = this.toe
		UnityEngine.Vector3[] positions6 = this.positions
		UnityEngine.Transform transform5 = point.transform

		UnityEngine.Vector3 position6 = .position
		System.Single single7 = position6.z
		positions6[8] = single7
		UnityEngine.Transform root2 = this.root
		UnityEngine.Quaternion[] rotations = this.rotations

		UnityEngine.Quaternion rotation = .rotation
		rotations[0] = constant38
		RootMotion.FinalIK.IKSolver/Point pelvis2 = this.pelvis
		UnityEngine.Quaternion[] rotations2 = this.rotations
		UnityEngine.Transform transform6 = pelvis2.transform

		UnityEngine.Quaternion rotation2 = .rotation
		rotations2[2] = constant44
		RootMotion.FinalIK.IKSolver/Point thigh2 = this.thigh
		UnityEngine.Quaternion[] rotations3 = this.rotations
		UnityEngine.Transform transform7 = thigh2.transform

		UnityEngine.Quaternion rotation3 = .rotation
		rotations3[4] = constant50
		RootMotion.FinalIK.IKSolver/Point calf2 = this.calf
		UnityEngine.Quaternion[] rotations4 = this.rotations
		UnityEngine.Transform transform8 = calf2.transform

		UnityEngine.Quaternion rotation4 = .rotation
		rotations4[6] = constant56
		RootMotion.FinalIK.IKSolver/Point foot2 = this.foot
		UnityEngine.Quaternion[] rotations5 = this.rotations
		UnityEngine.Transform transform9 = foot2.transform

		UnityEngine.Quaternion rotation5 = .rotation
		rotations5[8] = constant62
		RootMotion.FinalIK.IKSolver/Point point2 = this.toe
		UnityEngine.Quaternion[] rotations6 = this.rotations
		UnityEngine.Transform transform10 = point2.transform

		UnityEngine.Quaternion rotation6 = .rotation
		rotations6[10] = constant68
		RootMotion.FinalIK.IKSolverVR/Leg leg5 = this.leg
		UnityEngine.Quaternion[] rotations7 = this.rotations
		ulong local75 = 0
		UnityEngine.Vector3[] positions7 = this.positions

		leg5.Read(positions7, rotations7, local75, local83, local82, local81, local80, local79, local78) //(Vector3[] positions, Quaternion[] rotations, Boolean hasChest, Boolean hasNeck, Boolean hasShoulders, Boolean hasToes, Boolean hasLegs, Int32 rootIndex, Int32 index)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void Write()
		RootMotion.FinalIK.IKSolverVR/Leg leg = this.leg

		leg.Write()
		RootMotion.FinalIK.IKSolver/Point thigh = this.thigh
		UnityEngine.Quaternion[] rotations = this.rotations
		UnityEngine.Transform transform = thigh.transform
		UnityEngine.Quaternion local5 = rotations[4]

		transform.rotation = local5
		RootMotion.FinalIK.IKSolver/Point calf = this.calf
		UnityEngine.Quaternion[] rotations2 = this.rotations
		UnityEngine.Transform transform2 = calf.transform
		UnityEngine.Quaternion local10 = rotations2[6]

		transform2.rotation = local10
		RootMotion.FinalIK.IKSolver/Point foot = this.foot
		UnityEngine.Quaternion[] rotations3 = this.rotations
		UnityEngine.Transform transform3 = foot.transform
		UnityEngine.Quaternion local15 = rotations3[8]

		transform3.rotation = local15
		RootMotion.FinalIK.IKSolver/Point point = this.toe
		UnityEngine.Quaternion[] rotations4 = this.rotations
		UnityEngine.Transform transform4 = point.transform
		UnityEngine.Quaternion local20 = rotations4[10]

		transform4.rotation = local20
		RootMotion.FinalIK.IKSolver/Point calf2 = this.calf
		UnityEngine.Vector3[] positions = this.positions
		UnityEngine.Transform transform5 = calf2.transform
		UnityEngine.Vector3 local25 = positions[5]

		transform5.set_position()
		RootMotion.FinalIK.IKSolver/Point foot2 = this.foot
		UnityEngine.Vector3[] positions2 = this.positions
		UnityEngine.Transform transform6 = foot2.transform
		UnityEngine.Vector3 local30 = positions2[7]

		transform6.set_position()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverLeg
	System.Void .ctor()
		this.IKRotationWeight = 1

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.IKRotation = constant8
		RootMotion.FinalIK.IKSolver/Point point = new RootMotion.FinalIK.IKSolver/Point()

		point..ctor()
		this.pelvis = point
		RootMotion.FinalIK.IKSolver/Point point2 = new RootMotion.FinalIK.IKSolver/Point()

		point2..ctor()
		this.thigh = point2
		RootMotion.FinalIK.IKSolver/Point point3 = new RootMotion.FinalIK.IKSolver/Point()

		point3..ctor()
		this.calf = point3
		RootMotion.FinalIK.IKSolver/Point point4 = new RootMotion.FinalIK.IKSolver/Point()

		point4..ctor()
		this.foot = point4
		RootMotion.FinalIK.IKSolver/Point point5 = new RootMotion.FinalIK.IKSolver/Point()

		point5..ctor()
		this.toe = point5
		RootMotion.FinalIK.IKSolverVR/Leg leg = new RootMotion.FinalIK.IKSolverVR/Leg()

		leg..ctor()
		this.leg = leg
		UnityEngine.Vector3[] local15 = new UnityEngine.Vector3[6]
		this.positions = local15
		UnityEngine.Quaternion[] local16 = new UnityEngine.Quaternion[6]
		this.rotations = local16

		base..ctor()
		return


