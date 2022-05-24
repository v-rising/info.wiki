Type: Pelvis


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	UnityEngine.Vector3 get_IKOffset()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void set_IKOffset(UnityEngine.Vector3 value)
		System.Single single = value.z
		this.<IKOffset>k__BackingField.z = single
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Single get_heightOffset()
		System.Single heightOffset = this.<heightOffset>k__BackingField
		return heightOffset



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void set_heightOffset(System.Single value)
		this.<heightOffset>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void Initiate(RootMotion.FinalIK.Grounding grounding)
		this.grounding = grounding
		this.initiated = True
		RootMotion.FinalIK.Grounding grounding = this.grounding
		UnityEngine.Transform root = grounding.<root>k__BackingField

		UnityEngine.Transform transform = root.transform

		UnityEngine.Vector3 position = .position
		ulong local8 = 0
		System.Single single = position.z
		this.lastRootPosition.z = single

		System.Single time = UnityEngine.Time.time
		this.lastTime = time
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void Reset()
		RootMotion.FinalIK.Grounding grounding = this.grounding
		UnityEngine.Transform root = grounding.<root>k__BackingField

		UnityEngine.Transform transform = root.transform

		UnityEngine.Vector3 position = .position
		ulong local7 = 0
		System.Single single = position.z
		this.lastRootPosition.z = single

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this.lastTime = deltaTime

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single2 = zero.z
		this.<IKOffset>k__BackingField.z = single2
		this.<heightOffset>k__BackingField = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void OnEnable()

		if (this.initiated != False)
		    RootMotion.FinalIK.Grounding grounding = this.grounding
		    UnityEngine.Transform root = grounding.<root>k__BackingField

		    UnityEngine.Transform transform = root.transform

		    UnityEngine.Vector3 position = .position
		    ulong local7 = 0
		    System.Single single = position.z
		    this.lastRootPosition.z = single

		    System.Single time = UnityEngine.Time.time
		    this.lastTime = time
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void Process(System.Single lowestOffset, System.Single highestOffset, System.Boolean isGrounded)

		if (this.initiated != False)
		    ulong local4 = 0

		    System.Single time = UnityEngine.Time.time
		    ulong local6 = 0

		    System.Single time2 = UnityEngine.Time.time
		    ulong local8 = 0
		    this.lastTime = time2

		    if (local8 < time)
		        RootMotion.FinalIK.Grounding grounding = this.grounding

		        System.Boolean rootGrounded = grounding.rootGrounded

		        if (rootGrounded == False)
		        endif
                
		        RootMotion.FinalIK.Grounding grounding2 = this.grounding
		        System.Single pelvisSpeed = grounding2.pelvisSpeed
		        System.Single heightOffset = this.<heightOffset>k__BackingField

		        System.Single single = UnityEngine.Mathf.Lerp(heightOffset, lowestOffset, pelvisSpeed) //(Single a, Single b, Single t)
		        RootMotion.FinalIK.Grounding grounding3 = this.grounding
		        this.<heightOffset>k__BackingField = single
		        UnityEngine.Transform root = grounding3.<root>k__BackingField

		        UnityEngine.Vector3 position = grounding.position
		        System.Single single2 = this.lastRootPosition.z
		        single = pelvisSpeed
		        lowestOffset = pelvisSpeed
		        RootMotion.FinalIK.Grounding grounding4 = this.grounding
		        UnityEngine.Transform root2 = grounding4.<root>k__BackingField
		        ulong local26 = 0

		        UnityEngine.Vector3 position2 = single2.position
		        System.Single single3 = position2.z
		        this.lastRootPosition.z = single3

		        if (isGrounded == False)
                    goto INSN_18510D733
                endif

		        INSN_18510D733:
		        System.Single damperF = this.damperF

		        System.Single single4 = RootMotion.Interp.LerpValue(damperF, 1, 1, 10) //(Single value, Single target, Single increaseSpeed, Single decreaseSpeed)
		        this.damperF = single4
		        System.Single heightOffset2 = this.<heightOffset>k__BackingField
		        ulong local33 = 0
		        RootMotion.FinalIK.Grounding grounding5 = this.grounding

		        UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		        System.Single verticalOffset = grounding5.GetVerticalOffset(local33, local26) //(Vector3 p1, Vector3 p2)
		        RootMotion.FinalIK.Grounding grounding6 = this.grounding
		        System.Single local40 = verticalOffset * grounding6.pelvisDamper
		        System.Single local42 = local40 * this.damperF
		        this.<heightOffset>k__BackingField = heightOffset2

		        UnityEngine.Vector3 up = grounding5.up
		        System.Single single5 = up.z
		        this.<IKOffset>k__BackingField.z = single5
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.Grounding/Pelvis
	System.Void .ctor()

		base.Decode()
		return


