Type: Grounder


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	System.Boolean get_initiated()
		System.Boolean initiated = this.<initiated>k__BackingField
		return initiated



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	System.Void set_initiated(System.Boolean value)
		this.<initiated>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	UnityEngine.Vector3 GetSpineOffsetTarget()

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		ulong local3 = 0
		System.Single single = zero.z
		  = zero.

		if (local3 < zero.upVector)
		      = zero.

		    UnityEngine.Vector3 legSpineBendVector = .GetLegSpineBendVector()
		    System.Single single2 = legSpineBendVector.z
		    local3 += 1
		endif
        
		this. = single
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	System.Void LogWarning(System.String message)

		UnityEngine.Transform transform = base.transform
		ulong local5 = 0

		RootMotion.Warning.Log(message, transform, local5) //(String message, Transform context, Boolean logInEditMode)
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	UnityEngine.Vector3 GetLegSpineBendVector(RootMotion.FinalIK.Grounding/Leg leg)

		UnityEngine.Vector3 position = this.position
		UnityEngine.Quaternion rotationOffset = leg.rotationOffset
		  = rotationOffset.

		UnityEngine.Vector3 position2 = this.position
		UnityEngine.Quaternion rotationOffset2 = leg.rotationOffset

		if ( != 0)
		      = rotationOffset2.

		    UnityEngine.Vector3 up = this.up
		    ulong local13 = 0

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		    if (boolean == False)
		        UnityEngine.Quaternion rotationOffset3 = leg.rotationOffset
		          = rotationOffset3.

		        UnityEngine.Vector3 up3 = this.up

		        [instruction error - managed method being called is null]
		    else
		        ulong local24 = 0
		    endif
            
		    UnityEngine.Quaternion rotationOffset4 = leg.rotationOffset
		      = rotationOffset4.

		    UnityEngine.Vector3 forward = this.forward

		    UnityEngine.Vector3 normalized = this.normalized

		    UnityEngine.Vector3 position3 = this.position
		    System.Single single = position3.z

		    System.Single magnitude = this.magnitude
		      =  * .
		      = local24 * .
		      =  * .
		    System.Single local37 =  * 0.5
		    this. = single
		    return this
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	UnityEngine.Vector3 GetLegSpineTangent(RootMotion.FinalIK.Grounding/Leg leg)

		UnityEngine.Vector3 position = this.position
		UnityEngine.Quaternion rotationOffset = leg.rotationOffset
		  = rotationOffset.

		UnityEngine.Vector3 position2 = this.position
		UnityEngine.Quaternion rotationOffset2 = leg.rotationOffset

		if ( != 0)
		      = rotationOffset2.

		    UnityEngine.Vector3 up = this.up
		    ulong local13 = 0

		    UnityEngine.Vector3 up2 = UnityEngine.Vector3.up

		    System.Boolean boolean = UnityEngine.Vector3.op_Equality()

		    if (boolean == False)
		        UnityEngine.Quaternion rotationOffset3 = leg.rotationOffset
		          = rotationOffset3.

		        UnityEngine.Vector3 up3 = this.up
		        System.Single single = up3.z

		        [instruction error - managed method being called is null]
		        this. = single
		        return this
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounder
	System.Void .ctor()
		this.weight = 1
		RootMotion.FinalIK.Grounding grounding = new RootMotion.FinalIK.Grounding()
		grounding.maxStep = 0.5
		grounding.footSpeed = 2.5
		grounding.footRadius = 0.15
		grounding.prediction = 0.05
		grounding.footRotationWeight = 1
		grounding.footRotationSpeed = 7
		grounding.maxFootRotationAngle = 45
		grounding.pelvisSpeed = 5
		grounding.lowerPelvisWeight = 1
		grounding.rootSphereCastRadius = 0.1
		grounding.overstepFallsDown = True
		grounding.quality = 2

		grounding..ctor()
		this.solver = grounding

		base..ctor()
		return


