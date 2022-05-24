Type: <Initiate>d__8


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/<Initiate>d__8
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/<Initiate>d__8
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/<Initiate>d__8
	System.Boolean MoveNext()
		RootMotion.FinalIK.OffsetModifier <>4__this = this.<>4__this

		if (this.<>1__state <= 1)
		    this.<>1__state = 4294967295
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK = <>4__this.ik
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(fullBodyBipedIK, local4) //(Object x, Object y)

		    if (boolean != False)
		        ulong local6 = 0
		        this.<>2__current = local6
		        this.<>1__state = 1
		        return True
		    endif
            
		    RootMotion.FinalIK.FullBodyBipedIK fullBodyBipedIK2 = <>4__this.ik
		    RootMotion.FinalIK.IKSolverFullBodyBiped solver = fullBodyBipedIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(<>4__this, {'ModifyOffset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Combine(onPreUpdate, updateDelegate) //(Delegate a, Delegate b)

		    if (delegate == 0)
                goto INSN_18451F4F1
            endif

		    if (delegate == 0)
                goto INSN_18451F52C
            endif

		    INSN_18451F4F1:
		    solver.OnPreUpdate = delegate
		    ulong local15 = 0

		    System.Single time = UnityEngine.Time.time
		    ulong local17 = 0
		    <>4__this.lastTime = time
		    return local17
		endif
        
		ulong local18 = 0
		return local18

		INSN_18451F52C:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/<Initiate>d__8
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/<Initiate>d__8
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifier/<Initiate>d__8
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


