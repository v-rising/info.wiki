Type: <SimulateSwipeDamageCoroutine>d__6


	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateSwipeDamageCoroutine>d__6
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateSwipeDamageCoroutine>d__6
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateSwipeDamageCoroutine>d__6
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		ulong local2 = 0
		SCTCanvas <>4__this = this.<>4__this

		if (<>1__state != 0)

		    if (<>1__state != 0)

		        if (<>1__state != 1)
		            ulong local4 = 0
		            return local4
		        endif
                
		        this.<>1__state = 4294967295
		        System.Int32 60 = 60

		        System.Int32 int32 = UnityEngine.Random.Range(<>1__state, 60) //(Int32 minInclusive, Int32 maxExclusive)
		        SCTText prefab = <>4__this.Prefab
		        UnityEngine.Transform parent = <>4__this.Parent

		        SCTText sCTText = UnityEngine.Object.Instantiate<SCTText>(prefab, parent) //(T original, Transform parent)

		        sCTText.InitializeUI()
		    else
		        this.<>1__state = 4294967295
		    else
		        this.<>1__state = 4294967295

		        UnityEngine.GameObject[] gameObjectArray = UnityEngine.GameObject.FindGameObjectsWithTag("NPC") //(String tag)
		        this.<npcList>5__2 = gameObjectArray

		        UnityEngine.GameObject gameObject = UnityEngine.GameObject.FindGameObjectWithTag("Player") //(String tag)
		        UnityEngine.GameObject[] <npcList>5__2 = this.<npcList>5__2

		        if (<npcList>5__2.Length == local2)
                    goto INSN_180667540
                endif
		    endif
            
		    this.<i>5__3 = local2

		    while (local2 < 3)
		        UnityEngine.GameObject[] <npcList>5__22 = this.<npcList>5__2
		        this.<>7__wrap3 = <npcList>5__22
		        this.<>7__wrap4 = local2
		    endif
            
		    UnityEngine.GameObject[] <>7__wrap3 = this.<>7__wrap3
		    System.Int32 length = <>7__wrap3.Length
		    ulong local20 = 0
		    this.<>7__wrap3 = local2
		    System.Int32 <i>5__3 = this.<i>5__3
		endwhile
        
		goto INSN_1806673BD
        
		UnityEngine.WaitForSeconds waitForSeconds = new UnityEngine.WaitForSeconds()

		waitForSeconds..ctor(0.07500000298023224) //(Single seconds)
		this.<>2__current = waitForSeconds
		System.Int64 local24 = 1
		this.<>1__state = 2
		return local24

		INSN_180667540:
		this.<>2__current = 0
		System.Int64 local26 = 1
		this.<>1__state = 1
		return local26
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateSwipeDamageCoroutine>d__6
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateSwipeDamageCoroutine>d__6
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateSwipeDamageCoroutine>d__6
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


