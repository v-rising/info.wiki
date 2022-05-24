Type: IKSolver


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Boolean IsValid()
		System.String empty = System.String.Empty

		System.Boolean isValid = this.IsValid(empty) //(String& message)
		return isValid



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void Initiate(UnityEngine.Transform root)
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreInitiate = this.OnPreInitiate

		if (onPreInitiate != 0)

		    onPreInitiate.Invoke()
		endif
        
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(root, local6) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1850E4924
        endif

		UnityEngine.Debug.LogError("Initiating IKSolver with null root Transform.") //(Object message)

		INSN_1850E4924:
		this.root = root
		this.<initiated>k__BackingField = False
		System.String empty = System.String.Empty

		System.Boolean isValid = this.IsValid(empty) //(String& message)

		if (isValid == False)
            goto INSN_1850E49B2
        endif

		this.OnInitiate()

		this.StoreDefaultLocalState()
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostInitiate = this.OnPostInitiate
		this.<initiated>k__BackingField = True
		this.firstInitiation = False

		if (onPostInitiate == 0)
            goto INSN_1850E49C5
        endif

		onPostInitiate.Invoke()
		return

		INSN_1850E49B2:
		ulong local14 = 0

		RootMotion.Warning.Log(empty, root, local14) //(String message, Transform context, Boolean logInEditMode)

		INSN_1850E49C5:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void Update()
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = this.OnPreUpdate

		if (onPreUpdate != 0)

		    onPreUpdate.Invoke()
		endif
        

		if (this.firstInitiation == False)
            goto INSN_1850E4EBE
        endif
		UnityEngine.Transform root = this.root

		this.Initiate(root) //(Transform root)

		INSN_1850E4EBE:

		if (this.<initiated>k__BackingField == False)
            goto INSN_1850E4EEC
        endif

		this.OnUpdate()
		RootMotion.FinalIK.IKSolver/UpdateDelegate onPostUpdate = this.OnPostUpdate

		if (onPostUpdate == 0)
            goto INSN_1850E4EEC
        endif

		onPostUpdate.Invoke()
		return

		INSN_1850E4EEC:
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	UnityEngine.Vector3 GetIKPosition()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void SetIKPosition(UnityEngine.Vector3 position)
		System.Single single = position.z
		this.IKPosition.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Single GetIKPositionWeight()
		System.Single iKPositionWeight = this.IKPositionWeight
		return iKPositionWeight



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void SetIKPositionWeight(System.Single weight)
		ulong local2 = 0

		System.Single single = UnityEngine.Mathf.Clamp(weight, local2, 1) //(Single value, Single min, Single max)
		this.IKPositionWeight = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	UnityEngine.Transform GetRoot()
		UnityEngine.Transform root = this.root
		return root



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Boolean get_initiated()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void set_initiated(System.Boolean value)
		this.<initiated>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void LogWarning(System.String message)
		UnityEngine.Transform root = this.root

		RootMotion.Warning.Log(message, root, True) //(String message, Transform context, Boolean logInEditMode)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	static UnityEngine.Transform ContainsDuplicateBone(RootMotion.FinalIK.IKSolver/Bone[] bones)
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 length = bones.Length

		while (local2 < length)
		    ulong local4 = 0
		    System.Int32 length2 = bones.Length

		    if (local4 < length2)

		        if (local1 != local4)
		            RootMotion.FinalIK.IKSolver/Bone bone = bones[local1]
		            UnityEngine.Transform transform = bone.transform
		            length = local4
		            RootMotion.FinalIK.IKSolver/Bone bone2 = bones[local4]
		            UnityEngine.Transform transform2 = bone2.transform

		            System.Boolean boolean = UnityEngine.Object.op_Equality(transform, transform2) //(Object x, Object y)

		            if (boolean != False)
                        goto INSN_1850E473E
                    endif
		        endif
                
		        local4 += 1
		    endif
            
		    local1 += 1
		    local2 = local1
		endwhile
        
		goto INSN_1850E476C
        
		RootMotion.FinalIK.IKSolver/Bone bone3 = bones[]
		UnityEngine.Transform transform3 = bone3.transform
		return transform3

		INSN_1850E476C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	static System.Boolean HierarchyIsValid(RootMotion.FinalIK.IKSolver/Bone[] bones)
		System.Int32 length = bones.Length

		if (1 < length)
		    RootMotion.FinalIK.IKSolver/Bone bone = bones[]
		    RootMotion.FinalIK.IKSolver/Bone bone2 = bones[]
		    UnityEngine.Transform transform = bone2.transform
		    UnityEngine.Transform transform2 = bone.transform

		    System.Boolean isAncestor = RootMotion.Hierarchy.IsAncestor(transform2, transform) //(Transform transform, Transform ancestor)

		    if (isAncestor != False)
		         += 1
		    endif
            
		    ulong local8 = 0
		    return local8
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	static System.Single PreSolveBones(RootMotion.FinalIK.IKSolver/Bone[]& bones)
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.Vector3 position = local1.position
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.Quaternion rotation = local1.rotation
		local1 += 1
		endwhile
    
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 -1 = 4294967295
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 1 = 1
		//UNKNOWN CLASS OFFSET READ HERE
		  = local1.
		  = local1.
		ulong local10 = 0

		System.Single sqrMagnitude = .sqrMagnitude
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local12 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Inverse(local2) //(Quaternion rotation)
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		  = quaternion.
		  = local12.
		  = local12.

		UnityEngine.Vector3 vector3 = UnityEngine.Quaternion.op_Multiply()
		local1 += 1

		if (constant44 == 0)
		endwhile
    
		goto INSN_1850E4DBD
    

		INSN_1850E4DBD:
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.IKSolver
	System.Void .ctor()
		this.IKPositionWeight = 1
		this.firstInitiation = True

		base..ctor()
		return


