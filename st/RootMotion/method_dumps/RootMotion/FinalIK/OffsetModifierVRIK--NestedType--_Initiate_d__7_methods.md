Type: <Initiate>d__7


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifierVRIK/<Initiate>d__7
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifierVRIK/<Initiate>d__7
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifierVRIK/<Initiate>d__7
	System.Boolean MoveNext()
		RootMotion.FinalIK.OffsetModifierVRIK <>4__this = this.<>4__this

		if (this.<>1__state <= 1)
		    this.<>1__state = 4294967295
		    RootMotion.FinalIK.VRIK vRIK = <>4__this.ik
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(vRIK, local4) //(Object x, Object y)

		    if (boolean != False)
		        ulong local6 = 0
		        this.<>2__current = local6
		        this.<>1__state = 1
		        return True
		    endif
            
		    RootMotion.FinalIK.VRIK vRIK2 = <>4__this.ik
		    RootMotion.FinalIK.IKSolverVR solver = vRIK2.solver
		    RootMotion.FinalIK.IKSolver/UpdateDelegate onPreUpdate = solver.OnPreUpdate
		    RootMotion.FinalIK.IKSolver/UpdateDelegate updateDelegate = new RootMotion.FinalIK.IKSolver/UpdateDelegate()

		    updateDelegate..ctor(<>4__this, {'ModifyOffset' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Delegate delegate = System.Delegate.Combine(onPreUpdate, updateDelegate) //(Delegate a, Delegate b)

		    if (delegate == 0)
                goto INSN_18451F331
            endif

		    if (delegate == 0)
                goto INSN_18451F36C
            endif

		    INSN_18451F331:
		    solver.OnPreUpdate = delegate
		    ulong local15 = 0

		    System.Single time = UnityEngine.Time.time
		    ulong local17 = 0
		    <>4__this.lastTime = time
		    return local17
		endif
        
		ulong local18 = 0
		return local18

		INSN_18451F36C:



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifierVRIK/<Initiate>d__7
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifierVRIK/<Initiate>d__7
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.OffsetModifierVRIK/<Initiate>d__7
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


