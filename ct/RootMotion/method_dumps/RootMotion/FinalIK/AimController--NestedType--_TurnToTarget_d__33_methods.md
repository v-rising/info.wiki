Type: <TurnToTarget>d__33


	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController/<TurnToTarget>d__33
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController/<TurnToTarget>d__33
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController/<TurnToTarget>d__33
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		RootMotion.FinalIK.AimController <>4__this = this.<>4__this

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    <>4__this.turningToTarget = True
		else

		    if (<>1__state == 1)
		        this.<>1__state = 4294967295
		    endif
            
		    System.Single turnToTargetMlp = <>4__this.turnToTargetMlp
		    ulong local4 = 0

		    if (turnToTargetMlp > local4)

		        System.Single single = UnityEngine.Mathf.SmoothDamp()
		        <>4__this.turnToTargetMlp = single
		        <>4__this.turnToTargetMlp = 0
		        this.<>1__state = 1
		        return True
		    endif
            
		    <>4__this.turnToTargetMlp = 1
		    <>4__this.turningToTarget = False
		endif
        
		ulong local9 = 0
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController/<TurnToTarget>d__33
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController/<TurnToTarget>d__33
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: RootMotion.FinalIK.AimController/<TurnToTarget>d__33
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


