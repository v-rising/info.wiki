Type: OffsetModifier


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Single get_deltaTime()
		ulong local1 = 0

		System.Single time = UnityEngine.Time.time
		return time



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Void Start()
		RootMotion.FinalIK.OffsetModifier/<Initiate>d__8 enumeratorInstance = new RootMotion.FinalIK.OffsetModifier/<Initiate>d__8()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this

		UnityEngine.Coroutine coroutine = base.StartCoroutine(enumeratorInstance) //(IEnumerator routine)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Collections.IEnumerator Initiate()
		RootMotion.FinalIK.OffsetModifier/<Initiate>d__8 enumeratorInstance = new RootMotion.FinalIK.OffsetModifier/<Initiate>d__8()
		ulong local3 = 0

		enumeratorInstance..ctor(local3) //(Int32 <>1__state)
		enumeratorInstance.<>4__this = this
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Void ModifyOffset()

		System.Boolean enabled = base.enabled

		if (enabled != False)
		    ulong local3 = 0

		    if (local3 < this.weight)
		        ulong local4 = 0

		        System.Single time = UnityEngine.Time.time

		        if (local3 < time)
		            RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		            ulong local8 = 0

		            System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local8) //(Object x, Object y)

		            if (boolean == False)
		                System.Single weight = this.weight
		                ulong local12 = 0

		                System.Single single = UnityEngine.Mathf.Clamp(weight, local12, 1) //(Single value, Single min, Single max)
		                this.weight = single

		                this.OnModifyOffset()
		                ulong local14 = 0

		                System.Single time2 = UnityEngine.Time.time
		                this.lastTime = time2
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Void ApplyLimits(RootMotion.FinalIK.OffsetModifier/OffsetLimits[] limits)
		ulong local2 = 0
		System.Int32 length = limits.Length

		if (local2 < length)
		    RootMotion.FinalIK.OffsetModifier/OffsetLimits offsetLimits = limits[local2]
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK.solver
		    RootMotion.FinalIK.FullBodyBipedEffector effector = offsetLimits.effector

		    RootMotion.FinalIK.IKEffector effector2 = solver.GetEffector(effector) //(FullBodyBipedEffector effector)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Quaternion rotation = .rotation

		    offsetLimits.Apply()
		    local2 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Void OnDestroy()
		RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = this.ik
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(fullBodyBipedIK, local3) //(Object x, Object y)

		if (boolean != False)
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(this, {'ModifyOffset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Remove(onPreUpdate, updateDelegate) //(Delegate source, Delegate value)
		    ulong local12 = 0

		    if (delegate != 0)

		        if (delegate == 0)
                    goto INSN_1838787C0
                endif
		    endif
            
		    solver.OnPreUpdate = local12
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1838787C0:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier
	System.Void .ctor()
		this.weight = 1

		base..ctor()
		return


