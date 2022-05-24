Type: Offset


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Single get_crossFader()
		System.Single crossFader = this.<crossFader>k__BackingField
		return crossFader



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void set_crossFader(System.Single value)
		this.<crossFader>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Single get_timer()
		System.Single timer = this.<timer>k__BackingField
		return timer



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void set_timer(System.Single value)
		this.<timer>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	UnityEngine.Vector3 get_force()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void set_force(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<force>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	UnityEngine.Vector3 get_point()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void set_point(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<point>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void Hit(UnityEngine.Vector3 force, UnityEngine.AnimationCurve[] curves, UnityEngine.Vector3 point)
		ulong local5 = 0

		System.Single length = this.GetLength(curves) //(AnimationCurve[] curves)
		this.length = length

		if (local5 < length)
		    ulong local7 = 0
		    this.<crossFader>k__BackingField = local7
		    System.Single crossFadeTime = this.crossFadeTime

		    if (crossFadeTime > local5)
		    else
		        ulong local9 = 0
		    endif
            
		    this.crossFadeSpeed = local9

		    this.CrossFadeStart()
		    System.Single single = force.z
		    this.<force>k__BackingField.z = single
		    System.Single single2 = point.z
		    this.<point>k__BackingField.z = single2
		    this.<timer>k__BackingField = local7
		else

		    UnityEngine.Debug.LogError("Hit Point WeightCurve length is zero.") //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void Apply(RootMotion.FinalIK.VRIK ik, UnityEngine.AnimationCurve[] curves, System.Single weight)
		ulong local4 = 0

		System.Single time = UnityEngine.Time.time
		ulong local6 = 0

		System.Single time2 = UnityEngine.Time.time
		System.Single length = this.length
		this.lastTime = time2
		System.Single timer = this.<timer>k__BackingField

		if (timer < length)
		    ulong local11 = 0
		    ulong local12 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(timer, local11, length) //(Single value, Single min, Single max)
		    this.<timer>k__BackingField = single
		    System.Single crossFadeSpeed = this.crossFadeSpeed

		    if (crossFadeSpeed <= local12)
		    else
		        ulong local16 = 0

		        System.Single single2 = UnityEngine.Mathf.Clamp(crossFadeSpeed, local16, 1) //(Single value, Single min, Single max)
		    endif
            
		    this.<crossFader>k__BackingField = single2

		    this.OnApply(ik, curves, weight) //(VRIK ik, AnimationCurve[] curves, Single weight)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReactionVRIK/Offset
	System.Void .ctor()
		this.crossFadeTime = 0.1

		base..ctor()
		return


