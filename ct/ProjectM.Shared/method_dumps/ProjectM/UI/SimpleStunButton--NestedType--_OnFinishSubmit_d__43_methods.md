Type: <OnFinishSubmit>d__43


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		ProjectM.UI.SimpleStunButton <>4__this = this.<>4__this

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    System.Single m_FadeDuration = <>4__this.m_Colors.m_FadeDuration
		    this.<fadeTime>5__2 = m_FadeDuration
		    this.<elapsedTime>5__3 = <>1__state
		else

		    if (<>1__state == 1)
		        System.Single <elapsedTime>5__3 = this.<elapsedTime>5__3
		        this.<>1__state = 4294967295
		    endif
            
		    System.Single <fadeTime>5__2 = this.<fadeTime>5__2

		    if (<fadeTime>5__2 > <elapsedTime>5__3)
		        ulong local7 = 0

		        System.Single unscaledDeltaTime = UnityEngine.Time.unscaledDeltaTime
		        this.<>2__current = 0
		        this.<elapsedTime>5__3 = unscaledDeltaTime
		        this.<>1__state = 1
		    else

		        UnityEngine.UI.Selectable/SelectionState currentSelectionState = <>4__this.currentSelectionState
		        System.Int32 local13 = currentSelectionState.value__

		        <>4__this.DoStateTransition()
		    endif
            
		    ulong local14 = 0
		endif
        
		return local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SimpleStunButton/<OnFinishSubmit>d__43
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


