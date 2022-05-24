Type: Singleton`1


	Generated Pseudocode:

	Declaring Type: RootMotion.Singleton`1
	static T get_instance()
		T sInstance = RootMotion.Singleton`1.sInstance
		return sInstance



	Generated Pseudocode:

	Declaring Type: RootMotion.Singleton`1
	System.Void Awake()
		T sInstance = RootMotion.Singleton`1.sInstance

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		if (boolean != False)

		    System.String name = base.name

		    System.String string = System.String.Concat(name, "error: already initialized") //(String str0, String str1)

		    UnityEngine.Debug.LogError(string, this) //(Object message, Object context)
		endif
        

		if (this != 0)
            goto INSN_184CD9161
        endif

		INSN_184CD9161:

		if (constant63 == 0)
            goto INSN_184CD91B9
        endif
		RootMotion.Singleton`1.sInstance = constant63

		INSN_184CD91B9:



	Generated Pseudocode:

	Declaring Type: RootMotion.Singleton`1
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: RootMotion.Singleton`1
	static System.Void .cctor()


