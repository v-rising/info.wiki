Type: VirtualBone


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	System.Void .ctor(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)

		base..ctor()
		System.Single single = position.z
		this.readPosition.z = single
		this.readRotation = constant1
		this.solverPosition.z = single
		this.solverRotation = constant3
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	System.Void Read(UnityEngine.Vector3 position, UnityEngine.Quaternion rotation)
		System.Single single = position.z
		this.readPosition.z = single
		this.readRotation = constant1
		this.solverPosition.z = single
		this.solverRotation = constant2
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void SwingRotation(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 index, UnityEngine.Vector3 swingTarget, System.Single weight)
		ulong local4 = 0

		if (local4 < weight)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[index]

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[index]

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		    System.Int32 length = bones.Length

		    if (index < length)
		        length = index
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones[length]

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()
		        index += 1
		        virtualBone3.solverRotation = constant9
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Single PreSolve(RootMotion.FinalIK.IKSolverVR/VirtualBone[]& bones)
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 -1 = 4294967295
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 1 = 1
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		  = local1.
		ulong local5 = 0

		System.Single sqrMagnitude = .sqrMagnitude
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local7 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse(local2) //(Quaternion rotation)
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		  = quaternion.
		  = local7.
		  = local7.

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		local1 += 1
		endwhile
    
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void RotateAroundPoint(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 index, UnityEngine.Vector3 point, UnityEngine.Quaternion rotation)
		System.Int32 length = bones.Length

		if (index < length)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[index]

		    if (virtualBone != 0)

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single = point.z
		        virtualBone.solverPosition.z = single
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[index]

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		        virtualBone2.solverRotation = constant7
		    endif
            
		    index += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void RotateBy(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 index, UnityEngine.Quaternion rotation)
		System.Int32 length = bones.Length

		if (index < length)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[index]

		    if (virtualBone != 0)
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[index]

		        UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		        System.Single single = vector3.z
		        virtualBone.solverPosition.z = single
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones[index]

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply()
		        virtualBone3.solverRotation = constant8
		    endif
            
		    index += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void RotateBy(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, UnityEngine.Quaternion rotation)
		ulong local2 = 0
		System.Int32 length = bones.Length

		if (local2 < length)
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local2]

		    if (virtualBone != 0)

		        if (local2 > 0)
		            RootMotion.FinalIK.IKSolverVR/VirtualBone local5 = bones[0]

		            UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		            System.Single single = vector3.z
		            virtualBone.solverPosition.z = single
		            System.Int32 length2 = bones.Length
		        endif
                
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[local2]

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.op_Multiply(local2, rotation) //(Quaternion lhs, Quaternion rhs)
		        virtualBone2.solverRotation = constant10
		    endif
            
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void RotateTo(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 index, UnityEngine.Quaternion rotation)
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[index]
		UnityEngine.Quaternion solverRotation = virtualBone.solverRotation

		UnityEngine.Quaternion quaternion = RootMotion.QuaTools.FromToRotation()
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[index]
		System.Single single = virtualBone2.solverPosition.z

		RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void SolveTrigonometric(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, System.Int32 first, System.Int32 second, System.Int32 third, UnityEngine.Vector3 targetPosition, UnityEngine.Vector3 bendNormal, System.Single weight)
		ulong local7 = 0
		ulong local8 = 0

		if (local8 < )
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[third]
		    System.Single single = virtualBone.solverPosition.z

		    System.Single single2 = UnityEngine.Mathf.Clamp01()
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[first]
		    System.Single single3 = virtualBone2.solverPosition.z

		    System.Single sqrMagnitude = .sqrMagnitude

		    if (virtualBone2 != 0)
		        System.Int32 length = bones.Length
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones[second]
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = bones[first]
		        System.Single single4 = virtualBone4.solverPosition.z
		        System.Single single5 = virtualBone3.solverPosition.z

		        System.Single sqrMagnitude2 = .sqrMagnitude
		        System.Int32 length2 = bones.Length
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = bones[third]
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone6 = bones[second]
		        sqrMagnitude = sqrMagnitude2
		        System.Single single6 = virtualBone6.solverPosition.z
		        sqrMagnitude = sqrMagnitude2
		        sqrMagnitude2 = sqrMagnitude
		        System.Single single7 = virtualBone5.solverPosition.z

		        System.Single sqrMagnitude3 = .sqrMagnitude
		          = single7.

		        UnityEngine.Vector3 vector3 = UnityEngine.Vector3.Cross()
		        sqrMagnitude3 = sqrMagnitude
		        sqrMagnitude3 = sqrMagnitude2
		        sqrMagnitude = sqrMagnitude3
		        ulong local35 = 0
		        System.Single local36 = sqrMagnitude * 0.5
		        sqrMagnitude3 = local36
		        sqrMagnitude3 = sqrMagnitude2

		        System.Single single8 = UnityEngine.Mathf.Clamp(sqrMagnitude3, local35, Infinity) //(Single value, Single min, Single max)
		        sqrMagnitude2 = single8

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		        System.Single single9 = zero.z

		        System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		        if (boolean == False)

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		            UnityEngine.Vector3 vector32 = UnityEngine.Quaternion.op_Multiply()
		        else

		            UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		        endif
                
		        System.Single single10 = zero2.z
		        System.Int32 length3 = bones.Length
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone7 = bones[second]
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone8 = bones[first]
		        sqrMagnitude = single8
		        System.Single single11 = virtualBone8.solverPosition.z
		        System.Single single12 = virtualBone7.solverPosition.z
		        single12 = sqrMagnitude

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.FromToRotation()
		        ulong local60 = 0

		        UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.Lerp()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone9 = bones[first]
		        System.Single single13 = virtualBone9.solverPosition.z

		        RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		        System.Int32 length4 = bones.Length
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone10 = bones[third]
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone11 = bones[second]
		        System.Single single14 = virtualBone11.solverPosition.z
		        System.Single single15 = virtualBone10.solverPosition.z
		        System.Single single16 = virtualBone11.solverPosition.z

		        UnityEngine.Quaternion quaternion4 = UnityEngine.Quaternion.FromToRotation()

		        UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity

		        UnityEngine.Quaternion quaternion5 = UnityEngine.Quaternion.Lerp()
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone12 = bones[second]
		        System.Single single17 = virtualBone12.solverPosition.z

		        RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateAroundPoint()
		    endif
            
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static UnityEngine.Vector3 GetDirectionToBendPoint(UnityEngine.Vector3 direction, System.Single directionMag, UnityEngine.Vector3 bendDirection, System.Single sqrMag1, System.Single sqrMag2)
		System.Single local6 =  * 0.5

		System.Single single = UnityEngine.Mathf.Clamp()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z

		System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		if (boolean == False)

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		    UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		else

		    UnityEngine.Vector3 zero2 = UnityEngine.Vector3.zero
		endif
        
		System.Single single3 = zero2.z
		direction.z = single3
		return direction



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void SolveFABRIK(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, UnityEngine.Vector3 startPosition, UnityEngine.Vector3 targetPosition, System.Single weight, System.Single minNormalizedTargetDistance, System.Int32 iterations, System.Single length, UnityEngine.Vector3 startOffset)
		ulong local8 = 0
		ulong local9 = 0

		if (local9 < weight)

		    if ( > local9)
		        System.Single single = startPosition.z
		        System.Single single2 = targetPosition.z

		        System.Single magnitude = .magnitude
		          =  * .

		        System.Single single3 = UnityEngine.Mathf.Max(magnitude, magnitude) //(Single a, Single b)
		        System.Single single4 = startPosition.z
		        System.Single single5 = targetPosition.z
		        single3 = weight

		        System.Single single6 = UnityEngine.Mathf.Clamp01(single3) //(Single value)
		        single6 = single3
		        targetPosition.z = single4
		    endif
            
		    ulong local20 = 0

		    if ( <= 0)
                goto INSN_1845208F0
            endif
		    System.Int32 length = bones.Length
		    System.Int32 local22 = length - 1
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local22]
		    System.Single single7 = targetPosition.z
		    System.Single single8 = virtualBone.solverPosition.z

		    System.Single single9 = UnityEngine.Mathf.Clamp01(weight) //(Single value)
		    virtualBone.solverPosition.z = single8
		    System.Int32 length2 = bones.Length

		    if (length2 > -1)
		        System.Int32 length3 = bones.Length
		        local22 = length2
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[local22]
		        local22 += 1
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone3 = bones[local22]
		        System.Single single10 = virtualBone3.solverPosition.z

		        UnityEngine.Vector3 vector3 = RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveFABRIKJoint()
		        System.Single single11 = vector3.z
		        virtualBone2.solverPosition.z = single11
		    endif
            

		    if (local20 != 0)
                goto INSN_18452080E
            endif
		    ulong local39 = 0

		    while (local39 < bones.Length)
		        RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone4 = bones[local39]
		        single9 = single7
		        System.Single single12 = virtualBone4.solverPosition.z
		        single9 = weight
		        local39 += 1
		        virtualBone4.solverPosition.z = single12
		    endwhile
            
		    RootMotion.FinalIK.IKSolverVR/VirtualBone local42 = bones[0]
		    System.Int64 local43 = 1
		    System.Single single13 = startPosition.z
		    local42.solverPosition.z = single13
		    System.Int32 length4 = bones.Length

		    if (local43 >= length4)
                goto INSN_1845208DC
            endif
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone5 = bones[local43]
		    RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone6 = bones[local43]
		    System.Single single14 = virtualBone5.solverPosition.z

		    UnityEngine.Vector3 vector32 = RootMotion.FinalIK.IKSolverVR/VirtualBone.SolveFABRIKJoint()
		    local43 += 1
		    System.Single single15 = vector32.z
		    virtualBone5.solverPosition.z = single15

		    INSN_1845208DC:
		    local20 += 1

		    if (local20 >= )
                goto INSN_1845208F0
            endif
		endwhile
        
		goto INSN_184520A24
        
		ulong local54 = 0
		ulong local55 = 0
		System.Int32 length5 = bones.Length
		System.Int32 local57 = length5 - 1

		if (local55 >= local57)
            goto INSN_18452095E
        endif
		local54 += 1
		RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone7 = bones[local54]
		System.Single single16 = virtualBone7.solverPosition.z

		RootMotion.FinalIK.IKSolverVR/VirtualBone.SwingRotation()
		local54 += 1

		INSN_18452095E:
		endif
    
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static UnityEngine.Vector3 SolveFABRIKJoint(UnityEngine.Vector3 pos1, UnityEngine.Vector3 pos2, System.Single length)
		System.Single single = pos2.z

		UnityEngine.Vector3 normalized = .normalized
		System.Single single2 = normalized.z
		length = single
		pos1.z = single2
		return pos1



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolverVR/VirtualBone
	static System.Void SolveCCD(RootMotion.FinalIK.IKSolverVR/VirtualBone[] bones, UnityEngine.Vector3 targetPosition, System.Single weight, System.Int32 iterations)
		ulong local4 = 0

		if (local4 < weight)
		    ulong local5 = 0

		    if (iterations > 0)
		        System.Int32 length = bones.Length

		        if (length > -1)
		            System.Int32 length2 = bones.Length
		            System.Int32 local8 = length2 - 1
		            RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone = bones[local8]
		            local8 = length
		            RootMotion.FinalIK.IKSolverVR/VirtualBone virtualBone2 = bones[local8]
		            System.Single single = virtualBone2.solverPosition.z
		            System.Single single2 = virtualBone.solverPosition.z
		            System.Single single3 = virtualBone2.solverPosition.z
		            System.Single single4 = targetPosition.z

		            UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.FromToRotation()

		            if (weight < 1)

		                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		                UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.Lerp()
		            else
		            endif
                    

		            RootMotion.FinalIK.IKSolverVR/VirtualBone.RotateBy()
		        endif
                
		        local5 += 1
		    endwhile
            
		    goto INSN_18452032C
            
		endif
        
		endif
    
		return

		INSN_18452032C:
		throw new System.NullReferenceException()


