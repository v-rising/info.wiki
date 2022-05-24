Type: <CreateObject>d__7


	Generated Pseudocode:

	Declaring Type: MagicaCloth.CopyObject/<CreateObject>d__7
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		this.<>1__state = <>1__state
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CopyObject/<CreateObject>d__7
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CopyObject/<CreateObject>d__7
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		MagicaCloth.CopyObject <>4__this = this.<>4__this

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    System.Int32 seed = <>4__this.seed

		    UnityEngine.Random.InitState(seed) //(Int32 seed)
		    this.<i>5__2 = 0
		else

		    if (<>1__state == 1)
		        this.<>1__state = 4294967295
		        System.Int32 <i>5__2 = this.<i>5__2
		    endif
            

		    if (<i>5__2 < <>4__this.count)
		        UnityEngine.GameObject prefab = <>4__this.prefab

		        UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(prefab) //(T original)
		        ulong local10 = 0

		        UnityEngine.Vector2 insideUnitCircle = UnityEngine.Random.insideUnitCircle
		        System.Single local12 = insideUnitCircle * <>4__this.radius
		        System.Single local13 =  * <>4__this.radius

		        UnityEngine.Transform transform = gameObject.transform

		        UnityEngine.Transform transform2 = <>4__this.transform

		        UnityEngine.Vector3 position = .position
		        System.Single single = position.z

		        transform.set_position()

		        if (<>4__this.delay != False)
		            this.<>1__state = 1
		        else
		            ulong local23 = 0
		        endif
                
		        return local23
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CopyObject/<CreateObject>d__7
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CopyObject/<CreateObject>d__7
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CopyObject/<CreateObject>d__7
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current


