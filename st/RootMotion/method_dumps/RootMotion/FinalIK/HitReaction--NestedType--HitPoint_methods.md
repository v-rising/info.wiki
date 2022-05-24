Type: HitPoint


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Boolean get_inProgress()
		System.Single length = this.length
		return 



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Single get_crossFader()
		System.Single crossFader = this.<crossFader>k__BackingField
		return crossFader



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void set_crossFader(System.Single value)
		this.<crossFader>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Single get_timer()
		System.Single timer = this.<timer>k__BackingField
		return timer



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void set_timer(System.Single value)
		this.<timer>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	UnityEngine.Vector3 get_force()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void set_force(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<force>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	UnityEngine.Vector3 get_point()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void set_point(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<point>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void Hit(UnityEngine.Vector3 force, UnityEngine.Vector3 point)
		ulong local4 = 0

		System.Single length = this.GetLength()
		this.length = length

		if (local4 < length)
		    this.<crossFader>k__BackingField = 0
		    System.Single crossFadeTime = this.crossFadeTime

		    if (crossFadeTime > local4)
		    else
		        ulong local7 = 0
		    endif
            
		    this.crossFadeSpeed = local7

		    this.CrossFadeStart()
		    System.Single single = force.z
		    this.<force>k__BackingField.z = single
		    System.Single single2 = point.z
		    this.<point>k__BackingField.z = single2
		    this.<timer>k__BackingField = 0
		else

		    UnityEngine.Debug.LogError("Hit Point WeightCurve length is zero.") //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void Apply(RootMotion.FinalIK.IKSolverFullBodyBiped solver, System.Single weight)
		ulong local3 = 0

		System.Single time = UnityEngine.Time.time
		ulong local5 = 0

		System.Single time2 = UnityEngine.Time.time
		System.Single length = this.length
		this.lastTime = time2
		System.Single timer = this.<timer>k__BackingField

		if (timer < length)
		    ulong local10 = 0
		    ulong local11 = 0

		    System.Single single = UnityEngine.Mathf.Clamp(timer, local10, length) //(Single value, Single min, Single max)
		    this.<timer>k__BackingField = single
		    System.Single crossFadeSpeed = this.crossFadeSpeed

		    if (crossFadeSpeed <= local11)
		    else
		        ulong local15 = 0

		        System.Single single2 = UnityEngine.Mathf.Clamp(crossFadeSpeed, local15, 1) //(Single value, Single min, Single max)
		    endif
            
		    this.<crossFader>k__BackingField = single2

		    this.OnApply(solver, weight) //(IKSolverFullBodyBiped solver, Single weight)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.HitReaction/HitPoint
	System.Void .ctor()
		this.crossFadeTime = 0.1

		base..ctor()
		return


