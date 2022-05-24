Type: FingerRig


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Boolean get_initiated()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void set_initiated(System.Boolean value)
		this.<initiated>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Boolean IsValid(System.String& errorMessage)
		RootMotion.FinalIK.Finger[] fingers = this.fingers
		ulong local3 = 0
		System.Int32 length = fingers.Length

		if (local3 < length)
		    RootMotion.FinalIK.Finger finger = fingers[local3]

		    System.Boolean isValid = finger.IsValid(errorMessage) //(String& errorMessage)

		    if (isValid != False)
		        local3 += 1
		    endif
            
		    ulong local8 = 0
		    return local8
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void AutoDetect()
		ulong local1 = 0
		ulong local2 = 0
		RootMotion.FinalIK.Finger[] local3 = new RootMotion.FinalIK.Finger[local2]
		this.fingers = local3

		UnityEngine.Transform transform = base.transform

		System.Int32 childCount = transform.childCount

		if (local1 < childCount)
		    ulong local8 = 0
		    UnityEngine.Transform[] local9 = new UnityEngine.Transform[local8]

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Transform child = transform2.GetChild(local1) //(Int32 index)

		    this.AddChildrenRecursive(child, local9) //(Transform parent, Transform[]& array)
		    System.Int32 length = local9.Length

		    if (length != 3)

		        if (length == 4)
		        endif
                
		        RootMotion.FinalIK.Finger finger = new RootMotion.FinalIK.Finger()
		        finger.weight = 1
		        finger.rotationWeight = 1

		        finger..ctor()
		        UnityEngine.Transform local18 = local9[0]
		        finger.bone1 = local18
		        UnityEngine.Transform local19 = local9[1]
		        finger.bone2 = local19
		        System.Int32 length2 = local9.Length

		        if (length2 != 3)
		            UnityEngine.Transform local21 = local9[2]
		            finger.bone3 = local21
		            UnityEngine.Transform local22 = local9[3]
		        else
		            UnityEngine.Transform local23 = local9[2]
		        endif
                
		        finger.tip = local23
		        finger.weight = 1
		        RootMotion.FinalIK.Finger[] fingers = this.fingers
		        System.Int32 length3 = fingers.Length
		        length3 += 1

		        System.Array.Resize<RootMotion.FinalIK.Finger>()
		        RootMotion.FinalIK.Finger[] fingers2 = this.fingers
		        System.Int32 length4 = fingers2.Length
		        throw new System.IndexOutOfRangeException()
		    endif
            
		    local1 += 1

		    UnityEngine.Transform transform3 = base.transform
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void AddFinger(UnityEngine.Transform bone1, UnityEngine.Transform bone2, UnityEngine.Transform bone3, UnityEngine.Transform tip, UnityEngine.Transform target)
		RootMotion.FinalIK.Finger finger = new RootMotion.FinalIK.Finger()
		finger.weight = 1
		finger.rotationWeight = 1

		finger..ctor()
		finger.bone1 = bone1
		finger.bone2 = bone2
		finger.bone3 = bone3
		finger.tip = 0
		finger.target = 0
		RootMotion.FinalIK.Finger[] fingers = this.fingers
		System.Int32 length = fingers.Length
		length += 1

		System.Array.Resize<RootMotion.FinalIK.Finger>()
		RootMotion.FinalIK.Finger[] fingers2 = this.fingers

		if (fingers != 0)
		    System.Int32 length2 = fingers2.Length
		    System.Int32 local12 = length2 - 1
		    local12 += 4
		    local12.m_value = finger
		    this.<initiated>k__BackingField = False

		    UnityEngine.Transform transform = base.transform
		    RootMotion.FinalIK.Finger[] fingers3 = this.fingers
		    System.Int32 length3 = fingers3.Length

		    finger.Initiate(transform, length3) //(Transform hand, Int32 index)
		    RootMotion.FinalIK.Finger[] fingers4 = this.fingers
		    System.Int32 length4 = fingers4.Length
		    System.Int32 local20 = length4 - 1
		    RootMotion.FinalIK.Finger finger2 = fingers4[local20]

		    if (finger2.<initiated>k__BackingField != False)
		        this.<initiated>k__BackingField = True
		    endif
            
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void RemoveFinger(System.Int32 index)
		ulong local2 = 0

		if (local2 <= )
		    RootMotion.FinalIK.Finger[] fingers = this.fingers
		    System.Int32 length = fingers.Length

		    if (index < length)

		        if (length != 1)
		            RootMotion.FinalIK.Finger[] local5 = new RootMotion.FinalIK.Finger[length]
		            ulong local6 = 0

		            while (local6 < )

		                if (local6 != index)
		                    throw new System.IndexOutOfRangeException()
		                    local6 += 1
		                endif
                        
		                local6 += 1
		            endwhile
                    
		            this.fingers = local5
		        else
		            ulong local8 = 0
		            RootMotion.FinalIK.Finger[] local9 = new RootMotion.FinalIK.Finger[local8]
		            this.fingers = local9
		        else

		            UnityEngine.Transform transform = base.transform
		            ulong local13 = 0

		            RootMotion.Warning.Log("RemoveFinger index out of bounds.", transform, local13) //(String message, Transform context, Boolean logInEditMode)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void AddChildrenRecursive(UnityEngine.Transform parent, UnityEngine.Transform[]& array)
		//UNKNOWN CLASS OFFSET READ HERE
		parent += 1

		System.Array.Resize<UnityEngine.Transform>()

		if (parent != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		      = parent.

		    if (constant4 == 0)
                goto INSN_1839A9F8E
            endif
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		array. = parent

		System.Int32 childCount = parent.childCount

		if (childCount != 1)
            goto INSN_1839A9F7E
        endif
		ulong local6 = 0

		UnityEngine.Transform child = parent.GetChild(local6) //(Int32 index)
		endwhile
    
		goto INSN_1839A9EF1
    
		return

		INSN_1839A9F8E:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void InitiateSolver()
		RootMotion.FinalIK.Finger[] fingers = this.fingers
		ulong local2 = 0
		this.<initiated>k__BackingField = True

		while (local2 < fingers.Length)
		    RootMotion.FinalIK.Finger finger = fingers[local2]

		    UnityEngine.Transform transform = base.transform

		    finger.Initiate(transform, local2) //(Transform hand, Int32 index)
		    RootMotion.FinalIK.Finger[] fingers2 = this.fingers
		    RootMotion.FinalIK.Finger finger2 = fingers2[local2]

		    if (finger2.<initiated>k__BackingField == False)
		        this.<initiated>k__BackingField = False
		    endif
            
		    local2 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void UpdateFingerSolvers()
		RootMotion.FinalIK.Finger[] fingers = this.fingers
		ulong local2 = 0
		System.Int32 length = fingers.Length

		if (local2 < length)
		    RootMotion.FinalIK.Finger finger = fingers[local2]
		    System.Single weight = this.weight

		    finger.Update(weight) //(Single masterWeight)
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void FixFingerTransforms()
		ulong local1 = 0

		if (local1 < this.weight)
		    RootMotion.FinalIK.Finger[] fingers = this.fingers
		    ulong local3 = 0
		    System.Int32 length = fingers.Length

		    if (local3 < length)
		        RootMotion.FinalIK.Finger finger = fingers[local3]

		        if (finger.<initiated>k__BackingField != False)

		            if (local1 < finger.weight)
		                RootMotion.FinalIK.IKSolverLimb solver = finger.solver

		                solver.FixTransforms()
		                UnityEngine.Transform bone3 = finger.bone3
		                ulong local9 = 0

		                System.Boolean boolean = UnityEngine.Object.op_Inequality(bone3, local9) //(Object x, Object y)

		                if (boolean != False)
		                    UnityEngine.Transform bone32 = finger.bone3
		                    System.Single single = finger.bone3DefaultLocalPosition.z

		                    bone32.set_localPosition()
		                    UnityEngine.Transform bone33 = finger.bone3
		                    UnityEngine.Quaternion bone3DefaultLocalRotation = finger.bone3DefaultLocalRotation

		                    bone33.localRotation = bone3DefaultLocalRotation
		                endif
                        
		                local3 += 1
		            endif
                    
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void StoreDefaultLocalState()
		RootMotion.FinalIK.Finger[] fingers = this.fingers
		ulong local2 = 0
		System.Int32 length = fingers.Length

		if (local2 < length)
		    RootMotion.FinalIK.Finger finger = fingers[local2]

		    if (constant3 == 0)
		    endif
            

		    if (finger.<initiated>k__BackingField == False)
                goto INSN_1839AA9B1
            endif
		    RootMotion.FinalIK.IKSolverLimb solver = finger.solver

		    solver.StoreDefaultLocalState()
		    UnityEngine.Transform bone3 = finger.bone3
		    ulong local8 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(bone3, local8) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_1839AA9B1
            endif
		    UnityEngine.Transform bone32 = finger.bone3

		    UnityEngine.Vector3 localPosition = .localPosition
		    UnityEngine.Transform bone33 = finger.bone3
		    System.Single single = localPosition.z
		    finger.bone3DefaultLocalPosition.z = single

		    UnityEngine.Quaternion localRotation = .localRotation
		    finger.bone3DefaultLocalRotation = constant20

		    INSN_1839AA9B1:
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void UpdateSolver()
		RootMotion.FinalIK.Finger[] fingers = this.fingers
		ulong local2 = 0
		System.Int32 length = fingers.Length

		if (local2 < length)
		    RootMotion.FinalIK.Finger finger = fingers[local2]
		    System.Single weight = this.weight

		    finger.Update(weight) //(Single masterWeight)
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void FixTransforms()
		ulong local1 = 0

		if (local1 < this.weight)
		    RootMotion.FinalIK.Finger[] fingers = this.fingers
		    ulong local3 = 0
		    System.Int32 length = fingers.Length

		    if (local3 < length)
		        RootMotion.FinalIK.Finger finger = fingers[local3]

		        if (finger.<initiated>k__BackingField != False)

		            if (local1 < finger.weight)
		                RootMotion.FinalIK.IKSolverLimb solver = finger.solver

		                solver.FixTransforms()
		                UnityEngine.Transform bone3 = finger.bone3
		                ulong local9 = 0

		                System.Boolean boolean = UnityEngine.Object.op_Inequality(bone3, local9) //(Object x, Object y)

		                if (boolean != False)
		                    UnityEngine.Transform bone32 = finger.bone3
		                    System.Single single = finger.bone3DefaultLocalPosition.z

		                    bone32.set_localPosition()
		                    UnityEngine.Transform bone33 = finger.bone3
		                    UnityEngine.Quaternion bone3DefaultLocalRotation = finger.bone3DefaultLocalRotation

		                    bone33.localRotation = bone3DefaultLocalRotation
		                endif
                        
		                local3 += 1
		            endif
                    
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.FingerRig
	System.Void .ctor()
		this.weight = 1
		ulong local1 = 0
		RootMotion.FinalIK.Finger[] local2 = new RootMotion.FinalIK.Finger[local1]
		this.fingers = local2

		base..ctor()
		return


