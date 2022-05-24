Type: <SimulateAOEDamageCoroutine>d__5


	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateAOEDamageCoroutine>d__5
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateAOEDamageCoroutine>d__5
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateAOEDamageCoroutine>d__5
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		ulong local2 = 0
		SCTCanvas <>4__this = this.<>4__this

		if (<>1__state != 0)

		    if (<>1__state != 0)

		        if (<>1__state == 1)
		            this.<>1__state = 4294967295
		        endif
                
		    else
		        this.<>1__state = 4294967295
		    else
		        this.<>1__state = 4294967295

		        UnityEngine.GameObject[] gameObjectArray = UnityEngine.GameObject.FindGameObjectsWithTag("NPC") //(String tag)
		        this.<npcList>5__2 = gameObjectArray

		        UnityEngine.GameObject gameObject = UnityEngine.GameObject.FindGameObjectWithTag("Player") //(String tag)
		        UnityEngine.GameObject[] <npcList>5__2 = this.<npcList>5__2

		        if (<npcList>5__2.Length == local2)
                    goto INSN_181B43866
                endif
		    endif
            
		    this.<i>5__3 = local2
		    UnityEngine.GameObject[] <npcList>5__22 = this.<npcList>5__2
		    System.Int32 length = <npcList>5__22.Length

		    if (local2 >= length)
                goto INSN_181B43815
            endif
		    System.Int32 60 = 60

		    System.Int32 int32 = UnityEngine.Random.Range(local2, 60) //(Int32 minInclusive, Int32 maxExclusive)
		    SCTText prefab = <>4__this.Prefab
		    UnityEngine.Transform parent = <>4__this.Parent

		    SCTText sCTText = UnityEngine.Object.Instantiate<SCTText>(prefab, parent) //(T original, Transform parent)

		    sCTText.InitializeUI()
		    local2 += 1

		    INSN_181B43815:
		    UnityEngine.WaitForSeconds waitForSeconds = new UnityEngine.WaitForSeconds()

		    waitForSeconds..ctor(0.4000000059604645) //(Single seconds)
		    this.<>2__current = waitForSeconds
		    this.<>1__state = 2
		    System.Int64 local20 = 1
		endif
        
		return local20

		INSN_181B43866:
		this.<>2__current = local2
		this.<>1__state = 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateAOEDamageCoroutine>d__5
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateAOEDamageCoroutine>d__5
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: SCTCanvas/<SimulateAOEDamageCoroutine>d__5
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


