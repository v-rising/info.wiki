Type: Spine


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_pelvis()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[pelvisIndex]
		return virtualBone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_firstSpineBone()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 spineIndex = this.spineIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[spineIndex]
		return virtualBone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_chest()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones

		if (this.hasChest == False)
		    System.Int32 spineIndex = this.spineIndex
		else
		    System.Int32 chestIndex = this.chestIndex
		endif
        
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[chestIndex]
		return virtualBone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_neck()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 neckIndex = this.neckIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[neckIndex]
		return virtualBone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	RootMotion.FinalIK.IKSolverVR/VirtualBone get_head()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 headIndex = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[headIndex]
		return virtualBone
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	UnityEngine.Quaternion get_anchorRotation()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void set_anchorRotation(UnityEngine.Quaternion value)
		this.<anchorRotation>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	UnityEngine.Quaternion get_anchorRelativeToHead()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void set_anchorRelativeToHead(UnityEngine.Quaternion value)
		this.<anchorRelativeToHead>k__BackingField = constant1
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void OnRead(UnityEngine.Vector3[] positions, UnityEngine.Quaternion[] rotations, System.Boolean hasChest, System.Boolean hasNeck, System.Boolean hasShoulders, System.Boolean hasToes, System.Boolean hasLegs, System.Int32 rootIndex, System.Int32 index)
		System.Int32 length = positions.Length
		System.Int32 length2 = rotations.Length
		positions += positions
		UnityEngine.Vector3 local13 = positions[rotations]
		UnityEngine.Vector3 local14 = positions[positions]
		positions += positions
		UnityEngine.Vector3 local15 = positions[rotations]
		UnityEngine.Vector3 local16 = positions[positions]
		positions += positions
		UnityEngine.Vector3 local17 = positions[rotations]
		UnityEngine.Vector3 local18 = positions[positions]
		positions += positions
		UnityEngine.Vector3 local19 = positions[rotations]
		UnityEngine.Vector3 local20 = positions[positions]
		positions += positions
		UnityEngine.Vector3 local21 = positions[rotations]
		this.hasLegs = positions

		if (hasChest == False)
		    System.Single local22 = local14.x
		endif
        

		if ( != 0)
            goto INSN_185E608F7
        endif
		this.hasChest = hasChest
		this.hasNeck = 
		UnityEngine.Vector3 local23 = positions[1]
		UnityEngine.Quaternion local26 = rotations[0]

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		System.Single single = up.z

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single2 = vector3.z

		UnityEngine.Vector3 vector32 = RootMotion.V3Tools.ExtractVertical()
		System.Single single3 = vector32.z

		System.Single magnitude = .magnitude
		this.headHeight = magnitude
		System.Single local38 = single3 + 1
		if ( == 0) local38 = single3
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] local39 = new RootMotion.FinalIK.IKSolverVR/VirtualBone[local38]
		this.bones = local39
		System.Boolean local40 = hasChest + 1
		this.chestIndex = local40
		System.Int64 local41 = 1
		this.neckIndex = local41
		System.UInt32 local42 = local41 + 1

		if (hasChest == False)
            goto INSN_185E603FF
        endif
		this.neckIndex = local42

		INSN_185E603FF:

		if ( == 0)
            goto INSN_185E6040C
        endif
		local42 += 1
		this.neckIndex = local42

		INSN_185E6040C:
		this.headIndex = local42

		if (hasChest == False)
            goto INSN_185E60422
        endif
		System.Int64 local43 = 3
		this.headIndex = local43

		INSN_185E60422:

		if ( == 0)
            goto INSN_185E60430
        endif
		System.UInt32 local44 = local43 + 1
		this.headIndex = local44

		INSN_185E60430:
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		virtualBone..ctor()
		virtualBone.readPosition.z = virtualBone
		virtualBone.solverPosition.z = virtualBone
		virtualBone.readRotation = local13
		virtualBone.solverRotation = local13

		if (virtualBone == 0)
            goto INSN_185E60D24
        endif
		bones[0] = virtualBone
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		virtualBone2..ctor()
		virtualBone2.readPosition.z = virtualBone2
		virtualBone2.solverPosition.z = virtualBone2
		virtualBone2.readRotation = local15
		virtualBone2.solverRotation = local15

		if (virtualBone2 == 0)
            goto INSN_185E60D44
        endif
		bones2[1] = virtualBone2
		System.Int32 chestIndex = this.chestIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		virtualBone3..ctor()
		virtualBone3.readPosition.z = local16
		virtualBone3.solverPosition.z = local16
		virtualBone3.readRotation = local17
		virtualBone3.solverRotation = local17

		if (virtualBone3 == 0)
            goto INSN_185E60D64
        endif
		chestIndex += 4
		virtualBone3. = virtualBone3

		if ( == 0)
            goto INSN_185E6064C
        endif
		System.Int32 neckIndex = this.neckIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		virtualBone4..ctor()
		virtualBone4.readPosition.z = virtualBone4
		virtualBone4.solverPosition.z = virtualBone4
		virtualBone4.readRotation = local19
		virtualBone4.solverRotation = local19

		if (virtualBone4 == 0)
            goto INSN_185E60D84
        endif
		neckIndex += 4
		virtualBone4. = virtualBone4

		INSN_185E6064C:
		System.Int32 headIndex = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = new RootMotion.FinalIK.IKSolverVR/VirtualBone()

		virtualBone5..ctor()
		virtualBone5.readPosition.z = local20
		virtualBone5.solverPosition.z = local20
		virtualBone5.readRotation = local21
		virtualBone5.solverRotation = local21

		if (virtualBone5 == 0)
            goto INSN_185E60DA4
        endif
		headIndex += 4
		virtualBone5. = virtualBone5

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.pelvisRotationOffset = constant59

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.chestRotationOffset = constant61

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		this.headRotationOffset = constant64

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		UnityEngine.Quaternion local71 = rotations[0]

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()
		this.<anchorRelativeToHead>k__BackingField = constant72

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()
		UnityEngine.Quaternion local77 = rotations[0]

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		this.anchorRelativeToPelvis = constant78
		UnityEngine.Quaternion local81 = rotations[0]

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		System.Single single4 = forward.z

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single single5 = vector33.z
		this.IKPositionHead.z = local20
		this.IKPositionPelvis.z = virtualBone5
		this.faceDirection.z = single5
		this.IKRotationHead = local21
		this.IKRotationPelvis = local13
		UnityEngine.Quaternion local88 = rotations[0]

		UnityEngine.Vector3 forward2 = UnityEngine.Vector3.forward
		System.Single single6 = forward2.z

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single7 = vector34.z
		this.goalPositionChest.z = local95

		INSN_185E608F7:

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.op_Multiply()
		this.pelvisRelativeRotation = constant97

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Quaternion quaternion8 = UnityEngine.Quaternion.op_Multiply()
		this.chestRelativeRotation = constant104

		UnityEngine.Quaternion quaternion9 = UnityEngine.Quaternion.Inverse()
		UnityEngine.Quaternion local108 = rotations[0]

		UnityEngine.Vector3 forward3 = UnityEngine.Vector3.forward
		System.Single single8 = forward3.z

		UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		System.Single single9 = vector35.z

		UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		System.Single single10 = vector36.z
		this.chestForward.z = single10
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local120 = bones6[0]
		local120.readPosition.z = virtualBone5
		local120.solverPosition.z = virtualBone5
		local120.readRotation = local13
		local120.solverRotation = local13
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones7 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local122 = bones7[1]
		local122.readPosition.z = local24
		local122.solverPosition.z = local24
		local122.readRotation = local15
		local122.solverRotation = local15

		if (bones5 == 0)
            goto INSN_185E60B0A
        endif
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones8 = this.bones
		System.Int32 chestIndex2 = this.chestIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone6 = bones8[chestIndex2]
		virtualBone6.readPosition.z = local16
		virtualBone6.solverPosition.z = local16
		virtualBone6.readRotation = local17
		virtualBone6.solverRotation = local17

		INSN_185E60B0A:

		if ( == 0)
            goto INSN_185E60B5E
        endif
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones9 = this.bones
		System.Int32 neckIndex2 = this.neckIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone7 = bones9[neckIndex2]
		virtualBone7.readRotation = constant75
		virtualBone7.readPosition.z = neckIndex2
		virtualBone7.solverRotation = constant75
		virtualBone7.solverPosition.z = neckIndex2

		INSN_185E60B5E:
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones10 = this.bones
		System.Int32 headIndex2 = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone8 = bones10[headIndex2]
		virtualBone8.readPosition.z = local20
		virtualBone8.solverPosition.z = local20
		virtualBone8.readRotation = local21
		virtualBone8.solverRotation = local21

		System.Single single11 = UnityEngine.Vector3.Distance()
		System.Single local134 = single11 / 0.7
		this.sizeMlp = local134
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void PreSolve()
		UnityEngine.Transform headTarget = this.headTarget
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(headTarget, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Transform headTarget2 = this.headTarget

		    UnityEngine.Vector3 position = .position
		    UnityEngine.Transform headTarget3 = this.headTarget
		    System.Single single = position.z
		    this.IKPositionHead.z = single

		    UnityEngine.Quaternion rotation = .rotation
		    this.IKRotationHead = constant14
		endif
        
		UnityEngine.Transform chestGoal = this.chestGoal
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(chestGoal, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_185E60F81
        endif
		UnityEngine.Transform chestGoal2 = this.chestGoal

		UnityEngine.Vector3 position2 = .position
		System.Single single2 = position2.z
		this.goalPositionChest.z = single2

		INSN_185E60F81:
		UnityEngine.Transform pelvisTarget = this.pelvisTarget
		ulong local22 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(pelvisTarget, local22) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_185E61007
        endif
		UnityEngine.Transform pelvisTarget2 = this.pelvisTarget

		UnityEngine.Vector3 position3 = .position
		UnityEngine.Transform pelvisTarget3 = this.pelvisTarget
		System.Single single3 = position3.z
		this.IKPositionPelvis.z = single3

		UnityEngine.Quaternion rotation2 = .rotation
		this.IKRotationPelvis = constant33

		INSN_185E61007:
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 headIndex = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[headIndex]
		System.Single single4 = this.IKPositionHead.z
		ulong local36 = 0
		System.Single single5 = virtualBone.solverPosition.z

		UnityEngine.Vector3 vector3 = RootMotion.V3Tools.Lerp()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Single single6 = vector3.z
		this.headPosition.z = single6
		System.Int32 headIndex2 = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones2[headIndex2]
		UnityEngine.Quaternion solverRotation = virtualBone2.solverRotation
		UnityEngine.Quaternion iKRotationHead = this.IKRotationHead

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.Lerp()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		this.headRotation = constant44
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones3[pelvisIndex]
		UnityEngine.Quaternion solverRotation2 = virtualBone3.solverRotation
		UnityEngine.Quaternion iKRotationPelvis = this.IKRotationPelvis

		UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.Lerp()
		this.pelvisRotation = constant50
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void ApplyOffsets()
		System.Single single = this.headPosition.z
		this.headPosition.z = single

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()
		ulong local16 = 0
		ulong local17 = 0

		if (boolean == False)

		    UnityEngine.Vector3 vector32 = RootMotion.V3Tools.ExtractHorizontal()
		    System.Single single2 = vector32.z
		      =  * .
		      =  * .

		    if ( <= local17)

		        UnityEngine.Vector3 normalized = single2.normalized
		    else

		        System.Single magnitude = single2.magnitude
		        System.Single minHeadHeight = this.minHeadHeight

		        if (minHeadHeight <= magnitude)
                    goto INSN_185E5ED60
                endif

		        UnityEngine.Vector3 normalized2 = single2.normalized
		        minHeadHeight = magnitude
		    endif
            

		    INSN_185E5ED60:
		    System.Single single3 = this.rootPosition.z
		    magnitude = minHeadHeight
		    magnitude = local32
		    this.headPosition.z = single3
		else
		    System.Single minHeadHeight2 = this.minHeadHeight
		    System.Single single4 = this.headPosition.y

		    System.Single single5 = System.Math.Max(minHeadHeight2, single4) //(Single val1, Single val2)
		    this.headPosition.y = single5
		endif
        

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		this.headRotation = constant15
		System.Int32 headIndex = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[headIndex]
		System.Single single6 = this.headPosition.z
		this.headDeltaPosition.z = single6
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[pelvisIndex]

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion3 = RootMotion.QuaTools.FromToRotation()
		System.Single pelvisRotationWeight = this.pelvisRotationWeight
		this.pelvisDeltaRotation = constant21

		if (local17 >= pelvisRotationWeight)
            goto INSN_185E5F071
        endif

		if (pelvisRotationWeight <= local17)
            goto INSN_185E5F013
        endif

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.op_Multiply()
		UnityEngine.Quaternion pelvisRotation = this.pelvisRotation

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.Lerp()

		INSN_185E5F013:

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()
		this.<anchorRotation>k__BackingField = constant24
		return

		INSN_185E5F071:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void CalculateChestTargetRotation(RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone, RootMotion.FinalIK.IKSolverVR/Arm[] arms)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		this.chestTargetRotation = constant2

		this.AdjustChestByHands()

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector34.z
		this.faceDirection.z = single
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void Solve(RootMotion.FinalIK.IKSolverVR/VirtualBone rootBone, RootMotion.FinalIK.IKSolverVR/Leg[] legs, RootMotion.FinalIK.IKSolverVR/Arm[] arms)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		this.chestTargetRotation = constant2

		this.AdjustChestByHands()

		UnityEngine.Vector3 right = UnityEngine.Vector3.right

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		System.Single single = vector3.z

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector33 = UnityEngine.Vector3.Cross()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		ulong local33 = 0
		this.faceDirection.z = single
		System.Single rootHeadingOffset = this.rootHeadingOffset
		ulong local35 = 0

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis(180, local35) //(Single angle, Vector3 axis)

		UnityEngine.Vector3 vector35 = UnityEngine.Quaternion.op_Multiply()
		ulong local44 = 0

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Inverse()

		UnityEngine.Vector3 vector36 = UnityEngine.Quaternion.op_Multiply()
		System.Single local49 =  * 57.29578
		System.Single maxRootAngle = this.maxRootAngle

		if (local49 > maxRootAngle)
		endif
        
		rootHeadingOffset = maxRootAngle

		if (rootHeadingOffset <= local49)
            goto INSN_185E61936
        endif

		INSN_185E61936:
		ulong local53 = 0

		UnityEngine.Vector3 up3 = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector37 = UnityEngine.Quaternion.op_Multiply()
		rootHeadingOffset = maxRootAngle

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.AngleAxis(local49, local53) //(Single angle, Vector3 axis)

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		rootBone.solverRotation = constant8
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[pelvisIndex]

		UnityEngine.Vector3 up4 = UnityEngine.Vector3.up
		ulong local71 = 0

		UnityEngine.Vector3 vector38 = UnityEngine.Quaternion.op_Multiply()
		ulong local75 = 0
		System.Single single2 = this.headDeltaPosition.z

		this.TranslatePelvis(legs, local44, local71) //(Leg[] legs, Vector3 deltaPosition, Quaternion deltaRotation)

		this.FABRIKPass()
		System.Single neckStiffness = this.neckStiffness
		System.Single local85 = neckStiffness * this.rotationWeight
		System.Single chestClampWeight = this.chestClampWeight

		this.Bend()

		if ( >= 1)
            goto INSN_185E61CE2
        endif
		System.Single chestGoalWeight = this.chestGoalWeight

		if (chestGoalWeight <= local33)
            goto INSN_185E61CE2
        endif
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Int32 chestIndex = this.chestIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones2[chestIndex]

		UnityEngine.Vector3 vector39 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		System.Int32 chestIndex2 = this.chestIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones3[chestIndex2]

		UnityEngine.Quaternion quaternion6 = UnityEngine.Quaternion.FromToRotation()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		System.Int32 chestIndex3 = this.chestIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = bones4[chestIndex3]

		UnityEngine.Quaternion quaternion7 = UnityEngine.Quaternion.op_Multiply()
		System.Int32 chestIndex4 = this.chestIndex
		System.Int32 pelvisIndex2 = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		System.Single chestGoalWeight2 = this.chestGoalWeight
		System.Single local114 = chestGoalWeight2 * this.rotationWeight
		System.Single chestClampWeight2 = this.chestClampWeight

		this.Bend(bones5, pelvisIndex2, chestIndex4, quaternion7, quaternion7, chestClampWeight2, local75, local114) //(VirtualBone[] bones, Int32 firstIndex, Int32 lastIndex, Quaternion targetRotation, Quaternion rotationOffset, Single clampWeight, Boolean uniformWeight, Single w)

		INSN_185E61CE2:

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		System.Int32 headIndex = this.headIndex
		System.Int32 length = bones6.Length
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = bones6[headIndex]
		System.Int32 pelvisIndex3 = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone6 = bones6[pelvisIndex3]
		System.Single single3 = virtualBone6.solverPosition.z

		base.MovePosition()

		if ( >= 1)
            goto INSN_185E61E3D
        endif

		this.FABRIKPass()

		INSN_185E61E3D:
		System.Single rotationWeight = this.rotationWeight
		System.Single headClampWeight = this.headClampWeight

		this.Bend()

		this.SolvePelvis()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void FABRIKPass(UnityEngine.Vector3 animatedPelvisPos, UnityEngine.Vector3 rootUp, System.Single weight)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[pelvisIndex]
		System.Single maintainPelvisPosition = this.maintainPelvisPosition

		System.Single single = UnityEngine.Mathf.Clamp01(maintainPelvisPosition) //(Single value)
		single = weight
		single = weight

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Int32 length = bones2.Length
		RootMotion.FinalIK.IKSolverVR/VirtualBone local20 = bones2[0]
		System.Int32 local21 = length - 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones2[local21]
		System.Single single2 = local20.solverPosition.z

		System.Single single3 = UnityEngine.Vector3.Distance()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones

		RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveFABRIK()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void SolvePelvis()
		System.Single pelvisPositionWeight = this.pelvisPositionWeight
		ulong local2 = 0

		if (pelvisPositionWeight > local2)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		    System.Int32 headIndex = this.headIndex
		    System.Int32 length = bones.Length
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[headIndex]
		    UnityEngine.Quaternion solverRotation = virtualBone.solverRotation
		    System.Int32 pelvisIndex = this.pelvisIndex
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[pelvisIndex]
		    ulong local13 = 0
		    System.Int32 length2 = bones.Length

		    if (local13 < length2)
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones[local13]
		        System.Single single = virtualBone3.solverPosition.z
		        local13 += 1
		        virtualBone3.solverPosition.z = single
		    endif
            
		    ulong local17 = 0

		    UnityEngine.Vector3 right = UnityEngine.Vector3.right

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply(local13, local17) //(Quaternion rotation, Vector3 point)
		    System.Boolean hasNeck = this.hasNeck
		    System.Single pelvisPositionWeight2 = this.pelvisPositionWeight

		    if (this.hasChest == local13)
                goto INSN_185E614F5
            endif
		    System.Single single2 = this.headPosition.z
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones

		    if (hasNeck != False)
                goto INSN_185E614B1
            endif
		    System.Single local31 = pelvisPositionWeight2 * 0.75

		    RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()

		    INSN_185E614B1:
		    System.Single local33 = local31 * 0.6

		    RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		    System.Single pelvisPositionWeight3 = this.pelvisPositionWeight
		    System.Single local36 = pelvisPositionWeight3 * 0.6

		    INSN_185E614F5:

		    if (bones2 == 0)
                goto INSN_185E6155E
            endif
		    System.Single local37 = local36 * 0.75
		    System.Single single3 = this.headPosition.z
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones

		    RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		    System.Single pelvisPositionWeight4 = this.pelvisPositionWeight

		    INSN_185E6155E:
		    System.Single single4 = this.headPosition.z
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones

		    RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveTrigonometric()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		    System.Int32 headIndex2 = this.headIndex
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = bones5[headIndex2]
		    virtualBone4.solverRotation = solverRotation
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void Write(UnityEngine.Vector3[]& solvedPositions, UnityEngine.Quaternion[]& solvedRotations)
		System.Int32 index = this.index
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local5 = bones[0]
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Int32 index2 = this.index
		RootMotion.FinalIK.IKSolverVR/VirtualBone local9 = bones2[0]
		bones2 += bones2
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		RootMotion.FinalIK.IKSolverVR/VirtualBone local12 = bones3[1]
		System.Int32 index3 = this.index
		index3 += 1
		index3 += 2
		index3 += index3

		if (this.hasChest != False)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		    System.Int32 chestIndex = this.chestIndex
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones4[chestIndex]
		    System.Int32 index4 = this.index
		    index4 += 2
		    index4 += 2
		    index4 += index4
		endif
        

		if (this.hasNeck == False)
            goto INSN_185E625F5
        endif
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		System.Int32 neckIndex = this.neckIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones5[neckIndex]
		System.Int32 index5 = this.index
		index5 += 3
		index5 += 2
		index5 += index5

		INSN_185E625F5:
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones6 = this.bones
		System.Int32 headIndex = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones6[headIndex]
		headIndex += 2
		headIndex += headIndex
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void ResetOffsets()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		this.pelvisPositionOffset.z = single

		UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		System.Single single2 = zero2.z
		this.chestPositionOffset.z = single2
		System.Single single3 = this.locomotionHeadPositionOffset.z
		this.headPositionOffset.z = single3

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.pelvisRotationOffset = constant5

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.chestRotationOffset = constant7

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		this.headRotationOffset = constant8
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void AdjustChestByHands(UnityEngine.Quaternion& chestTargetRotation, RootMotion.FinalIK.IKSolverVR/Arm[] arms)

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse()
		RootMotion.FinalIK.IKSolverVR/Arm local6 = arms[0]

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		RootMotion.FinalIK.IKSolverVR/Arm local13 = arms[1]

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward
		ulong local23 = 0
		System.Single rotateChestByHands = this.rotateChestByHands
		System.Single local28 = rotateChestByHands * 5

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector33 = UnityEngine.Quaternion.op_Multiply()
		System.Single local34 = local28 * 57.29578

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.AngleAxis(local34, local23) //(Single angle, Vector3 axis)

		UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		chestTargetRotation.x = constant10

		UnityEngine.Vector3 up2 = UnityEngine.Vector3.up
		ulong local42 = 0
		System.Single rotateChestByHands2 = this.rotateChestByHands
		System.Single local44 = rotateChestByHands2 * 0.5

		UnityEngine.Vector3 back = UnityEngine.Vector3.back

		UnityEngine.Vector3 vector34 = UnityEngine.Quaternion.op_Multiply()
		System.Single local50 = local44 * 57.29578

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.AngleAxis(local50, local42) //(Single angle, Vector3 axis)

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		chestTargetRotation.x = constant16
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void InverseTranslateToHead(RootMotion.FinalIK.IKSolverVR/Leg[] legs, System.Boolean limited, System.Boolean useCurrentLegMag, UnityEngine.Vector3 offset, System.Single w)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 headIndex = this.headIndex
		System.Int32 length = bones.Length
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[headIndex]
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[pelvisIndex]
		System.Single single = virtualBone2.solverPosition.z

		if (limited != False)

		    UnityEngine.Vector3 vector3 = virtualBone2.LimitPelvisPosition()
		else
		endif
        

		base.MovePosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void TranslatePelvis(RootMotion.FinalIK.IKSolverVR/Leg[] legs, UnityEngine.Vector3 deltaPosition, UnityEngine.Quaternion deltaRotation)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones = this.bones
		System.Int32 headIndex = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[headIndex]
		ulong local9 = 0
		System.Int32 2 = 2

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.ClampRotation()

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		System.Single rotationWeight = this.rotationWeight
		System.Single local15 = rotationWeight * this.bodyRotStiffness

		UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Slerp()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones2 = this.bones
		System.Int32 pelvisIndex = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones2[pelvisIndex]

		UnityEngine.Quaternion quaternion3 = RootMotion.QuaTools.FromToRotation()

		UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Slerp()
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones3 = this.bones
		System.Int32 pelvisIndex2 = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones3[pelvisIndex2]
		ulong local30 = 0

		UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.op_Multiply()
		ulong local33 = 0

		RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint(bones3, local33, deltaPosition, local30) //(VirtualBone[] bones, Int32 index, Vector3 point, Quaternion rotation)
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones4 = this.bones
		System.Int32 headIndex2 = this.headIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = bones4[headIndex2]

		UnityEngine.Vector3 forward = UnityEngine.Vector3.forward

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 up = UnityEngine.Vector3.up

		UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()

		UnityEngine.Vector3 vector33 = RootMotion.V3Tools.ExtractVertical()

		System.Single magnitude = bones4.magnitude
		System.Single moveBodyBackWhenCrouching = this.moveBodyBackWhenCrouching
		System.Single local58 = moveBodyBackWhenCrouching * this.headHeight
		RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones5 = this.bones
		System.Int32 pelvisIndex3 = this.pelvisIndex
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = bones5[pelvisIndex3]
		magnitude = local58

		UnityEngine.Vector3 vector34 = virtualBone5.LimitPelvisPosition()
		System.Single single = vector34.z

		base.MovePosition()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	UnityEngine.Vector3 LimitPelvisPosition(RootMotion.FinalIK.IKSolverVR/Leg[] legs, UnityEngine.Vector3 pelvisPosition, System.Boolean useCurrentLegMag, System.Int32 it)

		if ("{il2cpp array field legs->}" != 0)

		    if ( != 0)
		        ulong local5 = 0
		        ulong local6 = 0
		          = pelvisPosition.

		        if (local6 < )

		            [instruction error - managed method being called is null]
		              = local5.

		            RootMotion.FinalIK.IKSolverVR/VirtualBone lastBone = this.lastBone
		            System.Single single = lastBone.solverPosition.z

		            System.Single single2 = UnityEngine.Vector3.Distance()
		            local5 += 1
		        endif
                
		    endif
            
		    ulong local13 = 0

		    if ( <= local13)
                goto INSN_185E5FFE1
            endif
		    ulong local14 = 0

		    if (local14 < pelvisPosition.upVector)

		        RootMotion.FinalIK.IKSolverVR/VirtualBone pelvis = legs.pelvis
		        System.Single single3 = pelvis.solverPosition.z
		          = useCurrentLegMag.

		        RootMotion.FinalIK.IKSolverVR/VirtualBone thigh = legs.thigh
		        System.Single single4 = thigh.solverPosition.z

		        if ( != 0)
		        else
		        endif
                

		        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.ClampMagnitude()
		        System.Single single5 = vector3.z
		          = useCurrentLegMag.
		        local14 += 1
		        useCurrentLegMag. = single5
		    endwhile
            
		    goto INSN_185E60029
            
		    local13 += 1
		endif
        
		  = useCurrentLegMag.
		this. = 
		return this

		INSN_185E60029:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void Bend(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 firstIndex, System.Int32 lastIndex, UnityEngine.Quaternion targetRotation, System.Single clampWeight, System.Boolean uniformWeight, System.Single w)
		ulong local8 = 0

		if (local8 < constant1)
		    System.Int32 length = bones.Length

		    if (length != 0)
		        lastIndex -= firstIndex
		        lastIndex += 1
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[lastIndex]
		        UnityEngine.Quaternion solverRotation = virtualBone.solverRotation

		        UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		        ulong local14 = 0
		        System.Int32 2 = 2

		        UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.ClampRotation()

		        if (constant15 != 0)
		        else
		        endif
                
		        System.Int32 local18 = lastIndex + 1

		        if (firstIndex >= local18)
                    goto INSN_185E5F60A
                endif
		        System.Int64 local19 = 1
		        local19 -= firstIndex

		        while (constant15 == 0)

		            System.Single single = UnityEngine.Mathf.Clamp()
		            RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[firstIndex]
		            System.Single single2 = virtualBone2.solverPosition.z

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		            UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Slerp()

		            RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		            firstIndex += 1
		        endwhile
                
		        goto INSN_185E5F576
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void Bend(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 firstIndex, System.Int32 lastIndex, UnityEngine.Quaternion targetRotation, UnityEngine.Quaternion rotationOffset, System.Single clampWeight, System.Boolean uniformWeight, System.Single w)
		ulong local9 = 0

		if (local9 < )
		    System.Int32 length = bones.Length

		    if (length != 0)
		        lastIndex -= firstIndex
		        lastIndex += 1
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[lastIndex]
		        UnityEngine.Quaternion solverRotation = virtualBone.solverRotation

		        UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()

		        UnityEngine.Quaternion quaternion2 = RootMotion.QuaTools.ClampRotation()

		        if ( != 0)
		        endif
                
		        System.Int32 local20 = lastIndex + 1

		        if (firstIndex >= local20)
                    goto INSN_185E5F358
                endif

		        while ( == 0)

		            if (lastIndex != 1)

		                if (lastIndex != 2)

		                    if (lastIndex != 3)

		                        if (lastIndex <= 3)
                                    goto INSN_185E5F28A
                                endif
		                    else

		                        if (firstIndex != 0)

		                            if (firstIndex != 1)
		                            else
		                            else
		                            else

		                                if (firstIndex == 0)
		                                else
		                                else
		                                endif
                                        
		                                RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[firstIndex]
		                                System.Single single = virtualBone2.solverPosition.z

		                                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		                                UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Slerp()

		                                UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.Slerp()

		                                RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		                                firstIndex += 1
		                            endwhile
                                    
		                            goto INSN_185E5F28A
                                    
		                        endif
                                
		                        return
		                        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/Spine
	System.Void .ctor()
		this.positionWeight = 1
		this.rotationWeight = 1
		this.minHeadHeight = 0.8
		this.bodyPosStiffness = 0.55
		this.bodyRotStiffness = 0.1
		this.neckStiffness = 0.2
		this.rotateChestByHands = 1
		this.chestClampWeight = 0.5
		this.headClampWeight = 0.6
		this.moveBodyBackWhenCrouching = 0.5
		this.maintainPelvisPosition = 0.2
		this.maxRootAngle = 25

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity
		this.IKRotationHead = constant3

		UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		this.IKRotationPelvis = constant5

		UnityEngine.Quaternion identity3 = UnityEngine.Quaternion.identity
		this.pelvisRotationOffset = constant7

		UnityEngine.Quaternion identity4 = UnityEngine.Quaternion.identity
		this.chestRotationOffset = constant9

		UnityEngine.Quaternion identity5 = UnityEngine.Quaternion.identity
		this.headRotationOffset = constant11

		UnityEngine.Quaternion identity6 = UnityEngine.Quaternion.identity
		this.headRotation = constant13

		UnityEngine.Quaternion identity7 = UnityEngine.Quaternion.identity
		this.pelvisRotation = constant15

		UnityEngine.Quaternion identity8 = UnityEngine.Quaternion.identity
		this.anchorRelativeToPelvis = constant17

		UnityEngine.Quaternion identity9 = UnityEngine.Quaternion.identity
		this.pelvisRelativeRotation = constant19

		UnityEngine.Quaternion identity10 = UnityEngine.Quaternion.identity
		this.chestRelativeRotation = constant21

		UnityEngine.Quaternion identity11 = UnityEngine.Quaternion.identity
		this.pelvisDeltaRotation = constant23

		UnityEngine.Quaternion identity12 = UnityEngine.Quaternion.identity
		this.spineIndex = 1
		this.chestIndex = 18446744073709551615
		this.chestTargetRotation = constant24
		this.headIndex = 4294967295

		base..ctor()
		return


