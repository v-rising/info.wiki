Type: HandPoser


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HandPoser
	System.Void AutoMapping()
		UnityEngine.Transform poseRoot = this.poseRoot
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(poseRoot, local3) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Transform poseRoot2 = this.poseRoot

		    UnityEngine.Transform[] componentsInChildren = poseRoot2.GetComponentsInChildren<UnityEngine.Transform>()
		else
		    ulong local7 = 0
		    UnityEngine.Transform[] local8 = new UnityEngine.Transform[local7]
		endif
        
		this.poseChildren = local8
		UnityEngine.Transform poseRoot3 = this.poseRoot
		this._poseRoot = poseRoot3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HandPoser
	System.Void InitiatePoser()

		UnityEngine.Transform[] componentsInChildren = base.GetComponentsInChildren<UnityEngine.Transform>()
		this.children = componentsInChildren

		this.StoreDefaultState()
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HandPoser
	System.Void FixPoserTransforms()
		ulong local1 = 0
		UnityEngine.Transform[] children = this.children

		while (local1 < children.Length)
		    UnityEngine.Vector3[] defaultLocalPositions = this.defaultLocalPositions
		    System.Int32 0 = 0
		    UnityEngine.Transform transform = children[local1]

		    transform.set_localPosition()
		    UnityEngine.Transform[] children2 = this.children
		    UnityEngine.Quaternion[] defaultLocalRotations = this.defaultLocalRotations
		    System.Int32 2 = 2
		     += defaultLocalRotations
		    UnityEngine.Transform transform2 = children2[local1]

		    transform2.set_localRotation()
		    UnityEngine.Transform[] children3 = this.children
		    local1 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HandPoser
	System.Void UpdatePoser()
		ulong local1 = 0

		if (local1 < )

		    if (local1 < )
		        UnityEngine.Transform _poseRoot = this._poseRoot
		        UnityEngine.Transform poseRoot = this.poseRoot

		        System.Boolean boolean = UnityEngine.Object.op_Inequality(_poseRoot, poseRoot) //(Object x, Object y)

		        if (boolean != False)

		            this.AutoMapping()
		        endif
                
		        UnityEngine.Transform poseRoot2 = this.poseRoot
		        ulong local8 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(poseRoot2, local8) //(Object x, Object y)

		        if (boolean2 != False)
                    goto INSN_1839B7102
                endif
		        UnityEngine.Transform[] children = this.children
		        UnityEngine.Transform[] poseChildren = this.poseChildren
		        System.Int32 length = poseChildren.Length

		        if (children.Length != length)
                    goto INSN_1839B70B2
                endif
		        System.Single weight = this.weight
		        ulong local14 = 0
		        System.Single local15 = weight * this.localPositionWeight
		        System.Single local16 = weight * this.localRotationWeight

		        while (local14 < children.Length)
		            UnityEngine.Transform transform = children[local14]

		            UnityEngine.Transform transform2 = base.transform

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(transform, transform2) //(Object x, Object y)

		            if (boolean3 != False)
		                UnityEngine.Transform[] children2 = this.children
		                UnityEngine.Transform transform3 = children2[local14]

		                UnityEngine.Quaternion localRotation = transform.localRotation
		                UnityEngine.Transform[] poseChildren2 = this.poseChildren
		                UnityEngine.Transform transform4 = poseChildren2[local14]

		                UnityEngine.Quaternion localRotation2 = transform.localRotation

		                UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Lerp()

		                transform3.set_localRotation()
		                UnityEngine.Transform[] children3 = this.children
		                UnityEngine.Transform transform5 = children3[local14]

		                UnityEngine.Vector3 localPosition = transform3.localPosition
		                System.Single single = localPosition.z
		                UnityEngine.Transform[] poseChildren3 = this.poseChildren
		                UnityEngine.Transform transform6 = poseChildren3[local14]

		                UnityEngine.Vector3 localPosition2 = transform3.localPosition
		                System.Single single2 = localPosition2.z

		                System.Single single3 = UnityEngine.Mathf.Clamp01(local15) //(Single value)

		                transform5.set_localPosition()
		            endif
                    
		            UnityEngine.Transform[] children4 = this.children
		            local14 += 1
		        endwhile
                
		        goto INSN_1839B70D1
                

		        UnityEngine.Transform transform7 = base.transform
		        ulong local53 = 0

		        RootMotion.Warning.Log("Number of children does not match with the pose", transform7, local53) //(String message, Transform context, Boolean logInEditMode)

		        INSN_1839B70D1:

		        INSN_1839B7102:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HandPoser
	System.Void StoreDefaultState()
		UnityEngine.Transform[] children = this.children
		System.Int32 length = children.Length
		UnityEngine.Vector3[] local3 = new UnityEngine.Vector3[length]
		this.defaultLocalPositions = local3
		UnityEngine.Transform[] children2 = this.children
		System.Int32 length2 = children2.Length
		UnityEngine.Quaternion[] local6 = new UnityEngine.Quaternion[length2]
		this.defaultLocalRotations = local6
		UnityEngine.Transform[] children3 = this.children
		ulong local8 = 0

		while (local8 < children3.Length)
		    UnityEngine.Vector3[] defaultLocalPositions = this.defaultLocalPositions
		    UnityEngine.Transform transform = children3[local8]

		    UnityEngine.Vector3 localPosition = .localPosition
		    System.Int32 0 = 0
		    System.Single single = localPosition.z
		    defaultLocalPositions[1] = single
		    UnityEngine.Transform[] children4 = this.children
		    UnityEngine.Quaternion[] defaultLocalRotations = this.defaultLocalRotations
		    UnityEngine.Transform transform2 = children4[local8]

		    UnityEngine.Quaternion localRotation = .localRotation
		    local8 += 1
		    System.Int32 2 = 2
		     += 2
		    defaultLocalRotations.x = constant21
		    UnityEngine.Transform[] children5 = this.children
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HandPoser
	System.Void .ctor()

		base..ctor()
		return


