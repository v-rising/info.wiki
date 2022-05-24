Type: ModelController


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void AnimatorAction(System.Action`1<UnityEngine.Animator> act)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<UnityEngine.GameObject> characterList = this.characterList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(local3) //(Object exists)

		    if (boolean2 != False)

		        System.Boolean activeInHierarchy = local3.activeInHierarchy

		        if (activeInHierarchy != False)

		            UnityEngine.Animator component = local3.GetComponent<UnityEngine.Animator>()

		            System.Boolean boolean3 = UnityEngine.Object.op_Implicit(component) //(Object exists)

		            if (boolean3 != False)

		                act.Invoke(component) //(T obj)
		            endif
                    

		            .Dispose()

		            if (local16 != 0)
                        goto INSN_1836C20C6
                    endif
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1836C20C6:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void ClothAction(System.Action`1<MagicaCloth.BaseCloth> act)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<UnityEngine.GameObject> characterList = this.characterList

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Boolean boolean2 = UnityEngine.Object.op_Implicit(local2) //(Object exists)

		    if (boolean2 != False)

		        System.Boolean activeInHierarchy = local2.activeInHierarchy

		        if (activeInHierarchy != False)

		            MagicaCloth.BaseCloth[] componentsInChildren = local2.GetComponentsInChildren<MagicaCloth.BaseCloth>(True) //(Boolean includeInactive)

		            if (componentsInChildren != 0)

		                if (local3 < componentsInChildren.Length)
		                    MagicaCloth.BaseCloth baseCloth = componentsInChildren[local3]

		                    act.Invoke(baseCloth) //(T obj)
		                    local3 += 1
		                endwhile
                        
		                goto INSN_1836C22B4
                        

		                .Dispose()

		                if (local14 != 0)
                            goto INSN_1836C22BF
                        endif
		                return
		                throw new System.IndexOutOfRangeException()
		                throw new System.NullReferenceException()

		                INSN_1836C22B4:
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_1836C22BF:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void OnNextButton()
		System.Action`1<UnityEngine.Animator> <>9__7_0 = MagicaCloth.ModelController/<>c.<>9__7_0

		if (<>9__7_0 == 0)
		    MagicaCloth.ModelController/<>c <>c = MagicaCloth.ModelController/<>c.<>9
		    System.Action`1<UnityEngine.Animator> action = new System.Action`1<UnityEngine.Animator>()

		    action..ctor(<>c, {'<OnNextButton>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    MagicaCloth.ModelController/<>c.<>9 = action
		endif
        

		this.AnimatorAction(<>9__7_0) //(Action`1 act)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void OnBackButton()
		System.Action`1<UnityEngine.Animator> <>9__8_0 = MagicaCloth.ModelController/<>c.<>9__8_0

		if (<>9__8_0 == 0)
		    MagicaCloth.ModelController/<>c <>c = MagicaCloth.ModelController/<>c.<>9
		    System.Action`1<UnityEngine.Animator> action = new System.Action`1<UnityEngine.Animator>()

		    action..ctor(<>c, {'<OnBackButton>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    MagicaCloth.ModelController/<>c.<>9 = action
		endif
        

		this.AnimatorAction(<>9__8_0) //(Action`1 act)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void OnSlowButton()
		MagicaCloth.ModelController/<>c__DisplayClass9_0 enumeratorInstance = new MagicaCloth.ModelController/<>c__DisplayClass9_0()

		enumeratorInstance..ctor()
		System.Boolean slow = this.slow
		System.Boolean local4 = slow == False
		this.slow = local4

		if (slow == False)
		else
		endif
        
		enumeratorInstance.timeScale = constant13
		System.Action`1<UnityEngine.Animator> action = new System.Action`1<UnityEngine.Animator>()

		action..ctor(enumeratorInstance, {'<OnSlowButton>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.AnimatorAction(action) //(Action`1 act)
		System.Action`1<MagicaCloth.BaseCloth> action2 = new System.Action`1<MagicaCloth.BaseCloth>()

		action2..ctor(enumeratorInstance, {'<OnSlowButton>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		this.ClothAction(action2) //(Action`1 act)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void OnActiveButton()
		System.Action`1<MagicaCloth.BaseCloth> <>9__10_0 = MagicaCloth.ModelController/<>c.<>9__10_0

		if (<>9__10_0 == 0)
		    MagicaCloth.ModelController/<>c <>c = MagicaCloth.ModelController/<>c.<>9
		    System.Action`1<MagicaCloth.BaseCloth> action = new System.Action`1<MagicaCloth.BaseCloth>()

		    action..ctor(<>c, {'<OnActiveButton>b__10_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 24
		    MagicaCloth.ModelController/<>c.<>9 = action
		endif
        

		this.ClothAction(<>9__10_0) //(Action`1 act)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ModelController
	System.Void .ctor()
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor()
		this.characterList = list
		this.slowTime = 0.1

		base..ctor()
		return


