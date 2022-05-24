Type: CreateSingleton`1


	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	static System.Void InitMember()
		ulong local0 = 0
		. = local0
		ulong local1 = 0
		. = local1
		. = 0
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	static T get_Instance()
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)

		    T t = UnityEngine.Object.FindObjectOfType()
		    . = t
		      = .

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
		        ulong local7 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying

		        if (isPlaying != False)

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		            System.String name = typeFromHandle.Name
		            UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		            gameObject..ctor(name) //(String name)

		            T t2 = gameObject.AddComponent()
		            . = t2
		        endif
                

		        MagicaCloth.CreateSingleton`1<T>.InitInstance()
		          = .
		        return constant103
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	static System.Void InitInstance()
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		      = .

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		    if (boolean2 != False)
		        ulong local6 = 0

		        System.Boolean isPlaying = UnityEngine.Application.isPlaying

		        if (isPlaying != False)
		              = .

		            UnityEngine.GameObject gameObject = .gameObject

		            UnityEngine.Object.DontDestroyOnLoad(gameObject) //(Object target)
		              = .
		              = .
		             += 8
		            . = constant75
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	static System.Boolean IsInstance()
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean == False)
		    return boolean
		endif
        
		System.Boolean local3 = "{il2cpp field on {'constant26' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x10}" == 0
		return local3



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	System.Void Awake()
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = .

		    if (constant34 == 0)
		    else

		        if (constant34 == 0)
                    goto INSN_1834DB55D
                endif
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.GameObject gameObject = base.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    return
		endif
        

		if (constant58 != 0)
            goto INSN_1834DB4F4
        endif

		INSN_1834DB4F4:

		if (constant58 == 0)
            goto INSN_1834DB551
        endif
		. = constant58

		MagicaCloth.CreateSingleton`1<T>.InitInstance()

		INSN_1834DB551:

		INSN_1834DB55D:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	System.Void OnDestroy()
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		    . = 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	System.Void DuplicateDetection(T duplicate)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.CreateSingleton`1
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()


